---
name: fastmail
description: Fastmail IMAP/SMTP/CalDAV integration for OpenClaw. Use when you want to (1) check unread email, (2) send email, (3) list today’s calendar events from a Fastmail CalDAV calendar, or (4) create/delete events. Includes bundled CLI scripts and a credentials template.
---

# Fastmail

Use the bundled scripts in `scripts/` to integrate Fastmail with OpenClaw via the `exec` tool.

## Setup (one-time)

1) Create a Fastmail **app password** (Fastmail settings → Password & Security → App passwords).

2) Create credentials file:

- Path: `~/.config/fastmail/credentials.json`
- Template: `references/credentials.template.json`

```bash
mkdir -p ~/.config/fastmail
cp references/credentials.template.json ~/.config/fastmail/credentials.json
$EDITOR ~/.config/fastmail/credentials.json
chmod 600 ~/.config/fastmail/credentials.json
```

## Quick commands

All scripts print human output by default; most support `--json` for automation.

### Check unread email (IMAP)

```bash
python3 scripts/fastmail_imap_check --limit 20 --json
```

### Send an email (SMTP)

```bash
python3 scripts/fastmail_smtp_send \
  --to someone@example.com \
  --subject "Hello" \
  --body "Sent from OpenClaw"
```

### List events for a date (CalDAV)

```bash
python3 scripts/fastmail_caldav_list_events \
  --calendar "Work" \
  --date 2026-02-03 \
  --tz Europe/London \
  --json
```

### Create an event (CalDAV)

```bash
python3 scripts/fastmail_caldav_event_create \
  --start "2026-02-03T10:00+00:00" \
  --end   "2026-02-03T10:30+00:00" \
  --summary "Test meeting" \
  --json
```

### Delete an event (CalDAV)

```bash
python3 scripts/fastmail_caldav_event_delete \
  --url "https://caldav.fastmail.com/dav/.../<UID>.ics" \
  --json
```

## Using from OpenClaw

Typical pattern:

- Use `exec` to run a script.
- Parse the JSON output.
- Take an action (send a message, schedule a cron reminder, etc.).

Example (agent logic):

1) `exec`: `python3 scripts/fastmail_caldav_list_events --calendar "Work" --date <YYYY-MM-DD> --tz Europe/London --json`
2) Schedule one-shot cron jobs 10 minutes before timed events.
3) When the cron fires, send a Telegram message.

## Notes / gotchas

- Keep `~/.config/fastmail/credentials.json` private (`chmod 600`).
- Avoid logging credentials or pasting app passwords into chat.
- `fastmail_caldav_list_events` attempts CalDAV discovery and returns event links extracted from LOCATION/DESCRIPTION/URL.
