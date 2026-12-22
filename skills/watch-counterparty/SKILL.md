---
name: entia-watch-counterparty
description: "Keep watching a company and read alerts when its register data, sanctions status or public contracts change. Use when the user wants to monitor a supplier or customer."
metadata:
  version: 0.2.0
  mcp_tool: vigilar_contraparte
---

# entia-watch-counterparty

Call `vigilar_contraparte` with `accion`:

- `alta` starts the watch (`nif`, or `pais` + `id`; optional `webhook_url`). It renews every 30 days while active, so ask the user before starting one.
- `lista` shows the active watches.
- `avisos` reads the alerts.
- `baja` stops a watch.

## Price

EUR 0.20 per company per month, charged at `alta` only when the company is found and then every 30 days. `lista`, `avisos` and `baja` are free.

Prices exclude taxes and are the same in every country.

## Rules

- Spain: pass `nif` (NIF/CIF of a legal entity). FR, GB, NO, FI, EE, IE: pass `pais` + `id` (official register number). Any country: `pais: "LEI"` + `id`.
- If you do not know which identifier a country needs, call `cobertura` first. It is free and needs no key.
- Every paid tool needs an ENTIA API key. If the server answers that a key is missing, tell the user to get one at https://entia.systems/mcp-setup. Never buy a plan without the user's consent.
- Report only what the tool returns. A missing field is missing: do not read it as zero and do not fill it in.
- Name the sources attributed in the response. The receipt is signed by ENTIA (Ed25519); it is not a qualified eIDAS signature.
- Sole traders and directors are never returned.
