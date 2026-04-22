# nanobot 主要模块与实现逻辑

本文从**源码阅读与二次开发**角度，概括 `nanobot/` 包内各目录的职责、关键类型与一次完整对话在代码中的流经路径。细节以源码为准；配置与部署另见 [configuration.zh-CN.md](./configuration.zh-CN.md)、[CONFIG.zh-CN.md](./CONFIG.zh-CN.md) 与根目录 [README.zh-CN.md](../README.zh-CN.md)。

---

## 1. 总览：一次用户消息如何变成回复

Gateway 模式与 CLI 模式在**核心链路上一致**：`AgentLoop` 消费入站消息，经 `SessionManager` 与 `ContextBuilder` 组装上下文，由 `AgentRunner` 驱动 `LLMProvider` 与 `ToolRegistry` 多轮工具循环，最后产出文本并由通道或终端输出。

```mermaid
flowchart TB
  subgraph in [入站]
    CH[channels/*]
    BUS_IN[MessageBus.publish_inbound]
  end
  subgraph core [nanobot/agent]
    LOOP[AgentLoop]
    CTX[ContextBuilder]
    RUN[AgentRunner]
    REG[ToolRegistry]
  end
  subgraph llm [nanobot/providers]
    PROV[LLMProvider]
  end
  subgraph persist [会话与记忆]
    SESS[SessionManager / Session]
    MEM[MemoryStore / Consolidator / Dream]
  end
  CH --> BUS_IN --> LOOP
  LOOP --> SESS
  LOOP --> CTX
  CTX --> MEM
  LOOP --> RUN
  RUN --> PROV
  RUN --> REG
  REG --> RUN
  RUN --> LOOP
  LOOP --> BUS_OUT[MessageBus.publish_outbound]
  BUS_OUT --> CH
```

**会话键（`session_key`）**：默认多为 `"{channel}:{chat_id}"`；开启 `unifiedSession` 时可为共享键。API 与 SDK 使用固定或自定义键（如 `api:default`、`sdk:default`）。

---

## 2. `nanobot/config/` — 配置与路径

| 文件/概念 | 作用 |
|-----------|------|
| `loader.py` | `load_config()` / `save_config()`；失败时回退默认并打日志；可选 `_migrate_config` 升级旧字段；加载后应用 `security.network` 的 SSRF 白名单等。 |
| `schema.py` | Pydantic `Config` 及子模型（`agents`、`channels`、`providers`、`tools`、`gateway`、`api`）。新增配置项通常需改 Schema + 文档。 |
| `paths.py` | `get_data_dir`、`get_workspace_path`、`get_cron_dir` 等；与「当前 config 文件所在目录」绑定，支撑多实例。 |

**实现要点**：配置是单一事实来源；`channels` 对未知 IM 子块常 `extra="allow"`，由各通道自行解析。

---

## 3. `nanobot/bus/` — 消息总线

| 文件 | 作用 |
|------|------|
| `events.py` | `InboundMessage`、`OutboundMessage`：统一承载通道、发送者、聊天 ID、内容、媒体与 `metadata`。 |
| `queue.py` | `MessageBus`：`publish_inbound` / `consume_inbound` / `publish_outbound` / `consume_outbound`，用 `asyncio.Queue` 解耦通道与 Agent。 |

**实现要点**：通道不直接依赖 `AgentLoop`；Gateway 主协程一边消费出站并分发给各通道 `send()`，一边将入站发布进总线。

---

## 4. `nanobot/session/` — 会话持久化

| 文件 | 作用 |
|------|------|
| `manager.py` 等 | `Session`：`messages` 列表、`add_message`、`get_history`；在工具调用边界上保证「合法前缀」，避免半截 `assistant`+`tool` 链。 |
| `manager.py` | `SessionManager`：按 `session_key` 映射到安全文件名下的 JSONL；`get_or_create`、与旧版 sessions 目录兼容逻辑。 |

**实现要点**：落盘为可审计 JSONL；与 **Consolidator / AutoCompact** 协作时通过 `last_consolidated` 等元数据区分「已折叠进记忆/摘要」与「仍参与模型上下文」的部分。

---

## 5. `nanobot/channels/` — 聊天通道

| 概念 | 作用 |
|------|------|
| `base.py` | `BaseChannel`：`start` / `stop` / `send`；可选 `login()`、语音转写等。 |
| 各平台实现 | 将平台协议映射为 `InboundMessage` / `OutboundMessage`。 |
| `registry.py` + 入口点 | 内置通道 + `nanobot.channels` entry point 发现的外部插件。 |

**实现要点**：通道只做协议与消息映射，**不写业务 system prompt**；`allowFrom`、流式、`groupPolicy` 等多在配置与各通道 `start` 内处理。插件开发见 [channel-plugin-guide.md](./channel-plugin-guide.md) / [CHANNEL_PLUGIN_GUIDE.zh-CN.md](./CHANNEL_PLUGIN_GUIDE.zh-CN.md)。

---

## 6. `nanobot/providers/` — 大模型接入

| 概念 | 作用 |
|------|------|
| `base.py` | `LLMProvider`：`ToolCallRequest`、`LLMResponse`（usage、reasoning、错误重试元数据）；`should_execute_tools` 在拒答/过滤等 `finish_reason` 下**不执行工具**，防注入误执行。 |
| `registry.py` | `ProviderSpec` 列表：模型名关键字、环境变量、`strip_model_prefix`、网关检测等；README「加厂商两步」即此处 + `schema.py`。 |
| 各 Provider 实现 | OpenAI 兼容、Anthropic、Azure、各云厂商等。 |

**实现要点**：`AgentRunner` 只依赖抽象接口；流式与 thinking 由各 Provider 适配到统一 `LLMResponse`。

---

## 7. `nanobot/agent/` — 智能体核心

### 7.1 `loop.py` — `AgentLoop`

编排入口：从总线取消息、路由斜杠命令、拼上下文、调 Runner、处理 Cron / Subagent / Dream 触发、自动压缩与出站。初始化时向 `ToolRegistry` 注册读文件、`exec`、搜索、联网、MCP、`spawn`、Cron、Notebook、`my` 等（以当前版本 `loop.py` 为准）。

### 7.2 `runner.py` — `AgentRunner`

与通道无关的**纯执行循环**：给定 `messages` + tools + model，循环「模型 → 可选工具 → 模型」直到无工具调用或达到 `max_iterations`。内含空回复重试、工具结果截断、并发工具、`injection_callback`（中途注入消息）等。

### 7.3 `context.py` — `ContextBuilder`

生成 **system** 与合并后的 **user** 多模态消息：workspace 中 `AGENTS.md` / `SOUL.md` / `USER.md` / `TOOLS.md`、Memory 摘要、技能索引、Dream 相关 `history.jsonl` 片段等；可附加「运行时上下文」（时间、通道名等），并标注为不可信元数据以降低伪造风险。

### 7.4 `memory.py` — MemoryStore、Consolidator、Dream

- **MemoryStore**：维护 `memory/MEMORY.md`、`history.jsonl`、游标、可选 `GitStore` 等文件层。
- **Consolidator**：在上下文压力下将旧对话摘要追加到 `history.jsonl`。
- **Dream**：按间隔或手动 `/dream`，两阶段读新 history 与长期文件并**小步编辑** `SOUL.md` / `USER.md` / `MEMORY.md`。

详见 [memory.md](./memory.md) / [MEMORY.zh-CN.md](./MEMORY.zh-CN.md)。

### 7.5 `skills.py` — `SkillsLoader`

扫描 workspace 与包内 `nanobot/skills/`，解析 `SKILL.md`（front matter），区分 always-on 与按需加载；尊重 `disabled_skills`。

### 7.6 `subagent.py` — 子智能体

在隔离工具集与上下文中运行子任务，通过 `SpawnTool` 等与主循环协作。

### 7.7 `tools/` — 内置工具

每个工具实现 `Tool`：`name`、`to_schema()`、`execute()`。`ToolRegistry` 负责 OpenAI function schema、MCP 工具名前缀与注册顺序。代表模块：`filesystem`、`shell`、`search`、`web`、`mcp`、`spawn`、`message`、`cron` 等。

### 7.8 `autocompact.py` — AutoCompact

用户空闲超过 `idleCompactAfterMinutes` 时，在后台对较早消息做摘要并**重写**会话 JSONL 的合法后缀（与仅推进游标的「token 驱动 Consolidator」不同）；详见 [configuration.zh-CN.md](./configuration.zh-CN.md) 中 Auto Compact 章节。

### 7.9 `hook.py` — `AgentHook`

在 Runner 迭代前后、流式、工具执行前后插入回调；CLI 渲染、Gateway 进度、SDK 审计均依赖于此，而无需分叉 Runner 核心逻辑。

---

## 8. `nanobot/command/` — 斜杠命令

`CommandRouter`：按 priority / exact / prefix / intercept 分发；内置 `/status`、`/restart`、`/dream*` 等。部分命令可在不加会话锁的情况下优先处理。

---

## 9. `nanobot/cron/` — 定时任务

基于 `croniter` 等计算下次运行时间，文件锁防多进程重复执行；触发时回调进入 Agent 或自定义逻辑。

---

## 10. `nanobot/heartbeat/` — 心跳

周期性读 `HEARTBEAT.md`，用**虚拟工具调用**让模型在结构化输出中选择 `skip` / `run`；仅在 `run` 时执行完整 Agent 任务，避免解析自然语言的脆弱性。

---

## 11. `nanobot/api/` — OpenAI 兼容 HTTP

将 HTTP 请求映射到固定 `session_key`（如 `api:default`）；支持 SSE、`session_id`、multipart 文件上传等。见 [openai-api.md](./openai-api.md) / [openai-api.zh-CN.md](./openai-api.zh-CN.md)。

---

## 12. `nanobot/cli/` — 命令行

Typer 入口：`onboard`、`agent`、`gateway`、`serve`、`channels`、`status`、`provider login` 等。负责进程生命周期与终端体验，核心逻辑留在 `agent` / `channels` / `api`。

---

## 13. 推荐阅读顺序（读源码）

1. `pyproject.toml` — 依赖与 console script。  
2. `nanobot/config/schema.py` + `loader.py`。  
3. `nanobot/bus/events.py`、`queue.py`。  
4. `nanobot/session/manager.py`（合法消息边界）。  
5. `nanobot/agent/runner.py` → `loop.py`。  
6. `nanobot/agent/context.py` + `templates/agent/identity.md`。  
7. `nanobot/providers/base.py` + 任一具体 Provider。  
8. `nanobot/channels/base.py` + 任一具体 Channel。  
9. `tests/agent/`、`tests/channels/`、`tests/tools/`。

---

## 14. 相关文档

| 文档 | 用途 |
|------|------|
| [README.zh-CN.md](../README.zh-CN.md) | 学习向长文 + 与官方 README 对齐的速览 |
| [docs/README.zh-CN.md](./README.zh-CN.md) | 文档索引（中文） |
| [configuration.zh-CN.md](./configuration.zh-CN.md) | 配置教程全文翻译 |
| [CONFIG.zh-CN.md](./CONFIG.zh-CN.md) | `config.json` 字段速查 |
