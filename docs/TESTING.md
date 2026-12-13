# Meetloop Testing

## Automated tests

Install the dependencies first (`pip install -r requirements.txt`), then run:

```bash
python -m unittest discover -p "test_*.py"
```

| File | Covers |
| --- | --- |
| `test_stage1.py` | Rule-based extraction (cleaning, owners, dates) and the extract API |
| `test_llm.py` | LLM extraction, verification of model output, fallback, `.env` loading, Gemini adapter |
| `test_conflicts.py` | Conflict prompt, parsing, the conflict pipeline and `seed.py` |
| `test_stage3.py` | Review edits, Confirm & Post, idempotency and the GitHub client |
| `test_stage4.py` | Reminders, upcoming buckets, done marking, digest and preview, `?now=`, scheduler wiring |
| `test_stage5.py` | The new-meeting page in `static/app.html` |

LLM and GitHub HTTP calls are mocked, so the suite runs offline. There is no CI workflow in the repository; run the suite locally.

## Functional smoke test

1. Seed demo meetings (`python seed.py`) and start the app on that database (`MEETLOOP_DB=meetloop_demo.db python app.py`).
2. Ingest a transcript at `/new`.
3. Check extracted decisions and actions.
4. Confirm ambiguous fields are marked for review.
5. Inspect conflict detection against earlier decisions.
6. Edit owner/deadline.
7. Approve an action.
8. Post it to a test GitHub repository.
9. Repeat Confirm & Post and verify no duplicate issue is created.
10. Exercise `/reminders` and `/digest` with `?now=`.

## Test boundary

Offline tests prove application behaviour under mocked integrations. They do not prove live GitHub permissions, live LLM quality or email delivery (which does not exist; the digest is a preview).
