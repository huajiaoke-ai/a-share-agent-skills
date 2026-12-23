---
name: capital-flow
description: Use when the user needs Capital Flows & Northbound (capital-flow). Read northbound, margin and ETF flows correctly. This skill documents research methods only. It is not investment advice, does not predict price moves, does not recommend specific stocks, and promises no returns. Verify 
---

# Capital Flows & Northbound (capital-flow)

> Read northbound, margin and ETF flows correctly. This skill documents research methods only. It is not investment advice, does not predict price moves, does not recommend specific stocks, and promises no returns. Verify all data against original public disclosures.

## When to use

Use this skill when you need a disciplined, source-checked workflow for this task in A-share research. Pair it with scheduled runs for fully automated briefings where relevant.

## Data needed (public source types)

- Public market data, exchange disclosures, company filings and official releases
- User-provided watchlists or position notes
- State clearly when data is missing; never fabricate figures

## Workflow

1. 看趋势不看单日：用 5/20 日滚动口径
2. 区分主动配置与被动跟踪（指数调整、ETF 申赎）
3. 融资余额变化与市场涨跌的领先/滞后关系
4. 资金信号与基本面信号交叉验证，避免单一指标决策
5. 标注数据口径变更（如披露规则调整）带来的不可比

## Output template

```markdown
# Capital Flows & Northbound · {date / subject}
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
