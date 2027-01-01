# 排查与错误码

> 端点为 `https://connect.reyski.com/auth/v1/...`；issuer 为 `https://connect.reyski.com/auth/v1/`。发现文档是最终事实来源。

## 1. 非标准令牌端点错误字符串

Reyski ID 的令牌端点并不总是返回 OAuth 标准错误码，排查时按实际 JSON 的 `error` / `message` 判断：

| HTTP 状态 | 响应 JSON | 含义 |
|---|---|---|
| `401 Unauthorized` | `{"error":"Unauthorized","message":"Invalid 'client_secret'"}` | 客户端认证失败：`client_id` / `client_secret` 错误、旧密钥缓存已过期、Basic 未正确 URL 编码；**不是** OAuth 的 `invalid_client` |
| `404 NotFound` | `{"error":"NotFound","message":"Client '<client_id>' not found"}` | 客户端已被下架或泄露应急删除；需管理员重新开通并重新开通获取新 `client_id`/`client_secret` |
| `400 BadRequest` | `{"error":"BadRequest","message":"..."}` | 表单参数格式不合规（如 `code`/`client_id`/`client_secret` 含非法字符、缺 `redirect_uri`）；按 `message` 修正 |
| `400 invalid_grant` | `{"error":"invalid_grant", ...}` | 授权码过期（60s）/重复使用/不存在、`redirect_uri` 与授权请求不一致、`code_verifier` 不匹配或未使用 `S256`；授权码不存在时 `message` 为 `'auth_code' could not be found inside the cache` |

**密钥是否有效的判断技巧**：不要只看是否返回 400。有效密钥对不存在的授权码返回 `400 invalid_grant`；错误密钥返回 `401 Unauthorized`（`Invalid 'client_secret'`）。轮换密钥后（旧密钥缓存 1–24 小时）建议用真实授权码换 token 验证新密钥，并观察缓存期满后旧密钥被拒。

## 2. 常见问题速查表

| 现象 | 可能原因 | 具体检查与修复 |
|---|---|---|
| 授权端点 `400 consent_required` | 用户尚未同意；或全部可选 scope 被取消后仍缺默认 scope | 这是同意流程问题，不是网络错误。重新发起授权并展示同意；确认 `scope` 包含 `openid`；处理回调中没有 `code` 的情况 |
| 授权端点 302 回回调但没有 `code` | 用户取消、关闭页面或收窄拒绝；可能带 `error=access_denied` | 回调中检查 `error` 参数；提供取消/重试入口，不要当成异常崩溃 |
| 令牌端点 `401 Unauthorized` / `Invalid 'client_secret'` | `client_id`/`client_secret` 错误；密钥已轮换且旧密钥缓存过期；Basic 认证未对 id/secret 做 URL 编码 | 核对环境变量；`Buffer.from(encodeURIComponent(id) + ":" + encodeURIComponent(secret)).toString("base64")`；用真实授权码验证新密钥 |
| 令牌端点 `400 BadRequest` | 表单参数格式不合规：`code`/`client_secret`/`client_id` 含非字母数字字符，或缺少 `redirect_uri` | 打印 `message` 并按提示修正；确认 `Content-Type: application/x-www-form-urlencoded` 且使用 `URLSearchParams` 编码 |
| 令牌端点 `404 NotFound` / `Client '<id>' not found` | 客户端被下架或泄露应急删除 | 在开放平台查看应用状态；联系管理员重新开通，重新点击「开通」获取新的 `client_id` 与 `client_secret` |
| 令牌端点 `400 invalid_grant` | 授权码过期（60s）、重复使用、不存在；`redirect_uri` 与授权请求不一致；`code_verifier` 不匹配或非 `S256` | 授权码只消费一次且立即换 token；确认回调 `redirect_uri` 与授权请求逐字符一致；确认保存了原始 `code_verifier` 且 `code_challenge_method=S256` |
| 回调 `state` 不匹配 | state 被并发回调消费、过期、或跨浏览器会话 | state 存在服务端（不要放无签名 Cookie）并设过期；成功回调后 30s 内允许同一 state 携带不同 code 的重复回调；检查多标签页登录互相覆盖 state 的情况 |
| refresh 返回 `400` 且 refresh token 失效 | 提前刷新触发 `nbf` 校验（`nbf = iat + 1260s`） | 只在 access token 到期前 ≤300s 或已过期时刷新；刷新后用新 refresh token 轮换替换旧值；不要并发刷新；收到 400 清理会话让用户重新登录 |
| 内省返回 `401` | token 已撤销/登出（返回 `401 token was revoked`，不是 `200 {"active":false}`） | 按无效 token 处理，清理本地会话；不要只判断 `active === false` |
| EdDSA 验签失败 | OIDC 库不支持 EdDSA；读取了错误的 JWKS 字段（应使用 `kty: "OKP"`、`crv: "Ed25519"`、`x`）；忽略了 `kid`；`alg` 白名单缺失 | 换支持 EdDSA 的库或手工使用 `crypto.verify(null, data, ed25519Key, sig)`；按 `kid` 选 key；或申请 RS256 客户端 |
| Webhook 验签失败 | 使用 JSON 重新序列化后的 body；时间戳与当前时间差 > 300s；密钥不匹配；未按 `t,v1` 解析 | **使用原始请求体验签**；计算 `HMAC-SHA256(secret, "<t>.<rawBody>")`；常量时间比较；检查服务器时钟（NTP）与 300s 容差；确认使用最新 `whsec_...` |
| Webhook 收到 404/超时并重试 | URL 非公网 HTTPS；发生重定向；响应非 2xx；处理时间超过 `WEBHOOK_TIMEOUT_MS`（默认 5000ms） | 确认 URL 公网可达、无重定向、快速返回 2xx 后异步处理；本地联调仅允许 `127.0.0.1` / `localhost` |
| backchannel 收不到 | `backchannel_logout_uri` 未登记或非公网 HTTPS（`127.0.0.1` 不可达）；或 RP 只按 `sub` 匹配而 logout token 只带 `sid` | 登记公网 HTTPS URI 并返回 200；优先按 `sid` 清理会话并保留 `sub` 兜底；校验 `typ=logout+jwt`、`events`、无 `nonce` |
| Logout 回跳被拒 | `post_logout_redirect_uri` 未登记或与 `client_uri` 不同源 | 在开放平台登记 Post Logout URI；跳转时使用完全一致的值 |
| `429 Too Many Requests` | 网关按来源 IP 限流：授权端点 30 次/分（burst 20）、令牌端点 60 次/分（burst 30）；平台申请接口 10 次/小时/用户、30 次/小时/IP | 指数退避重试，不要高频轮询；检查是否有重定向循环或前端重复触发登录 |

## 3. 推荐排查顺序

1. **先看发现文档**：`GET https://connect.reyski.com/auth/v1/.well-known/openid-configuration`，确认 issuer、各端点与 `jwks_uri` 没有硬编码错误。
2. **确认请求参数**：`client_id`、`redirect_uri`、`scope`、`state`、`nonce`、`code_challenge`、`code_challenge_method=S256` 是否齐全且已 URL 编码。
3. **确认客户端凭据与状态**：`client_secret` 是否为最新值；应用是否处于 `compromised`/`removed` 状态（表现为 `404 NotFound`）。
4. **确认授权码与 verifier**：是否超过 60s、是否被重复使用、`code_verifier` 是否与 challenge 对应。
5. **确认验签**：JWKS 是否取到最新 key、`kid` 是否匹配、算法是否在 `EdDSA`/`RS256` 白名单内、`iss` 是否带末尾 `/`。
6. **确认 Webhook**：是否使用原始请求体、签名头是否完整、时间戳是否在 300s 内、密钥是否为当前订阅密钥、是否返回 2xx。
7. **确认 Backchannel**：URI 是否公网 HTTPS、返回是否 200/400、是否优先按 `sid` 匹配、logout token 是否通过 `typ`/`events`/无 `nonce` 校验。
8. **检查限流**：遇到 `429` 时退避重试，避免登录循环。

## 4. 凭据轮换与泄露应急

- **轮换 `client_secret`**：在应用详情页「轮换密钥」，可选旧密钥缓存时长 `cache_current_hours`（1–24 小时）。轮换后新密钥立即生效，旧密钥在缓存期内仍可通过令牌端点认证；建议流程：轮换 → 把新密钥写入服务端密钥管理并部署 → 用真实授权码验证新密钥 → 观察缓存期满后确认旧密钥被拒（返回 `401 Invalid 'client_secret'`）。
- **泄露应急**：管理员执行泄露应急会立即在 Reyski ID 禁用并删除客户端：拒绝新登录与刷新、删除同意与 refresh token、吊销相关 access token 并触发 Backchannel Logout，同时向订阅方推送 `client.disabled`。之后原 `client_id` 在令牌端点返回 `404 NotFound`。
- **恢复**：管理员「重新开通」后由应用所有者重新点击「开通」，会生成新的 `client_id` 与新 `client_secret`；旧凭据不可复用。
- **下架**：与泄露应急相同的禁用+删除，推送 `client.disabled`，应用状态为 `removed`。
- 已签发 access token 为短生命周期（1800s），禁用后到期自然失效；refresh token 立即失效。

## 5. 支持

试点期请通过睿思奇开放平台审核台联系管理员；应用详情页的联系人邮箱由管理员在后台核对。接入前联调清单：登录、同意、拒绝、回调异常、登出、Backchannel、Webhook 验签与重试。
