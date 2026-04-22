# nanobot WebUI

面向 nanobot **网关**的浏览器前端。技术栈为 Vite + React 18 + TypeScript + Tailwind 3 + shadcn/ui；经 **WebSocket 多路复用协议** 与网关通信，并在同一端口上的内嵌 REST 读取会话元数据。

项目概览、安装与文档地图见根目录 [`README.md`](../README.md)（中文学习向见 [`README.zh-CN.md`](../README.zh-CN.md)）。

英文原文：[README.md](./README.md)

## 当前状态

> [!NOTE]
> 独立的 WebUI **开发流**目前需要 **源码 clone** 环境。
>
> GitHub 仓库中的 WebUI 变更可能比下一次**打包发行**更早落地，因此源码安装与 PyPI 版本未必同步。

## 目录结构

```text
webui/                 本目录源码树
nanobot/web/dist/    由网关提供静态资源的构建产物
```

## 从源码开发

### 1. 源码安装 nanobot

在仓库根目录：

```bash
pip install -e .
```

### 2. 启用 WebSocket 通道

在 `~/.nanobot/config.json`：

```json
{ "channels": { "websocket": { "enabled": true } } }
```

### 3. 启动网关

在一个终端：

```bash
nanobot gateway
```

### 4. 启动 WebUI 开发服务器

在另一个终端：

```bash
cd webui
bun install            # 也可用 npm install
bun run dev
```

浏览器打开 `http://127.0.0.1:5173`。

默认开发服务器将 `/api`、`/webui`、`/auth` 与 WebSocket **代理**到 `http://127.0.0.1:8765`。

若网关监听非默认端口，可指定：

```bash
NANOBOT_API_URL=http://127.0.0.1:9000 bun run dev
```

## 为打包运行时构建

```bash
cd webui
bun run build
```

产物写入 `../nanobot/web/dist`，由 `nanobot gateway` 提供，并打入 Python wheel。

发版前请先执行构建，使发布的 wheel 包含当前 WebUI 静态资源。

## 测试

```bash
cd webui
bun run test
```

## 致谢

- [`agent-chat-ui`](https://github.com/langchain-ai/agent-chat-ui) — 聊天界面与交互灵感的来源。
