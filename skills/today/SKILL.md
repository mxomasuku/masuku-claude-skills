---
name: today
description: "Generate a real-time daily status check — pulls today's remaining Google Calendar events, recent Gmail needing action, Slack threads needing attention, and unread iMessages into one scannable rundown. Trigger this skill whenever the user says 'today', 'what's today', 'give me today', 'status check', 'what's going on', 'catch me up', 'what did I miss', 'what's happening', 'sitrep', or anything similar that asks for a summary of their current day. Also trigger on shorter phrasings like 'now', 'right now', 'check in', or just the literal word 'today' used as a command. The user has an erratic schedule, so this skill always re-checks the current date/time rather than assuming."
---

# Today

**Purpose:** Real-time status check. Pulls remaining calendar events, actionable emails, Slack threads, and unread iMessages into one scannable brief. Covers the current day from now forward — not a recap, not a plan, just what's live right now.

**Inputs:** None from the user. Current time and 12-hour lookback window are fetched automatically via bash.

**Outputs:** Plain-text brief in chat with four sections — `CALENDAR (remaining)`, `EMAILS (last 12h)`, `SLACK (last 12h)`, `IMESSAGES (unread)`. Only items that passed the noise filter appear in the counts.

**Failure cases:**
- Connector not installed → section replaced with `[SOURCE] — connector not available`, rest of brief still builds
- Auth expired → surfaced inline per source, rest of brief continues
- Slack rate-limited → noted and skipped, no retry loop

**Example output:**
```
It's Wednesday 14:32. Today is Wednesday, 30 Apr 2026.
You have 2 events remaining, 3 emails, 1 Slack thread, 0 iMessages to handle.

CALENDAR (remaining)
15:00–16:00  Sync with Trogern · Work
18:00–18:30  Call — Loodabeats review · Personal

EMAILS (last 12h)
Tatenda M — Re: Invoice #047 · work
   Asking if the revised total includes VAT — needs a reply before EOD.

Upwork — New message from client · personal [opened]
   Client responded to your proposal on the React dashboard job, wants a quick call.

Dev Alerts — Build failed on staging · work
   FYI: CI pipeline failed, no action needed from you (auto-retried and passed).

SLACK (last 12h)
Rudo — #general
   Asked if you're joining the Friday retro — no reply yet.
```

---

The user operates multiple Google accounts but has set up aggregation — calendars are shared into and emails forward into the **primary account**. So one Google Calendar connector and one Gmail connector see everything. Don't try to call multiple calendar/gmail tools per account.

## How this differs from the "tomorrow" skill

- **Calendar**: Shows today's events from the current time forward (past events are omitted — the user already lived through them).
- **Gmail/Slack**: 12-hour lookback window instead of 48 hours. The user is checking in during the day, not prepping for the next one.
- **iMessages**: Unread only. No deep-dive into key contacts — this is a real-time pulse check, not a next-day prep.

## Workflow

Execute these six steps in order. Don't skip step 1 even if you think you know the date — the user's schedule is erratic and a wrong anchor breaks the whole brief.

### Step 1 — Anchor on time

Run a bash command to get the current date, time, and weekday in the user's timezone. Also compute the ISO timestamp for 12 hours ago (used by Gmail and Slack steps).

```bash
TZ=Africa/Harare date +"now: %A %Y-%m-%d %H:%M %Z"
TZ=Africa/Harare date -d "12 hours ago" +"%Y-%m-%dT%H:%M:%S%z"
TZ=Africa/Harare date -d "12 hours ago" +"%s"
```

Hold these values. You'll use them for the calendar query window, Slack/Gmail time filters, and the brief's opening line.

### Step 2 — Pull calendar events for the rest of today

Use the Google Calendar tool to list events for today's date in the user's timezone. The query window is **now to 23:59 of today's date**.

Because the user has shared all calendars into the primary account, a single call against the primary account's calendar list should return everything. If the calendar tool exposes a "list calendars" or similar discovery call, use it once to confirm which calendars are visible — then query events across all of them, not just `primary`.

For each event, capture: start time, end time, title, location (if any), attendees count (if useful), and which calendar it came from.

Sort chronologically. All-day events go at the top.

### Step 3 — Pull action-needed Gmail from the last 12 hours (read or unread)

Use the Gmail tool to list messages received in the last **12 hours** (computed from the current time in step 1). The user's primary inbox aggregates all forwarded accounts.

**Important — catch opened-and-forgotten emails:** Do NOT limit to unread emails only. The user frequently opens emails on the fly and forgets to act on them. Pull **all** messages (read and unread) from the last 12 hours, then filter for actionability. Cap the pull at **20 threads** to stay token-efficient.

To determine whether a read email still needs action, check:
- Is the last message in the thread **from someone else** (i.e. the user hasn't replied)?
- Does it contain a question, request, deadline, or ask directed at the user?
- If the user already replied and the other party hasn't responded back, it's NOT actionable — skip it.

Filter out:
- Promotions (Gmail's Promotions tab category, marketing emails, newsletters the user is subscribed to)
- Automated notifications (CI/CD pipelines, GitHub notifications unless they're @-mentions or PR review requests, calendar invites already on the calendar, password resets, receipts, shipping updates, "your subscription will renew" notices, social media notifications)
- Anything that's just FYI with no implicit ask
- Threads where the user's reply is the most recent message (ball is in the other person's court)

Keep:
- Direct emails from real people that look like they need a reply or action
- Client/vendor emails about active projects
- Platform messages and proposal responses
- Anything where a human is waiting on the user and the user hasn't replied yet

For each kept email, surface:
- **From** (name + email if not obvious from name alone)
- **Subject**
- **Read/Unread** — tag read-but-unanswered emails with `[opened]` so the user knows these are things they saw but didn't act on
- **One-sentence summary** of what they need or what's required — written plainly, no fluff. If it's an FYI you're keeping anyway because it looks important, say "FYI:" up front.
- **Which inbox** it landed in if that's evident from the To: address — this matters because the user wears different hats per account.

If the inbox is genuinely empty of action items, say so directly. Don't manufacture significance.

### Step 4 — Pull Slack threads needing attention (including opened-and-forgotten)

Use the Slack `slack_search_public_and_private` tool to find recent messages directed at the user or in channels where the user is active. Search for messages from the last 12 hours that need attention.

**Important — catch opened-and-forgotten threads:** The user frequently opens Slack messages, reads them, and forgets to respond. Don't assume "seen = handled." A thread needs surfacing if someone is waiting on the user regardless of whether the user has viewed it.

Strategy:
1. Search for direct mentions and DMs first: `to:me` with `after` set to the 12-hour-ago Unix timestamp from step 1, sorted by timestamp descending.
2. If the first search returns results with threads, note them. Don't chase every thread — only surface ones where someone is waiting on the user or where there's an actionable ask.
3. For threads the user has read or even partially replied to: check if the **latest message in the thread** is from someone else with an unanswered question or ask. If so, it's actionable. Cap at **15 threads** to stay token-efficient.

Filter out:
- Bot messages, automated alerts, CI/CD notifications, app integrations posting status updates
- General chatter in large channels where the user wasn't mentioned or addressed
- Threads where the user's reply is the final message (ball is in the other person's court)

Keep:
- DMs from real people with an ask or question the user hasn't answered
- @-mentions in channels where someone is waiting on the user
- Threads where the user was tagged and hasn't replied (or replied but someone followed up with a new ask)

For each kept Slack item, surface:
- **From** (display name)
- **Channel or DM** (channel name, or "DM" for direct messages)
- **[opened]** tag if the user has been active in the thread but the last message is someone else's unanswered ask
- **One-sentence summary** of what they need or what's being discussed

If there's nothing actionable, say so directly.

### Step 5 — Pull unread iMessages

Use `get_unread_imessages` (limit: 20) to grab anything genuinely unread. No deep-dive into key contacts — this is a real-time pulse check.

Filter out:
- Spam, marketing, or OTP/verification codes
- Group chats with no direct ask to the user
- Automated messages from services

Keep:
- Messages from real contacts that contain a question, request, or need a reply
- Messages about active business matters
- Personal messages that look like they're waiting on a response

For each kept iMessage, surface:
- **From** (contact name or number)
- **One-sentence summary** of what they need or said

If there are no iMessages worth surfacing, say so directly.

### Step 6 — Assemble the brief

Output format. Keep it tight:

```
It's [Day] [HH:MM]. Today is [Day, DD Mon YYYY].
You have [N] events remaining, [M] emails, [S] Slack threads, [I] iMessages to handle.

CALENDAR (remaining)
[HH:MM–HH:MM] [Title] · [calendar] [· location if any]
[HH:MM–HH:MM] [Title] · [calendar]
...

EMAILS (last 12h)
[From] — [Subject] [· inbox] [opened]
   [one-sentence summary of the ask]

[From] — [Subject] [· inbox]
   [one-sentence summary of the ask]
...

SLACK (last 12h)
[From] — [#channel or DM] [opened]
   [one-sentence summary of the ask]

[From] — [#channel or DM]
   [one-sentence summary of the ask]
...

IMESSAGES (unread)
[From]
   [one-sentence summary]

[From]
   [one-sentence summary]
...
```

Rules for the brief:

- Opening line is one sentence. Counts only — no commentary.
- Use 24-hour time.
- The `[opened]` tag appears on items the user has already seen/read but hasn't acted on. This is the key signal — it tells the user "you saw this and forgot." Unread items have no tag (absence = new).
- Calendar section header says "(remaining)" to make clear past events are excluded.
- Emails and Slack section headers say "(last 12h)" to make the window explicit.
- iMessages section header says "(unread)" to make the scope explicit.
- If there are zero remaining events, write `CALENDAR (remaining) — clear` on one line.
- If there are zero emails worth surfacing, write `EMAILS (last 12h) — nothing waiting` on one line.
- If there are zero Slack threads worth surfacing, write `SLACK (last 12h) — nothing waiting` on one line.
- If there are zero iMessages worth surfacing, write `IMESSAGES (unread) — nothing waiting` on one line.
- The counts in the opening line should only reflect items that made it through filtering. If all emails were noise and got filtered, the count is 0.
- Don't bold things, don't use emoji, don't add closing pleasantries. The user wants a scan, not a chat.
- Don't summarise the summary at the end. The brief is the output.

## Edge cases

- **Tool not connected**: If any connector (calendar, gmail, slack, imessages) isn't available in this session, don't throw the whole brief away. Still build from the sources that ARE available. Note the missing section with `[SOURCE] — connector not available` instead of the section content.
- **Auth expired**: If a tool returns an auth error, surface it directly for that source and continue building the rest of the brief. Tell the user which connector needs reconnecting.
- **All-day events**: Show as `all-day  [Title] · [calendar]` at the top of CALENDAR before timed events. Only include if the all-day event spans today.
- **Recurring meetings with no agenda change**: Just list them like any other event. Don't try to be clever about deduplication unless they're truly duplicate entries from different shared calendars showing the same event — in that case, show once and note `(also on [other calendar])`.
- **Slack rate limits or empty workspace**: If Slack search returns nothing or errors, note it and move on. Don't retry more than once.
- **iMessage tool unavailable on non-Mac sessions**: The iMessage connector may not always be available. If it errors or isn't connected, skip with `IMESSAGES (unread) — connector not available` and build the rest.
- **Early morning check (before ~06:00)**: If the user checks before 6 AM, the 12-hour lookback still covers the previous evening. This is fine — no special handling needed.
- **Late night check (after ~22:00)**: Most of the day's events will have passed. The calendar section may be empty or near-empty. That's correct behaviour — show what's left, don't show what's done.
