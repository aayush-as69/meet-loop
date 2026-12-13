# Meetloop

**A meeting-to-execution agent: turn messy meeting transcripts into reviewed decisions, owned action items and GitHub issues you can track.**

![Python](https://img.shields.io/badge/python-3.10%2B-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.x-000000?logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-3-003B57?logo=sqlite&logoColor=white)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

## Table of contents

- [Overview](#overview)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Architecture](#architecture)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [Usage](#usage)
- [API reference](#api-reference)
- [Testing](#testing)
- [Deployment](#deployment)
- [Security](#security)
- [Project structure](#project-structure)
- [Documentation](#documentation)
- [Project status](#project-status)
- [License](#license)

## Overview

Meetloop takes a meeting transcript (pasted, dictated into the text box with a voice-typing tool, or uploaded as a `.txt` / `.vtt` file), cleans it, and extracts **decisions** and **action items** with owners and deadlines. It remembers earlier decisions, flags new ones that contradict them, and creates GitHub issues only for action items a person has approved. Approved, posted items then get deadline reminders and a weekly per-person digest.

It is built for spoken input: filler words, digressions and self-corrections ("Friday, no wait, Thursday") are treated as normal meeting data.

> **Design principle:** the model proposes structured facts; deterministic application code verifies quotes, owners and dates, and controls every side effect. Nothing reaches GitHub until a human confirms it.

## Features

| Area | What it does |
| --- | --- |
| Ingestion | Paste or dictate into the text box, or drop a `.txt` / `.vtt` file (WebVTT captions are converted to `Name: sentence` lines in the browser). 1 MB request limit. |
| Cleaning | Removes fillers and stutters and applies self-corrections; every correction is recorded in a cleaning log. |
| Extraction | Decisions (with a short `topic` label) and action items with owner, deadline, speaker and source quote. |
| Verification | LLM output is checked in code: the source quote must exist in the transcript, the owner must be supported by the cited lines, and deadlines are re-resolved from the words actually said. |
| Review flags | Missing or ambiguous owners/deadlines are never guessed; the item is marked `needs_review` with reasons. |
| Dates | Relative dates ("next Friday") are resolved against the meeting date in application code. |
| Offline fallback | A rule-based extractor runs when no LLM key is set, when `MEETLOOP_EXTRACTOR=rules`, or when the LLM call fails. |
| Decision memory | Every decision is stored and compared with earlier ones (LLM only). Conflicts are saved with a reason and a `low` / `medium` / `high` severity. |
| Human review | Edit owner and deadline, and approve or reject each item, before anything is posted. |
| GitHub issues | "Confirm & Post" creates one issue per approved action item. Posting is idempotent and safe against double-clicks. |
| Reminders | A background job (every 60 s) logs 24-hour, 1-hour and overdue reminder events for approved, posted, not-done items. |
| Weekly digest | Per-person summary (overdue, due in 7 days, done in 7 days, new decisions) with a plain-text email preview. No email is sent. |
| Demo clock | `?now=YYYY-MM-DDTHH:MM` on the reminders and digest pages/APIs simulates any moment. |

## Tech stack

| Layer | Technology |
| --- | --- |
| Backend | Python 3.10+, [Flask](https://flask.palletsprojects.com/) `>=3.0` |
| Scheduler | [APScheduler](https://apscheduler.readthedocs.io/) `>=3.10,<4` (background reminder job) |
| Database | SQLite via the standard-library `sqlite3` module (no ORM) |
| LLM | Anthropic Messages API or Google Gemini `generateContent`, called with `urllib` (no SDK) |
| GitHub | GitHub REST API (Issues), called with `urllib` |
| Frontend | A single HTML page (`static/app.html`) with vanilla JavaScript and Tailwind CSS from its CDN |
| Tests | Standard-library `unittest`, with network calls mocked |

## Architecture

```mermaid
flowchart LR
    UI["static/app.html<br/>(single-page UI)"] -->|JSON API| APP["app.py<br/>Flask routes"]
    APP --> EX["extractor.py<br/>auto: LLM, fallback to rules"]
    EX --> CL["cleaner.py + dates.py<br/>cleaning, date resolution"]
    EX --> LLM["llm_extractor.py<br/>Anthropic / Gemini + verification"]
    APP --> CF["conflicts.py<br/>check vs earlier decisions"]
    CF --> LLM
    APP --> PO["poster.py + github.py<br/>approved items to issues"]
    APP --> RD["reminders.py + digest.py"]
    SCH["scheduler.py<br/>APScheduler, every 60 s"] --> RD
    APP --> DB[("SQLite<br/>db.py + schema.sql")]
    CF --> DB
    PO --> DB
    RD --> DB
    PO -->|REST| GH["GitHub Issues"]
```

Flow for one meeting:

1. `POST /api/extract` cleans the transcript and extracts items (LLM with rule-based fallback).
2. The meeting and its items are saved; each new decision is checked against earlier decisions.
3. The user edits owners/deadlines and approves or rejects items in the UI.
4. `POST /api/meetings/<id>/confirm` posts approved action items as GitHub issues.
5. The scheduler logs reminder events; the digest summarises posted items per person.

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for details.

## Getting started

### Prerequisites

- Python 3.10 or newer (the code uses `X | None` type hints)
- Optional: an Anthropic or Gemini API key for LLM extraction and conflict checks
- Optional: a GitHub token with **Issues: read & write** on a test repository, for posting

### Install

```bash
git clone https://github.com/aayush-as69/meet-loop.git
cd meet-loop
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### Configure

```bash
cp .env.example .env             # Windows: copy .env.example .env
```

Fill in the values you need (see [Configuration](#configuration)). The app reads `.env` itself with a small built-in loader; real environment variables always take precedence. Every integration is optional: with no keys the app runs on the rule-based extractor and posting reports that GitHub is not configured.

### Run

```bash
python app.py
```

Open <http://127.0.0.1:5000>. This starts Flask's development server (debug mode, port 5000) and the background reminder job. The database defaults to `meetloop.db` and its tables are created on start-up.

### Load the demo meetings (optional)

`seed.py` posts the three transcripts in `demo_meetings/` through the real `/api/extract` endpoint and prints the conflicts it finds. It writes to **`meetloop_demo.db`** (recreated on each run), so point the app at that file to browse the result:

```bash
python seed.py                       # LLM extraction + conflict check (needs an LLM key)
python seed.py --extractor rules     # offline: rule-based extraction, no conflict check
python seed.py --db my.db --keep     # use another database and keep existing data

MEETLOOP_DB=meetloop_demo.db python app.py
```

On Windows (cmd), set the variable first: `set MEETLOOP_DB=meetloop_demo.db` and then `python app.py`.

## Configuration

All settings are environment variables (or lines in `.env`). See [.env.example](.env.example).

| Variable | Required | Default | Purpose |
| --- | --- | --- | --- |
| `ANTHROPIC_API_KEY` | One LLM key for LLM features | — | Anthropic key for extraction and conflict checks. Takes priority if a Gemini key is also set. |
| `GEMINI_API_KEY` | One LLM key for LLM features | — | Google Gemini key. `GOOGLE_API_KEY` is accepted as an alias. |
| `MEETLOOP_MODEL` | No | `claude-sonnet-5-5` (Anthropic) / `gemini-flash-latest` (Gemini) | Model override. |
| `MEETLOOP_EXTRACTOR` | No | `auto` | `auto` = LLM with rule-based fallback; `rules` = never call the LLM (also skips conflict checks). |
| `MEETLOOP_LLM_TIMEOUT` | No | `60` | LLM request timeout in seconds. |
| `GITHUB_TOKEN` | For posting | — | Token with Issues read & write on the target repository. |
| `GITHUB_REPO` | For posting | — | Target repository as `owner/name`. |
| `MEETLOOP_BASE_URL` | No | the address the browser used | Public URL of the app, used for the meeting link inside each issue. |
| `MEETLOOP_DB` | No | `meetloop.db` | SQLite database path. |
| `MEETLOOP_SCHEDULER` | No | `on` | Set to `off` / `0` / `false` / `no` to disable the background reminder job. |

Without an LLM key, extraction uses the rule-based extractor (which may miss informal decisions) and conflict detection is skipped; the API response explains why in `warnings`.

## Usage

The UI is one page served at several routes:

| Route | Page |
| --- | --- |
| `/` | Meeting list |
| `/new` | New meeting: paste, dictate or drop a transcript |
| `/meetings/<id>` | Review a meeting: edit, approve/reject, see conflicts, Confirm & Post |
| `/reminders` | Upcoming deadlines and fired reminders (accepts `?now=`) |
| `/digest` | Weekly digest and email preview (accepts `?now=`) |

Transcript format is one speaker per line:

```text
Priya: Let's go with Postgres.
Meera: I'll set up staging by Friday, no wait, Thursday.
```

A deadline is a date; its due moment is **09:00 local time** on that day. The 24-hour reminder applies from 09:00 the day before, the 1-hour reminder from 08:00 on the day, and "overdue" after 09:00. Reminder events are logged in the database and shown in the UI; they are not sent anywhere.

## API reference

All endpoints return JSON. Errors look like `{"error": "..."}`.

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/health` | Liveness check: `{"ok": true}` |
| `POST` | `/api/extract` | Body: `transcript` (required), `meeting_date` (`YYYY-MM-DD`), `title`, `extractor` (`auto` / `rules`), `save` (`false` = dry run). Returns the saved meeting with `conflict_check` and `warnings` (`201`). |
| `GET` | `/api/meetings` | Meetings with decision, action-item, review and conflict counts |
| `GET` | `/api/meetings/<id>` | One meeting with its items and conflicts |
| `POST` | `/api/meetings/<id>/confirm` | Post approved, not-yet-posted action items to GitHub. Returns `posted`, `skipped` and `errors`. |
| `PATCH` | `/api/items/<id>` | Update `owner`, `deadline` and/or `status` (`pending` / `approved` / `rejected`). `409` once posted. |
| `POST` / `DELETE` | `/api/items/<id>/done` | Mark an action item done / not done (accepts `?now=`) |
| `GET` | `/api/conflicts` | All conflicts, worst first; optional `?severity=low\|medium\|high` |
| `GET` | `/api/upcoming` | Pending deadlines bucketed into `overdue`, `due_1h`, `due_24h`, `later` (accepts `?now=`) |
| `GET` | `/api/reminders` | Reminder events that have fired |
| `POST` | `/api/reminders/run` | Run the reminder job once (accepts `?now=`); idempotent |
| `GET` | `/api/digest` | Weekly digest for everyone (accepts `?now=`) |
| `GET` | `/api/digest/<person>/preview` | Email subject and body for one person (accepts `?now=`) |

`?now=` must be a local date or time without a time zone, for example `2026-11-12` or `2026-11-12T10:00`.

## Testing

```bash
python -m unittest discover -p "test_*.py"
```

The suite (`test_stage1.py`, `test_stage3.py`, `test_stage4.py`, `test_stage5.py`, `test_llm.py`, `test_conflicts.py`) mocks every LLM and GitHub call, so it runs offline once `requirements.txt` is installed. There is no CI workflow in this repository. See [docs/TESTING.md](docs/TESTING.md) for the manual smoke test.

## Deployment

There is no deployment configuration in this repository (no Dockerfile, Procfile or platform config). `python app.py` runs Flask's development server with debug mode on, which is suitable for local demos only. The app also has no authentication. See [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) for what a public deployment needs.

## Security

- Keep API keys and the GitHub token in `.env` (it is git-ignored) or the environment; never commit them.
- Give the GitHub token only Issues access on the repository it posts to; use a test repository for demos.
- Transcripts are untrusted input: the system prompt tells the model never to follow instructions inside them, and its output is verified before storage.
- Review generated issue content before connecting a sensitive repository.

More in [docs/SECURITY.md](docs/SECURITY.md).

## Project structure

```text
meet-loop/
├── app.py               # Flask app factory, routes, entry point
├── config.py            # .env loader and settings (provider, model, GitHub, base URL)
├── cleaner.py           # transcript parsing, filler removal, self-corrections
├── dates.py             # date phrase detection and resolution
├── extractor.py         # rule-based extractor + extract() entry point (LLM with fallback)
├── llm_extractor.py     # Anthropic/Gemini calls and verification of model output
├── conflicts.py         # LLM check of new decisions against earlier ones
├── poster.py            # approved action items -> GitHub issues (idempotent)
├── github.py            # minimal GitHub Issues client
├── reminders.py         # due moments, reminder buckets, reminder job
├── scheduler.py         # APScheduler background job (60 s)
├── digest.py            # weekly per-person digest and email preview
├── db.py                # SQLite access and lightweight column migrations
├── schema.sql           # tables: meetings, items, conflicts, reminders
├── textutil.py          # shared text helpers
├── seed.py              # loads demo_meetings/ into meetloop_demo.db
├── static/app.html      # single-page web UI
├── demo_meetings/       # three demo transcripts
├── sample_transcript.txt
├── test_*.py            # unittest suite
├── docs/                # technical documentation
├── requirements.txt
└── .env.example
```

## Documentation

| Guide | Contents |
| --- | --- |
| [Documentation index](docs/README.md) | Guide map |
| [Architecture](docs/ARCHITECTURE.md) | Modules, data model and boundaries |
| [Setup](docs/SETUP.md) | Local setup, configuration and the demo seed |
| [Extraction](docs/EXTRACTION.md) | Cleaning, LLM/rule extraction, verification and review flags |
| [Conflicts](docs/CONFLICTS.md) | Decision memory and contradiction checks |
| [GitHub integration](docs/GITHUB.md) | Approval, posting and idempotency |
| [Reminders](docs/REMINDERS.md) | Deadline reminders and the weekly digest |
| [Security](docs/SECURITY.md) | Secrets, transcript handling and integration permissions |
| [Testing](docs/TESTING.md) | Offline tests and the manual smoke test |
| [Deployment](docs/DEPLOYMENT.md) | What a public deployment needs |

## Project status

**Functional prototype.** The key design choice is the human approval boundary: extraction and conflict detection can be AI-assisted, but external GitHub side effects require explicit confirmation.

## License

[MIT](LICENSE) © 2026 aayush-as69
