<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-wordmark-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/logo-wordmark-light.svg" />
    <img alt="RelayHub" src="assets/logo-wordmark-light.svg" width="300" />
  </picture>

  <p><strong>v2.6.0</strong> · 面向自建与 Homelab / NAS 生态的纯 Rust 单二进制统一告警接收、多渠道通知路由与均衡插件化中心</p>
  <p><code>Rust Single Binary</code> · <code>linux/amd64 &amp; linux/arm64</code> · <code>Zero External CDN</code></p>
</div>

# RelayHub v2.6.0

**RelayHub** 是一款面向自建与 Homelab / NAS 生态的纯 Rust 单二进制统一告警接收、多渠道通知路由与均衡插件化中心（`linux/amd64` & `linux/arm64` 原生双架构镜像，零外部 CDN 依赖）。

---

## 核心特性（v2.6.0）

> **v2.6.0 更新亮点**：
> - **官方插件离线锁升级 `plugins-v2.5.0`**：内置 18 个纯 Rust 官方插件离线商店源（`bundled://`），断网或受限网络亦可一键按需安装；
> - **自托管移动端 PWA 化体验**：零外部 CDN 依赖，提供完整 Manifest / 图标集、Service Worker 离线兜底页、`standalone` 安全区适配与快捷刷新；
> - **投递送达率归因分析与模板实时演练**：新增 `GET /api/admin/deliveries/analytics` 送达率与 8 类失败归因可视化下钻，以及通知模板在线实时预览与受控 `[演练]` 工作台（`POST /api/admin/templates/drill`）；
> - **工程与测试门禁加固**：统一临时目录安全清理守卫，以及无头 Chromium / 真容器 E2E 超时与资源回收护栏。

1. **均衡插件化架构（默认极简 · 按需安装）**
   - **Core 内置 4 大高频通知渠道**：`qywx`（企业微信自建应用，含 `access_token` 缓存、过期自动刷新重试与 UTF-8 安全截断）、`bark`、`telegram`（安全 HTML 转义 + 图文发送）、`webhook`；
   - **内置全部 18 个官方插件离线商店源（`bundled://`）**：镜像已为当前架构预打包全部 18 个纯 Rust 官方插件（位于只读 `/opt/relayhub/official-plugins`），**首次启动绝不强制开启**，在 Web 后台「插件中心 -> 插件商店」**即使断网或无法直连 GitHub 也可一键按需安装并启用**：
     - `emby_adapter`：Emby 媒体通知适配器（兼容 JSON / multipart / form-urlencoded，提取季集/评分/规格/海报与详情链接，自动注册 4 套中文 MiniJinja 模板并上报监控）；
     - `ops_adapters`：运维三合一适配器（PVE / Gotify 入站、Watchtower 容器更新报告解析、哪吒监控通知增强钩子、定时 HTTP 服务健康巡检）；
     - `channels_ext`：扩展通知渠道合集（飞书、钉钉、Discord、Email SMTP、PushDeer、Server酱³、Gotify、ntfy 与 Pushover 共 9 个通知渠道）；
     - `qywx_bot`：企业微信双向加密回调（纯 Rust `WXBizMsgCrypt`、时间戳防重放、跨进程文件锁持久去重与交互运维指令）；
     - `ndu_monitor`：更新监控（直接监控 DockerHub / GHCR 镜像和 GitHub Release 并通过 RelayHub 路由发送更新通知）；
     - `baiyun_traffic`：白菜云流量监控（采集订阅用量，在监控中心展示状态并按每日报告窗口推送流量报告）；
     - `muse_inbox`：Muse 收件箱（接收企业微信应用加密回调回复消息，去重入箱供 Muse 读取，可选自动回执）；
     - `analytics_dashboard`：多维统计大盘与告警报表（只读观测 24h/7d 告警流量，纯 SVG 自托管大盘、定时日报/周报与防公式注入 CSV/JSON 导出）；
     - `silence_oncall`：静默排班与值班分派（周期性静默窗口含跨午夜、一次性维护日历、紧急关键词穿透与值班轮换自动分派，含独立可视化排班页）；
     - `webhook_studio`：多源 Webhook 接入与调试台（统一接入 Alertmanager、Grafana、Uptime Kuma、GitHub、GitLab 与通用 JSON Webhook，内置 fail-closed 强验签与交互式调试台）；
     - `public_ip_monitor`：公网 IP 变更监控（定时通过多源探测本机出口公网 IPv4/IPv6，变更时经指定路由发送通知并同步上报 Monitor 状态）；
     - `ai_triage_hook`：AI 告警初诊与一句话摘要（基于 OpenAI-compatible LLM 的通知前置钩子，严格脱敏 PII 与密钥，异常/超时无阻塞降级放行）；
     - `brideck_status`：BriDeck 状态监控（单向只读轮询 BriDeck 状态摘要，异常或恢复时按路由发送脱敏通知）；
     - `git_ci_adapter`：Git 与 CI/CD 入站适配器（统一接收 GitHub、GitLab、Gitea/Forgejo、Woodpecker CI 与 Drone CI Webhook，支持常量时间验签与降噪过滤）；
     - `media_arr_adapter`：统一影音与 \*arr 入站适配器（一站式接收 Jellyfin、Plex、Sonarr、Radarr、Prowlarr、qBittorrent、Transmission 与 MoviePilot Webhook）；
     - `nas_storage_adapter`：NAS 与存储告警适配器（统一接入 Synology DSM、TrueNAS、Unraid、Proxmox VE 与 OpenMediaVault 存储与虚拟化告警）；
     - `rss_release_watcher`：RSS / Atom / GitHub Release 订阅监控（多源定时轮询、ETag 条件请求、首次静默建基线与严格 SSRF 防护）；
     - `tls_domain_monitor`：TLS 证书与域名到期监控（定时巡检多目标 TLS 证书链与剩余天数，支持 RDAP/WHOIS 域名到期分级预警与续签恢复通知）。
   - **零密钥隔离执行环境**：插件子进程严格清空宿主环境变量，仅注入 `RELAYHUB_HOST_URL` / `RELAYHUB_PLUGIN_ID` / `RELAYHUB_PLUGIN_TOKEN`（按 Scope 授权）与专属数据目录；远程/离线安装强制校验 SHA-256 与安全归档边界（拒绝路径穿越、符号链接、超限解压）。

2. **全链路入站鉴权兼容与严格安全隔离**
   - **入站推送与非公开插件路由**（`/v1/notify`、`/notify/{route_id}`、`/api/service/notify*` 以及非公开插件入站别名）统一支持 4 种鉴权方式（常量时间比对）：
     - `X-RelayHub-Token: <API_TOKEN>`
     - `Authorization: Bearer <API_TOKEN>`
     - `X-Gotify-Key: <API_TOKEN>`（原生兼容 Proxmox VE / Gotify 客户端）
     - `?token=<API_TOKEN>` 查询参数（原生兼容 Emby / Watchtower / 简单脚本 Webhook）
   - **凭据彻底防泄露剥离**：宿主向插件转发入站请求前自动剥离 `Authorization`、`Cookie`、`X-RelayHub-Token`、`X-Gotify-Key` 等敏感请求头以及 `?token=` 查询参数；日志与错误响应自动脱敏。
   - **管理后台严格隔离**：`/api/admin/*` 管理接口**绝不接受 `?token=` 或 `X-Gotify-Key`**，仅接受 Web 会话 Cookie（含 CSRF 防护）或 `Authorization: Bearer` / `X-RelayHub-Token`。

3. **安全管理台与数据治理**
   - **零日志明文 + SQLite 原子凭据存储（`queue.db` `system_secrets` 表，权限 `0600`）**：全新启动进入未初始化安全封锁态，通过 WebUI 首次初始化向导创建管理员账号（Argon2id 哈希落盘），同时自动生成 64 位 `API Token`、64 位 `Webhook Secret` 与会话签名密钥，全程零日志明文打印；旧版 `/data/secrets.json` 升级时自动无缝迁移并归档为 `secrets.json.migrated`；在线热备自动剥离凭据且恢复备份绝不覆盖当前管理员凭据；
   - **管理员改名与改密**：支持 Web 后台及 `POST /api/admin/profile`（兼 `/api/admin/account`）修改管理员用户名与密码，变更后立即递增 `session_version` 踢掉全部历史会话；
   - **极简设置、原子导入导出与在线热备**：支持 `GET /api/admin/export` / `PUT /api/admin/import`（跨 SQLite 与 `runtime_config.json` 两阶段原子事务，失败自动回滚）、SQLite 在线热备份与下载（`/api/admin/backups/*`）及历史记录按天自动清理；
   - **100% 无损接管 MediRecv v1.3.0**：保留 `POST /webhook`（HMAC-SHA256 验签与去重冷却）、`GET /queue`、`POST /ack`、`GET/PUT /config` 与超时未确认告警双轨升级。

---

## 快速启动（Docker Compose · 零门槛开箱即用）

官方 `docker-compose.yml` 默认使用命名卷 `relayhub-data:/data`（启动时入口脚本会自动确保 `/data` 属主正确并立即降权至非 root `10001:10001`、零 root capability 运行主进程，同时内置健康检查与官方离线插件源），**无论使用命名卷还是宿主机目录挂载均无需手动 `chown`**：

```bash
docker compose up -d
```

浏览器打开 `http://<宿主机IP>:18118/admin` 完成首次初始化并进入管理后台：
1. 首次访问会自动进入「首次初始化 · 创建管理员」页面，设置管理员用户名与密码后自动登录（全程零日志明文凭据；如用于 CI/自动化无人值守编排，可通过环境变量 `RELAYHUB_ADMIN_PASSWORD` 静默初始化）；
2. 登录后可在「安全与凭据」查看或轮换 `API Token` 与 `Webhook Secret`，在「通知路由」创建内置渠道（企微 / Bark / Telegram / Webhook）与路由；
3. 按需打开「插件中心 -> 插件商店」，一键安装并启用任意内置官方插件（共 18 个，断网/NAS 环境自动走 `bundled://` 内置官方源）。

### 进阶：宿主机目录挂载（Bind Mount）与 Kubernetes 非 Root 部署

如需将数据目录直接映射到宿主机（例如 `./data`），按 `docker-compose.yml` 中的注释将 `relayhub-data:/data` 切换为 `./data:/data` 后直接启动即可——容器入口脚本会在启动时自动安全修复持久化目录属主（不跟随符号链接、不跨越嵌套挂载点）并立即降权至 `10001:10001` 运行 `relayhub`，**无需手动执行 `chown`**。

> 如需显式以非 root 模式启动（例如 `user: "10001:10001"`）或设置 `RELAYHUB_AUTO_CHOWN=false` 关闭自动修复，请先在宿主机预先赋权：
> ```bash
> mkdir -p ./data && chown -R 10001:10001 ./data
> ```

在 **Kubernetes** 中启用 `runAsNonRoot: true` 时，由于镜像元数据默认以入口脚本启动后再降权至 `10001:10001`（未硬编码 `USER` 指令），若仅设置 `runAsNonRoot: true` 而不指定 UID 会被 kubelet 拒绝启动，**必须同时声明 `runAsUser: 10001` 与 `runAsGroup: 10001`**（并配合 `fsGroup: 10001` 或预先将持久化目录属主设为 `10001:10001`）：

```yaml
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    runAsGroup: 10001
    fsGroup: 10001
  containers:
    - name: relayhub
      image: ghcr.io/ydddj/relayhub:v2.6.0
      securityContext:
        allowPrivilegeEscalation: false
        capabilities:
          drop: ["ALL"]
```

---

## 常见推送源无缝迁移示例

### 1. 通用业务通知（`/v1/notify`、`/notify/{route_id}`、`/api/service/notify`）

```bash
# 方式 A：Authorization Bearer 请求头（推荐）
curl -X POST "http://127.0.0.1:18118/v1/notify" \
  -H "Authorization: Bearer <API_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"route_id":"ops_alert","title":"备份完成","content":"每日增量备份已成功归档"}'

# 方式 B：?token= 查询参数 + 路径指定路由
curl -X POST "http://127.0.0.1:18118/notify/ops_alert?token=<API_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"title":"任务完成","content":"同步脚本执行成功"}'

# 方式 C：指定 template_type + template_vars 按模板渲染（可显式传 title/content 覆盖对应字段）
curl -X POST "http://127.0.0.1:18118/v1/notify" \
  -H "Authorization: Bearer <API_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"route_id":"ops_alert","template_type":"generic.notify","template_vars":{"title":"备份完成","summary":"每日增量备份已成功归档"}}'
```

### 2. Emby Webhook（启用 `emby_adapter` 插件）
在 Emby 后台 -> Webhooks 添加通知地址（使用 `?token=`，无需自定义 Header）：
```text
http://<relayhub>:18118/api/service/emby/notify/<route_id>?token=<API_TOKEN>
```

### 3. Proxmox VE / Gotify（启用 `ops_adapters` 插件）
在 PVE 管理台 -> Datacenter -> Notifications -> Add Gotify：
- **Server URL**：`http://<relayhub>:18118/api/service/pve/notify/<route_id>`（PVE 会自动追加 `/message` 并携带 `X-Gotify-Key` 请求头）
- **API Token**：填写 RelayHub 的 `<API_TOKEN>`

### 4. Watchtower（启用 `ops_adapters` 插件）
将 Watchtower 通知 Webhook 指向：
```text
http://<relayhub>:18118/api/service/watchtower/notify/<route_id>?token=<API_TOKEN>
```

### 5. 哪吒监控（启用 `ops_adapters` 插件的 `notify_hook`）
将哪吒通知 Webhook 指向 `/v1/notify?token=<API_TOKEN>` 或 `/api/service/notify`（请求体含 `route_id`、`title`、`content`），插件仅在命中哪吒专用路由或显式来源标识时自动美化图标并上报 `nezha:<node>` 监控实体，绝不误伤普通业务告警。

### 6. 企业微信双向回调（启用 `qywx_bot` 插件）
在企微自建应用 -> 接收消息 API 填写公开回调 URL（无需 API Token，由插件通过 `WXBizMsgCrypt` 独立验签解密）：
```text
https://<your-domain>/api/plugins/qywx_bot/callback
```

---

## 独立官方插件商店与离线兜底源（v2.1.0 四仓解耦）

- **独立官方插件商店仓**：自 `v2.1.0` 起，官方插件已彻底解耦至独立商店仓库 [`ydddj/relayhub-plugins`](https://github.com/ydddj/relayhub-plugins)（默认在线商店源：`https://raw.githubusercontent.com/ydddj/relayhub-plugins/main/catalog.json`）；
- **无重启在线热更新**：官方插件独立迭代发版后，用户可在 Web 管理台「插件中心 -> 插件商店」直接一键安装或升级至最新版本，**无需等待主程序发版、无需重新拉取主镜像、无需重启容器**；
- **内置官方离线兜底源（`bundled://`）**：官方镜像默认构建模式（`PLUGIN_BUNDLE_MODE=release`）通过 `official-plugins.lock.json` 与 `SHA256SUMS` 双重强校验预置对应架构的全部 18 个官方插件包于只读目录 `RELAYHUB_BUNDLED_PLUGINS_DIR=/opt/relayhub/official-plugins`（对运行用户 `10001` 只读），断网或受限网络环境亦可一键离线安装；同时支持 `local`（本地预打包目录注入）与 `none`（纯在线极速最小镜像）模式；
- **多架构与升级策略**：远程商店源按当前架构（`linux-amd64` / `linux-arm64`，可通过 `RELAYHUB_ARCH` 覆写）自动解析 `downloads.<arch>`；当远程源发布更高版本时自动覆盖内置版本提示升级，所有远程与离线安装包均强制校验 64 位 SHA-256。

---

## 镜像发布与校验和核验

官方 GHCR 多架构镜像（`ghcr.io/ydddj/relayhub`，支持 `linux/amd64` + `linux/arm64`）默认通过本机 Docker Buildx（`scripts/publish_ghcr_local.py`）执行双架构打包直推至 GHCR，并自动生成与上传公开仓 Release `SHA256SUMS` 校验指纹（私有源码仓的 `.github/workflows/ghcr.yml` 仅保留为 `workflow_dispatch` 手动回退通道，不再通过 GitHub Actions `push` 自动构建，也不默认附加 Actions OIDC Cosign 签名）：

- **不可变版本发布（`vX.Y.Z` / `X.Y.Z` + 公开仓 Release `SHA256SUMS`）**：发布前强制校验 `--release-tag` 与 `Cargo.toml` 版本一致，且若远端同名精确版本标签（`vX.Y.Z` / `X.Y.Z`）或公开仓 Release `SHA256SUMS` 已存在不同摘要则立即拦截，绝不静默覆盖历史版本；同次发布按 SemVer 同步推进浮动小版本标签 `vX.Y` 与 `latest`。
- **滚动主干构建（`latest` / `sha-<short>`）**：滚动构建仅更新 `latest` 与 `sha-<short>` 标签，不会修改已发布的 `vX.Y.Z` / `X.Y.Z` 不可变版本标签及公开仓 Release 资产。

### 核对 `SHA256SUMS` 镜像摘要

从 `https://github.com/ydddj/relayhub/releases` 下载对应版本的 `SHA256SUMS`，并核对多架构 manifest digest 与分架构（`linux/amd64`、`linux/arm64`）digest：

```bash
# 查看远端多架构 manifest digest 及各平台 digest
docker buildx imagetools inspect ghcr.io/ydddj/relayhub:v2.6.0

# 查看本地已拉取镜像的 RepoDigest
docker inspect --format='{{index .RepoDigests 0}}' ghcr.io/ydddj/relayhub:v2.6.0

# 与 Release 发布的 SHA256SUMS 逐项比对
cat SHA256SUMS
```

> 生产环境建议按不可变 digest 固定部署：`ghcr.io/ydddj/relayhub@sha256:<manifest_digest>`。

---

## 从 MediRecv 数据卷无损迁移

直接挂载原有 MediRecv 数据目录即可；容器默认启动时会自动将目录属主安全修复为 `10001:10001` 并降权运行（如显式指定 `--user 10001:10001` 或 `RELAYHUB_AUTO_CHOWN=false`，需先手动执行 `chown -R 10001:10001 /path/to/medirecv_data`）：

```bash
docker run -d --name relayhub \
  -p 18118:18118 \
  -v /path/to/medirecv_data:/data \
  ghcr.io/ydddj/relayhub:v2.6.0
```

## 防锁死：重置管理员账号与密码（即时热加载，无需重启容器）

```bash
docker exec -it relayhub relayhub reset-password
# 指定新密码：
docker exec -it relayhub relayhub reset-password --password 'YourNewStrongPassword123'
# 同时修改用户名与密码：
docker exec -it relayhub relayhub reset-password --username opsadmin --password 'YourNewStrongPassword123'
```

## 本地研发与质量门禁

```bash
make ui-check        # JS 语法 + UI_STANDARD.md 静态门禁
make test            # Core Rust 单元与集成测试
make clippy          # Core Clippy 零告警检查
make docker-e2e      # 构建 relayhub:2.6.0 镜像并执行真容器全链路 E2E（支持 PLUGIN_BUNDLE_MODE=release|local|none）
```
