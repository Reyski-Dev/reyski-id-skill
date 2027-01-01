# Reyski ID OIDC 接入 Skill

`reyski-id-oidc` 是 Reyski ID（睿思奇开放平台 / Reyski Open）官方维护的 Agent Skill，用来指导 AI 编程 Agent 把应用正确接入 `https://connect.reyski.com` 的 OIDC 登录、登出与事件通知。

它适合正在为网站或服务添加「使用 Reyski ID 登录」的开发者、希望让 Agent 生成可靠 OIDC 客户端代码的团队，以及想避免 PKCE、ID Token 验签、Backchannel Logout、Webhook 签名等常见错误的接入方。

## 安装

通过 skills.sh 安装：

```bash
npx skills add Reyski-Dev/reyski-id-skill --skill reyski-id-oidc
```

也可以把本仓库的 `skills/reyski-id-oidc/` 目录整体复制到项目的 skills 目录（例如 Claude Code 的 `.claude/skills/reyski-id-oidc/`），或其它 Agent 约定的 skills 目录。安装后 Agent 会根据任务自动加载 `SKILL.md`，并按需读取 `references/` 下的细化文档。

## 快速开始

1. 使用 Reyski ID 登录[睿思奇开放平台](https://connect.reyski.com/developer)，阅读并同意[开发者协议](https://connect.reyski.com/developer/agreement)，提交应用、完成域名验证并点击「开通」，获得 `client_id`（`app_...`）与一次性展示的 `client_secret`。
2. 在应用详情页登记回调 URI、Post Logout URI、Backchannel Logout URI 与 Webhook URL，并选择所需 scope（仅 `openid profile email` 子集）。
3. 在项目里安装本 Skill，然后对 Agent 说明目标，例如：

   > 使用 reyski-id-oidc skill，帮我把登录、登出、Backchannel Logout 和 Webhook 接入 Reyski ID。client_id 放在环境变量 `CLIENT_ID` 中，回调地址是 `/auth/callback`。

Agent 会按 `SKILL.md` 的端到端流程实现并自检；端点、同意语义、登出令牌、Webhook 与错误码细节在 `skills/reyski-id-oidc/references/` 中。

## 内容

- `skills/reyski-id-oidc/SKILL.md`：主工作流（何时使用、前置条件、关键事实、端到端步骤、常见错误、安全规则、资源链接）。
- `skills/reyski-id-oidc/references/endpoints.md`：发现文档、端点表、算法与 scope 规则。
- `skills/reyski-id-oidc/references/oidc-flow.md`：授权请求、回调、令牌交换、ID Token 校验、同意语义、刷新、登出与 Backchannel Logout。
- `skills/reyski-id-oidc/references/webhooks.md`：事件类型、请求头、签名格式、幂等、重试与验签示例。
- `skills/reyski-id-oidc/references/troubleshooting.md`：错误码逐条展开与排查清单。

## 相关资源

- 接入文档：https://connect.reyski.com/developer/docs
- 最小示例仓库：https://github.com/Reyski-Dev/reyski-id-example
- Harbor 目录条目：https://harbor.reyski.com/skill/reyski-id-oidc
- 开发者协议：https://connect.reyski.com/developer/agreement
- 发现文档：https://connect.reyski.com/auth/v1/.well-known/openid-configuration

## 许可

MIT，见 [LICENSE](./LICENSE)。
