# Meetloop Reminders

## Which items get reminders

Only action items that are approved, posted to GitHub, not marked done and have a deadline. Mark an item done or not done with `POST` / `DELETE /api/items/<id>/done`.

## Due moment and events

A deadline is a date, so its due moment is **09:00 local time** on that date.

| Event | Fires from |
| --- | --- |
| `h24` | 09:00 the day before |
| `h1` | 08:00 on the day |
| `overdue` | after 09:00 on the day |

Each `(item, kind)` event is logged once (a unique constraint in the `reminders` table). If the job was not running and a deadline has already passed, only the `overdue` event is logged, because a "due in 1 hour" notice would be stale.

Reminder events are recorded in the database and shown in the UI (`/reminders`, `GET /api/reminders`). They are not sent by email or chat.

## Background job

`scheduler.py` starts an APScheduler job that runs the reminder check every 60 seconds while `python app.py` is running. In debug mode it starts only in the serving process, not in the reloader's watcher. Set `MEETLOOP_SCHEDULER=off` to disable it; `POST /api/reminders/run` runs the check once on demand.

## Weekly digest

`GET /api/digest` builds, per owner, a 7-day view: overdue items, items due in the next 7 days, items done in the last 7 days, and approved decisions from meetings in the last 7 days. Items without an owner are grouped under "Unassigned". `GET /api/digest/<person>/preview` returns an email subject and plain-text body. This is a preview only; no outbound email integration exists.

## Demo time

The reminders and digest pages, and their APIs, accept a simulated `now` (a local date or time without a time zone), so deadline behaviour can be shown without waiting for real time:

```text
/reminders?now=2026-11-12T10:00
/digest?now=2026-11-12T10:00
```
