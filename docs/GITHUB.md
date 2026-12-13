# Meetloop GitHub Integration

## Purpose

Approved action items become GitHub issues in the repository named by `GITHUB_REPO`.

## Configuration

| Variable | Purpose |
| --- | --- |
| `GITHUB_TOKEN` | Token with Issues read & write on the target repository |
| `GITHUB_REPO` | `owner/name` (a full URL is rejected) |
| `MEETLOOP_BASE_URL` | Optional public URL of the app, used for the meeting link in the issue body |

If the token or repository is missing or malformed, `POST /api/meetings/<id>/confirm` returns `400` with an explanation and nothing is posted.

## Approval boundary

Only the confirm endpoint posts, and only action items whose review status is `approved`. Decisions are never posted. Once an item has an issue, `PATCH /api/items/<id>` returns `409` and the item can no longer be edited.

## Issue content

- **Title:** the action item's description (truncated to 250 characters).
- **Body:** owner (or "Unassigned"), due date (or "No due date"), the source quote from the transcript, and a link back to the meeting page with its date.

## Idempotency

Before posting, each item is atomically claimed in SQLite. An item that already has an issue number, is no longer approved, or is being posted by another request is skipped. Claims older than 10 minutes are treated as stale (only a crashed post outlives one). Re-running Confirm & Post therefore never creates a duplicate issue for a posted item.

## Response and failure handling

The confirm endpoint returns `{"posted": [...], "skipped": [...], "errors": [...]}`. A failure on one item is recorded under `errors`, its claim is released so it can be retried, and the remaining items carry on. If GitHub created the issue but saving it locally failed, the claim is kept and the error names the issue so it is not posted again. The token is never logged or included in error messages.

## Token security

Keep `GITHUB_TOKEN` outside source control. Grant only the repository permissions the application needs.

## Safe operation

Before connecting a real repository:

- use a dedicated test repository;
- inspect the generated issue body;
- verify owner/deadline fields;
- confirm the token scope;
- test duplicate-post behaviour.
