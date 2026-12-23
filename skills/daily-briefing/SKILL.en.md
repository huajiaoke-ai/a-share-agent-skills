---
name: daily-briefing
description: Use when the user needs Daily Market Briefing (daily-briefing). Structured pre-open / post-close daily briefing. This skill documents research methods only. It is not investment advice, does not predict price moves, does not recommend specific stocks, and promises no returns. Verify 
---

# Daily Market Briefing (daily-briefing)

> Structured pre-open / post-close daily briefing. This skill documents research methods only. It is not investment advice, does not predict price moves, does not recommend specific stocks, and promises no returns. Verify all data against original public disclosures.

## When to use

Use this skill when you need a disciplined, source-checked workflow for this task in A-share research. Pair it with scheduled runs for fully automated briefings where relevant.

## Data needed (public source types)

- Public market data, exchange disclosures, company filings and official releases
- User-provided watchlists or position notes
- State clearly when data is missing; never fabricate figures

## Workflow

1. 按时间窗收集新闻，标注每条的来源与发布时间，剔除重复转载
2. 分类：宏观政策 / 行业动态 / 公司公告 / 海外市场 / 今日日程（数据发布、解禁、申购等公开日历）
3. 每条只保留事实 + 一句影响路径说明，不写涨跌预测
4. 与自选股清单交叉比对，单独列出相关条目
5. 末尾列「今日待核查」：来源单一或口径冲突的信息

## Output template

```markdown
# Daily Market Briefing · {date / subject}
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
