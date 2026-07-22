# API Reference

Base URL for local development: `http://localhost:4200`.


Related configuration: [CORS](./cors.md) · [privacy-safe logging](./privacy-safe-logging.md).

## GET /health

Returns service health metadata.

```json
{
  "status": "ok",
  "service": "Credara Verifier API",
  "uptime": 12.3,
  "timestamp": "2026-07-08T10:00:00.000Z",
  "mockMode": true,
  "version": "1.0.0"
}
```

## GET /certificates

Returns mock certificate summaries.

```json
{
  "data": [
    {
      "id": "cert-001",
      "certificateId": "CRD-2026-0001",
      "issuerId": "issuer-credara-academy",
      "issuerName": "Credara Academy",
      "examTitle": "Applied Credential Verification",
      "resultStatus": "passed",
      "proofHash": "sha256...",
      "issuedAt": "2026-03-10T14:00:00.000Z",
      "expiresAt": "2028-03-10T14:00:00.000Z",
      "status": "valid"
    }
  ]
}
```

## GET /certificates/:id

Returns one certificate summary by internal id.

## POST /certificates/hash

Request:

```json
{
  "certificateId": "CRD-2026-0999",
  "issuerId": "issuer-credara-academy",
  "examTitle": "Applied Credential Verification",
  "resultStatus": "passed",
  "issuedAt": "2026-07-01T12:00:00.000Z"
}
```

Response:

```json
{
  "proofHash": "c9d4..."
}
```

## POST /verify

Request:

```json
{
  "certificateId": "CRD-2026-0001",
  "proofHash": "known-proof-hash"
}
```

Response:

```json
{
  "verified": true,
  "status": "valid",
  "reason": "Certificate proof hash matches an active mock credential record.",
  "certificate": {
    "id": "cert-001",
    "certificateId": "CRD-2026-0001",
    "issuerId": "issuer-credara-academy",
    "issuerName": "Credara Academy",
    "examTitle": "Applied Credential Verification",
    "resultStatus": "passed",
    "proofHash": "known-proof-hash",
    "issuedAt": "2026-03-10T14:00:00.000Z",
    "expiresAt": "2028-03-10T14:00:00.000Z",
    "status": "valid"
  }
}
```

## GET /issuers

Returns mock issuer records with placeholder wallet addresses.

## GET /analytics/summary

Returns counts for total, valid, revoked, expired, active issuers, and verification-ready certificates.
