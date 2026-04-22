# 参与 nanobot 开发

感谢你的关注。

nanobot 相信：**好的工具应当平静、清晰、有人情味**。我们重视有用功能，也坚持「以少胜多」：强大而不臃肿，有野心而不无谓复杂。

本指南不仅关于如何提交 PR，也关于我们如何一起写软件：带着对下一位读者的尊重，保持清晰与克制。

英文原文：[CONTRIBUTING.md](./CONTRIBUTING.md)

## 维护者

| 维护者 | 职责 |
|------------|-------|
| [@re-bin](https://github.com/re-bin) | 项目负责人，`main` 分支 |
| [@chengyongru](https://github.com/chengyongru) | `nightly` 分支、实验特性 |

## 分支策略

采用**双分支**平衡稳定与探索：

| 分支 | 用途 | 稳定性 |
|--------|---------|-----------|
| `main` | 稳定发布 | 适合生产 |
| `nightly` | 实验特性 | 可能有缺陷或破坏性变更 |

### PR 应指向哪个分支？

**以下情况请指向 `nightly`：**

- 新功能或新行为
- 可能影响现有行为的重构
- API 或配置格式变更

**以下情况可指向 `main`：**

- 不改变行为的缺陷修复
- 文档改进
- 不影响功能的小调整

**不确定时优先选 `nightly`。** 稳定想法从 `nightly` 合入 `main` 比把风险直接进稳定分支更容易处理。

### `nightly` 如何进入 `main`？

不会整支合并 `nightly`，而是将已在 `nightly` 上验证稳定的提交 **cherry-pick** 到指向 `main` 的 PR：

```text
nightly  ──┬── 特性 A（已稳定）──► PR ──► main
           ├── 特性 B（仍在测）
           └── 特性 C（已稳定）──► PR ──► main
```

大约**每周**会做一次类似集成，具体取决于特性稳定程度。

### 速查

| 你的改动 | 目标分支 |
|-------------|---------------|
| 新功能 | `nightly` |
| Bug 修复 | `main` |
| 文档 | `main` |
| 重构 | `nightly` |
| 不确定 | `nightly` |

## 开发环境

目标是用最省事的方式跑起代码：

```bash
git clone https://github.com/HKUDS/nanobot.git
cd nanobot

pip install -e ".[dev]"

pytest

ruff check nanobot/

ruff format nanobot/
```

## 代码风格

我们不仅追求通过 lint，更希望 nanobot **保持小巧、易读**。

贡献代码时建议：

- **简单**：用最小改动解决真实问题
- **清晰**：为下一位读者优化，而非炫技
- **解耦**：边界干净，避免不必要的新抽象
- **诚实**：不掩盖复杂度，也不凭空制造复杂度
- **耐久**：易维护、易测试、易扩展

实践上：

- 行宽 100（`ruff`）
- Python 3.11+
- Lint：`ruff`，规则 E、F、I、N、W（忽略 E501）
- 异步：全栈 `asyncio`；pytest `asyncio_mode = "auto"`
- 可读优先于「魔法」
- 改动尽量聚焦，避免大范围重写
- 若引入新抽象，应能**明显降低**复杂度，而非搬运复杂度

## 有问题？

欢迎提出想法、半成品思路或疑问。

可开 [issue](https://github.com/HKUDS/nanobot/issues)、加入社区，或直接联系：

- [Discord](https://discord.gg/MnCvHqpUGB)
- [飞书/微信](./COMMUNICATION.md)
- 邮件：Xubin Ren (@Re-bin) — <xubinrencs@gmail.com>

感谢你愿意为 nanobot 投入时间；我们真诚欢迎各种规模的贡献。
