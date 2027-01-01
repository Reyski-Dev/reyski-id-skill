# Reyski ID 端点与发现文档

> 发现文档是最终事实来源：`GET https://connect.reyski.com/auth/v1/.well-known/openid-configuration`。下文列出当前已知端点与规则；若发现文档与本文不同，以发现文档为准。建议应用在启动或首次请求时读取发现文档，并使用其中的 `authorization_endpoint`、`token_endpoint`、`jwks_uri`、`end_session_endpoint` 等字段，而不是硬编码。

## Issuer

- `issuer`：`https://connect.reyski.com/auth/v1/`（**必须以 `/` 结尾**）。
- ID Token 与 logout token 的 `iss` 必须与 issuer 完全一致（逐字符比较，包含末尾 `/`）。
- 常见错误：写成 `https://connect.reyski.com/auth/v1` 或 `https://connect.reyski.com` 会导致 issuer 校验失败。

## 端点表

| 用途 | 方法 | 端点 |
|---|---|---|
| 授权（Authorization） | GET | `https://connect.reyski.com/auth/v1/oidc/authorize` |
| 令牌（Token） | POST | `https://connect.reyski.com/auth/v1/oidc/token` |
| UserInfo | GET | `https://connect.reyski.com/auth/v1/oidc/userinfo` |
| JWKS / 证书 | GET | `https://connect.reyski.com/auth/v1/oidc/certs` |
| 登出（RP-Initiated Logout） | GET | `https://connect.reyski.com/auth/v1/oidc/logout` |
| 令牌撤销（RFC 7009） | POST | `https://connect.reyski.com/auth/v1/oidc/token/revoke` |
| 令牌内省（RFC 7662） | POST | `https://connect.reyski.com/auth/v1/oidc/introspect` |

说明：

- **授权端点**：浏览器跳转；只接受 `response_type=code`，强制 PKCE `S256`。
- **令牌端点**：`application/x-www-form-urlencoded`；客户端认证用 HTTP Basic 或 `client_secret_post`；授权码有效期 60s。
- **UserInfo**：带 access token 调用；`email` 仅在授予 `email` scope 时返回。
- **JWKS**：返回 `{ "keys": [...] }`；新客户端默认 EdDSA（`kty: "OKP"`、`crv: "Ed25519"`）。
- **登出端点**：`id_token_hint`、`post_logout_redirect_uri`（已登记且与 `client_uri` 同源）、可选 `state`。
- **撤销端点**：RFC 7009。
- **内省端点**：RFC 7662；token 已撤销/登出时返回 `401`（`token was revoked`），而不是 `200 {"active":false}`，调用方应按无效 token 处理。

## 签名算法

- 新客户端默认 **EdDSA（Ed25519）**；`id_token_signing_alg_values_supported` 同时列出 `RS256`、`RS384`、`RS512`、`EdDSA`、`Ed25519`。
- RP 应只允许白名单算法：`EdDSA` 与 `RS256`。不要接受 `none`、`HS256` 等其它算法。
- EdDSA 验签使用 JWKS 中的 Ed25519 公钥（JWK 字段 `kty: "OKP"`、`crv: "Ed25519"`、`x`）。若所用 OIDC 库不支持 EdDSA，或无法读取 `OKP`/`Ed25519` 公钥，可在审核时申请将客户端改为 RS256。
- 根据令牌头部的 `kid` 在 JWKS 中选 key，并校验 `alg` 与 key 的 `alg`（若存在）。

## PKCE

- 平台为每个第三方客户端固定 `challenges=["S256"]`，只接受 `code_challenge_method=S256`。
- **不要**依赖发现文档中 `code_challenge_methods_supported` 里的 `plain`；`plain` 不可用于本平台。
- `code_verifier`：43–128 字符的随机字符串；`code_challenge = BASE64URL(SHA-256(ASCII(code_verifier)))`。

## scope 规则

- 允许的 scope 仅：`openid`、`profile`、`email`。
- `openid` 为必选默认 scope；`profile` / `email` 为可选，用户可在同意块中取消勾选。
- **不提供 `groups`，不提供管理员能力**；请求列表之外的 scope 不应被发送。
- 授权码授权只支持 `authorization_code`（以及 `refresh_token`）；平台不开放匿名注册与动态客户端注册（DCR 关闭）。

## 令牌有效期

- 授权码：`60s`。
- access token：`1800s`。
- refresh token：JWT，带 `nbf`（`nbf = iat + 1260s`，即 access token 生命周期 1800s 减去 540s）；刷新规则见 `oidc-flow.md`。

## 最小发现文档读取示例（Node ≥ 22，零依赖）

```js
const ISSUER = "https://connect.reyski.com/auth/v1/";

async function discover() {
  const res = await fetch(`${ISSUER}.well-known/openid-configuration`, {
    signal: AbortSignal.timeout(8000),
  });
  if (!res.ok) throw new Error(`discovery_http_${res.status}`);
  return res.json();
}

const doc = await discover();
// 使用 doc.authorization_endpoint / doc.token_endpoint / doc.jwks_uri / doc.end_session_endpoint
```
