# nanobot 新手学习路线

面向**第一次接触本仓库**的读者：先读什么文档、再读什么代码、如何循序渐进。你可按阶段推进，也可按兴趣跳读；标「必读」的建议至少过一遍。

---

## 你将获得什么

走完本路线后，你应能：

1. **跑起来**：本地安装、`onboard`、改 `config.json`、用 `nanobot agent` 对话。  
2. **说清架构**：消息从通道（或 CLI）进入，经总线、`AgentLoop`、会话、上下文、模型与工具，再回到用户。  
3. **自己改一处**：例如改一条内置命令、加一个配置项、或顺着测试读通一条工具路径。

---

## 前置知识（建议）

| 领域 | 建议水平 |
|------|----------|
| Python | 熟悉 3.11+、`async`/`await`、类型标注 |
| HTTP / JSON | 能读懂 REST 与常见请求体 |
| LLM 应用 | 了解「system / user / assistant」消息与 function calling 概念即可 |

不必先精通各 IM 协议；需要接通道时再查 [`chat-apps.zh-CN.md`](./chat-apps.zh-CN.md)。

---

## 阶段 0：30～60 分钟 — 建立全局印象（文档为主）

**目标**：知道项目是干什么的、怎么装、配置长什么样。

| 顺序 | 文档 | 做什么 |
|:----:|------|--------|
| 1 必读 | 根目录 [`README.md`](../README.md) 或中文学习向 [`README.zh-CN.md`](../README.zh-CN.md) 前 **§0 + §1** | 功能边界、安装、快速开始、文档地图 |
| 2 必读 | [`quick-start.zh-CN.md`](./quick-start.zh-CN.md) | 安装方式、升级、`onboard`、最小配置 JSON |
| 3 推荐 | [`docs/README.zh-CN.md`](./README.zh-CN.md) | 全文档索引，知道「以后去哪查」 |
| 4 可选 | [官网 nanobot.wiki](https://nanobot.wiki/docs/latest/getting-started/nanobot-overview) | 与发行版对齐的稳定说明 |

**动手（可选但强烈建议）**：

```bash
pip install -e ".[dev]"   # 或按 quick-start 用 PyPI / uv
nanobot onboard
# 编辑 ~/.nanobot/config.json 后
nanobot agent
```

此阶段**不必**读 `nanobot/` 源码。

---

## 阶段 1：半天～1 天 — 配置、CLI 与运行形态

**目标**：能独立改配置、理解「网关 vs 纯 CLI vs API」。

| 顺序 | 文档 | 做什么 |
|:----:|------|--------|
| 1 必读 | [`CONFIG.zh-CN.md`](./CONFIG.zh-CN.md) | `config.json` 顶层块与各字段含义（速查表） |
| 2 必读 | [`configuration.zh-CN.md`](./configuration.zh-CN.md)（可分段） | 厂商、联网、MCP、安全、自动压缩等**带示例**的说明 |
| 3 必读 | [`cli-reference.zh-CN.md`](./cli-reference.zh-CN.md) | `agent` / `gateway` / `serve` / `channels` 等 |
| 4 推荐 | [`chat-commands.zh-CN.md`](./chat-commands.zh-CN.md) | 斜杠命令与 `HEARTBEAT.md` 周期任务 |
| 5 按需 | [`multiple-instances.zh-CN.md`](./multiple-instances.zh-CN.md)、[`deployment.zh-CN.md`](./deployment.zh-CN.md) | 多实例、Docker、systemd |

**代码（轻量入口）**：

| 文件 | 为什么读 |
|------|----------|
| [`pyproject.toml`](../pyproject.toml) | 包名、依赖、`nanobot` 命令入口（`[project.scripts]`） |
| [`nanobot/cli/commands.py`](../nanobot/cli/commands.py) | Typer 子命令注册，从这里跳到 `agent` / `gateway` / `serve` |
| [`nanobot/config/schema.py`](../nanobot/config/schema.py) | 浏览 `Config` 结构（不必一次读完） |
| [`nanobot/config/loader.py`](../nanobot/config/loader.py) | `load_config()`、迁移、与 SSRF 白名单的衔接 |

---

## 阶段 2：2～4 天 — 核心链路（文档 + 源码）

**目标**：能在纸上画出「一条用户消息」到「一条回复」经过的模块。

**必读文档**：

| 文档 | 作用 |
|------|------|
| [`MODULES.zh-CN.md`](./MODULES.zh-CN.md) | 模块职责 + Mermaid 总览图 + 各子目录一句话 |
| [`memory.zh-CN.md`](./memory.zh-CN.md) 或 [`MEMORY.zh-CN.md`](./MEMORY.zh-CN.md) | 记忆分层、Consolidator、Dream、文件布局 |

**建议源码阅读顺序**（自上而下，与一次对话路径一致）：

| 步骤 | 路径 | 关注什么 |
|:----:|------|----------|
| 1 | [`nanobot/bus/events.py`](../nanobot/bus/events.py) | `InboundMessage` / `OutboundMessage` 字段 |
| 2 | [`nanobot/bus/queue.py`](../nanobot/bus/queue.py) | `MessageBus` 四个方法 |
| 3 | [`nanobot/session/manager.py`](../nanobot/session/manager.py) | `session_key`、JSONL、`get_history` 与合法后缀 |
| 4 | [`nanobot/agent/runner.py`](../nanobot/agent/runner.py) | 多轮工具循环、`LLMResponse`、何时停 |
| 5 | [`nanobot/agent/loop.py`](../nanobot/agent/loop.py) | 编排：入站、命令、上下文、Runner、出站（文件较长，可先读类与 `run` 主协程） |
| 6 | [`nanobot/agent/context.py`](../nanobot/agent/context.py)（节选） | system 与用户消息的拼装、workspace 文件注入 |
| 7 | [`nanobot/providers/base.py`](../nanobot/providers/base.py) | `LLMProvider` 契约与 `should_execute_tools` |

**边读边验证**：

```bash
uv run pytest tests/agent/ -q --tb=no    # 或 pytest tests/agent/
```

遇到具体工具（如 `read_file`）再下钻 [`nanobot/agent/tools/`](../nanobot/agent/tools/) 中对应文件。

---

## 阶段 3：按兴趣分叉 — 深入一条「竖线」

任选 **1～2 条** 深挖即可，不必全读。

### A. 聊天通道与 Gateway

| 文档 | 代码 |
|------|------|
| [`chat-apps.zh-CN.md`](./chat-apps.zh-CN.md) | [`nanobot/channels/base.py`](../nanobot/channels/base.py) → 任一如 `telegram.py` |
| [`websocket.zh-CN.md`](./websocket.zh-CN.md) 或 [`WEBSOCKET.zh-CN.md`](./WEBSOCKET.zh-CN.md) | [`nanobot/channels/websocket.py`](../nanobot/channels/websocket.py)（若存在） |
| [`channel-plugin-guide.zh-CN.md`](./channel-plugin-guide.zh-CN.md) | `channels` 注册与 entry points |

### B. 模型与厂商

| 文档 | 代码 |
|------|------|
| [`configuration.zh-CN.md`](./configuration.zh-CN.md) 中 Providers | [`nanobot/providers/registry.py`](../nanobot/providers/registry.py) |
| 同上 | 任一具体实现，如 [`openai_compat_provider.py`](../nanobot/providers/) 下文件 |

### C. 记忆与 Dream

| 文档 | 代码 |
|------|------|
| [`MEMORY.zh-CN.md`](./MEMORY.zh-CN.md) | [`nanobot/agent/memory.py`](../nanobot/agent/memory.py)（或包内记忆相关模块，以仓库为准） |
| 同上 | `templates/agent/dream_phase*.md` |

### D. HTTP API / Python SDK

| 文档 | 代码 |
|------|------|
| [`openai-api.zh-CN.md`](./openai-api.zh-CN.md) | [`nanobot/api/`](../nanobot/api/) |
| [`PYTHON_SDK.zh-CN.md`](./PYTHON_SDK.zh-CN.md) | 包根 `nanobot/__init__.py` 与 SDK 暴露的 `Nanobot` 类定义处 |

### E. WebUI（前端）

| 文档 | 代码 |
|------|------|
| [`webui/README.zh-CN.md`](../webui/README.zh-CN.md) | `webui/` 下 Vite + React 工程 |

---

## 阶段 4：贡献与质量（持续）

| 文档 | 代码 |
|------|------|
| [`CONTRIBUTING.zh-CN.md`](../CONTRIBUTING.zh-CN.md) | `tests/` 中与你的改动相邻的用例 |
| [`SECURITY.zh-CN.md`](../SECURITY.zh-CN.md) | 涉及凭据、沙箱、通道鉴权时必读 |

常用命令：

```bash
ruff check nanobot/ && ruff format nanobot/
pytest
```

---

## 一页速查：文档 ↔ 代码

| 你想搞懂… | 优先文档 | 优先代码 |
|-----------|-----------|-----------|
| 整体数据流 | [`MODULES.zh-CN.md`](./MODULES.zh-CN.md) | `bus/` → `session/` → `agent/runner.py` → `agent/loop.py` |
| 配置项 | [`CONFIG.zh-CN.md`](./CONFIG.zh-CN.md) + [`configuration.zh-CN.md`](./configuration.zh-CN.md) | `config/schema.py`、`config/loader.py` |
| 接 IM | [`chat-apps.zh-CN.md`](./chat-apps.zh-CN.md) | `channels/` |
| 换模型 / 新厂商 | configuration 中 Providers | `providers/registry.py` |
| 记忆 / Dream | [`MEMORY.zh-CN.md`](./MEMORY.zh-CN.md) | `agent/memory.py`、`templates/agent/` |
| 本地 OpenAI 客户端对接 | [`openai-api.zh-CN.md`](./openai-api.zh-CN.md) | `api/` |
| 在业务代码里调 Agent | [`PYTHON_SDK.zh-CN.md`](./PYTHON_SDK.zh-CN.md) | SDK 入口 + `agent/hook.py` |

---

## 读完本路线之后

- 想**系统性啃源码**：继续按根目录 [`README.zh-CN.md`](../README.zh-CN.md) **§8 推荐阅读顺序**。  
- 想**对照英文更新**：各 `*.zh-CN.md` 文首或索引中一般会指向对应 `*.md`。

---

**文档维护**：本路线随仓库演进可能调整；若你发现某路径已重命名，欢迎按 [`CONTRIBUTING.zh-CN.md`](../CONTRIBUTING.zh-CN.md) 提交修正。
