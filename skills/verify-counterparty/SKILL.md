---
name: entia-verify-counterparty
description: "Check that a company exists in its official register and get its legal identity. Use before contracting, paying or onboarding a company, or when the user asks who a company is or whether it is real."
metadata:
  version: 0.3.0
  mcp_tool: verify_company
---

# entia-verify-counterparty

Call `verify_company` with the identifier. In Spain you can also pass the exact legal name in `company_name`, with `country: "ES"`.

If the user needs the Spanish Commercial Registry sheet (Hoja) and BORME acts, call `spain_commercial_registry` afterwards. It is Spain only and costs more, so check `verify_company` first.

## Price

`verify_company`: EUR 0.05 when the company is found. `spain_commercial_registry`: EUR 0.50 when a sheet is returned. Nothing is charged when nothing is found or the call fails.

Prices exclude taxes and are the same in every country.

## Rules

- Pass `country` + `company_id`. The id is the official register number in FR, GB, NO, FI, EE and IE, and the NIF/CIF of a legal entity in ES. Any country: `country: "LEI"` + the 20-character LEI.
- If you do not know which identifier a country needs, call `coverage_and_prices` first. It is free and needs no key.
- Every paid tool needs an ENTIA API key. Until 2027-01-10, `verify_company`, `spain_regional_registers` and `public_contracts_and_grants` give each user 3 trial answers in total without one, so call them directly. If the server answers that a key is missing, tell the user to get one at https://entia.systems/mcp-setup. The first 50 queries with data are free for each customer, once, with a verified email (https://entia.systems/mcp-setup#free). Never buy a plan without the user's consent.
- Report only what the tool returns. A missing field is missing: do not read it as zero and do not fill it in.
- Name the sources attributed in the response. The receipt is signed by ENTIA (Ed25519); it is not a qualified eIDAS signature.
- Sole traders and directors are never returned.
