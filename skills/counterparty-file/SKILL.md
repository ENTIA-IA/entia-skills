---
name: entia-counterparty-file
description: "Get the full counterparty file of one company in a single call and a single receipt: register identity, sanctions screening, public contracts and grants. Use for due diligence or KYB reports."
metadata:
  version: 0.3.0
  mcp_tool: counterparty_due_diligence_report
---

# entia-counterparty-file

Call `counterparty_due_diligence_report` with `country` + `company_id`. Spain also adds the registry sheet, BORME acts and sector registers when available.

Each section says what was not available. Repeat those gaps in your summary. If the user needs only one check, use the single tool instead: it is cheaper.

## Price

EUR 1.50 per file, only when the company is found and the sanctions screening is complete.

Prices exclude taxes and are the same in every country.

## Rules

- Pass `country` + `company_id`. The id is the official register number in FR, GB, NO, FI, EE and IE, and the NIF/CIF of a legal entity in ES. Any country: `country: "LEI"` + the 20-character LEI.
- If you do not know which identifier a country needs, call `coverage_and_prices` first. It is free and needs no key.
- Every paid tool needs an ENTIA API key. If the server answers that a key is missing, tell the user to get one at https://entia.systems/mcp-setup. This tool is always paid: it is not part of the 50 free queries. Never buy a plan without the user's consent.
- Report only what the tool returns. A missing field is missing: do not read it as zero and do not fill it in.
- Name the sources attributed in the response. The receipt is signed by ENTIA (Ed25519); it is not a qualified eIDAS signature.
- Sole traders and directors are never returned.
