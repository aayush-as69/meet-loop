# Meetloop Conflict Detection

## Purpose

Meetloop keeps every decision so a new meeting can be checked against existing decision memory.

## How it works

After a meeting is saved, `conflicts.check_meeting()` checks each of its decisions against every decision saved before it (earlier meetings plus earlier lines of the same meeting, up to the 300 most recent). The LLM receives the past decisions, the new decision and its `topic`, and returns at most one conflicting decision with a reason and severity. The answer is validated: the conflicting id must be one of the decisions sent, and severity must be `low`, `medium` or `high`.

- Conflict checks need an LLM key. In `rules` mode or without a key they are skipped and `conflict_check.skipped_reason` explains why.
- The first API failure stops the run for that meeting, so an outage costs one timeout rather than one per decision. Failures never block saving the meeting.

## Conflict record

The `conflicts` table keeps the new decision, the earlier decision, a reason (up to 500 characters) and the severity. `GET /api/conflicts` lists them worst first and accepts `?severity=low|medium|high`; each meeting's conflicts are also included in `GET /api/meetings/<id>`.

## Review semantics

A conflict is a review signal, not proof that two statements are objectively contradictory. The user remains responsible for deciding whether the new statement supersedes, clarifies or contradicts the old one.

## Recommended review flow

1. Read the old decision.
2. Read the new decision in its meeting context.
3. Inspect the reason and severity.
4. Decide whether the new decision supersedes the old one.
5. Confirm the final action only after the context is understood.
