---
name: financial-statements
description: Use when the user needs Financial Statements Analysis (financial-statements). Cross-check income statement, balance sheet and cash flow. This skill documents research methods only. It is not investment advice, does not predict price moves, does not recommend specific stocks, and promises no return
---

# Financial Statements Analysis (financial-statements)

> Cross-check income statement, balance sheet and cash flow. This skill documents research methods only. It is not investment advice, does not predict price moves, does not recommend specific stocks, and promises no returns. Verify all data against original public disclosures.

## When to use

Use this skill when you need a disciplined, source-checked workflow for this task in A-share research. Pair it with scheduled runs for fully automated briefings where relevant.

## Data needed (public source types)

- Public market data, exchange disclosures, company filings and official releases
- User-provided watchlists or position notes
- State clearly when data is missing; never fabricate figures

## Workflow

1. 利润表：营收与利润增速、毛利率、费用率、非经常性损益占比
2. 现金流量表：经营现金流与净利润的匹配度（现金含量）
3. 资产负债表：应收、存货、商誉、有息负债的变化与原因
4. 三表交叉：利润增长但现金流恶化、应收暴增等异常信号
5. 与同行及自身历史对比，标注口径差异

## Output template

```markdown
# Financial Statements Analysis · {date / subject}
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
