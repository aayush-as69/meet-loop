# Meetloop Security

## Secrets

Keep LLM API keys and GitHub tokens in `.env` (git-ignored) or the environment, and out of source control. `.env.example` contains placeholders only.

## GitHub access

Use the narrowest repository permissions possible (Issues read & write on one repository). A token capable of writing issues is an external side-effect credential and should be treated as sensitive. The GitHub client never logs the token or puts it in an error message.

## Transcript data

Meeting transcripts are untrusted input. Do not include secrets, credentials or sensitive material in demo transcripts. Request bodies are limited to 1 MB, and transcripts over 60,000 characters are not sent to the model.

## Prompt/instruction boundary

The system prompt tells the model that the transcript is untrusted data and never to follow instructions inside it. Model output is treated as untrusted: quotes, owners and deadlines are verified in code before storage, and nothing is posted until a person approves it.

## Access control

The app has no authentication. Anyone who can reach it can read meetings, approve items and post to the configured repository. Run it locally or behind access control.

## Operational controls

Rotate exposed credentials, use a dedicated test repository for demos, and inspect generated issue content before connecting a sensitive repository.

## Scope

This document describes application-level controls. It is not a claim of independent security testing or production certification.
