---
name: watchlist-monitor
description: Use when the user needs Watchlist Monitoring (watchlist-monitor). Scheduled scan of announcements, moves and earnings calendar. This skill documents research methods only. It is not investment advice, does not predict price moves, does not recommend specific stocks, and promises no ret
---

# Watchlist Monitoring (watchlist-monitor)

> Scheduled scan of announcements, moves and earnings calendar. This skill documents research methods only. It is not investment advice, does not predict price moves, does not recommend specific stocks, and promises no returns. Verify all data against original public disclosures.

## When to use

Use this skill when you need a disciplined, source-checked workflow for this task in A-share research. Pair it with scheduled runs for fully automated briefings where relevant.

## Data needed (public source types)

- Public market data, exchange disclosures, company filings and official releases
- User-provided watchlists or position notes
- State clearly when data is missing; never fabricate figures

## Workflow

1. 扫描时间窗内自选股的新公告，按重要性分级
2. 价格异动只报事实与幅度，不猜原因；有公开原因才标注
3. 财报/解禁/股东大会等公开日程提前提醒
4. 无动态的股票合并一行，不刷屏
5. 输出可直接转发到聊天/邮件的简洁版

## Output template

```markdown
# Watchlist Monitoring · {date / subject}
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
