---
name: entia-screen-sanctions
description: "Screen a company against the EU, UN and UK consolidated sanctions lists and the US OFAC SDN list (entities only). Use before a payment, a contract or a supplier approval."
metadata:
  version: 0.3.0
  mcp_tool: screen_sanctions
---

# entia-screen-sanctions

Call `screen_sanctions` with the identifier, or with `company_name` when there is no identifier.

A match needs human review: never state that a company is sanctioned on the strength of a match alone. No match does not exempt from due diligence. If the response says the screening is incomplete, say so and do not treat it as clear.

## Price

EUR 0.25 for each completed screening, with or without a match. An incomplete screening is not charged.

Prices exclude taxes and are the same in every country.

## Rules

- Pass `country` + `company_id`. The id is the official register number in FR, GB, NO, FI, EE and IE, and the NIF/CIF of a legal entity in ES. Any country: `country: "LEI"` + the 20-character LEI.
- If you do not know which identifier a country needs, call `coverage_and_prices` first. It is free and needs no key.
- Every paid tool needs an ENTIA API key. If the server answers that a key is missing, tell the user to get one at https://entia.systems/mcp-setup. The first 50 queries with data are free for each customer, once, with a verified email (https://entia.systems/mcp-setup#free). Never buy a plan without the user's consent.
- Report only what the tool returns. A missing field is missing: do not read it as zero and do not fill it in.
- Name the sources attributed in the response. The receipt is signed by ENTIA (Ed25519); it is not a qualified eIDAS signature.
- Sole traders and directors are never returned.
