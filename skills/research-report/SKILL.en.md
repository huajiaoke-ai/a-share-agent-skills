---
name: research-report
description: Use when the user needs Research Report Teardown (research-report). Teardown assumptions, sources and stance of research reports. This skill documents research methods only. It is not investment advice, does not predict price moves, does not recommend specific stocks, and promises no ret
---

# Research Report Teardown (research-report)

> Teardown assumptions, sources and stance of research reports. This skill documents research methods only. It is not investment advice, does not predict price moves, does not recommend specific stocks, and promises no returns. Verify all data against original public disclosures.

## When to use

Use this skill when you need a disciplined, source-checked workflow for this task in A-share research. Pair it with scheduled runs for fully automated briefings where relevant.

## Data needed (public source types)

- Public market data, exchange disclosures, company filings and official releases
- User-provided watchlists or position notes
- State clearly when data is missing; never fabricate figures

## Workflow

1. 提取核心结论与目标价背后的关键假设
2. 数据溯源：每个关键数字能否在公开披露中找到
3. 假设压力测试：增速/毛利率假设下调后结论是否成立
4. 立场识别：评级分布、与承销/持仓的公开关系
5. 与自己框架对照：同意、存疑、反对各列依据

## Output template

```markdown
# Research Report Teardown · {date / subject}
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
