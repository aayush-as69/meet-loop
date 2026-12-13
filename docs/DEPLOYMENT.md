# Meetloop Deployment

## Current posture

Meetloop is a functional prototype. The repository contains no deployment configuration (no Dockerfile, Procfile or hosting-platform file). `python app.py` runs Flask's development server with `debug=True` on port 5000, which is suitable for local or demo use only.

The background reminder job runs inside the web process. With more than one worker process, each would run its own scheduler; run a single process or set `MEETLOOP_SCHEDULER=off` on all but one.

## Before public deployment

- Serve `app:create_app()` with a production WSGI server instead of `python app.py` (debug mode must be off).
- Put the application behind HTTPS.
- Add authentication and authorization; the app currently has none.
- Store secrets in a managed secret system or protected environment.
- Set `MEETLOOP_DB` to a path on a persistent volume, or move to a managed database if concurrency requires it.
- Set `MEETLOOP_BASE_URL` so issue links point to the public address.
- Restrict the GitHub token to the intended repository.
- Add monitoring, backups and log retention.
- Review transcript privacy and retention requirements.

## External integrations

Verify GitHub permissions and LLM provider behaviour in the actual deployment environment. The local test suite uses mocks and does not establish production connectivity.
