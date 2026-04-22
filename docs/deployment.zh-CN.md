# 部署

## Docker

> [!TIP]
> `-v ~/.nanobot:/home/nanobot/.nanobot` 将本机配置目录挂进容器，重启容器后配置与工作区仍保留。
> 容器内用户为 `nanobot`（UID 1000）。若出现 **Permission denied**，先在宿主机修正属主：`sudo chown -R 1000:1000 ~/.nanobot`，或对 `docker run` 使用 `--user $(id -u):$(id -g)` 匹配本机 UID。Podman 可用 `--userns=keep-id`。

### Docker Compose

```bash
docker compose run --rm nanobot-cli onboard   # 首次初始化
vim ~/.nanobot/config.json                     # 填入 API Key 等
docker compose up -d nanobot-gateway           # 启动网关
```

```bash
docker compose run --rm nanobot-cli agent -m "Hello!"   # 跑一条 CLI
docker compose logs -f nanobot-gateway                   # 看日志
docker compose down                                      # 停止
```

### 单容器 Docker

```bash
# 构建镜像
docker build -t nanobot .

# 初始化配置（仅首次）
docker run -v ~/.nanobot:/home/nanobot/.nanobot --rm nanobot onboard

# 在宿主机编辑配置，写入 Key
vim ~/.nanobot/config.json

# 启动网关（连接已启用的通道，如 Telegram/Discord/Mochat）
docker run -v ~/.nanobot:/home/nanobot/.nanobot -p 18790:18790 nanobot gateway

# 或执行单条命令
docker run -v ~/.nanobot:/home/nanobot/.nanobot --rm nanobot agent -m "Hello!"
docker run -v ~/.nanobot:/home/nanobot/.nanobot --rm nanobot status
```

## Linux 服务（systemd 用户单元）

将网关作为 **systemd 用户服务** 运行，实现开机自启与崩溃重启。

**1. 查找 nanobot 可执行文件路径：**

```bash
which nanobot   # 例如 /home/user/.local/bin/nanobot
```

**2. 编写服务文件** `~/.config/systemd/user/nanobot-gateway.service`（按需修改 `ExecStart`）：

```ini
[Unit]
Description=Nanobot Gateway
After=network.target

[Service]
Type=simple
ExecStart=%h/.local/bin/nanobot gateway
Restart=always
RestartSec=10
NoNewPrivileges=yes
ProtectSystem=strict
ReadWritePaths=%h

[Install]
WantedBy=default.target
```

**3. 启用并启动：**

```bash
systemctl --user daemon-reload
systemctl --user enable --now nanobot-gateway
```

**常用操作：**

```bash
systemctl --user status nanobot-gateway        # 状态
systemctl --user restart nanobot-gateway       # 改配置后重启
journalctl --user -u nanobot-gateway -f        # 跟踪日志
```

若修改了 `.service` 文件本身，重启前请先 `systemctl --user daemon-reload`。

> **说明：** 用户级服务通常**仅在用户登录会话存在时**运行。若希望登出后网关仍运行，请开启 **linger**：
>
> ```bash
> loginctl enable-linger $USER
> ```
