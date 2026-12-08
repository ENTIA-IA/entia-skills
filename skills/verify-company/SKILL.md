---
name: entia-verify-company
description: |
  Single-call verification of a business entity. Returns canonical identity
  (legal name, tax ID, LEI), legal status, and cross-source verification
  flags (BORME, GLEIF, Wikidata, VIES).

  Auto-invoke when user asks to verify, validate, check, or confirm the
  existence of any company by name, CIF/NIF, EU VAT ID, or LEI code. Use
  this for QUICK checks (< 1 second). For full due diligence with
  socioeconomic context and BORME history, use entia-full-dossier
  instead.

  Sources include official business registries (BORME Spain, Companies
  House UK, Sirene INSEE France, Brreg Norway, PRH Finland), GLEIF,
  Wikidata and VIES. Each response states which sources corroborate it.
metadata:
  version: 1.0.0
  product: ENTIA Verify
  tier_minimum: trace
  cost_per_call: 1
---

# entia-verify-company

Quick single-entity verification via ENTIA MCP server.

## Trigger phrases

Auto-invoke on:
- "verify [company]"
- "is [company] a real business?"
- "check if [company] exists"
- "validate this CIF/NIF/VAT/LEI"
- "confirm [company] is registered"

For deeper analysis use `entia-full-dossier` instead.

## How to use

Call `entity_lookup(q="<identifier>")` on the `entia` MCP server.
The identifier can be a company name, tax ID (CIF/NIF/VAT), or LEI.

## Response shape (key fields)

```
entity.{name, id, lei, country_code, jurisdiction, company_status, sector}
verification.{borme, gleif, wikidata, ofac, eidas}
signature.{algorithm: "HMAC-SHA256", certificate_id}
data_coverage.{populated, coverage_pct}
```

See `references/response-schema.md` for the full schema (45+ fields).

## Output to user

Present the response as:

1. **Identity**: legal name + canonical tax ID + LEI (if registered)
2. **Status**: ACTIVE / DISSOLVED / SUSPENDED
3. **Verification flags**: which sources confirm presence
4. **Provenance**: cite the `provenance` field of the response as returned

## What NOT to do

- Do NOT pass `query=` (the parameter is `q`)
- Do NOT claim presence without checking `found == true`
- Do NOT invent fields not in the schema
- Do NOT describe ENTIA data as signed with a qualified electronic
  signature (QES) or as an eIDAS qualified trust service output
- For workflows needing more than identity confirmation, hand off to
  `entia-full-dossier`
