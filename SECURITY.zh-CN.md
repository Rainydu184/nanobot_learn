# 安全政策

英文原文：[SECURITY.md](./SECURITY.md)

## 报告漏洞

若你发现 nanobot 中的安全漏洞，请通过以下方式报告：

1. **请勿**在 GitHub 上公开创建 issue
2. 在 GitHub 上创建非公开安全公告，或联系仓库维护者（xubinrencs@gmail.com）
3. 请包含：
   - 漏洞说明
   - 复现步骤
   - 潜在影响
   - 建议修复（如有）

我们目标在 48 小时内回复安全报告。

## 安全最佳实践

### 1. API 密钥管理

**重要**：切勿将 API 密钥提交到版本控制。

```bash
# ✅ 好做法：将密钥放在权限受限的配置文件中
chmod 600 ~/.nanobot/config.json

# ❌ 坏做法：在代码中硬编码或提交密钥
```

**建议：**
- 将 API 密钥存放在 `~/.nanobot/config.json`，文件权限设为 `0600`
- 敏感密钥可考虑使用环境变量
- 生产环境可使用操作系统钥匙串/凭据管理器
- 定期轮换 API 密钥
- 开发与生产使用不同 API 密钥

### 2. 渠道访问控制

**重要**：生产环境务必配置 `allowFrom` 白名单。

```json
{
  "channels": {
    "telegram": {
      "enabled": true,
      "token": "YOUR_BOT_TOKEN",
      "allowFrom": ["123456789", "987654321"]
    },
    "whatsapp": {
      "enabled": true,
      "allowFrom": ["+1234567890"]
    }
  }
}
```

**安全说明：**
- 在 `v0.1.4.post3` 及更早版本中，空的 `allowFrom` 表示允许所有用户。自 `v0.1.4.post4` 起，空的 `allowFrom` 默认拒绝所有访问——需设置 `["*"]` 才能显式允许所有人。
- Telegram 用户 ID 可通过 `@userinfobot` 获取
- WhatsApp 请使用带国家码的完整手机号
- 定期审查访问日志，发现未授权尝试

### 3. Shell 命令执行

`exec` 工具可执行 shell 命令。虽已屏蔽部分危险模式，你仍应：

- ✅ **启用 bwrap 沙箱**（`"tools.exec.sandbox": "bwrap"`）以获得内核级隔离（仅 Linux）
- ✅ 在智能体日志中审阅所有工具使用
- ✅ 清楚智能体在运行哪些命令
- ✅ 使用权限受限的专用用户账户
- ✅ 切勿以 root 运行 nanobot
- ❌ 不要关闭安全校验
- ❌ 在存有敏感数据且未充分审查前，不要在其上运行

**Exec 沙箱（bwrap）：**

在 Linux 上设置 `"tools.exec.sandbox": "bwrap"`，即可将每条 shell 命令包在 [bubblewrap](https://github.com/containers/bubblewrap) 沙箱中运行，利用 Linux 内核命名空间限制进程可见内容：

- 工作区目录 → **可读写**（智能体可正常工作）
- 媒体目录 → **只读**（可读取已上传附件）
- 系统目录（`/usr`、`/bin`、`/lib`）→ **只读**（命令仍可执行）
- 配置文件与 API 密钥（`~/.nanobot/config.json`）→ **隐藏**（由 tmpfs 覆盖）

需已安装 `bwrap`（`apt install bubblewrap`）。官方 Docker 镜像已预装。**在 macOS 与 Windows 上不可用** — bubblewrap 依赖 Linux 内核命名空间。

启用沙箱时，也会自动为文件类工具打开 `restrictToWorkspace`。

**已拦截的模式：**
- `rm -rf /` — 删除根文件系统
- 叉子炸弹
- 格式化文件系统（`mkfs.*`）
- 原始磁盘写入
- 其他破坏性操作

### 4. 文件系统访问

文件操作具备路径穿越防护，但仍应：

- ✅ 启用 `restrictToWorkspace` 或 bwrap 沙箱以限制文件访问
- ✅ 以专用用户账户运行 nanobot
- ✅ 用文件系统权限保护敏感目录
- ✅ 定期在日志中审查文件操作
- ❌ 不要对敏感文件无限制开放

### 5. 网络安全

**API 调用：**
- 对外部 API 的调用默认使用 HTTPS
- 已配置超时，避免请求挂起
- 如有需要，可考虑用防火墙限制出站连接

**WhatsApp 桥接：**
- 桥接服务绑定在 `127.0.0.1:3001`（仅本机，外网无法访问）
- 在配置中设置 `bridgeToken`，在 Python 与 Node.js 之间启用共享密钥认证
- 妥善保护 `~/.nanobot/whatsapp-auth` 中的认证数据（模式 0700）

### 6. 依赖安全

**关键**：请保持依赖更新！

```bash
# 检查存在漏洞的依赖
pip install pip-audit
pip-audit

# 更新到最新安全版本
pip install --upgrade nanobot-ai
```

针对 Node.js 依赖（WhatsApp 桥接）：
```bash
cd bridge
npm audit
npm audit fix
```

**重要说明：**
- 请保持 `litellm` 在最新版本以获得安全修复
- 我们已将 `ws` 升级至 `>=8.17.1` 以修复 DoS 漏洞
- 请定期执行 `pip-audit` 或 `npm audit`
- 请订阅 nanobot 及其依赖的安全公告

### 7. 生产环境部署

生产使用建议：

1. **环境隔离**
   ```bash
   # 在容器或虚拟机中运行
   docker run --rm -it python:3.11
   pip install nanobot-ai
   ```

2. **使用专用用户**
   ```bash
   sudo useradd -m -s /bin/bash nanobot
   sudo -u nanobot nanobot gateway
   ```

3. **设置合适权限**
   ```bash
   chmod 700 ~/.nanobot
   chmod 600 ~/.nanobot/config.json
   chmod 700 ~/.nanobot/whatsapp-auth
   ```

4. **启用日志**
   ```bash
   # 配置日志监控
   tail -f ~/.nanobot/logs/nanobot.log
   ```

5. **使用限流**
   - 在 API 提供商处配置速率限制
   - 监控用量是否异常
   - 为 LLM API 设置消费上限

6. **定期更新**
   ```bash
   # 建议每周检查更新
   pip install --upgrade nanobot-ai
   ```

### 8. 开发环境与生产环境

**开发：**
- 使用独立 API 密钥
- 用非敏感数据测试
- 打开详细日志
- 使用测试用 Telegram 机器人

**生产：**
- 使用带消费上限的专用 API 密钥
- 限制文件系统访问
- 启用审计日志
- 定期做安全审查
- 监控异常活动

### 9. 数据隐私

- **日志可能含敏感信息** — 请妥善保护日志文件
- **大模型提供商会看到你的提示词** — 请阅读其隐私政策
- **聊天历史存于本地** — 请保护 `~/.nanobot` 目录
- **API 密钥以明文存储** — 生产环境建议使用操作系统钥匙串

### 10. 事件响应

若怀疑出现安全事件：

1. **立即撤销已泄露的 API 密钥**
2. **在日志中排查未授权访问**
   ```bash
   grep "Access denied" ~/.nanobot/logs/nanobot.log
   ```
3. **检查异常文件修改**
4. **轮换所有凭据**
5. **升级到最新版本**
6. **将事件报告给维护者**

## 安全功能

### 内置安全控制

✅ **输入校验**
- 文件操作的路径穿越防护
- 危险命令模式检测
- HTTP 请求体长度限制

✅ **认证**
- 基于白名单的访问控制 — 在 `v0.1.4.post3` 及更早版本中，空的 `allowFrom` 表示允许所有用户；自 `v0.1.4.post4` 起为空则全部拒绝（`["*"]` 显式允许所有）
- 记录认证失败尝试

✅ **资源保护**
- 命令执行超时（默认 60s）
- 输出截断（10KB 上限）
- HTTP 请求超时（10–30s）

✅ **安全通信**
- 对外 API 调用使用 HTTPS
- Telegram API 使用 TLS
- WhatsApp 桥接：仅本机绑定 + 可选 token 认证

## 已知局限

⚠️ **当前安全方面的局限：**

1. **无内置速率限制** — 用户可无限发送消息（如需要请自行增加）
2. **明文配置** — API 密钥以明文保存（生产环境请用钥匙串）
3. **无会话管理** — 无自动会话过期
4. **命令过滤有限** — 仅拦截明显危险模式（Linux 上可启用 bwrap 沙箱获得内核级隔离）
5. **无完整审计链** — 安全相关日志有限（可按需加强）

## 安全清单

在部署 nanobot 之前：

- [ ] API 密钥已安全保存（未写入代码）
- [ ] 配置文件权限为 0600
- [ ] 各渠道已配置 `allowFrom` 列表
- [ ] 以非 root 用户运行
- [ ] 在 Linux 生产部署上已启用 Exec 沙箱（`"tools.exec.sandbox": "bwrap"`）
- [ ] 文件系统权限已合理收紧
- [ ] 依赖已更新到较新的安全版本
- [ ] 对日志进行安全相关监控
- [ ] 已在 API 提供商处配置速率限制
- [ ] 已具备备份与容灾方案
- [ ] 已审查自定义技能/工具的安全

## 更新

**最近更新**：2026-04-05

获取最新安全更新与公告，请访问：
- GitHub 安全公告：https://github.com/HKUDS/nanobot/security/advisories
- 发行说明：https://github.com/HKUDS/nanobot/releases

## 许可

详见 LICENSE 文件。
