# Profit Growth Audit

A Claude skill that runs the Intelligems Profit Growth framework against a Shopify store via the Intelligems MCP. Pulls live analytics, scores six profit levers, diagnoses past tests against the three test-design rules, and proposes three specific next tests — each with concrete SKUs, dollar levels, durations, and decision rules.

## Why this exists

Most "CRO audits" lead with conversion rate and quietly lose money. A test wins on CR by pulling in marginal converters with smaller, lower-margin carts — net profit per visitor drops. The Intelligems Profit Growth framework replaces CR with **PPV (profit per visitor)** as the north-star metric, covers six levers instead of one, and enforces three test-design rules that keep you from acting on noise. This skill turns that framework into a one-prompt audit.

## Requirements

- A Shopify store connected to an [Intelligems](https://www.intelligems.io/) account.
- The Intelligems MCP server installed and connected in your Claude environment. Once connected, tools like `list_organizations`, `get_sales_overview`, `get_sitewide_order_distribution`, and `list_experiments` appear in your tool list.
- Claude Code, Claude Desktop, or any other agent that loads skills from `~/.claude/skills/`.

The skill is read-only on the MCP — nothing is written back to Intelligems.

## Install

```bash
git clone https://github.com/Victorpay1/profit-growth-audit.git ~/.claude/skills/profit-growth-audit
```

That's it. `/profit-growth-audit` is now available as a slash command, and the skill auto-triggers on the trigger phrases below.

## Usage

Invoke any of these:

- `/profit-growth-audit`
- "Run a profit growth audit on \<store\>"
- "Audit this store on the framework"
- "What should we test next on \<store\>?"
- "Score \<store\> on profit growth"

The skill will ask two questions to set scope (which organization, what time window — default 90 days), then run the audit in chat. Output is Markdown with five sections:

1. **Master equation** — visitors × conversion × AOV × margin = profit dollars, plus PPV as the headline.
2. **Six-lever scorecard** — Base Pricing, Promotions, AOV Builders, Acquisition, Inventory, Personalization. Each lever scored 0–3 with a concrete proposed test.
3. **Test-design diagnostic** — every concluded experiment checked against the three rules (≥500 orders/var, ≥14 days, ≥10% revenue segment). PASS / WARN / FAIL verdicts.
4. **PPV check** — flags any rolled-out test that won on CR but lost on PPV, with a rollback math estimate.
5. **Top 3 tests** — ranked by impact × feasibility, each with audience, variants, split, duration, and a PPV-based decision rule.

At the end, the skill offers an optional **visual HTML dashboard** that renders the audit as a self-contained single-page document at `/tmp/profit-growth-audit-<org>-<timestamp>.html`. Accept the offer (e.g. "yes, dashboard please") and the skill populates `dashboard-template.html` with your audit data and opens it.

## What you get

- A merchant-readable Markdown audit grounded entirely in numbers the MCP returned. No invented benchmarks.
- An optional visual dashboard (one HTML file, no build step, no external data — drop-in shareable).
- Three concrete proposed tests with break-even math, holdouts, and PPV-based ship rules.

## What this skill doesn't do

- Doesn't call `create_experience` or `update_experience`. Read-only on the MCP — proposals only. You launch tests through your normal Intelligems flow.
- Doesn't invent industry benchmarks ("typical PPV for tea is $0.50–0.70"). Every cited number comes from the MCP.
- Doesn't write files outside `/tmp/`. The chat audit is the default output; the dashboard is the one opt-in HTML export.
- Doesn't bend the framework. If you ask mid-audit to "skip the WIP levers" or "lead with conversion rate", the skill refuses and restates — the framework is the value.

## About

Built by Victor Paytuvi on the marketing team at [Intelligems](https://www.intelligems.io/) to operationalize the Profit Growth framework as a Claude skill. The framework itself is Intelligems' methodology — this skill is the wrapper that turns it into a one-prompt audit you can run on any Shopify store hooked up to the Intelligems MCP.

## License

MIT. See [LICENSE](LICENSE).
