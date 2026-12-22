# ENTIA Skills for AI Agents

> Counterparty verification skills for AI agents, backed by the ENTIA MCP server.
> Built on Anthropic's Claude Agent SDK skill system.

## Status

The skills call the remote ENTIA MCP server (`https://mcp.entia.systems/mcp`), which serves 8 tools. `cobertura` is free and needs no key; the other 7 need an API key from https://entia.systems/mcp-setup. There is no free plan.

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
| `verify-counterparty` | Check that a company exists in its official register and get its legal identity | `verificar_empresa` |
| `screen-sanctions` | Screen a company against the EU, UN, OFAC and UK consolidated sanctions lists (entities only) | `riesgo_sanciones` |
| `public-contracts` | List the public contracts a company has won and the grants it has received | `contratos_y_ayudas` |
| `counterparty-file` | Get the full counterparty file of one company in a single call and a single receipt: register identity, sanctions screening, public contracts and grants | `expediente_contraparte` |
| `watch-counterparty` | Keep watching a company and read alerts when its register data, sanctions status or public contracts change | `vigilar_contraparte` |

The five skills of v0.1.0 used tools that the server no longer has. They are kept for reference in `_archive_v0.1.0_retired_tools/` and are not installed. See `CHANGELOG.md`.

## Coverage

16,405,439 companies can be checked across 6 national registers (France 9,011,230, United Kingdom 5,500,174, Norway 696,146, Spain 528,127, Estonia 348,865, Ireland 320,897), plus Finland and 3,130,845 active LEI entities worldwide. Counted in each official register on 2026-12-21; the `cobertura` tool returns the current figure. Sources and licences: https://entia.systems/mcp-sources.

## What ENTIA does not claim

- The corpus is **not** signed with a qualified electronic signature (QES) under eIDAS. An earlier version of this README said it was; that was incorrect.
- Individual records are not qualified trust-service outputs.

## Pricing

Pay per query with data from EUR 0.05 (Por uso), BUILD EUR 99/month, INTEGRATE EUR 399/month. Prices exclude taxes. Canonical prices: https://entia.systems/.well-known/ai-pricing.json.

## About

ENTIA Systems is operated by PrecisionAI Marketing OÜ, Tallinn, Estonia (Registrikood 17048063, DUNS 565868914).

- https://entia.systems
- fv@entia.systems

## License

Apache-2.0
