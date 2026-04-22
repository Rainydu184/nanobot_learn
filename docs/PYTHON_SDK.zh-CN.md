# Python SDK

> **说明：** 该接口在最新源码中仍属实验，计划在 `v0.1.5` 中正式发布。

以编程方式使用 nanobot —— 加载配置、运行智能体、获取结果。

## 快速开始

```python
import asyncio
from nanobot import Nanobot

async def main():
    bot = Nanobot.from_config()
    result = await bot.run("What time is it in Tokyo?")
    print(result.content)

asyncio.run(main())
```

## API

### `Nanobot.from_config(config_path?, *, workspace?)`

从配置文件创建 `Nanobot`。

| 参数 | 类型 | 默认 | 说明 |
|-------|------|---------|-------------|
| `config_path` | `str \| Path \| None` | `None` | `config.json` 路径。默认 `~/.nanobot/config.json`。 |
| `workspace` | `str \| Path \| None` | `None` | 覆盖配置中的工作区目录。 |

显式路径不存在时抛出 `FileNotFoundError`。

### `await bot.run(message, *, session_key?, hooks?)`

运行一次智能体。返回 `RunResult`。

| 参数 | 类型 | 默认 | 说明 |
|-------|------|---------|-------------|
| `message` | `str` | **必填** | 要处理的用户消息。 |
| `session_key` | `str` | `"sdk:default"` | 会话键，用于隔离不同对话。不同 key 有独立历史。 |
| `hooks` | `list[AgentHook] \| None` | `None` | 仅本 run 生效的生命周期钩子。 |

```python
# 会话隔离 — 不同用户有独立历史
await bot.run("hi", session_key="user-alice")
await bot.run("hi", session_key="user-bob")
```

### `RunResult`

| 字段 | 类型 | 说明 |
|-------|------|-------------|
| `content` | `str` | 智能体最终文本回复。 |
| `tools_used` | `list[str]` | 本次 run 中调用的工具名。 |
| `messages` | `list[dict]` | 原始消息历史（调试用）。 |

## Hooks

钩子用于在不改内部实现的前提下**观察或修改**智能体循环。

继承 `AgentHook` 并覆盖需要的方法即可：

| 方法 | 时机 |
|--------|--------|
| `before_iteration(ctx)` | 每次调用 LLM 前 |
| `on_stream(ctx, delta)` | 流式每个 token |
| `on_stream_end(ctx)` | 流式结束 |
| `before_execute_tools(ctx)` | 执行工具前（可检查 `ctx.tool_calls`） |
| `after_iteration(ctx, response)` | 每次 LLM 返回后 |
| `finalize_content(ctx, content)` | 变换最终输出文本 |

### 示例：审计 Hook

```python
from nanobot.agent import AgentHook, AgentHookContext

class AuditHook(AgentHook):
    def __init__(self):
        self.calls = []

    async def before_execute_tools(self, ctx: AgentHookContext) -> None:
        for tc in ctx.tool_calls:
            self.calls.append(tc.name)
            print(f"[audit] {tc.name}({tc.arguments})")

hook = AuditHook()
result = await bot.run("List files in /tmp", hooks=[hook])
print(f"Tools used: {hook.calls}")
```

### 组合多个 Hook

可传入多个钩子，**按顺序**执行，单个失败**不阻断**其他钩子：

```python
result = await bot.run("hi", hooks=[AuditHook(), MetricsHook()])
```

内部使用 `CompositeHook` 做扇出，并对错误做隔离。

### `finalize_content` 管道

与异步方法的「扇出」不同，`finalize_content` 是**管道**：每个钩子的输出作为下一个钩子的输入：

```python
class Censor(AgentHook):
    def finalize_content(self, ctx, content):
        return content.replace("secret", "***") if content else content
```

## 完整示例

```python
import asyncio
from nanobot import Nanobot
from nanobot.agent import AgentHook, AgentHookContext

class TimingHook(AgentHook):
    async def before_iteration(self, ctx: AgentHookContext) -> None:
        import time
        ctx.metadata["_t0"] = time.time()

    async def after_iteration(self, ctx, response) -> None:
        import time
        elapsed = time.time() - ctx.metadata.get("_t0", 0)
        print(f"[timing] iteration took {elapsed:.2f}s")

async def main():
    bot = Nanobot.from_config(workspace="/my/project")
    result = await bot.run(
        "Explain the main function",
        hooks=[TimingHook()],
    )
    print(result.content)

asyncio.run(main())
```
