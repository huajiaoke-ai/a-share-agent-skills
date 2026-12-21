<p align="center">
  <img src="assets/banner.svg" alt="A-Share Agent Skills" width="100%">
</p>

<h1 align="center">A-Share Agent Skills</h1>

<p align="center">
  <strong>14 fully automatable A-share research skills: briefings, filings, valuation, risk</strong><br>
  Facts and frameworks only — no price predictions, no stock tips, no return promises.
</p>

<p align="center">
  <a href="README.md"><img alt="中文" src="https://img.shields.io/badge/lang-中文-red"></a>
  <a href="README.en.md"><img alt="English" src="https://img.shields.io/badge/lang-English-blue"></a>
  <a href="https://github.com/huajiaoke-ai/a-share-agent-skills/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/huajiaoke-ai/a-share-agent-skills?style=social"></a>
  <img alt="Skills" src="https://img.shields.io/badge/skills-14-brightgreen">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-yellow"></a>
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-orange"></a>
</p>

<p align="center">
  <a href="#-skill-library">📚 Skill Library</a> ·
  <a href="#quick-start">🚀 Quick Start</a> ·
  <a href="#fully-automated-daily-briefing">🤖 Automation</a> ·
  <a href="CONTRIBUTING.md">🤝 Contribute</a>
</p>

| 🔍 Source Checking | 🧭 Framework Analysis | ⚠️ Risk Notes |
|---|---|---|
| Every fact carries source & definition | Fixed frameworks, not gut feeling | Boundaries built into every skill |

> ⚠️ Research methods only. **Not investment advice.** No price predictions, no specific stock recommendations, no return promises.

## 📚 Skill Library

**14 skills**, each in Chinese (`SKILL.md`) and English (`SKILL.en.md`), grouped by use:

### Briefing & Monitoring (3)

| Skill | Name | Use it for |
|---|---|---|
| [daily-briefing](skills/daily-briefing/SKILL.en.md) | Daily Market Briefing | Structured pre-open / post-close daily briefing |
| [watchlist-monitor](skills/watchlist-monitor/SKILL.en.md) | Watchlist Monitoring | Scheduled scan of announcements, moves and earnings calendar |
| [announcement-reader](skills/announcement-reader/SKILL.en.md) | Announcement Reader | Read long announcements in minutes: facts, amounts, impact, red flags |

### Macro & Industry (3)

| Skill | Name | Use it for |
|---|---|---|
| [macro-policy](skills/macro-policy/SKILL.en.md) | Macro & Policy Reading | Trace how monetary, fiscal and industrial policies transmit |
| [industry-chain](skills/industry-chain/SKILL.en.md) | Industry Chain Analysis | Map upstream/midstream/downstream, bargaining power and cycle position |
| [capital-flow](skills/capital-flow/SKILL.en.md) | Capital Flows & Northbound | Read northbound, margin and ETF flows correctly |

### Company & Valuation (3)

| Skill | Name | Use it for |
|---|---|---|
| [financial-statements](skills/financial-statements/SKILL.en.md) | Financial Statements Analysis | Cross-check income statement, balance sheet and cash flow |
| [valuation](skills/valuation/SKILL.en.md) | Valuation Methods | When PE/PB/PS/DCF apply, and sensitivity analysis |
| [research-report](skills/research-report/SKILL.en.md) | Research Report Teardown | Teardown assumptions, sources and stance of research reports |

### Trading & Risk (4)

| Skill | Name | Use it for |
|---|---|---|
| [technical-trend](skills/technical-trend/SKILL.en.md) | Trend, Volume & Price | Disciplined description of trend, volume-price and levels |
| [news-event](skills/news-event/SKILL.en.md) | Event-Driven Analysis | Break down events and expectation gaps |
| [risk-checklist](skills/risk-checklist/SKILL.en.md) | Risk Checklist | Systematic pre-buy and holding risk review |
| [position-review](skills/position-review/SKILL.en.md) | Position Review | Compare original thesis with current facts |

### People & Views (1)

| Skill | Name | Use it for |
|---|---|---|
| [investor-timeline](skills/investor-timeline/SKILL.en.md) | Investor Statement Timeline | Organize an investor's public statements chronologically and check them |

## Quick Start

Drop a skill folder into your agent's skills directory, or paste `SKILL.md` / `SKILL.en.md` into a chat, then ask:

```text
Use daily-briefing to generate today's briefing: macro, industry and
announcements since last night, every item sourced, watchlist items separated.
```

```text
Use financial-statements on this company's latest quarterly report:
earnings quality, cash content, balance-sheet risks. No buy/sell advice.
```

## Fully Automated Daily Briefing

With a scheduler-capable agent, the briefing runs itself:

1. **Trigger** — every trading day before open (or after close);
2. **Collect** — public financial news, official releases, exchange announcements in the time window;
3. **Verify** — tag sources and timestamps, merge duplicates, flag single-source items;
4. **Generate** — fill the `daily-briefing` template, cross-check against your watchlist;
5. **Deliver & archive** — push to chat/email and archive by date for later review.

The same pattern extends to `watchlist-monitor` and `announcement-reader`.

## Disclaimer

For learning and research only. Not investment advice. No price predictions, no specific stock recommendations, no return promises. Verify against original public disclosures; decisions and risks are yours.

## License

MIT
