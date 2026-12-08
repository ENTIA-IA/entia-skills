# ENTIA Skills for AI Agents

> Business identity verification skills for AI agents, backed by the ENTIA MCP server.
> Built on Anthropic's Claude Agent SDK skill system.

## Status

The skills call the remote ENTIA MCP server (`https://mcp.entia.systems/mcp`). That server is **currently paused for data maintenance** and does not serve tools while the pause is active. Check https://mcp.entia.systems/health before installing.

## Install

### Claude Code

```
/plugin marketplace add ENTIA-IA/entia-skills
/plugin install entia-skills@entia
```

### Other AI agents (Cursor, Codex, Windsurf, Gemini CLI)

```
npx skills add ENTIA-IA/entia-skills
```

## Skills included (5)

| Skill | What it does | MCP tool |
|---|---|---|
| `verify-company` | Canonical identity of a business entity (legal name, tax ID, LEI), legal status and cross-source flags | `entity_lookup` |
| `verify-vat` | EU VAT number validation against the official VIES system | `verify_vat` |
| `zone-intelligence` | Socioeconomic profile of a Spanish postal code (AEAT, SEPE, INE, DIRCE) | `zone_profile` |
| `bulk-discovery` | Search for entities by sector, country and location | `search_entities` + `entity_lookup` |
| `full-dossier` | Aggregated business dossier in a single call | `get_full_dossier` |

Four earlier skills (`due-diligence-full`, `competitive-analysis`, `monitor-changes`, `prove-citation`) are archived in `_archive_v1.0.0_skills_pending_v0.2/` and are not part of the current release. See `CHANGELOG.md`.

## Data sources

Entity data is taken from official business registries and public sources, including Companies House (UK), BORME (Spain), Sirene INSEE (France), Brreg (Norway), PRH (Finland), GLEIF and VIES. Each response states which sources corroborate the data it returns.

## What ENTIA does not claim

- The corpus is **not** signed with a qualified electronic signature (QES) under eIDAS. An earlier version of this README said it was; that was incorrect.
- Individual records are not qualified trust-service outputs.

## Pricing

Tiers and limits are published in machine-readable form at https://entia.systems/.well-known/ai-pricing.json.

## About

ENTIA Systems is operated by PrecisionAI Marketing OÜ, Tallinn, Estonia (Registrikood 17048063, DUNS 565868914).

- https://entia.systems
- fv@entia.systems

## License

Apache-2.0
