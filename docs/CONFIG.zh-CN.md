# nanobot 配置说明（`config.json`）

默认路径：`~/.nanobot/config.json`。也可用环境变量或 CLI 指定其他路径（多实例场景）。

> [!NOTE]
> 若配置文件早于当前 schema，可在不覆盖已有值的前提下补齐缺省字段：运行 `nanobot onboard`，在询问是否覆盖配置时选 **N**，nanobot 会合并缺失的默认项并保留你当前的设置。

更偏「教程与示例」的逐项说明（厂商折叠块、OAuth、本地模型、联网、MCP、安全、自动压缩等）见英文主文档 [configuration.md](./configuration.md)。

## 在 JSON 中用环境变量填密钥

不必把密钥明文写进 `config.json`，可使用 `${VAR_NAME}`，在进程启动时从环境变量解析，例如：

```json
{
  "channels": {
    "telegram": { "token": "${TELEGRAM_TOKEN}" }
  },
  "providers": {
    "groq": { "apiKey": "${GROQ_API_KEY}" }
  }
}
```

**systemd** 部署时可在 unit 里用 `EnvironmentFile=` 指向仅部署用户可读的环境文件（参见 [configuration.md](./configuration.md) 中的示例）。

## 键名与格式

- 配置文件中的字段在代码里使用 **camelCase**（如 `maxTokens`、`apiKey`），与 Pydantic 的 `alias_generator` 一致；部分键也接受 **snake_case**（如 `model_override` 与 `modelOverride` 等价，见各字段说明）。
- 支持通过环境变量覆盖：前缀 `**NANOBOT_`**，嵌套用 `**__**` 分隔，例如 `NANOBOT__AGENTS__DEFAULTS__MODEL=deepseek-chat`（具体层级以 Pydantic Settings 解析为准）。

---

## 根对象 `Config`

顶层包含五个块：


| 键           | 含义                                      |
| ----------- | --------------------------------------- |
| `agents`    | 智能体默认行为：模型、工作区、Dream 等                  |
| `channels`  | 各聊天通道的公共选项 + 各通道子配置                     |
| `providers` | 各 LLM 厂商的 API Key、Base URL、额外请求头        |
| `api`       | OpenAI 兼容 HTTP 服务（`nanobot serve`）监听与超时 |
| `gateway`   | Gateway 监听地址、端口与心跳子配置                   |
| `tools`     | 联网、Shell、MCP、`my` 工具及安全相关选项             |


---

## `agents` — 智能体

### `agents.defaults`


| 参数                        | 类型/默认                         | 作用                                                                                                                                   |
| ------------------------- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `workspace`               | 字符串，默认 `~/.nanobot/workspace` | Agent 工作区根路径：会话 JSONL、`memory/`、`SOUL.md` 等均相对此目录。支持 `~` 展开。                                                                         |
| `model`                   | 字符串                           | 默认使用的模型 ID（厂商相关：如 OpenRouter 为 `anthropic/claude-...`，DeepSeek 官方为 `deepseek-chat` 等）。                                               |
| `provider`                | 字符串，默认 `auto`                 | 固定使用的厂商注册名（如 `deepseek`、`openrouter`、`anthropic`），或 `auto`：按 `model` 关键字、`model` 前缀、已填 Key 的网关顺序等自动匹配（逻辑见 `Config._match_provider`）。 |
| `maxTokens`               | 整数，默认 `8192`                  | 单次模型生成的最大 completion token 上限（具体是否生效取决于厂商 API）。                                                                                      |
| `contextWindowTokens`     | 整数，默认 `65536`                 | 用于估算上下文窗口大小，参与截断、压缩等策略（非所有 API 都严格对应）。                                                                                               |
| `contextBlockLimit`       | 整数或 `null`                    | 对上下文块数量的额外限制；`null` 表示使用内置默认行为。                                                                                                      |
| `temperature`             | 浮点                            | 采样温度，越高越随机。                                                                                                                          |
| `maxToolIterations`       | 整数，默认 `200`                   | 单次用户轮次内，「模型 → 工具 → 模型」循环的最大次数，防止死循环。                                                                                                 |
| `maxToolResultChars`      | 整数                            | 单个工具结果写入对话前的最大字符数，过大则截断，控制上下文体积。                                                                                                     |
| `providerRetryMode`       | `"standard"` | `"persistent"` | 调用 LLM 失败时的重试策略：`standard` 为常规退避；`persistent` 更持久地重试（适合不稳定网络，详见代码与英文 README）。                                                        |
| `reasoningEffort`         | 字符串或 `null`                   | 推理/思考强度（如部分模型支持的 `low` / `medium` / `high` / `adaptive`）；`null` 表示不特别开启。                                                             |
| `timezone`                | 字符串，默认 `UTC`                  | IANA 时区名（如 `Asia/Shanghai`），用于日志、Cron、Dream 计划等时间相关展示与计算。                                                                            |
| `unifiedSession`          | 布尔                            | 为 `true` 时多通道共享同一会话键（单用户多设备场景）；`false` 时按 `channel:chatId` 分会话。                                                                      |
| `disabledSkills`          | 字符串数组                         | 禁止加载的技能目录名列表（如 `["summarize"]`），不出现在上下文中也不可被调用。                                                                                      |
| `idleCompactAfterMinutes` | 整数，默认 `0`                     | 会话空闲超过该分钟数后触发自动压缩（AutoCompact）；`0` 表示关闭。别名历史上也叫 `sessionTtlMinutes`。                                                                 |
| `dream`                   | 对象，见下表                        | Dream 记忆整理子系统配置。                                                                                                                     |


### `agents.defaults.dream`


| 参数                 | 类型/默认                     | 作用                                                                                  |
| ------------------ | ------------------------- | ----------------------------------------------------------------------------------- |
| `intervalH`        | 整数，默认 `2`，最小 `1`          | Dream 运行周期间隔（小时），与 `timezone` 等一起生成定时计划。                                            |
| `cron`             | 字符串或 `null`（一般不在 JSON 里写） | 遗留兼容：若设置则优先用 **cron 表达式** 覆盖 `intervalH` 的「每 N 小时」逻辑。                               |
| `modelOverride`    | 字符串或 `null`               | Dream 专用模型；不填则沿用主 `model` / 当前匹配厂商。可写 `model`、`modelOverride`、`model_override` 等别名。 |
| `maxBatchSize`     | 整数，默认 `20`                | 每次 Dream 从 `history.jsonl` 最多取多少条记录处理。                                              |
| `maxIterations`    | 整数，默认 `15`                | Dream 第二阶段（工具调用阶段）单轮最大迭代次数。                                                         |
| `annotateLineAges` | 布尔，默认 `true`              | 是否在 Phase 1 提示里对 `MEMORY.md` 行做 git-blame 式年龄标注；若某模型对后缀敏感可改为 `false`。               |


更完整的记忆与 Dream 行为说明见 [memory.md](./memory.md)（中文版：[MEMORY.zh-CN.md](./MEMORY.zh-CN.md)）。

---

## `channels` — 聊天通道

### 全局（写在 `channels` 下、与各通道平级）


| 参数                      | 默认           | 作用                                         |
| ----------------------- | ------------ | ------------------------------------------ |
| `sendProgress`          | `true`       | 是否向通道流式推送 Agent 生成中的文本进度。                  |
| `sendToolHints`         | `false`      | 是否流式推送「即将执行某工具」类提示（如 `read_file("…")`）。    |
| `sendMaxRetries`        | `3`（范围 0～10） | 出站消息发送失败时的最大重试次数（含首次尝试）。                   |
| `transcriptionProvider` | `"groq"`     | 语音转文字后端：`groq`（默认，免费档）或 `openai`；API Key 从对应厂商配置自动解析。 |
| `transcriptionLanguage` | `null`       | 可选的 ISO-639-1 语言提示（如 `"en"`、`"ja"`），用于提高转写准确度。 |


### 各通道子块（如 `telegram`、`feishu`、`discord`…）

`channels` 在 Schema 中对「各 IM 名称」采用 **额外字段允许**（`extra="allow"`），因此你会看到大量 `telegram`、`email` 等子对象。每个子对象字段由对应通道实现解析（token、`allowFrom`、代理、流式开关等）。

**本文不逐项抄英文 README**：各通道必填项、鉴权、群组策略等以根目录 [README.md](../README.md) 的 **Chat Apps** 各折叠说明为准；与代码字段名一致时一般为 **camelCase**（如 `allowFrom`、`groupPolicy`）。

---

## `providers` — 大模型厂商

每个厂商一块，结构均为 `**ProviderConfig`**：


| 字段             | 作用                                                                                               |
| -------------- | ------------------------------------------------------------------------------------------------ |
| `apiKey`       | 该厂商 API 密钥；多数厂商也支持用环境变量（见 `providers/registry.py` 里 `env_key`）。                                  |
| `apiBase`      | 自定义 API 根 URL；不填则使用 nanobot 内置默认值（如 DeepSeek 为 `https://api.deepseek.com`）。自架 vLLM/Ollama 等通常必填。 |
| `extraHeaders` | 附加 HTTP 头（字典），例如某些聚合网关要求 `APP-Code` 等。                                                           |


### 注册名一览（`providers` 下的键名）

与 `agents.defaults.provider` 或自动匹配时使用的内部名称对应（节选常见项）：


| 键名                                                                        | 说明                           |
| ------------------------------------------------------------------------- | ---------------------------- |
| `custom`                                                                  | 任意 OpenAI 兼容端点               |
| `azureOpenai`                                                             | Azure OpenAI（`model` 一般为部署名） |
| `anthropic`                                                               | Anthropic 官方                 |
| `openai`                                                                  | OpenAI 官方                    |
| `openrouter`                                                              | OpenRouter 网关                |
| `deepseek`                                                                | DeepSeek 官方 OpenAI 兼容接口      |
| `groq`                                                                    | Groq                         |
| `zhipu`                                                                   | 智谱                           |
| `dashscope`                                                               | 通义 DashScope                 |
| `vllm` / `ollama` / `lmStudio` / `ovms`                                   | 本地或自建推理                      |
| `gemini`                                                                  | Google Gemini OpenAI 兼容端点    |
| `moonshot` / `minimax` / `minimaxAnthropic`                               | Kimi / MiniMax 等             |
| `mistral` / `stepfun` / `xiaomiMimo`                                      | 对应厂商                         |
| `aihubmix` / `siliconflow`                                                | AiHubMix、硅基流动                |
| `volcengine` / `volcengineCodingPlan` / `byteplus` / `byteplusCodingPlan` | 火山 / BytePlus 等              |
| `qianfan`                                                                 | 百度千帆                         |


说明：`openai_codex`、`github_copilot` 等为 OAuth 类，序列化行为与常规块略有不同，以 README 为准。

---

## `api` — OpenAI 兼容 HTTP 服务

在已安装 `aiohttp`（如 `pip install "nanobot-ai[api]"`）时使用 `nanobot serve`。


| 参数        | 默认          | 作用                  |
| --------- | ----------- | ------------------- |
| `host`    | `127.0.0.1` | 监听地址；默认仅本机，降低误暴露风险。 |
| `port`    | `8900`      | 监听端口。               |
| `timeout` | `120.0`     | 单次请求超时（秒）。          |


---

## `gateway` — 多通道网关


| 参数          | 默认          | 作用                                                                                                                    |
| ----------- | ----------- | --------------------------------------------------------------------------------------------------------------------- |
| `host`      | `127.0.0.1` | Gateway HTTP/健康检查等绑定地址。                                                                                               |
| `port`      | `18790`     | Gateway 端口。                                                                                                           |
| `heartbeat` | 对象，见下       | 控制 **Gateway 模式**下周期性 **HeartbeatService**（读 `HEARTBEAT.md`、两阶段唤醒 Agent）是否启用及间隔；与 workspace 根目录的 `HEARTBEAT.md` 配合使用。 |


### `gateway.heartbeat`


| 参数                   | 默认            | 作用                                                                                        |
| -------------------- | ------------- | ----------------------------------------------------------------------------------------- |
| `enabled`            | `true`        | 是否启用上述心跳服务。                                                                               |
| `intervalS`          | `1800`（30 分钟） | 两次心跳检查之间的间隔（秒）。                                                                           |
| `keepRecentMessages` | `8`           | 每次心跳任务跑完后，对专用会话键 `heartbeat` 的历史调用 `retain_recent_legal_suffix`，只保留最近 N 条合法消息，避免心跳会话无限增长。 |


---

## `tools` — 工具与安全

### `tools.web`


| 参数                  | 作用                                                            |
| ------------------- | ------------------------------------------------------------- |
| `enable`            | 是否启用联网工具（`web_search` / `web_fetch` 等）。                       |
| `proxy`             | HTTP/SOCKS5 代理 URL，供联网请求使用。                                   |
| `search.provider`   | 搜索后端：`duckduckgo`（默认）、`brave`、`tavily`、`jina`、`kagi`、`searxng` 等（与 [configuration.md](./configuration.md) 中表格一致）。 |
| `search.apiKey`     | 需要 Key 的搜索后端（如 Brave、Tavily、Kagi）时使用。                         |
| `search.baseUrl`    | 如 SearXNG 实例根 URL。                                            |
| `search.maxResults` | 返回条数上限。                                                       |
| `search.timeout`    | 搜索超时（秒）。                                                      |


### `tools.exec`


| 参数               | 作用                                               |
| ---------------- | ------------------------------------------------ |
| `enable`         | 是否注册 Shell 执行工具 `exec`。                          |
| `timeout`        | 子进程最长运行时间（秒）。                                    |
| `pathAppend`     | 附加到 `PATH` 的路径片段，便于找到自定义二进制。                     |
| `sandbox`        | 沙箱后端：空字符串表示无额外沙箱；`bwrap` 表示使用 bubblewrap（若环境支持）。 |
| `allowedEnvKeys` | 允许传入子进程的环境变量名白名单（如 `["GOPATH","JAVA_HOME"]`）。    |


### `tools.my`


| 参数         | 作用                                          |
| ---------- | ------------------------------------------- |
| `enable`   | 是否注册自检类工具 `my`（查看 Agent 运行时状态等）。            |
| `allowSet` | 为 `true` 时允许 `my` 修改循环状态；默认 `false` 为只读更安全。 |


### `tools` 根级其它字段


| 参数                    | 作用                                                                                                                                                                |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `restrictToWorkspace` | 为 `true` 时限制文件类工具仅能访问 `workspace` 目录内，降低误删系统文件风险。                                                                                                                 |
| `mcpServers`          | MCP 服务器字典：键为逻辑名，值为 `type`（`stdio` / `sse` / `streamableHttp`）、`command`/`args`/`env`（stdio）或 `url`/`headers`（HTTP）、`toolTimeout`、`enabledTools`（`["*"]` 表示全部注册）等。 |
| `ssrfWhitelist`       | **SSRF 豁免** CIDR 列表（如内网 Tailscale `100.64.0.0/10`），使 `web_fetch` 等可对白名单内地址请求；配置加载后会写入网络安全模块。                                                                      |


---

## 修改配置后

- 多数参数在 **重启** `nanobot agent` / `nanobot gateway` / `nanobot serve` 后生效。  
- 若 JSON 语法错误或校验失败，加载器可能回退默认配置并打日志，请留意启动日志。

---

## 参考源码

- 字段定义与默认值：`nanobot/config/schema.py`  
- 厂商匹配与默认 Base URL：`nanobot/providers/registry.py`  
- 读写与迁移：`nanobot/config/loader.py`

