---
name: deadline
description: >
  Quick-log deadlines to Google Calendar with smart reminders. Trigger this skill
  whenever the user types '/deadline' followed by a date and task description —
  e.g. '/deadline 24 May Submit Assignment', '/deadline 12 April 1300hrs meeting
  with Tatenda', '/deadline set a meeting for Friday'. Also trigger when the user
  says 'log a deadline', 'add a deadline', 'deadline reminder', or any phrasing
  that combines a due date with a task they need to get done. Even casual inputs
  like '/deadline Friday standup' or '/deadline tomorrow submit report' should
  activate this skill. If it smells like a deadline, use this skill.
---

# Deadline Logger

**Purpose:** Log a deadline to Google Calendar in one command. Parses natural-language input, creates the event, and auto-calculates a smart reminder — no forms, no fuss.

**Inputs:** A natural-language string with a date, optional time, and title. Examples: `/deadline 24 May Submit Assignment`, `/deadline tomorrow 9am call with the team`, `/deadline Friday standup`.

**Outputs:** Two Google Calendar events — the deadline (tomato red) and a reminder event (tangerine orange) — plus a confirmation message in chat.

**Failure cases:**
- No date found → asks for clarification, creates nothing
- Past date detected → warns the user before creating anything
- Ambiguous input (e.g. `/deadline do the thing`) → asks when it's due

**Example output:**
```
Deadline logged!
Submit Assignment — Sunday 24 May 2026, 09:00–10:00 SAST
Reminder set for Saturday 23 May at 09:00
(No time specified — defaulted to 09:00)
```

---

Log deadlines fast and get them onto Google Calendar with a smart reminder — so
you never miss a due date, meeting, or deliverable.

The user types something like:

- `/deadline 24 May Submit Assignment`
- `/deadline 12 April 1300hrs meeting with Tatenda`
- `/deadline set a meeting for Friday`
- `/deadline tomorrow 9am call with the team`

And you parse it, create the calendar event, calculate the right reminder, and
confirm — all in one shot.

---

## Workflow

### Step 1: Parse the user's input

Extract three things from the user's message:

1. **Date** — the target date (e.g. "24 May", "Friday", "tomorrow", "12 April")
2. **Time** — if provided (e.g. "1300hrs", "9am", "2:30 PM"). If no time is
   given, default to **09:00** (start of business day).
3. **Title** — everything that isn't the date or time becomes the event title
   (e.g. "Submit Assignment", "meeting with Tatenda").

**Date resolution rules:**

- Relative dates like "tomorrow", "Friday", "next Monday" are resolved from
  today's date. Always check the current date first using bash (`date`) so you
  don't guess wrong.
- If the user says a day of the week (e.g. "Friday") without "next" or "this",
  interpret it as the *upcoming* occurrence of that day. If today IS that day,
  treat it as today.
- If a month + day is given without a year (e.g. "24 May"), assume the next
  upcoming occurrence. If that date has already passed this year, use next year.
- If the input is vague or ambiguous, ask the user to clarify before creating
  the event. Don't guess.

**Time resolution rules:**

- Accept formats like "1300hrs", "1pm", "2:30 PM", "9am", "14:00".
- If no time is specified, default to **09:00** in the user's timezone.
- Events are created with a **1-hour duration** by default (e.g. 09:00–10:00).

**Timezone:** Use `Africa/Johannesburg` (SAST, UTC+2) as the default timezone.
Always pass this in the `timeZone` field.

### Step 2: Create the Google Calendar event

Use the Google Calendar `create_event` tool with:

- `summary`: the parsed title
- `startTime`: ISO 8601 datetime string (e.g. `2026-05-24T09:00:00`)
- `endTime`: start time + 1 hour
- `timeZone`: `Africa/Johannesburg`
- `description`: include the original raw input from the user so there's a
  record of exactly what was typed, e.g.
  `"Logged via /deadline: 24 May Submit Assignment"`
- `colorId`: `"11"` (Tomato red — deadlines should stand out)

### Step 3: Calculate the smart reminder

Determine how far away the deadline is from *right now*, then set the reminder:

| Time until deadline      | Reminder set at               |
|--------------------------|-------------------------------|
| ≥ 48 hours               | 24 hours before               |
| ≥ 24 hours but < 48 hrs  | 12 hours before               |
| ≥ 2 hours but < 24 hrs   | Half the remaining time       |
| < 2 hours                | 30 minutes before             |

**How to set the reminder:** Google Calendar's `create_event` tool doesn't
support custom reminder overrides directly. Instead, create a *second* calendar
event that acts as the reminder:

- `summary`: `⏰ REMINDER: [original title]`
- `startTime` / `endTime`: set to the calculated reminder time (15-min block)
- `timeZone`: `Africa/Johannesburg`
- `description`: `"Reminder: [original title] is due at [deadline time]. Logged via /deadline."`
- `colorId`: `"6"` (Tangerine orange — visible but distinct from the deadline)

### Step 4: Confirm to the user

Reply with a clear, concise confirmation. Include:

- The event title
- The date and time (formatted naturally, e.g. "Sunday 24 May 2026 at 09:00")
- When the reminder is set for
- A note if you had to make assumptions (e.g. "No time specified — I used 09:00 as the default")

Keep it short. Something like:

> **Deadline logged!**
> 📅 *Submit Assignment* — Sunday 24 May 2026, 09:00–10:00 SAST
> ⏰ Reminder set for Saturday 23 May at 09:00
> *(No time specified — defaulted to 09:00)*

---

## Rules

- Never create an event without successfully parsing a date. If the input is
  too vague (e.g. `/deadline do the thing`), ask the user when it's due.
- Always confirm the current date/time via bash before calculating anything —
  don't rely on assumptions about what day it is.
- Don't ask unnecessary clarifying questions. If the input is clear enough to
  parse, just do it. The whole point of `/deadline` is speed.
- If the deadline is in the past, tell the user and ask if they meant a
  different date rather than silently creating a past event.
