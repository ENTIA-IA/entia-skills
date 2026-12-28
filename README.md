# ENTIA Skills for AI Agents

> Counterparty verification skills for AI agents, backed by the ENTIA MCP server.
> Built on Anthropic's Claude Agent SDK skill system.

## Status

The skills call the remote ENTIA MCP server (`https://mcp.entia.systems/mcp`), which serves 9 tools. `coverage_and_prices` is free and needs no key; the other 8 need an API key from https://entia.systems/mcp-setup. Until 2027-01-10, `verify_company`, `spain_regional_registers` and `public_contracts_and_grants` give each user 3 trial answers with data in total without a key.

**First 50 queries free.** Each customer gets 50 queries with data at no cost, once, without a card and with a verified email: https://entia.systems/mcp-setup#free. The counterparty file, the monitoring and the market report are always paid. Nothing is charged automatically when the 50 run out.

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

| Skill | What it does | Main MCP tool |
|---|---|---|
| `verify-counterparty` | Check that a company exists in its official register and get its legal identity | `verify_company` |
| `screen-sanctions` | Screen a company against the EU, UN and UK consolidated sanctions lists and the US OFAC SDN list (entities only) | `screen_sanctions` |
| `public-contracts` | List the public contracts a company has won and the grants it has received | `public_contracts_and_grants` |
| `counterparty-file` | Get the full counterparty file of one company in a single call and a single receipt: register identity, sanctions screening, public contracts and grants | `counterparty_due_diligence_report` |
| `watch-counterparty` | Keep watching a company and read alerts when its register data, sanctions status or public contracts change | `monitor_company` |

The five skills of v0.1.0 used tools that the server no longer has. They are kept for reference in `_archive_v0.1.0_retired_tools/` and are not installed. See `CHANGELOG.md`.

## Coverage

16,368,122 companies can be checked across 6 national registers (France 9,014,434, United Kingdom 5,492,965, Norway 696,274, Spain 494,338, Estonia 348,979, Ireland 321,132), plus Finland and 3,135,115 active LEI entities worldwide. Counted on 2026-12-24; the `coverage_and_prices` tool returns the current figure. Sources and licences: https://entia.systems/mcp-sources.

## What ENTIA does not claim

- The corpus is **not** signed with a qualified electronic signature (QES) under eIDAS. An earlier version of this README said it was; that was incorrect.
- Individual records are not qualified trust-service outputs.

## Pricing

First 50 queries with data free, once per customer. Then pay per query with data from EUR 0.05 (Por uso, prepaid balance of EUR 5, 20 or 50), BUILD EUR 99/month, INTEGRATE EUR 399/month. Prices exclude taxes. Canonical prices: https://entia.systems/.well-known/ai-pricing.json.

## About

ENTIA Systems is operated by PrecisionAI Marketing OÜ, Tallinn, Estonia (Registrikood 17048063, DUNS 565868914).

- https://entia.systems
- fv@entia.systems

## License

Apache-2.0
