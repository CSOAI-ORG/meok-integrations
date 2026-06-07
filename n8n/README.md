# MEOK ↔ n8n community node

Self-hosted n8n nodes for the MEOK Attestation API.

## Install (in your n8n instance)

```bash
# In your n8n root:
npm install n8n-nodes-meok-trade-compliance
# Or via the n8n UI: Settings → Community nodes → Install → `n8n-nodes-meok-trade-compliance`
```

## What it does

Adds a **MEOK Trade Compliance** node with 4 operations:

- `verify` — public verification of a cert JSON
- `sign` — issue a new signed attestation (requires API key credential)
- `health` — liveness probe
- `openapi` — fetch the OpenAPI 3.1 spec

## Credentials

Add a "MEOK API" credential and paste your API key (one-time). The node passes it as `X-API-Key` automatically.

## Roadmap

- [ ] Trigger nodes — webhook for new signing events
- [ ] Sub-operations for each MCP (DVSA, FORS, BS 7121, etc.) once those MCPs ship REST adapters
- [ ] Built-in test data button

## Source

Source of truth: live OpenAPI spec at `https://meok-attestation-api.vercel.app/openapi.json` — the node ships a thin wrapper around it.
