# CLI 参考

| 命令 | 说明 |
|---------|-------------|
| `nanobot onboard` | 在 `~/.nanobot/` 初始化配置与工作区 |
| `nanobot onboard --wizard` | 启动交互式安装向导 |
| `nanobot onboard -c <config> -w <workspace>` | 为指定实例初始化或刷新配置与工作区 |
| `nanobot agent -m "..."` | 非交互方式发一条消息给智能体 |
| `nanobot agent -w <workspace>` | 使用指定工作区对话 |
| `nanobot agent -w <workspace> -c <config>` | 指定工作区与配置文件对话 |
| `nanobot agent` | 交互式终端对话 |
| `nanobot agent --no-markdown` | 以纯文本显示回复 |
| `nanobot agent --logs` | 对话同时打印运行时日志 |
| `nanobot serve` | 启动 OpenAI 兼容 HTTP API |
| `nanobot gateway` | 启动网关（多通道 + Agent） |
| `nanobot status` | 查看运行与配置状态 |
| `nanobot provider login openai-codex` | 为支持的厂商做 OAuth 登录 |
| `nanobot channels login <channel>` | 交互式完成某通道鉴权（如扫码） |
| `nanobot channels status` | 查看各通道状态 |

交互模式退出：`exit`、`quit`、`/exit`、`/quit`、`:q` 或 `Ctrl+D`。
