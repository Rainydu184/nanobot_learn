# 通道插件指南

用三步写出自定义 nanobot 通道：**子类**、**打包**、**安装**。

英文原文与更新节奏以 [channel-plugin-guide.md](./channel-plugin-guide.md) 为准；本页为对照翻译。

> **说明：** 建议在 **nanobot 源码 clone** 环境下开发（`pip install -e .`）而不是只装 PyPI 发行版，以便始终能用到最新的基类与 API。

## 工作原理

nanobot 通过 Python [入口点（entry points）](https://packaging.python.org/en/latest/specifications/entry-points/) 发现通道插件。`nanobot gateway` 启动时会扫描：

1. `nanobot/channels/` 中的**内置**通道
2. 注册在 `nanobot.channels` 入口点组下的**外部**包

若配置里对应节为 `"enabled": true`，该通道会被实例化并启动。

## 快速开始

实现一个**最小**的 Webhook 通道：用 HTTP POST 收消息，在 `send` 里把回复送出去。

### 项目结构

```
nanobot-channel-webhook/
├── nanobot_channel_webhook/
│   ├── __init__.py          # 再导出 WebhookChannel
│   └── channel.py           # 通道实现
└── pyproject.toml
```

### 1. 实现通道

```python
# nanobot_channel_webhook/__init__.py
from nanobot_channel_webhook.channel import WebhookChannel

__all__ = ["WebhookChannel"]
```

```python
# nanobot_channel_webhook/channel.py
import asyncio
from typing import Any

from aiohttp import web
from loguru import logger
from pydantic import Field

from nanobot.channels.base import BaseChannel
from nanobot.bus.events import OutboundMessage
from nanobot.bus.queue import MessageBus
from nanobot.config.schema import Base


class WebhookConfig(Base):
    """Webhook 通道配置。"""
    enabled: bool = False
    port: int = 9000
    allow_from: list[str] = Field(default_factory=list)


class WebhookChannel(BaseChannel):
    name = "webhook"
    display_name = "Webhook"

    def __init__(self, config: Any, bus: MessageBus):
        if isinstance(config, dict):
            config = WebhookConfig(**config)
        super().__init__(config, bus)

    @classmethod
    def default_config(cls) -> dict[str, Any]:
        return WebhookConfig().model_dump(by_alias=True)

    async def start(self) -> None:
        """启动 HTTP 服务监听入站消息。

        重要：start() 必须**一直阻塞**（直到 stop() 被调用）。
        若提前返回，通道会被视为已死亡。
        """
        self._running = True
        port = self.config.port

        app = web.Application()
        app.router.add_post("/message", self._on_request)
        runner = web.AppRunner(app)
        await runner.setup()
        site = web.TCPSite(runner, "0.0.0.0", port)
        await site.start()
        logger.info("Webhook listening on :{}", port)

        # 阻塞直到被停止
        while self._running:
            await asyncio.sleep(1)

        await runner.cleanup()

    async def stop(self) -> None:
        self._running = False

    async def send(self, msg: OutboundMessage) -> None:
        """投递出站消息。

        msg.content  — Markdown 文本（按需转成平台格式）
        msg.media    — 要附带的本地文件路径列表
        msg.chat_id  — 接收方（与 _handle_message 里传入的 chat_id 相同）
        msg.metadata — 可能含 "_progress": True 表示流式分片
        """
        logger.info("[webhook] -> {}: {}", msg.chat_id, msg.content[:80])
        # 真实插件里：POST 到回调 URL、用 SDK 发送等

    async def _on_request(self, request: web.Request) -> web.Response:
        """处理入站 HTTP POST。"""
        body = await request.json()
        sender = body.get("sender", "unknown")
        chat_id = body.get("chat_id", sender)
        text = body.get("text", "")
        media = body.get("media", [])       # URL 列表

        # 关键：校验 allowFrom 后把消息放入总线，交给智能体处理
        await self._handle_message(
            sender_id=sender,
            chat_id=chat_id,
            content=text,
            media=media,
        )

        return web.json_response({"ok": True})
```

### 2. 注册入口点

```toml
# pyproject.toml
[project]
name = "nanobot-channel-webhook"
version = "0.1.0"
dependencies = ["nanobot-ai", "aiohttp"]

[project.entry-points."nanobot.channels"]
webhook = "nanobot_channel_webhook:WebhookChannel"

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.hatch.build.targets.wheel]
packages = ["nanobot_channel_webhook"]
```

**键名** `webhook` 即 `config.json` 里 `channels` 下的小节名。值指向你的 `BaseChannel` 子类。

### 3. 安装与配置

```bash
pip install -e .
nanobot plugins list      # 确认 Webhook 显示为 plugin
nanobot onboard           # 为已检测到的插件补默认配置
```

编辑 `~/.nanobot/config.json`：

```json
{
  "channels": {
    "webhook": {
      "enabled": true,
      "port": 9000,
      "allowFrom": ["*"]
    }
  }
}
```

### 4. 运行与测试

```bash
nanobot gateway
```

另开终端：

```bash
curl -X POST http://localhost:9000/message \
  -H "Content-Type: application/json" \
  -d '{"sender": "user1", "chat_id": "user1", "text": "Hello!"}'
```

智能体会收到并处理；回复由你的 `send()` 方法接收。

## BaseChannel API

### 必填（抽象）

| 方法 | 说明 |
|--------|-------------|
| `async start()` | **必须一直阻塞到结束。** 连接平台、收消息、每条都调用 `_handle_message()`。若直接返回，通道即视为已死。 |
| `async stop()` | 设 `self._running = False` 并清理。在 gateway 关闭时调用。 |
| `async send(msg: OutboundMessage)` | 将出站消息投递到对应平台。 |

### 交互式登录

若通道需要交互鉴权（例如扫码），可覆盖 `login(force=False)`：

```python
async def login(self, force: bool = False) -> bool:
    """
    执行通道特有的交互登录。

    Args:
        force: 为 True 时忽略已有凭据，重新鉴权。

    若已登录或本次登录成功则返回 True。
    """
    # 扫码类登录示例：
    # 1. force 则清空已存凭据
    # 2. 若已鉴权则直接返回
    # 3. 否则显示二维码并轮询确认
    # 4. 成功则保存 token
```

不需要交互登录的通道（如 Telegram/Discord 机器人 token）会继承默认 `login()`，直接返回 `True`。

用户触发方式：

```bash
nanobot channels login <通道名>
nanobot channels login <通道名> --force  # 重新登录
```

### Base 已提供

| 方法 / 属性 | 说明 |
|-------------------|-------------|
| `_handle_message(sender_id, chat_id, content, media?, metadata?, session_key?)` | **收到消息时调用。** 会检查 `is_allowed()` 再发布到总线。若 `supports_streaming` 为真，会自动设 `_wants_stream`。 |
| `is_allowed(sender_id)` | 按 `config.allow_from` 检查；`"*"` 全通过，`[]` 全拒绝。 |
| `default_config()`（类方法） | 供 `nanobot onboard` 的默认配置。在子类中覆盖以声明字段。 |
| `transcribe_audio(file_path)` | 若已配置，通过 Groq Whisper 转写音频。 |
| `supports_streaming` | 当配置有 `"streaming": true` **且** 子类实现 `send_delta()` 时为 `True`。 |
| `is_running` | 即 `self._running`。 |
| `login(force=False)` | 交互式登录。见上。 |

### 可选（流式）

| 方法 | 说明 |
|--------|-------------|
| `async send_delta(chat_id, delta, metadata?)` | 覆盖以接收流式分片。详见 [流式支持](#流式支持)。 |

### 消息类型

```python
@dataclass
class OutboundMessage:
    channel: str        # 你的通道名
    chat_id: str        # 接收方（与 _handle_message 里的一致）
    content: str        # Markdown — 按需转成平台格式
    media: list[str]    # 要附带的本地文件路径
    metadata: dict      # 可含: "_progress" 流式分片,
                        #       "message_id" 用于回复串线
```

## 流式支持

通道可**选择**支持实时流式：智能体按 token 推送，而不是只发最终一条。不实现也不影响非流式路径。

### 行为

**同时**满足时，智能体会走流式通道：

1. 配置中 `"streaming": true`
2. 子类**实现**了 `send_delta()`

任一条不满足则回退到普通的一次性 `send()`。

### 实现 `send_delta`

需处理两类调用：

```python
async def send_delta(self, chat_id: str, delta: str, metadata: dict[str, Any] | None = None) -> None:
    meta = metadata or {}

    if meta.get("_stream_end"):
        # 流式结束 — 做最终格式整理、清理等
        return

    # 普通分片 — 累加文字、更新界面等
    # delta 是较小的文本块（几个 token 量级）
```

**元数据标记：**

| 标记 | 含义 |
|------|--------|
| `_stream_delta: True` | 内容分片（`delta` 为新增文本） |
| `_stream_end: True` | 流式结束（`delta` 为空） |

### 示例：带流式的 Webhook

```python
class WebhookChannel(BaseChannel):
    name = "webhook"
    display_name = "Webhook"

    def __init__(self, config: Any, bus: MessageBus):
        if isinstance(config, dict):
            config = WebhookConfig(**config)
        super().__init__(config, bus)
        self._buffers: dict[str, str] = {}

    async def send_delta(self, chat_id: str, delta: str, metadata: dict[str, Any] | None = None) -> None:
        meta = metadata or {}
        if meta.get("_stream_end"):
            text = self._buffers.pop(chat_id, "")
            # 最终交付 — 格式化并发送完整消息
            await self._deliver(chat_id, text, final=True)
            return

        self._buffers.setdefault(chat_id, "")
        self._buffers[chat_id] += delta
        # 增量更新 — 把部分文本推给客户端
        await self._deliver(chat_id, self._buffers[chat_id], final=False)

    async def send(self, msg: OutboundMessage) -> None:
        # 非流式路径 — 不变
        await self._deliver(msg.chat_id, msg.content, final=True)
```

### 配置

按通道打开流式：

```json
{
  "channels": {
    "webhook": {
      "enabled": true,
      "streaming": true,
      "allowFrom": ["*"]
    }
  }
}
```

`streaming` 为 `false` 或省略时只调 `send()`，无流式额外开销。

### BaseChannel 流式相关

| 方法 / 属性 | 说明 |
|-------------------|-------------|
| `async send_delta(chat_id, delta, metadata?)` | 覆盖以处理流式分片。默认无操作。 |
| `supports_streaming` | 配置为 `streaming: true` 且子类实现 `send_delta` 时为 `True`。 |

## 配置

### 为何需要 Pydantic 模型

`BaseChannel.is_allowed()` 用 `getattr(self.config, "allow_from", [])` 读权限列表。Pydantic 模型上有 `allow_from` 属性，**而普通 `dict` 没有** — `getattr` 会静默得到默认 `[]`，**导致全部消息被拒绝**。

内置通道都使用 Pydantic 配置模型（继承 `nanobot.config.schema.Base`）。**插件通道也必须如此。**

### 推荐写法

1. 定义继承自 `nanobot.config.schema.Base` 的 Pydantic 模型：

```python
from pydantic import Field
from nanobot.config.schema import Base

class WebhookConfig(Base):
    """Webhook 通道配置。"""
    enabled: bool = False
    port: int = 9000
    allow_from: list[str] = Field(default_factory=list)
```

`Base` 配置了 `alias_generator=to_camel` 与 `populate_by_name=True`，故 JSON 里 `allowFrom` 与 `allow_from` 均可。

2. 在 `__init__` 里把 `dict` 转成模型：

```python
from typing import Any
from nanobot.bus.queue import MessageBus

class WebhookChannel(BaseChannel):
    def __init__(self, config: Any, bus: MessageBus):
        if isinstance(config, dict):
            config = WebhookConfig(**config)
        super().__init__(config, bus)
```

3. 用**属性**访问配置（不要 `.get()`）：

```python
async def start(self) -> None:
    port = self.config.port
    token = self.config.token
```

`allowFrom` 由 `_handle_message()` 统一处理 —— 你不必自己再鉴权一次。

4. 覆盖 `default_config()` 以便 `nanobot onboard` 写入 `config.json`：

```python
@classmethod
def default_config(cls) -> dict[str, Any]:
    return WebhookConfig().model_dump(by_alias=True)
```

> **说明：** `default_config()` 返回**普通** `dict`（不是 Pydantic 模型），因为要序列进 `config.json`。推荐对配置模型 `model_dump(by_alias=True)` —— 自动用 camelCase（`allowFrom`）且单一真相来源。

未覆盖时基类返回 `{"enabled": false}`。

## 命名约定

| 对象 | 格式 | 例 |
|------|--------|---------|
| PyPI 包名 | `nanobot-channel-{name}` | `nanobot-channel-webhook` |
| 入口点键 | `{name}` | `webhook` |
| 配置节 | `channels.{name}` | `channels.webhook` |
| Python 包 | `nanobot_channel_{name}` | `nanobot_channel_webhook` |

## 本地开发

```bash
git clone https://github.com/you/nanobot-channel-webhook
cd nanobot-channel-webhook
pip install -e .
nanobot plugins list    # Webhook 应显示为 plugin
nanobot gateway         # 端到端自测
```

## 验证

```bash
$ nanobot plugins list

  Name       Source    Enabled
  telegram   builtin  yes
  discord    builtin  no
  webhook    plugin   yes
```
