# AI Automation Portfolio / AI 自动化工作流作品集

Practical n8n workflows for lead routing and daily briefings — each demo ships with an importable workflow JSON, fictional sample data, and setup notes.

用 n8n 把线索整理、每日简报等重复流程做成可演示、可交付的自动化系统。每个作品附可导入的工作流 JSON、虚构测试数据与配置说明。

## Demos / 作品

| Demo | What it does / 解决什么问题 | Status / 状态 |
|---|---|---|
| [02 · Lead routing 线索整理跟进](demos/02-lead-routing/) | Form leads are cleaned, deduplicated, scored and graded automatically, with a follow-up draft per lead. 表单线索自动清洗、去重、打分分级，附跟进话术草稿。 | Runnable demo 可运行演示 |
| [01 · Daily briefing 每日简报](demos/01-daily-briefing/) | Public RSS feeds are deduplicated, ranked by keyword relevance and turned into a Markdown briefing every morning. 公开 RSS 自动去重、按关键词排序，生成每日 Markdown 简报。 | Runnable demo 可运行演示 |
| 03 · FAQ knowledge base 客服知识库 | Planned. 规划中，尚未制作。 | Planned 规划中 |

## Run a demo / 运行演示

1. Open your n8n instance → `...` → **Import from File**.
2. Pick a `*.workflow.json` from `demos/`.
3. Click **Execute Workflow** — no API key needed. Demo 02 ships with built-in fictional sample data (pinData); Demo 01 fetches a public RSS feed live, so it needs internet access.

打开 n8n → 右上角 `...` → **Import from File** → 选择任一 `*.workflow.json` → **Execute Workflow**，无需任何 API Key。演示02 内置虚构测试数据（pinData）；演示01 实时抓取公开 RSS，需要联网。

> Status note / 状态说明：两个工作流已通过本地代码逻辑测试（虚构数据），尚未在真实 n8n 实例中完成导入实测，实测完成后更新本说明。Workflow logic has been tested locally with sample data; a live n8n import test is still pending.

## Scope & boundaries / 服务范围与边界

- Deployment preferably runs on the client's own server and accounts. 部署优先使用客户自有服务器与账号。
- No accounts, API keys, or credits for sale. 不提供账号、API Key 或调用额度。
- No revenue or conversion promises; sample data is fictional. 不承诺收入或转化结果；演示数据均为虚构。
- Personal data in leads is processed only within the client's authorization. 线索中的个人信息只在客户授权范围内处理。
