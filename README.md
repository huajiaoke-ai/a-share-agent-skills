<p align="center">
  <img src="assets/banner.svg" alt="A-Share Agent Skills · A股财经 Agent 库" width="100%">
</p>

<h1 align="center">A-Share Agent Skills · A股财经 Agent 库</h1>

<p align="center">
  <strong>14 个可全自动运行的 A 股财经研究 Skill：简报、财报、估值、风控，一套齐</strong><br>
  只做事实核查与框架分析，不预测涨跌、不推荐股票、不承诺收益。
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
  <a href="#-skill-库">📚 Skill 库</a> ·
  <a href="#快速开始">🚀 快速开始</a> ·
  <a href="#全自动每日简报工作流">🤖 全自动工作流</a> ·
  <a href="CONTRIBUTING.md">🤝 参与贡献</a>
</p>

| 🔍 数据核查 | 🧭 框架分析 | ⚠️ 风险提示 |
|---|---|---|
| 每条信息标注来源与口径 | 用固定框架拆问题，不凭感觉 | 每个 Skill 内置边界与误用说明 |

> ⚠️ 本仓库为财经研究方法整理，**不构成投资建议**，不预测涨跌、不推荐具体股票、不承诺收益。

## 📚 Skill 库

共 **14 个 Skill**，每个含中文版 `SKILL.md` 与英文版 `SKILL.en.md`，按用途分类：

### 简报与监控（3）

| Skill | 名称 | 用途 |
|---|---|---|
| [daily-briefing](skills/daily-briefing/SKILL.md) | 每日财经简报 | 每天开盘前/收盘后生成结构化财经简报 |
| [watchlist-monitor](skills/watchlist-monitor/SKILL.md) | 自选股监控 | 自选股公告、异动、财报日历的定期扫描 |
| [announcement-reader](skills/announcement-reader/SKILL.md) | 公告速读 | 长公告三分钟读懂：事实、金额、影响、疑点 |

### 宏观与行业（3）

| Skill | 名称 | 用途 |
|---|---|---|
| [macro-policy](skills/macro-policy/SKILL.md) | 宏观政策解读 | 解读货币、财政、产业政策的传导路径 |
| [industry-chain](skills/industry-chain/SKILL.md) | 产业链分析 | 拆上中下游、议价权与周期位置 |
| [capital-flow](skills/capital-flow/SKILL.md) | 资金面与北向资金 | 北向、融资融券、ETF 申赎等资金信号的正确读法 |

### 公司与估值（3）

| Skill | 名称 | 用途 |
|---|---|---|
| [financial-statements](skills/financial-statements/SKILL.md) | 财报三表分析 | 利润表、资产负债表、现金流量表交叉核查 |
| [valuation](skills/valuation/SKILL.md) | 估值方法 | PE/PB/PS/DCF 的适用条件与敏感性 |
| [research-report](skills/research-report/SKILL.md) | 研报拆解 | 拆研报的假设、数据来源与利益立场 |

### 交易与风控（4）

| Skill | 名称 | 用途 |
|---|---|---|
| [technical-trend](skills/technical-trend/SKILL.md) | 趋势与量价 | 趋势、量价、支撑阻力的纪律化描述 |
| [news-event](skills/news-event/SKILL.md) | 事件驱动 | 公告、业绩、政策事件的影响拆解与预期差 |
| [risk-checklist](skills/risk-checklist/SKILL.md) | 风险清单 | 买入前/持有中的系统化风险排查 |
| [position-review](skills/position-review/SKILL.md) | 持仓复盘 | 用买入逻辑对照现状，区分对错与运气 |

### 人物与观点（1）

| Skill | 名称 | 用途 |
|---|---|---|
| [investor-timeline](skills/investor-timeline/SKILL.md) | 投资人言论时间线 | 把投资人的公开言论按时间线整理、对照验证 |

## 快速开始

把某个 Skill 目录放进你的 Agent 的 skills 目录，或直接把 `SKILL.md` 内容贴进对话，然后这样提问：

```text
用 daily-briefing 生成今天的财经简报：覆盖昨晚到今早的宏观、行业、公告，
每条标注来源，最后单列与我自选股相关的部分。
```

```text
用 financial-statements 分析这家公司最新季报：盈利质量、现金含量、
资产负债风险点，异常信号单独列。不要给买卖建议。
```

```text
用 risk-checklist 排查我持仓里每家公司的公开风险信号，
逐项标注已核查/待核/无法核查。
```

## 全自动每日简报工作流

配合支持定时任务的 Agent，可以全自动跑每日简报，示例流程：

1. **定时触发**：每个交易日开盘前（或收盘后）自动启动；
2. **抓取新闻**：从公开财经新闻、官方发布、交易所公告中收集时间窗内信息；
3. **核查去重**：标注来源与发布时间，合并重复转载，单一来源信息标「待核查」；
4. **框架生成**：按 `daily-briefing` 的输出模板分类成简报，与自选股清单交叉比对；
5. **推送归档**：发送到聊天/邮件，并按日期归档，方便用 `investor-timeline`、`position-review` 做长期复盘。

同一套路可扩展到 `watchlist-monitor`（自选股公告扫描）和 `announcement-reader`（新公告自动速读）。

## 免责声明

本仓库内容为学习与研究用途的方法整理，不构成投资建议，不预测任何证券价格走势，不推荐具体股票，不承诺收益。所有分析应以公开披露原文为准，投资决策与风险由使用者自行承担。如有权利问题请提 Issue 处理。

## License

MIT
