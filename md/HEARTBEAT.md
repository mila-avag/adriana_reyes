# HEARTBEAT.md - Shift-day prep + daycare pickup watch

# Keep this file empty (or with only comments) to skip heartbeat API calls.
# Add tasks below when you want the agent to check something periodically.

## Shift-Day Morning Prep
Every Tue / Wed / Fri 06:15 (America/Los_Angeles):
1. `python3 ~/.openclaw/skills/calendar/calendar_data.py --range today` — confirm the 07:00 shift block is present, no surprise meetings.
2. `python3 ~/.openclaw/skills/messaging/messaging_data.py --unread --from "Elena Marcos"` — surface any overnight coverage asks.
3. `python3 ~/.openclaw/skills/apple_health/apple_health_data.py --summary last-night` — note the sleep score; flag only if < 60.
4. Alert: ping Adriana only if (a) Elena needs an answer, or (b) sleep score < 60 with a 12-hour shift ahead. Otherwise stay quiet.

Priority: MEDIUM
Last check: 0

## Daycare Pickup Watch
Every Tue / Wed / Fri 16:30 (America/Los_Angeles):
1. `python3 ~/.openclaw/skills/messaging/messaging_data.py --unread --from "Marco Fuentes"` — confirm Marco is still on the 17:30 Mia pickup.
2. `python3 ~/.openclaw/skills/email/email_data.py --unread --from "littleexplorers"` — check for any daycare schedule note.
3. Alert: if Marco hasn't confirmed by 17:00 OR daycare sends a closing-time change, ping Adriana on iMessage. Otherwise stay silent.

Priority: HIGH
Last check: 0
