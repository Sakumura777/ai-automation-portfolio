# 演示01：每日经营/资讯简报（n8n）

定时抓取公开 RSS → 清洗去重 → 按关键词相关度排序 → 生成 Markdown 简报 → 邮件/Webhook 推送（占位）。

## 流程

```
手动触发（演示） ─┐
                  ├→ 配置 → 读取RSS → 清洗去重打分 → 生成Markdown简报 ─┬→ 发送邮件（占位，默认禁用）
定时触发 08:00 ───┘                                                     └→ 推送Webhook（占位，默认禁用）
```

## 导入

1. 打开 n8n → 右上角 `...` → **Import from File** → 选择 `daily-briefing.workflow.json`。
2. 点「手动触发（演示）」→ **Execute Workflow**，即可用默认公开 RSS（Hacker News 前页）跑通，输出在「生成Markdown简报」节点的 `markdown` 字段。
3. 确认无误后激活工作流（Active 开关），每天 08:00（n8n 实例时区）自动运行；实例时区建议设为 `Asia/Shanghai`（环境变量 `GENERIC_TIMEZONE`）。

## 配置

| 位置 | 改什么 |
|---|---|
| 「配置」节点 `rssUrl` | 换成客户授权的公开 RSS 地址；多源时复制「读取RSS」节点并合并 |
| 「配置」节点 `keywords` | 逗号分隔，命中越多排序越靠前 |
| 「配置」节点 `maxItems` | 简报条数上限，默认 10 |
| 「定时触发」节点 | cron 表达式，默认 `0 8 * * *` |

## AI 摘要（占位说明）

默认用本地抽取式摘要，**不需要任何 API Key 即可演示**。「生成Markdown简报」节点同时输出 `aiPrompt` 字段（现成提示词+条目全文）。接入大模型时：

1. 在「生成Markdown简报」后加 HTTP Request 或对应模型节点，把 `aiPrompt` 作为输入；
2. 密钥放 n8n **凭据管理**（Credentials），不要写死在节点参数里；
3. 使用客户自有、合规的模型账号；AI 输出上线前人工复核。

## 推送（占位说明）

- **邮件**：「发送邮件」节点默认禁用。启用前新建 SMTP 凭据并绑定，改掉 `YOUR_FROM_EMAIL@example.com` / `YOUR_TO_EMAIL@example.com`。
- **Webhook**：「推送Webhook」节点默认禁用。把 `YOUR_WEBHOOK_URL` 换成企业微信/飞书/Slack 机器人地址，并按对方格式调整 `jsonBody`。

## 边界

- 只抓公开 RSS，不绕登录、不绕付费墙、不违反源站条款；注意源站更新频率，别高频请求。
- 简报是信息整理，不构成经营/投资建议；关键数字以原始来源为准。
