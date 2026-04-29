# masuku-claude-skills

A collection of Claude Code skills for daily productivity — daily briefs, deadline logging, and a framework for building new skills.

---

## Skills

### [`today`](skills/today/SKILL.md)
**Real-time daily status check**

Pulls everything you need to know about the current day into one scannable brief: remaining calendar events, Gmail threads needing action (read *and* unread — it catches the "saw it, forgot it" emails), Slack threads with open asks, and unread iMessages.

| | |
|---|---|
| **Trigger** | `today`, `sitrep`, `catch me up`, `what did I miss`, `status check` |
| **MCP connections** | Google Calendar, Gmail, Slack, iMessage |
| **Output** | Plain-text brief in the chat |

---

### [`tomorrow`](skills/tomorrow/SKILL.md)
**Next-day planning brief**

Builds a forward-looking rundown of tomorrow: all calendar events plus Gmail threads from the last 36 hours that need attention before the day starts. Lighter than `today` — no Slack or iMessages, just schedule and inbox.

| | |
|---|---|
| **Trigger** | `tomorrow`, `tmr`, `daily brief`, `what's my day look like` |
| **MCP connections** | Google Calendar, Gmail |
| **Output** | Plain-text brief in the chat |

---

### [`deadline`](skills/deadline/SKILL.md)
**Fast deadline logging with smart reminders**

Takes a natural-language deadline (`/deadline Friday 2pm Submit Report`) and creates two Google Calendar events: the deadline itself (tomato red) and a smart reminder (tangerine orange) timed based on how far away the deadline is. No friction, no forms.

| | |
|---|---|
| **Trigger** | `/deadline [date] [time?] [title]` |
| **MCP connections** | Google Calendar |
| **Output** | Confirmation in chat + two calendar events created |

**Reminder logic:**

| Time until deadline | Reminder fires |
|---|---|
| ≥ 48 hours | 24 hours before |
| 24–48 hours | 12 hours before |
| 2–24 hours | Half the remaining time |
| < 2 hours | 30 minutes before |

---

### [`dbs-framework`](skills/dbs-framework/SKILL.md)
**Skill architecture framework**

A meta-skill for building new skills. Uses the DBS (Direction, Blueprints, Solutions) framework to think through skill structure before writing any files. Direction = the workflow file, Blueprints = business-specific knowledge, Solutions = precision scripts.

| | |
|---|---|
| **Trigger** | `new skill`, `build a skill`, `DBS`, `direction blueprints solutions` |
| **MCP connections** | None |
| **Output** | Guided skill architecture session + generated skill files |

> Framework by [AI Foundations](https://aifoundations.io/resources/the-dbs-framework-skill). Included here for convenience — all credit to the original authors.

---

## Installation

**Option A — Copy a single skill**

1. Find the skill folder you want (e.g. `skills/deadline/`)
2. Copy the folder into your Claude Code skills directory:
   ```
   ~/.claude/skills/deadline/
   ```
3. Restart Claude Code or reload skills

**Option B — Clone the whole repo**

```bash
git clone https://github.com/mxomasuku/masuku-claude-skills.git
cd masuku-claude-skills

# Copy skills into your Claude skills directory
cp -r skills/* ~/.claude/skills/
```

**Option C — Use specific skills via a plugin**

Drop the skill folder into your existing Claude Code plugin's `skills/` directory following the standard plugin structure.

---

## MCP Setup

Skills that require MCP connections won't work without the connectors installed. Here's what each skill needs:

| Skill | Connectors needed |
|---|---|
| `today` | Google Calendar · Gmail · Slack · iMessage |
| `tomorrow` | Google Calendar · Gmail |
| `deadline` | Google Calendar |
| `dbs-framework` | — |

Install MCP connectors from the Claude Code plugin marketplace or configure them manually in your `settings.json`.

---

## Adapting for your setup

The `today` and `tomorrow` skills are built around a multi-account setup where calendars are shared and emails forward into a single primary account. If you run a simpler setup, remove the aggregation notes and adjust the Gmail/Calendar queries in the SKILL.md to fit.

The `deadline` skill defaults to `Africa/Johannesburg` (SAST, UTC+2). Change the `timeZone` field in Step 2 to match your timezone.

---

## Adding a skill

Copy [`_template/SKILL.md`](_template/SKILL.md) into a new folder under `skills/` and fill it in. Every skill needs: purpose, inputs, outputs, failure cases, and a realistic example output — before the workflow starts. Keep the purpose to 1–2 lines.

---

## Structure

```
masuku-claude-skills/
├── README.md
├── _template/
│   └── SKILL.md        ← copy this when adding a new skill
└── skills/
    ├── today/
    │   └── SKILL.md
    ├── tomorrow/
    │   └── SKILL.md
    ├── deadline/
    │   └── SKILL.md
    └── dbs-framework/
        └── SKILL.md
```
