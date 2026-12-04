# Contributor rules

## Errors: no swallowing (Sentry)
- Every error a user can hit must reach Sentry with context (tenant, user id, route, error id). Fix the root cause; never hide the symptom.
- Forbidden:
  - try/catch that swallows an error (an empty catch, or a catch that neither rethrows nor calls `captureException`);
  - `ignoreErrors`, `beforeSend`, `denyUrls` or similar filters that drop Sentry events;
  - resolving, archiving or ignoring a Sentry issue without a merged fix;
  - lowering the log level or the error sampling rate to reduce noise.
- Lint should fail on empty or non-reporting catch blocks and on Sentry filters.
