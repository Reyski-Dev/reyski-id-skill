# Reyski Webhook：事件、验签、幂等与重试

> 应用事件订阅用于把「应用被停用 / 授权被撤销 / 用户资料更新」等服务端事件通知给你的应用。Webhook 不包含邮箱、姓名、头像等 PII，只提供事件类型与按应用 HMAC 派生的 `user_ref`。

## 1. 事件类型

| 事件类型 | 触发场景 | 建议处理 |
|---|---|---|
| `client.disabled` | 应用被停用、下架或泄露应急 | 清理本地会话、refresh token 与用户缓存；停止该应用的新登录 |
| `grant.revoked` | 用户撤销对应用的授权（Events API `ConsentRevoked`） | 删除对应 `user_ref` 的授权数据与会话 |
| `user.updated` | 用户邮箱变更或管理员重置密码 | 按需刷新本地资料缓存；必要时要求重新登录 |
| `user.deleted` | **保留类型**：当前版本不产生用户删除事件、不会触发 | 可保留处理分支，但不要依赖该事件 |

订阅规则：

- 每个应用最多 10 个订阅；可为同一 URL 或不同 URL 订阅不同事件子集。
- 创建订阅或轮换签名密钥时，平台一次性展示 `whsec_...`，之后无法再次查看；请立即存入服务端密钥管理系统。

## 2. 投递格式

### 请求头

| 请求头 | 说明 |
|---|---|
| `Content-Type` | `application/json` |
| `User-Agent` | `reyski-developer-webhook/1.0` |
| `x-reyski-event` | 事件类型，如 `grant.revoked` |
| `x-reyski-event-id` | 事件 ID |
| `x-reyski-delivery-attempt` | 第几次投递尝试，从 1 开始 |
| `x-reyski-timestamp` | 签名时间戳（Unix 秒） |
| `x-reyski-signature` | `t=<Unix 秒>,v1=<hex HMAC-SHA256>` |
| `x-reyski-idempotency-key` | `<eventId>:<subscriptionId>` |

### 请求体

```json
{
  "id": "<事件 ID>",
  "type": "grant.revoked",
  "created_at": 1790000000,
  "app_id": "<你的 client_id>",
  "data": { "user_ref": "u_<不可逆引用>" }
}
```

- `data` 仅包含事件类型所需的非 PII 字段，以及按应用 HMAC 派生的 `user_ref`。
- 同一个用户在同一应用下的 `user_ref` 稳定，可用于关联本地授权数据；不要尝试反推邮箱或用户身份。

## 3. 签名验证

- 签名格式：`x-reyski-signature: t=<unix>,v1=<hex HMAC-SHA256>`。
- 待签消息：`<t>.<rawBody>`，即时间戳、一个英文句点、**原始请求体**拼接。
- 计算：`HMAC-SHA256(secret, "<t>.<rawBody>")` 的十六进制小写字符串，与 `v1` 做**常量时间比较**。
- 时间容差：`|now - t| <= 300s`；超出即拒绝。
- **必须使用原始请求体（raw body）验签**：不要先 `JSON.parse` 再 `JSON.stringify`，字段顺序、空白与转义都会改变，导致签名不匹配。
- 解析多个 `k=v` 片段时按 `,` 分割并去掉首尾空白；缺失 `t` 或 `v1` 直接拒绝。

### 验签示例（Node ≥ 22，零依赖）

```js
import { createHmac, timingSafeEqual } from "node:crypto";

/**
 * 校验 Reyski Webhook 签名。
 * @param {string} secret 订阅的 whsec_... 密钥
 * @param {string} header x-reyski-signature 请求头
 * @param {string} rawBody 原始请求体字符串（UTF-8）
 * @param {number} [nowSec] 当前 Unix 秒
 * @param {number} [toleranceSec] 时间容差，默认 300
 */
export function verifyWebhookSignature(secret, header, rawBody, nowSec = Math.floor(Date.now() / 1000), toleranceSec = 300) {
  const parts = String(header || "").split(",").map((s) => s.trim());
  let t = NaN;
  let v1 = "";
  for (const p of parts) {
    const i = p.indexOf("=");
    if (i <= 0) continue;
    const k = p.slice(0, i);
    const v = p.slice(i + 1);
    if (k === "t") t = Number.parseInt(v, 10);
    if (k === "v1") v1 = v;
  }
  if (!Number.isFinite(t) || !v1) return false;
  if (Math.abs(nowSec - t) > toleranceSec) return false;
  const expected = createHmac("sha256", secret).update(`${t}.${rawBody}`, "utf8").digest("hex");
  const a = Buffer.from(expected, "utf8");
  const b = Buffer.from(v1, "utf8");
  return a.length === b.length && timingSafeEqual(a, b);
}
```

接入 HTTP 框架时，确保拿到的是原始字节/字符串（例如 Node `http` 中先收集 Buffer 再按 UTF-8 转字符串），不要使用已被框架二次序列化的对象。

## 4. 幂等

- 使用 `x-reyski-idempotency-key`（`<eventId>:<subscriptionId>`）去重。
- 已处理过的 key 再次投递时直接返回 2xx（例如 `200 {"ok":true,"duplicate":true}`），不要重复执行副作用。
- 去重记录应持久化并设置合理保留期（生产环境不要只放内存）。

## 5. 响应、重试与失败

- 任意 **2xx** 视为投递成功。
- 非 2xx、超时或连接失败会按指数退避重试：
  - `delay = min(3600, WEBHOOK_BASE_DELAY_SECONDS * 2^(attempt-1))`
  - 默认最多 5 次，基数 `WEBHOOK_BASE_DELAY_SECONDS = 60s`；
  - `x-reyski-delivery-attempt` 从 1 递增。
- 达到上限后标记 `failed`，平台写审计 `webhook.delivery_failed`；应用详情页会展示失败提示与投递记录，可手工重新触发或修复 URL。
- 平台单次投递超时 `WEBHOOK_TIMEOUT_MS` 默认 **5000ms**：应先完成验签与去重并快速返回 2xx，再异步处理耗时逻辑。
- 验签失败返回 `401`；请求体过大或格式错误返回 `400`/`413`，避免返回 2xx 掩盖问题。

## 6. 目标限制（SSRF 防护）

- 仅允许 **HTTPS 公网地址**；本地联调允许 `http://127.0.0.1` / `http://localhost`。
- 平台会拒绝解析到内网/保留 IP 的地址，也会拒绝重定向；不要依赖跳转端点。
- 订阅 URL 或签名密钥轮换后，旧密钥立即失效或以平台展示为准；请按平台详情页提示更新环境变量。

## 7. 生产接入清单

- 原始请求体验签 → 校验时间容差 → 常量时间比较。
- 幂等键去重持久化；重复投递返回 2xx。
- 快速返回 2xx，异步处理事件；处理失败可通过平台手工重新触发。
- `client.disabled`：清理本地会话、refresh token、用户缓存。
- `grant.revoked`：按 `user_ref` 删除授权数据与会话。
- `user.updated`：刷新资料缓存（邮箱变更需重新验证）。
- 不要把 `whsec_...` 写入日志或前端；轮换后更新服务端密钥。
