# MEOK ↔ Make.com (formerly Integromat) integration

Custom app for **Make.com** wrapping the MEOK Attestation API.

## Make custom-app modules

| Module     | Verb    | Endpoint                | Auth        |
|------------|---------|-------------------------|-------------|
| Verify     | POST    | `/verify`               | None        |
| Sign       | POST    | `/sign`                 | API key     |
| Provision  | POST    | `/provision`            | None        |
| Health     | GET     | `/health`               | None        |
| OpenAPI    | GET     | `/openapi.json`         | None        |

## Setup (~30 min)

1. Sign up at https://www.make.com/en/developer
2. New app → "API key" auth scheme → header param `X-API-Key`
3. Base URL: `https://meok-attestation-api.vercel.app`
4. Modules: copy the table above; for each, paste the request/response JSON Schema from the live spec at `/openapi.json`
5. Test connection
6. Submit for verification (turn-around varies; 7-14 days)

## Example scenarios users will build

- **Stripe paid → sign cert → email customer**
- **Salesforce opportunity won → sign EU AI Act conformity → upload to SharePoint**
- **Calendly new meeting → sign attendance attestation → log to Notion**
- **Webhook from fleet ECU → sign drivers' hours snapshot → POST to compliance officer Slack**

## Why Make over Zapier

Make pricing scales better at multi-step automations (Zapier charges per task; Make per operation, which is cheaper for compound workflows). For trade-compliance ops with 5-10 step chains, Make tends to win on cost-per-attestation.

We ship to both. Customers pick.
