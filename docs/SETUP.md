# Meetloop Setup

## Requirements

- Python 3.10 or newer.
- Dependencies: Flask (`>=3.0`) and APScheduler (`>=3.10,<4`), from `requirements.txt`.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Configuration

```bash
cp .env.example .env
```

Windows:

```cmd
copy .env.example .env
```

`config.py` loads `.env` from the project folder without overriding variables already set in the environment.

| Variable | Purpose |
| --- | --- |
| `ANTHROPIC_API_KEY` | Enables LLM extraction and conflict checks with Anthropic. Wins if a Gemini key is also set. |
| `GEMINI_API_KEY` (or `GOOGLE_API_KEY`) | Enables LLM extraction and conflict checks with Gemini. |
| `MEETLOOP_MODEL` | Model override. Defaults: `claude-sonnet-5-5` (Anthropic), `gemini-flash-latest` (Gemini). |
| `MEETLOOP_EXTRACTOR` | `auto` (default) or `rules` to force the offline rule-based path. |
| `MEETLOOP_LLM_TIMEOUT` | LLM request timeout in seconds (default `60`). |
| `GITHUB_TOKEN` | Enables posting; needs Issues read & write on the repository. |
| `GITHUB_REPO` | Destination repository as `owner/name`. |
| `MEETLOOP_BASE_URL` | Public URL used for the meeting link in each issue (default: the address the browser used). |
| `MEETLOOP_DB` | SQLite database path (default `meetloop.db`). |
| `MEETLOOP_SCHEDULER` | `off` disables the background reminder job (default `on`). |

All integrations are optional. Without an LLM key the rule-based extractor runs and conflict checks are skipped; without GitHub settings, Confirm & Post returns a clear "not configured" error and posts nothing.

## Run

```bash
python app.py
```

Open http://127.0.0.1:5000. This runs Flask's development server in debug mode on port 5000 and starts the reminder job.

## Demo data

`seed.py` loads `demo_meetings/01_kickoff.txt`, `02_planning.txt` and `03_infra_review.txt` (dated 2026-10-05, 2026-10-19 and 2026-11-02) through the real `/api/extract` endpoint and prints the conflicts found.

```bash
python seed.py                       # LLM extractor + conflict check (needs an LLM key)
python seed.py --extractor rules     # offline: rules only, no conflict check
python seed.py --db my.db --keep     # another database; keep existing data
```

The seed writes to `meetloop_demo.db` by default and recreates it on each run, while the app defaults to `meetloop.db`. To browse the seeded meetings, start the app on the demo database:

```bash
MEETLOOP_DB=meetloop_demo.db python app.py
```

Windows (cmd):

```cmd
set MEETLOOP_DB=meetloop_demo.db
python app.py
```

## Demo clock

The reminders and digest pages accept `?now=` to simulate a moment, for example `/reminders?now=2026-11-12T10:00`. Do not use real credentials or sensitive meeting material in demo data.
