# My 工具

让智能体能感知并调整自己的运行时状态 —— 就像问同事「你忙吗？能换块大点显示器吗？」

## 为什么需要它

普通工具让智能体操作外部世界（读写文件、搜索代码），但智能体对自己一无所知：不知道当前用的是什么模型、还剩几轮迭代、或已消耗多少 token。

My 工具填补这个缺口。有了它，智能体可以：

- **知道自己是谁**：我用的什么模型？工作区在哪？还剩几轮迭代？
- **随任务调整**：任务复杂就扩大上下文窗口；简单聊天就切到更快的模型。
- **跨轮次记住一些事**：在草稿区里存笔记，下一对话轮次仍然存在。

## 配置

默认开启（只读模式）。智能体可以查看状态，但不能修改。

```yaml
tools:
  my:
    enable: true       # 默认：true
    allow_set: false   # 默认：false（只读）
```

在 `~/.nanobot/config.json` 中字段为 **camelCase**（例如 `allowSet`、`enable`），与 Pydantic 别名一致。

若允许智能体修改自己的配置（例如换模型、调参），将 `tools.my.allowSet` 设为 `true`（YAML 示例里对应 `allow_set`）。

旧版 `tools.myEnabled` / `tools.mySet` 在加载时会自动迁移，并在下次 `nanobot onboard` 刷新配置时原地写回新键名。

所有修改仅保存在内存中 —— 重启后恢复默认。

---

## `check` — 查看「我的」当前状态

不带参数时，返回主要配置概览：

```
my(action="check")
# → max_iterations: 40
#   context_window_tokens: 65536
#   model: 'anthropic/claude-sonnet-4-20250514'
#   workspace: PosixPath('/tmp/workspace')
#   provider_retry_mode: 'standard'
#   max_tool_result_chars: 16000
#   _current_iteration: 3
#   _last_usage: {'prompt_tokens': 45000, 'completion_tokens': 8000}
#   注意：prompt_tokens 是各轮累加，不是当前上下文窗口占用量。
```

带 `key` 参数时，可深入查看某一项配置：

```
my(action="check", key="_last_usage.prompt_tokens")
# → 至今为止已用掉多少 prompt token

my(action="check", key="model")
# → 当前运行在哪个模型上

my(action="check", key="web_config.enable")
# → 联网搜索是否开启
```

### 典型用法

| 场景 | 方式 |
|----------|-----|
| 「你用的什么模型？」 | `check("model")` |
| 「还能调用多少次工具？」 | `check("max_iterations")` 减 `check("_current_iteration")` |
| 「这轮对话用了多少 token？」 | `check("_last_usage")` — 各轮累加 |
| 「工作目录在哪？」 | `check("workspace")` |
| 「把完整配置给我看」 | `check()` |
| 「有没有在跑子智能体？」 | `check("subagents")` — 显示阶段、迭代、已用时间、工具事件等 |

---

## `set` — 运行时调参

修改会立即生效，无需重启。

```
my(action="set", key="max_iterations", value=80)
# → 将迭代上限从 40 提到 80

my(action="set", key="model", value="fast-model")
# → 切换到更快模型

my(action="set", key="context_window_tokens", value=131072)
# → 为长文档扩大上下文窗口
```

也可以在草稿区里存自定义状态：

```
my(action="set", key="current_project", value="nanobot")
my(action="set", key="user_style_preference", value="concise")
my(action="set", key="task_complexity", value="high")
# → 这些值会延续到下一对话轮次
```

### 受保护参数

以下参数有类型与范围校验，非法值会被拒绝：

| 参数 | 类型 | 范围 | 用途 |
|-----------|------|-------|---------|
| `max_iterations` | 整数 | 1–100 | 单轮对话内最大工具调用次数 |
| `context_window_tokens` | 整数 | 4,096–1,000,000 | 上下文窗口大小 |
| `model` | 字符串 | 非空 | 要使用的 LLM 模型 |

其它参数（如 `workspace`、`provider_retry_mode`、`max_tool_result_chars`）在值可安全序列化为 JSON 的前提下可自由设置。

---

## 实用场景

### 「这任务很吃紧，需要更大空间」

```
Agent: 代码库很大，我把上下文窗口调大以应对。
→ my(action="set", key="context_window_tokens", value=131072)
```

### 「就简单问一句，别浪费算力」

```
Agent: 这是直来直去的问题，我换成更快模型。
→ my(action="set", key="model", value="fast-model")
```

### 「跨轮次记住用户偏好」

```
第 1 轮: my(action="set", key="user_prefers_concise", value=True)
第 2 轮: my(action="check", key="user_prefers_concise")
# → True（仍记得用户喜欢简短回复）
```

### 「自诊断」

```
User: 「你为什么不联网搜索？」
Agent: 我查一下网络相关配置。
→ my(action="check", key="web_config.enable")
# → False
Agent: 网络搜索是关闭的 — 请在配置里设 web.enable: true。
```

### 「Token 预算管理」

```
Agent: 我看看还剩多少预算。
→ my(action="check", key="_last_usage")
# → {"prompt_tokens": 45000, "completion_tokens": 8000}
Agent: 目前大约用了 5.3 万 token。我会尽量精简后续回复。
```

### 「子智能体监控」

```
Agent: 我看看后台任务进展。
→ my(action="check", key="subagents")
# → 2 个子智能体:
#   [task-1] 'Code review'
#     phase: running, iteration: 5, elapsed: 12.3s
#     tools: read(✓), grep(✓)
#     usage: {'prompt_tokens': 8000, 'completion_tokens': 1200}
#   [task-2] 'Write tests'
#     phase: pending, iteration: 0, elapsed: 0.2s
#     tools: none
Agent: 代码审查在推进；写测试的任务还没开始。
```

---

## 安全机制

核心设计原则：**所有修改只存在于内存。重启后恢复默认。** 智能体无法造成持久性破坏。

### 禁止（BLOCKED）

不能查看或修改 —— 完全隐藏：

| 类别 | 属性 | 原因 |
|----------|-----------|--------|
| 核心基础设施 | `bus`, `provider`, `_running` | 改动会导致系统崩溃 |
| 工具注册表 | `tools` | 不能卸掉自己的工具 |
| 子系统 | `runner`, `sessions`, `consolidator` 等 | 影响其他用户/会话 |
| 敏感数据 | `_mcp_servers`, `_pending_queues` 等 | 含凭据与消息路由 |
| 安全边界 | `restrict_to_workspace`, `channels_config` | 突破会破坏隔离 |
| Python 内部 | `__class__`, `__dict__` 等 | 防止沙箱逃逸 |

### 只读（仅 check）

能查看，不能 set：

| 类别 | 属性 | 原因 |
|----------|-----------|--------|
| 子智能体管理 | `subagents` | 可观察，但替换会破坏系统 |
| 执行配置 | `exec_config` | 可查看沙箱/是否启用，不能改 |
| 网络配置 | `web_config` | 可查看是否开启，不能改 |
| 迭代计数 | `_current_iteration` | 仅由 runner 更新 |

### 敏感字段保护

子字段名若匹配敏感模式（`api_key`、`password`、`secret`、`token` 等），无论父路径如何，**check 与 set 均禁止**，防止通过点号路径泄密密钥（例如 `web_config.search.api_key`）。
