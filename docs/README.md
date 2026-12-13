# Meetloop Documentation

Technical documentation for the meeting-to-execution agent. Start with the [project README](../README.md) for a quick start.

## Documentation map

| Document | Contents |
| --- | --- |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Modules, request flow, data model and the side-effect boundary |
| [SETUP.md](SETUP.md) | Local setup, configuration and the demo seed |
| [EXTRACTION.md](EXTRACTION.md) | Cleaning, LLM/rule extraction, verification, date resolution and review flags |
| [CONFLICTS.md](CONFLICTS.md) | Cross-meeting decision memory and contradiction detection |
| [GITHUB.md](GITHUB.md) | Approval-to-GitHub issue posting and idempotency |
| [REMINDERS.md](REMINDERS.md) | Deadline reminders, the background job and the weekly digest |
| [SECURITY.md](SECURITY.md) | Secrets, transcript handling and integration permissions |
| [TESTING.md](TESTING.md) | Offline test suite and manual smoke test |
| [DEPLOYMENT.md](DEPLOYMENT.md) | Current deployment posture and production considerations |

## Core principle

The model proposes structured meeting facts; deterministic application logic verifies quotes and owners, resolves dates, validates fields and controls side effects. Nothing is posted to GitHub until a human confirms it.

## Source-of-truth rule

Implementation and tests are authoritative. Documentation must distinguish the rule-based fallback from LLM-powered extraction and must not imply that GitHub issues, reminders or email are sent when the relevant integration is only mocked. Today, reminders are logged in the database and the digest is an email *preview*; no email is sent.
