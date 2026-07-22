# CORS configuration

Browser-based portals and verifier UIs call this API cross-origin. This page
documents **current behavior** and **production expectations**.

## Current implementation

In `src/server/app.ts` the app mounts:

```ts
app.use(cors());
```

With **no options**, the [`cors`](https://github.com/expressjs/cors) middleware
defaults to:

| Behavior | Default |
|---|---|
| `Access-Control-Allow-Origin` | Reflects the request `Origin` (effectively open) |
| Credentials | Not enabled (`Access-Control-Allow-Credentials` not set to `true`) |
| Methods | Reflects `Access-Control-Request-Method` on preflight |
| Allowed headers | Reflects `Access-Control-Request-Headers` on preflight |

That is convenient for **local development** (any origin can call
`http://localhost:4200`) but is **not** a production lockdown.

## Development defaults

- Base URL: `http://localhost:4200` (see [api-reference.md](./api-reference.md))
- No origin allowlist is required for mock-mode UI work
- Do not enable `credentials: true` with a wildcard origin

## Production expectations

Before exposing the verifier API on the public internet:

1. **Allowlist origins** — pass an explicit list of portal origins, for example:

   ```ts
   app.use(
     cors({
       origin: [
         "https://portal.example.edu",
         "https://verifier.example.edu",
       ],
       methods: ["GET", "POST", "OPTIONS"],
       allowedHeaders: ["Content-Type", "Authorization"],
       maxAge: 600,
     })
   );
   ```

2. **Prefer configuration via env** (recommended follow-up): e.g.
   `CORS_ORIGINS=https://a.example,https://b.example` parsed into the
   `origin` option. Never ship `origin: true` or reflected origins on a
   production verifier that carries real credentials.

3. **Do not combine** `credentials: true` with `origin: "*"` — browsers
   reject that combination; if you need cookies, list exact origins.

4. **Preflight** — browsers send `OPTIONS` for non-simple requests; keep
   `OPTIONS` allowed on `/verify`, `/certificates`, and related routes.

5. **Align with privacy** — CORS does not replace authn/authz or the
   [privacy model](./privacy-model.md). It only controls which browser
   origins may read responses.

## Integration checklist

- [ ] Production origins listed (no open reflection)
- [ ] HTTPS only for production portals and API
- [ ] No secrets in CORS-related logs (see [privacy-safe logging](./privacy-safe-logging.md))
- [ ] Rate limiting considered (noted as TODO in `app.ts`)

## Related

- [API reference](./api-reference.md)
- [Privacy model](./privacy-model.md)
- [Architecture](./architecture.md)
