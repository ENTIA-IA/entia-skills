---
name: entia-watch-counterparty
description: "Keep watching a company and read alerts when its register data, sanctions status or public contracts change. Use when the user wants to monitor a supplier or customer."
metadata:
  version: 0.3.0
  mcp_tool: monitor_company
---

# entia-watch-counterparty

Call `monitor_company` with `action`:

- `start` starts the watch (`country` + `company_id`; optional `webhook_url`). It renews every 30 days while active, so ask the user before starting one.
- `list` shows the active watches.
- `alerts` reads the alerts.
- `stop` ends a watch (`watch_id`).

## Price

EUR 0.20 per company per month, charged at `start` only when the company is found and then every 30 days. `list`, `alerts` and `stop` are free.

Prices exclude taxes and are the same in every country.

## Rules

- Pass `country` + `company_id`. The id is the official register number in FR, GB, NO, FI, EE and IE, and the NIF/CIF of a legal entity in ES. Any country: `country: "LEI"` + the 20-character LEI.
- If you do not know which identifier a country needs, call `coverage_and_prices` first. It is free and needs no key.
- Every paid tool needs an ENTIA API key. If the server answers that a key is missing, tell the user to get one at https://entia.systems/mcp-setup. This tool is always paid: it is not part of the 50 free queries. Never buy a plan without the user's consent.
- Report only what the tool returns. A missing field is missing: do not read it as zero and do not fill it in.
- Name the sources attributed in the response. The receipt is signed by ENTIA (Ed25519); it is not a qualified eIDAS signature.
- Sole traders and directors are never returned.
