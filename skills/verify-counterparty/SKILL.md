---
name: entia-verify-counterparty
description: "Check that a company exists in its official register and get its legal identity. Use before contracting, paying or onboarding a company, or when the user asks who a company is or whether it is real."
metadata:
  version: 0.2.0
  mcp_tool: verificar_empresa
---

# entia-verify-counterparty

Call `verificar_empresa` with the identifier. In Spain you can also pass the exact legal name in `nombre`.

If the user needs the Spanish Commercial Registry sheet (Hoja) and BORME acts, call `verificar_empresa_registro` afterwards. It is Spain only and costs more, so check `verificar_empresa` first.

## Price

`verificar_empresa`: EUR 0.05 when the company is found. `verificar_empresa_registro`: EUR 0.50 when a sheet is returned. Nothing is charged when nothing is found or the call fails.

Prices exclude taxes and are the same in every country.

## Rules

- Spain: pass `nif` (NIF/CIF of a legal entity). FR, GB, NO, FI, EE, IE: pass `pais` + `id` (official register number). Any country: `pais: "LEI"` + `id`.
- If you do not know which identifier a country needs, call `cobertura` first. It is free and needs no key.
- Every paid tool needs an ENTIA API key. If the server answers that a key is missing, tell the user to get one at https://entia.systems/mcp-setup. Never buy a plan without the user's consent.
- Report only what the tool returns. A missing field is missing: do not read it as zero and do not fill it in.
- Name the sources attributed in the response. The receipt is signed by ENTIA (Ed25519); it is not a qualified eIDAS signature.
- Sole traders and directors are never returned.
