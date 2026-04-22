# 聊天内命令

以下命令在**聊天通道**与**交互式 `nanobot agent` 会话**中可用：

| 命令 | 说明 |
|---------|-------------|
| `/new` | 停止当前任务并开始新对话 |
| `/stop` | 停止当前任务 |
| `/restart` | 重启机器人进程 |
| `/status` | 显示机器人状态 |
| `/dream` | 立即执行一次 Dream 记忆整理 |
| `/dream-log` | 查看最近一次 Dream 对记忆的修改 |
| `/dream-log <sha>` | 查看指定一次 Dream 变更 |
| `/dream-restore` | 列出最近可恢复的记忆版本 |
| `/dream-restore <sha>` | 恢复到某次变更之前的状态 |
| `/help` | 显示可用聊天命令 |

## 周期性任务

网关约每 **30 分钟**唤醒一次，读取工作区中的 `HEARTBEAT.md`（默认 `~/.nanobot/workspace/HEARTBEAT.md`）。若文件中有待办，智能体会执行并通过**你最近活跃过的聊天通道**回传结果。

**设置：** 编辑 `~/.nanobot/workspace/HEARTBEAT.md`（`nanobot onboard` 会自动创建）：

```markdown
## Periodic Tasks

- [ ] Check weather forecast and send a summary
- [ ] Scan inbox for urgent emails
```

也可让智能体自行维护该文件 —— 例如让它「添加一条周期性任务」，它会更新 `HEARTBEAT.md`。

> **说明：** 需要 **`nanobot gateway` 在运行**，且你至少已与机器人对话过一次，以便系统知道向哪个通道投递结果。
