---
name: tomorrow
description: Generate a daily brief for tomorrow — pulls Google Calendar events and recent unread/action-needed Gmail into one scannable rundown. Trigger this skill whenever the user says "tomorrow", "what's tomorrow", "give me tomorrow", "daily brief", "rundown", "what does my day look like", or anything similar that asks for a forward-looking summary of their schedule and inbox. Also trigger on shorter phrasings like "tmr", "the run-down", or just the literal word "tomorrow" used as a command. The user has an erratic schedule, so this skill always re-checks the current date/time rather than assuming.
---

# Tomorrow

**Purpose:** Next-day planning brief. Pulls tomorrow's full calendar and action-needed Gmail from the last 36 hours into one clean scan — so you can prep the night before or first thing in the morning.

**Inputs:** None from the user. Current date and tomorrow's date are fetched automatically via bash.

**Outputs:** Plain-text brief in chat with two sections — `CALENDAR` (all of tomorrow's events) and `EMAILS` (threads from the last 36h that need a reply or action).

**Failure cases:**
- Either connector missing → stops completely and names which one is absent (doesn't half-build from one source)
- Auth expired → surfaces the error and stops, tells the user to reconnect

**Example output:**
```
It's Wednesday 22:10. Tomorrow is Thursday, 01 May 2026.
You have 3 events, 2 emails to handle.

CALENDAR
09:00–10:00  Standup · Work
13:00–14:00  Trogern check-in · Work · Zoom
17:00–17:30  Call with Rudo · Personal

EMAILS
Tatenda M — Invoice #047 follow-up · work
   Sent revised invoice, waiting on sign-off before Friday — needs a reply.

Upwork — Proposal shortlisted: React dashboard · personal
   Client shortlisted your proposal and left a question about your timeline.
```

---

The user operates multiple Google accounts but has set up aggregation — calendars are shared into and emails forward into the **primary account**. So one Google Calendar connector and one Gmail connector see everything. Don't try to call multiple calendar/gmail tools per account.

## Workflow

Execute these four steps in order. Don't skip step 1 even if you think you know the date — the user's schedule is erratic and a wrong anchor breaks the whole brief.

### Step 1 — Anchor on time

Run a bash command to get the current date, time, and weekday in the user's timezone. Compute tomorrow's date and weekday from that.

```bash
TZ=Africa/Harare date +"now: %A %Y-%m-%d %H:%M %Z"
TZ=Africa/Harare date -d "tomorrow" +"tomorrow: %A %Y-%m-%d"
```

Hold these values. You'll use them for the calendar query window and for the brief's opening line.

### Step 2 — Pull calendar events for tomorrow

Use the Google Calendar tool to list events for tomorrow's date in the user's timezone. The query window is **00:00 to 23:59 of tomorrow's date**.

Because the user has shared all calendars into the primary account, a single call against the primary account's calendar list should return everything. If the calendar tool exposes a "list calendars" or similar discovery call, use it once to confirm which calendars are visible — then query events across all of them, not just `primary`.

For each event, capture: start time, end time, title, location (if any), attendees count (if useful), and which calendar it came from.

Sort chronologically. All-day events go at the top.

### Step 3 — Pull action-needed Gmail from the last 36 hours

Use the Gmail tool to list messages received in the last **36 hours** (computed from the current time in step 1). The user's primary inbox aggregates all forwarded accounts.

Filter out:
- Promotions (Gmail's Promotions tab category, marketing emails, newsletters the user is subscribed to)
- Automated notifications (CI/CD pipelines, GitHub notifications unless they're @-mentions or PR review requests, calendar invites already on the calendar, password resets, receipts, shipping updates, "your subscription will renew" notices, social media notifications)
- Anything that's just FYI with no implicit ask

Keep:
- Direct emails from real people that look like they need a reply or action
- Client/vendor emails about active projects
- Platform messages and proposal responses
- Anything where a human is waiting on the user

For each kept email, surface:
- **From** (name + email if not obvious from name alone)
- **Subject**
- **One-sentence summary** of what they need or what's required — written plainly, no fluff. If it's an FYI you're keeping anyway because it looks important, say "FYI:" up front.
- **Which inbox** it landed in if that's evident from the To: address — this matters because the user wears different hats per account.

If the inbox is genuinely empty of action items, say so directly. Don't manufacture significance.

### Step 4 — Assemble the brief

Output format. Keep it tight:

```
It's [Day] [HH:MM]. Tomorrow is [Day, DD Mon].
You have [N] events, [M] emails to handle.

CALENDAR
[HH:MM–HH:MM] [Title] · [calendar] [· location if any]
[HH:MM–HH:MM] [Title] · [calendar]
...

EMAILS
[From] — [Subject] [· inbox]
   [one-sentence summary of the ask]

[From] — [Subject] [· inbox]
   [one-sentence summary of the ask]
...
```

Rules for the brief:

- Opening line is one sentence. Counts only — no commentary.
- Use 24-hour time.
- If there are zero events, write `CALENDAR — clear` on one line.
- If there are zero emails worth surfacing, write `EMAILS — nothing waiting` on one line.
- Don't bold things, don't use emoji, don't add closing pleasantries. The user wants a scan, not a chat.
- Don't summarise the summary at the end. The brief is the output.

## Hooks for later (don't implement yet)

The user plans to add tasks and Slack later. When those connectors come online, the opening line will extend to "[N] events, [M] emails, [T] tasks, [S] Slack threads" and new sections will append after EMAILS. For v1, leave them out entirely — don't add empty placeholders.

## Edge cases

- **Tool not connected**: If the calendar or gmail tool isn't available in this session, tell the user plainly which connector is missing and stop. Don't fabricate data, don't half-build the brief from one source while pretending the other is empty.
- **Auth expired**: If a tool returns an auth error, surface it directly and tell the user to reconnect.
- **Tomorrow is a weekend or holiday**: Build the brief anyway. The user's schedule doesn't respect weekends.
- **All-day events**: Show as `all-day  [Title] · [calendar]` at the top of CALENDAR before timed events.
- **Recurring meetings with no agenda change**: Just list them like any other event. Don't try to be clever about deduplication unless they're truly duplicate entries from different shared calendars showing the same event — in that case, show once and note `(also on [other calendar])`.
