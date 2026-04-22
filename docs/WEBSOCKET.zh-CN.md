# WebSocket 服务通道

Nanobot 可作为 **WebSocket 服务器**，让外部客户端（Web 应用、CLI、脚本）通过长连接与智能体**实时**交互。

## 功能

- 基于 WebSocket 的**双向**实时通信
- 支持**流式**输出 —— 可逐 token 接收智能体回复
- 基于 **token** 的认证（静态 token 与短时签发的 token）
- **多会话多路复用** —— 单条连接可同时跑多个 `chat_id`
- 支持 **TLS/SSL**（WSS），最低 **TLSv1.2**
- 通过 `allowFrom` 做**客户端白名单**
- 失效连接**自动**清理

## 快速开始

### 1. 配置

在 `config.json` 的 `channels.websocket` 下添加：

```json
{
  "channels": {
    "websocket": {
      "enabled": true,
      "host": "127.0.0.1",
      "port": 8765,
      "path": "/",
      "websocketRequiresToken": false,
      "allowFrom": ["*"],
      "streaming": true
    }
  }
}
```

### 2. 启动 nanobot

```bash
nanobot gateway
```

应看到类似输出：

```
WebSocket server listening on ws://127.0.0.1:8765/
```

### 3. 连接客户端

```bash
# 使用 websocat
websocat ws://127.0.0.1:8765/?client_id=alice

# 使用 Python
import asyncio, json, websockets

async def main():
    async with websockets.connect("ws://127.0.0.1:8765/?client_id=alice") as ws:
        ready = json.loads(await ws.recv())
        print(ready)  # {"event": "ready", "chat_id": "...", "client_id": "alice"}
        await ws.send(json.dumps({"content": "Hello nanobot!"}))
        reply = json.loads(await ws.recv())
        print(reply["text"])

asyncio.run(main())
```

## 连接 URL

```
ws://{host}:{port}{path}?client_id={id}&token={token}
```

| 参数 | 是否必填 | 说明 |
|-----------|----------|-------------|
| `client_id` | 否 | 供 `allowFrom` 鉴权用。省略时自动生成 `anon-xxxxxxxxxxxx`，最长截断 128 字符。 |
| `token` | 视配置 | 认证用。`websocketRequiresToken` 为 `true` 或配置了静态 `token` 时通常需要。 |

## 线协议

所有帧均为 **JSON 文本**。每条消息有 `event` 字段。

### 服务端 → 客户端

**`ready`** — 连接建立后立即发送：

```json
{
  "event": "ready",
  "chat_id": "uuid-v4",
  "client_id": "alice"
}
```

**`message`** — 完整智能体回复：

```json
{
  "event": "message",
  "chat_id": "uuid-v4",
  "text": "Hello! How can I help?",
  "media": ["/tmp/image.png"],
  "reply_to": "msg-id"
}
```

`media` 与 `reply_to` 仅在有值时出现。

**`delta`** — 流式文本片段（仅当 `streaming: true` 时）：

```json
{
  "event": "delta",
  "chat_id": "uuid-v4",
  "text": "Hello",
  "stream_id": "s1"
}
```

**`stream_end`** — 表示一段流式输出结束：

```json
{
  "event": "stream_end",
  "chat_id": "uuid-v4",
  "stream_id": "s1"
}
```

**`attached`** — 对 `new_chat` / `attach` 等入站信封的确认（见下文 [多会话多路复用](#多会话多路复用)）：

```json
{"event": "attached", "chat_id": "uuid-v4"}
```

**`error`** — 入站格式错误等**软错误**，**不断开**连接：

```json
{"event": "error", "detail": "invalid chat_id"}
```

### 客户端 → 服务端

**兼容旧版（默认聊天）：** 可发纯文本，或带可识别文字字段的 JSON 对象：

```json
"Hello nanobot!"
```

```json
{"content": "Hello nanobot!"}
```

识别顺序：`content`、`text`、`message`。非法 JSON 视为纯文本。这些帧会路由到该连接的**默认** `chat_id`（即 `ready` 里那个）。

**类型化信封（多会话）：** 任意带字符串字段 `type` 的 JSON 为类型化信封：

| `type` | 字段 | 作用 |
|--------|--------|--------|
| `new_chat` | — | 服务器生成新 `chat_id`、本连接订阅，并回复 `attached`。 |
| `attach` | `chat_id` | 订阅已有 `chat_id`（如页面刷新后恢复）。回复 `attached`。 |
| `message` | `chat_id`、`content` | 在指定 `chat_id` 上发送 `content`。**首次**在未知会话上发消息会自动 `attach`；不必须先发 `attach`。 |

完整流程见 [多会话多路复用](#多会话多路复用)。

## 配置项说明

所有字段在 `config.json` 的 `channels.websocket` 下。

### 连接

| 字段 | 类型 | 默认 | 说明 |
|-------|------|---------|-------------|
| `enabled` | bool | `false` | 是否启用 WebSocket 服务。 |
| `host` | string | `"127.0.0.1"` | 绑定地址。`"0.0.0.0"` 可接受外连。 |
| `port` | int | `8765` | 监听端口。 |
| `path` | string | `"/"` | WebSocket 升级路径。尾部斜杠会规范化（根路径 `/` 会保留）。 |
| `maxMessageBytes` | int | `1048576` | 入站单条消息最大字节数（1 KB – 16 MB）。 |

### 认证

| 字段 | 类型 | 默认 | 说明 |
|-------|------|---------|-------------|
| `token` | string | `""` | 静态共享密钥。设置后客户端需 `?token=<值>` 且**时间安全**比对一致；也可接受已签发的临时 token 作为回退。 |
| `websocketRequiresToken` | bool | `true` | 为 `true` 且**未**配置静态 `token` 时，客户端仍须持有效**签发**的 token。设为 `false` 可允许无认证连接（**仅**适合本机/可信网）。 |
| `tokenIssuePath` | string | `""` | 签发短时 token 的 HTTP 路径。须与 `path` 不同。见 [Token 签发](#token-签发)。 |
| `tokenIssueSecret` | string | `""` | 访问签发端点所需的密钥。空则**任意**客户端可取 token（会打日志警告）。 |
| `tokenTtlS` | int | `300` | 已签发 token 的存活秒数（30 – 86,400）。 |

### 访问控制

| 字段 | 类型 | 默认 | 说明 |
|-------|------|---------|-------------|
| `allowFrom` | 字符串列表 | `["*"]` | 允许的 `client_id`。`"*"` 表示全部；`[]` 表示全部拒绝。 |

### 流式

| 字段 | 类型 | 默认 | 说明 |
|-------|------|---------|-------------|
| `streaming` | bool | `true` | 开启后智能体以 `delta` + `stream_end` 发流式帧，否则整包 `message`。 |

### 保活

| 字段 | 类型 | 默认 | 说明 |
|-------|------|---------|-------------|
| `pingIntervalS` | float | `20.0` | WebSocket ping 间隔（5 – 300 秒）。 |
| `pingTimeoutS` | float | `20.0` | 等 pong 超时则关闭（5 – 300 秒）。 |

### TLS/SSL

| 字段 | 类型 | 默认 | 说明 |
|-------|------|---------|-------------|
| `sslCertfile` | string | `""` | TLS 证书（PEM）。与 `sslKeyfile` 同时设置才启用 WSS。 |
| `sslKeyfile` | string | `""` | TLS 私钥（PEM）。最低 TLS 版本为 TLSv1.2。 |

## Token 签发

生产环境在 `websocketRequiresToken: true` 时，建议用**短时 token**，而不是把静态密钥写死在客户端里。

### 流程

1. 客户端对 `GET {tokenIssuePath}` 请求，带 `Authorization: Bearer {tokenIssueSecret}`（或 `X-Nanobot-Auth` 头）。
2. 服务器返回一次性 token：

```json
{"token": "nbwt_aBcDeFg...", "expires_in": 300}
```

3. 客户端用 `?token=nbwt_aBcDeFg...&client_id=...` 建立 WebSocket。
4. Token 使用一次即**作废**，不能复用。

### 示例

```json
{
  "channels": {
    "websocket": {
      "enabled": true,
      "port": 8765,
      "path": "/ws",
      "tokenIssuePath": "/auth/token",
      "tokenIssueSecret": "your-secret-here",
      "tokenTtlS": 300,
      "websocketRequiresToken": true,
      "allowFrom": ["*"],
      "streaming": true
    }
  }
}
```

客户端：

```bash
# 1. 取 token
curl -H "Authorization: Bearer your-secret-here" http://127.0.0.1:8765/auth/token

# 2. 用 token 连接
websocat "ws://127.0.0.1:8765/ws?client_id=alice&token=nbwt_aBcDeFg..."
```

### 限制

- 已签发 token **单次**握手有效。
- 在途未消费 token 上限 10,000，超出返回 HTTP 429。
- 过期 token 在每次签发或校验时**惰性**清理。

## 多会话多路复用

单条 WebSocket 可并发承载多个聊天。服务器维护 `chat_id -> {connections}` 的**扇出**集合，同一会话也可在多个连接上**镜像**（如两个浏览器标签）。

### 典型流程（带侧栏的 Web UI）

```text
client                                server
  | --- connect -------------------->  |
  | <-- {"event":"ready",              |
  |      "chat_id":"d3..."}   (默认)   |
  |                                     |
  | --- {"type":"new_chat"} --------->  |
  | <-- {"event":"attached",            |
  |      "chat_id":"a1..."}             |
  |                                     |
  | --- {"type":"message",              |
  |      "chat_id":"a1...",             |
  |      "content":"hi"} ------------>  |
  | <-- {"event":"delta", ...}          |
  | <-- {"event":"stream_end", ...}     |
  |                                     |
  | --- {"type":"attach",               |  # 页面刷新后
  |      "chat_id":"a1..."} --------->  |
  | <-- {"event":"attached", ...}       |
```

### 规则

- 所有出站事件都带 `chat_id`，客户端必须按该字段分派。
- `chat_id` 格式：`^[A-Za-z0-9_:-]{1,64}$`，否则返回 `error`。
- `message` 在首次使用某会话时**自动 attach** —— 本连接上由 `new_chat` 建出的会话不必先发 `attach`。
- 信封错误、未知 `type`、错误 `chat_id` 等为**软错误**：回复 `{"event":"error","detail":"..."}`，**保持连接**。

### 向后兼容

只发纯文本或 `{"content": ...}` 的旧客户端**行为不变**：走连接默认的 `chat_id`（`ready` 里那个），无需新开关。

### 安全边界

`chat_id` 是一种**能力**（capability）：拿到 WebSocket 认证凭据**且**知道 `chat_id` 的一方，可订阅该会话并看到其输出。这对 nanobot 的本地单用户模型是可接受的。多租户部署应对 `chat_id` 按用户**命名空间**（或加每租户鉴权门）— nanobot **目前不**代劳。

## 安全说明

- **时间安全比较**：静态 token 使用 `hmac.compare_digest`，减轻时序攻击。
- **纵深防御**：`allowFrom` 在 HTTP 握手与消息层都会检查。
- **chat_id 即能力**：见 [多会话多路复用](#多会话多路复用)。握手鉴权是主要防线；通过后若知道 `chat_id` 可挂接任意会话。
- **TLS**：启用 SSL 时最低 **TLSv1.2**。
- **默认偏安全**：`websocketRequiresToken` 默认为 `true`。仅在可信网络显式设为 `false`。

## 媒体文件

出站的 `message` 里可能带 `media` 字段（本地文件路径）。远端客户端**不能直接**读这些路径，需要：

- 共享文件系统挂载，或
- 有 HTTP 静态服务把 nanobot 媒体目录暴露出去

## 常见模式

### 可信内网（无认证）

```json
{
  "channels": {
    "websocket": {
      "enabled": true,
      "host": "0.0.0.0",
      "port": 8765,
      "websocketRequiresToken": false,
      "allowFrom": ["*"],
      "streaming": true
    }
  }
}
```

### 静态 token（简单认证）

```json
{
  "channels": {
    "websocket": {
      "enabled": true,
      "token": "my-shared-secret",
      "allowFrom": ["alice", "bob"]
    }
  }
}
```

客户端使用 `?token=my-shared-secret&client_id=alice` 连接。

### 公网 + 签发 token

```json
{
  "channels": {
    "websocket": {
      "enabled": true,
      "host": "0.0.0.0",
      "port": 8765,
      "path": "/ws",
      "tokenIssuePath": "/auth/token",
      "tokenIssueSecret": "production-secret",
      "websocketRequiresToken": true,
      "sslCertfile": "/etc/ssl/certs/server.pem",
      "sslKeyfile": "/etc/ssl/private/server-key.pem",
      "allowFrom": ["*"]
    }
  }
}
```

### 自定义 path

```json
{
  "channels": {
    "websocket": {
      "enabled": true,
      "path": "/chat/ws",
      "allowFrom": ["*"]
    }
  }
}
```

客户端连 `ws://127.0.0.1:8765/chat/ws?client_id=...`。尾斜杠会规范化，`/chat/ws/` 与 `/chat/ws` 等价。
