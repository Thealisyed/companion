# Ping — Claude Code Instructions

## What Is This

Ping is an AI companion that communicates via Signal, powered by Claude API. It has access to Google Calendar and Gmail for context, maintains conversation history in SQLite, and can schedule proactive messages.

## Implementation Guide

Read `PLAN.md` for the full architecture, component specs, and implementation phases. Build in phase order (1-5). Each phase has a clear "done when" criteria — verify it before moving on.

## Key Decisions

- **Messaging**: Signal via signal-cli-rest-api Docker container
- **AI Model**: Claude API (Haiku 4.5 default, configurable)
- **Personality**: Casual friend, lowercase texting style, brief by default, light humor
- **Proactive**: Semi-proactive — scheduled messages + evening heads-up about next day
- **Google Access**: Read-only (calendar.readonly + gmail.readonly scopes)
- **Storage**: SQLite for conversation history, preferences, and scheduler jobs
- **Framework**: FastAPI + uvicorn

## Code Conventions

- Python 3.12+, type hints everywhere
- async/await throughout (httpx for HTTP, aiosqlite for DB)
- pydantic-settings for configuration
- No classes where a module-level function will do — keep it simple
- Error messages sent to user should be casual ("brain fog, try again" not "Internal Server Error")
- All Google API calls should handle token refresh transparently

## Security

- Only respond to messages from `OWNER_PHONE_NUMBER` — reject all others silently
- Never send email content to anyone other than owner
- Google access is read-only by design
- `.env` and `data/` are gitignored

## Testing

- Use pytest + pytest-asyncio
- Mock the Claude API and Signal API in tests
- Test tool dispatch independently from the brain
- Integration test: full webhook → brain → response flow with mocked externals
