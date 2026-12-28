---
name: entia-public-contracts
description: "List the public contracts a company has won and the grants it has received. Use to see whether a counterparty works with the public sector."
metadata:
  version: 0.3.0
  mcp_tool: public_contracts_and_grants
---

# entia-public-contracts

Call `public_contracts_and_grants` with the identifier. Spain covers PLACSP and BDNS; other countries return TED award notices and CORDIS projects.

For a Spanish company, `spain_regional_registers` (by `company_id`) tells whether it is in one of five regional registers: cooperatives of Andalusia and Galicia, industrial safety agents of Catalonia, installation companies of Aragon and social care centre owners of Madrid.

## Price

`public_contracts_and_grants`: EUR 0.10 per query with data. `spain_regional_registers`: EUR 0.05 per query with data.

Prices exclude taxes and are the same in every country.

## Rules

- Pass `country` + `company_id`. The id is the official register number in FR, GB, NO, FI, EE and IE, and the NIF/CIF of a legal entity in ES. Any country: `country: "LEI"` + the 20-character LEI.
- If you do not know which identifier a country needs, call `coverage_and_prices` first. It is free and needs no key.
- Every paid tool needs an ENTIA API key. Until 2027-01-10, `verify_company`, `spain_regional_registers` and `public_contracts_and_grants` give each user 3 trial answers in total without one, so call them directly. If the server answers that a key is missing, tell the user to get one at https://entia.systems/mcp-setup. The first 50 queries with data are free for each customer, once, with a verified email (https://entia.systems/mcp-setup#free). Never buy a plan without the user's consent.
- Report only what the tool returns. A missing field is missing: do not read it as zero and do not fill it in.
- Name the sources attributed in the response. The receipt is signed by ENTIA (Ed25519); it is not a qualified eIDAS signature.
- Sole traders and directors are never returned.
