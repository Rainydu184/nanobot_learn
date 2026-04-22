# OpenAI 兼容 API

nanobot 可暴露一组**最小**的 OpenAI 风格 HTTP 接口，供本机集成使用：

```bash
pip install "nanobot-ai[api]"
nanobot serve
```

默认监听 `127.0.0.1:8900`，可在 `config.json` 的 `api` 节修改。

## 行为说明

- **会话隔离**：请求体中传 `"session_id"` 可隔离多路对话；省略则共用默认会话键 `api:default`
- **单条用户消息**：每次请求须**恰好包含一条** `user` 消息
- **固定模型**：可省略 `model`，或填写与 `GET /v1/models` 一致的模型名
- **流式**：`stream=true` 时返回 **SSE**（`text/event-stream`），数据块兼容 OpenAI delta 格式，以 `data: [DONE]` 结束；`stream=false` 或省略则返回单次 JSON
- **文件上传**：支持图片、PDF、Word（.docx）、Excel（.xlsx）、PowerPoint（.pptx），可通过 JSON base64 或 `multipart/form-data`（单文件最大 10MB）
- API 请求运行在合成的 **`api` 通道**上，因此 **`message` 工具不会**自动把内容推到 Telegram/Discord 等。若要主动发到其他聊天，请在调用 `message` 时显式指定已启用通道的 `channel` 与 `chat_id`。

从 API 会话跨通道投递的示例：

```json
{
  "content": "Build finished successfully.",
  "channel": "telegram",
  "chat_id": "123456789"
}
```

若 `channel` 指向未在配置中启用的通道，nanobot 仍会排队出站事件，但**不会有**平台侧实际投递。

## 端点

- `GET /health`
- `GET /v1/models`
- `POST /v1/chat/completions`

## curl 示例

```bash
curl http://127.0.0.1:8900/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [{"role": "user", "content": "hi"}],
    "session_id": "my-session"
  }'
```

## 文件上传（JSON base64）

使用 OpenAI 多模态 `content` 数组内联图片：

```bash
curl http://127.0.0.1:8900/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [{"role": "user", "content": [
      {"type": "text", "text": "Describe this image"},
      {"type": "image_url", "image_url": {"url": "data:image/png;base64,iVBOR..."}}
    ]}]
  }'
```

## 文件上传（multipart/form-data）

支持图片、PDF、Office 等：

```bash
# 单文件
curl http://127.0.0.1:8900/v1/chat/completions \
  -F "message=Summarize this report" \
  -F "files=@report.docx"

# 多文件 + 会话隔离
curl http://127.0.0.1:8900/v1/chat/completions \
  -F "message=Compare these files" \
  -F "files=@chart.png" \
  -F "files=@data.xlsx" \
  -F "session_id=my-session"
```

支持的类型：

- **图片**：PNG、JPEG、GIF、WebP（以 base64 等形式送视觉模型）
- **文档**：PDF、Word、Excel、PPT（抽取文本后送模型）
- **文本**：TXT、Markdown、CSV、JSON 等（直接读取）

## Python（`requests`）

```python
import requests

resp = requests.post(
    "http://127.0.0.1:8900/v1/chat/completions",
    json={
        "messages": [{"role": "user", "content": "hi"}],
        "session_id": "my-session",  # 可选：会话隔离
    },
    timeout=120,
)
resp.raise_for_status()
print(resp.json()["choices"][0]["message"]["content"])
```

## Python（官方 `openai` 库）

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://127.0.0.1:8900/v1",
    api_key="dummy",
)

resp = client.chat.completions.create(
    model="MiniMax-M2.7",
    messages=[{"role": "user", "content": "hi"}],
    extra_body={"session_id": "my-session"},  # 可选
)
print(resp.choices[0].message.content)
```
