---
name: investor-timeline
description: Use when the user needs Investor Statement Timeline (investor-timeline). Organize an investor's public statements chronologically and check them. This skill documents research methods only. It is not investment advice, does not predict price moves, does not recommend specific stocks, and prom
---

# Investor Statement Timeline (investor-timeline)

> Organize an investor's public statements chronologically and check them. This skill documents research methods only. It is not investment advice, does not predict price moves, does not recommend specific stocks, and promises no returns. Verify all data against original public disclosures.

## When to use

Use this skill when you need a disciplined, source-checked workflow for this task in A-share research. Pair it with scheduled runs for fully automated briefings where relevant.

## Data needed (public source types)

- Public market data, exchange disclosures, company filings and official releases
- User-provided watchlists or position notes
- State clearly when data is missing; never fabricate figures

## Workflow

1. 只收录可查出处的公开言论，标注日期、场合、原文链接类型
2. 按主题归类：宏观、行业、个股、方法论
3. 观点演变：同一主题前后表述的变化及当时背景
4. 事后验证：用公开数据对照，但区分判断对错与运气
5. 不收录传闻、二手转述无出处的「语录」

## Output template

```markdown
# Investor Statement Timeline · {date / subject}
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
