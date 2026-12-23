---
name: position-review
description: Use when the user needs Position Review (position-review). Compare original thesis with current facts. This skill documents research methods only. It is not investment advice, does not predict price moves, does not recommend specific stocks, and promises no returns. Verify all d
---

# Position Review (position-review)

> Compare original thesis with current facts. This skill documents research methods only. It is not investment advice, does not predict price moves, does not recommend specific stocks, and promises no returns. Verify all data against original public disclosures.

## When to use

Use this skill when you need a disciplined, source-checked workflow for this task in A-share research. Pair it with scheduled runs for fully automated briefings where relevant.

## Data needed (public source types)

- Public market data, exchange disclosures, company filings and official releases
- User-provided watchlists or position notes
- State clearly when data is missing; never fabricate figures

## Workflow

1. 还原买入逻辑：当时的核心假设是什么
2. 逐条对照：假设被验证、被证伪、还是尚未验证
3. 归因：收益/亏损来自行业、个股、仓位还是运气
4. 情绪审计：有没有追涨杀跌、锚定成本价
5. 形成规则：下次同类情形的纪律改进

## Output template

```markdown
# Position Review · {date / subject}
## Summary (facts only)
## Analysis
## Watch items
## Sources & definitions
## Risk note (not investment advice)
```

## Boundaries

- Not investment advice: no buy/sell/hold conclusions.
- No price predictions, no return promises, no specific stock recommendations.
- Re-verify when data is stale or definitions change.
