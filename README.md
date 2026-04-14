# Companion

An AI companion that texts you throughout the day via Signal, powered by Claude. It has access to your Google Calendar and Gmail, maintains conversation memory, and can schedule proactive messages on your behalf.

## How It Works

You text your companion on Signal like a normal contact. It replies with context — it knows your calendar, recent emails, and past conversations. You can also ask it to text you at specific times about specific things.

```
You (9:02 AM):   "good morning"
Companion:       "morning. you've got 3 meetings today, first one's
                  the networking sync at 10. easy morning til then."

You (1:15 PM):   "text me at 9am every weekday with my schedule"
Companion:       "done — 9am weekdays, schedule rundown."

Companion (6 PM): "heads up — 8:30am design review tomorrow with
                   the hypershift team. might wanna prep tonight."
```

## Stack

- **Messaging**: Signal via [signal-cli-rest-api](https://github.com/bbernhard/signal-cli-rest-api) (Docker)
- **AI**: Claude API (Haiku 4.5 for cost efficiency, upgradeable to Sonnet/Opus)
- **Scheduling**: APScheduler with SQLite job store
- **Memory**: SQLite for conversation history + user preferences
- **Context**: Google Calendar API + Gmail API (read-only)
- **Runtime**: Python 3.12+ / FastAPI / uvicorn

## Quick Start

See [PLAN.md](PLAN.md) for full implementation plan and setup instructions.

## License

MIT
