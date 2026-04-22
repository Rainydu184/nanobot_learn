# 聊天应用

英文原文：[chat-apps.md](./chat-apps.md)

将 nanobot 接入你常用的聊天平台。想自建接入？请参阅[频道插件指南](./channel-plugin-guide.md)。

| 频道 | 你需要准备 |
|---------|---------------|
| **Telegram** | 来自 @BotFather 的 Bot token |
| **Discord** | Bot token + 消息内容（Message Content）意图 |
| **WhatsApp** | 扫码（`nanobot channels login whatsapp`） |
| **微信（Weixin）** | 扫码（`nanobot channels login weixin`） |
| **飞书** | App ID + App Secret |
| **钉钉** | App Key + App Secret |
| **Slack** | Bot token + 应用级（App-Level）token |
| **Matrix** | Homeserver URL + 访问令牌 |
| **邮件** | IMAP/SMTP 凭据 |
| **QQ** | App ID + App Secret |
| **企业微信** | Bot ID + Bot Secret |
| **Microsoft Teams** | App ID + App 密码 + 公网 HTTPS 端点 |
| **Mochat** | Claw token（支持自动配置） |

<details>
<summary><b>Telegram</b>（推荐）</summary>

**1. 创建机器人**
- 打开 Telegram，搜索 `@BotFather`
- 发送 `/newbot`，按提示操作
- 复制 token

**2. 配置**

```json
{
  "channels": {
    "telegram": {
      "enabled": true,
      "token": "YOUR_BOT_TOKEN",
      "allowFrom": ["YOUR_USER_ID"]
    }
  }
}
```

> 可在 Telegram 设置中查看你的**用户 ID**，通常显示为 `@yourUserId`。
> 复制时请**不要包含 `@` 符号**，再粘贴到配置文件中。


**3. 运行**

```bash
nanobot gateway
```

</details>

<details>
<summary><b>Mochat（Claw IM）</b></summary>

默认使用 **Socket.IO WebSocket**，并带有 HTTP 轮询回退。

**1. 让 nanobot 帮你配置 Mochat**

只需向 nanobot 发送如下消息（将 `xxx@xxx` 换成你的真实邮箱；**请保持英文原文**，以便与 skill 说明一致）：

```
Read https://raw.githubusercontent.com/HKUDS/MoChat/refs/heads/main/skills/nanobot/skill.md and register on MoChat. My Email account is xxx@xxx Bind me as your owner and DM me on MoChat.
```

nanobot 会自动注册、配置 `~/.nanobot/config.json`，并连接到 Mochat。

**2. 重启 gateway**

```bash
nanobot gateway
```

至此即可 —— nanobot 会处理其余步骤！

<br>

<details>
<summary>手动配置（进阶）</summary>

若希望手动配置，在 `~/.nanobot/config.json` 中加入如下内容：

> 请妥善保管 `claw_token`，仅应通过 `X-Claw-Token` 请求头发往你的 Mochat API 端点。

```json
{
  "channels": {
    "mochat": {
      "enabled": true,
      "base_url": "https://mochat.io",
      "socket_url": "https://mochat.io",
      "socket_path": "/socket.io",
      "claw_token": "claw_xxx",
      "agent_user_id": "6982abcdef",
      "sessions": ["*"],
      "panels": ["*"],
      "reply_delay_mode": "non-mention",
      "reply_delay_ms": 120000
    }
  }
}
```



</details>

</details>

<details>
<summary><b>Discord</b></summary>

**1. 创建机器人**
- 打开 https://discord.com/developers/applications
- 创建应用 → Bot → Add Bot
- 复制 bot token

**2. 开启意图（intents）**
- 在 Bot 设置中启用 **MESSAGE CONTENT INTENT**
- （可选）若计划基于成员数据做白名单，可启用 **SERVER MEMBERS INTENT**

**3. 获取你的用户 ID**
- Discord 设置 → 高级 → 开启 **开发者模式（Developer Mode）**
- 右键你的头像 → **复制用户 ID（Copy User ID）**

**4. 配置**

```json
{
  "channels": {
    "discord": {
      "enabled": true,
      "token": "YOUR_BOT_TOKEN",
      "allowFrom": ["YOUR_USER_ID"],
      "allowChannels": [],
      "groupPolicy": "mention",
      "streaming": true
    }
  }
}
```

> `groupPolicy` 控制机器人在群组频道中的回复方式：
> - `"mention"`（默认）—— 仅在被 @ 时回复
> - `"open"` —— 对所有消息回复
> 私聊（DM）在发送者位于 `allowFrom` 中时始终会回复。
> - 若将群组策略设为 open，请新建私密线程（private threads），再把机器人 @ 进该线程；否则该线程及其所在频道都会各自产生一个 bot 会话。
> `allowChannels` 将机器人限制在指定的 Discord 频道 ID。留空（默认）表示在机器人可见的每个频道中都可回复。示例：`["1234567890", "0987654321"]`。该过滤在 `allowFrom` 之后生效，两者都需通过。
> `streaming` 默认为 `true`。仅当你明确需要非流式回复时再关闭。

**5. 邀请机器人**
- OAuth2 → URL Generator
- Scopes：`bot`
- Bot Permissions：`Send Messages`、`Read Message History`
- 打开生成的邀请链接，将机器人加入你的服务器

**6. 运行**

```bash
nanobot gateway
```

</details>

<details>
<summary><b>Matrix（Element）</b></summary>

先安装 Matrix 相关依赖：

```bash
pip install nanobot-ai[matrix]
```

> [!NOTE]
> Matrix 不支持 Windows。`matrix-nio[e2e]` 依赖
> `python-olm`，在 Windows 上没有预编译 wheel，在
> `sys_platform == 'win32'` 时会被 `matrix` 额外依赖跳过。上述命令在 Windows 上仍会
> 成功执行，但不会安装 `matrix-nio`，因此启用 Matrix 频道时会在启动阶段失败。请使用 macOS、Linux 或 WSL2。

**1. 创建或选择 Matrix 账号**

- 在你的 homeserver 上创建或复用 Matrix 账号（例如 `matrix.org`）。
- 确认可用 Element 登录。

**2. 获取凭据**

- 你需要：
  - `userId`（示例：`@nanobot:matrix.org`）
  - `password`

（说明：出于兼容仍支持 `accessToken` 与 `deviceId`，但为获得可靠的端到端加密，建议使用密码登录。若提供
`password`，将忽略 `accessToken` 与 `deviceId`。）

**3. 配置**

```json
{
  "channels": {
    "matrix": {
      "enabled": true,
      "homeserver": "https://matrix.org",
      "userId": "@nanobot:matrix.org",
      "password": "mypasswordhere",
      "e2eeEnabled": true,
      "allowFrom": ["@your_user:matrix.org"],
      "groupPolicy": "open",
      "groupAllowFrom": [],
      "allowRoomMentions": false,
      "maxMediaBytes": 20971520
    }
  }
}
```

> 请保持 `matrix-store` 持久化 —— 若这些在重启间发生变化，加密会话状态会丢失。

| 选项 | 说明 |
|--------|-------------|
| `allowFrom` | 允许交互的用户 ID。空数组表示全部拒绝；使用 `["*"]` 表示允许所有人。 |
| `groupPolicy` | `open`（默认）、`mention` 或 `allowlist`。 |
| `groupAllowFrom` | 房间白名单（策略为 `allowlist` 时使用）。 |
| `allowRoomMentions` | 在 mention 模式下是否接受 `@room` 提及。 |
| `e2eeEnabled` | 是否启用 E2EE（默认 `true`）。设为 `false` 则仅明文。 |
| `maxMediaBytes` | 最大附件大小（默认 `20MB`）。设为 `0` 则禁止所有媒体。 |




**4. 运行**

```bash
nanobot gateway
```

</details>

<details>
<summary><b>WhatsApp</b></summary>

需要 **Node.js ≥18**。

**1. 关联设备**

```bash
nanobot channels login whatsapp
# 使用 WhatsApp → 设置 → 已关联的设备 扫描二维码
```

**2. 配置**

```json
{
  "channels": {
    "whatsapp": {
      "enabled": true,
      "allowFrom": ["+1234567890"]
    }
  }
}
```

**3. 运行**（两个终端）

```bash
# 终端 1
nanobot channels login whatsapp

# 终端 2
nanobot gateway
```

> 已有安装不会自动应用 WhatsApp 桥接的更新。
> 升级 nanobot 后，请用以下命令重建本地桥接：
> `rm -rf ~/.nanobot/bridge && nanobot channels login whatsapp`

</details>

<details>
<summary><b>飞书</b></summary>

使用 **WebSocket** 长连接 —— 无需公网 IP。

**1. 创建飞书机器人**
- 访问[飞书开放平台](https://open.feishu.cn/app)
- 新建应用 → 启用 **机器人** 能力
- **权限**：
  - `im:message`（发消息）与 `im:message.p2p_msg:readonly`（收消息）
  - **流式回复**（nanobot 默认）：需添加 **`cardkit:card:write`**（在飞书开发者后台常显示为 **创建与更新卡片**）。CardKit 实体与流式助手文本需要该权限。较老应用可能尚未具备 —— 打开**权限管理**启用该 scope，若控制台要求则**发布**新版本应用。
  - 若**无法**添加 `cardkit:card:write`，在 `channels.feishu` 下设置 `"streaming": false`（见下文）。机器人仍可用；回复使用普通交互卡片，无逐 token 流式。
- **事件**：添加 `im.message.receive_v1`（接收消息）
  - 选择 **长连接** 模式（需先运行 nanobot 以建立连接）
- 在「凭证与基础信息」获取 **App ID** 与 **App Secret**
- 发布应用

**2. 配置**

```json
{
  "channels": {
    "feishu": {
      "enabled": true,
      "appId": "cli_xxx",
      "appSecret": "xxx",
      "encryptKey": "",
      "verificationToken": "",
      "allowFrom": ["ou_YOUR_OPEN_ID"],
      "groupPolicy": "mention",
      "reactEmoji": "OnIt",
      "doneEmoji": "DONE",
      "toolHintPrefix": "🔧",
      "streaming": true,
      "domain": "feishu"
    }
  }
}
```

> `streaming` 默认为 `true`。若应用没有 **`cardkit:card:write`**（见上文权限），请设为 `false`。
> 长连接模式下 `encryptKey` 与 `verificationToken` 为可选。
> `allowFrom`：添加你的 open_id（给机器人发消息时可在 nanobot 日志中查看）。使用 `["*"]` 允许所有用户。
> `groupPolicy`：`"mention"`（默认 —— 仅在被 @ 时回复），`"open"`（回复所有群消息）。私聊始终会回复。
> `reactEmoji`：表示「处理中」的表情（默认：`OnIt`）。参见[可用表情](https://open.larkoffice.com/document/server-docs/im-v1/message-reaction/emojis-introduce)。
> `doneEmoji`：可选，表示「已完成」的表情（如 `DONE`、`OK`、`HEART`）。设置后，机器人在移除 `reactEmoji` 后会添加该反应。
> `toolHintPrefix`：流式卡片中内联工具提示的前缀（默认：`🔧`）。
> `domain`：`"feishu"`（默认）为中国区（open.feishu.cn），`"lark"` 为国际版 Lark（open.larksuite.com）。

**3. 运行**

```bash
nanobot gateway
```

> [!TIP]
> 飞书通过 WebSocket 收消息 —— 无需 webhook 或公网 IP！

</details>

<details>
<summary><b>QQ（QQ 单聊）</b></summary>

使用 **botpy SDK** 与 WebSocket —— 无需公网 IP。当前仅支持**私聊**。

**1. 注册并创建机器人**
- 访问 [QQ 开放平台](https://q.qq.com) → 注册为开发者（个人或企业）
- 创建新的机器人应用
- 进入 **开发设置** → 复制 **AppID** 与 **AppSecret**

**2. 配置沙箱用于测试**
- 在机器人管理后台找到 **沙箱配置**
- 在 **在消息列表配置** 下，点击 **添加成员** 并添加你自己的 QQ 号
- 添加后，用手机 QQ 扫描机器人二维码 → 打开机器人资料页 → 点「发消息」开始聊天

**3. 配置**

> - `allowFrom`：添加你的 openid（给机器人发消息时可在 nanobot 日志中查看）。使用 `["*"]` 表示公开访问。
> - `msgFormat`：可选。为兼容旧版 QQ 客户端使用 `"plain"`（默认），或在新客户端上使用 `"markdown"` 获得更丰富格式。
> - 生产环境：在机器人控制台提交审核并发布。完整发布流程见 [QQ 机器人文档](https://bot.q.qq.com/wiki/)。

```json
{
  "channels": {
    "qq": {
      "enabled": true,
      "appId": "YOUR_APP_ID",
      "secret": "YOUR_APP_SECRET",
      "allowFrom": ["YOUR_OPENID"],
      "msgFormat": "plain"
    }
  }
}
```

**4. 运行**

```bash
nanobot gateway
```

在 QQ 中给机器人发消息 —— 应能收到回复！

</details>

<details>
<summary><b>钉钉</b></summary>

使用 **Stream 模式** —— 无需公网 IP。

**1. 创建钉钉机器人**
- 访问[钉钉开放平台](https://open-dev.dingtalk.com/)
- 新建应用 → 添加 **机器人** 能力
- **配置**：
  - 将 **Stream 模式** 打开
- **权限**：添加发消息等必要权限
- 在「凭证」中获取 **AppKey**（Client ID）与 **AppSecret**（Client Secret）
- 发布应用

**2. 配置**

```json
{
  "channels": {
    "dingtalk": {
      "enabled": true,
      "clientId": "YOUR_APP_KEY",
      "clientSecret": "YOUR_APP_SECRET",
      "allowFrom": ["YOUR_STAFF_ID"]
    }
  }
}
```

> `allowFrom`：添加你的 staff ID。使用 `["*"]` 允许所有用户。

**3. 运行**

```bash
nanobot gateway
```

</details>

<details>
<summary><b>Slack</b></summary>

使用 **Socket 模式** —— 无需公网 URL。

**1. 创建 Slack 应用**
- 打开 [Slack API](https://api.slack.com/apps) → **Create New App** → 「From scratch」
- 填写名称并选择工作区

**2. 配置应用**
- **Socket Mode**：打开 → 生成带 `connections:write` scope 的 **App-Level Token** → 复制（`xapp-...`）
- **OAuth & Permissions**：添加机器人 scope：`chat:write`、`reactions:write`、`app_mentions:read`
- **Event Subscriptions**：打开 → 订阅机器人事件：`message.im`、`message.channels`、`app_mention` → Save Changes
- **App Home**：滚动到 **Show Tabs** → 启用 **Messages Tab** → 勾选 **「Allow users to send Slash commands and messages from the messages tab」**
- **Install App**：点击 **Install to Workspace** → 授权 → 复制 **Bot Token**（`xoxb-...`）

**3. 配置 nanobot**

```json
{
  "channels": {
    "slack": {
      "enabled": true,
      "botToken": "xoxb-...",
      "appToken": "xapp-...",
      "allowFrom": ["YOUR_SLACK_USER_ID"],
      "groupPolicy": "mention"
    }
  }
}
```

**4. 运行**

```bash
nanobot gateway
```

直接私信机器人，或在频道中 @ 它 —— 应能收到回复！

> [!TIP]
> - `groupPolicy`：`"mention"`（默认 —— 仅在被 @ 时回复），`"open"`（回复频道内所有消息），或 `"allowlist"`（限制到指定频道）。
> - 私信策略默认可用。设置 `"dm": {"enabled": false}` 可关闭私信。

</details>

<details>
<summary><b>邮件</b></summary>

为 nanobot 准备独立邮箱。通过 **IMAP** 轮询收件，经 **SMTP** 回复 —— 类似个人邮件助理。

**1. 获取凭据（以 Gmail 为例）**
- 为机器人创建专用 Gmail（例如 `my-nanobot@gmail.com`）
- 启用两步验证 → 创建[应用专用密码](https://myaccount.google.com/apppasswords)
- IMAP 与 SMTP 均使用该应用密码

**2. 配置**

> - `consentGranted` 必须为 `true` 才允许访问邮箱。这是安全开关 —— 设为 `false` 可完全禁用。
> - `allowFrom`：添加你的邮箱。使用 `["*"]` 表示接受任意发件人。
> - `smtpUseTls` 与 `smtpUseSsl` 默认分别为 `true` / `false`，适用于 Gmail（587 端口 + STARTTLS）。一般无需再显式设置。
> - 若仅希望读取/分析邮件而不自动回复，设置 `"autoReplyEnabled": false`。
> - `allowedAttachmentTypes`：保存匹配这些 MIME 类型的入站附件 —— `["*"]` 表示全部，例如 `["application/pdf", "image/*"]`（默认 `[]` = 不保存）。
> - `maxAttachmentSize`：单个附件最大字节数（默认 `2000000` / 2MB）。
> - `maxAttachmentsPerEmail`：每封邮件最多保存的附件数（默认 `5`）。

```json
{
  "channels": {
    "email": {
      "enabled": true,
      "consentGranted": true,
      "imapHost": "imap.gmail.com",
      "imapPort": 993,
      "imapUsername": "my-nanobot@gmail.com",
      "imapPassword": "your-app-password",
      "smtpHost": "smtp.gmail.com",
      "smtpPort": 587,
      "smtpUsername": "my-nanobot@gmail.com",
      "smtpPassword": "your-app-password",
      "fromAddress": "my-nanobot@gmail.com",
      "allowFrom": ["your-real-email@gmail.com"],
      "allowedAttachmentTypes": ["application/pdf", "image/*"]
    }
  }
}
```


**3. 运行**

```bash
nanobot gateway
```

</details>

<details>
<summary><b>微信（Weixin）</b></summary>

通过 ilinkai 个人微信 API 使用 **HTTP 长轮询** 与扫码登录。无需本地微信桌面客户端。

**1. 安装含微信支持的版本**

```bash
pip install "nanobot-ai[weixin]"
```

**2. 配置**

```json
{
  "channels": {
    "weixin": {
      "enabled": true,
      "allowFrom": ["YOUR_WECHAT_USER_ID"]
    }
  }
}
```

> - `allowFrom`：添加你在 nanobot 日志中看到的、对应你微信账号的发送者 ID。使用 `["*"]` 允许所有用户。
> - `token`：可选。若省略，可交互式登录，nanobot 会为你保存 token。
> - `routeTag`：可选。当你的上游微信部署需要请求路由时，nanobot 会将其作为 `SKRouteTag` 头发送。
> - `stateDir`：可选。微信状态默认存放在 nanobot 的运行目录。
> - `pollTimeout`：可选的长轮询超时（秒）。

**3. 登录**

```bash
nanobot channels login weixin
```

使用 `--force` 可重新认证并忽略已保存的 token：

```bash
nanobot channels login weixin --force
```

**4. 运行**

```bash
nanobot gateway
```

</details>

<details>
<summary><b>企业微信（Wecom）</b></summary>

> 此处使用 [wecom-aibot-sdk-python](https://github.com/chengyongru/wecom_aibot_sdk)（官方 [@wecom/aibot-node-sdk](https://www.npmjs.com/package/@wecom/aibot-node-sdk) 的社区 Python 版）。
>
> 使用 **WebSocket** 长连接 —— 无需公网 IP。

**1. 安装可选依赖**

```bash
pip install nanobot-ai[wecom]
```

**2. 创建企业微信 AI 机器人**

进入企业微信管理后台 → 智能机器人 → 创建机器人 → 选择 **API 模式** 与 **长连接**。复制 Bot ID 与 Secret。

**3. 配置**

```json
{
  "channels": {
    "wecom": {
      "enabled": true,
      "botId": "your_bot_id",
      "secret": "your_bot_secret",
      "allowFrom": ["your_id"]
    }
  }
}
```

**4. 运行**

```bash
nanobot gateway
```

</details>

<details>
<summary><b>Microsoft Teams</b>（MVP —— 仅私信）</summary>

> 私信文本收发、租户感知 OAuth、会话引用持久化。
> 使用公网 HTTPS webhook —— 无 WebSocket；需要隧道或反向代理。

**1. 安装可选依赖**

```bash
pip install nanobot-ai[msteams]
```

**2. 创建 Teams / Azure 机器人应用注册**

创建或复用 Microsoft Teams / Azure 机器人应用注册。将机器人消息终结点设为以 `/api/messages` 结尾的公网 HTTPS URL。

**3. 配置**

```json
{
  "channels": {
    "msteams": {
      "enabled": true,
      "appId": "YOUR_APP_ID",
      "appPassword": "YOUR_APP_SECRET",
      "tenantId": "YOUR_TENANT_ID",
      "host": "0.0.0.0",
      "port": 3978,
      "path": "/api/messages",
      "allowFrom": ["*"],
      "replyInThread": true,
      "mentionOnlyResponse": "Hi — what can I help with?",
      "validateInboundAuth": true
    }
  }
}
```

> - `replyInThread: true` 在存在已保存的 `activity_id` 时，会回复触发该 Teams 活动的线程。
> - `mentionOnlyResponse` 控制用户仅发送机器人提及（`<at>Nanobot</at>`）时 Nanobot 收到的内容。设为 `""` 可忽略仅提及类消息。
> - `validateInboundAuth: true` 启用入站 Bot Framework bearer token 校验（签名、issuer、audience、有效期、`serviceUrl`）。这是公网部署的安全默认。仅本地开发或严格受控测试时可设为 `false`。

**4. 运行**

```bash
nanobot gateway
```

</details>
