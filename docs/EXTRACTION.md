# Meetloop Extraction

## Pipeline

`extractor.extract(transcript, meeting_date, mode)` is the single entry point. Its output has the same shape whichever extractor ran, plus `extractor` (`llm` or `rules`) and `fallback_reason`.

| Mode | Behaviour |
| --- | --- |
| `auto` (default) | Try the LLM extractor; on any failure (no key, HTTP error, timeout, invalid JSON, truncated output) fall back to the rule-based extractor and record why. |
| `rules` | Never call the API. |

The mode comes from the request body's `extractor` field, else `MEETLOOP_EXTRACTOR`, else `auto`.

## Transcript format and cleaning

Transcripts are expected as one speaker per line (`Name: sentence`). `.vtt` captions uploaded in the UI are converted to that format in the browser. `cleaner.py` removes fillers and stutters and applies self-corrections ("Friday, no wait, Thursday" keeps Thursday). Each correction is stored in the meeting's `cleaning_log`; the raw transcript is kept unchanged.

## Providers

- `ANTHROPIC_API_KEY` set: Anthropic Messages API (default model `claude-sonnet-5-5`).
- Otherwise `GEMINI_API_KEY` (or `GOOGLE_API_KEY`): Gemini `generateContent` (default model `gemini-flash-latest`).
- `MEETLOOP_MODEL` overrides the model; `MEETLOOP_LLM_TIMEOUT` sets the timeout (default 60 s).
- Transcripts longer than 60,000 characters (after parsing) are not sent to the model; the rule-based extractor runs instead.

## Verification of LLM output

The model returns JSON, and `llm_extractor.py` checks every field before it is stored:

- **source_text** must be found in the transcript; the stored quote and speaker come from the matched transcript lines, not from the model's wording.
- **owner** is kept only if the name appears in the cited lines or the owner is the person who said "I'll ...", "Sure" or "Got it". Otherwise it is null with an `owner_missing` reason.
- **deadline** is cross-checked against `dates.resolve()` on the words actually said. Vague periods ("next week") stay null.
- **review_reasons / needs_review** are recomputed from the verified fields; the model's own review reasons are not trusted.

## Review flags

The application never invents an owner or deadline. Missing or ambiguous values are stored as `review_reasons` with `needs_review = true`, so a human can correct them before approval. Setting an owner or deadline through `PATCH /api/items/<id>` clears the matching reasons.

## Dates

Dates are resolved in application code from the meeting date rather than delegated to the model, so relative phrases such as "next Friday" are tied to deterministic context. If no `meeting_date` is supplied, relative dates are left unresolved and flagged, and the API adds a warning.

## Spoken input

The workflow is designed for messy spoken transcripts containing filler words, digressions and self-corrections. Users should still review extracted fields before approval.
