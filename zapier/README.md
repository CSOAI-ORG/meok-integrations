# MEOK ↔ Zapier integration

Native Zapier app for **MEOK Trade Compliance** — sign + verify HMAC compliance attestations from any Zapier workflow.

## Triggers

| Name                            | Type   | Fires on                                                          |
|---------------------------------|--------|-------------------------------------------------------------------|
| New verification result         | Poll   | Each unique verification call result (from a webhook tail).       |
| New signed attestation          | Webhook| Posts when your team signs a new cert.                            |
| Health status flip              | Poll   | When `/health` returns non-ok for ≥2 consecutive checks.          |

## Actions

| Name                       | Endpoint                | Notes                              |
|----------------------------|-------------------------|------------------------------------|
| Verify cert                | POST /verify            | Public — no auth.                  |
| Sign attestation           | POST /sign              | Requires API key (X-API-Key field).|
| Provision API key          | POST /provision         | After Stripe checkout session.     |
| Get OpenAPI spec           | GET /openapi.json       | Used by Zapier to auto-discover.   |

## Setup (one-time, ~20 min)

1. Sign up at https://developer.zapier.com/
2. New integration → "Import from OpenAPI" → `https://meok-attestation-api.vercel.app/openapi.json`
3. Auth: "API key" → header `X-API-Key` → connect via OAuth-style key paste
4. Map actions:
   - `POST /sign` → "Sign attestation" action
   - `POST /verify` → "Verify cert" action
5. Submit for review (Zapier Partner program — 7-14 day approval).

## How customers use it

```
[Stripe new payment] → [MEOK: Sign attestation regulation=GDPR] → [Slack: post verify_url]

[Calendly meeting booked] → [MEOK: Sign attestation regulation=FORS]
                          → [Gmail: send signed cert as PDF]

[Schedule daily] → [MEOK: Sign attestation regulation=DVSA_OCRS, score=<dynamic>]
                 → [Notion: append to compliance log]
```

Every result is HMAC-signed; auditors verify on demand at `https://meok-attestation-api.vercel.app/verify`.
