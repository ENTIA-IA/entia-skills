---
name: entia-public-contracts
description: "List the public contracts a company has won and the grants it has received. Use to see whether a counterparty works with the public sector."
metadata:
  version: 0.2.0
  mcp_tool: contratos_y_ayudas
---

# entia-public-contracts

Call `contratos_y_ayudas` with the identifier. Spain covers PLACSP and BDNS; other countries return TED award notices and CORDIS projects.

For a Spanish company, `habilitaciones` (by `nif`) tells whether it is in one of five regional registers: cooperatives of Andalusia and Galicia, industrial safety agents of Catalonia, installation companies of Aragon and social care centre owners of Madrid.

## Price

`contratos_y_ayudas`: EUR 0.10 per query with data. `habilitaciones`: EUR 0.05 per query with data.

Prices exclude taxes and are the same in every country.

## Rules

- Spain: pass `nif` (NIF/CIF of a legal entity). FR, GB, NO, FI, EE, IE: pass `pais` + `id` (official register number). Any country: `pais: "LEI"` + `id`.
- If you do not know which identifier a country needs, call `cobertura` first. It is free and needs no key.
- Every paid tool needs an ENTIA API key. If the server answers that a key is missing, tell the user to get one at https://entia.systems/mcp-setup. Never buy a plan without the user's consent.
- Report only what the tool returns. A missing field is missing: do not read it as zero and do not fill it in.
- Name the sources attributed in the response. The receipt is signed by ENTIA (Ed25519); it is not a qualified eIDAS signature.
- Sole traders and directors are never returned.
