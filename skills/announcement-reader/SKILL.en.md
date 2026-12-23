---
name: announcement-reader
description: Use when the user needs Announcement Reader (announcement-reader). Read long announcements in minutes: facts, amounts, impact, red flags. This skill documents research methods only. It is not investment advice, does not predict price moves, does not recommend specific stocks, and promis
---

# Announcement Reader (announcement-reader)

> Read long announcements in minutes: facts, amounts, impact, red flags. This skill documents research methods only. It is not investment advice, does not predict price moves, does not recommend specific stocks, and promises no returns. Verify all data against original public disclosures.

## When to use

Use this skill when you need a disciplined, source-checked workflow for this task in A-share research. Pair it with scheduled runs for fully automated briefings where relevant.

## Data needed (public source types)

- Public market data, exchange disclosures, company filings and official releases
- User-provided watchlists or position notes
- State clearly when data is missing; never fabricate figures

## Workflow

1. 一句话说清公告类型与核心事项
2. 关键数字表：金额、比例、价格、期限，与公司净资产/市值对照
3. 交易对方与关联关系核查
4. 对报表的影响路径：资产、利润、股本、现金流
5. 疑点与后续节点：审批、条件、失败情形

## Output template

```markdown
# Announcement Reader · {date / subject}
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
