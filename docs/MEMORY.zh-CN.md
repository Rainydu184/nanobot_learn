# nanobot 中的记忆

英文原文与更新节奏以 [memory.md](./memory.md) 为准；本页为对照翻译。

nanobot 的记忆建立在一个简单信念上：记忆要「鲜活」，但不能「混乱」。

好的记忆不是一摞笔记。它是一种安静的关注系统：会留意值得留驻的东西，放下不再需要聚光灯的内容，把经历变成平静、持久且有用的东西。

这就是 nanobot 记忆里想要呈现的形态。

## 设计

nanobot 不把记忆当成一个巨型文件。

它把记忆分层，因为不同种类的「记得」需要不同工具：

- `session.messages` 承载**短期**的实时对话。
- `memory/history.jsonl` 是**压缩后过往轮次**的追加式归档。
- `SOUL.md`、`USER.md` 与 `memory/MEMORY.md` 是**可长期保留**的知识文件。
- `GitStore` 记录这些长期文件如何随时间变化。

这样系统在当下保持轻量，在长时间尺度上仍能保持反思与沉淀。

## 流程

记忆在 nanobot 中经历**两个阶段**。

### 阶段一：Consolidator（整理器）

当对话大到开始挤压上下文窗口时，nanobot 不会试图永远带着每一条旧消息。

`Consolidator` 会概括对话中**最老且安全**的一段，并把该摘要**追加**到 `memory/history.jsonl`。

该文件：

- 仅追加（append-only）
- 基于游标
- 优先为机器消费优化，人类查阅次之

每一行是一个 JSON 对象：

```json
{"cursor": 42, "timestamp": "2026-04-03 00:02", "content": "- User prefers dark mode\n- Decided to use PostgreSQL"}
```

它还不是**最终**记忆，而是**塑造**最终记忆的原料。

### 阶段二：Dream

`Dream` 是更慢、更审慎的一层。默认按配置的时间间隔（`agents.defaults.dream.intervalH` 等）定期运行，也可以手动触发。

Dream 会读取：

- `memory/history.jsonl` 中的**新**条目
- 当前的 `SOUL.md`
- 当前的 `USER.md`
- 当前的 `memory/MEMORY.md`

然后分两步工作：

1. 分辨什么是新的、什么已经知道。
2. 以**手术式**编辑长期文件，而不是整篇重写 —— 用**最小且诚实**的改动保持记忆自洽。

因此 nanobot 的记忆不只是一份存档，而带有**解释与归纳**。

## 文件

```
workspace/
├── SOUL.md              # 机器人的长期口吻与沟通风格
├── USER.md              # 关于用户的稳定信息
└── memory/
    ├── MEMORY.md        # 项目事实、决策与可持久化的上下文
    ├── history.jsonl    # 仅追加的历史摘要
    ├── .cursor          # Consolidator 写入游标
    ├── .dream_cursor    # Dream 消费游标
    └── .git/            # 长期记忆文件的版本历史
```

各文件角色：

- `SOUL.md` 记住 nanobot 该怎样表达。
- `USER.md` 记住用户是谁、偏好什么。
- `MEMORY.md` 记住关于**工作本身**仍成立什么。
- `history.jsonl` 记住**如何**走到那一步。

## 为何是 `history.jsonl`

旧版 `HISTORY.md` 适合随手读，但作为运营载体过于脆弱。

`history.jsonl` 为 nanobot 提供：

- 稳定的增量游标
- 更安全的机器解析
- 更简单的批处理
- 更干净的迁移与压缩
- 原始历史与**策展后知识**之间更清晰的边界

你仍可以用熟悉工具搜索：

```bash
# grep
grep -i "keyword" memory/history.jsonl

# jq
cat memory/history.jsonl | jq -r 'select(.content | test("keyword"; "i")) | .content' | tail -20

# Python
python -c "import json; [print(json.loads(l).get('content','')) for l in open('memory/history.jsonl','r',encoding='utf-8') if l.strip() and 'keyword' in l.lower()][-20:]"
```

区别既有技术层面，也有理念层面：

- `history.jsonl` 负责**结构**
- `SOUL.md`、`USER.md` 与 `MEMORY.md` 负责**意义**

## 命令

记忆不是藏在幕布后面。用户可以查看和引导它。

| 命令 | 作用 |
|---------|--------------|
| `/dream` | 立即执行一次 Dream |
| `/dream-log` | 查看最近一次 Dream 对记忆的修改 |
| `/dream-log <sha>` | 查看某次特定 Dream 变更 |
| `/dream-restore` | 列出最近 Dream 产生的记忆版本 |
| `/dream-restore <sha>` | 将记忆恢复到某次变更**之前**的状态 |

这些命令是有意提供的：自动记忆很强大，但用户应始终能**检查、理解与恢复**。

## 版本化记忆

Dream 修改长期记忆文件后，nanobot 可以用 `GitStore` 记录该次变更。

于是记忆自己也有**历史**：

- 能看改了什么
- 能比较版本
- 能恢复先前状态

这样记忆从「静默被改」变成「可审计的过程」。

## 配置

Dream 在 `agents.defaults.dream` 下配置：

```json
{
  "agents": {
    "defaults": {
      "dream": {
        "intervalH": 2,
        "modelOverride": null,
        "maxBatchSize": 20,
        "maxIterations": 10
      }
    }
  }
}
```

| 字段 | 含义 |
|-------|---------|
| `intervalH` | Dream 运行间隔（小时） |
| `modelOverride` | 可选的 Dream 专用模型覆盖 |
| `maxBatchSize` | 单次 Dream 处理多少条 `history` 条目 |
| `maxIterations` | Dream 编辑阶段的工具轮次预算 |

实际使用中：

- `modelOverride: null` 表示 Dream 与主智能体用同一模型；只有希望 Dream 单独用别的模型时才设置。
- `maxBatchSize` 控制一次运行里消费多少条新的 `history.jsonl` 条目。批大能更快追上进度；批小更轻、更稳。
- `maxIterations` 限制 Dream 在更新 `SOUL.md`、`USER.md`、`MEMORY.md` 时读/写步数。这是**安全预算**，不是质量分数。
- `intervalH` 是常规配置方式。内部以 `every` 计划运行，**不是** cron 表达式。

兼容旧配置：

- 老源码里可能还有 `dream.cron`，仍会被识别，但新配置应使用 `intervalH`。
- 老源码里可能还有 `dream.model`，仍会被识别，但新配置应使用 `modelOverride`。

## 实践与日常

对日常使用来说，这意味着：

- 对话可以很快，而无需无限上下文
- 持久事实会随时间更清晰，而不是更嘈杂
- 需要时用户可检查并恢复记忆

记忆不应该是**垃圾堆**，而应是**延续性**。

这套设计要守护的正是这一点。
