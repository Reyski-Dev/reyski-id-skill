# OIDC 流程细化：授权、回调、同意、登出与刷新

> 端点与 issuer 见 `endpoints.md`；发现文档是最终事实来源。

## 1. 授权请求

浏览器跳转授权端点（所有参数需 URL 编码）：

| 参数 | 必填 | 值 / 说明 |
|---|---|---|
| `response_type` | 是 | `code` |
| `client_id` | 是 | 开放平台分配的应用 ID（`app_...`） |
| `redirect_uri` | 是 | 已登记的回调 URI，与令牌请求中完全一致 |
| `scope` | 是 | `openid profile email` 或子集；`openid` 必选 |
| `state` | 是 | 随机值，防 CSRF，回调时逐字比对 |
| `nonce` | 是 | 随机值，绑定 ID Token |
| `code_challenge` | 是 | `BASE64URL(SHA-256(code_verifier))` |
| `code_challenge_method` | 是 | 固定 `S256` |
| `prompt` | 否 | `consent` 可强制重新展示同意 |

示例：

```text
GET https://connect.reyski.com/auth/v1/oidc/authorize
  ?response_type=code
  &client_id=<client_id>
  &redirect_uri=<已登记的回调 URI>
  &scope=openid%20profile%20email
  &state=<state>
  &nonce=<nonce>
  &code_challenge=<S256 challenge>
  &code_challenge_method=S256
```

要求：

- `state`、`nonce`、`code_verifier` 必须使用密码学安全随机数，并保存在服务端会话（绑定浏览器 Cookie）；设置合理过期时间（例如 10 分钟）。
- `code_verifier` 长度 43–128 字符；只把 `code_challenge` 发给浏览器，`code_verifier` 留在服务端。
- 只申请实际需要的 scope：`openid`；可选 `profile`、`email`。平台没有 `groups` 或管理员 scope。

## 2. 回调处理

浏览器回跳 `${redirect_uri}?code=...&state=...`。处理顺序：

1. 检查 `error` 参数（例如用户取消时可能出现 `error=access_denied`）；有 `error` 时不继续换令牌。
2. 取出 `state`，与服务端保存的值做常量时间/精确比较，并检查未过期；**先验证 state，再使用 `code`**。
3. 回调没有 `code`：可能是用户取消、关闭页面、或收窄拒绝。不要当作系统错误，向用户提供取消/重试入口。
4. 授权端点返回 `400 consent_required`：用户未同意，或全部可选 scope 被取消后仍缺默认 scope，此时**不签发授权码**；应提示用户重新进入同意流程，而不是当作网络错误重试。
5. 成功回调后消费 state；按照平台约定，成功回调后 30s 内允许同一 state 携带不同 `code` 的重复回调（避免用户刷新或并发回调直接报错）。

## 3. 令牌请求

`POST https://connect.reyski.com/auth/v1/oidc/token`，`Content-Type: application/x-www-form-urlencoded`。

客户端认证二选一：

- **HTTP Basic**（推荐）：`Authorization: Basic base64(encodeURIComponent(client_id) + ":" + encodeURIComponent(client_secret))`。注意 `client_id` 与 `client_secret` **先各自 URL 编码**再做 Base64；未编码含特殊字符的密钥会导致认证失败。
- **`client_secret_post`**：表单中携带 `client_id` 与 `client_secret`。

```text
grant_type=authorization_code
&code=<code>
&redirect_uri=<与授权请求完全一致>
&code_verifier=<原始 code_verifier>
```

```js
import { createHash, randomBytes } from "node:crypto";

const b64url = (buf) => Buffer.from(buf).toString("base64url");
const verifier = b64url(randomBytes(32)); // 43 字符
const challenge = b64url(createHash("sha256").update(verifier, "ascii").digest());

const basic = Buffer.from(
  `${encodeURIComponent(clientId)}:${encodeURIComponent(clientSecret)}`,
  "utf8",
).toString("base64");

const res = await fetch(tokenEndpoint, {
  method: "POST",
  headers: {
    authorization: `Basic ${basic}`,
    "content-type": "application/x-www-form-urlencoded",
  },
  body: new URLSearchParams({
    grant_type: "authorization_code",
    code,
    redirect_uri: redirectUri,
    code_verifier: verifier,
  }).toString(),
  signal: AbortSignal.timeout(8000),
});
```

- 授权码有效期 **60s**，只能使用一次。
- 响应中取 `id_token`、`access_token`、`refresh_token`（字段以实际响应为准）；`client_secret` 与 token 不得写入日志或前端。

## 4. ID Token 校验

从 JWKS（`https://connect.reyski.com/auth/v1/oidc/certs`，建议缓存并尊重发现文档中的 `jwks_uri`）取公钥，逐项校验：

1. **结构**：三段式 JWT；头部与载荷为合法 JSON。
2. **算法白名单**：`alg` 仅允许 `EdDSA` 或 `RS256`；拒绝 `none` 与对称算法（`HS*`）。
3. **签名**：按 `kid` 选 JWKS key；EdDSA 使用 Ed25519（`OKP`/`Ed25519`），RS256 使用 RSA 公钥；验签失败即拒绝。
4. **`iss`**：必须等于 `https://connect.reyski.com/auth/v1/`。
5. **`aud`**：必须包含自己的 `client_id`（字符串相等，或数组包含）。
6. **时间**：`exp` 未过期（可留少量时钟偏差，如 30s）；若存在 `nbf` 则不得晚于当前时间（同样允许少量偏差）；`iat` 必须存在。
7. **`nonce`**：必须等于本次授权请求生成并保存在服务端的 `nonce`。重复使用或缺失即拒绝。
8. 需要用户资料时，带 access token 调用 UserInfo；`email` 仅在有 `email` scope 时返回，且仅在 `email_verified === true` 时可用于账号绑定。

最小验签片段（Node ≥ 22，零依赖）：

```js
import { createPublicKey, verify as cryptoVerify } from "node:crypto";

function findKey(jwks, kid, alg) {
  const keys = Array.isArray(jwks?.keys) ? jwks.keys : [];
  return keys.find((k) => (kid ? k.kid === kid : true) && (!k.alg || k.alg === alg));
}

function verifyIdTokenSignature(token, jwks, allowedAlgs = new Set(["EdDSA", "RS256"])) {
  const [h, p, s] = String(token).split(".");
  const header = JSON.parse(Buffer.from(h, "base64url").toString("utf8"));
  if (!allowedAlgs.has(header.alg)) throw new Error(`alg_not_allowed:${header.alg}`);
  const jwk = findKey(jwks, header.kid, header.alg);
  if (!jwk) throw new Error("key_not_found");
  const key = createPublicKey({ key: jwk, format: "jwk" });
  const data = Buffer.from(`${h}.${p}`, "ascii");
  const sig = Buffer.from(s, "base64url");
  const ok = header.alg === "EdDSA"
    ? cryptoVerify(null, data, key, sig)
    : cryptoVerify("sha256", data, key, sig);
  if (!ok) throw new Error("bad_signature");
  return JSON.parse(Buffer.from(p, "base64url").toString("utf8"));
}
```

## 5. 同意语义

- **首次登录**（或 scope 扩大、同意文案内容哈希变化、`prompt=consent`）会要求用户在 connect 页面同意。
- 同意后平台写入同意记录；相同 scope、相同文案版本再次登录不再弹同意。
- **收窄**：用户可在同意块中取消勾选可选的 `profile` / `email`。
  - 全部可选 scope 被取消、只剩默认 scope 未确认时：授权端点返回 `400 consent_required`，不签发授权码。
  - 只接受默认 scope（如仅 `openid`）时：签发**收窄授权**；之后可通过 `prompt=consent` 或重新授权申请扩大 scope。
- **取消**：没有单独的「拒绝」端点；用户拒绝 = 取消勾选或关闭/放弃页面。回调可能没有 `code`（可能带 `error=access_denied`），RP 必须处理「回调没有 code」「state 过期/不匹配」与用户取消。
- 用户可随时在 `https://connect.reyski.com/auth/v1/account` 的 Privacy 页查看并撤销对某应用的授权；撤销会触发 `grant.revoked` Webhook，并可能触发 Backchannel Logout。

## 6. 刷新令牌

- 使用 `grant_type=refresh_token` 调用令牌端点。
- **refresh token 是 JWT 且带 `nbf`**：默认 access token 有效期 1800s，`nbf = iat + 1260s`。
- 只在 access token 到期前 **≤ 300s** 或已过期时刷新。
- **提前刷新**会返回 `400`，并作废该 refresh token 与会话；用户需要重新登录。
- 刷新后以新 refresh token 替换旧值（轮换）；不要并行发起多个刷新请求。
- refresh 返回 400 或网络错误时，清理本地会话并引导重新登录。

```js
const REFRESH_WINDOW_SEC = 300;
function shouldRefresh(accessTokenExpiresAt, nowSec = Math.floor(Date.now() / 1000)) {
  return accessTokenExpiresAt - nowSec <= REFRESH_WINDOW_SEC;
}
```

## 7. RP-Initiated Logout（前端登出）

1. 清理本地会话（删除会话 Cookie / 服务端会话记录）。
2. 浏览器 302 跳转 `end_session_endpoint`：

```text
GET https://connect.reyski.com/auth/v1/oidc/logout
  ?id_token_hint=<登录时拿到的 ID Token>
  &post_logout_redirect_uri=<已登记的 Post Logout URI>
  &state=<可选，原样回传>
```

3. 平台结束 Reyski ID 会话后回跳 `post_logout_redirect_uri`（可选回传 `state`）。
4. `post_logout_redirect_uri` 必须已在客户端登记且与 `client_uri` 同源；未登记会被拒绝。

## 8. Backchannel Logout（服务端通知）

平台在用户撤销同意、管理员撤销授权/删除用户、会话被强制结束等场景，向客户端登记的公网 HTTPS `backchannel_logout_uri` 发送：

```http
POST <backchannel_logout_uri>
Content-Type: application/x-www-form-urlencoded

logout_token=<JWT>
```

校验规则（任意一项失败都应返回 `400`）：

1. 解析 `logout_token`，用 JWKS 验签；算法仅允许 `EdDSA` / `RS256`。
2. 头部 `typ` 必须为 `logout+jwt`。
3. `iss` 等于 `https://connect.reyski.com/auth/v1/`。
4. `aud` 包含本客户端 `client_id`。
5. `exp` 未过期、`iat` 存在。
6. `events` 是对象且包含 `"http://schemas.openid.net/event/backchannel-logout"`。
7. **不得包含 `nonce`**（OIDC Back-Channel Logout 规范要求）。
8. `sid` 与 `sub` 至少存在其一。
9. `jti` 用于去重，防止重放。

本地会话处理：

- 优先按 `sid` 清理本地会话（`sid` 与登录时 ID Token 中的 `sid` 相同）。
- 同时保留按 `sub` 的兜底清理（遍历该用户的全部会话）。
- 实测当前版本的 logout token 只带 `sid`、不带 `sub`；只按 `sub` 匹配会导致收不到/清不掉会话。
- 成功后返回 `200`（建议 `Cache-Control: no-store`）；令牌非法返回 `400`。

```js
// 伪代码：处理 backchannel logout 的核心顺序
const claims = verifyJwt(logoutToken, jwks, {
  issuer: ISSUER,
  audience: CLIENT_ID,
  requireBackchannelEvent: true,
  now: Math.floor(Date.now() / 1000),
});
// verifyJwt 内部：验签 + typ=logout+jwt + iss/aud/exp/iat + events + 无 nonce + sid/sub 至少其一
if (claims.jti && seenJti.has(claims.jti)) return ok(); // 幂等去重
if (claims.jti) rememberJti(claims.jti);
if (claims.sid) deleteSessionBySid(claims.sid);
if (claims.sub) deleteSessionsBySub(claims.sub);
```

- `backchannel_logout_uri` 必须是公网 HTTPS；填写 `127.0.0.1` 等回环地址时平台无法投递。
