# nanobot 文档

最新文档请访问 [nanobot.wiki](https://nanobot.wiki/docs/latest/getting-started/nanobot-overview)。

本目录中的页面跟随当前仓库，可能比官网稳定版更新更快。

**新手学习路线（读哪些文档、按什么顺序读源码）：** [LEARNING_PATH.zh-CN.md](./LEARNING_PATH.zh-CN.md)

英文文档索引：[README.md](./README.md)

## 核心文档

从这里开始：安装、日常使用与部署。

| 主题 | 仓库文档 | 内容概要 |
|---|---|---|
| 安装与快速开始 | [`quick-start.md`](./quick-start.md) · [中文版](./quick-start.zh-CN.md) | 安装、`onboard`、首次运行 |
| 聊天应用 | [`chat-apps.md`](./chat-apps.md) · [中文版](./chat-apps.zh-CN.md) | 接入 Telegram、Discord、微信、飞书等 |
| 智能体社交网络 | [`agent-social-network.md`](./agent-social-network.md) · [中文版](./agent-social-network.zh-CN.md) | 从 nanobot 加入外部智能体社区 |
| 配置 | [`configuration.md`](./configuration.md) · [全文中文版](./configuration.zh-CN.md) | 厂商、工具、通道、MCP 与运行时 |
| 字段速查（中文） | [`CONFIG.zh-CN.md`](./CONFIG.zh-CN.md) | `config.json` 结构化说明（与上文互补） |
| 多实例 | [`multiple-instances.md`](./multiple-instances.md) · [中文版](./multiple-instances.zh-CN.md) | 多份配置与工作区隔离运行 |
| CLI 参考 | [`cli-reference.md`](./cli-reference.md) · [中文版](./cli-reference.zh-CN.md) | 常用命令入口 |
| 聊天内命令 | [`chat-commands.md`](./chat-commands.md) · [中文版](./chat-commands.zh-CN.md) | 斜杠命令与周期性任务 |
| OpenAI 兼容 API | [`openai-api.md`](./openai-api.md) · [中文版](./openai-api.zh-CN.md) | 本地 API、请求格式与文件上传 |
| 部署 | [`deployment.md`](./deployment.md) · [中文版](./deployment.zh-CN.md) | Docker 与 Linux 服务 |

## 进阶文档

需要定制、集成或扩展时查阅。

| 主题 | 仓库文档 | 内容概要 |
|---|---|---|
| 记忆 | [`memory.md`](./memory.md) · [memory.zh-CN.md](./memory.zh-CN.md) · [MEMORY.zh-CN.md](./MEMORY.zh-CN.md) | 存储、压缩与恢复 |
| Python SDK | [`python-sdk.md`](./python-sdk.md) · [python-sdk.zh-CN.md](./python-sdk.zh-CN.md) · [PYTHON_SDK.zh-CN.md](./PYTHON_SDK.zh-CN.md) | 在 Python 中编程调用 |
| 通道插件 | [`channel-plugin-guide.md`](./channel-plugin-guide.md) · [channel-plugin-guide.zh-CN.md](./channel-plugin-guide.zh-CN.md) · [CHANNEL_PLUGIN_GUIDE.zh-CN.md](./CHANNEL_PLUGIN_GUIDE.zh-CN.md) | 自定义聊天通道 |
| WebSocket 通道 | [`websocket.md`](./websocket.md) · [websocket.zh-CN.md](./websocket.zh-CN.md) · [WEBSOCKET.zh-CN.md](./WEBSOCKET.zh-CN.md) | 实时协议与配置 |
| My 工具 | [`my-tool.md`](./my-tool.md) · [my-tool.zh-CN.md](./my-tool.zh-CN.md) · [MY_TOOL.zh-CN.md](./MY_TOOL.zh-CN.md) | 运行时自检与调参 |

## 实现与架构（中文）

| 文档 | 说明 |
|---|---|
| [`LEARNING_PATH.zh-CN.md`](./LEARNING_PATH.zh-CN.md) | **新手学习路线**：阶段划分、文档与代码顺序 |
| [`MODULES.zh-CN.md`](./MODULES.zh-CN.md) | 主要模块职责与实现逻辑总览 |

## 与英文文件名对齐的入口（`.zh-CN.md`）

以下文件与左侧英文同名文档一一对应；其中记忆 / SDK 等另有大写文件名的详细中文版，入口页会跳转到完整译文。

| 英文 | 中文 |
|---|---|
| [`quick-start.md`](./quick-start.md) | [`quick-start.zh-CN.md`](./quick-start.zh-CN.md) |
| [`chat-apps.md`](./chat-apps.md) | [`chat-apps.zh-CN.md`](./chat-apps.zh-CN.md) |
| [`configuration.md`](./configuration.md) | [`configuration.zh-CN.md`](./configuration.zh-CN.md) |
| [`memory.md`](./memory.md) | [`memory.zh-CN.md`](./memory.zh-CN.md) |
| [`python-sdk.md`](./python-sdk.md) | [`python-sdk.zh-CN.md`](./python-sdk.zh-CN.md) |
| [`websocket.md`](./websocket.md) | [`websocket.zh-CN.md`](./websocket.zh-CN.md) |
| [`my-tool.md`](./my-tool.md) | [`my-tool.zh-CN.md`](./my-tool.zh-CN.md) |
| [`channel-plugin-guide.md`](./channel-plugin-guide.md) | [`channel-plugin-guide.zh-CN.md`](./channel-plugin-guide.zh-CN.md) |
| [`openai-api.md`](./openai-api.md) | [`openai-api.zh-CN.md`](./openai-api.zh-CN.md) |
| [`deployment.md`](./deployment.md) | [`deployment.zh-CN.md`](./deployment.zh-CN.md) |
| [`multiple-instances.md`](./multiple-instances.md) | [`multiple-instances.zh-CN.md`](./multiple-instances.zh-CN.md) |
| [`cli-reference.md`](./cli-reference.md) | [`cli-reference.zh-CN.md`](./cli-reference.zh-CN.md) |
| [`chat-commands.md`](./chat-commands.md) | [`chat-commands.zh-CN.md`](./chat-commands.zh-CN.md) |
| [`agent-social-network.md`](./agent-social-network.md) | [`agent-social-network.zh-CN.md`](./agent-social-network.zh-CN.md) |
