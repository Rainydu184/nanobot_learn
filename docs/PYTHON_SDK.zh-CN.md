# Python SDK

英文原文与更新节奏以 [python-sdk.md](./python-sdk.md) 为准；本页为对照翻译。

以库的方式使用 nanobot —— 无需 CLI、无需 gateway，只用 Python。

## 快速开始

```python
import asyncio

from nanobot import Nanobot


async def main() -> None:
    bot = Nanobot.from_config()
    result = await bot.run("What time is it in Tokyo?")
    print(result.content)


asyncio.run(main())
```

`Nanobot.from_config()` 会复用你日常的 `~/.nanobot/config.json`，因此除非你在代码里覆盖，否则 SDK 与 CLI 使用相同的厂商、模型、工具与工作区默认值。

## 常见用法

### 指定配置文件或工作区

```python
from nanobot import Nanobot

bot = Nanobot.from_config(
    config_path="~/.nanobot/config.json",
    workspace="/my/project",
)
```

### 用 `session_key` 隔离对话

不同会话键对应相互独立的对话历史：

```python
await bot.run("hi", session_key="user-alice")
await bot.run("hi", session_key="task-42")
```

### 用 Hooks 做可观测性

钩子让你在不改 nanobot 内部实现的前提下观察工具调用、流式输出与迭代状态：

```python
from nanobot.agent import AgentHook, AgentHookContext


class AuditHook(AgentHook):
    async def before_execute_tools(self, context: AgentHookContext) -> None:
        for tc in context.tool_calls:
            print(f"[tool] {tc.name}")


result = await bot.run("Review this change", hooks=[AuditHook()])
```

## API 参考

### `Nanobot.from_config(config_path=None, *, workspace=None)`

从配置文件创建 `Nanobot` 实例。

| 参数 | 类型 | 默认 | 说明 |
|------|------|------|------|
| `config_path` | `str \| Path \| None` | `None` | `config.json` 路径。默认 `~/.nanobot/config.json`。 |
| `workspace` | `str \| Path \| None` | `None` | 覆盖配置中的工作区目录。 |

若显式传入的 `config_path` 不存在，会抛出 `FileNotFoundError`。

### `await bot.run(message, *, session_key="sdk:default", hooks=None)`

运行一次智能体，返回 `RunResult`。

| 参数 | 类型 | 默认 | 说明 |
|------|------|------|------|
| `message` | `str` | **必填** | 用户输入消息。 |
| `session_key` | `str` | `"sdk:default"` | 会话标识，用于隔离历史。不同 key 互不影响。 |
| `hooks` | `list[AgentHook] \| None` | `None` | 仅作用于本次 run 的生命周期钩子。 |

### `RunResult`

| 字段 | 类型 | 说明 |
|------|------|------|
| `content` | `str` | 智能体最终文本回复。 |
| `tools_used` | `list[str]` | 预留给更丰富的 SDK 内省；当前版本可能为空。 |
| `messages` | `list[dict]` | 预留给更丰富的 SDK 内省；当前版本可能为空。 |

## Hooks

继承 `AgentHook` 并覆盖你需要的方法即可介入智能体循环。

### 生命周期方法

| 方法 | 调用时机 |
|------|----------|
| `wants_streaming()` | 若需要按 token 触发 `on_stream()`，返回 `True` |
| `before_iteration(context)` | 每次调用 LLM 之前 |
| `on_stream(context, delta)` | 启用流式时，每个流式片段 |
| `on_stream_end(context, *, resuming)` | 流式结束时 |
| `before_execute_tools(context)` | 执行工具之前 |
| `after_iteration(context)` | 每次迭代之后 |
| `finalize_content(context, content)` | 变换最终输出文本 |

`AgentHookContext` 上常用字段包括：

- `iteration`
- `messages`
- `response`
- `usage`
- `tool_calls`
- `tool_results`
- `tool_events`
- `final_content`
- `stop_reason`
- `error`

### 示例：审计工具调用

```python
from nanobot.agent import AgentHook, AgentHookContext


class AuditHook(AgentHook):
    def __init__(self) -> None:
        super().__init__()
        self.calls: list[str] = []

    async def before_execute_tools(self, context: AgentHookContext) -> None:
        for tc in context.tool_calls:
            self.calls.append(tc.name)
            print(f"[audit] {tc.name}({tc.arguments})")
```

```python
hook = AuditHook()
result = await bot.run("List files in /tmp", hooks=[hook])
print(result.content)
print(f"Tools observed: {hook.calls}")
```

### 示例：接收流式 token

```python
from nanobot.agent import AgentHook, AgentHookContext


class StreamingHook(AgentHook):
    def wants_streaming(self) -> bool:
        return True

    async def on_stream(self, context: AgentHookContext, delta: str) -> None:
        print(delta, end="", flush=True)

    async def on_stream_end(self, context: AgentHookContext, *, resuming: bool) -> None:
        print()
```

### 组合多个 Hook

需要叠加行为时传入多个钩子：

```python
result = await bot.run("hi", hooks=[AuditHook(), MetricsHook()])
```

异步钩子方法按扇出执行并隔离错误。`finalize_content` 则是管道：每个钩子收到上一个钩子处理后的文本。

### 示例：后处理最终内容

```python
from nanobot.agent import AgentHook


class Censor(AgentHook):
    def finalize_content(self, context, content):
        return content.replace("secret", "***") if content else content
```

## 完整示例

```python
import asyncio
import time

from nanobot import Nanobot
from nanobot.agent import AgentHook, AgentHookContext


class TimingHook(AgentHook):
    def __init__(self) -> None:
        super().__init__()
        self._started_at = 0.0

    async def before_iteration(self, context: AgentHookContext) -> None:
        self._started_at = time.perf_counter()

    async def after_iteration(self, context: AgentHookContext) -> None:
        elapsed_ms = (time.perf_counter() - self._started_at) * 1000
        print(f"[timing] iteration {context.iteration} took {elapsed_ms:.1f}ms")


async def main() -> None:
    bot = Nanobot.from_config(workspace="/my/project")
    result = await bot.run(
        "Explain the main function",
        session_key="sdk:demo",
        hooks=[TimingHook()],
    )
    print(result.content)


asyncio.run(main())
```
