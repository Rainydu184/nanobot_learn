# 配置

字段级速查亦可配合 [CONFIG.zh-CN.md](./CONFIG.zh-CN.md)。

配置文件：`~/.nanobot/config.json`

> [!NOTE]
> 若配置文件早于当前 schema，可在不覆盖已有值的前提下刷新：运行 `nanobot onboard`，在询问是否覆盖配置时回答 `N`。nanobot 会合并缺失的默认字段并保留你当前的设置。


## 密钥的环境变量

不必把密钥直接写在 `config.json` 里，可使用 `${VAR_NAME}`，在启动时从环境变量解析：

```json
{
  "channels": {
    "telegram": { "token": "${TELEGRAM_TOKEN}" },
    "email": {
      "imapPassword": "${IMAP_PASSWORD}",
      "smtpPassword": "${SMTP_PASSWORD}"
    }
  },
  "providers": {
    "groq": { "apiKey": "${GROQ_API_KEY}" }
  }
}
```

**systemd** 部署时，可在 service unit 中用 `EnvironmentFile=`，从仅部署用户可读的文件加载变量：

```ini
# /etc/systemd/system/nanobot.service（节选）
[Service]
EnvironmentFile=/home/youruser/nanobot_secrets.env
User=nanobot
ExecStart=...
```

```bash
# /home/youruser/nanobot_secrets.env（权限 600，属主 youruser）
TELEGRAM_TOKEN=your-token-here
IMAP_PASSWORD=your-password-here
```

## 服务商（Providers）

> [!TIP]
> - **语音转写**：语音消息（Telegram、WhatsApp）会使用 Whisper 自动转写。默认使用 Groq（免费额度）。若改用 OpenAI Whisper，在 `channels` 下设 `"transcriptionProvider": "openai"`，并可选用 `"transcriptionLanguage": "en"`（或其它 ISO-639-1 代码）以提高准确度。API 密钥从对应服务商配置中自动选取。
> - **MiniMax 编程套餐**：nanobot 社区专享优惠链接：[海外](https://platform.minimax.io/subscribe/coding-plan?code=9txpdXw04g&source=link) · [中国大陆](https://platform.minimaxi.com/subscribe/token-plan?code=GILTJpMTqZ&source=link)
> - **MiniMax（中国大陆）**：若 API 密钥来自 MiniMax 中国大陆平台（minimaxi.com），请在 minimax 服务商配置中设置 `"apiBase": "https://api.minimaxi.com/v1"`。
> - **MiniMax 思考模式**：若需要 `reasoningEffort` / 思考模式，请使用 `providers.minimaxAnthropic`。MiniMax 通过 Anthropic 兼容端点暴露该能力，因此 nanobot 将其作为独立服务商，而非在通用 OpenAI 兼容的 `minimax` 端点上猜测 MiniMax 专有思考参数。使用相同的 `MINIMAX_API_KEY`。默认 Anthropic 兼容基址：`https://api.minimax.io/anthropic`；中国大陆使用 `https://api.minimaxi.com/anthropic`。
> - **火山引擎 / BytePlus 编程套餐**：请使用专用服务商 `volcengineCodingPlan` 或 `byteplusCodingPlan`，而非按量付费的 `volcengine` / `byteplus`。
> - **智谱编程套餐**：若使用智谱编程套餐，请在 zhipu 服务商配置中设置 `"apiBase": "https://open.bigmodel.cn/api/coding/paas/v4"`。
> - **阿里云百炼**：若使用阿里云百炼的 OpenAI 兼容端点，请在 dashscope 服务商配置中设置 `"apiBase": "https://dashscope.aliyuncs.com/compatible-mode/v1"`。
> - **阶跃星辰 Step Fun（中国大陆）**：若 API 密钥来自阶跃星辰中国大陆平台（stepfun.com），请在 stepfun 服务商配置中设置 `"apiBase": "https://api.stepfun.com/v1"`。

| 服务商 | 用途 | 获取 API 密钥 |
|----------|---------|-------------|
| `custom` | 任意 OpenAI 兼容端点 | — |
| `openrouter` | LLM（推荐，可访问各类模型） | [openrouter.ai](https://openrouter.ai) |
| `volcengine` | LLM（火山引擎，按量付费） | [Coding Plan](https://www.volcengine.com/activity/codingplan?utm_campaign=nanobot&utm_content=nanobot&utm_medium=devrel&utm_source=OWO&utm_term=nanobot) · [volcengine.com](https://www.volcengine.com) |
| `byteplus` | LLM（火山引擎国际版，按量付费） | [Coding Plan](https://www.byteplus.com/en/activity/codingplan?utm_campaign=nanobot&utm_content=nanobot&utm_medium=devrel&utm_source=OWO&utm_term=nanobot) · [byteplus.com](https://www.byteplus.com) |
| `anthropic` | LLM（直连 Claude） | [console.anthropic.com](https://console.anthropic.com) |
| `azure_openai` | LLM（Azure OpenAI） | [portal.azure.com](https://portal.azure.com) |
| `openai` | LLM + 语音转写（Whisper） | [platform.openai.com](https://platform.openai.com) |
| `deepseek` | LLM（直连 DeepSeek） | [platform.deepseek.com](https://platform.deepseek.com) |
| `groq` | LLM + 语音转写（Whisper，默认） | [console.groq.com](https://console.groq.com) |
| `minimax` | LLM（直连 MiniMax） | [platform.minimaxi.com](https://platform.minimaxi.com) |
| `minimax_anthropic` | LLM（MiniMax Anthropic 兼容端点，思考模式） | [platform.minimaxi.com](https://platform.minimaxi.com) |
| `gemini` | LLM（直连 Gemini） | [aistudio.google.com](https://aistudio.google.com) |
| `aihubmix` | LLM（API 网关，可访问各类模型） | [aihubmix.com](https://aihubmix.com) |
| `siliconflow` | LLM（SiliconFlow/硅基流动） | [siliconflow.cn](https://siliconflow.cn) |
| `dashscope` | LLM（通义千问） | [dashscope.console.aliyun.com](https://dashscope.console.aliyun.com) |
| `moonshot` | LLM（Moonshot/Kimi） | [platform.moonshot.cn](https://platform.moonshot.cn) |
| `zhipu` | LLM（智谱 GLM） | [open.bigmodel.cn](https://open.bigmodel.cn) |
| `mimo` | LLM（MiMo） | [platform.xiaomimimo.com](https://platform.xiaomimimo.com) |
| `ollama` | LLM（本地，Ollama） | — |
| `lm_studio` | LLM（本地，LM Studio） | — |
| `mistral` | LLM | [docs.mistral.ai](https://docs.mistral.ai/) |
| `stepfun` | LLM（Step Fun/阶跃星辰） | [platform.stepfun.com](https://platform.stepfun.com) |
| `ovms` | LLM（本地，OpenVINO Model Server） | [docs.openvino.ai](https://docs.openvino.ai/2026/model-server/ovms_docs_llm_quickstart.html) |
| `vllm` | LLM（本地，任意 OpenAI 兼容服务器） | — |
| `openai_codex` | LLM（Codex，OAuth） | `nanobot provider login openai-codex` |
| `github_copilot` | LLM（GitHub Copilot，OAuth） | `nanobot provider login github-copilot` |
| `qianfan` | LLM（百度千帆） | [cloud.baidu.com](https://cloud.baidu.com/doc/qianfan/s/Hmh4suq26) |


<details>
<summary><b>OpenAI Codex（OAuth）</b></summary>

Codex 使用 OAuth 而非 API 密钥。需要 ChatGPT Plus 或 Pro 账号。
`config.json` 中无需配置 `providers.openaiCodex`；`nanobot provider login` 会将 OAuth 会话保存在配置之外。

**1. 登录：**
```bash
nanobot provider login openai-codex
```

**2. 设置模型**（合并进 `~/.nanobot/config.json`）：
```json
{
  "agents": {
    "defaults": {
      "model": "openai-codex/gpt-5.1-codex"
    }
  }
}
```

**3. 对话：**
```bash
nanobot agent -m "Hello!"

# 本地指定某工作区/配置文件
nanobot agent -c ~/.nanobot-telegram/config.json -m "Hello!"

# 在该配置之上单次覆盖工作区
nanobot agent -c ~/.nanobot-telegram/config.json -w /tmp/nanobot-telegram-test -m "Hello!"
```

> Docker 用户：交互式 OAuth 登录请使用 `docker run -it`。

</details>


<details>
<summary><b>GitHub Copilot（OAuth）</b></summary>

GitHub Copilot 使用 OAuth 而非 API 密钥。需要已配置 [含 Copilot 套餐的 GitHub 账号](https://github.com/features/copilot/plans)。
`config.json` 中无需配置 `providers.githubCopilot`；`nanobot provider login` 会将 OAuth 会话保存在配置之外。

**1. 登录：**
```bash
nanobot provider login github-copilot
```

**2. 设置模型**（合并进 `~/.nanobot/config.json`）：
```json
{
  "agents": {
    "defaults": {
      "model": "github-copilot/gpt-4.1"
    }
  }
}
```

**3. 对话：**
```bash
nanobot agent -m "Hello!"

# 本地指定某工作区/配置文件
nanobot agent -c ~/.nanobot-telegram/config.json -m "Hello!"

# 在该配置之上单次覆盖工作区
nanobot agent -c ~/.nanobot-telegram/config.json -w /tmp/nanobot-telegram-test -m "Hello!"
```

> Docker 用户：交互式 OAuth 登录请使用 `docker run -it`。

</details>

<details>
<summary><b>自定义服务商（任意 OpenAI 兼容 API）</b></summary>

直连任意 OpenAI 兼容端点 — llama.cpp、Together AI、Fireworks、Azure OpenAI 或任何自托管服务器。模型名按原样传递。

```json
{
  "providers": {
    "custom": {
      "apiKey": "your-api-key",
      "apiBase": "https://api.your-provider.com/v1"
    }
  },
  "agents": {
    "defaults": {
      "model": "your-model-name"
    }
  }
}
```

> 本地服务器若不需要鉴权，将 `apiKey` 设为 `null`。
>
> 对暴露 OpenAI 兼容 **聊天补全（chat completions）** API 的服务商，应使用 `custom`。它**不会**强行让第三方端点走 OpenAI/Azure **Responses API**。
>
> 若你的代理或网关明确兼容 Responses API，请改用 `azure_openai` 的形态，并将 `apiBase` 指向该端点：
>
> ```json
> {
>   "providers": {
>     "azure_openai": {
>       "apiKey": "your-api-key",
>       "apiBase": "https://api.your-provider.com",
>       "defaultModel": "your-model-name"
>     }
>   },
>   "agents": {
>     "defaults": {
>       "provider": "azure_openai",
>       "model": "your-model-name"
>     }
>   }
> }
> ```
>
> 简言之：**兼容 chat completions 的端点 → `custom`**；**兼容 Responses 的端点 → `azure_openai`**。

</details>

<details>
<summary><b>Ollama（本地）</b></summary>

用 Ollama 运行本地模型后，加入配置：

**1. 启动 Ollama**（示例）：
```bash
ollama run llama3.2
```

**2. 写入配置**（片段 — 合并进 `~/.nanobot/config.json`）：
```json
{
  "providers": {
    "ollama": {
      "apiBase": "http://localhost:11434"
    }
  },
  "agents": {
    "defaults": {
      "provider": "ollama",
      "model": "llama3.2"
    }
  }
}
```

> 配置了 `providers.ollama.apiBase` 时，`provider: "auto"` 也可用，但显式设置 `"provider": "ollama"` 最清晰。

</details>

<details>
<summary><b>LM Studio（本地）</b></summary>

[LM Studio](https://lmstudio.ai/) 提供本地 OpenAI 兼容服务器以运行 LLM。在 LM Studio 界面中下载模型后启动本地服务器。

**1. 启动 LM Studio 服务器：**
- 打开 LM Studio
- 进入「Local Server」标签页
- 加载模型（如 Llama、Mistral、Qwen）
- 点击「Start Server」（默认端口：1234）

**2. 写入配置**（片段 — 合并进 `~/.nanobot/config.json`）：
```json
{
  "providers": {
    "lm_studio": {
      "apiKey": null,
      "apiBase": "http://localhost:1234/v1"
    }
  },
  "agents": {
    "defaults": {
      "provider": "lm_studio",
      "model": "local-model"
    }
  }
}
```

> **说明：** LM Studio 在本地运行且无需鉴权，请将 `apiKey` 设为 `null`。模型名应与 LM Studio 界面中显示的一致。
> 配置了 `providers.lm_studio.apiBase` 时，`provider: "auto"` 也可用，但显式设置 `"provider": "lm_studio"` 最清晰。

</details>

<details>
<summary><b>OpenVINO Model Server（本地 / OpenAI 兼容）</b></summary>

使用 [OpenVINO Model Server](https://docs.openvino.ai/2026/model-server/ovms_docs_llm_quickstart.html) 在 Intel GPU 上本地运行 LLM。OVMS 在 `/v3` 暴露 OpenAI 兼容 API。

> 需要 Docker，以及可访问驱动的 Intel GPU（`/dev/dri`）。

**1. 拉取模型**（示例）：

```bash
mkdir -p ov/models && cd ov

docker run -d \
  --rm \
  --user $(id -u):$(id -g) \
  -v $(pwd)/models:/models \
  openvino/model_server:latest-gpu \
  --pull \
  --model_name openai/gpt-oss-20b \
  --model_repository_path /models \
  --source_model OpenVINO/gpt-oss-20b-int4-ov \
  --task text_generation \
  --tool_parser gptoss \
  --reasoning_parser gptoss \
  --enable_prefix_caching true \
  --target_device GPU
```

> 上述命令会下载模型权重。请等待容器完成后再继续。

**2. 启动服务器**（示例）：

```bash
docker run -d \
  --rm \
  --name ovms \
  --user $(id -u):$(id -g) \
  -p 8000:8000 \
  -v $(pwd)/models:/models \
  --device /dev/dri \
  --group-add=$(stat -c "%g" /dev/dri/render* | head -n 1) \
  openvino/model_server:latest-gpu \
  --rest_port 8000 \
  --model_name openai/gpt-oss-20b \
  --model_repository_path /models \
  --source_model OpenVINO/gpt-oss-20b-int4-ov \
  --task text_generation \
  --tool_parser gptoss \
  --reasoning_parser gptoss \
  --enable_prefix_caching true \
  --target_device GPU
```

**3. 写入配置**（片段 — 合并进 `~/.nanobot/config.json`）：

```json
{
  "providers": {
    "ovms": {
      "apiBase": "http://localhost:8000/v3"
    }
  },
  "agents": {
    "defaults": {
      "provider": "ovms",
      "model": "openai/gpt-oss-20b"
    }
  }
}
```

> OVMS 为本地服务器 — 无需 API 密钥。支持工具调用（`--tool_parser gptoss`）、推理（`--reasoning_parser gptoss`）与流式输出。
> 更多说明见 [官方 OVMS 文档](https://docs.openvino.ai/2026/model-server/ovms_docs_llm_quickstart.html)。
</details>

<details>
<summary><b>vLLM（本地 / OpenAI 兼容）</b></summary>

使用 vLLM 或任意 OpenAI 兼容服务器自建模型后，加入配置：

**1. 启动服务器**（示例）：
```bash
vllm serve meta-llama/Llama-3.1-8B-Instruct --port 8000
```

**2. 写入配置**（片段 — 合并进 `~/.nanobot/config.json`）：

*服务商（本地服务器可将 API 密钥设为 null）：*
```json
{
  "providers": {
    "vllm": {
      "apiKey": null,
      "apiBase": "http://localhost:8000/v1"
    }
  }
}
```

*模型：*
```json
{
  "agents": {
    "defaults": {
      "model": "meta-llama/Llama-3.1-8B-Instruct"
    }
  }
}
```

</details>

<details>
<summary><b>添加新服务商（开发者指南）</b></summary>

nanobot 使用 **服务商注册表**（`nanobot/providers/registry.py`）作为单一事实来源。
新增服务商仅需 **两步** — 无需修改长长的 if-elif 链。

**步骤 1.** 在 `nanobot/providers/registry.py` 的 `PROVIDERS` 中加入 `ProviderSpec` 条目：

```python
ProviderSpec(
    name="myprovider",                   # config 字段名
    keywords=("myprovider", "mymodel"),  # 用于自动匹配的模型名关键词
    env_key="MYPROVIDER_API_KEY",        # 环境变量名
    display_name="My Provider",          # 在 `nanobot status` 中显示
    default_api_base="https://api.myprovider.com/v1",  # OpenAI 兼容端点
)
```

**步骤 2.** 在 `nanobot/config/schema.py` 的 `ProvidersConfig` 中添加字段：

```python
class ProvidersConfig(BaseModel):
    ...
    myprovider: ProviderConfig = ProviderConfig()
```

完成。环境变量、模型路由、配置匹配以及 `nanobot status` 展示都会自动生效。

**常见 `ProviderSpec` 选项：**

| 字段 | 说明 | 示例 |
|-------|-------------|---------|
| `default_api_base` | OpenAI 兼容 base URL | `"https://api.deepseek.com"` |
| `env_extras` | 需要设置的额外环境变量 | `(("ZHIPUAI_API_KEY", "{api_key}"),)` |
| `model_overrides` | 按模型的参数覆盖 | `(("kimi-k2.5", {"temperature": 1.0}), ("kimi-k2.6", {"temperature": 1.0}),)` |
| `is_gateway` | 可路由任意模型（类似 OpenRouter） | `True` |
| `detect_by_key_prefix` | 按 API 密钥前缀识别网关 | `"sk-or-"` |
| `detect_by_base_keyword` | 按 API base URL 识别网关 | `"openrouter"` |
| `strip_model_prefix` | 发往网关前去掉服务商前缀 | `True`（AiHubMix） |
| `supports_max_completion_tokens` | 使用 `max_completion_tokens` 而非 `max_tokens`；适用于同时拒绝二者同时设置的提供商（如火山引擎） | `True` |

</details>

## 频道设置

作用于所有频道的全局设置。在 `~/.nanobot/config.json` 的 `channels` 段中配置：

```json
{
  "channels": {
    "sendProgress": true,
    "sendToolHints": false,
    "sendMaxRetries": 3,
    "transcriptionProvider": "groq",
    "transcriptionLanguage": null,
    "telegram": { ... }
  }
}
```

| 设置 | 默认值 | 说明 |
|---------|---------|-------------|
| `sendProgress` | `true` | 将智能体文本进度流式发送到频道 |
| `sendToolHints` | `false` | 流式输出工具调用提示（如 `read_file("…")`） |
| `sendMaxRetries` | `3` | 每条出站消息的最大投递尝试次数，含首次发送（可配置 0–10，实际最少 1 次尝试） |
| `transcriptionProvider` | `"groq"` | 语音转写后端：`"groq"`（免费额度，默认）或 `"openai"`。API 密钥从对应服务商配置自动解析。 |
| `transcriptionLanguage` | `null` | 可选的音频转写语言提示（ISO-639-1），如 `"en"`、`"ko"`、`"ja"`。 |

### 重试行为

重试逻辑刻意保持简单。

当频道的 `send()` 抛出异常时，nanobot 在频道管理器层重试。默认 `channels.sendMaxRetries` 为 `3`，该计数**包含**首次发送。

- **第 1 次**：立即发送
- **第 2 次**：间隔 `1s` 后重试
- **第 3 次**：间隔 `2s` 后重试
- **更高重试预算**：退避延续为 `1s`、`2s`、`4s`，之后上限为 `4s`
- **瞬时失败**：网络抖动、临时 API 限流等常可在后续尝试中恢复
- **永久失败**：无效 token、权限被撤、频道被封等会耗尽重试预算并干净失败

> [!NOTE]
> 此设计是有意为之：频道实现应在投递失败时抛错，由频道管理器统一应用重试策略。
>
> 部分频道内部仍可能对特定 API 做小额重试。例如 Telegram 会在向管理器上报最终失败前，单独对超时与 flood control 错误重试。
>
> 若频道完全不可达，nanobot 无法通过同一频道通知用户。请关注日志中的 `Failed to send to {channel} after N attempts`，以发现持续投递失败。

## 联网搜索

> [!TIP]
> 在 `tools.web` 中使用 `proxy`，可将所有联网请求（搜索 + 抓取）经代理路由：
> ```json
> { "tools": { "web": { "proxy": "http://127.0.0.1:7890" } } }
> ```

nanobot 支持多种联网搜索服务商。在 `~/.nanobot/config.json` 的 `tools.web.search` 下配置。

默认情况下内置联网工具启用，搜索使用 `duckduckgo`，因此无需 API 密钥即可使用搜索。

若要完全禁用所有内置联网工具，将 `tools.web.enable` 设为 `false`。这会从发给 LLM 的工具列表中同时移除 `web_search` 与 `web_fetch`。

若需允许 Tailscale / CGNAT 等受信私网地址，可用 `tools.ssrfWhitelist` 明确将其排除在 SSRF 阻断之外：

```json
{
  "tools": {
    "ssrfWhitelist": ["100.64.0.0/10"]
  }
}
```

| 服务商 | 配置字段 | 环境变量兜底 | 免费 |
|----------|--------------|------------------|------|
| `brave` | `apiKey` | `BRAVE_API_KEY` | 否 |
| `tavily` | `apiKey` | `TAVILY_API_KEY` | 否 |
| `jina` | `apiKey` | `JINA_API_KEY` | 免费额度（1000 万 tokens） |
| `kagi` | `apiKey` | `KAGI_API_KEY` | 否 |
| `searxng` | `baseUrl` | `SEARXNG_BASE_URL` | 是（自建） |
| `duckduckgo`（默认） | — | — | 是 |

**禁用所有内置联网工具：**
```json
{
  "tools": {
    "web": {
      "enable": false
    }
  }
}
```

**Brave：**
```json
{
  "tools": {
    "web": {
      "search": {
        "provider": "brave",
        "apiKey": "BSA..."
      }
    }
  }
}
```

**Tavily：**
```json
{
  "tools": {
    "web": {
      "search": {
        "provider": "tavily",
        "apiKey": "tvly-..."
      }
    }
  }
}
```

**Jina**（免费额度 1000 万 tokens）：
```json
{
  "tools": {
    "web": {
      "search": {
        "provider": "jina",
        "apiKey": "jina_..."
      }
    }
  }
}
```

**Kagi：**
```json
{
  "tools": {
    "web": {
      "search": {
        "provider": "kagi",
        "apiKey": "your-kagi-api-key"
      }
    }
  }
}
```

**SearXNG**（自建，无需 API 密钥）：
```json
{
  "tools": {
    "web": {
      "search": {
        "provider": "searxng",
        "baseUrl": "https://searx.example"
      }
    }
  }
}
```

**DuckDuckGo**（零配置）：
```json
{
  "tools": {
    "web": {
      "search": {
        "provider": "duckduckgo"
      }
    }
  }
}
```

| 选项 | 类型 | 默认值 | 说明 |
|--------|------|---------|-------------|
| `enable` | 布尔 | `true` | 启用或禁用所有内置联网工具（`web_search` + `web_fetch`） |
| `proxy` | 字符串或 null | `null` | 所有联网请求的代理，例如 `http://127.0.0.1:7890` |

### `tools.web.search`

| 选项 | 类型 | 默认值 | 说明 |
|--------|------|---------|-------------|
| `provider` | 字符串 | `"duckduckgo"` | 搜索后端：`brave`、`tavily`、`jina`、`searxng`、`duckduckgo` |
| `apiKey` | 字符串 | `""` | Brave 或 Tavily 的 API 密钥 |
| `baseUrl` | 字符串 | `""` | SearXNG 的基址 URL |
| `maxResults` | 整数 | `5` | 每次搜索返回条数（1–10） |

## MCP（Model Context Protocol）

> [!TIP]
> 配置格式与 Claude Desktop / Cursor 兼容。可直接从各 MCP 服务器的 README 复制 MCP 服务器配置。

nanobot 支持 [MCP](https://modelcontextprotocol.io/) — 连接外部工具服务器，并作为原生智能体工具使用。

将 MCP 服务器加入 `config.json`：

```json
{
  "tools": {
    "mcpServers": {
      "filesystem": {
        "command": "npx",
        "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/dir"]
      },
      "my-remote-mcp": {
        "url": "https://example.com/mcp/",
        "headers": {
          "Authorization": "Bearer xxxxx"
        }
      }
    }
  }
}
```

支持两种传输模式：

| 模式 | 配置 | 示例 |
|------|--------|---------|
| **Stdio** | `command` + `args` | 通过 `npx` / `uvx` 启动本地进程 |
| **HTTP** | `url` + `headers`（可选） | 远程端点（`https://mcp.example.com/sse`） |

对较慢的服务器，可用 `toolTimeout` 覆盖默认的每次调用 30 秒超时：

```json
{
  "tools": {
    "mcpServers": {
      "my-slow-server": {
        "url": "https://example.com/mcp/",
        "toolTimeout": 120
      }
    }
  }
}
```

使用 `enabledTools` 仅从某 MCP 服务器注册部分工具：

```json
{
  "tools": {
    "mcpServers": {
      "filesystem": {
        "command": "npx",
        "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/dir"],
        "enabledTools": ["read_file", "mcp_filesystem_write_file"]
      }
    }
  }
}
```

`enabledTools` 既可填原始 MCP 工具名（如 `read_file`），也可填 nanobot 包装后的工具名（如 `mcp_filesystem_write_file`）。

- 省略 `enabledTools`，或设为 `["*"]`，表示注册全部工具。
- 将 `enabledTools` 设为 `[]` 表示不从该服务器注册任何工具。
- 设为非空名称列表则仅注册该子集。

MCP 工具在启动时自动发现并注册。LLM 可与内置工具一并使用 — 无需额外配置。




## 安全

> [!TIP]
> 生产部署建议在配置中设置 `"restrictToWorkspace": true` 与 `"tools.exec.sandbox": "bwrap"`，以对智能体沙箱化。
> 在 `v0.1.4.post3` 及更早版本中，空的 `allowFrom` 允许所有发送者。自 `v0.1.4.post4` 起，空的 `allowFrom` 默认拒绝全部访问。若要允许所有发送者，请设置 `"allowFrom": ["*"]`。

| 选项 | 默认值 | 说明 |
|--------|---------|-------------|
| `tools.restrictToWorkspace` | `false` | 为 `true` 时，将所有智能体工具（shell、读/写/编辑文件、列表）限制在工作区目录内。防止路径穿越与越权访问。 |
| `tools.exec.sandbox` | `""` | shell 命令的沙箱后端。设为 `"bwrap"` 可在 [bubblewrap](https://github.com/containers/bubblewrap) 沙箱中执行 — 进程仅能访问工作区（读写）与媒体目录（只读）；配置文件与 API 密钥不可见。会自动为文件类工具启用 `restrictToWorkspace`。**仅 Linux** — 需安装 `bwrap`（`apt install bubblewrap`；Docker 镜像中已预装）。macOS 与 Windows 不可用（bwrap 依赖 Linux 内核命名空间）。 |
| `tools.exec.enable` | `true` | 为 `false` 时完全不注册 shell `exec` 工具。用于彻底禁用 shell 命令执行。 |
| `tools.exec.pathAppend` | `""` | 执行 shell 命令时追加到 `PATH` 的额外目录（如为 `ufw` 追加 `/usr/sbin`）。 |
| `channels.*.allowFrom` | `[]`（全部拒绝） | 用户 ID 白名单。空列表表示全部拒绝；使用 `["*"]` 表示允许所有人。 |

**Docker 安全**：官方镜像以非 root 用户（`nanobot`，UID 1000）运行，并预装 bubblewrap。使用 `docker-compose.yml` 时，容器会丢弃除 `SYS_ADMIN` 外的所有 Linux 能力（bwrap 命名空间隔离所需）。


## 自动压缩

当用户空闲时间超过配置的阈值时，nanobot 会**主动**将会话上下文中较旧的部分压缩为摘要，同时保留最近一段合法的后缀消息。这样可在用户回来时降低 token 成本与首 token 延迟 — 无需用已过期的 KV 缓存重新处理冗长陈旧上下文，模型会收到紧凑摘要、最近的实时上下文与新输入。

```json
{
  "agents": {
    "defaults": {
      "idleCompactAfterMinutes": 15
    }
  }
}
```

| 选项 | 默认值 | 说明 |
|--------|---------|-------------|
| `agents.defaults.idleCompactAfterMinutes` | `0`（禁用） | 触发自动压缩前的空闲分钟数。设为 `0` 关闭。建议 `15` — 接近典型 LLM KV 缓存过期窗口，用户返回前陈旧会话会先被压缩。 |

为向后兼容仍接受 `sessionTtlMinutes` 作为遗留别名，但推荐使用 `idleCompactAfterMinutes`。

工作流程：
1. **空闲检测**：每次空闲 tick（约 1 s）检查所有会话是否到期。
2. **后台压缩**：空闲会话通过 LLM 摘要较旧的实时前缀，并保留最近的合法后缀（当前为 8 条消息）。
3. **摘要注入**：用户返回时，摘要以运行时上下文形式注入（一次性，不持久化），与保留的最近后缀并存。
4. **重启可恢复**：摘要也会镜像到会话元数据，进程重启后仍可恢复。

> [!NOTE]
> 心智模型：「摘要较旧上下文，保留最新实时轮次，**并用紧凑形式覆盖会话文件**。」这不是完整的 `session.clear()`，但是一次写入 — 而非仅移动软光标。
>
> 具体而言，自动压缩会就地重写 `sessions/<key>.jsonl`：较旧消息（含结构化 `tool_calls` / `tool_call_id` / `reasoning_content`）会被替换为仅保留的最近后缀（当前 8 条），归档前缀仅以纯文本摘要形式追加到 `memory/history.jsonl`（若 LLM 摘要失败则为 `[RAW] ...` 扁平 dump）。这些轮次的原始结构化 JSON 将无法再从会话文件中恢复。
>
> 这与**超过上下文预算时触发的、基于 token 的软合并**不同：后者仅推进内部的 `last_consolidated` 光标，不修改会话文件，原始工具调用轨迹仍在磁盘上，可回放或审计。若你依赖该轨迹做调试或审计，请将 `idleCompactAfterMinutes` 保持默认 `0`，仅走基于 token 的路径。

## 时区

时间是上下文的一部分，上下文应当精确。

默认情况下，nanobot 对运行时使用 `UTC` 作为时间上下文。若希望智能体按本地时间思考，请将 `agents.defaults.timezone` 设为有效的 [IANA 时区名](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)：

```json
{
  "agents": {
    "defaults": {
      "timezone": "Asia/Shanghai"
    }
  }
}
```

这会影响展示给模型的运行时间字符串（如运行时上下文与心跳提示）。当 cron 表达式省略 `tz`、或一次性 `at` 的 ISO 时间无显式偏移时，也会成为默认时区。

常见示例：`UTC`、`America/New_York`、`America/Los_Angeles`、`Europe/London`、`Europe/Berlin`、`Asia/Tokyo`、`Asia/Shanghai`、`Asia/Singapore`、`Australia/Sydney`。

> 需要其它时区？可浏览完整的 [IANA 时区数据库](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)。

## 统一会话

默认情况下，每个「频道 × 聊天 ID」组合拥有独立会话。若在多个频道使用 nanobot（如 Telegram + Discord + CLI）并希望共享同一段对话，请启用 `unifiedSession`：

```json
{
  "agents": {
    "defaults": {
      "unifiedSession": true
    }
  }
}
```

启用后，所有入站消息 — 无论来自哪个频道 — 都会路由到同一会话。从 Telegram 切换到 Discord（或其它频道）可无缝延续同一段对话。

| 行为 | `false`（默认） | `true` |
|----------|-------------------|--------|
| 会话键 | `channel:chat_id` | `unified:default` |
| 跨频道连续性 | 否 | 是 |
| `/new` 清除 | 当前频道会话 | 共享会话 |
| `/stop` 查找任务 | 按频道会话 | 按共享会话 |
| 既有 `session_key_override`（如 Telegram 话题） | 尊重 | 仍尊重 — 不会被覆盖 |

> 适用于单用户、多设备场景。默认**关闭** — 现有用户行为不变。

## 禁用技能

nanobot 内置技能，工作区也可在 `skills/` 下定义自定义技能。若要从智能体隐藏部分技能，将 `agents.defaults.disabledSkills` 设为技能目录名列表：

```json
{
  "agents": {
    "defaults": {
      "disabledSkills": ["github", "weather"]
    }
  }
}
```

被禁用的技能不会出现在主智能体技能摘要、常驻技能注入及子代理技能摘要中。当某些打包技能在你的部署中不需要或不应暴露给终端用户时会很有用。

| 选项 | 默认值 | 说明 |
|--------|---------|-------------|
| `agents.defaults.disabledSkills` | `[]` | 要从加载中排除的技能目录名列表。对内置技能与工作区技能均生效。 |
