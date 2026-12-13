# Meetloop Architecture

## System boundary

Meetloop is a single Flask application backed by SQLite. It combines deterministic workflow logic with optional LLM extraction (Anthropic or Gemini) and a GitHub Issues integration. The UI is one static HTML page (`static/app.html`) that reads the URL and calls the JSON API.

```text
static/app.html  ──JSON──>  app.py (Flask routes)
                               │
                               ├──> extractor.py ──> cleaner.py, dates.py
                               │         └──────────> llm_extractor.py ──> Anthropic / Gemini
                               │
                               ├──> conflicts.py ──> llm_extractor.call_json()
                               │
                               ├──> poster.py ──> github.py ──> GitHub REST API (Issues)
                               │
                               ├──> reminders.py, digest.py
                               │
                               └──> db.py ──> SQLite (schema.sql)

scheduler.py (APScheduler, every 60 s) ──> reminders.run()
```

The model proposes structured meeting facts. Application code remains responsible for validation, date resolution and external side effects.

## Modules

| Module | Responsibility |
| --- | --- |
| `app.py` | `create_app()` factory, all routes, request validation, demo clock (`?now=`) |
| `config.py` | Dependency-free `.env` loader (real env vars win); provider, model, timeout, GitHub and base-URL settings |
| `cleaner.py` | Parses `Name: sentence` lines, speaker aliases, filler/stutter removal, self-corrections with a cleaning log |
| `dates.py` | Finds date phrases and resolves them against the meeting date |
| `extractor.py` | Rule-based extractor and the public `extract()` entry point (`auto` = LLM, falling back to rules) |
| `llm_extractor.py` | HTTP calls (urllib) to Anthropic or Gemini and verification of every model-proposed field |
| `conflicts.py` | Asks the LLM whether each new decision contradicts an earlier one |
| `poster.py`, `github.py` | Turns approved action items into GitHub issues, idempotently |
| `reminders.py`, `scheduler.py` | Due moments, reminder buckets and the background reminder job |
| `digest.py` | Weekly per-person digest and plain-text email preview |
| `db.py`, `schema.sql` | SQLite access (no ORM) and additive column migrations on start-up |

## Data model

`schema.sql` defines four tables:

- `meetings`: raw and cleaned transcript, cleaning log, meeting date, which extractor ran and why the LLM was not used.
- `items`: decisions and action items (split by `kind`) with topic, owner, deadline, raw deadline phrase, speaker, source quote, review flags, review status (`pending` / `approved` / `rejected`), GitHub issue number/URL, posting claim and `done_at`.
- `conflicts`: a new decision, the earlier decision it conflicts with, a reason and a severity.
- `reminders`: one row per fired reminder, unique per `(item_id, kind)`.

`db.init_app()` runs `schema.sql` (`CREATE TABLE IF NOT EXISTS`) and adds columns introduced after the first version to older databases.

## Data flow

1. `POST /api/extract` cleans the transcript and extracts candidate items. Missing or ambiguous owners/deadlines are flagged for review.
2. The meeting is saved and each new decision is compared with every earlier decision.
3. The user edits owners/deadlines and approves or rejects each item (`PATCH /api/items/<id>`).
4. `POST /api/meetings/<id>/confirm` posts approved action items as GitHub issues.
5. Approved, posted, not-done action items with a deadline get reminder events; the digest summarises them per person.

## Side-effect boundary

GitHub issue creation happens only from the confirm endpoint and only for approved action items. A per-item claim makes posting idempotent, so an already-posted item is never posted again and a double-click cannot create duplicates.

## Fallback

When no LLM key is set, `MEETLOOP_EXTRACTOR=rules` is used, or the LLM call fails, the rule-based extractor keeps the core workflow usable with reduced extraction coverage. Conflict detection needs the LLM and is skipped in that case, with the reason returned in the API response.
