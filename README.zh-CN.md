# nanobot 中文学习指南（详细版）

> 本文面向**理解架构、阅读源码与本地开发**，系统说明各模块职责、典型用法与实现逻辑。各聊天平台的 JSON 配置、Docker、多实例等「运维向」细节仍以根目录 [README.md](./README.md) 与官方文档为准：<https://nanobot.wiki/docs/latest/getting-started/nanobot-overview>。仓库内文档索引见 [docs/README.md](./docs/README.md)。**`config.json` 字段级中文说明**见 [docs/CONFIG.zh-CN.md](./docs/CONFIG.zh-CN.md)（与 [docs/configuration.md](./docs/configuration.md) 互补）。**第一次读仓库请先跟：** [docs/LEARNING_PATH.zh-CN.md](./docs/LEARNING_PATH.zh-CN.md)。

---

## 0. 与英文 README 对齐的速览

下列内容与根目录 [README.md](./README.md) 保持一致，便于拉取最新代码后快速对照。

### 近期动态（节选）

- **2026-04-21** 发布 **v0.1.5.post2**：Windows 与 Python 3.14 支持、Office 文档读取、OpenAI 兼容 API 的 SSE 流式、会话 / 记忆 / 通道侧可靠性增强等（完整条目见英文 README 的 News）。
- 更早的发布说明与路线图同样以英文 README 为准。

### 核心特点

- **极轻量**：核心循环小而可读，仍能稳定长期运行。
- **适合学习**：代码刻意保持简单，便于阅读、修改与扩展。
- **实用**：通道、API、记忆、MCP、部署路径已内置。
- **可折腾**：从本仓库 `docs/` 即可深入，而不依赖单一巨型文档站。

### 安装

> [!IMPORTANT]
> 想要**最新功能与实验特性**，请优先**源码安装**；想要**更稳定的日常体验**，请用 PyPI 或 `uv` 安装发行版（与根目录 README 说明一致）。

**源码安装**

```bash
git clone https://github.com/HKUDS/nanobot.git
cd nanobot
pip install -e .
```

**使用 uv**

```bash
uv tool install nanobot-ai
```

**PyPI**

```bash
pip install nanobot-ai
```

### 快速开始

**1. 初始化**

```bash
nanobot onboard
```

**2. 配置**（`~/.nanobot/config.json`）

在现有配置上**合并**下面两段（勿整文件覆盖）。示例 API Key（全球用户常用 [OpenRouter](https://openrouter.ai/keys)）：

```json
{
  "providers": {
    "openrouter": {
      "apiKey": "sk-or-v1-xxx"
    }
  }
}
```

默认模型（可显式指定 `provider`，否则自动识别）：

```json
{
  "agents": {
    "defaults": {
      "provider": "openrouter",
      "model": "anthropic/claude-opus-4-6"
    }
  }
}
```

**3. 对话**

```bash
nanobot agent
```

- 更多厂商、联网、MCP、安全选项：[docs/configuration.md](./docs/configuration.md) · 中文字段表：[docs/CONFIG.zh-CN.md](./docs/CONFIG.zh-CN.md)
- 接入 Telegram、Discord、微信、飞书等：[docs/chat-apps.md](./docs/chat-apps.md)
- Docker 与 Linux 服务：[docs/deployment.md](./docs/deployment.md)

### WebUI（开发）

WebUI 需在**源码目录**下构建，与正式发行包尚未捆绑；步骤见 [webui/README.md](./webui/README.md)。启用通道示例：`{ "channels": { "websocket": { "enabled": true } } }`，然后 `nanobot gateway`，再在 `webui/` 下 `bun install` 与 `bun run dev`。

---

## 1. 项目是做什么的

**nanobot** 是一个**超轻量的个人 AI 智能体（Agent）**框架（Python，灵感来自 [OpenClaw](https://github.com/openclaw/openclaw)）。在代码量刻意保持精简的前提下，提供：

- 终端 **CLI 对话**（`nanobot agent`）
- **多 IM 通道**（Telegram、飞书、Discord 等）经 **Gateway** 长连接收消息
- **工具调用**（读文件、执行命令、联网搜索、MCP 等）
- **会话持久化**、**记忆（Memory / Dream）**、**定时任务（Cron）**、**心跳（Heartbeat）**
- **OpenAI 兼容 HTTP API**（可选依赖 `aiohttp`）、**Python SDK**（见 `docs/`）

- **PyPI 包名**：`nanobot-ai`  
- **Python**：`>= 3.11`（见 `pyproject.toml`）  
- **许可证**：MIT  

声明：项目用于教育、研究与技术交流；与加密货币等无关。

---

## 2. 运行时目录与「配置从哪来」（实现逻辑）

nanobot 把**全局配置**与**工作区（Workspace）**分开，这是读代码时首先要建立的 mental model。

| 路径（默认） | 作用 |
|-------------|------|
| `~/.nanobot/config.json` | 主配置：模型、厂商 API Key、各 `channels` 开关与密钥等。由 `nanobot/config/loader.py` 读取，校验为 Pydantic 的 `Config`（`config/schema.py`）。 |
| `~/.nanobot/workspace/` | **Agent 工作目录**：会话 JSONL、用户可编辑的 `SOUL.md` / `USER.md`、`memory/`、`HEARTBEAT.md`、技能目录等。`config/paths.py` 中 `get_workspace_path()` 解析。 |
| `~/.nanobot/cron/`、`logs/`、`media/` 等 | 定时任务存储、日志、各通道媒体缓存等，由 `get_runtime_subdir()` 等派生。 |

**实现要点**：`load_config()` 若文件不存在或解析失败会回退默认配置并打日志；加载后会调用 `security.network.configure_ssrf_whitelist`，把配置里的 SSRF 白名单应用到网络访问层。

多实例场景可通过环境变量或 API 切换「当前 config 路径」（`set_config_path`），使数据目录与配置一一对应。

---

## 3. 端到端数据流（从用户消息到回复）

下面描述**Gateway 模式**（多通道）与 **CLI 模式**在结构上的共性：核心都是 `AgentLoop` + `MessageBus` + `SessionManager`。

```mermaid
flowchart LR
  subgraph channels [channels]
    TG[Telegram / 飞书 / ...]
  end
  subgraph bus [bus]
    Qin[inbound 队列]
    Qout[outbound 队列]
  end
  subgraph core [agent]
    Loop[AgentLoop]
    Ctx[ContextBuilder]
    Run[AgentRunner + Provider]
    Tools[ToolRegistry]
  end
  subgraph persist [session + workspace]
    Sess[SessionManager / JSONL]
    Mem[MemoryStore / Dream / Consolidator]
  end
  TG -->|InboundMessage| Qin
  Qin --> Loop
  Loop --> Sess
  Loop --> Ctx
  Ctx --> Mem
  Loop --> Run
  Run --> Tools
  Tools --> Run
  Run --> Loop
  Loop -->|OutboundMessage| Qout
  Qout --> TG
```

**逻辑顺序（简化）**：

1. **通道**把平台消息转成 `bus/events.py` 里的 `InboundMessage`（含 `channel`、`sender_id`、`chat_id`、`content`、媒体 URL、`metadata`）。`session_key` 默认为 `"{channel}:{chat_id}"`，用于区分不同对话线程。
2. **AgentLoop** 从总线取入站消息，解析斜杠命令（`command/`），否则进入正常对话流程。
3. 用 **SessionManager** 按 `session_key` 加载或创建会话，维护 **OpenAI 风格消息列表**（含 `tool_calls` / `tool` 角色等），落盘为 workspace 下 `sessions/*.jsonl`。
4. **ContextBuilder** 拼装发给模型的 **system** 与 **messages**：身份模板、`AGENTS.md` / `SOUL.md` / `USER.md` / `TOOLS.md`、**MemoryStore** 读出的长期记忆摘要、**SkillsLoader** 注入的技能说明、Dream 未处理前的 **history.jsonl** 片段等；用户消息前还可注入「运行时上下文」（当前时间、通道名等非指令元数据）。
5. **AgentRunner** 调用 **LLMProvider** 发起一次生成；若返回 `tool_calls` 且 `finish_reason` 允许执行工具，则依次（或可并发）执行 **ToolRegistry** 中的工具，把结果追加进消息列表，再进入下一轮模型调用，直到无工具调用或达到迭代上限。
6. 最终助手文本经 **OutboundMessage** 进入出站队列，由对应通道 **send()** 发回 IM 或打印到 CLI。

**CLI 模式**（`nanobot agent`）不经过双队列长驻网关，但内部仍会构造与上述一致的会话与 Runner 调用链，便于调试。

---

## 4. 包内目录总览

| 目录 | 一句话职责 |
|------|------------|
| `nanobot/agent/` | 智能体核心：循环、上下文、记忆、技能、子 Agent、工具注册与执行、自动压缩等。 |
| `nanobot/bus/` | 通道与 Agent 解耦的异步消息队列与事件类型。 |
| `nanobot/session/` | 会话实体与按 key 的 JSONL 持久化。 |
| `nanobot/channels/` | 各聊天平台适配；统一继承 `BaseChannel`。 |
| `nanobot/providers/` | 各 LLM 厂商与 OpenAI 兼容网关的适配层。 |
| `nanobot/config/` | 配置路径、JSON 加载/迁移、Pydantic Schema。 |
| `nanobot/cli/` | Typer CLI：`onboard`、`agent`、`gateway`、`serve` 等。 |
| `nanobot/command/` | 聊天内斜杠命令路由与内置命令实现。 |
| `nanobot/cron/` | 定时任务存储、调度与触发回调。 |
| `nanobot/heartbeat/` | 周期性唤醒模型阅读 `HEARTBEAT.md` 并决定是否执行任务。 |
| `nanobot/api/` | OpenAI 兼容 HTTP 服务（固定 API 会话）。 |
| `nanobot/security/` | 如 SSRF 白名单等网络安全相关逻辑。 |
| `nanobot/skills/` | 随包分发的内置技能（`SKILL.md` 等）。 |
| `nanobot/templates/` | Jinja2 渲染的提示词片段（身份、策略、Dream 阶段等）。 |
| `nanobot/utils/` | 通用工具函数、模板渲染、运行时文案等。 |

---

## 5. 分模块说明：功能、用法与实现逻辑

### 5.1 `nanobot/config/` — 配置与路径

**功能**：集中管理「配置文件在哪、工作区在哪、迁移规则是什么」。

- **`loader.py`**：`load_config()` / `save_config()`；支持 `_migrate_config` 做旧版字段升级；加载后应用 SSRF 白名单。
- **`schema.py`**：Pydantic 模型描述整个 `config.json` 结构（`agents`、`providers`、`channels`、`tools` 等），改配置项通常要同时改 Schema 与文档。
- **`paths.py`**：`get_data_dir`、`get_workspace_path`、`get_cron_dir` 等，保证目录存在（`ensure_dir`）。

**使用方式**：用户侧主要是编辑 `~/.nanobot/config.json`；开发侧在代码里通过 `load_config()` 取 `Config` 对象，避免手写字典键名。

**实现逻辑**：配置是「单一事实来源」；路径从「当前 config 文件所在目录」派生，便于多实例部署。

---

### 5.2 `nanobot/bus/` — 消息总线

**功能**：用两个 `asyncio.Queue` 解耦「通道」与「Agent」，避免通道实现里直接依赖 AgentLoop。

- **`events.py`**：`InboundMessage`（入站）、`OutboundMessage`（出站），字段设计覆盖多通道的回复线程、媒体、元数据。
- **`queue.py`**：`MessageBus` — `publish_inbound` / `consume_inbound` / `publish_outbound` / `consume_outbound`，以及队列深度查询。

**实现逻辑**：生产者—消费者模型；Gateway 主协程一边 `consume_outbound` 分发给各通道，一边把通道收到的消息 `publish_inbound`。

---

### 5.3 `nanobot/session/` — 会话

**功能**：为每个 `session_key` 维护对话历史，并保证写入模型的历史在 **工具调用边界** 上是合法的（避免从半截 `assistant`+`tool` 链开始）。

- **`Session`**：`messages` 列表、`add_message`、`get_history`（带 `last_consolidated` 与 `find_legal_message_start` 处理）、`retain_recent_legal_suffix`（截断时仍保持合法后缀）。
- **`SessionManager`**：JSONL 路径规则（安全文件名）、`get_or_create`、与旧版全局 sessions 目录的兼容（`get_legacy_sessions_dir`）。

**实现逻辑**：会话文件是**可审计的明文**；与 **Consolidator / AutoCompact** 协作时，`last_consolidated` 表示前面已被折叠进记忆或归档，不必重复送进模型。

---

### 5.4 `nanobot/channels/` — 聊天通道

**功能**：把各 IM 的协议差异封进 `BaseChannel` 子类：连接、收消息、发消息、可选 `login()`（如扫码）。

- **`base.py`**：抽象 `start` / `stop` / `send`；可选语音转文字 `transcribe_audio`（Groq/OpenAI Whisper）。
- **具体文件**：如 `telegram.py`、`feishu.py`、`discord.py`、`websocket.py` 等；**插件**机制见 `channels/registry.py` 与 [docs/channel-plugin-guide.md](./docs/channel-plugin-guide.md)（中文版：[CHANNEL_PLUGIN_GUIDE.zh-CN.md](./docs/CHANNEL_PLUGIN_GUIDE.zh-CN.md)）。

**使用方式**：在 `config.json` 的 `channels` 下启用对应块，运行 `nanobot gateway`；部分通道需 `nanobot channels login <name>`。

**实现逻辑**：通道只负责协议与 `InboundMessage`/`OutboundMessage` 映射，**不包含业务提示词**；鉴权与 allowlist 多在配置与各通道 `start` 逻辑中完成。

---

### 5.5 `nanobot/providers/` — 大模型接入

**功能**：把「一次 chat completion + 工具定义」统一成 `LLMProvider` 接口，屏蔽 OpenAI、Anthropic、Azure、各类网关（OpenRouter 等）的差异。

- **`base.py`**：`LLMProvider` 抽象类；`ToolCallRequest`、`LLMResponse`（含 `usage`、`reasoning_content`、`thinking_blocks`、错误重试元数据）；`should_execute_tools` 根据 `finish_reason` **拒绝在拒答/过滤/错误时执行工具**，避免误执行注入调用。
- **`registry.py`**：`ProviderSpec` 列表是**单一注册表**：模型名关键字匹配、环境变量名、后端实现类、`strip_model_prefix` 等网关行为；README 写「加厂商两步」即指此处 + `schema.py` 增加配置块。
- **子包/文件**：`openai_compat_provider.py`、`anthropic` 相关、`azure_openai_provider.py`、`openai_responses/` 等。

**使用方式**：用户在 `config.json` 的 `providers` 里填 API Key / `apiBase`；在 `agents.defaults` 里设 `model` 与可选 `provider`。

**实现逻辑**：Runner 只依赖 `LLMProvider`；新增厂商时实现接口并在 `PROVIDERS` 注册，CLI `nanobot status` 等会从注册表派生展示信息。

---

### 5.6 `nanobot/agent/` — 智能体核心

#### 5.6.1 `loop.py` — `AgentLoop`

**功能**：文档字符串概括的五步——从 bus 收消息、拼上下文、调 LLM、执行工具、发回响应；并把 Cron、Subagent、AutoCompact、Dream、命令路由等**编排**在一起。

**实现逻辑要点**：

- 使用 **`AgentRunner`** 执行「多轮工具循环」，通过 **`AgentHook`**（如 `_LoopHook`）在流式输出、工具执行前后插入 UI 回调与日志。
- 内置 **`ToolRegistry`**，注册读/写文件、`exec`、grep/glob、web_search/web_fetch、消息发送、`spawn` 子 Agent、Cron、Notebook、MCP 等（具体以 `loop.py` 初始化为准）。
- **`UNIFIED_SESSION_KEY`** 等用于跨通道统一会话等特殊模式（见代码与 README）。

#### 5.6.2 `runner.py` — `AgentRunner`

**功能**：与「产品层」无关的**纯执行循环**：给定 `messages` + `tools` + `model`，直到模型不再要工具或达到 `max_iterations`。

**实现逻辑要点**：

- 处理 **空回复重试**、**长度恢复**、**工具结果截断**、**微压缩（microcompact）** 等对长会话的健壮性逻辑。
- 支持 **并发工具**（`concurrent_tools`）、**checkpoint**、**injection_callback**（中途注入用户/系统消息）等高级能力。
- `AgentRunSpec` / `AgentRunResult` 明确一次运行的输入输出，便于单测与 Subagent 复用。

#### 5.6.3 `context.py` — `ContextBuilder`

**功能**：生成 **system prompt** 与合并用户消息（含多模态块）；从 workspace 读 bootstrap 文件；拼接 Memory、Always-on 技能、技能索引、`history.jsonl` 近期条目。

**实现逻辑**：system 侧是「长期稳定指令 + 可变记忆/技能」；用户消息前增加 **Runtime Context** 块，明确标注为不可信元数据，降低被用户伪造通道信息的风险（设计意图）。

#### 5.6.4 `memory.py` — `MemoryStore`、`Consolidator`、`Dream`

**功能**：

- **MemoryStore**：`memory/MEMORY.md`、`history.jsonl`、游标文件、与 `SOUL.md`/`USER.md` 的 Git 跟踪（`GitStore`）等纯文件层；含从旧 `HISTORY.md` 迁移的逻辑。
- **Consolidator / Dream**：把历史会话**压缩**进记忆或结构化产物（模板见 `templates/agent/dream_phase*.md`），减轻上下文窗口压力；细节见 [docs/memory.md](./docs/memory.md)（中文版：[MEMORY.zh-CN.md](./docs/MEMORY.zh-CN.md)）。

**使用方式**：在 workspace 中维护 `memory/MEMORY.md`；Agent 通过上下文自动读到；高级行为由配置开关控制（见英文 README 与 schema）。

#### 5.6.5 `skills.py` — `SkillsLoader`

**功能**：发现 workspace 与包内 `nanobot/skills/` 下的技能目录，解析 `SKILL.md`（front matter + 正文），区分 **always** 与按需加载；支持 `disabled_skills` 配置。

**实现逻辑**：技能是**提示词层面的模块化**，不是 Python 包动态 import；与 ClawHub 等外部技能源的集成见内置 `skills/clawhub` 等。

#### 5.6.6 `subagent.py` — `SubagentManager`

**功能**：在独立任务中跑另一套缩小版工具集与 Runner，用于耗时或隔离风险的子任务；通过 `SpawnTool` 等与主循环交互。

**实现逻辑**：子 Agent 有自己的 `AgentRunSpec` / Hook / 状态结构（`SubagentStatus`），主循环用消息或工具结果回收产出。

#### 5.6.7 `tools/` — 工具

**功能**：每个工具继承 `Tool`，实现 `name`、`to_schema()`、`execute()`；**ToolRegistry** 负责注册顺序、OpenAI function schema 缓存、**MCP 工具名前缀** `mcp_` 排序等。

**代表模块**：

| 文件 | 作用 |
|------|------|
| `filesystem.py` | 读/写/列目录/编辑文件（受 workspace 与沙箱策略约束）。 |
| `shell.py` | `exec` 执行 shell（安全配置在 `ExecToolConfig`）。 |
| `search.py` | `grep` / `glob`。 |
| `web.py` | `web_search`、`web_fetch`（配合 SSRF 白名单）。 |
| `mcp.py` | 连接 MCP Server，把远端工具包装成本地 `Tool`。 |
| `spawn.py` | 拉起子 Agent。 |
| `message.py` | 通过通道向用户发消息等。 |
| `cron.py` | 与自然语言定时任务协作。 |

**扩展方式**：新建 `Tool` 子类 → 在 `AgentLoop` 构造处 `registry.register(...)`（或走插件钩子，视版本而定）→ 为工具写 `tests/tools/`。

#### 5.6.8 `autocompact.py` — `AutoCompact`

**功能**：在会话**空闲一段时间**后，把较早消息交给 **Consolidator** 做摘要/归档，保留最近合法后缀，降低 token 与延迟。

**实现逻辑**：与 `session_ttl`、Consolidator 协作，避免与正在进行的工具轮次冲突。

#### 5.6.9 `hook.py` — `AgentHook`

**功能**：在 Runner 的关键点插入异步回调（流式 token、工具前后、迭代前后等），供 CLI 渲染、Gateway 进度、遥测等使用，而无需修改 Runner 核心分支。

---

### 5.7 `nanobot/command/` — 斜杠命令

**功能**：`CommandRouter` 维护 **priority / exact / prefix / intercept** 四层分发（见 `router.py` 文档字符串）；**builtin** 实现 `/status`、`/restart` 等。

**实现逻辑**：优先命令可在不加「会话锁」的情况下先处理（如紧急停止）；其余按最长前缀匹配，便于 `/team xxx` 类子命令。

---

### 5.8 `nanobot/cron/` — 定时任务

**功能**：`CronService` 基于 `croniter` 等计算下次运行时间，持久化任务与运行历史；触发时通过回调进入 Agent 或用户自定义逻辑（`on_job`）。

**实现逻辑**：使用 **文件锁**（`FileLock`）避免多进程重复执行；调度粒度与存储格式见 `cron/types.py`。

**使用方式**：用户可通过对话里 Cron 相关技能或工具创建任务；存储目录默认在 `~/.nanobot/cron/`（由配置与 paths 派生）。

---

### 5.9 `nanobot/heartbeat/` — 心跳

**功能**：`HeartbeatService` 按间隔唤醒，**阶段 1** 读 `HEARTBEAT.md` 并用「虚拟工具调用」让模型在结构化输出中选 `skip` / `run`；**阶段 2** 仅在 `run` 时调用 `on_execute` 跑完整 Agent 任务。

**实现逻辑**：避免解析模型自然语言是否包含某 token 的脆弱性，改为 **function calling 决策**。

**使用方式**：在 workspace 维护 `HEARTBEAT.md` 描述待关注事项；在配置中启用心跳并设置间隔（详见英文 README）。

---

### 5.10 `nanobot/api/server.py` — OpenAI 兼容 API

**功能**：提供 `/v1/chat/completions`、`/v1/models` 等，把所有请求映射到**固定会话键**（如 `api:default`），便于用任意 OpenAI 客户端指向本机 nanobot。

**使用方式**：安装 `nanobot-ai[api]` 或确保有 `aiohttp`；由 CLI `nanobot serve`（或 README 中的等价命令）启动；详见 README **OpenAI-Compatible API** 章节。

---

### 5.11 `nanobot/cli/` — 命令行

**功能**：Typer 应用入口在 `commands.py`（`nanobot` 脚本指向 `nanobot.cli.commands:app`）。

**常用命令（与实现关系）**：

| 命令 | 作用 |
|------|------|
| `nanobot onboard` | 生成/合并默认配置、同步 workspace 模板、可选交互向导。 |
| `nanobot agent` | 本地交互终端：prompt_toolkit + Rich，`AgentLoop` 直接驱动。 |
| `nanobot gateway` | 启动多通道 + AgentLoop + 出站分发长驻进程。 |
| `nanobot serve` | 启动 OpenAI 兼容 HTTP 服务（依赖 aiohttp）。 |
| `nanobot channels login/status` | 通道扫码登录与状态查看。 |
| `nanobot status` | 汇总配置与 Provider 健康信息（读 `providers/registry`）。 |

**实现逻辑**：CLI 负责**进程生命周期**与 I/O 体验；核心逻辑在 `agent` / `channels` / `api` 中保持可测试、可复用。

---

### 5.12 `nanobot/templates/` 与 workspace 文件

**功能**：`utils/prompt_templates.py` 使用 **Jinja2** 渲染 `templates/agent/*.md` 等，生成身份、平台策略、Dream 阶段提示、技能区块等。

**workspace 常见文件**（与 `ContextBuilder.BOOTSTRAP_FILES` 等对应）：

- `AGENTS.md` / `SOUL.md` / `USER.md` / `TOOLS.md`：人设、工具使用约定等。
- `memory/MEMORY.md`、`memory/history.jsonl`：长期记忆与时间线。
- `HEARTBEAT.md`：心跳任务描述。
- `sessions/*.jsonl`：各会话消息流。

---

## 6. 典型使用方式小结

1. **安装**：`pip install -e ".[dev]"` 或使用 **uv**（见下文）。  
2. **初始化**：`nanobot onboard`，编辑 `~/.nanobot/config.json` 设置 `providers` 与 `agents.defaults.model`。  
3. **本地试聊**：`nanobot agent`。  
4. **接 IM**：配置 `channels.*` 后 `nanobot gateway`。  
5. **对外 API**：安装 api 额外依赖后 `nanobot serve`（具体端口与认证见 README）。  

使用 **uv** 在本仓库开发时（若已存在 `.python-version`）：

```bash
uv sync --extra dev
uv run nanobot agent
uv run pytest
```

---

## 7. 扩展开发速查

| 目标 | 主要改动位置 |
|------|----------------|
| 新 LLM 厂商 / 网关 | `providers/registry.py` 的 `ProviderSpec` + `providers/*.py` 实现 + `config/schema.py` |
| 新聊天通道 | 继承 `channels/base.py` + 注册 + 文档；参考 [docs/channel-plugin-guide.md](./docs/channel-plugin-guide.md) |
| 新工具 | `agent/tools/` 新类 + 在 `AgentLoop` 中 `register` |
| 调整系统提示结构 | `templates/agent/` 与 `context.py` |
| 记忆行为 | `memory.py` + [docs/memory.md](./docs/memory.md) |

---

## 8. 推荐阅读顺序（源码）

1. `pyproject.toml` → 依赖与入口。  
2. `nanobot/config/schema.py`（浏览字段）+ `loader.py`。  
3. `bus/events.py` + `bus/queue.py`。  
4. `session/manager.py` 中 `get_history` 的边界处理。  
5. `agent/runner.py`（工具循环主路径）→ `agent/loop.py`（编排入口）。  
6. `agent/context.py` → `templates/agent/identity.md`。  
7. `providers/base.py` → 任一具体 Provider。  
8. `channels/base.py` → 任一具体 Channel。  
9. `tests/agent/`、`tests/channels/`、`tests/tools/`。  

---

## 9. 延伸阅读

- [docs/LEARNING_PATH.zh-CN.md](./docs/LEARNING_PATH.zh-CN.md) — **新手学习路线（文档 + 源码顺序）**  
- [README.md](./README.md) — 英文主 README（功能列表与 News）  
- [docs/README.zh-CN.md](./docs/README.zh-CN.md) — **文档索引（中文）**  
- [docs/MODULES.zh-CN.md](./docs/MODULES.zh-CN.md) — **主要模块实现逻辑（中文总览）**  
- [docs/configuration.zh-CN.md](./docs/configuration.zh-CN.md) — 配置教程全文翻译 · [docs/CONFIG.zh-CN.md](./docs/CONFIG.zh-CN.md) — `config.json` 字段速查  
- 快速开始：[docs/quick-start.zh-CN.md](./docs/quick-start.zh-CN.md) · 聊天应用：[docs/chat-apps.zh-CN.md](./docs/chat-apps.zh-CN.md) · 部署：[docs/deployment.zh-CN.md](./docs/deployment.zh-CN.md) · 多实例：[docs/multiple-instances.zh-CN.md](./docs/multiple-instances.zh-CN.md)  
- OpenAI 兼容 API：[docs/openai-api.zh-CN.md](./docs/openai-api.zh-CN.md) · CLI：[docs/cli-reference.zh-CN.md](./docs/cli-reference.zh-CN.md) · 斜杠命令：[docs/chat-commands.zh-CN.md](./docs/chat-commands.zh-CN.md) · 智能体社交网络：[docs/agent-social-network.zh-CN.md](./docs/agent-social-network.zh-CN.md)  
- 记忆：[docs/memory.zh-CN.md](./docs/memory.zh-CN.md) · Python SDK：[docs/python-sdk.zh-CN.md](./docs/python-sdk.zh-CN.md) · WebSocket：[docs/websocket.zh-CN.md](./docs/websocket.zh-CN.md) · My 工具：[docs/my-tool.zh-CN.md](./docs/my-tool.zh-CN.md) · 通道插件：[docs/channel-plugin-guide.zh-CN.md](./docs/channel-plugin-guide.zh-CN.md)  
- [CONTRIBUTING.zh-CN.md](./CONTRIBUTING.zh-CN.md) · [SECURITY.zh-CN.md](./SECURITY.zh-CN.md) · [COMMUNICATION.zh-CN.md](./COMMUNICATION.zh-CN.md)  
- [webui/README.zh-CN.md](./webui/README.zh-CN.md) — WebUI 开发与构建  

架构示意图：`nanobot_arch.png`（仓库根目录）。
