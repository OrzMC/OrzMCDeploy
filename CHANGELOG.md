# Changelog

本文件记录 OrzMC Deploy 的对外发布变更。格式参考
[Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循
[语义化版本](https://semver.org/lang/zh-CN/)：

- **主版本**：架构铁律 / 数据布局不兼容变更
- **次版本**：新平台、新服务、新入口等向后兼容能力
- **修订版本**：向后兼容的缺陷修复与文档

> 免克隆安装（`install.sh`）默认拉取**最新 Release**；因此每个 Release 的 tarball 决定
> 新装用户拿到的运行时版本。详见 [ADR-018](docs/architecture.md)。

## [0.8.6] - 2026-12-29

### Fixed

- **基岩信令起不来（`Built-in signaling could not start`）**：`up` 给 Geyser-Velocity 写的
  `signaling.advertise-addresses` 是域名，Geyser 启动时用容器解析器查它；宿主跑着代理/VPN
  （Mihomo / Clash TUN）时容器的外网 DNS 被 fake-ip 接管，域名答成 `198.18.x.x`（特殊网段），
  Geyser 的 `AdvertisedAddresses.requireUsable` 直接拒绝 → 整个信令不启动，基岩客户端进不了服。
  生成器（`lib/eagler.sh`）改为经公共 DoH（`1.1.1.1` / `8.8.8.8` 的 HTTPS JSON 端点，`--noproxy`）
  解析 `EAGLER_PUBLIC_HOST` 的 A 记录，把 **字面 IPv4:端口** 写进 `advertise-addresses`，
  与宿主/容器解析器无关；解析结果会过滤私网/环回/CGNAT/198.18.0.0/15 等特殊网段并打印
  `Geyser 广播地址: <域名> → <IPv4>:<端口>`。DoH 不可用时 warn 并回落为域名写法（旧行为）。
- `tests/windows_ci.sh` 增补：特殊网段过滤、CNAME 链取 A 记录、只拿到 fake-ip 时拒绝、DoH 全失败返回非零。
- 文档：`docs/eaglercraft-deploy.md` §9 / §10 改为「广播地址写 DoH 解析后的 IPv4」，并把
  「配置写域名 + compose.site.yaml 给代理容器指定 DNS」的旧做法删掉（ADR-040 后代理已是面板实例，
  容器 DNS 改不掉 fake-ip）。

### 升级须知

`./orzmc.sh -d <数据目录> up` 会重新解析并改写配置；因为 Geyser 只在启动时读配置，
随后需在面板里重启 velocity 实例。WAN IP 变化后同样：先 `up` 再重启 velocity。

## [0.8.5] - 2026-12-29

### Fixed

- **DNS-01 续期报 `timed out waiting for record to fully propagate`**（`lib/site.sh` 渲染的 `tls` 块）：
  Cloudflare API 写入 `_acme-challenge` TXT 到各权威 NS 可见有数十秒延迟，而 zone 的 SOA minimum 为 1800s；
  传播检查第一次查询若在 TXT 可见之前发出，拿到的 NXDOMAIN 会被解析器按 SOA minimum 负缓存半小时，
  Caddy 默认 2 分钟超时内反复命中同一个负答案，于是整轮签发以「DNS 提供方配置有误」失败。
  生成器现在给每个站点的 `tls` 块加 `resolvers 1.1.1.1 8.8.8.8`、`propagation_timeout 5m`、`propagation_delay 15s`
  （均为 `tls` 子指令，不是 `dns` 块的选项）；token 权限无需改动。

### 升级须知

无破坏性变更。`./orzmc.sh -d <数据目录> site apply` 重新渲染并热重载即可（Caddy 不重启、已有证书不重签）；
失败的那次续期由下一轮自动重试完成，不需要手工删 `caddy/data`。

## [0.8.4] - 2026-12-29

### Changed

- **依赖例行升级**：
  - **MCSManager 10.22.2 → 10.22.3**（web + daemon，digest 锁定）：更新弹窗 Markdown/矮屏适配与 Windows App 默认 Node 环境修复；无安全修复、无配置迁移、无破坏性 API 变更，面板与 daemon 需同步重建。
  - **EasyBot 0.0.51 → 0.0.57**（digest 锁定）：跨 6 个版本，新增插件/规则包生态与签名，0.0.56 起 `api_keys.role` schema v6（前向+回滚迁移），修复概览 CPU 恒 100%、`adapter_status` 指标、健康检查污染指标等问题；`update-image-digests.sh` 的 `EASYBOT_TAG` 默认升到 `0.0.57`。
  - **webmc 默认镜像 0.2.1 → 0.2.2**（`ghcr.io/orzmc/orzmc-webmc:0.2.2`，digest `sha256:ddf40317…`）：首页服务器预设/默认服务器、分享浮层、直播凭据前置校验、移动端适配、项目图标/branding；新增透传 `WEBMC_SERVER_PRESETS` / `WEBMC_DEFAULT_SERVER`。
  - **GitHub Actions**：`actions/checkout@v4` → `v7`、`softprops/action-gh-release@v2` → `v3`（Node 24 运行时；action-gh-release v3 资产名校验，当前资产名唯一）。

### 升级须知

1. **备份 EasyBot 数据**：`./orzmc.sh -d <数据目录> stop && tar -C <数据目录> -czf easybot-data-$(date +%Y%m%d).tar.gz easybot`；EasyBot schema v5→v6 自动迁移，支持回滚但仍建议保留备份。
2. **重建容器**：`./orzmc.sh -d <数据目录> stop && ./orzmc.sh -d <数据目录> up`（MCSManager web/daemon 与 EasyBot 一起重建；webmc 只重建 `orzmc-webmc`）。
3. 升级后运行 `./orzmc.sh -d <数据目录> doctor`，并检查 `docker exec orzmc-easybot easybot doctor` 与 QQ/飞书连接。
4. 回滚：EasyBot 还原上述备份并改回旧 digest；MCSManager 改回 10.22.2 digest；webmc 把 `WEBMC_IMAGE` 改回 `0.2.1` 后 `up`（均见 ADR-048）。

## [0.8.3] - 2026-12-20

### Changed

- **`drill` 演练提速：31 分钟 → 13 分钟（5.6G 归档实测）**（`lib/drill.sh`）：
  - 列目录由 2 次减为 1 次（条目数与关键成员清单共用一份清单文件）。
  - 关键文件 md5 核对由「每个成员各跑一次 `tar -xzf -O`」改为「一次 `tar -xzf` 全部成员提取到
    临时目录」——旧写法每个成员都要把整个归档解压一遍，8 个成员 = 8 遍 5.6G。
  - 判定口径不变：仍是 条目数 / 关键文件 md5（独立于还原树）/ `DATA_ROOT` 改写 三项，失败 `exit 1`。
  - 新增 `trap` 清理临时清单与提取目录；`docs/usage.md` §5.11 补耗时口径。

## [0.8.2] - 2026-12-10

### Changed

- **webmc 镜像默认升 `0.2.0` → `0.2.1`**（`ghcr.io/orzmc/orzmc-webmc:0.2.1`，
  digest `sha256:46d23e8a…`）：新增 **X（Twitter）直播**（只收 RTMPS，填串流码即可），
  并收口一串推流卡顿根因——音视频分 chunk stream、时间戳吸 `1/fps` 网格且撞格只 `+1ms` 不丢帧、
  关键帧间隔 2s→4s、发送端匀速（token bucket）、长直播超 4.66h 时间戳回绕修复、
  「同一来源推流数已达上限」残留会话回收、`/live/assets/*` 改 `no-cache` + 构建号握手（升级后旧页面会提示刷新）。
- `compose.yaml` 透传新增 `WEBMC_STREAM_PACE`（`0` = 关闭匀速，排障用）；其余直播变量不变。
- 同步位置：`compose.yaml`、`templates/env`（并补「`WEBMC_STREAM_ALLOWED_HOSTS` 显式值覆盖而非追加」提醒）、
  `docs/webmc.md` §6 / §6.1、`docs/usage.md` 变量表、`docs/architecture.md`（ADR-047）。

### 升级须知

- **无破坏性变更**，也不需改数据/客户端目录：改 `.env` 的 `WEBMC_IMAGE` 后 `./orzmc.sh up`，只重建 `orzmc-webmc`。
- 直播**仍默认关闭**：不配 `WEBMC_STREAM_TOKEN`（或 `WEBMC_ACCESS_TOKEN`）时 `/live/*` 不注册。
- 如果你显式设过 `WEBMC_STREAM_ALLOWED_HOSTS`：它**覆盖**内置名单，要用 X 需自己加上 `*.live.x.com`
  （B 站/YouTube 的域名也别忘了），否则会报「该推流主机不在允许列表内」。
- `WEBMC_STREAM_MAX_BITRATE` 缺省 8000 → 9000（B 站/YouTube 仍各自封顶 8000，只有 X 用 9000）。
- 回滚：把 `WEBMC_IMAGE` 改回 `0.2.0`（`sha256:61ca18da…`）再 `up`。

## [0.8.1] - 2026-12-09

### Fixed

- **文档/注释修正：webmc 0.2.0 内置直播平台只有 B 站 / YouTube**（X 是 `webmc` 0.2.0 **之后**的提交，尚未发布）。
  上一版把 X 写进了「0.2.0 支持的平台」：`CHANGELOG.md`、`docs/webmc.md` §6 / §6.1、`templates/env`
  的 `WEBMC_LIVE_PROVIDERS` 示例均改为 `bilibili,youtube`。`WEBMC_STREAM_ALLOWED_HOSTS` 的缺省值
  也确实只有 B 站 + YouTube（`webmc` v0.2.0 源码 `LiveRelayConfig.DEFAULT_ALLOWED_HOSTS`）。

### 升级须知

- **运行时无任何变化**：`compose.yaml` / 脚本 / 模板**行为**与 0.8.0 完全一致（`templates/env` 只改了注释文字）。
  已装 0.8.0 的可直接跳过本版；从 0.7.x 及更早升级的，照 0.8.0 段的升级须知做（直播默认关闭、回滚改回 `0.1.3`）。

## [0.8.0] - 2026-12-09

### Changed

- **webmc 镜像默认升 `0.1.3` → `0.2.0`**（`ghcr.io/orzmc/orzmc-webmc:0.2.0`，
  digest `sha256:61ca18da…`）：新增 `/play` 直播推流（B 站 / YouTube；X 等平台在 0.2.0 之后的版本里），
  浏览器 WebCodecs 硬编 + 服务端纯 RTMP 字节泵，**不转码、镜像里没有 ffmpeg**。
  同步位置：`compose.yaml`、`templates/env`、`docs/webmc.md` §1/§6、`docs/usage.md` §4.3 变量表。
- **webmc 日志落盘 + 两套轮换**（ADR-046）：应用文件日志走 `WEBMC_LOG_DIR`（新增，默认
  `/data/logs` → 宿主机 `$DATA_ROOT/webmc/logs`，自带 10MB/14 天/总量 100MB 轮换）；
  `compose.yaml` 给 webmc 显式加 docker 日志上限（`json-file` + `max-size=10m` + `max-file=3`），
  避免 stdout 那份无上限把盘吃满。
- 新增可选变量 `WEBMC_STREAM_TOKEN` / `WEBMC_LIVE_ENABLED` / `WEBMC_LIVE_PROVIDERS` /
  `WEBMC_STREAM_ALLOWED_HOSTS` / `WEBMC_LOG_DIR`（`templates/env` 带注释，`.env` 缺省不留值）。

### 升级须知

- **直播默认关闭**：不配 `WEBMC_STREAM_TOKEN`（或 `WEBMC_ACCESS_TOKEN`）时 `/live/*` 路由不注册、
  `/play` 上不出现「直播」入口，行为与 0.1.x 完全一致；想启用再配令牌。
- 升级只改 `.env` 的 `WEBMC_IMAGE`（建议钉 `sha256:61ca18da7f7c2966e184129e03d46f6d3fdbc0eab2af6878a89cf4576645bc10`）
  后 `./orzmc.sh -d <数据目录> up`，**只会重建 `orzmc-webmc`**；无数据/客户端目录变更。
- 回滚：把 `WEBMC_IMAGE` 改回 `0.1.3`（`sha256:4db81dd6…`）再 `up`。0.2.0 没有破坏性配置变更。
- 旧包（≤0.7.9）的 `compose.yaml` **不会**透传直播相关变量、也没有 docker 日志上限：
  要在生产启用直播或让日志轮换，需先换到本版运行时文件。

## [0.7.9] - 2026-12-07

### Fixed

- **WSL 后端下 `doctor` 误报「容器没有 compose 标签（可能是手工 docker run 起的）」**：
  `wsl.exe` 会把**调用方 stdin 全吃光**，而 `doctor` 遍历容器用的是 `while read` + here-string，
  第一轮之后输入就没了 → 只检查到第一个容器；若它恰好是面板托管的实例容器（`orzmc-velocity`，
  无 compose 标签），整段就被判成「手工 docker run 起的」。
  - `wsl_run` 现在显式 `</dev/null`（既修 `doctor`，也避免其它「循环里调 docker」的脚本中招）。
  - 0.7.8 的 `bots.yaml` 权限修复不受影响。

### 升级须知

- 无需数据/配置动作：换包后跑 `./orzmc.sh -d <数据目录> doctor`，WSL 后端的 `WARN` 应回到 `0`。

## [0.7.8] - 2026-12-07

### Fixed

- **EasyBot ≥0.0.48 在 Windows/WSL（以及 Linux 非 root）部署上起不来**：EasyBot 强校验
  `bots.yaml` **必须 0600**，而 `$DATA_ROOT` 在 Windows 上是 9p/drvfs 挂载，宿主 `chmod`
  **静默无效**（文件恒 777）→ 报 `bots.yaml must not grant group or other permissions`；
  开了 WSL `metadata` 后 chmod 生效了，但属主是宿主 root → 容器内 `easybot`（uid 10001）
  反又读不到（`Permission denied`）；Linux 用普通用户跑 `init` 也无法 chown 到 10001。
  - 新增 `easybot_fix_bots_perms`：`up` 时用**容器内 root** 幂等修正
    `chown 10001:10001` + `chmod 600`（`secrets/` 目录 700），镜像取自 compose 的 digest 锁定行（ADR-045）。
  - `doctor` 新增 EasyBot 段：容器内实测 `bots.yaml` 的 mode/属主 + uid 10001 能否读，
    不满足时给出可执行修法（Windows 额外提示开 WSL metadata）。
- `docs/usage.md` §7.6 / 附录 F、`AGENTS.md`、`docs/architecture.md`（ADR-045）同步记录该限制。

### 升级须知（需要手动处理）

1. **Windows/WSL 部署必须先开 WSL metadata**（否则 `chmod` 永远不生效）：
   ```ini
   # /etc/wsl.conf
   [automount]
   options = "metadata,umask=0,fmask=0"
   ```
   然后 `wsl --shutdown`（会重启 dockerd 与全部容器），再 `./orzmc.sh -d <数据目录> up`。
   `umask=0,fmask=0` 保持现有 777 默认语义，不会让其它容器失去写权限。
2. **其它平台**：直接 `up` 即自动修好，不需手动 `chmod`/`chown`。
3. 数据无需迁移；`bots.yaml` 内容不变（只改权限/属主）。

## [0.7.7] - 2026-12-07

### Changed

- **MCSManager 10.22.1 → 10.22.2**（`mcsmanager-web` + `mcsmanager-daemon`，digest 锁定）：
  上游要求**面板与守护进程同步升级**（多数修复在 daemon 侧），无配置迁移、无破坏性 API 变更。
  - **安全**：修 URL 下载的 DNS 重绑定 SSRF（逐跳固定已校验 IP）；修计划任务删除时
    缺少名称校验导致的路径穿越（panel / daemon / common 三层加固）。
  - **Docker 型实例**：修 AutoRemove 容器退出后实例卡在「运行中」且无法再启动；
    修启动请求未 await、启动失败清理竞态导致的残留容器。
  - **文件/模组管理**：修子目录 Mod 报「文件未找到」与同名文件误操作；Mod 更新改为
    先下载校验再替换（此前先删旧 jar，下载失败即丢失）；上传队列不再因单个文件失败而卡死。
  - 其余：实例列表第 N 页搜索结果为空、配置路径前缀时 SSO 跳转离开面板、手机端独立背景图。
  - 镜像默认 `CMD`（`node app.js --max-old-space-size=8192`）**未变**，本仓库的降堆覆盖
    （`DAEMON_NODE_HEAP_MB`，缺省 384）继续有效，无需改 `command`。
- **EasyBot 0.0.47 → 0.0.51**（`ghcr.io/easyindie/easybot`，digest 锁定）：跨 4 个版本，
  中间两处**破坏性变更**，所以本次不只是换 digest，还跟着改了引导文件与前置门禁（ADR-044）。
  - **0.0.48（BREAKING）**：bot 定义从 `adapters:` 段搬到 `{配置目录}/bots.yaml`（唯一真值）；
    `gateway.yaml`/`gateway.local.yaml` 里出现 `adapters:` 段会**拒绝启动**。取消「设了凭据
    环境变量就自动启用适配器」（改为首启一次性生成 `bots.yaml`）；存储 schema v4 → **v5**
    （`bot_id`，只前向迁移）。目标授权按 `bot_id` 粒度（单 bot 部署 `bot_id == platform`，
    会话 key / target 零迁移）。
  - **0.0.49（BREAKING）**：`GET /api/v1/adapters` 移除 → 用 `/api/v1/bots`；
    `/adapters/types` → `/bots/platforms`（**OrzMC 插件不受影响**：它只用
    `/api/v1/messages/send` 与 `/batch-send` + WebSocket 事件流）。
    管理后台 Adapters 页并入 Bots 页，微信扫码登录搬到页面上。
  - **0.0.50**：安全收敛——`/openapi.json` 默认 401、`/swagger` 改说明页、
    `/health` 与 `/api/v1/live` 默认不返回版本号/uptime；CSP 去掉 `unsafe-inline` 改 nonce。
  - **0.0.51**：Target 拼接/剪贴板/日志脱敏各自收敛为唯一实现（局域网 HTTP 下复制按钮可用），
    修复 reqwest 错误带完整 URL 导致**适配器 token 落日志**的问题。
- **`init` 代生成 `bots.yaml` + 前置门禁**（ADR-044）：上游「首启自动成型」只写
  `token: ${VAR}`，不写 `extra.app_id`，而 QQ / 飞书缺 App ID 连不上。因此：
  - `init` 新增 `ensure_easybot_bots_file`：按 `templates/bots.yaml` 生成
    `$DATA_ROOT/easybot/data/bots.yaml`（`id`/`platform` 均为 `qq`、`token: ${QQ_CLIENT_SECRET}`、
    `extra.app_id` 取 `.env` 的 `QQBOT_APP_ID`），**绝不覆盖已有文件**；没配 QQ 凭据时不生成。
  - `init` / `up` / `validate` 新增 `check_easybot_config`：`gateway*.yaml` 里出现顶层
    `adapters:` 段就报错退出并给出迁移步骤（`ENABLE_EASYBOT=false` 时跳过），不让用户面对
    「容器反复重启」。
  - `warn_easybot_missing_app_id`：已存在的 `bots.yaml` 里 qq bot 缺 `app_id` 时告警
    （覆盖曾手工升到 0.0.48+ 、文件由上游自动生成的机器）。
  - `templates/gateway.local.yaml` 只留网关级覆盖；微信仍 opt-in，但改为在「Bots」页新建
    `platform: wechat` 的 bot 后扫码。

### 升级须知（需要手动处理）

1. **先备份 EasyBot 数据**：存储 schema 升到 v5 且**只前向迁移**，回滚要还原备份。
   `./orzmc.sh -d <数据目录> stop && tar -C <数据目录> -czf easybot-data-$(date +%Y%m%d).tar.gz easybot`
2. **删掉 `$DATA_ROOT/easybot/data/gateway.local.yaml` 里的 `adapters:` 段**（其余覆盖项保留）。
   带着这段启动会被 EasyBot 拒绝；`validate` / `init` / `up` 也会直接报错并给出该动作。
   以前用微信的，改为「Bots」页新建 `platform: wechat` 的 bot 后扫码（`enabled: false` 不用迁移）。
3. **重建容器**：`./orzmc.sh -d <数据目录> stop && ./orzmc.sh -d <数据目录> up`
   （web + daemon + easybot 一起重建；MCSManager 要求面板与守护进程同步升）。
4. **核对 QQ 在线**：`init` 已按 `QQBOT_APP_ID` 生成 `bots.yaml`；后台「Bots」页该 bot 应显示
   已连接，`docker exec orzmc-easybot easybot doctor` 无错，实例日志出现
   `[OrzMC] EasyBot WebSocket 认证成功`。若 `bots.yaml` 是之前手工升级留下的（缺 `extra.app_id`），
   用 `easybot bots set qq --app-id <AppID>` 或 「Bots」 页补上，脚本会告警提醒。
5. 插件 `easybot.yml` **不用改**：单 bot 的会话 key / target 仍是 `qq:<chatId>`。
6. 健康检查 `curl .../api/v1/live` 仍返回 200（0.0.50 起只是不再返回版本号/uptime）。

## [0.7.6] - 2026-11-25

### Changed

- **easybot 0.0.46 → 0.0.47**（`ghcr.io/easyindie/easybot`，digest 锁定）：上游修了 0.7.5 里
  我们只能绕开的那条回归（[EasyIndie/EasyBot#226](https://github.com/EasyIndie/EasyBot/issues/226)）——
  `AdapterManager` 拆成 `declared_configs`（配置里声明的平台，含已禁用，仅供 `plugin enable`）
  与 `configs`（**真正启动过**的平台，健康监控/重连的唯一来源），于是「显式 `enabled: false`」
  与「配置里列了但凭据未设」两类平台都不会再被健康监控拉起（新增两个回归测试）。
  同时上游把个人微信的 opt-in 三态语义写进了文档。

### Removed

- **`warn_disabled_adapter_override` 告警退役**：0.7.5 加的 `init`/`up`/`validate` 告警只在
  EasyBot 0.0.46 上有意义，现已锁定修复版 0.0.47，告警会成为误报（`enabled: false` 现已正常）。
  模板仍是「只占位不写 adapters」，老文件里的 `enabled: false` 留着或删掉都可以。

### 升级须知

1. **重建容器**：digest 变了，`./orzmc.sh -d <数据目录> stop && up`（只重建 easybot）。
2. **0.0.46 上做过的规避不用改回**：当时把 `$DATA_ROOT/easybot/data/gateway.local.yaml`
   删掉/改名也能继续用（微信缺省不启用）；想恢复显式关闭的写法也行，0.0.47 已支持。
3. 数据无需迁移（SQLite schema 不变），`$DATA_ROOT` 不动。

## [0.7.5] - 2026-11-25

### Fixed

- **不再用 `enabled: false` 禁用微信适配器（EasyBot ≥0.0.46 回归）**：上游 0.0.46 的
  `start_all` 把**全部**平台配置（含 `enabled: false`）存进内存，健康监控按「有配置无实例」
  就 `reconnect_adapter` → 被显式**禁用**的适配器反而每 30 s 被拉起来（微信空转刷二维码，
  5 分钟超时后带退避重试 20 次）。本仓库旧版 `init` 生成的
  `$DATA_ROOT/easybot/data/gateway.local.yaml` 里就是 `adapters.wechat.enabled: false`，
  正好触发。
  - `templates/gateway.local.yaml` 改为**只占位、不写任何 `adapters` 覆盖**（微信在
    EasyBot 里缺省不启用，需显式 `enabled: true` 才开），并在文件头写清楚原因。
  - 新增 `warn_disabled_adapter_override`：`init` / `up` / `validate` 检测到已有覆盖文件里
    有 `enabled: false` 时直接告警并给出处理命令（`ensure_*` 绝不覆盖用户文件，所以只提醒）。
  - 文档 §7.4 拆成「不需要就不用管」与「要接入微信」两段，附错误日志特征。

### 升级须知（需要手动处理）

- **已存在 `$DATA_ROOT/easybot/data/gateway.local.yaml` 且内含 `enabled: false` 的机器**：
  删掉该条（或整个文件）后 `docker restart orzmc-easybot`；否则 EasyBot ≥0.0.46 上微信适配器
  会反复尝试扫码登录（不影响 QQ/飞书）。`./orzmc.sh validate` 会直接提示。
- 已经是 EasyBot **<0.0.46** 的机器不受影响，无需动；新装机器直接拿到新模板。

## [0.7.4] - 2026-11-25

### Changed

- **`mcsmanager-daemon` 10.22.0 → 10.22.1**（digest 锁定）：上游修复**模组管理器**的 BUG、
  应用市场模板新增「通用控制台程序」选项；`daemon` 侧无需随之升级（仍是 4.19.X）。
  面板 `mcsmanager-web` 本就是 10.22.1，本次两侧版本对齐。镜像默认 `CMD`
  （`node app.js --max-old-space-size=8192`）**未变**，本仓库的降堆覆盖
  （`DAEMON_NODE_HEAP_MB`，缺省 384）继续有效，无需改 `command`。
- **easybot 0.0.44 → 0.0.46**（`ghcr.io/easyindie/easybot`）：
  - **`TZ` 从此真正生效**（0.0.45）：发布镜像（Alpine 3.22）补装 `tzdata`。此前容器内
    只有 UTC，`.env` 里的 `TZ=Asia/Shanghai` 形同虚设——**这是升级后最可见的行为变化**。
  - **文件日志按大小轮转**（0.0.45）：`logging.output: "file"` 从「按天、无上限」改成
    「按大小」，缺省 `50 MB × 6`，长期运行不再有写满磁盘的风险。
  - **高频轮询降噪**（0.0.45）：`/api/v1/live`、`/health`、`/metrics` 等不再以 info 记
    `request completed`（管理后台各页轮询 + 容器 healthcheck 是主要日志来源）。
  - **适配器公共骨架 + 媒体下载统一**（0.0.46）：4 份媒体下载实现合并为一份，绑定
    **SSRF 校验 + 流式 25 MB 上限 + 60 s 总超时**；5 个适配器的缓存统一为
    `BoundedCache`（容量/TTL + 按插入顺序淘汰，不再「超限即全清」）；`plugin enable`
    改为**立即生效**（与 `disable` 对称）。
- **`update-image-digests.sh` 可独立运行**：脚本原先直接调用 `dkr`（只在
  `lib/common.sh` 里定义的包装），未 source 该库时会在 `pull` 阶段报
  `dkr: command not found`；现补了「无 `dkr` 则用 `docker`」的回退，默认
  `EASYBOT_TAG` 同步为 `0.0.46`。

### 升级须知（需要手动处理）

1. **重建容器**：digest 变了，`up` 不够，必须
   `./orzmc.sh -d <数据目录> stop && ./orzmc.sh -d <数据目录> up`。
2. **EasyBot 日志时间戳会从 `…Z` 变成带本地偏移**（如 `2026-11-25T00:02:16+08:00`）。
   若你有脚本/告警按严格的 `Z` 结尾解析，在 `.env` 里设 `EASYBOT_LOG_TIMEZONE=utc`
   （或显式保留旧行为）；不设则跟随 `TZ`。
3. **EasyBot 媒体下载默认拒绝内网地址**（0.0.46 的 SSRF 防护）：若你的自建媒体服务器
   确实在内网（如 `http://10.0.0.5/…`），需要给容器加 `EASYBOT_ALLOW_PRIVATE_MEDIA_URLS=1`，
   否则该适配器会返回 `InvalidRequest`。只用 IM 平台官方 CDN 的话无需任何改动。
4. 数据与备份无需迁移：`$DATA_ROOT` 不变，DB 迁移（v1–v4）在启动时自动完成。

## [0.7.3] - 2026-11-24

### Changed

- **webmc 宿主端口默认只绑本机**（`WEBMC_BIND_ADDR=127.0.0.1`）：对外的 webmc 入口就是反代
  （Caddy 走 compose 内网 `orzmc-webmc:8300`），宿主 `18092` 不再对外暴露；需要局域网直连时
  显式设 `WEBMC_BIND_ADDR=0.0.0.0`。升级时请检查旧的 `.env` 是否需要补这个变量。
- **webmc 默认镜像 0.1.3**：修复客户端**开着输入法（IME）就完全打不出字**的问题——
  `/play/raw` 注入的键盘兜底脚本把 IME 事件按物理键位还原（开中文输入法也能按 `/` 开聊天框、
  输入 `/login`）；播放壳切全屏/刷新后把焦点还给客户端；`meta.json` 新增 `keyboardShim`（默认开）。
  注：`26.2`/`26.3` 客户端本身用 DOM input，原生支持中英文输入，脚本在其上自动让路。

## [0.7.2] - 2026-11-23

### Changed

- **easybot 镜像 0.0.43 → 0.0.44**（`ghcr.io/easyindie/easybot`）：上游修复「QQ DM（C2C）会话的
  主动消息在 `chat_types` 缓存为空时（典型场景 = 网关刚重启）必然失败」。根因：级联回退
  `channel → group → C2C` 只把 `HTTP 404` / 业务码 `11263` 当「资源不存在」，而 QQ 对
  「拿用户 openid 打 `/v2/groups/…`」返回的是 `code 11255 / err_code 40011028`，
  于是回退在群端点中止、永远到不了 `/v2/users/…`。表现是「重启后私聊告警必失败，
  等有人私聊过 bot 才恢复」。上游 PR：[EasyIndie/EasyBot#197](https://github.com/EasyIndie/EasyBot/pull/197)
  （另含 [#198](https://github.com/EasyIndie/EasyBot/pull/198) 的 CI 修复）。
  真机 A/B 已验证：同一 DM 目标、同为「重启后无入站缓存」，0.0.43 失败、0.0.44 成功。

## [0.7.1] - 2026-11-23

### Changed

- **webmc 默认镜像 0.1.2**：`/play` 改为带工具栏的播放壳（默认窗口，可全屏/小窗切换），
  首次加载显示进度反馈；`/play/raw` 保留原始客户端 HTML，`/embed` 使用它避免嵌套工具栏。
  生产多版本（1.8.8/1.12.2/26.2/26.3）不变。

## [0.7.0] - 2026-11-22

### Added

- **可选服务 `webmc`（Web 客户端托管）**：`ENABLE_WEBMC=true` 时启动
  `ghcr.io/orzmc/orzmc-webmc`（宿主 `LAN_WEBMC_PORT`，默认 18092）。
  只提供入口/深链/外嵌/多版本；**镜像与仓库不包含客户端本体**，客户端由运维放进
  `$DATA_ROOT/webmc/versions/<id>/client.html`。详见 [docs/webmc.md](docs/webmc.md)。
  客户端 ARR/EULA：仅私有兜底，不公开分发、不商业化。
- **webmc 0.1.1**：`Patcher` 改为按字节注入 `joinServer`，修复 78MB 官方客户端在
  `-Xmx512m` 下 `/play` OOM；默认镜像同步到 `0.1.1`。
- **`site apply` 在 WSL 后端可用**：校验/重载/状态查询改走 `dkr`（WSL 内 docker），
  Caddyfile 挂载路径用 WSL 视角，Windows 侧不再因 `E:/...` 卷路径失败。

## [0.6.1] - 2026-11-21

### Changed

- **代理插件也交给面板（ADR-042）**：`lib/eagler.sh` 不再下载 EaglerXServer / Geyser-Velocity / EaglerXPaper /
  EaglerXBackendRPC，只在缺失时 warn（该移走的仍由 `eagler_stash_plugin` 处理）。
- **删除 `templates/eagler/versions.env`** 与 `eagler_lock` / `eagler_fetch`：部署仓库里不再有任何 jar 版本锁，
  「现在跑的是哪个版本」以面板实例目录为准。
- **`up` 会在代理实例目录生成 `start.sh`（不覆盖已有文件）**：内容与 paper/folia 同构 ——
  `ls -1 velocity-*.jar | sort -V | tail -1` 自动选版本最高的核心，回退 `velocity.jar`；面板启动命令写
  `sh /server/start.sh`。换版本从此只需「传 jar + 重启」，与 paper/folia 完全一致，也绕开了
  「MCSM 启动命令按空格硬切、不能写 shell」的限制（把 shell 逻辑放进脚本文件）。

### Docs

- 新增 ADR-042；ADR-041 的「换版本要改启动命令」被取代。
- `docs/eaglercraft-deploy.md`、`docs/usage.md` 的升级/排查行同步为「传 jar + 重启」。

## [0.6.0] - 2026-11-21

### Changed

- **Velocity 的版本完全交给 MCSM 面板（ADR-041）**：`templates/eagler/versions.env` 删掉
  `VELOCITY_VERSION` / `VELOCITY_BUILD` / `VELOCITY_URL` / `VELOCITY_SHA256`，`lib/eagler.sh`
  不再下载 Velocity jar —— 有 jar 就报「已由面板就位」，没有就 warn 让用户去面板上传。
  升级 = 面板传官方原名 jar（`velocity-<ver>-<build>.jar`）+ 改启动命令里的文件名 + 重启实例。
- `validate` 只看实例目录里有没有 `velocity-*.jar`，不再比较版本（v0.5.2 的漂移提示随之删除 ——
  版本锁没了就不会漂移，留着只是噪音）。

### Docs

- `docs/architecture.md`：ADR-040 第 3 条改成「官方原始文件名 + 部署侧不下不锁」，新增 ADR-041
  记录约束：MCSM 启动命令按空格硬切、不经 shell，**不能用 `sh -c '... $(ls velocity-*.jar)'`**
  做自动选最新 jar（实测容器停在 `Created`）。
- `docs/eaglercraft-deploy.md` 升级行同步。

## [0.5.2] - 2026-11-20

### Added

- `validate` 增加版本漂移提示：面板实例里的 `velocity-<ver>.jar` 与 `templates/eagler/versions.env`
  的 `VELOCITY_VERSION` 不一致时 warn（只提示，不覆盖 —— ADR-040 规定已有 jar 一律不下载）。
  jar 文件名只带版本号、不带 build 号，因此只比版本、不比 build。

## [0.5.1] - 2026-11-20

### Fixed

- `validate` 的运行时检查仍按固定名 `velocity.jar` 判断，面板实例里叫 `velocity-4.3.1.jar` 时
  误报「Velocity 运行时未就绪」→ 改用 `eagler_proxy_jar()` 探测（任意 `velocity*.jar`）。

## [0.5.0] - 2026-11-20

### Changed

- **Velocity 不再由 compose 管理，改由 MCSM 面板托管成 Docker 实例**（ADR-040）。日常换 Velocity
  版本或 EaglerXServer/Geyser 插件不再需要发版：面板里传 jar、改启动命令、重启实例即可。
  - `compose.yaml` 移除 `velocity` 服务；`enabled_profiles` 不再输出 `velocity`；
    `templates/compose.velocity-geyser.yaml`、`-webrtc.yaml` 删除（端口改由实例映射发布）。
  - 容器名仍是 `orzmc-velocity`（`containerName`），Caddy 路由 `dev.jokerhub.cn` 无需改动。
  - 代理数据从 `$DATA_ROOT/eagler/proxy` 迁到面板实例目录 `InstanceData/<uuid>/`：
    `eagler_proxy_dir()` 自动探测（`.env` 新增可选 `VELOCITY_DIR` 覆盖），
    `eagler_proxy_jar()` 认 `velocity-*.jar` 与旧 `velocity.jar`。
  - 代理 jar 名带版本号（`velocity-4.3.1.jar`）；已有任意 jar 时 `up` 不再下载覆盖，
    面板里换的版本不会被打回。

### Upgrade

- 已有部署：先在面板建实例（`containerName=orzmc-velocity`、`autoStart=true`，
  端口 `25565:25565/tcp`、`19132:19132/tcp`、`19132:19132/udp`），把旧
  `$DATA_ROOT/eagler/proxy` 内容复制进实例目录，停掉旧 compose 容器，再 `up`。
  漏做这步的话 `up` 只会在代理不存在时报警，不会重建它。

## [0.4.2] - 2026-11-20

### Fixed

- `status --probe` 的 WebSocket 探测恒报 000：101 之后连接不会自动关闭，`curl` 以 28（超时）
  退出，而 `code="$(curl …)" || code=""` 会把已打印的 `101` 抹成空值，于是真能连的 Web 入口被
  判成「上游断开」。改为 `|| true` 保留状态码（三处 curl 调用一并修）。
  实测 `dev.jokerhub.cn` 由 `WARN … 断开` 变为 `[ OK ] 101 Switching Protocols`。

## [0.4.1] - 2026-11-20

备份/恢复演练（`drill`）落地，以及 `site`/`status --probe` 上生产后暴露的三个缺陷。

### Added

- **`drill`（`lib/drill.sh`）**：把「备份成功」升级成「归档能还原且内容一致」。
  - 还原到数据目录之外的演练根（`<备份目录父目录>/orzmc-drills`，`.env DRILL_ROOT` 可覆盖），
    复用正式 `restore.sh`，生产数据零接触。
  - 三项核对：归档成员数 vs 还原文件数；关键文件 md5 **从归档流解出**与还原结果逐字节比对；
    `DATA_ROOT` 已改写到演练路径。
  - 空间预检（归档体积 2 倍）不足先拒绝；默认核对完删除现场，`--keep-restore` 保留；
    任一项不符 `exit 1`，可直接挂 cron 告警。

### Fixed

- `site init --force` 不生效：`site_dispatch` 里 `shift` 之后仍读 `$2`，而 `--force` 在 `$1`。
- `site init` 在声明与落盘不一致时静默跳过（现在打印声明/反推两份并提示 `--force`）。
- `status --probe` 对**面板**的 `ws` 路由误报 502：面板的 `ws` 只是终端长连接，对 `/` 发 Upgrade
  上游直接 EOF。新增路由选项 `wscheck`（`site init` 反推时对 `:25565` 上游自动补），只对真正
  的 WebSocket 入口做 Upgrade 探测；`000` 从 FAIL 降级为 WARN 并给出原因。

## [0.4.0] - 2026-11-20

站点层 TLS 下沉（`site`）、真探协议（`status --probe`）、镜像 digest 升级。

### Added

- **`site init|render|apply|status`（`lib/site.sh`）**：站点层两份手抄文件改为由 `.env` 的
  `SITE_ROUTES` 单点生成。
  - `site init` 从**现有** Caddyfile 反推 `SITE_ROUTES`（幂等），并接管 `compose.site.yaml`
    里的 caddy 区块（无标记的早期手写块**就地替换**，不产生重复 key）。
  - `site apply`：渲染 → `caddy adapt` 校验（失败不落盘）→ 备份 `.bak-<时间>` → 落盘 →
    `caddy reload` 热重载；reload 失败自动回滚。
  - 路由选项 `ws`（`flush_interval -1`）/ `xrip`（`header_up X-Real-IP`）/ `encode`，
    漏写这两项就是「Web 客户端连上没数据」「EaglerXServer 直接拒连」。
  - 强制项：`CF_DNS_API_TOKEN` / `ACME_EMAIL` / `SITE_ROUTES` 缺一即拒绝——空 `ACME_EMAIL`
    会让 caddy 报 `wrong argument count ... after 'email'`，看起来像语法错。
- **`status --probe`（`lib/probe.sh`）**：按真实协议探测——面板/EasyBot HTTP、Velocity/Geyser
  TCP、各站点域 TLS+HTTP、`ws` 路由的 WebSocket Upgrade（101/4xx/502 分级）、daemon 内 java
  进程数（实例没起立刻可见）。回环为硬指标（FAIL 时 exit 1），「经 LAN IP」只 WARN。

### Changed

- `mcsmanager-web` 镜像 digest → **10.22.1**（10.22.0 → 10.22.1，patch）。
- Caddy 镜像 digest → **2.11.9**（caddybuilds/caddy-cloudflare，DNS-01 构建）。
- `deploy.sh` 增加 `source lib/site.sh` / `lib/probe.sh`；`site.sh` 在被 source 时不再执行入口段。

### Fixed

- `site` 路由解析漏掉最后一条：`while read` 会丢掉没有尾换行的最后一行（`music.*` 静默消失）。
- `probe` 在 curl 失败时把状态码写成 `000000`（`|| echo 000` 与 `-w` 叠加）。

## [0.3.1] - 2026-11-20

### Fixed

- **`install.sh` 在 Windows 上必然失败**：`curl -o /tmp/<asset>` —— curl 在 Windows 上是原生
  程序，MSYS 的 `/tmp/...` 不会被翻译成 Windows 路径，报「系统找不到指定的文件」后
  `client returned ERROR on write`。改为 `mktemp -d` + `cd` 后只用文件名，Git Bash / macOS /
  Linux 三端通用，退出时自动清理。
- **`doctor` 把同一棵程序树判成两棵**：docker 标签里存的是 `E:/...`，而从 Git Bash 运行时
  `REPO_ROOT` 是 `/e/...`，字符串比较误判。改为先用 `win_path` 归一。
  （运行 `E:/deploy/orzmc` 里的 doctor 时：修前 WARN 1，修后 OK 19 / WARN 0。）

## [0.3.0] - 2026-11-20

主题：**部署可自证**。把「部署后靠人记着查」的几件事收进命令：自检、证书到期、还原接线；
同时修掉 Windows 上 `backup.sh` / `restore.sh` 因盘符路径导致 `tar` 从未成功过的问题。

### Added

- **`orzmc.sh doctor`**：部署自检，逐项判环境（docker CLI/daemon/compose 插件/openssl）、
  数据目录（存在、可写、`.env` 齐全、`.env` 内 `DATA_ROOT` 与实际一致）、备份（根可写、
  最近归档、磁盘水位）、运行时（容器数、**容器 compose 文件是否指向同一棵程序树**、
  期望端口是否真发布）、工具链（`JAVA_HOME`）。`[FAIL]` 阻断并 exit 1，`[WARN]` 需人工确认；
  容器由另一棵树启动只告警，**分散在多棵树**下才判 FAIL。
- **`orzmc.sh cert`**：只读检查 Caddy 落盘的站点层证书，打印到期日与剩余天数，
  任一不足 `--min-days`（缺省 21）即 exit 1，可直接挂 cron/监控。明确不续期、不动 `caddy/data`；
  无 `caddy/data` 时报「站点层未启用」并 exit 0。
- **`orzmc.sh restore`**：此前 `restore.sh` 已在包里但入口未接线，现与 backup 对称。

### Fixed

- **Windows 盘符路径让 `tar` 全线失败**（`Cannot connect to E: resolve failed`）：GNU tar 把
  `X:/...` 当远程主机（`host:path`）。三处中招并修复：`-C` 的父目录（`dirname E:/orzmc`
  给 `E:`，盘符根必须保留斜杠）、归档路径（Windows 下加 `--force-local`）、
  校验命令（`--force-local` 在前时裸 `tzf` 不再被当选项束，须写 `-tzf`）。
  统一收敛到 `lib/common.sh` 的 `tar_local` / `tar_parent_of`，`backup.sh` 与 `restore.sh` 共用。
  边界：只有父目录**恰为** `X:` 时才补斜杠，深层路径（`C:/Users/x/data`）仍按最后一级斜杠切。

## [0.2.0] - 2026-11-15

主题：**三端同服**（Java / 浏览器 Web / 基岩）。Eaglercraft Web 接入从单开关演进为
两个正交开关，并补齐基岩端口最小化、多后端大厅、一键验收与 DDNS 约定。

### Added

- **Eaglercraft Web 接入**（ADR-035 → ADR-036）：浏览器客户端（EaglercraftX 1.8 协议 /
  MC 777）与 Java、基岩玩家进同一世界、同一白名单、同一经济数据。
  - `eagler-direct`（实例直挂 EaglerXPaper，同端口兼任 WSS，不支持 Folia）
    与 `eagler-proxy`（Velocity 4.3.1 + EaglerXServer 1.1.1，镜像 digest 锁定）两种形态。
  - 版本锁 `templates/eagler/versions.env`（版本 + sha256），`up` 时校验后下载到
    `$DATA_ROOT/eagler/`，生成 `velocity.toml` / `forwarding.secret`(600) /
    `instance-setup.md`（实例侧待办）/ Caddy 反代片段。
  - 首启后自动修正 EaglerXServer 的 `forward_ip`（缺 `X-Real-IP` 即拒，等于只允许反代入口）。
  - 身份策略：**Web 与 Java 共用名字空间**（同名 = 同 UUID = 同账号），不引入改名插件。
- **基岩（Geyser）由代理托管**：`Geyser-Velocity` 版本锁 + 自动配置
  `bedrock.port` / `webrtc-port` / `transport` 与 `remote.address` / `auth-type: offline`，
  `advertise-addresses` 按 `LAN_HOST_IP` + `EAGLER_PUBLIC_HOST` 派生（不写死公网 IP）。
  实测 Geyser-Spigot 检测到 Velocity 转发会自我禁用，因此不会抢端口。
- **基岩端口可最小化**：`EAGLER_GEYSER_TRANSPORT=both|nethernet` +
  `EAGLER_GEYSER_WEBRTC_PORT=0`（媒体复用主端口）→ `nethernet` + `0` 时只需 `19132`
  一个端口号（TCP 信令 + UDP 媒体），独立媒体端口改为按需追加
  `templates/compose.velocity-geyser-webrtc.yaml`；防火墙口径同时把 **TCP 信令**并入 `MC-TCP`。
  实测手机流量直连 `<域名>:19132` 进服。
- **多后端大厅**（Velocity）：`.env` 一行 `VELOCITY_SERVERS=<名字>=<宿主端口>,...` +
  `VELOCITY_TRY=<落地顺序>`，`up` 渲染 `velocity.toml` 的 `[servers]` / `try`；
  支持 `<名字>=<主机>:<端口>` 写法（实例与代理同网络时用容器名，不用挪宿主端口），
  留空退化为单后端。校验覆盖名字字符集、端口数字、端口撞代理入口、名字重复、`try` 未定义。
- **一键验收脚本** `tests/acceptance_eagler.sh`：拓扑/端口归属/暴露面 + 三端连通性
  （Java 状态与登录、基岩信令与广播地址、Eagler 握手与 UUID 稳定性），手工工具不进 CI。
  配套 `tests/mc_status.py`（状态查询 / 登录链路探针）。

### Changed

- **前端拓扑拆成两个正交开关**（ADR-036）：`ENABLE_VELOCITY` / `ENABLE_EAGLER`（缺省都 `false`）。
  - 四种组合：`java-only`（缺省，零影响）、`velocity`（只上代理大厅，**新增能力**）、
    `eagler-direct`、`eagler-proxy`；实现方式由 `ENABLE_VELOCITY` 派生，不设第三个开关。
  - 旧 `EAGLER_MODE=off|direct|proxy` 仍可解析（`validate` 提示迁移），升级不断服。
  - 服务/容器改名：`eagler-proxy` / `orzmc-eagler-proxy` → `velocity` / `orzmc-velocity`
    （profile 由 `eagler` 改为 `velocity`）；运行时目录仍是 `$DATA_ROOT/eagler/proxy`。
  - 基岩端口改为条件追加模板，仅在代理托管 Geyser 时发布，避免与实例侧 Geyser-Spigot 抢端口。
- **切换拓扑时自动停用多余插件**：当前实现不需要的插件移到 `$DATA_ROOT/eagler/disabled/`
  （否则 `ENABLE_EAGLER=false` 后 Web 端点仍可连）。
- **防火墙口径按派生值判断**：玩家端口（含基岩 TCP 信令/UDP 媒体）并入 `MC-TCP` / `MC-UDP`，
  不新增规则名与变量；`MC_PUBLIC_*` 行为不变。
- `status` 打印实际后端列表（不再只显示单个 `EAGLER_BACKEND_PORT`）。

### Fixed

- **`advertise-addresses` 写入缩进错位**：`eagler_cfg_set` 硬编码 2 空格会把
  `signaling.*` 写到 `bedrock` 一级，导致配置静默失效；现保留原缩进并补单测。
- **实例侧 Geyser-Spigot 写死公网 IP**：家宽 WAN IP 随 DDNS 变化，`["<WAN IP>:19134"]`
  会在换 IP 后失效（端口也已不在方案内）；改为 `advertise-addresses: []` +
  `stun-discovery: false`，外网基岩统一走代理侧 Geyser-Velocity。
- **验收脚本被 `set -e` 短路**：`lib/common.sh` 的 `set -euo pipefail` 会传染给
  `tests/acceptance_eagler.sh`，探针一失败脚本就静默中断（诊断信息全丢）；现改为聚合失败后
  统一退出，并给登录探针加 20s 重试（代理对重复连接有节流，表现为 WebSocket 直接关闭）。
- **容器继承宿主 fake-ip**：代理容器一度把域名解析成 `198.18.x.x`，导致
  `AdvertisedAddresses.requireUsable` 异常、基岩信令起不来；用 `compose.site.yaml` 的
  `dns:` 指向内网解析器解决，并写入部署文档。

### Docs

- 新增 `docs/eaglercraft.md`（协议证据、方案对比、兼容矩阵、身份与安全口径）与
  `docs/eaglercraft-deploy.md`（实施/验收/回滚，含四象限实跑结果、多后端、一键验收、
  基岩清单、端口最小化、§13.3 DDNS 与「不要写死 IP」）。
- `docs/usage.md` 增补 TUN / 域名回环排查（「域名连上即断、IP 直连正常」的客户端代理归因）。
- `AGENTS.md` / `docs/architecture.md` 同步 ADR-036 与基线（112 项 Windows 分支单测）。
- `docs/eaglercraft-deploy.md` §7 重排（一键验收/探针/无头进服/插件矩阵）并补齐 T5 实测基线；
  `docs/usage.md` 新增 §5.7「变更后验收清单」，故障排查的客户端 TUN 条目改为
  「路由器本地 DNS 优先」的最终口径。

### Migration

- 老 `.env` 无需改动即可继续运行；建议改成 `ENABLE_VELOCITY` / `ENABLE_EAGLER` 并删掉
  `EAGLER_MODE`（`validate` 会提示）。
- 已部署 `orzmc-eagler-proxy` 的站点执行一次
  `./orzmc.sh -d <数据目录> stop && ./orzmc.sh -d <数据目录> up`，
  旧容器由 `down --remove-orphans` 清理；`$DATA_ROOT/eagler/proxy` 数据不迁移、不丢失。
- 曾用 `EAGLER_MODE=off` 的站点行为不变（`java-only` 零差异）。

## [0.1.2] - 2026-10-29

### 修复

- **`firewall apply` 会误删站点自建规则**：Windows 分支原来用
  `Where-Object { $_.DisplayName -like "OrzMC-*" } | Remove-NetFirewallRule` 清场，
  会把站点自建的 `OrzMC-Web-TLS`（公网 80/443/18443）一起删掉，执行一次即**公网入口失联**。
  现改为只按名字删除脚本自己管理的 7 个规则（Panel / EasyBot / MC-TCP / MC-UDP / RCON /
  MC-Public-TCP / MC-Public-UDP）再重建；站点自建规则（含 Web-TLS）不再受影响。
- `tests/windows_ci.sh` 新增 4 项回归断言：删除命令不含 `-like` 通配、公网规则按
  `MC_PUBLIC_*` 生成、`OrzMC-Web-TLS` 不在删除列表、LAN 规则仍限 `LAN_CIDR`（49 → 53 项）。

## [0.1.1] - 2026-10-29

### 新功能

- **公网游戏端口显式声明**：`.env` 新增 `MC_PUBLIC_TCP` / `MC_PUBLIC_UDP`（逗号分隔；
  缺省空 = 仍只允许 `LAN_CIDR`）。写进去的端口由 `./orzmc.sh firewall apply` 生成
  `OrzMC-MC-Public-TCP` / `OrzMC-MC-Public-UDP` 入站规则（`RemoteAddress Any`），
  `firewall show` 标注「公网（有意）」，`apply` 幂等重建（含关闭：清空变量后重跑即删除）；
  `RCON` 永不进该清单。覆盖 Java（TCP）、基岩（UDP RakNet + TCP NetherNet 信令 +
  UDP WebRTC 媒体）与语音（UDP）等玩家直连场景；路由器仍需把相同端口/协议转发到宿主机。
  规则说明见 `docs/security.md` §4，配置说明见 `docs/usage.md` §4.1 / §8。

### 文档

- `docs/security.md`：补「家宽运营商封入站 80/443」的判别与做法（DNS-01 证书不受影响，
  用高位端口如 `18443` 转发到宿主 443，访问 `https://<域名>:<端口>`）。
- `docs/security.md`：明确**反代一律整站透传**（`reverse_proxy` + 面板 `flush_interval -1`，
  不加 `handle`/`respond`/`rewrite`/`@matcher`）：同一服务经公网与局域网访问必须功能一致
  （路径、静态资源、WebSocket、API 全同）；要收窄暴露面就整站不给公网域名，不在反代里挑路径挡。
  同时把原「反代挡掉 EasyBot `/docs`、`/swagger`」的建议改为一致性原则 + 可选片段。

## [0.1.0] - 2026-10-29

### ⚠️ 破坏性变更（升级前必读）

- **`DATA_ROOT` 不再有默认值**（ADR-033）：所有命令必须带 `-d <数据目录>` 或
  `export ORZMC_DATA_ROOT=<数据目录>`，否则直接报错。
- **删除边缘层与旧入口**（ADR-027）：不再有 `compose.edge.*.yaml` / `-e <edge>` /
  `local.sh` / `lan.sh` / `windows.sh`；只保留局域网直连。
- **daemon 不再对外发布端口**（ADR-026）：节点地址固定 `ws://mcsmanager-daemon:24444`，
  浏览器终端/文件管理经面板中转（旧装需把 `dataPlane` 切到 `proxy`，见 usage §6.3）。
- **平台层移除 MariaDB / Gatus 状态页**（ADR-025）：需要时用 `compose.site.yaml` 加回。
- **默认限源**（ADR-028）：新增 `LAN_BIND_ADDR` / `LAN_CIDR` / `ALLOW_EXTRA_CIDRS` 与
  `./orzmc.sh firewall apply`；升级后请把防火墙来源收回局域网网段。

### 修复（CI：可执行位缺失导致 firewall 用例一直失败）

- **根因**：`lib/firewall.sh` 在 git 里是 `100644`（无执行位），而 `orzmc.sh` 直接执行它 →
  CI 新检出报 `Permission denied`（本地因工作区有 `+x` 才通过），「防火墙 dry-run」用例
  自加入起一直失败。
- **修复**：`git` 中补执行位；`orzmc.sh` / `restore.sh` 内部调用改为 `bash <script>`，
  不再依赖执行位（Windows 克隆 / ZIP 下载 / `core.fileMode=false` 都不会再踩）；
  `install.sh` 解压后给 `*.sh` 与 `lib/*.sh` 补 `+x`。
- **CI 清理与加固**：
  - 新增 **可执行位守卫**（入口脚本必须 100755），防止回归；
  - markdown 链接/锚点检查抽为 `tests/docs_check.sh`（本地可复用），CI 只调一行；
  - YAML 解析扩展到 `compose.yaml` 与 `.github/workflows/ci.yml`（原来只查 templates）；
  - 打包 job 去掉已不存在的 `.local-data-lan` 排除项；禁入守卫保留旧目录名并注明原因。

### 文档（统一重写：README + docs 结构与书写规范）

- **README** 改为落地页三段式（是什么/怎么跑/去哪读）：能力表、快速开始（命令全部带
  `-d <数据目录>`）、常用命令代码块、关键约束、文档表、安全一句话。
- **使用手册**（`docs/usage.md`）：开头统一为「定位 / 读者 / 占位符约定」，章号统一为
  `## 1.`…，删掉与 README/architecture 重复的「运行模型」节，§3.1 并入快速开始引言。
- **占位符全文统一**：命令里用 `<数据目录>` / `<LAN_HOST_IP>` / `<实例端口>` / `<归档>`，
  描述变量的内部路径用 `$DATA_ROOT/<子路径>`；移除 `<DATA_ROOT>`、`/path/to/...`、
  `<你的数据目录>`、`<宿主IP>` 等混用写法。
- **字段参考**（`docs/papermc-template.md`）章号统一为 `## 1.`…，头部统一为定位/读者。
- **安全文档**头部统一为定位/读者，与使用手册互链。
- `AGENTS.md` 新增「文档写作约定」：一个读者任务=一个位置、占位符与标题格式、命令必须可复制、
  禁止写死站点信息、单节篇幅、历史数字只进 ADR/CHANGELOG。
- CI 的 `lint` job 新增 **markdown 链接与锚点校验**（文档改动的回归门禁）。

### 变更（ADR-033：取消 DATA_ROOT 默认路径）

- **`DATA_ROOT` 必须显式指定**：删除平台默认值（原先 Linux `/srv/orzmc`、macOS
  `/Users/Shared/orzmc`、Windows `E:/orzmc`）。现在必须用 `-d/--data-root <路径>` 或
  `export ORZMC_DATA_ROOT=<路径>`，两者都没有时脚本**直接报错**并给出指定方式。
  理由：该目录装全部数据/密钥/备份源，默认值会让人"不知道数据放哪"，也让文档必须写死
  作者机器的路径。
- **行为变更（有意）**：以前不带 `-d` 的命令现在会失败。旧部署 `.env` 里的 `DATA_ROOT`
  仍在，但每次调用需带 `-d`；长期使用建议 `export ORZMC_DATA_ROOT=...`。
- 入口脚本（`orzmc.sh` / `deploy.sh` / `backup.sh` / `restore.sh`）改为先解析 `-d` 再读
  环境变量；`lib/firewall.sh` 直接调用时同样要求。
- 文档：README/AGENTS/usage 删除全部默认路径；快速开始与命令表统一为
  `-d <你的数据目录>`，并补充"选位置要点"（磁盘容量、Windows 原生路径与 Docker 共享
  白名单、备份落在 `DATA_ROOT` 之外）。`install.sh` 的手把手提示同步。
- 测试：删除平台默认断言，新增「`ORZMC_DATA_ROOT` 生效」「未指定时报错并给出指引」。

### 文档（ADR-032：文档收敛，10 → 8 个文件）

- **README 回归落地页**（169 → 68 行）：是什么 / 快速开始 / 常用命令 / 关键约束 / 文档表 /
  安全一句话，不再复述使用手册。
- **删除 `docs/easybot.md`**（与 usage §7 大段重复）：内容并入 `docs/usage.md` §7
  （后台与密钥、插件 `easybot.yml`、验证与 403、可选适配器与微信、运维注意）。
- **删除 `docs/windows-deployment.md`**：压成 `docs/usage.md` 附录 F「Windows 平台要点」。
- **删除 `EXECUTION_PATH.md`**：基线/本地门禁/待办并入 `AGENTS.md`「基线与门禁」，
  状态记录由 CHANGELOG 与 git 历史承担。
- **`docs/papermc-template.md`**（234 → 172 行）只留字段与坑，删掉流程性废话。
- **`docs/architecture.md`** 压缩 ADR-001…022 的历史叙事（保留决策与影响），
  ADR-024…032 保持完整；新增 ADR-032。
- 总量 2567 → ~1800 行，全部互链与锚点已校验（0 失效）。

### 变更（ADR-031：配置最小化）

- **compose 去掉无运行时作用的字段**：删全部 `expose:`（本就不生效，发布端口由 `ports`
  决定）；删 daemon 的 `/etc/timezone` 挂载（`TZ` + `/etc/localtime` 已足够，macOS 宿主
  没有该文件）。128 → 88 行，行为不变。
- **模板瘦身**：`templates/env` 94 → 58 行（按用途分组、去掉重复叙述，只保留 15 个
  有消费者的键 + 可选键注释示例）；`compose.site.yaml` 34 → 22 行；
  `gateway.local.yaml` 精简头部。
- **删除 `templates/env.papermc`**（139 行）：字段名（`PAPERMC_INSTANCE_GROUP` /
  `ENVIRONMENT` / `WORLD_TEMPLATE` / `MAINTENANCE_WINDOW` / `HEALTHCHECK_*` 等）并非
  MCSManager 实例字段，且与 `docs/papermc-template.md` 逐项重复（还写着无协议的
  `25566:25566`）。字段参考唯一来源改为 `docs/papermc-template.md`，该文档同时改为
  可直接录入的固定字符串。
- **`.gitignore`** 只留当前会用到的 3 项；CI 禁入守卫仍覆盖旧目录名（防御纵深）。

### 修复（ADR-030：收尾 ADR-027/028 遗留）

- **Release 打包失效**：`ci.yml` 的 `package` job 仍在 tar 已删除的
  `local.sh` / `lan.sh` / `windows.sh`，打 tag 时 `tar` 直接报错退出 → 没有 tarball，
  `install.sh` 免克隆安装（ADR-018）不可用。已同步文件清单。
- **bash 3.2 兼容**：移除 `lib/common.sh` / `backup.sh` 中的 `mapfile`（bash 4 内建），
  可能为空的数组统一用 `${arr[@]+"${arr[@]}"}` 展开——之前 macOS 自带 bash 3.2 上
  `validate` / `backup --keep` / Windows 分支 `up` 会直接失败。
- **CI 开关用例假阳性**：`ENABLE_EASYBOT=false` 用例原用 `printf >> .env`（同名键首次出现
  优先 → 被忽略）且断言未带 `--profile`。改为 `sed` 原地改键，并断言 `enabled_profiles`
  为空 + `compose_cmd config --services` 无 easybot。
- **`read_env_value` 容错**：剥除 CRLF（Windows 编辑器写出的 `\r` 会让开关/绑定地址静默
  失效），并在注释中明确「同名键首次出现优先」。
- **`firewall` 平台行为**：Linux `show` 的端口正则改为逐端口拼接（原实现末尾 `|` 使
  `grep -E` 匹配全部行）；macOS `apply` 改为打印等价 `pf` 规则（原为 iptables）；
  缺 `.env` 时直接拒绝，不再用缺省值建规则。
- **`init` 不再建 `$DATA_ROOT/caddy/`**（ADR-027 后无边缘层）；已存在的目录不自动删除。
- **默认 `DATA_ROOT` 按平台**（`default_data_root`）：Windows `E:/orzmc`、macOS
  `/Users/Shared/orzmc`、Linux `/srv/orzmc`——与 README/AGENTS 一直宣称的一致。

### 文档

- `templates/env` 补上 `MC_TCP_PORTS` / `MC_UDP_PORTS` / `RCON_PORTS` 注释（ADR-028 已引用）。
- `docs/windows-deployment.md` 不再教用户写 `-RemoteAddress Any` 规则与容器内端口 `23333`，
  改为 `./orzmc.sh firewall apply`（ADR-028）。
- `docs/architecture.md`：合并两处 ADR 节为单一按编号升序列表、删除重复的「已归档 ADR 索引」、
  修正设计目标（去 Cloudflare Tunnel 残留）与交叉引用；新增 ADR-030。
- `AGENTS.md`：修 `-e <edge>` 命令表与已失效的回归命令、`ensure_caddyfile` / `templates/env.*`
  残留、bash 3.2 约定补充（禁用 `mapfile` / 空数组展开）。
- `README.md` / `docs/usage.md` / `docs/papermc-template.md`：清理三档/边缘层/域名 URL 残留，
  修复附录 A 表格结构损坏与失效链接。
- `EXECUTION_PATH.md`：待办前置、状态记录归档、过时事实（`Any` 规则 / 40 项）修正。

### 安全（ADR-028：默认限源）

- **默认只信任局域网**：新增 `LAN_BIND_ADDR`（端口绑定地址，缺省 `0.0.0.0`；可改
  `127.0.0.1` 仅本机）、`LAN_CIDR`（防火墙放行网段，缺省 `192.168.0.0/24`）、
  `ALLOW_EXTRA_CIDRS`（额外来源，如 VPN 网段）。
- 新增 `./orzmc.sh firewall show|apply [--dry-run]`（`lib/firewall.sh`）：幂等重建
  `OrzMC-*` 入站规则并限定来源；Windows 走 PowerShell（UAC 提权），Linux 走 ufw，
  macOS 只打印建议。
- `status` 增加「暴露面」摘要（绑定地址 + 限源建议）。
- 新增 `docs/security.md`：三层模型（容器网络 / 绑定地址 / 防火墙）、三档推荐配置
  （仅本机 / 局域网 / 公网三选一）、自检清单与常见暴露错误。
- ⚠️ 升级提示：若此前把防火墙规则来源设成 `Any`，请执行 `./orzmc.sh firewall apply`
  收回为 `LAN_CIDR`。


### 移除（ADR-027，收敛为只有局域网模式）

- **删除边缘层概念**：只保留局域网直连（面板/EasyBot 发布宿主端口，纯 HTTP）。
  - 删除 `compose.edge.{cloudflare,local,lan}.yaml`、`templates/Caddyfile`、
    `templates/cloudflared-config.yml`、`templates/env.{prod,local}`（三份 env 模板
    合并为单份 `templates/env`）。
  - 删除 `lib/common.sh` 的 `normalize_edge` / `edge_override_file` / `ensure_caddyfile` /
    `ensure_cloudflared_config`；`orzmc.sh -e` 与 `deploy.sh -p/-e/-t` 参数、
    `COMPOSE_PROFILE` 兼容层一并移除。
  - 删除旧入口脚本 `local.sh` / `lan.sh` / `windows.sh`（它们只是已失效参数的包装）。
  - 端口发布内联进 `compose.yaml`：`${LAN_MCS_WEB_PORT:-18090}` / `${LAN_EASYBOT_PORT:-18091}`。
- **对外访问改为站点自备**（DDNS + 端口映射 / 反向代理 / VPN）。⚠️ 面板是 HTTP +
  口令登录：公网暴露前必须加 TLS 反代或改用 VPN（文档已写入安全章节）。
- 运行时：容器 **4 → 3**（无 cloudflared/caddy）；`.env` 必备项 `EDGE` / `CLOUDFLARE_TUNNEL_ID` /
  `DNS_*` / `DOMAIN_*` 不再需要（旧值残留不报错，可删）。
- CI：4 档 `EDGE × ENABLE` 矩阵 → 单档 `init && validate` + `ENABLE_EASYBOT=false`
  最小集 + `LAN_*_PORT` 覆盖用例。

### 移除（ADR-026，daemon 不再对外暴露）

- **新增：面板中转数据模式成为标准拓扑**（MCSManager 10.22 的 `dataPlane=proxy`，
  新装默认）：浏览器终端/控制台/文件管理由面板中转，节点地址固定
  `ws://mcsmanager-daemon:24444`。
  - 删除 `mcs-node` 公网入口：隧道 ingress / Caddyfile vhost 各少一条，**入口 3 → 2**
    （`mcs` / `easybot`）。
  - 删除 `DOMAIN_MCS_NODE`、`LAN_MCS_DAEMON_PORT` 两个变量；`compose.edge.lan.yaml`
    不再发布 daemon 端口；`win_daemon_run` 不再注入 lan 档 `-p 24444`；
    `compose.yaml` 去掉 `extra_hosts: mcs-node.localhost:host-gateway`。
  - `init` 新增 `warn_legacy_data_plane`：检测到面板 `dataPlane != proxy` 时打印修复步骤
    （面板退出会回写配置，故只提示不代改）。**旧装需一次性手工切换**，新装无需操作。
  - **三平台/三档行为统一**：Windows 不再有"lan 档浏览器终端不可用"的例外
    （ADR-020 作废）；面板↔daemon 也不再经隧道（此前 prod 档每次 RPC ~1 s）。

### 变更（Windows daemon 交给 compose）

- **ADR-029**：`DAEMON_PORTS` 为空时，Windows 档的 daemon 直接由 compose 创建（ADR-019
  移除实例自挂载后已可行，本次实测 Docker Desktop 4.95 / compose 29.8）；只有**进程模式
  实例**需要 `-p` 注入时才退回 `win_daemon_run` 的 `docker run`。

### 文档

- 明确**禁止使用面板内置「自助升级」**（10.19+）：容器内自升级会偏离 digest 锁定、
  `git revert` 回滚不了、重建即丢（`docs/usage.md` §5.3、`AGENTS.md` 修改守则 6.1）。
- `DNS_PRIMARY` / `DNS_SECONDARY` 降级为"仅在无 DNS 劫持的宿主有效"（实测 Clash TUN
  下容器仍解析到 `198.18.x`，该配置无效），默认不再写进 `.env` 模板。
- `docs/usage.md` §6.3 整节重写；ADR-005/011/013/014/020 标注为历史。

### 变更（镜像升级）

- **全部服务升级到当前最新发布版**（digest 重新锁定）：

  | 服务 | 旧版 | 新版 |
  |---|---|---|
  | `mcsmanager-web` / `mcsmanager-daemon` | v10.18.0 | **v10.22.0** |
  | `easybot` | 0.0.41 | **0.0.43** |
  | ~~`cloudflared`~~ | 2026.08.14 构建 | 2026.10.5（后随 ADR-027 移除） |
  | ~~`caddy`~~ | — | 已随 ADR-027 从项目中移除（不再有本地 TLS 边缘层） |

  - **MCSManager 10.18 → 10.22 含安全修复**：上游 10.19.0 明确警告“旧版存在潜在安全问题，
    已在 10.20.0 修复”；本仓库此前钉的 10.18.0 落在受影响区间。
  - 10.22.0 新增「面板中转数据模式」：可不再开放 daemon 端口，仅靠面板一个端口运行
    分布式面板（后续可用于取消 `mcs-node` 入口，待评估）。
  - EasyBot 0.0.42/0.0.43：QQ 公/私域 intent 自动降级探测、Telegram 相册多图
    （`sendMediaGroup`）、进程外插件双重 `init` 导致握手失败修复。

### 修复

- **`update-image-digests.sh` 无法刷新全部服务**（ADR-017 拆边缘层后遗留）：
  - `cloudflared` 已移入 `compose.edge.cloudflare.yaml`，脚本仍去 `compose.yaml` 找 → 报
    “未找到服务”并中断（默认全量升级必失败）；
  - `caddy` 完全未覆盖，且它在 `compose.edge.local.yaml` 里的服务键是 `reverse-proxy`；
  - `easybot` 改用**发布 tag**（`EASYBOT_TAG`，缺省 `0.0.43`）：上游 `latest` 的
    label 是 `main`（跟踪 main 分支），直接钉 `latest` 会引入未发布构建。
  - 现在脚本按服务自动定位所在 compose 文件与服务键，默认覆盖 5 个服务。

### 移除（⚠️ 不兼容变更，计划 v0.1.0）

- **移除平台层 `mariadb` 与 `status`(Gatus) 两个服务**（ADR-025）：稳态容器 6 → 4，
  公网入口 4 → 3，`.env` 必需变量 12 → 7、密钥 4 → 2，备份步骤 3 → 2。
  - 依据：`papermc` 库 **0 张表**、两个实例的 LuckPerms 均为 `storage-method: h2`，
    MariaDB 从未被使用；Gatus 只读看板且端点指向公网域名，每 30 s 经 Cloudflare 隧道
    自我轮询（实测每次 ~1 s），反向拖慢访问。
  - 连带代码：`ensure_status_config`、`db_root_pw`/`wait_for_mariadb`/`dump_db_logical`、
    `templates/gatus-config.yml`、`DOMAIN_STATUS`/`STATUS_PORT`/`MARIADB_*`、备份逻辑 dump、
    `ENABLE_MARIADB`/`ENABLE_STATUS` 开关全部删除（`ENABLE_*` 只剩 `ENABLE_EASYBOT`）。
  - 回退：需要时在 `$DATA_ROOT/compose.site.yaml` 站点增量加回（升级换包不丢，ADR-022）。

### 修复

- **工作区换行归一化为 LF**：仓库内所有文本文件曾被 CRLF 化（无 `.gitattributes`），
  在 WSL/Linux/macOS 下直接执行脚本会报 `env: 'bash\r'`；现已统一为 LF。
- 文档漂移：`README.md` 的 `EASYBOT_MEMORY_LIMIT` 缺省值 `1G` → `512M`（与 ADR-024 一致）；
  `docs/architecture.md` §2.2/§2.3 的旧 profile 描述（`profiles: ["local"]`、
  `compose.lan.yaml`）修正为 ADR-017 的 override 模型。

## [0.0.6] - 2026-10-01

### 修复

- **easybot 内存上限缺省值由 `1G` 回调为 `512M`**（`EASYBOT_MEMORY_LIMIT` 仍可调）：v0.0.41
  已修掉空载内存泄漏（上游 #139），放大上限反而会**掩盖**未来的内存回归；恢复与原硬编码值
  一致的紧上限，让异常增长尽快由 OOM/重启暴露（ADR-024，修正 ADR-023 的上限决策）。

## [0.0.5] - 2026-10-01

### 修复

- **easybot 镜像升级到 v0.0.41**（digest `cd0b4e44…` → `23a6eace…`）：含 SQLite 权限加固
  失败不再中止初始化（Windows bind mount 的 `EPERM` 不再退回内存库）、存储降级显式上报
  （`/api/v1/ready` 503）、以及近空载匿名内存泄漏（上游 #139）修复——一并解决 [#14]/[#16]。
- **easybot 内存上限不再硬编码 512M**：改为 `.env` 的 `EASYBOT_MEMORY_LIMIT` 派生
  （缺省 `1G`），消除 `restart: unless-stopped` 下的 cgroup OOM 重启风暴（[#16]）。

### 文档

- `docs/papermc-template.md` 新增「端口映射与多实例分配（Geyser/基岩必读）」：端口必须从
  实例实际配置推导并逐条 `宿主:容器/协议` 显式发布（含 `19132/udp`），多实例宿主端口分配
  范式，`clone-remote-port` 语义，云隧道不承载 UDP（[#15]）。
- `docs/windows-deployment.md` §9.1/§9.4 补「先在 `docker.ports` 发布端口、防火墙规则才
  生效」前提；§10 P2 补宿主 TUN 代理抢路由导致「内网通、外网静默不可达」的判定与策略路由修法。
- `docs/usage.md` 附录 F 新增「平台层各服务内存上限（可调）」表；`README.md` 同步。

## [0.0.4] - 2026-09-11

### 修复

- **Windows**：daemon 创建时检测到 docker 型实例（`processType: docker`）会**自动忽略**
  `DAEMON_PORTS`（不再仅告警），避免 daemon 抢占 25565 → 实例启动报
  `port is already allocated`（[#9]）；三个 `templates/env.*` 的 `DAEMON_PORTS` 默认
  注释置空。
- **daemon 内存/堆对齐**：容器上限与 Node 堆上限由 `.env` 的 `DAEMON_MEMORY_LIMIT`
  （默认 `512M`）/ `DAEMON_NODE_HEAP_MB`（默认 `384`）派生，并**覆盖镜像 CMD**
  （`node --max-old-space-size=<heap> app.js`，命令行 flag 优先于 `NODE_OPTIONS`），
  消除 512M 上限 vs 8G 堆的 OOM kill 风险；daemon 补 TCP healthcheck（[#10]）。
- **实例配置持久化**：纠正「改 JSON 后 `docker restart daemon`」的错误姿势——daemon
  退出时会把内存副本刷回磁盘、覆盖改动；正确顺序为**停 daemon → 改 JSON → 启 daemon**
  （[#12]，`docs/usage.md` §6.5 / `docs/papermc-template.md`）。
- **install.sh**：默认仓库名修正为 `OrzMC/OrzMCDeploy`（原 `orzmc/orzmc-deploy` 请求
  GitHub API 返回 404，免克隆安装的默认路径不可用）；README 一键脚本 URL 补全为真实仓库。

### 新增

- **站点增量挂载点**：`init` 生成 `$DATA_ROOT/compose.site.yaml`，`compose_cmd` 检测到即
  自动 `-f` 追加；站点特有增量（飞书凭据、额外 env/挂载）写这里，升级换包不丢；另支持
  `.env` 的 `COMPOSE_FILE_EXTRA`（空格/逗号分隔，任意路径）（[#11]，ADR-022）。
- daemon 新增 TCP healthcheck（compose 与 Windows `docker run` 两侧同步）。

### 文档

- `docs/usage.md` 新增 §4.5（站点增量 override）；§6.5 重写为「生命周期与配置持久化」
  （配置权威来源/回写时机、`autoStart`/`autoRestart` 语义、手动启停姿势）（[#12]）。
- 新增 ADR-022（#9–#12 四项修复）；`docs/windows-deployment.md` §10 P9/P12/P13、
  `docs/papermc-template.md`、`README.md`、`AGENTS.md` 同步。

## [0.0.3] - 2026-09-10

### 修复

- **Windows**：`win_daemon_run` 补 `MCSM_DOCKER_WORKSPACE_PATH`，docker 型实例 `cwd`
  bind source 不再报 `bind source path does not exist`（[#4]）。
- **还原**：`restore.sh` 取归档顶层目录改用 `{ tar tzf … | head -n1; } || true`，
  消除大归档 SIGPIPE(141) 导致还原中途退出（[#5]）。
- **MariaDB**：healthcheck 改 root 经 unix socket + `MARIADB_ROOT_PASSWORD` 的 innodb
  就绪查询，修复冷数据还原后缺 `mysql@localhost` unix_socket 账号导致的 unhealthy
  误报（[#7]）。
- **Windows**：daemon 裸 `docker run` 补 `--memory 512m`，与 compose 限额对齐（[#3]）。
- **compose**：daemon 补 `MCSM_DOCKER_WORKSPACE_PATH`（macOS/Linux docker 型实例，
  ADR-019 移除 `instances/` 时误删）（[#1]）。
- **Windows**：`win_daemon_run` 相对路径 `DATA_ROOT` 先绝对化再 `win_path`，修复
  `.local-data` 下 `docker run --mount` 报 `invalid mount path`（549f03c）。
- **templates**：`env.local` / `env.lan` 补 `DAEMON_PORTS`（ADR-016 遗漏同步，5c13047）。

### 变更

- **Windows**：daemon 创建/复用时检测 docker 型实例与 `DAEMON_PORTS` 的宿主端口冲突并
  告警；模板/文档注明用 docker 型实例须置空 `DAEMON_PORTS`（[#6]）。
- **compose**：容器资源上限——`mcsmanager-web`/`daemon`/`easybot`/`mariadb` 512M，
  `status`/`cloudflared` 256M（[#2]）。
- **架构**：移除 `instances/` 目录，实例数据统一由 MCSManager 面板管理
  `daemon/data/InstanceData/<uuid>/`（ADR-019）。

### 文档

- 新增 ADR-020（Windows mirrored 下 lan 档节点地址改内网名，浏览器直连不可用）、
  ADR-021（Mac→Windows 迁移四问题修复）。
- `docs/windows-deployment.md`：三档部署/节点/实例/验收全流程（§9）+ 踩坑 P1–P11（§10）。
- `docs/acceptance.md`：Windows 三档实机验收实录。
- `docs/usage.md`：补免克隆安装入口、冷数据还原后 MariaDB healthcheck 说明。

## [0.0.2] - 2026-08-16

### 新增

- **Windows 平台支持**（ADR-015/016）：三平台统一命令；daemon 因实例自挂载 target 含
  驱动器冒号改用脚本化 `docker run`，附 `win_path` / 服务名别名补丁；新增
  `docs/windows-deployment.md`。
- **单 profile + 可插拔边缘层/服务**（ADR-017）：`EDGE=cloudflare|local|lan|none` +
  `ENABLE_EASYBOT`/`ENABLE_MARIADB`/`ENABLE_STATUS`，统一入口 `./orzmc.sh`。
- **免克隆部署**（ADR-018）：`install.sh` + GitHub Release tarball（CI `package` job，
  sha256 校验）。
- **CI 质量门禁**：`lint`（`bash -n` + shellcheck + 模板 YAML + 禁入路径守卫）、
  `validate`（EDGE×ENABLE 组合）、`windows-branch`（Windows 分支单测）。

### 修复

- 新版 shellcheck 对测试 mock 的 SC2317 误报（ca9d53a）。
- `orzmc.sh` 可执行位缺失（`git update-index --chmod=+x`，3aa4cc9）。
- tag 推送未触发 CI，`on.push` 增加 `tags:['v*']`（a52b72f）。

## [0.0.1] - 2026-08-15

### 新增

- 首个对外发布：Docker Compose 平台层——MCSManager Web/Daemon、EasyBot 统一 IM 网关、
  MariaDB 应用数据库、Gatus 统一状态页、cloudflared / Caddy 边缘层。
- 三档部署：`prod`（Cloudflare Tunnel）、`local`（Caddy `.localhost`）、`lan`（无边缘层，
  4 源站发宿主端口）。
- 运行时与数据分离（运行时在仓库、数据/密钥在 `$DATA_ROOT`）与整机 `backup.sh` /
  `restore.sh` 迁移。
- 文档：`README`、`docs/architecture.md`（ADR-001–014）、`docs/usage.md`、
  `docs/easybot.md`、`docs/papermc-template.md`。

[0.2.0]: https://github.com/OrzMC/OrzMCDeploy/compare/v0.1.2...v0.2.0
[0.1.2]: https://github.com/OrzMC/OrzMCDeploy/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/OrzMC/OrzMCDeploy/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/OrzMC/OrzMCDeploy/compare/v0.0.6...v0.1.0
[0.0.6]: https://github.com/OrzMC/OrzMCDeploy/compare/v0.0.5...v0.0.6
[0.0.5]: https://github.com/OrzMC/OrzMCDeploy/compare/v0.0.4...v0.0.5
[0.0.4]: https://github.com/OrzMC/OrzMCDeploy/compare/v0.0.3...v0.0.4
[0.0.3]: https://github.com/OrzMC/OrzMCDeploy/compare/v0.0.2...v0.0.3
[0.0.2]: https://github.com/OrzMC/OrzMCDeploy/compare/v0.0.1...v0.0.2
[0.0.1]: https://github.com/OrzMC/OrzMCDeploy/releases/tag/v0.0.1
[#1]: https://github.com/OrzMC/OrzMCDeploy/pull/1
[#2]: https://github.com/OrzMC/OrzMCDeploy/pull/2
[#3]: https://github.com/OrzMC/OrzMCDeploy/pull/3
[#4]: https://github.com/OrzMC/OrzMCDeploy/issues/4
[#5]: https://github.com/OrzMC/OrzMCDeploy/issues/5
[#6]: https://github.com/OrzMC/OrzMCDeploy/issues/6
[#7]: https://github.com/OrzMC/OrzMCDeploy/issues/7
[#9]: https://github.com/OrzMC/OrzMCDeploy/issues/9
[#10]: https://github.com/OrzMC/OrzMCDeploy/issues/10
[#11]: https://github.com/OrzMC/OrzMCDeploy/issues/11
[#12]: https://github.com/OrzMC/OrzMCDeploy/issues/12
[#14]: https://github.com/OrzMC/OrzMCDeploy/issues/14
[#15]: https://github.com/OrzMC/OrzMCDeploy/issues/15
[#16]: https://github.com/OrzMC/OrzMCDeploy/issues/16
