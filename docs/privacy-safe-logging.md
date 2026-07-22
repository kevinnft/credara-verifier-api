# Privacy-safe logging policy

This document defines what the Credara Verifier API **may** and **must not**
log. It complements the product-level [privacy model](./privacy-model.md).

## Goals

- Support debugging and operations without leaking student, issuer, or
  credential secrets.
- Keep mock-mode examples and tests synthetic forever.
- Give contributors a single checklist when adding `logger.*` calls.

## Logger surface

Structured logging lives in `src/utils/logger.ts`:

```ts
logger.info(message, context?)
logger.error(message, context?)
```

Each line is JSON: `{ level, message, context, timestamp }`. Prefer short
`message` strings and put details in `context` — but only after redaction.

## Never log (hard rules)

Do **not** put any of the following in `message` or `context`:

| Category | Examples |
|---|---|
| Credential secrets | private keys, seed phrases, API tokens, HMAC secrets |
| Raw academic content | full exam answers, free-text student responses |
| Government / identity IDs | national ID, passport, SSN equivalents |
| Contact / location PII | email, phone, home address (even mock emails in prod paths) |
| Full proof material | complete proof payloads, ZK witnesses, raw signatures if they can be replayed |
| Authorization headers | `Authorization`, cookies, session tokens |
| Request bodies wholesale | `JSON.stringify(req.body)` of verify/certificate payloads |

If an error object might embed a request body, log only `error.message` (as
`app.ts` already does for unhandled errors) — never `error.stack` with
request dumps attached.

## Safe to log

| Category | Examples |
|---|---|
| Route / method | `path: "/verify"`, `method: "POST"` |
| Outcome codes | HTTP status, `resultStatus: "passed" \| "failed"` |
| Opaque IDs | certificate id, issuer id, request id (if non-PII) |
| Timing | duration_ms, uptime |
| Counts | verification attempt counters, cache hit/miss |
| Error class | `error: "ValidationError"` / short message without payload |

When in doubt, log a **hash or truncated id** (first 8 chars) rather than the
full value.

## Verification attempts

For `/verify` and related routes:

- Log **that** a verification ran, the **issuer id** (if public), and the
  **boolean/enum outcome**.
- Do **not** log the full credential document, proof, or wallet address unless
  the product explicitly treats that field as public and the privacy model
  allows it.
- Prefer a server-generated `requestId` in context for correlation.

## Development vs production

| Environment | Guidance |
|---|---|
| Local / mock mode | Synthetic fixtures only; still avoid habits that would leak in prod |
| Production | No debug dumps of bodies; set log aggregation retention deliberately |

## Contributor checklist

Before merging a PR that adds logging:

- [ ] No secrets, tokens, or full request bodies in context
- [ ] PII fields absent or redacted
- [ ] Errors use `error.message` only unless a reviewed allowlist says otherwise
- [ ] New fields are justified as operationally necessary

## Related

- [Privacy model](./privacy-model.md) — what the product must not store
- [CORS configuration](./cors.md) — browser origin policy (orthogonal to logs)
- `src/utils/logger.ts` — implementation
- `src/server/app.ts` — unhandled error logging example
