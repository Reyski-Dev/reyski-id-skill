---
name: reyski-id-oidc
description: >-
  帮助 AI Agent 将应用正确接入 Reyski ID 开放平台（connect.reyski.com）的 OIDC 登录与事件通知。适用于：添加“使用 Reyski ID 登录”（Sign in with Reyski ID）；在开放平台配置 OIDC 客户端、回调 URI、Post Logout URI、Backchannel Logout URI 与 Webhook；实现授权码 + PKCE S256 流程；用 JWKS 校验 ID Token 与登出令牌（EdDSA 默认，可申请 RS256）；处理 RP-Initiated Logout、Backchannel Logout；校验 Reyski Webhook 签名、幂等与重试。Use when adding "Sign in with Reyski ID", configuring an OIDC client on connect.reyski.com, implementing authorization code + PKCE S256, verifying ID tokens or logout tokens, handling backchannel logout, or verifying Reyski webhooks.
---

# Reyski ID OIDC 接入 Skill

本 Skill 指导 AI Agent 以正确、安全的方式把应用接入 Reyski ID（睿思奇开放平台 / Reyski Open）。**发现文档是最终事实来源**：若本文与 `https://connect.reyski.com/auth/v1/.well-known/openid-configuration` 不一致，以发现文档为准。

## 1. 何时使用

在以下任何场景加载本 Skill：

- 给网站/服务添加「使用 Reyski ID 登录」（Sign in with Reyski ID）或登出；
- 在 `https://connect.reyski.com/developer` 配置或检查 OIDC 客户端（回调 URI、Post Logout URI、Backchannel Logout URI、scope）；
- 实现授权码 + PKCE S256 流程、ID Token 验签（EdDSA 或 RS256）；
- 接收并处理 Backchannel Logout，或校验 Reyski Webhook；
- 排查 `consent_required`、`invalid_grant`、`Invalid 'client_secret'`、Webhook 验签失败等问题。

不包含：自建账号密码登录、管理员后台能力（平台不提供 `groups` 或管理员 scope）、动态客户端注册（DCR 已关闭）。

## 2. 前置条件

开始编码前确认已具备：

1. **应用已在开放平台开通**：在 `https://connect.reyski.com/developer` 用已验证邮箱的 Reyski ID 登录，阅读并同意 `https://connect.reyski.com/developer/agreement`，提交应用、完成域名验证，并由应用所有者点击「开通」。
2. **凭据**：`client_id`（形如 `app_...`）与 `client_secret`。`client_secret` 只在开通/轮换后展示一次，只能存放在服务端环境变量或密钥管理系统中。
3. **已登记 URI**（均精确匹配，禁止通配符）：
   - Redirect URI：`${APP_BASE_URL}/auth/callback`，生产必须 HTTPS；本地联调可用回环地址如 `http://127.0.0.1:8099/auth/callback`。
   - Post Logout URI：`${APP_BASE_URL}`，必须与 `client_uri` 同源。
   - Backchannel Logout URI：`${APP_BASE_URL}/auth/backchannel-logout`，必须是公网可达 HTTPS（不会投递到 `127.0.0.1`）。
   - Webhook URL（可选）：`${APP_BASE_URL}/webhooks/reyski`，HTTPS；本地联调允许 `http://127.0.0.1` / `http://localhost`。
4. **scope**：只能申请 `openid`、`profile`、`email` 的子集；`openid` 必选且为默认 scope，`profile`/`email` 可选。

## 3. 关键事实

| 项目 | 值 |
|---|---|
| Issuer（必须以 `/` 结尾） | `https://connect.reyski.com/auth/v1/` |
| 发现文档 | `https://connect.reyski.com/auth/v1/.well-known/openid-configuration` |
| 授权端点 | `https://connect.reyski.com/auth/v1/oidc/authorize` |
| 令牌端点 | `https://connect.reyski.com/auth/v1/oidc/token` |
| UserInfo | `https://connect.reyski.com/auth/v1/oidc/userinfo` |
| JWKS | `https://connect.reyski.com/auth/v1/oidc/certs` |
| 登出端点 | `https://connect.reyski.com/auth/v1/oidc/logout` |
| 签名算法 | 新客户端默认 **EdDSA（Ed25519）**；OIDC 库不支持时可在审核时申请 **RS256** |
| PKCE | 只接受 `S256`，`plain` 不可用 |
| scope | 仅 `openid`、`profile`、`email`；**不提供 `groups`** |
| 令牌有效期 | 授权码 60s；access token 1800s |

补充：

- 客户端认证支持 HTTP Basic（`client_id:client_secret` 各自 URL 编码后 Base64）或 `client_secret_post`。
- 错误响应不全是 OAuth 标准格式：错误密钥返回 `401 {"error":"Unauthorized","message":"Invalid 'client_secret'"}`；不存在的客户端返回 `404 {"error":"NotFound",...}`；参数格式错误返回 `400 {"error":"BadRequest",...}`。
- refresh token 是带 `nbf` 的 JWT（`nbf = iat + 1260s`），**提前刷新会导致 400 并作废 refresh token 与会话**。

## 4. 端到端流程

### 4.1 发起授权（登录）

1. 生成一次性随机 `state`、`nonce`、PKCE `code_verifier`（43–128 字符），计算 `code_challenge = BASE64URL(SHA-256(code_verifier))`。
2. 将 `state`、`nonce`、`code_verifier` 与过期时间保存在服务端会话中（例如 10 分钟）。
3. 302 跳转授权端点，参数：`response_type=code`、`client_id`、`redirect_uri`、`scope=openid profile email`、`state`、`nonce`、`code_challenge`、`code_challenge_method=S256`（参数需 URL 编码）。

### 4.2 处理回调

1. 校验 `state` 与本地会话一致且未过期；成功后消费该 state（成功回调后 30s 内允许同一 state 携带不同 code 的重复回调，见参考文档）。
2. 回调没有 `code`（可能带 `error=access_denied` 或用户直接关闭页面）：不要当作系统错误，应提示用户取消/重试。
3. `400 consent_required`：用户尚未同意（或全部可选 scope 被取消后仍缺默认 scope），应引导重新发起同意流程。

### 4.3 换取令牌

`POST` 令牌端点，`Content-Type: application/x-www-form-urlencoded`：

- HTTP Basic：`Authorization: Basic base64(encodeURIComponent(client_id) + ":" + encodeURIComponent(client_secret))`；
- 表单：`grant_type=authorization_code`、`code`、`redirect_uri`（与授权请求完全一致）、`code_verifier`。

### 4.4 校验 ID Token

用 JWKS 验签并校验以下声明，任一失败即拒绝登录：

- 算法：只允许 `EdDSA` 或 `RS256`，拒绝 `none`；
- `iss === "https://connect.reyski.com/auth/v1/"`；
- `aud` 包含自己的 `client_id`（字符串或数组）；
- `exp` 未过期、`nbf`（如有）未到未来、`iat` 存在；
- `nonce` 等于本次授权请求生成的值；
- `kid` 能在 JWKS 中找到（EdDSA 使用 `OKP`/`Ed25519` 公钥）。

### 4.5 建立会话与资料

- 以 `sub` 作为用户唯一标识并绑定本地会话；不要用邮箱作为主键。
- `email` 仅在有 `email` scope 时返回；只有 `email_verified === true` 才可用于账号绑定或合并。
- 需要更多资料时带 access token 调 UserInfo。

### 4.6 刷新令牌

- 仅在 access token 到期前 ≤ 300s 或已过期时调用 `grant_type=refresh_token`。
- 刷新后立即用新 refresh token 替换旧的（轮换）；收到 400 时按会话失效处理，重新登录。

### 4.7 登出

1. 删除本地会话 Cookie/记录。
2. 浏览器跳转登出端点：`id_token_hint=<登录时 ID Token>`、`post_logout_redirect_uri=<已登记 URI>`，可选 `state`（原样回传）。

### 4.8 Backchannel Logout

- 平台向公网 HTTPS 的 Backchannel Logout URI `POST` 表单 `logout_token=<JWT>`（`application/x-www-form-urlencoded`）。
- 校验：JWKS 验签；`iss`、`aud` 含自己 `client_id`、`exp`/`iat`；头部 `typ === "logout+jwt"`；`events` 含 `"http://schemas.openid.net/event/backchannel-logout"`；**不得含 `nonce`**。
- 按 `sid`（优先）清理本地会话，保留 `sub` 兜底（当前 logout token 只带 `sid`、不带 `sub`）；用 `jti` 去重防重放。
- 成功返回 `200`（`Cache-Control: no-store`），令牌非法返回 `400`。

### 4.9 Webhook

- 使用**原始请求体**（raw body）验签：`x-reyski-signature: t=<unix>,v1=<hex>`，计算 `HMAC-SHA256(secret, "<t>.<rawBody>")` 十六进制并与 `v1` 常量时间比较；`|now - t| <= 300s`。
- 按 `x-reyski-idempotency-key` 去重，重复投递直接返回 2xx。
- 先快速返回 2xx 再异步处理（平台超时默认 5000ms）；非 2xx/超时/连接失败会指数退避重试（默认最多 5 次，基数 60s）。
- 事件处理：`client.disabled` 清理本地会话/刷新令牌/缓存；`grant.revoked` 删除对应 `user_ref` 的授权数据；`user.updated` 刷新资料缓存；`user.deleted` 为保留类型，当前平台不触发。

## 5. 常见失败与处理

| 现象 | 原因 | 处理 |
|---|---|---|
| 令牌端点 `401`，`Invalid 'client_secret'` | 凭据错误、旧密钥缓存已过期、Basic 未对 id/secret 做 URL 编码 | 核对密钥与轮换状态；确认 `encodeURIComponent` 后 Base64 |
| 令牌端点 `400 BadRequest` | 表单参数格式不合规（缺 `redirect_uri`，或 `code`/`client_id`/`client_secret` 含非法字符） | 按 `message` 修正；`redirect_uri` 与授权请求完全一致 |
| 令牌端点 `404 NotFound`，`Client '<id>' not found` | 客户端被下架或泄露应急删除 | 需管理员重新开通并重新获取 `client_id`/`client_secret` |
| 令牌端点 `400 invalid_grant` | 授权码过期（60s）/重复使用/不存在、`redirect_uri` 不一致、`code_verifier` 不匹配或非 `S256` | 重新发起登录；确保保存原始 verifier 且授权码只消费一次 |
| 授权端点 `400 consent_required` | 未同意，或取消全部可选 scope 后缺默认 scope | 重新进入同意流程，不当成网络错误 |
| 回调没有 `code` | 用户取消、关闭页面或收窄拒绝 | 提供取消/重试入口；检查 `error` 参数 |
| 回调 `state` 不匹配 | state 被并发回调消费或过期 | state 存服务端并设过期；成功回调后允许 30s 内同 state 不同 code 回调 |
| EdDSA 验签失败 | OIDC 库不支持 EdDSA，或未读取带 `OKP`/`Ed25519` 的 JWKS 字段 | 换支持 EdDSA 的库，或申请 RS256 客户端 |
| Webhook 验签失败 | 先 JSON 解析再重新序列化，或时间戳超 300s | 用原始请求体验签并校验 `t` |
| refresh 返回 `400` 且令牌失效 | 提前刷新触发 `nbf` | 仅在到期前 ≤300s 或过期后刷新 |
| 内省返回 `401` | token 已撤销/登出（返回 `401 token was revoked`，不是 `active:false`） | 按无效 token 处理 |
| backchannel 收不到 | URI 未登记或非公网 HTTPS；或只按 `sub` 匹配而令牌只带 `sid` | 登记公网 HTTPS URI；优先按 `sid` 匹配并保留 `sub` 兜底 |
| `429 Too Many Requests` | 网关按 IP 限流（授权 30 次/分、令牌 60 次/分） | 退避重试，避免高频轮询 |

## 6. 安全规则

- **永远不要把 `client_secret`、`WEBHOOK_SECRET` 写入前端代码、日志、错误信息或仓库**；只在服务端环境变量/密钥管理系统保存。
- 校验 `state` 与 `nonce`，并校验 ID Token 的 `iss`、`aud`、`exp`/`nbf`；缺一不可。
- 算法白名单只允许 `EdDSA` / `RS256`，禁止信任令牌头部声明的 `alg` 为 `none` 或对称算法。
- Webhook 必须使用原始请求体验签，不要先 JSON 解析再序列化；比较使用常量时间比较（`timingSafeEqual`），并校验 300s 时间容差。
- 没有 `email_verified=true` 的 `email` 不能作为账号绑定依据；默认以 `sub` 绑定。
- 客户端认证不要只看「是否 400」判断密钥是否有效：有效密钥对不存在授权码返回 `400 invalid_grant`，错误密钥返回 `401 Unauthorized`。
- 生产环境的 Cookie 使用 `HttpOnly`、`Secure`、`SameSite`；示例中的内存会话不适合生产。

## 7. 资源链接

- 接入文档：https://connect.reyski.com/developer/docs
- 最小可运行示例：https://github.com/Reyski-Dev/reyski-id-example
- Harbor 条目：https://harbor.reyski.com/skill/reyski-id-oidc
- 开发者协议：https://connect.reyski.com/developer/agreement
- 发现文档：https://connect.reyski.com/auth/v1/.well-known/openid-configuration

## 8. 深入参考

- `references/endpoints.md`：发现文档与端点表、issuer 格式、算法与 scope 规则。
- `references/oidc-flow.md`：授权参数、回调、令牌请求、ID Token 声明、同意语义、登出与 Backchannel Logout、refresh `nbf`。
- `references/webhooks.md`：事件类型、请求头、签名格式、幂等、重试与验签示例。
- `references/troubleshooting.md`：错误码逐条展开与排查步骤。
