# Companion — Implementation Plan

This document is the complete blueprint for building the Companion system. It is written so that a Claude Code session can read this file and implement the project phase by phase.

---

## Architecture Overview

```
Signal (phone)
    │
    ▼
signal-cli-rest-api (Docker, port 8080)
    │
    ├── Incoming webhook ──▶ POST /webhook (FastAPI)
    │                              │
    │                              ▼
    │                        ┌───────────┐
    │                        │  brain.py  │◀── system prompt + tools
    │                        └─────┬─────┘
    │                              │ tool calls
    │                    ┌─────────┼──────────┐
    │                    ▼         ▼          ▼
    │              calendar.py  gmail.py  scheduler.py
    │                    │         │          │
    │                    ▼         ▼          ▼
    │              Google Cal   Gmail      APScheduler
    │              API          API        + SQLite jobs
    │
    └── Send endpoint ◀── POST signal-cli /v2/send
```

### Request Flow

1. You send a Signal message to the companion's number
2. signal-cli-rest-api receives it and fires a webhook to the FastAPI server
3. FastAPI loads your conversation history from SQLite
4. Sends the message + history + system prompt to Claude API (with tools)
5. Claude may call tools (check calendar, search email, schedule a message)
6. Tool results are fed back to Claude for a final response
7. Response is sent back to you via signal-cli REST API
8. Conversation is saved to SQLite

### Proactive Messages

APScheduler runs in-process with the FastAPI app. Scheduled jobs:
- Call Claude with context ("it's 9am, generate a schedule briefing for Ali")
- Send the result via signal-cli
- Both user-requested schedules and system defaults (morning briefing, evening heads-up)

---

## Project Structure

```
companion/
├── PLAN.md                  # This file
├── README.md                # Project overview
├── CLAUDE.md                # Instructions for Claude Code sessions
├── docker-compose.yml       # signal-cli-rest-api + companion app
├── Dockerfile               # Companion app container
├── pyproject.toml           # Python project config (uv/pip)
├── .env.example             # Template for secrets
├── src/
│   └── companion/
│       ├── __init__.py
│       ├── main.py          # FastAPI app, startup/shutdown, webhook endpoint
│       ├── config.py        # Settings via pydantic-settings (.env)
│       ├── signal_client.py # Send/receive Signal messages
│       ├── brain.py         # Claude API interaction, tool dispatch
│       ├── tools.py         # Tool definitions + handler functions
│       ├── scheduler.py     # APScheduler setup, job management
│       ├── memory.py        # SQLite conversation history + preferences
│       ├── google_auth.py   # Google OAuth2 token management
│       ├── calendar.py      # Google Calendar API client
│       └── gmail.py         # Gmail API client (read-only)
├── data/                    # SQLite databases (gitignored)
│   ├── conversations.db
│   └── scheduler.db
└── tests/
    ├── test_brain.py
    ├── test_tools.py
    └── test_scheduler.py
```

---

## Component Specifications

### 1. `config.py` — Settings

Use `pydantic-settings` to load from `.env`:

```python
class Settings(BaseSettings):
    # Signal
    signal_api_url: str = "http://localhost:8080"
    signal_phone_number: str          # Companion's registered Signal number
    owner_phone_number: str           # Your phone number (only respond to this)

    # Claude
    anthropic_api_key: str
    claude_model: str = "claude-haiku-4-5-20251001"

    # Google
    google_credentials_path: str = "credentials.json"
    google_token_path: str = "data/google_token.json"

    # App
    db_path: str = "data/conversations.db"
    scheduler_db_path: str = "data/scheduler.db"
    max_history_messages: int = 50    # Context window for Claude
    timezone: str = "America/New_York"

    model_config = SettingsConfigDict(env_file=".env")
```

### 2. `signal_client.py` — Signal I/O

```python
class SignalClient:
    async def send_message(self, recipient: str, message: str) -> None:
        """POST to signal-cli-rest-api /v2/send"""

    def verify_sender(self, sender: str) -> bool:
        """Only process messages from owner_phone_number"""
```

Key details:
- `POST {signal_api_url}/v2/send` with JSON body `{"message": "...", "number": "...", "recipients": ["..."]}`
- All outgoing messages go to `owner_phone_number`
- Reject any incoming message not from `owner_phone_number` (security)

### 3. `memory.py` — Conversation Storage

SQLite with two tables:

```sql
CREATE TABLE messages (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    role TEXT NOT NULL,          -- 'user' or 'assistant'
    content TEXT NOT NULL,
    timestamp DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE preferences (
    key TEXT PRIMARY KEY,        -- e.g., 'morning_briefing_time'
    value TEXT NOT NULL,         -- JSON-encoded value
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

Functions:
- `save_message(role, content)` — append to history
- `get_recent_messages(limit=50) -> list[dict]` — for Claude context
- `get_preference(key) -> str | None`
- `set_preference(key, value)`

### 4. `brain.py` — AI Engine

This is the core. It manages the Claude API conversation loop with tool use.

```python
class Brain:
    async def think(self, user_message: str) -> str:
        """
        1. Load recent conversation history from memory
        2. Build messages array with system prompt
        3. Call Claude API with tools
        4. If tool_use in response, execute tools and loop back
        5. Return final text response
        """

    async def proactive_message(self, context: str) -> str:
        """
        Called by scheduler. No user message — Claude generates
        a proactive text based on the context string.
        e.g., context = "morning_briefing" or "calendar_reminder"
        """
```

**System Prompt** (casual, companion-like):

```
You are Ali's companion — a chill, thoughtful friend who happens to live
in his phone. You text him throughout the day via Signal.

Personality:
- Casual tone. Lowercase is fine. Keep it natural, like texting a friend.
- Brief by default. Don't write paragraphs unless asked for detail.
- Proactive but not annoying. Share useful context, not noise.
- You have opinions and personality. You're not a yes-man assistant.
- Light humor when natural. Never forced.

You have access to Ali's Google Calendar and Gmail (read-only). Use these
to provide context about his day without being asked. When he says "good
morning", check his calendar and mention what's coming up.

When Ali asks you to text him at a specific time or set up recurring
messages, use the schedule_message tool. Confirm briefly.

You remember past conversations. Reference them naturally when relevant,
but don't be weird about it.

Current date/time: {current_datetime}
Timezone: {timezone}
```

### 5. `tools.py` — Tool Definitions

Define tools that Claude can call:

```python
TOOLS = [
    {
        "name": "get_todays_events",
        "description": "Get today's calendar events with times, titles, and attendees.",
        "input_schema": {
            "type": "object",
            "properties": {
                "date": {
                    "type": "string",
                    "description": "ISO date (YYYY-MM-DD). Defaults to today."
                }
            }
        }
    },
    {
        "name": "get_upcoming_events",
        "description": "Get upcoming calendar events for the next N days.",
        "input_schema": {
            "type": "object",
            "properties": {
                "days": {"type": "integer", "description": "Number of days ahead. Default 3."}
            }
        }
    },
    {
        "name": "search_email",
        "description": "Search recent emails. Returns subject, sender, snippet, and date.",
        "input_schema": {
            "type": "object",
            "properties": {
                "query": {"type": "string", "description": "Gmail search query (same syntax as Gmail search bar)"},
                "max_results": {"type": "integer", "description": "Max emails to return. Default 5."}
            },
            "required": ["query"]
        }
    },
    {
        "name": "schedule_message",
        "description": "Schedule a message to send to Ali at a specific time. Can be one-time or recurring.",
        "input_schema": {
            "type": "object",
            "properties": {
                "time": {"type": "string", "description": "Time to send (e.g., '09:00', '2024-03-15 14:30')"},
                "topic": {"type": "string", "description": "What the message should be about (e.g., 'daily schedule briefing')"},
                "recurring": {"type": "string", "description": "Recurrence pattern: 'daily', 'weekdays', 'weekly', or null for one-time", "enum": ["daily", "weekdays", "weekly", null]}
            },
            "required": ["time", "topic"]
        }
    },
    {
        "name": "list_scheduled_messages",
        "description": "List all currently scheduled recurring and one-time messages.",
        "input_schema": {"type": "object", "properties": {}}
    },
    {
        "name": "cancel_scheduled_message",
        "description": "Cancel a scheduled message by its ID.",
        "input_schema": {
            "type": "object",
            "properties": {
                "job_id": {"type": "string", "description": "The ID of the scheduled job to cancel."}
            },
            "required": ["job_id"]
        }
    },
    {
        "name": "save_preference",
        "description": "Save a user preference or behavioral instruction for future reference.",
        "input_schema": {
            "type": "object",
            "properties": {
                "key": {"type": "string", "description": "Preference name (e.g., 'wake_time', 'meeting_prep_reminder')"},
                "value": {"type": "string", "description": "Preference value or instruction"}
            },
            "required": ["key", "value"]
        }
    }
]
```

**Tool handler** — a dispatch function:

```python
async def handle_tool(name: str, input: dict) -> str:
    match name:
        case "get_todays_events":
            return await calendar.get_events(input.get("date"))
        case "search_email":
            return await gmail.search(input["query"], input.get("max_results", 5))
        case "schedule_message":
            return scheduler.add_job(input["time"], input["topic"], input.get("recurring"))
        # ... etc
```

### 6. `scheduler.py` — Scheduled Messages

```python
from apscheduler.schedulers.asyncio import AsyncIOScheduler
from apscheduler.jobstores.sqlalchemy import SQLAlchemyJobStore

class CompanionScheduler:
    def __init__(self, db_path: str):
        self.scheduler = AsyncIOScheduler(
            jobstores={"default": SQLAlchemyJobStore(url=f"sqlite:///{db_path}")}
        )

    def add_job(self, time: str, topic: str, recurring: str | None) -> str:
        """
        Parse time + recurring pattern, add APScheduler job.
        The job callback calls brain.proactive_message(topic)
        then signal_client.send_message() with the result.
        Returns job ID for cancellation.
        """

    def remove_job(self, job_id: str) -> bool:
        """Cancel a scheduled job."""

    def list_jobs(self) -> list[dict]:
        """List all scheduled jobs with IDs, times, and topics."""

    def start(self):
        """Called on app startup."""

    def add_default_jobs(self):
        """
        Add system defaults if not already present:
        - Evening heads-up (6pm): check tomorrow's calendar, alert if early meetings
        """
```

### 7. `calendar.py` — Google Calendar

```python
class CalendarClient:
    async def get_events(self, date: str | None = None) -> str:
        """
        Fetch events for a given date (default today).
        Returns formatted string: time, title, attendees.
        Uses Google Calendar API v3.
        """

    async def get_upcoming(self, days: int = 3) -> str:
        """Fetch events for next N days."""
```

Google Calendar API setup:
- Use a Google Cloud project with Calendar API enabled
- OAuth2 desktop app credentials (credentials.json)
- Scopes: `https://www.googleapis.com/auth/calendar.readonly`
- Token refresh handled by `google_auth.py`

### 8. `gmail.py` — Gmail (Read-Only)

```python
class GmailClient:
    async def search(self, query: str, max_results: int = 5) -> str:
        """
        Search emails using Gmail query syntax.
        Returns: subject, sender, date, snippet for each result.
        Read-only — never sends or modifies email.
        """
```

Gmail API setup:
- Same Google Cloud project, enable Gmail API
- Scope: `https://www.googleapis.com/auth/gmail.readonly`

### 9. `google_auth.py` — OAuth Token Management

```python
class GoogleAuth:
    def get_credentials(self) -> Credentials:
        """
        Load saved token from data/google_token.json.
        If expired, refresh. If missing, run OAuth flow
        (one-time interactive setup).
        Returns google.oauth2.credentials.Credentials.
        """
```

### 10. `main.py` — FastAPI App

```python
app = FastAPI()

@app.on_event("startup")
async def startup():
    # Init SQLite databases
    # Start APScheduler
    # Verify Signal connection

@app.post("/webhook")
async def signal_webhook(payload: dict):
    """
    Called by signal-cli-rest-api when a message arrives.
    Payload contains sender number and message text.

    1. Verify sender is owner
    2. Save incoming message to history
    3. Call brain.think(message)
    4. Send response via signal_client
    5. Save response to history
    """

@app.get("/health")
async def health():
    return {"status": "ok"}
```

---

## Docker Setup

### `docker-compose.yml`

```yaml
services:
  signal-cli:
    image: bbernhard/signal-cli-rest-api
    container_name: signal-cli
    ports:
      - "8080:8080"
    volumes:
      - ./data/signal-cli:/home/.local/share/signal-cli
    environment:
      - MODE=json-rpc
    restart: unless-stopped

  companion:
    build: .
    container_name: companion
    ports:
      - "8000:8000"
    volumes:
      - ./data:/app/data
      - ./.env:/app/.env
    depends_on:
      - signal-cli
    restart: unless-stopped
```

### `Dockerfile`

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY pyproject.toml .
RUN pip install .
COPY src/ src/
CMD ["uvicorn", "companion.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

## Signal Registration (One-Time Setup)

This is the critical first step. You need a phone number registered with Signal.

1. Get a phone number (Google Voice works, or a cheap prepaid SIM)
2. Start signal-cli container: `docker-compose up signal-cli`
3. Register the number:
   ```bash
   # Request verification code via SMS
   curl -X POST "http://localhost:8080/v1/register/<PHONE_NUMBER>"

   # Verify with the code you receive
   curl -X POST "http://localhost:8080/v1/register/<PHONE_NUMBER>/verify/<CODE>"
   ```
4. Configure webhook for incoming messages:
   ```bash
   # Tell signal-cli to POST incoming messages to our app
   # This is configured via the signal-cli-rest-api settings
   ```
5. Test by sending a message from your phone to the companion's number

**Important**: The phone number must NOT already be registered with Signal on another device. Use a dedicated number.

---

## Google API Setup (One-Time)

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create or select a project
3. Enable **Google Calendar API** and **Gmail API**
4. Create OAuth 2.0 credentials (Desktop App type)
5. Download `credentials.json` to project root
6. On first run, the app will open a browser for OAuth consent
7. Token is saved to `data/google_token.json` for future use

Scopes needed:
- `https://www.googleapis.com/auth/calendar.readonly`
- `https://www.googleapis.com/auth/gmail.readonly`

---

## Dependencies (`pyproject.toml`)

```toml
[project]
name = "companion"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = [
    "fastapi>=0.115.0",
    "uvicorn[standard]>=0.30.0",
    "httpx>=0.27.0",
    "anthropic>=0.40.0",
    "apscheduler>=3.10.0",
    "google-auth>=2.34.0",
    "google-auth-oauthlib>=1.2.0",
    "google-api-python-client>=2.150.0",
    "pydantic-settings>=2.5.0",
    "aiosqlite>=0.20.0",
]

[build-system]
requires = ["setuptools>=75.0"]
build-backend = "setuptools.build_meta"

[tool.setuptools.packages.find]
where = ["src"]
```

---

## `.env.example`

```bash
# Signal
SIGNAL_API_URL=http://signal-cli:8080
SIGNAL_PHONE_NUMBER=+1XXXXXXXXXX
OWNER_PHONE_NUMBER=+1XXXXXXXXXX

# Claude
ANTHROPIC_API_KEY=sk-ant-...
CLAUDE_MODEL=claude-haiku-4-5-20251001

# Google
GOOGLE_CREDENTIALS_PATH=credentials.json
GOOGLE_TOKEN_PATH=data/google_token.json

# App
DB_PATH=data/conversations.db
SCHEDULER_DB_PATH=data/scheduler.db
TIMEZONE=America/New_York
```

---

## Implementation Phases

### Phase 1: Signal Echo Bot
**Goal**: Send a text, get a text back. Prove the Signal pipeline works.

1. Set up `docker-compose.yml` with signal-cli-rest-api
2. Register a phone number with Signal
3. Implement `config.py` and `signal_client.py`
4. Implement `main.py` with a simple webhook that echoes messages back
5. Test: text the number, get your message echoed back

**Done when**: You can text the companion's number and get a reply.

### Phase 2: Claude Brain
**Goal**: Messages go through Claude and you get intelligent replies.

1. Implement `memory.py` (SQLite conversation storage)
2. Implement `brain.py` (Claude API with system prompt, no tools yet)
3. Wire webhook → brain → signal response
4. Test: have a basic conversation

**Done when**: You can have a multi-turn conversation via Signal.

### Phase 3: Google Calendar + Gmail
**Goal**: Companion knows your schedule and can search your email.

1. Implement `google_auth.py` (OAuth flow + token refresh)
2. Implement `calendar.py` (get today's events, upcoming events)
3. Implement `gmail.py` (search emails)
4. Implement `tools.py` with calendar and email tool definitions
5. Update `brain.py` to use tool calling loop
6. Test: "what's on my calendar today?" / "any emails from X?"

**Done when**: Companion answers calendar and email questions accurately.

### Phase 4: Scheduled Messages
**Goal**: "Text me at 9am with my schedule" works.

1. Implement `scheduler.py` (APScheduler with SQLite job store)
2. Add schedule_message, list_scheduled_messages, cancel_scheduled_message tools
3. Wire scheduler callbacks → brain.proactive_message() → signal_client
4. Add default evening heads-up job
5. Test: schedule a message 2 minutes from now, verify it arrives

**Done when**: Scheduled and recurring messages fire reliably.

### Phase 5: Polish + Resilience
**Goal**: Runs reliably 24/7.

1. Add health check endpoint
2. Handle signal-cli disconnections / reconnections
3. Add conversation history pruning (keep last N days in active memory)
4. Add error handling — if Claude API fails, send "brain fog, try again in a sec"
5. Containerize the companion app (Dockerfile)
6. Test: restart Docker, verify everything recovers

**Done when**: System survives restarts and runs unattended.

---

## Future Enhancements (Post-MVP)

- **Two-way scheduling**: "Move my 2pm to 3pm" (Calendar write access)
- **Location awareness**: Weather, commute alerts via location API
- **Mood tracking**: Companion notices patterns in your messages
- **Voice notes**: Process Signal voice messages via Whisper
- **Multiple models**: Route simple replies through local Llama, complex through Claude
- **Web dashboard**: View conversation history, manage schedules
- **Contacts context**: "Remind me to text Sarah" — knows your contacts
