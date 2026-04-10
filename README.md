# Agent Skills

Reusable AI agent skills for a financial analysis pipeline. Compatible with [Claude Code](https://claude.ai/code), [Multica](https://multica.ai), and any agent platform that supports the `SKILL.md` format.

## Skills

| Skill | Description |
|-------|-------------|
| [financial-statements](skills/financial-statements/) | Extract IS, BS, Revenue Segments, and Cash Flow from SEC EDGAR 10-Q/10-K filings into Excel |
| [guidance-research](skills/guidance-research/) | Compile management guidance from earnings calls, press releases, and filings into a structured markdown doc |
| [forecast-model](skills/forecast-model/) | Add a 2-year quarterly forecast overlay to an extraction workbook, with an editable Assumptions sheet |
| [valuation-bands](skills/valuation-bands/) | Add a forward valuation multiple bands chart (EV/EBITDA or P/E) to an existing workbook |
| [price-target](skills/price-target/) | Derive an implied share price from forecast earnings with bull/base/bear scenarios and sensitivity table |

## Pipeline

These skills form a 5-step pipeline:

```
financial-statements (1) → guidance-research (2) → forecast-model (3) → valuation-bands (4) → price-target (5)
```

## Usage in Multica

Import any skill via its `skills.sh` URL:

```
https://skills.sh/dinohsu1011-art/agent-skills/financial-statements
https://skills.sh/dinohsu1011-art/agent-skills/guidance-research
https://skills.sh/dinohsu1011-art/agent-skills/forecast-model
https://skills.sh/dinohsu1011-art/agent-skills/valuation-bands
https://skills.sh/dinohsu1011-art/agent-skills/price-target
```
