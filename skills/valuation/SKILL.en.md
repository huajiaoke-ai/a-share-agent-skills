---
name: valuation
description: Use when the user needs Valuation Methods (valuation). When PE/PB/PS/DCF apply, and sensitivity analysis. This skill documents research methods only. It is not investment advice, does not predict price moves, does not recommend specific stocks, and promises no returns. Verif
---

# Valuation Methods (valuation)

> When PE/PB/PS/DCF apply, and sensitivity analysis. This skill documents research methods only. It is not investment advice, does not predict price moves, does not recommend specific stocks, and promises no returns. Verify all data against original public disclosures.

## When to use

Use this skill when you need a disciplined, source-checked workflow for this task in A-share research. Pair it with scheduled runs for fully automated briefings where relevant.

## Data needed (public source types)

- Public market data, exchange disclosures, company filings and official releases
- User-provided watchlists or position notes
- State clearly when data is missing; never fabricate figures

## Workflow

1. 先选方法：盈利稳定看 PE，周期/金融看 PB，高成长未盈利看 PS，现金流可预测才用 DCF
2. 可比公司法：选可比集、说明剔除理由、给出分位区间
3. DCF：显式写出增长率、折现率、永续假设，做敏感性表
4. 反推市场隐含预期：当前价格对应什么增速假设
5. 给出估值区间而非单点，标注假设变化的影响

## Output template

```markdown
# Valuation Methods · {date / subject}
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
