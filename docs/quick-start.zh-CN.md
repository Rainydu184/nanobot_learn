# 安装与快速开始

## 安装

> [!IMPORTANT]
> 本 README 可能描述**最新源码**中才出现的功能。
> 若要**最新特性与实验项**，请源码安装。
> 若要**最稳定的日常使用**，请用 PyPI 或 `uv` 安装。

**源码安装**（最新功能；开发推荐；实验变更可能先出现在此）

```bash
git clone https://github.com/HKUDS/nanobot.git
cd nanobot
pip install -e .
```

**使用 [uv](https://github.com/astral-sh/uv) 安装**（稳定发行版，速度快）

```bash
uv tool install nanobot-ai
```

**从 PyPI 安装**（稳定发行版）

```bash
pip install nanobot-ai
```

### 升级到最新版本

**PyPI / pip**

```bash
pip install -U nanobot-ai
nanobot --version
```

**uv**

```bash
uv tool upgrade nanobot-ai
nanobot --version
```

**使用 WhatsApp？** 升级后请重建本地桥：

```bash
rm -rf ~/.nanobot/bridge
nanobot channels login whatsapp
```

## 快速开始

> [!TIP]
> 在 `~/.nanobot/config.json` 中配置 API Key。
> 获取 Key：[OpenRouter](https://openrouter.ai/keys)（全球常用）
>
> 其他 LLM 厂商见 [`configuration.md`](./configuration.md) 或 [中文版](./configuration.zh-CN.md)。
>
> 联网搜索能力见 [`configuration.md` 中 Web Search 一节](./configuration.md#web-search) 或中文版对应章节。

**1. 初始化**

```bash
nanobot onboard
```

需要交互向导时可使用 `nanobot onboard --wizard`。

**2. 配置**（`~/.nanobot/config.json`）

在配置中合并下面**两块**即可（其余有默认值）。

*API Key*（示例：OpenRouter，全球用户常用）：

```json
{
  "providers": {
    "openrouter": {
      "apiKey": "sk-or-v1-xxx"
    }
  }
}
```

*默认模型*（可显式写 `provider`，否则自动识别）：

```json
{
  "agents": {
    "defaults": {
      "model": "anthropic/claude-opus-4-5",
      "provider": "openrouter"
    }
  }
}
```

**3. 对话**

```bash
nanobot agent
```

完成。大约几分钟内即可跑通一个可用的智能体。
