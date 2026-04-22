# 多实例

使用**不同配置文件**与**独立运行时数据**同时运行多个 nanobot。主入口为 `--config`（或 CLI 短选项 `-c`）。若要在 `onboard` 时为某实例初始化或更新其保存的工作区，可额外传入 `--workspace`。

## 快速开始

若希望每个实例从创建起就有**独立工作区**，请在 `onboard` 时同时传入 `--config` 与 `--workspace`。

**初始化各实例：**

```bash
nanobot onboard --config ~/.nanobot-telegram/config.json --workspace ~/.nanobot-telegram/workspace
nanobot onboard --config ~/.nanobot-discord/config.json --workspace ~/.nanobot-discord/workspace
nanobot onboard --config ~/.nanobot-feishu/config.json --workspace ~/.nanobot-feishu/workspace
```

**分别配置：**

编辑 `~/.nanobot-telegram/config.json`、`~/.nanobot-discord/config.json` 等，为各实例设置不同通道。`onboard` 时传入的工作区会写入该实例配置中的默认 `agents.defaults.workspace`。

**启动各实例：**

```bash
# 实例 A — Telegram
nanobot gateway --config ~/.nanobot-telegram/config.json

# 实例 B — Discord
nanobot gateway --config ~/.nanobot-discord/config.json

# 实例 C — 飞书，自定义网关端口
nanobot gateway --config ~/.nanobot-feishu/config.json --port 18792
```

## 路径解析

使用 `--config` 时，nanobot 会从**配置文件所在目录**派生运行时数据目录。工作区默认来自 `agents.defaults.workspace`，除非你用 `--workspace` 覆盖。

在本地针对某一实例打开 CLI：

```bash
nanobot agent -c ~/.nanobot-telegram/config.json -m "Hello from Telegram instance"
nanobot agent -c ~/.nanobot-discord/config.json -m "Hello from Discord instance"

# 可选：单次运行覆盖工作区
nanobot agent -c ~/.nanobot-telegram/config.json -w /tmp/nanobot-telegram-test
```

> `nanobot agent` 会在本地启动 CLI 智能体，使用所选配置/工作区；**不会**挂接到已在运行的 `nanobot gateway` 进程上。

| 组件 | 解析来源 | 示例 |
|-----------|---------------|---------|
| **配置** | `--config` 路径 | `~/.nanobot-A/config.json` |
| **工作区** | `--workspace` 或配置内字段 | `~/.nanobot-A/workspace/` |
| **Cron** | 配置所在目录 | `~/.nanobot-A/cron/` |
| **媒体 / 运行时状态** | 配置所在目录 | `~/.nanobot-A/media/` |

## 工作原理

- `--config` 指定加载哪份 `config.json`
- 默认工作区来自该文件中的 `agents.defaults.workspace`
- 若传入 `--workspace`，则覆盖配置文件中的工作区路径

## 最小化步骤

1. 复制一份基础配置到新目录/新文件名。
2. 为该实例设置不同的 `agents.defaults.workspace`。
3. 使用 `--config` 启动该实例。

示例配置：

```json
{
  "agents": {
    "defaults": {
      "workspace": "~/.nanobot-telegram/workspace",
      "model": "anthropic/claude-sonnet-4-6"
    }
  },
  "channels": {
    "telegram": {
      "enabled": true,
      "token": "YOUR_TELEGRAM_BOT_TOKEN"
    }
  },
  "gateway": {
    "host": "127.0.0.1",
    "port": 18790
  }
}
```

分别启动：

```bash
nanobot gateway --config ~/.nanobot-telegram/config.json
nanobot gateway --config ~/.nanobot-discord/config.json
```

每个网关进程还会在 `gateway.host:gateway.port` 上暴露轻量 HTTP **健康检查**。默认绑定 `127.0.0.1`，仅本机可访问；若将 `gateway.host` 改为对公网或局域网监听，则相应放开。

- `GET /health` 返回 `{"status":"ok"}`
- 其他路径返回 `404`

需要时可单次覆盖工作区：

```bash
nanobot gateway --config ~/.nanobot-telegram/config.json --workspace /tmp/nanobot-telegram-test
```

## 常见用途

- 为 Telegram、Discord、飞书等平台各跑独立机器人
- 测试与生产环境隔离
- 不同团队使用不同模型或厂商
- 多租户：每租户独立配置与运行时目录

## 注意

- 多实例**同时**监听网关时，须使用**不同端口**
- 若需要隔离记忆、会话与技能，请为每实例使用**不同工作区**
- `--workspace` 会覆盖配置文件中写死的工作区路径
- Cron 与媒体等运行时数据均从**配置文件所在目录**派生
