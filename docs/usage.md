# OrzMC 使用手册

> **定位**：把 OrzMC 部署栈跑起来并长期运维的完整操作手册。
> **读者**：服主 / 运维。第一次部署从 §3 开始；查命令看附录 A；查设备差异看附录 F。
> **相关**：[README](../README.md)（项目速览）· [security.md](security.md)（暴露面与反代）·
> [papermc-template.md](papermc-template.md)（实例字段）· [architecture.md](architecture.md)（设计决策）

**占位符约定**（全文同义）：

| 占位符 | 含义 |
|---|---|
| `<数据目录>` | 你用 `-d` 指定的宿主机数据目录（`DATA_ROOT`），必须由你选定，无默认值 |
| `$DATA_ROOT` | 同一目录在 `.env` / compose 里的变量名；其内部路径写作 `$DATA_ROOT/<子路径>` |
| `<LAN_HOST_IP>` | 宿主局域网 IP（`.env` 的 `LAN_HOST_IP`） |
| `<实例端口>` / `<归档>` | PaperMC 实例对外端口 / `backup.sh` 产出的 tar.gz 路径 |
| `<盘符>:/<目录>` | Windows 原生路径写法（如 `D:/orzmc`），不要用 MSYS 的 `/d/...` |
| `<uuid>` | 面板为实例生成的 ID（用于 `InstanceData/<uuid>/`、`InstanceConfig/<uuid>.json`） |

## 目录

- [1. 认识项目](#1-认识项目) · [2. 前置条件](#2-前置条件) · [3. 快速开始](#3-快速开始)
- [4. 配置](#4-配置) · [5. 日常运维](#5-日常运维) · [6. PaperMC 实例](#6-papermc-实例)
- [7. EasyBot](#7-easybot) · [8. 安全基线](#8-安全基线) · [9. 故障排查](#9-故障排查) · [10. 迁移](#10-迁移到新主机)
- 附录：[A 命令速查](#附录-a-命令速查) · [B 端口](#附录-b-端口约定) · [C 目录树](#附录-c-data_root-目录树) ·
  [D 服务与镜像](#附录-d-服务与镜像) · [E 硬件选型](#附录-e-硬件选型按在线人数) · [F Windows](#附录-f-windows-平台要点)

---

## 1. 认识项目

### 1.1 这是什么

**OrzMC 是最小容器化的 Minecraft 服务器部署方案**。它用 Docker Compose 编排**平台层**，
再由平台层里的 **MCSManager** 创建和管理实际的 **PaperMC** 游戏实例，并内置
**EasyBot** 统一 IM 网关让服内插件可以收发 QQ / Telegram / Discord / 飞书 / 微信消息。

一次部署能得到：**面板**（管理 PaperMC 的启停/控制台/文件）、**EasyBot 网关**（QQ/Telegram/
Discord/飞书/微信，插件内网直连）、**多实例 PaperMC**（玩家局域网 `IP:25565` 直连）。
运行形态只有局域网直连（ADR-027）；仓库只承载运行时，配置与数据全落 `$DATA_ROOT`。

### 1.2 术语表

| 术语 | 含义 |
|---|---|
| **DATA_ROOT** | 宿主机上的统一数据目录，存放全部配置与密钥（**无默认值**，必须显式指定，见 §4.1） |
| **局域网模式** | 本项目唯一的运行形态（ADR-027）：宿主发布 `LAN_*_PORT`，纯 HTTP |
| **daemon key** | MCSManager Daemon 的鉴权密钥，等同最高权限（daemon 可管理宿主机 Docker）。位于 `$DATA_ROOT/mcsmanager/daemon/data/Config/global.json` |
| **会话 key** | EasyBot 后台为某个平台会话分配的标识（如 `qq:xxxxxxxx`），填进插件 `easybot.yml` |
| **digest 锁定** | `compose.yaml` 里镜像用 `image:xxx@sha256:...` 固定版本，升级/回滚走 git |
| **dataPlane** | MCSManager 面板设置（`SystemConfig.dataPlane=proxy\|direct`）：proxy 时面板中转浏览器↔daemon 数据流 |


---

## 2. 前置条件

- **系统**：macOS（Docker Desktop）/ Linux（Docker Engine）/ Windows（Docker Desktop + WSL2，
  见附录 F）；已装 `docker`（`docker info` 正常）与 `git`。
- **网络**：宿主有固定/保留局域网 IP 更稳（`LAN_HOST_IP` 会随 DHCP 变化而失效）。
- **按需**：QQ 开放平台 AppID / ClientSecret（仅接入 EasyBot QQ 时需要）。

> 本项目**不需要域名、Cloudflare 账号或证书**（ADR-027）；要从外网访问见 §3.3（VPN 最省心）。

---

## 3. 快速开始

本项目只提供局域网模式（ADR-027）：面板与 EasyBot 发布宿主端口、纯 HTTP，局域网设备直连；
**对外访问由你自备**（见 §3.3）。只本机用可直接访问 `127.0.0.1:<端口>`，家里多设备就把
`LAN_HOST_IP` 设成宿主局域网 IP。

### 3.1 初始化与启动

```bash
# 在仓库根目录
./orzmc.sh -d <数据目录> init     # 生成 .env（DATA_ROOT 按实际路径改写）
# 编辑 <数据目录>/.env：
#   - LAN_HOST_IP        ← 宿主机局域网 IP（局域网设备访问入口）
#   - EASYBOT_ADMIN_PASSWORD / QQBOT_*  ← 改强口令 / 填 QQ 凭据
./orzmc.sh -d <数据目录> validate # 必需变量 + compose 解析校验
./orzmc.sh -d <数据目录> up       # 启动平台层
./orzmc.sh -d <数据目录> status   # 打印访问地址 + 容器状态
```

`-d` 必填（或用 `ORZMC_DATA_ROOT`）：**DATA_ROOT 没有默认路径**，理由与选择建议见 §4.1。

`up` 会拉起 `mcsmanager-web` / `mcsmanager-daemon`（+ `easybot`，除非 `ENABLE_EASYBOT=false`；
+ `webmc`，仅当 `ENABLE_WEBMC=true`）；
`status` 打印两个入口：`http://<LAN_HOST_IP>:18090`（面板）、`:18091`（EasyBot 后台）。
核对发布端口：`docker compose ... --profile easybot config | grep published` 只应有 18090/18091
（没有 24444——daemon 不发布）。

### 3.2 建管理员、加节点、建实例

1. 浏览器打开面板 → 首次访问创建管理员账号。
2. 节点管理 → 添加节点：`ip = ws://mcsmanager-daemon`，`port = 24444`，key 见 §6.3。
3. 创建实例（字段参考 [`docs/papermc-template.md`](papermc-template.md)），玩家用
   `<LAN_HOST_IP>:25565` 进服。

### 3.3 对外访问（由你自备）

| 方式 | 做法 | 注意 |
|---|---|---|
| DDNS + 端口映射 | 路由器把公网端口映射到 `<LAN_HOST_IP>:18090` | ⚠️ 面板是 HTTP + 口令登录：**必须**在前面加 TLS 反代（Caddy/Nginx/域名证书），并换强口令 |
| VPN（推荐） | Tailscale / WireGuard 组网，手机直接访问 `<LAN_HOST_IP>:18090` | 无需开公网端口，链路加密，最省心 |
| 反向代理 | 任意带 TLS 的反代放在本机/旁路设备 | 注意 WebSocket 要放行（面板与终端都用 WS） |

> **安全前提**：局域网明文 HTTP，仅限可信内网。`LAN_HOST_IP` 变化（DHCP 重新分配）需
> 同步改 `.env` 并重新 `init`；建议给宿主做 DHCP 保留或静态 IP。
> daemon 端口不发布（ADR-026），外部无法直连 daemon。

---

## 4. 配置

### 4.1 DATA_ROOT 与 .env

**`DATA_ROOT` 没有默认路径**——它装的是全部数据、密钥与备份源，默认值只会让人
"不知道数据到底在哪"。必须由你显式给出（二选一）：

```bash
./orzmc.sh -d <数据目录> <命令>       # 单次 / 脚本化调用
export ORZMC_DATA_ROOT=<数据目录>      # 长期使用（同一台机器多次操作）
```

优先级：`-d/--data-root` > `ORZMC_DATA_ROOT`；**两者都没给时脚本直接报错**，不回落任何路径。

选择位置的要点（本项目不预设）：

- **磁盘够大**：等于「平台层数据 + 所有 PaperMC 实例 + 备份」；世界存档增长很快。
- **三平台路径写法**：Linux/macOS 用 POSIX 路径；Windows 用原生 `<盘符>:/...`（不要 MSYS 的 `/e/...`），
  且该盘要加入 Docker Desktop 的文件共享白名单。
- **备份在 `DATA_ROOT` 之外**：`backup.sh` 默认输出到其父目录的 `orzmc-backups/`，可 `-o` 改。
- init 会把你给的路径写进 `.env` 的 `DATA_ROOT`，之后 `validate` 会校验两者一致
  （防止脚本用一个目录、卷挂到另一个）。

所有脚本（deploy / backup / restore / firewall）统一按此解析，并用 `compose_cmd` 显式
`--env-file $DATA_ROOT/.env` 调用 compose。**换机器/换路径只需改 `-d` 参数，不用改仓库文件。**

`.env` 是**唯一配置源**（含密钥）。首次由 `init` 从 `templates/env` 生成，之后**改配置 =
编辑 `.env`**。必需变量清单由 `lib/common.sh` 的 `required_env_list` 定义（`orzmc.sh validate`
校验）：

| 变量 | 必需 | 说明 |
|---|---|---|
| `TZ` | ✔ | 时区，如 `Asia/Shanghai` |
| `LAN_HOST_IP` | ✔ | 宿主机局域网 IP（打印访问地址用；DHCP 变更需同步更新） |
| `LAN_MCS_WEB_PORT` | ✔ | 面板宿主发布端口（默认 `18090`） |
| `LAN_EASYBOT_PORT` | ✔ | EasyBot 宿主发布端口（默认 `18091`） |
| `MCS_WEB_PORT` | ✔ | MCSManager Web 容器内端口（默认 `23333`） |
| `MCS_DAEMON_PORT` | ✔ | MCSManager Daemon 容器内端口（默认 `24444`，不发布） |
| `EASYBOT_PORT` | ✔ | EasyBot 容器内端口（默认 `8080`） |
| `EASYBOT_ADMIN_PASSWORD` | ✔ | EasyBot 管理后台密码（强密码） |
| `QQBOT_APP_ID` / `QQBOT_CLIENT_SECRET` | ✔（启用 EasyBot 时） | QQ 开放平台凭据 |
| `ENABLE_EASYBOT` | 可选 | 缺省 `true`；`false` 则不启动 EasyBot |
| `ENABLE_WEBMC` | 可选 | 缺省 `false`；`true` 则启动 Web 客户端托管（profile `webmc`） |
| `LAN_WEBMC_PORT` | 可选 | webmc 宿主端口（默认 `18092`） |
| `WEBMC_BIND_ADDR` | 可选 | webmc 宿主端口绑定地址（默认 `127.0.0.1`，只给反代/VPN；局域网直连需设 `0.0.0.0` 并自行限源） |
| `WEBMC_IMAGE` | 可选 | webmc 镜像（默认 `ghcr.io/orzmc/orzmc-webmc:0.2.2`；GHCR 包已 public，可直接 pull） |
| `WEBMC_FRAME_ANCESTORS` / `WEBMC_PUBLIC_BASE_URL` / `WEBMC_DEFAULT_VERSION` / `WEBMC_ACCESS_TOKEN` | 可选 | 外嵌 CSP、API 绝对 URL、默认版本、入口令牌；见 [webmc.md](webmc.md) |
| `WEBMC_SERVER_PRESETS` / `WEBMC_DEFAULT_SERVER` | 可选 | 首页常用服务器地址（逗号分隔）与默认选中服务器；见 [webmc.md](webmc.md) |
| `WEBMC_STREAM_TOKEN` / `WEBMC_LIVE_ENABLED` / `WEBMC_LIVE_PROVIDERS` / `WEBMC_STREAM_ALLOWED_HOSTS` / `WEBMC_STREAM_PACE` | 可选 | webmc 0.2.0+ 的直播推流（全部留空 = 关闭，`/play` 上无直播入口）；见 [webmc.md](webmc.md) §6.1 |
| `LAN_BIND_ADDR` | 可选 | 端口绑定地址（缺省 `0.0.0.0`；`127.0.0.1` 仅本机，ADR-028） |
| `LAN_CIDR` / `ALLOW_EXTRA_CIDRS` | 可选 | 防火墙放行来源（只需 `firewall` 时关心） |
| `MC_TCP_PORTS` / `MC_UDP_PORTS` / `RCON_PORTS` | 可选 | 实例进服端口的防火墙放行清单（仅 `firewall` 使用） |
| `MC_PUBLIC_TCP` / `MC_PUBLIC_UDP` | 可选 | **对公网开放**的游戏端口（缺省空 = 全限源；见 §8 与 [security.md](security.md) §4） |
| `DAEMON_MEMORY_LIMIT` / `DAEMON_NODE_HEAP_MB` | 可选 | daemon 容器/堆上限（缺省 512M / 384） |
| `ENABLE_VELOCITY` | 可选 | 是否用 Velocity 当前端（多服大厅；玩家 Java 端口由代理发布）。缺省 `false`，ADR-036 |
| `ENABLE_EAGLER` | 可选 | 是否接 Eaglercraft Web 客户端。缺省 `false`；实现方式由 `ENABLE_VELOCITY` 派生（`true` → 代理装 EaglerXServer；`false` → 实例挂 EaglerXPaper，不支持 Folia）。见 [eaglercraft-deploy.md](eaglercraft-deploy.md) |
| `EAGLER_MODE` | 已废弃 | 旧三态 `off`/`direct`/`proxy`：两个新开关都没写时才生效（`proxy` → `ENABLE_VELOCITY+ENABLE_EAGLER`），`validate` 提示迁移 |
| `EAGLER_JAVA_PORT` / `EAGLER_BACKEND_PORT` / `EAGLER_WS_PORT` | 可选 | 缺省 `25565` / `25566` / `18444`；`EAGLER_BACKEND_PORT` 只是**单后端**缺省值的来源 |
| `VELOCITY_SERVERS` | 可选 | 多后端列表，逗号分隔。值写 `<端口>`（实例发布到宿主的端口）或 `<主机>:<端口>`（实例与代理同在 `orzmc_default` 时写容器名，如 `lobby=MCSM-aaaaaaaa:25565`，示例）。留空 = 单个 `lobby=EAGLER_BACKEND_PORT` |
| `VELOCITY_TRY` | 可选 | 玩家首次落地顺序（名字须在 `VELOCITY_SERVERS` 里）；留空 = 第一个 |
| `EAGLER_PUBLIC_HOST` | 可选 | 只影响提示文案（如 `dev.jokerhub.cn`）；留空打印占位符，域名可随时换 |
| `EAGLER_PROXY_MEMORY_LIMIT` / `EAGLER_PROXY_HEAP_MB` | 可选 | 代理容器/堆上限（缺省 1024M / 768） |
| `EAGLER_GEYSER` / `EAGLER_GEYSER_TRANSPORT` / `EAGLER_GEYSER_PORT` / `EAGLER_GEYSER_WEBRTC_PORT` | 可选 | 基岩装在谁身上由拓扑派生：有代理 → 代理的 Geyser-Velocity（端口由代理发布）；无代理 → 实例侧 Geyser-Spigot（端口不动）。`EAGLER_GEYSER=false` = 不提供基岩。`TRANSPORT=both`（缺省，兼容老客户端）或 `nethernet`；`WEBRTC_PORT=0` 表示媒体复用主端口（需 nethernet）→ 端口集合缩为一个端口号。缺省 `true` / `both` / `19132` / `19134` |
| `EASYBOT_MEMORY_LIMIT` | 可选 | EasyBot 上限（缺省 512M） |
| `DAEMON_PORTS` | 可选 | 仅 Windows 进程模式实例：daemon `-p` 注入（默认置空） |
| `COMPOSE_FILE_EXTRA` | 可选 | 追加任意路径 compose 文件（空格/逗号分隔） |
| `DOCKER_BACKEND` | 可选 | **Windows 专用**：`desktop`（缺省）或 `wsl`。`wsl` = 容器跑在 WSL 原生 dockerd、compose 转交 WSL 执行——为的是拿回真实玩家源 IP（Desktop 的端口转发会把源地址改写成 `172.18.0.1`）。见 ADR-043 与附录 F |
| `WSL_DISTRO` | 可选 | `DOCKER_BACKEND=wsl` 时的目标发行版（如 `Ubuntu`）；留空 = `wsl.exe` 的默认发行版 |

EasyBot 的可选适配器（Telegram / Discord / 飞书）与微信禁用见 [§7.4](#74-可选平台与微信)。

**插件数据库默认用本地存储**：平台层不内置 MariaDB（ADR-025）。需要 MySQL/MariaDB 时
在 `$DATA_ROOT/compose.site.yaml` 用站点增量加回，升级换包不丢（见
[papermc-template.md](papermc-template.md) 的「插件数据库」一节）。

### 4.2 入口与端口约定

| 入口 | 地址 | 说明 |
|---|---|---|
| 面板 | `http://<LAN_HOST_IP>:<LAN_MCS_WEB_PORT>` | 缺省 18090；登录鉴权 |
| EasyBot 后台 | `http://<LAN_HOST_IP>:<LAN_EASYBOT_PORT>` | 缺省 18091；登录鉴权 |
| 插件 API | `http://easybot:8080` | 仅 `orzmc_default` 内网可达，不对外 |
| PaperMC 实例 | `<LAN_HOST_IP>:<实例端口>` | 由 MCSManager 按实例配置发布（如 25565） |

- 本项目**不使用域名、不配置 TLS**（ADR-027）。需要对外访问时自备反代/VPN，见 §3.3。
- 端口冲突时改 `.env` 的 `LAN_*_PORT` 后 `up` 重建即可。

### 4.3 init 生成的文件与模板

`init` 会生成/补齐这些运行文件（**绝不覆盖已有文件**，`ensure_*` 系列）：

| 文件 | 内容 |
|---|---|
| `$DATA_ROOT/.env` | 由 `templates/env` 生成（`DATA_ROOT` 行按生效值改写） |
| `$DATA_ROOT/compose.site.yaml` | 站点增量模板（`templates/compose.site.yaml`） |
| `$DATA_ROOT/easybot/data/gateway.local.yaml` | EasyBot 本地覆盖（`templates/gateway.local.yaml`；bot 定义**不在这里**） |
| `$DATA_ROOT/easybot/data/bots.yaml` | EasyBot bot 定义（`templates/bots.yaml`；0.0.48 起的唯一真值，ADR-044） |

想用仓库新模板重建某个文件时：先备份/删除旧文件，再 `./orzmc.sh -d <数据目录> init`
（`ensure_*` 永不覆盖已有文件）。

### 4.4 站点增量 `compose.site.yaml`（升级不丢）

`compose.yaml` 是**包内运行时文件**，升级换包（`git pull` 或重下
Release tarball）会整体替换。站点特有增量（如飞书 `FEISHU_*`、额外环境变量、额外挂载）
直接写进包内文件，升级后必丢（表现为「升级后机器人不工作了」）。

官方**站点增量挂载点** `$DATA_ROOT/compose.site.yaml`（`init` 生成模板、绝不覆盖）：
`compose_cmd` 检测到即自动 `-f` 追加，文件在 `$DATA_ROOT` 里随数据备份/迁移，升级换包不丢。
也可用 `.env` 的 `COMPOSE_FILE_EXTRA=`（空格/逗号分隔）追加任意路径的 compose 文件。
合并语义是 Compose 原生 override（同名字段后加载覆盖，`environment` 逐键合并，`volumes` 追加）。
值优先放 `.env`（密钥不入库），site 文件用 `${VAR}` 引用；改完 `validate` → `up` 生效。

例：给 `easybot` 增加飞书适配器（`FEISHU_APP_ID` / `FEISHU_APP_SECRET` 填 `$DATA_ROOT/.env`）：

```yaml
services:
  easybot:
    environment:
      FEISHU_APP_ID: "${FEISHU_APP_ID}"
      FEISHU_APP_SECRET: "${FEISHU_APP_SECRET}"
```

> 模板文件是 `templates/compose.site.yaml`（含注释示例）；也可直接编辑已生成的
> `$DATA_ROOT/compose.site.yaml`。

---

## 5. 日常运维

### 5.1 启停与状态

| 场景 | 命令 |
|---|---|
| 启动平台层 | `./orzmc.sh -d <数据目录> up` |
| 停止 | `./orzmc.sh -d <数据目录> stop` |
| 状态与访问地址 | `./orzmc.sh -d <数据目录> status` |
| 真探协议（面板/端口/TLS/WS/实例） | `./orzmc.sh -d <数据目录> status --probe` |
| 站点层 TLS 声明 | `./orzmc.sh -d <数据目录> site init` / `render` / `apply` / `status` |
| 备份/恢复演练 | `./orzmc.sh -d <数据目录> drill [归档]` |
| 校验配置 | `./orzmc.sh -d <数据目录> validate` |
| 部署自检 | `./orzmc.sh -d <数据目录> doctor` |
| 证书到期 | `./orzmc.sh -d <数据目录> cert [--min-days 21]` |
| 备份 | `./orzmc.sh -d <数据目录> backup [--stop]` |
| 还原 | `./orzmc.sh -d <数据目录> restore <归档> [--force] [--start]` |

`stop` 内部就是 `compose down --remove-orphans`，`status` 打印访问地址后再跑 `compose ps`，
`validate` 跑必需变量检查 + `compose config -q`。看服务日志：
`docker logs -f orzmc-<服务名>`（如 `orzmc-mcsmanager-daemon`）。

### 5.2 改配置

1. 编辑 `$DATA_ROOT/.env`。
2. `./orzmc.sh -d <数据目录> validate` 校验。
3. 让改动生效：`./orzmc.sh -d <数据目录> up`（端口等字段变更会重建容器）。

### 5.3 平台层升级与回滚

`compose.yaml` 里的镜像一律 **digest 锁定**（`image:xxx@sha256:...`）。升级分两步：

```bash
# 1. 拉取并刷新 digest（默认 3 个服务：mcsmanager-web / daemon / easybot）
./update-image-digests.sh
#    指定服务：./update-image-digests.sh easybot
#    easybot 用**发布 tag**（非 latest）：EASYBOT_TAG=0.0.57 ./update-image-digests.sh easybot
#    （上游 `latest` 跟踪 main 分支，不是发布构建）
#    注意：0.0.48 起 bot 定义只在 bots.yaml，升级前先看 §7.6 的迁移步骤。

# 2. 审查改动并提交（回到仓库根目录）
git diff -- compose.yaml
git add compose.yaml && git commit -m "chore: update docker image digests"
git push

# 3. 重新拉起（digest 变了必须重建容器，up -d 会识别并重建）
./orzmc.sh -d <数据目录> stop && ./orzmc.sh -d <数据目录> up
```

**回滚**：`git revert <commit>` 后重新 `up`。升级/回滚**不触碰 `$DATA_ROOT`**，数据不变。

> 🚫 **不要用面板内置的「自助升级」**（10.19+）：它在容器内替换程序文件，偏离 digest 锁定
> （`git revert` 无效）、重建即丢、备份重放会得到不同版本。面板提示有新版本时，记下版本号
> 按上面流程改 digest 即可。

### 5.4 PaperMC 实例版本升级

PaperMC 实例**不在 compose 内**，由 MCSManager 管理；实例的 `updateCommand` 为空 =
**手动升级**。本质是**替换 `server/paper.jar` + 重启实例**（paperclip 结构：`paper.jar`
是启动器，实际服务端 jar 在 `versions/<版本>/`，首次启动自动拉取）。

1. **先备份**（跨版本必做）：面板停止实例 → `backup.sh -d <数据目录> --stop` →
   校验归档含 `world/`。
2. **确认 Java 要求**：Paper 26.2 → Java 25（`eclipse-temurin:25-jre`）；1.21.x → Java 21。
   同代小版本不用动镜像；跨代升 Java 要改 `InstanceConfig/<uuid>.json` 的 `docker.image`，
   按 [§6.5](#65-生命周期与配置持久化)的顺序（先停 daemon → 改 JSON → 再启）。

3. **替换 jar 并重启**（面板文件管理或宿主机目录均可，先停实例）：

   ```bash
   # 实例 cwd 由 MCSManager 面板管理，落 daemon/data/InstanceData/<uuid>/
   SRV=$DATA_ROOT/mcsmanager/daemon/data/InstanceData/<uuid>
   mv "$SRV/paper.jar" "$SRV/paper.jar.bak-$(date +%Y%m%d)"   # 备份旧启动器（回滚用）
   # 从 papermc.io/downloads 下载目标版本的 paperclip jar，命名为 paper.jar 放入 $SRV/
   ```

   在**面板**启动实例（⚠️ 不要 `docker restart MCSM-<uuid>`，会被 daemon 当停止回收）。
   首次启动自动拉取 `versions/<新版本>/`；观察：`Done (Xs)!`、`[OrzMC] EasyBot WebSocket
   认证成功`、世界加载无报错。

4. **跨大版本注意**：
   - **世界格式只前向兼容**：升大版本后旧版通常读不了新世界，升级前那份含 `world/` 的
     备份是唯一降级手段。
   - **插件兼容**：OrzMC 插件 api-version 26.1.2 随 Paper 26.x；换大版本需确认插件版本匹配。
   - **配置兼容**：`server.properties` 与 Paper 的 `config/` 全局配置跨版本可能要求迁移，
     以启动日志为准。

**回滚**：把 `paper.jar.bak-<日期>` 改回 `paper.jar`（或 restore 世界备份）→ 面板重启。
若世界已被新版本写过格式，旧版可能读不了——跨版本前务必先备份。

### 5.5 备份

```bash
./backup.sh -d <数据目录> --stop      # 先停 compose 再打包再拉起（更一致）
./backup.sh -d <数据目录>             # 在线打包（best-effort）
./backup.sh -d <数据目录> --keep 7    # 只保留最近 7 份
./backup.sh -d <数据目录> -o /mnt/backups   # 指定归档目录
```

- 归档**整个 `$DATA_ROOT`**（`.env`、面板/EasyBot 数据、`InstanceData/`），默认落在
  `$(dirname $DATA_ROOT)/orzmc-backups`（避免自我包含），名为 `orzmc-backup-<时间戳>.tar.gz`。
- ⚠️ PaperMC 实例不由 compose 管理：`--stop` 只保证平台层一致，要完全一致的快照请先在
  面板**停止实例**再备份。
- 迁移前基线：面板停实例 → `./orzmc.sh -d <数据目录> backup --stop` → `tar tzf` 确认归档
  含 `world/` 与各密钥文件。

### 5.6 还原

```bash
./orzmc.sh -d <数据目录> restore <归档>              # 还原（也可直接 ./restore.sh）
./orzmc.sh -d <数据目录> restore <归档> --force --start   # 覆盖非空目标并拉起
```

- 目标目录非空时默认拒绝，`--force` 把旧目录移为 `.old-<时间>`（不删除）。
- 归档顶层目录名与目标不一致时默认拒绝，`--force` 解压后改名。
- 还原到**新路径**时自动改写 `.env` 内的 `DATA_ROOT`（迁移核心），并保留
  `.env.bak-restore`。
- 详细迁移流程见[第 10 章](#10-迁移到新主机)。

### 5.7 变更后验收清单

改过 `.env`、拓扑、实例或镜像后，按"能不能跑通"从便宜到贵逐层验：

| 层 | 命令 / 动作 | 通过标准 |
|---|---|---|
| 自检 | `./orzmc.sh -d <数据目录> doctor` | 无 `[FAIL]`（`[WARN]` 逐条确认原因） |
| 配置 | `./orzmc.sh -d <数据目录> validate` | `校验通过`（含 compose 解析、端口冲突、开关组合） |
| 服务 | `./orzmc.sh -d <数据目录> status` | 常驻服务 `running`；玩家入口指向代理（或实例，视拓扑） |
| 端口 | `docker ps` + `./orzmc.sh -d <数据目录> firewall show` | 只有面板/EasyBot 与玩家端口发布；防火墙来源仍是 `LAN_CIDR` |
| 玩家链路 | `bash tests/acceptance_eagler.sh -d <数据目录>` | 三端连通性全绿（Java 状态+登录 / 基岩信令 / Eagler 握手），16 项通过 |
| 玩法 | 真人进服 | 方块交互、背包、聊天、切服（`/server <名字>`）正常 |

前四层可无人值守；第五层必须真人。Eaglercraft 相关的细口径（T1–T12、插件矩阵、
GrimAC 豁免、LoginSecurity 用例）见 [eaglercraft-deploy.md §7](eaglercraft-deploy.md)。

### 5.8 自检与证书检查

两条只读命令，都能直接挂 cron / CI（非 0 退出即异常）：

```bash
./orzmc.sh -d <数据目录> doctor                    # 部署自检
./orzmc.sh -d <数据目录> cert --min-days 21        # 站点层证书到期检查
```

`doctor` 逐项判（唯一写操作是在 `DATA_ROOT` 与备份根各写一个探针文件后立即删除）：

| 分组 | 判什么 | 典型故障 |
|---|---|---|
| 环境 | docker CLI / daemon / compose 插件 / openssl | Windows 上 Docker Desktop 落在会话 0 里起不来 |
| 数据目录 | 存在、可写、`.env` 齐全、`.env` 内 `DATA_ROOT` 与实际一致 | 迁移后 `.env` 残留旧路径 |
| 备份 | 备份根可写、最近归档、磁盘水位 | 单次备份约 4G（5.8G 数据 → 3.9G），空间不足会写坏归档 |
| 运行时 | 容器数、**容器 compose 文件是否指向同一棵程序树**、期望端口是否真发布 | 改了 A 树、容器跑的是 B 树——「两棵树各管一半容器」 |
| 工具链 | `JAVA_HOME` 指向存在 | Eagler 转译/构建失败 |

判定语义：`[FAIL]` 阻断（exit 1），`[WARN]` 需人工确认。容器由**另一棵程序树**启动时只给
`[WARN]`（发布部署时属正常），但若容器**分散在多棵树**下则 `[FAIL]`。

`cert` 读 `$DATA_ROOT/caddy/data` 里 Caddy 自己续期的 `.crt`，打印每个域名的到期日与剩余
天数；任一不足 `--min-days` 即 exit 1。**只读**：

- **不要手工续期**，也不要去删 `caddy/data`——手工介入会打乱 Caddy 的 ACME 状态。
- 站点层属站点自备（ADR-027）：没有 `caddy/data` 时提示「未启用」并正常 exit 0。
- 到期异常时看 `docker logs orzmc-caddy`，多半是 DNS-01 token 失效或 80/443 不可达。

---

### 5.9 站点层 TLS（Caddy 反代）

站点层（公网入口）不再手抄两份文件，而是**由 `.env` 一条声明生成**：

```bash
./orzmc.sh -d <数据目录> site init      # 从现有 Caddyfile 反推 SITE_ROUTES 写进 .env（幂等）
./orzmc.sh -d <数据目录> site render    # 只渲染到 stdout，review 用
./orzmc.sh -d <数据目录> site apply     # 渲染 → 校验 → 备份 → 落盘 → 热重载
./orzmc.sh -d <数据目录> site status    # 声明与落盘是否一致 + 当前已监听路由
```

声明写法（`.env`）：

```bash
SITE_ROUTES="域=上游|选项;域=上游|选项"
# 选项（逗号分隔，可省略整个 |选项）：
#   ws      长连接：写下 flush_interval -1（WS/终端被缓冲就会「连上但没数据」）
#   xrip    写 header_up X-Real-IP {remote_host}（EaglerXServer forward_ip=true 时缺它直接拒连）
#   encode  写 encode zstd gzip
```

本站现网实例（`site init` 自动反推出来的，可直接对照）：

```bash
SITE_ROUTES="mcs.jokerhub.cn=mcsmanager-web:23333|encode,ws;easybot.jokerhub.cn=easybot:8080|encode;dev.jokerhub.cn=orzmc-velocity:25565|ws,xrip;music.jokerhub.cn=host.docker.internal:8080|encode"
```

`site apply` 做的事与护栏：

1. 缺 `CF_DNS_API_TOKEN` / `ACME_EMAIL` / `SITE_ROUTES` 直接拒绝（空 `ACME_EMAIL` 会让 caddy
   报一句看起来像语法错的错：`wrong argument count ... after 'email'`）。
2. 渲染结果先过 `caddy adapt` 校验，**失败不落盘**。
3. 落盘前把旧文件存成 `Caddyfile.bak-<时间>`。
4. 容器在跑就 `caddy reload`（热重载，连接不中断）；reload 失败自动回滚到上一份。
5. `compose.site.yaml` 只重写 `# >>> orzmc:site:caddy` 与 `# <<< orzmc:site:caddy` 之间的区块；
   其它站点增量（`velocity.dns`、`easybot.environment` 的 `FEISHU_*`）不碰。
   早期手写的 `caddy:` 服务块（无标记）会被**就地替换**，不会产生重复 key。

拓扑与不变量：

- 运营商封的是**外网** 443；宿主内网 443 照常。`caddy` 发布 `"443:443"`，公网入口由路由器
  外网高位端口 → 宿主 443。玩家地址形如 `wss://dev.<域名>:<高位端口>/`。
- 证书用 Let's Encrypt **DNS-01**（Cloudflare Token 只需 `Zone:DNS:Edit`），不依赖入站 80/443。
- 传播检查用公共解析器（`resolvers 1.1.1.1 8.8.8.8`）+ 放宽等待（`propagation_timeout 5m` /
  `propagation_delay 15s`）：本机/WSL 上游解析器会把「TXT 还没出现」的 NXDOMAIN 按 SOA minimum
  （Cloudflare 1800s）负缓存，默认 2 分钟超时内必然查不到 → `timed out waiting for record to fully propagate`。
- **不要**手改 `$DATA_ROOT/site/Caddyfile`（下次 apply 会覆盖；改 `.env` 后重跑 apply）。
- **不要**手工续期、不要删 `$DATA_ROOT/caddy/data`（ACME 状态在里面）。
- 域名 502 = Caddy 在、上游没起；`000` = 证书或 Caddy 本身有问题；先看 `docker logs orzmc-caddy`。

### 5.10 真探协议（status --probe）

`docker ps` 说 `Up` 不等于「玩家能连」。加 `--probe` 会按真实协议打一遍：

```bash
./orzmc.sh -d <数据目录> status --probe
```

| 探测项 | 手段 | 判定 |
|---|---|---|
| MCSM 面板 / EasyBot | HTTP 到 `127.0.0.1:<端口>` | 200/30x 为 OK |
| Velocity / Geyser | `TCP 127.0.0.1:25565` / `:19132` | 连上为 OK |
| 各站点域 | `curl -k --resolve <域>:443:127.0.0.1` | 200–4xx OK；**502 说明上游没起**；000 说明 TLS/Caddy 有问题 |
| Web 客户端 | 向 `ws` 路由域发 WebSocket Upgrade | 101 OK；4xx WARN（反代与上游都通，握手被上游拒）；502 FAIL |
| 实例进程 | daemon 内 `ps | grep java` | >0 OK；0 为 WARN（面板里没点启动） |

判定分层：回环是硬指标（FAIL 阻断、exit 1）；「经 LAN IP」的探测只给 WARN —— Windows 上宿主
连自己的 LAN IP 常被防火墙/路由挡住，不代表局域网真的进不来。UDP 19132 不探（RakNet 需构造
握手包），基岩侧交给实例验收。

---

### 5.11 备份/恢复演练（drill）

备份成功 ≠ 能还原。`drill` 每天跟着备份跑一次，把「这份归档到底能不能用」变成可判定的结论：

```bash
./orzmc.sh -d <数据目录> drill                    # 取备份目录里最新归档
./orzmc.sh -d <数据目录> drill <归档>              # 指定归档
./orzmc.sh -d <数据目录> drill --keep-restore      # 核对完不删现场
```

它做四件事：

1. **还原到数据目录之外**的演练根（默认 `<备份目录的父目录>/orzmc-drills/drill-<时间>/orzmc`，
   可用 `.env` 的 `DRILL_ROOT` 覆盖）——生产数据一个字节都不碰。
2. 复用正式 `restore.sh`（含顶层目录名校验、`DATA_ROOT` 改写）。
3. **三项核对**：
   - 条目数：归档成员数 vs 还原文件数（还原会多一个 `.env.bak-restore`，允许 +1）
   - 关键文件 md5：`server.properties` / `velocity.toml` / `forwarding.secret` / `level.dat` /
     `ops.json` / `eula.txt` 取样，**md5 从归档重新解压出的副本比**（不走 `restore.sh` 的还原树），
     这样才算真校验——全部成员**一次**提取到临时目录，不是每个成员各扫一遍归档
   - `DATA_ROOT` 已改写到演练路径（否则还原副本仍指向生产目录）
4. 默认删掉还原出来的临时树，只留结论；任何一项不符就 `exit 1`，可直接挂在 cron 里报警。

空间：需要约归档体积的 2 倍（实测 3.9G 归档 → 5.9G 还原），不够会先拒绝，不会写满盘。

耗时：归档只做 **3 次顺序读**——列目录 1 次、`restore.sh` 还原 1 次、关键成员提取 1 次
（5.6G 归档实测约 13 分钟，其中还原 6–7 分钟、两次解压扫描各约 1 分钟、删现场 3 分钟）。
旧实现按成员逐个 `tar -xzf -O` 取 md5，5.6G 归档会被整读 10 遍，实测算到 31 分钟。

日常定时任务（备份 + 演练连跑）：

```cron
0 4 * * *  cd <程序目录> && ./orzmc.sh -d <数据目录> backup --keep 1
30 5 * * * cd <程序目录> && ./orzmc.sh -d <数据目录> drill
```

---

### 5.12 代理（Velocity）维护 —— 面板实例，不走 compose

ADR-040 起 Velocity 是 MCSM 面板里的 Docker 实例（容器名固定 `orzmc-velocity`），
`up/stop/restart` **不碰它**；改版本、换插件都在面板里做。

| 想做什么 | 怎么做 |
|---|---|
| 换 Velocity / paper / folia 核心版本 | 面板文件管理把官方 jar（`velocity-<ver>-<build>.jar` / `paper-…` / `folia-…`）传到实例目录 → 重启实例；`start.sh` 自动选版本最高，换版本不用改启动命令（旧 jar 留着回滚） |
| 换 EaglerXServer / Geyser 插件 | 传 jar 到实例目录 `plugins/` → 重启实例 |
| 改 `velocity.toml` | 面板文件管理直接改 → 重启实例（`up` 只在文件缺失时渲染，不会覆盖） |
| 看日志 | 实例控制台 / 实例目录 `logs/latest.log` |
| 开机自启 | 实例 `eventTask.autoStart=true`（已在实例里配好）；这是 daemon 拉起，不是 Docker restart policy |

代理数据目录 = 面板实例目录 `InstanceData/<uuid>/`（容器内 `/server`，内含 jar、`plugins/`、
`velocity.toml`、`forwarding.secret`、`logs/`）。`lib/eagler.sh` 会自动探测该目录；
`.env` 的 `VELOCITY_DIR=` 可显式覆盖（多实例时用）。

端口由实例映射发布：`25565:25565/tcp`、`19132:19132/tcp`、`19132:19132/udp`；
不要再在 compose 里加 `velocity` 服务，否则会和实例抢端口。

## 6. PaperMC 实例

PaperMC 实例**不是** `compose.yaml` 的常驻服务，而是在 MCSManager 面板里创建的
**实例**，由 MCSManager Daemon 管理，生命周期与平台层解耦。好处：加第二个服不用改
编排；实例数据落 `$DATA_ROOT/mcsmanager/daemon/data/InstanceData/<uuid>/`，随整体数据
一起备份/迁移。

### 6.1 首次登录与建管理员

1. 打开面板入口：`http://<LAN_HOST_IP>:<LAN_MCS_WEB_PORT>`（缺省 18090）。
2. 首次进入按引导**创建管理员账号**（MCSManager 默认初始密码在面板提示中，首次登录
   强制改密）。
3. 登录后进入「实例列表」首页。

### 6.2 添加节点

MCSManager 需要把 **daemon** 作为"节点"接入 Web 端：

1. 面板 → **节点管理** → **添加节点**。
2. 地址（`ip` + `port`）固定为 `ws://mcsmanager-daemon` / `24444`
   （详见 §6.3；面板中转模式下浏览器不需要直连 daemon）。
3. **daemon key** 在 `$DATA_ROOT/mcsmanager/daemon/data/Config/global.json` 的 `key`
   字段（权限 600，属最高权限密钥，不要外泄）。
4. 保存后节点应显示 `connected`（已连接）。

### 6.3 节点连接地址（一条规则，ADR-026）

节点的「连接地址」被**面板服务端**用来连 daemon。自 MCSManager 10.22 + 本项目 ADR-026 起，
**所有平台都填同一个地址**：

| 字段 | 值 |
|---|---|
| `ip` | `ws://mcsmanager-daemon` |
| `port` | `24444` |

原理：10.22 的「面板中转数据模式」（`SystemConfig.dataPlane=proxy`，**新装默认**）由面板
代理下载/上传（浏览器只拿面板签发的短时 token），终端/控制台的 `POST /stream_channel`
返回**面板自己的地址 + token**。所以节点地址只被面板服务端使用，浏览器无需解析 daemon。
收益：daemon 端口不发布、局域网只有两个入口，三平台/终端行为一致（历史的多档地址表已作废，见 ADR-026）。

**旧部署一次性动作**（新装跳过）：面板配置里没有 `dataPlane` 键时按 direct 处理，
需要手工切换（面板退出会回写配置，必须停机改）：

```bash
docker stop orzmc-mcsmanager-web
# 编辑 $DATA_ROOT/mcsmanager/web/data/SystemConfig/config.json，加/改 "dataPlane": "proxy"
docker start orzmc-mcsmanager-web
```

改完后把节点地址改成上表的值（或删掉节点重新添加）。`./orzmc.sh -d <数据目录> init` 会检测并提示
（`warn_legacy_data_plane`），不会自动改你的运行数据。

daemon 全部业务路由仍要求 daemon key 鉴权，无 key 无权限——这是有意的安全边界；
key 在 `$DATA_ROOT/mcsmanager/daemon/data/Config/global.json`，权限 600，永不入库。

### 6.4 创建实例

面板 → 节点 → **创建实例** → 类型选 `Minecraft Java`。完整字段参考
[`docs/papermc-template.md`](papermc-template.md)。以下是实测最容易踩的坑：

| 注意点 | 正确做法 | 说明 |
|---|---|---|
| 端口映射 | `docker.ports` 填**字符串数组** `["25566:25566/tcp"]` | 不要用对象数组，否则启动报"开放端口配置有误" |
| 内存单位 | `docker.memory: 4096`（= 4G，**MB 单位**） | 填字节值会让容器内存配额错乱 |
| 日志乱码 | `terminalOption.pty: true` | 非 pty 时 stdout/stderr 双路复用错位，每行首字符乱码（如 `D[10:52...`） |
| 插件连 EasyBot | 网络挂 **`orzmc_default`** | 实例与 easybot 同网，插件才能内网直连 `http://easybot:8080` |
| macOS 属主 | 实例目录 `chown` 给**你自己的宿主用户**（`sudo chown -R <宿主用户>:staff <instance-dir>`） | macOS 容器内 uid 检查通过但写盘走宿主用户，`1000:1000` 会写盘失败 |
| Linux 属主 | 保持 `runAs 1000:1000` | Linux 无 macOS 问题 |
| 镜像 | 建议 digest 锁定（如 `eclipse-temurin:25-jre` 对应 Paper 26.2） | 避免无意升级；模板建议用固定 tag |

字段速记：运行方式 `docker`、工作目录 `/server`、镜像拉取策略 `IfNotPresent`、
重启策略 `unless-stopped`、Ready 关键字 `Done`、编码 `utf8`、启动命令
`java -XX:+UseG1GC -XX:+ParallelRefProcEnabled -Xms<堆> -Xmx<堆> -jar paper.jar --nogui`
（`<堆>` 与 `docker.memory` 一致，按在线人数定，见附录 E）。

### 6.5 生命周期与配置持久化

#### 实例启停：一律走面板

- 面板内可对实例：**启动 / 停止 / 重启 / 控制台 / 文件管理 / 配置编辑**。生命周期一律
  走面板（或 daemon API），**不要**直接 `docker restart MCSM-<uuid>`——会被 daemon 当作
  停止而回收容器。
- 平台层 `stop`/`up` 只影响 web/daemon 等平台容器；**实例不随之启停**（实例由 daemon
  启动时按 `autoStart` 决定是否拉起，见下）。

#### 实例配置的权威来源是 daemon 内存（不是磁盘）

`daemon/data/InstanceConfig/<uuid>.json` 看起来像配置文件，实际是 **daemon 启动时读入
内存、并在状态变化/退出时把内存副本刷回磁盘** 的缓存：

- **运行中直接改 JSON 会被回写覆盖**（实测约 5 分钟后被刷回原值），静默无效；
- **先改 JSON 再 `docker restart daemon` 也会丢**——daemon 退出时会把内存副本刷回磁盘，
  覆盖你刚写的改动；只停**实例**（`docker stop MCSM-<uuid>`）同样不够，daemon 仍在内存
  里持有旧配置。

正确顺序是**先停 daemon，再改文件，再启 daemon**（启动时以磁盘为准）：

```bash
# 1. 面板停止相关实例（避免运行中的实例被 daemon 关闭时回写）
# 2. 停 daemon 容器（三平台容器同名；Windows 下也是 docker run 创建的同一容器名）
docker stop orzmc-mcsmanager-daemon
# 3. 编辑 $DATA_ROOT/mcsmanager/daemon/data/InstanceConfig/<uuid>.json
# 4. 启动 daemon（此时以磁盘内容为准）
docker start orzmc-mcsmanager-daemon
# 5. 面板按需启动实例
```

> 关键点：`docker stop` 的刷盘发生在**编辑之前**，所以磁盘改动不会被覆盖。

#### `autoStart` / `autoRestart` 语义（互不相关）

| 字段 | 含义 | 触发时机 |
|---|---|---|
| `eventTask.autoStart` | **daemon 启动时**是否自动拉起该实例 | daemon 容器启动 / 重启时 |
| `eventTask.autoRestart` | 实例进程**异常退出**时 daemon 是否自动重启它 | 实例崩溃 / 被 OOM kill 等 |

- 两者**相互独立**：`autoStart=true` 不会让实例崩溃后自动重启，`autoRestart=true` 也不会
  在 daemon 启动时拉起实例。
- **实例「上次是运行/停止」不做持久化**：重启后的行为由上述开关与当前内存态决定，因此
  同一份配置在不同实例上观察到不同行为（一个被拉起、一个没有）属预期，不是 bug。
- 想完全**手动启停**（不跟随 daemon/宿主重启自动起来）：把该实例的 `autoStart` 与
  `autoRestart` 都置为 `false`，再按上面的「停 daemon → 改 → 启 daemon」流程生效。

> 面板开关的 tooltip 目前只显示名称，语义以上表为准。

---

## 7. EasyBot

EasyBot 是统一 IM 网关：QQ 走 **QQ 开放平台**官方 bot 凭据（`.env` 的
`QQBOT_APP_ID` / `QQBOT_CLIENT_SECRET`），不是个人账号扫码登录。

**插件怎么连**：PaperMC 实例挂 `orzmc_default` 网络（创建实例时设置，见 §6.4），
插件直连 `http://easybot:8080`（REST + WS 同端口，内网无 TLS）。不存在 `easybot-api`
公网域名，也不需要对公网暴露。

### 7.1 后台初始化与密钥

1. 打开 `http://<LAN_HOST_IP>:<LAN_EASYBOT_PORT>`，用 `.env` 的 `EASYBOT_ADMIN_PASSWORD` 登录/初始化。
2. **API 密钥** → 创建**客服类**密钥（`sk-xxxx…`），填进插件 `api_key`。
3. **会话管理** → 为各平台建会话，复制**会话 key**（如 `qq:conv_xxxx`）填进插件。
   注意：这是 EasyBot 分配的会话 key，**不是**平台原生 ID（QQ 群号等）。
4. **Bots 页**：确认 QQ bot 已连接（`id`/`platform` 均为 `qq`，定义在
   `$DATA_ROOT/easybot/data/bots.yaml`，`init` 生成，见 §7.6）；改 App ID / 增删平台都在这一页。
5. 确认适配器在线：`docker exec orzmc-easybot easybot doctor`，或日志出现 `QQ Gateway ready`。

### 7.2 插件 `easybot.yml`

面板 → 实例 → 文件管理 → `plugins/OrzMC/easybot.yml`（密钥，勿入库）：

```yaml
api_server: 'http://easybot:8080'
ws_server: 'ws://easybot:8080'
api_key: 'sk-xxxxxxxxxxxxxxxx'        # 客服类 API Key
platforms:
  qq:
    enabled: true
    admin_group: 'qq:conv_xxxxxxxx'   # 管理群会话 key
    player_group: ''                  # 玩家群（留空降级 admin_group）
    admin_dm: 'qq:conv_yyyyyyyy'      # 管理员私聊会话 key
```

### 7.3 验证与 403 排查

- 实例日志 `[OrzMC] EasyBot WebSocket 认证成功`；EasyBot 日志 `POST /api/v1/messages/batch-send status=200`。
- 健康检查：`curl -s http://<LAN_HOST_IP>:<LAN_EASYBOT_PORT>/api/v1/live` 应返回 200。
- 发消息 **403** = 两层授权缺一：① API key 的 `permissions` 需含 `messagessend`
  （+`websocketconnect`）；② `target_grants` 里该 key 的 `subject_id` 对目标
  `platform+chat_id` 有 `messages:send` 授权。

### 7.4 可选平台与微信

- **bot 定义只在 `bots.yaml`**（`$DATA_ROOT/easybot/data/bots.yaml`，`init` 生成，见 §7.6）：
  EasyBot ≥0.0.48 不再「设了凭据环境变量就自动启用」；`gateway.yaml` / `gateway.local.yaml`
  里出现 `adapters:` 段会**拒绝启动**（`./orzmc.sh validate` 会提前拦下并给出修法）。
- **加平台**：变量值写 `$DATA_ROOT/.env`，在 `$DATA_ROOT/compose.site.yaml` 的
  `easybot.environment` 里引用（**不要改包内 `compose.yaml`**，升级换包会丢，见 §4.4）：
  `TELEGRAM_BOT_TOKEN`、`DISCORD_BOT_TOKEN`、`FEISHU_APP_ID` + `FEISHU_APP_SECRET`。
  然后在后台「Bots」页新建 bot（飞书 / QQ 要填 App ID；保存即生效），或手写 `bots.yaml`
  用 `${VAR}` 引用凭据。
- **微信（个人号，扫码登录）**仍是 **opt-in**，但不再写 `adapters`：在「Bots」页新建
  `platform: wechat` 的 bot → 行内点「扫码登录」，二维码直接显示在页面上（无头部署仍可用
  终端日志里的二维码）。不需要就只有不建，没有任何覆盖项要写。

### 7.5 运维注意

- **不要用外部 `sqlite3` 读运行中的 `gateway.db`**（WAL 并发 → `SQLITE_CORRUPT` code 11）。
  日常查询走后台/API；需要直连时先停网关让 SQLite 正常关库。
- EasyBot 上限刻意保持紧（`EASYBOT_MEMORY_LIMIT`，缺省 512M，ADR-024）：放大只会让内存回归更晚暴露。
- 自检：`docker exec orzmc-easybot easybot doctor`（配置/权限/`bots.yaml`/凭据/端口/ulimit）。
- 存储 schema（≥0.0.48 为 v5）**只前向迁移**：升降级前先备份 `$DATA_ROOT/easybot`。

### 7.6 从 EasyBot ≤0.0.47 升级（一次性迁移）

0.0.48 起 bot 定义从 `adapters:` 段搬到 `bots.yaml`，**旧 `adapters:` 段会导致拒绝启动**：

1. **停服并备份**（schema v4 → v5 只前向迁移，回滚要还原备份）：

   ```bash
   ./orzmc.sh -d <数据目录> stop
   tar -C <数据目录> -czf easybot-data-$(date +%Y%m%d).tar.gz easybot
   ```

2. **删掉** `<数据目录>/easybot/data/gateway.local.yaml` 里的 `adapters:` 段（其余覆盖项保留）。
3. **升级镜像**（§5.3）后 `./orzmc.sh -d <数据目录> up`：`init` 会按 `.env` 的 `QQBOT_APP_ID`
   生成 `bots.yaml`（`qq` bot，`token: ${QQ_CLIENT_SECRET}`，App ID 已填）；`up` 随后会在
   **容器内**把它改成 `0600` / 属主 `10001`（EasyBot 0.0.48+ 强校验，宿主侧改不动，ADR-045）。
4. **核对**：后台「Bots」页该 bot 显示已连接；`easybot doctor` 无错；实例日志
   `[OrzMC] EasyBot WebSocket 认证成功`。
5. 以前开过**微信**的，在「Bots」页新建 `platform: wechat` 的 bot 后扫码；旧 `adapters`
   里的 `enabled: false` 之类不用迁移。

> 单 bot 部署的 `bot_id` 仍是 `qq`，插件 `easybot.yml` 的会话 key / target（`qq:<chatId>`）
> **不需要改**。若曾手工升过 0.0.48+ 且 `bots.yaml` 由上游自动生成（缺 `extra.app_id`），
> 用 `easybot bots set qq --app-id <AppID>` 或「Bots」页补上。
>
> **Windows/WSL 额外一步**：`$DATA_ROOT` 在 WSL 里是 9p 挂载，宿主 `chmod` 无效。先在
> `/etc/wsl.conf` 写 `[automount] options="metadata,umask=0,fmask=0"` 并 `wsl --shutdown`
> （会重启 dockerd 与容器），否则 `bots.yaml` 永远拿不到 0600，EasyBot 会以
> `bots.yaml must not grant group or other permissions` 拒绝启动（详见附录 F）。

---

## 8. 安全基线

| 对象 | 位置 | 处理 |
|---|---|---|
| 全部环境变量 + 密钥 | `$DATA_ROOT/.env` | 权限 600，**永不入库** |
| daemon key | `$DATA_ROOT/mcsmanager/daemon/data/Config/global.json` | 等同最高权限（daemon 可管理宿主机 Docker）；600、随备份、永不入库 |
| EasyBot API key / 会话 key | 插件 `easybot.yml` | 密钥，不入库 |

- **暴露面只有 2 个 HTTP 端口**（面板 / EasyBot，均有口令登录），daemon 端口不发布；
  明文 HTTP **仅限可信局域网**。对外访问必须自备 TLS 反代或 VPN（§3.3）。
- **默认限源三层**（ADR-028）：`LAN_BIND_ADDR`（绑定地址）+ `LAN_CIDR`（防火墙来源）+
  daemon 不发布。落地 `./orzmc.sh firewall apply`，自检 `./orzmc.sh firewall show`。
  设计、三档配置与常见误配见 [security.md](security.md)。
- **公网游戏端口是第二类有意 `Any`**（可选）：只有写进 `.env` 的 `MC_PUBLIC_TCP` /
  `MC_PUBLIC_UDP` 才会由 `firewall apply` 生成 `OrzMC-MC-Public-*`；`RCON` 永不进这两个清单。
  端口清单、路由器转发与风险见 [security.md](security.md) §4。
- **可信边界**：daemon 挂 `/var/run/docker.sock`，宿主机必须视为可信环境。
- **git 卫生**：`.env`、`.local-data/`、`.local-backups/` 已在 `.gitignore`，勿 `git add -f`。

---

## 9. 故障排查

> 通用诊断顺序：`./orzmc.sh -d <数据目录> status`（看服务状态）→ `validate`（看配置）
> → `docker logs orzmc-<服务名>`（看日志）。

| 症状 | 原因 | 解决 |
|---|---|---|
| 面板/后台打不开 | 服务没起 / 端口未发布 / 防火墙拦截 / 用错了 IP | `./orzmc.sh -d <数据目录> status` 看服务；`docker ps` 核对宿主端口；确认访问的是 `LAN_HOST_IP` 而非 `localhost`（手机/别的机器）；检查 Windows 防火墙入站规则 |
| 实例日志每行首字符乱码 | `terminalOption.pty: false` | 按[第 6.4 节](#64-创建实例)开启 pty 后重启 |
| 插件发消息 403 | key 缺 `messagessend` 权限，或会话未授权 | 按 [§7.3](#73-验证与-403-排查) 两层检查 |
| EasyBot 报 `SQLITE_CORRUPT`（code 11） | 用外部 `sqlite3` CLI 读了运行中的 `gateway.db`（WAL 并发） | **勿用外部 sqlite3 读活跃库**；停网关正常关库 checkpoint 后可无损恢复；日常查询走后台/API |
| 实例容器"消失" | 直接 `docker restart MCSM-<uuid>` 被 daemon 当作停止并回收 | 实例生命周期一律走面板/daemon API |
| 玩家进不去 `25565` | 实例未启动 / 端口映射错 / `online-mode` 阻挡 | 面板启动实例；核对 `docker.ports`；离线服把 `server.properties` 的 `online-mode` 设 `false` |
| 局域网能连、域名/公网连不上 | 防火墙只放行 `LAN_CIDR`；或路由器未转发该端口 | `.env` 配 `MC_PUBLIC_TCP` / `MC_PUBLIC_UDP` 后 `firewall apply`；核对路由器转发（TCP/UDP 都要） |
| 改了实例 JSON 又回退 | 实例运行中直接改被内存副本覆盖；先改后 `docker restart` 也会被退出刷盘覆盖 | 按[第 6.5 节](#65-生命周期与配置持久化)正确顺序：**停 daemon → 改 → 启 daemon** |
| **局域网直连正常、域名连上几秒/几十秒就断**（客户端 `Connection reset by peer` / Eaglercraft `1006`，服务端只有 `lost connection: Disconnected`、无踢人原因） | 客户端侧的**系统代理 / TUN**（Clash、Mihomo 等）把自家域名送进用户态转发（甚至送出国再绕回家宽回绕），长连接在突发流量下被 RST；服务端无辜 | **首选**：路由器加本地 DNS（`<域名> → LAN_HOST_IP`），局域网设备连 TUN 都不碰；这台机器还要用域名时，在客户端代理加 `dns.nameserver-policy: '+.<域名>': <路由器IP>`（`dns-hijack: any:53` 会截走路由器答案）。**兜底**：`DOMAIN-SUFFIX,<你的域名>,DIRECT` + `dns.fake-ip-filter: '+.<域名>'`。诊断：`Get-NetTCPConnection -RemotePort 25565` 看对端是 WAN IP 还是代理节点 |
---

## 10. 迁移到新主机

整服迁移 = **运行时**（仓库）与**数据**（`$DATA_ROOT`）分开搬：新机装好运行时后，
`restore.sh` 还原数据目录即可。

### 10.1 分步流程

```bash
# 源机：
# 1. 先在 MCSManager 面板停止所有 PaperMC 实例（保证世界一致快照）
# 2. 备份（含数据目录与密钥）
./backup.sh -d <数据目录> --stop
# 3. 拷贝归档到新机（scp / U 盘 / 对象存储均可）

# 新机：
# 4. 装好 docker + git，克隆本仓库（运行时）
git clone <你的仓库地址> orzmc-deploy && cd orzmc-deploy
# 5. 还原到目标目录（覆盖非空目标用 --force，想还原后直接拉起加 --start）
./restore.sh -d <数据目录> <归档> --force --start
# 6. 校验：validate → 面板与 EasyBot 可访问 → 面板内启动实例
```

### 10.2 差异清单（迁移注意）

| 项 | 说明 |
|---|---|
| **建议同路径** | 实例 `InstanceConfig/*.json` 的 `cwd` 是**绝对路径**，`restore.sh` 只改写 `.env` 的 `DATA_ROOT`，不改写 `cwd`。**新机建议用与源机相同的 `DATA_ROOT` 路径**，否则需手动改实例 `cwd` |
| macOS → Linux | 实例目录属主改为 `chown -R 1000:1000 $DATA_ROOT/mcsmanager/daemon/data/InstanceData`（Linux 容器内 uid 写盘）；反之 Linux → macOS 改为宿主用户属主（ADR-006） |
| 实例自启 | `eventTask.autoStart` 默认 `false`，还原后需在面板手动启动实例 |
| 实例镜像 | `eclipse-temurin:25-jre` 等实例镜像是 **tag 不是 digest**，新机需 `docker pull` |
| 平台层镜像 | `compose.yaml` 已 digest 锁定，还原后 `up` 自动拉取 |

备份/还原命令细节见[第 5.5 / 5.6 节](#55-备份)。

---

## 附录 A 命令速查

| 场景 | 命令 |
|---|---|
| 初始化目录/env | `./orzmc.sh -d <数据目录> init` |
| 启动平台层 | `./orzmc.sh -d <数据目录> up` |
| 停止 | `./orzmc.sh -d <数据目录> stop` |
| 状态与访问地址 | `./orzmc.sh -d <数据目录> status` |
| 校验配置 | `./orzmc.sh -d <数据目录> validate` |
| 部署自检 | `./orzmc.sh -d <数据目录> doctor` |
| 证书到期检查 | `./orzmc.sh -d <数据目录> cert [--min-days N]` |
| 备份数据 | `./orzmc.sh -d <数据目录> backup [--stop] [--keep N]` |
| 还原/迁移 | `./orzmc.sh -d <数据目录> restore <归档> [--force] [--start]` |
| 打印 DATA_ROOT | `./orzmc.sh -d <数据目录> print-root` |
| 刷新镜像 digest | `./update-image-digests.sh [服务]` |
| 防火墙收敛 | `./orzmc.sh -d <数据目录> firewall show` / `apply` |

- `<数据目录>` **无默认值**，必须用 `-d` 或 `ORZMC_DATA_ROOT` 指定（见 [§4.1](#41-data_root-与-env)）。
- 非 Windows 平台的 `firewall apply` 需 root/管理员（Linux 走 `ufw`，macOS 只打印 `pf` 规则）。

## 附录 B 端口约定

| 端口 | 用途 | 说明 |
|---|---|---|
| `18090` / `18091` | 宿主发布端口：面板 / EasyBot | `LAN_*_PORT` 可覆盖 |
| `24444` | MCSManager Daemon | 容器内端口，不发布到宿主；面板服务端经内网名 `mcsmanager-daemon` 连接，浏览器数据面走面板中转（ADR-026） |
| `23333` | MCSManager Web | 容器内端口（宿主经 `LAN_MCS_WEB_PORT` 映射） |
| `8080` | EasyBot | 容器内端口（宿主经 `LAN_EASYBOT_PORT` 映射）；插件内网直连 |
| `25565` / `25566` | Java 版（Paper / Folia） | TCP，由 MCSManager 实例映射；公网直连需 `MC_PUBLIC_TCP` + 路由器转发 |
| `19132` / `19133` | 基岩版 Geyser | UDP（RakNet）+ TCP（NetherNet 信令）；公网需 `MC_PUBLIC_UDP` / `MC_PUBLIC_TCP` |
| `19134` / `19135` | 基岩 NetherNet 媒体（WebRTC） | UDP；同上 |
| `24454` | Simple Voice Chat（可选） | UDP；先在实例端口映射里加 `24454:24454/udp` |
| `25575` / `25576` | RCON（可选） | 仅局域网，**永不公网** |
| `19132`（+ 可选 `19134`） | 基岩（`ENABLE_VELOCITY=true` 时由代理 Geyser 发布） | TCP 信令 + UDP 媒体；`EAGLER_GEYSER_WEBRTC_PORT=0` 时媒体复用 `19132/UDP`，不再需要 `19134` |
| `18444` | Eaglercraft WSS（可选，`ENABLE_EAGLER=true`） | 站点自备 TLS 反代端口（Caddy `8443`）；公网需路由器转发 + 站点 TLS 防火墙规则，**不要**写进 `MC_PUBLIC_TCP` |

> 除上面两个 `LAN_*_PORT` 源站端口外，其余端口都不发布到宿主（仅容器网络内可达）。
> PaperMC 实例端口由 MCSManager 按实例配置发布，供局域网玩家直连。

## 附录 C DATA_ROOT 目录树

```text
$DATA_ROOT/                        # 全部配置与数据（随备份整体迁移）
├── .env                           # 环境变量 + 密钥（权限收紧）
├── compose.site.yaml              # 站点增量 override（升级换包不丢）
├── mcsmanager/
│   ├── web/{data,logs}
│   └── daemon/
│       ├── data/Config/global.json    # daemon key（密钥）
│       ├── data/InstanceData/<uuid>/  # 面板创建的实例数据（cwd，含 world/plugins/...）
│       └── logs/
├── easybot/
│   └── data/                      # gateway.db / bots.yaml（bot 定义）/ gateway.local.yaml、secrets/、bots/
└── eagler/                        # 任一前端开关为 true 才有（ADR-036）
    ├── proxy/                     # 旧位置（ADR-040 起代理数据迁到 mcsmanager/daemon/data/InstanceData/<uuid>/）
    ├── jars/                      # direct 模式：EaglerXPaper-<版本>.jar
    ├── instance-setup.md          # 实例侧待办（每次 up 刷新，含转发密钥）
    └── caddy-eagler.snippet       # 站点反代片段（TLS 归站点自备）
```

> ADR-025/027 之前的旧部署可能还留有 `database/`、`status/`、`caddy/`、`cloudflared/`，
> 确认不再需要后可删除（`cloudflared/` 内含隧道凭据，属密钥，先归档再删）。

## 附录 D 服务与镜像

| 服务 | 容器名 | 说明 | 镜像（digest 锁定） |
|---|---|---|---|
| `mcsmanager-web` | `orzmc-mcsmanager-web` | 常驻，宿主 `LAN_MCS_WEB_PORT` | `githubyumao/mcsmanager-web` |
| `mcsmanager-daemon` | `orzmc-mcsmanager-daemon` | 常驻 | `githubyumao/mcsmanager-daemon` |
| `easybot` | `orzmc-easybot` | 可选（`ENABLE_EASYBOT`），宿主 `LAN_EASYBOT_PORT` | `ghcr.io/easyindie/easybot` |
| `webmc` | `orzmc-webmc` | 可选（`ENABLE_WEBMC`），宿主 `WEBMC_BIND_ADDR`:`LAN_WEBMC_PORT`（默认只绑 `127.0.0.1`，对外走反代）；镜像不含客户端 | `ghcr.io/orzmc/orzmc-webmc` |

镜像版本以 `compose.yaml` 中的 `image:xxx@sha256:...` 为准；刷新用
`update-image-digests.sh`（三个服务的镜像映射只在该脚本一处维护）。

## 附录 E 硬件选型（按在线人数）

平台层（web/daemon/easybot）实测约 **0.2–0.3 GB / 1 核**且不随玩家数变化，资源大头是
PaperMC 实例本身。下表按**同时在线**（不是注册数）：

| 同时在线 | CPU | 整机内存 | SSD | 上行* | 单实例判断 |
|---|---|---|---|---|---|
| 20 | 2 核 / ≥3.5 GHz | 8 GB | 20 GB | 20–40 Mbps | 轻松 |
| 50 | 4 核 / ≥4 GHz | 12–16 GB | 40 GB | 50–100 Mbps | 可行（预生成 + 视距 ≤8） |
| 100 | 6–8 核 / 顶级单核 | 16–24 GB | 100 GB | 100–200 Mbps | 单实例临界，必须调优 |
| 150+ | 8–12 核 | 24–32 GB | 150 GB | 150–300 Mbps | 吃力，建议 hub + 多实例 |

\* 公网进服时的持续上行；局域网直连 25565 时千兆局域网足够。

估算与调优：`堆内存 ≈ 同时在线 × 0.15–0.2 GB`，整机 ≈ 堆 + 0.3G（平台）+ 2G（系统）。
三个杠杆按收益排序：**视距 10→6**（负载 −40%+）、**预生成世界**（消掉生成区块的 CPU 尖峰）、
**收紧实体上限**（`mob-spawn-range` / `entity-activation-range`）。单实例天花板约 100–150 人，
再往上应改架构（Velocity hub + 分实例），超出本仓库模型。

**实例内存**：`InstanceConfig/<uuid>.json` 的 `docker.memory`（单位 MB）与启动命令
`-Xms/-Xmx` 保持一致；改法见 [§6.5](#65-生命周期与配置持久化)。

## 附录 F Windows 平台要点

命令三平台一致，只有 Docker Desktop + WSL2 的几个特有约束：

| 项 | 要求 |
|---|---|
| 路径 | `DATA_ROOT` 用 Windows 原生路径（`<盘符>:/<目录>`），不要用 MSYS 的 `/e/...`；且该盘须在 Docker Desktop 文件共享白名单内 |
| 执行位置 | **在 Windows 侧（Git Bash）执行 `up`**。WSL 侧 compose 建不了 `E:/...` 绑定，报 `invalid volume specification`（短语法盘符冒号） |
| daemon | `DAEMON_PORTS` 为空（docker 型实例）时由 compose 创建；仅**进程模式实例**需注入 `-p` 时才走脚本的 `docker run`（ADR-029）。切换后 `stop && up` 重建 |
| 防火墙 | 用 `./orzmc.sh firewall apply`（弹 UAC），**不要手写规则**；`Any` 只允许出现在 `MC_PUBLIC_*` 生成的 `OrzMC-MC-Public-*` |
| 端口验证 | Docker 发布端口在 WSL 网络栈里，Windows `netstat` 看不到监听属正常；用手机/另一台机器验证 |
| 实例属主 | 一般无需 `chown`；报 `Permission denied` 时检查 Docker Desktop 文件共享白名单、`cwd` 是否存在 |
| 权限位（9p） | `/mnt/<盘符>` 是 9p/drvfs 挂载，**宿主 `chmod` 静默无效**（文件恒 777）。需要 POSIX 权限位的功能（EasyBot ≥0.0.48 对 `bots.yaml` 的 0600 校验）必须先在 `/etc/wsl.conf` 写 `[automount] options="metadata,umask=0,fmask=0"` 再 `wsl --shutdown`；本仓库 `up` 会在**容器内**用 root 把 `bots.yaml` 改成 `10001:10001` / 0600（ADR-045） |
| 引擎后端 | 缺省 Docker Desktop。**要拿回真实玩家源 IP** 就走 `DOCKER_BACKEND=wsl`（ADR-043）：要求 WSL 里 `dockerd` 监听 TCP `2375`、`networkingMode=mirrored`、`userland-proxy=false` |
| `wsl` 后端 | `up`/`down` 仍在 **Windows 侧 Git Bash** 执行，脚本自动把 compose 交给 `wsl.exe` 跑（`WSL_DISTRO` 可指定发行版），并生成 `DATA_ROOT/.env.wsl`（`DATA_ROOT` 换成 `/mnt/<盘符>/...`，权限 600，含密钥勿提交）。验证源 IP：容器内看 Caddy 日志是否出现 `192.168.x.x` 而不是 `172.18.0.1` |

常见症状：`up` 报 `invalid volume specification` → 改到 Windows 侧执行；面板能开但终端/
文件管理打不开 → 面板未启用 `dataPlane=proxy`（§6.3）；本机能访问、手机不能 → 防火墙未放行或用错 IP。
