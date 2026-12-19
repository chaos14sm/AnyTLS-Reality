# AnyTLS-Reality


sing-box / Xray-core 一键管理脚本，**支持 AnyTLS + Reality**。

界面、菜单编号和操作习惯参考并派生自 [mack-a/v2ray-agent](https://github.com/mack-a/v2ray-agent)（v2ray-agent 目前没有 AnyTLS + Reality 这个组合），安装后直接输入 `atr` 进入管理菜单。本项目是独立的派生作品，与 v2ray-agent 官方无关联。

> **项目状态**：开发期间在隔离沙箱中，用真实的 sing-box / Xray / mihomo / nginx 二进制做过端到端验证（包括 AnyTLS + Reality 的回环握手）。2026-10-25 又在一台全新的 Debian 13 VPS（systemd 257、nginx 1.26）上做过一次完整的实机审计（v1.2.5）：真实 systemd 服务管理与沙箱、nginx 降权到 `atr-nginx`、真实 iptables 端口跳跃、各协议的真实数据转发（含 Windows 上的 sing-box 客户端经公网连接、官方 NaiveProxy 客户端、Xray 原生 XHTTP 客户端）、事务回滚与恢复、订阅撤销、DNS rebinding 对照实验，以及用 `strace` 核对凭据不出现在命令行上；v1.2.6 增加了相关修复；v1.2.7 进一步修复证书崩溃恢复和防火墙事务边界；v1.2.8 增加同核心自检与 Reality 共享/独立配置，并在原 Debian 13 VPS 上重新回归。详见 CHANGELOG.md 和随版本提供的测试报告。**仍未在真实服务器上验证**的：acme.sh 真实签发与 DNS API、WARP 注册、IPv6 专属流程与 NAT64、RHEL 系 + SELinux、arm64、BBR/DD、长时间压力测试。建议先在测试机上试用，遇到问题请到 Issues 反馈。

## v1.5.1 — 旧版升级、双核心端口交接与故障恢复（2026-12-20）

### 从 v1.4.3 或 v1.5.0 升级

1. 先备份安装目录、现用脚本和证书记录。在维护窗口内替换管理脚本，使用 `atr version` 确认显示 v1.5.1。菜单 17 只会从所配置的远程仓库下载，尚未上传到该仓库的版本请使用本地发布文件。
2. 用 `atr repair-users` 预览旧账号中重复的密码和 UUID。没有冲突就跳过修复。需要处理时，核对列表后运行 `atr repair-users --apply`。每组按状态文件中的顺序保留第一份值，其余只重建重复字段，所有变更一次提交。受影响的客户端要更新，已有订阅链接保持不变。若还需撤销旧订阅，请另外更换订阅链接。
3. 运行 `atr restart`。它会从 state.json 重新生成配置，通过核心原生校验后备份、提交并重启。该操作会短暂打断连接，直接手改的核心 JSON 会被覆盖。不要把 `atr reload-core` 当作升级入口。
4. 运行 `atr status` 检查服务和监听，再运行 `atr selfcheck`。若提示事务未完成，请保留备份和标记，用 `atr recover` 重试。重新申请证书使用 EC-384，现有证书继续沿用。

### 本次修复

- 两个核心都有其他入站时，按 TCP/UDP 和端口决定哪个服务先释放监听，同时支持双向交换。服务到达 active 后，用 ss 核验核心主进程与监听归属。缺少 ss 时退回端口检查。无冲突时先确认新核心就绪。断电或异常中断后的恢复会先停止可能残留的托管服务。
- 菜单 16 第 6 项与 `atr update-geo` 共用加锁流程。菜单仅操作所选核心。下载失败保留对应旧文件，部分成功会重载并返回失败。无变化且没有待重试的重载时不重启。重载失败记录在安装目录的 .geo-reload-pending，下次更新会重试。Geo 文件逐个替换，不随配置事务整体回滚。
- 添加 Geo 定时任务、补充 ACME 任务及卸载时，读取原任务表异常会取消写入。卸载仅移除本脚本创建的 Geo 任务。脚本自身更新会核验旧脚本备份，并在替换失败时报告错误。
- 重新获取并编译 Potatso 规则，提交仍为 `b64a861c88f2ffd70fbacb9bd1b52c43cd580340`，22 个 MRS 和 598 条主规则。已导入相同快照的手机无需仅为本次规则更新重新导入。凭据发生变化的账号仍需更新节点。

详见 [测试报告](TEST-REPORT.md) 和 [上游核对记录](UPSTREAM-REVIEW.md)。

## v1.5.0 — TLS、DNS 与双核心配置维护（2026-12-19）

本版逐项对照 v2ray-agent 的 v3.5.43、v3.5.44、v3.5.45、v3.6.1、v3.6.2 源码，结合本项目的统一状态与配置事务实现更新。来源固定提交与逐项处理记录见 [UPSTREAM-REVIEW.md](UPSTREAM-REVIEW.md)。

- HTTP-01、Cloudflare DNS API、阿里云 DNS API 申请证书统一使用 `ec-384`。已有证书继续按原记录复用/续签，重新申请时采用新参数。导入证书仍走现有校验与恢复流程。
- Xray 的域名专用 DNS 解锁服务器加入 `skipFallback: true`，只参与匹配域名的查询，避免成为其他域名的回退服务器。公网出口的 DNS 地址过滤和 `ForceIP` 继续生效。
- Xray 各种公开协议入站在需要域名分流时统一启用 `routeOnly` 嗅探，涵盖 WS、Trojan、XHTTP 和白名单场景。两个核心的来源限制、公网出口限制、白名单、黑名单及默认出站顺序经过回归。
- 提交前核验协议与核心组合、用户字段和凭据唯一性。UUID 按大小写不敏感查重，不同用户共用密码会明确报错。旧状态的批量修复步骤见上面的 v1.5.1 升级说明。
- 核心切换时，端口不冲突则先启动并确认新核心 active，再停止待退役核心。复用端口时在配置事务中先释放旧监听，失败后恢复旧配置。追加保留其他核心、账号及分流，清空重装从默认状态生成配置。
- Geo 更新使用同一事务锁。下载、文件替换、定时任务写入或服务重载失败均返回失败。Geo 数据按文件独立更新，部分下载失败时保留该文件旧版本、重载成功下载的文件，并报告本轮失败。
- 按用户要求删除脚本更新流程中的来源提示，原有语法、脚本名称、版本及备份检查继续执行。

Potatso 规则已默认重新获取上游最新 release，固定到 `b64a861c88f2ffd70fbacb9bd1b52c43cd580340`。源构建时间 UTC 2026-12-18 23:02:17，原文件 SHA256 为 `52045fad460406630fa1254289cd9f9e8cf4d585394f3a8d0524c5e006c22c23`。原规则 58,793 条，适配后 58,849 条，以 598 条主规则和 22 个预编译 MRS 保留匹配内容与优先级，MRS 合计 522,264 字节。维护工具继续逐个反向读取二进制并校验域名覆盖，记录固定编译器来源和校验值。

升级时备份完整安装目录并替换管理脚本，执行 `atr restart` 应用配置。需要最新手机规则时运行 `atr qr potatso [用户]`，重新导入配置。菜单入口为 7 → 8 → 4。公开旧 MRS 快照继续为已导入配置提供下载，短期私有配置/图片延续五分钟签名与撤销逻辑。Exclave、Shadowrocket 延续 v1.4.1 的纯节点格式。

v1.5.0 在独立 Linux 目录中做原生核心配置校验和回环 HTTPS 测试，当时服务管理通过模拟调用验证，详细范围和限制见 [TEST-REPORT.md](TEST-REPORT.md)。

## v1.4.3 — Potatso 完整 MRS 分流配置与私有二维码（2026-11-07）

本版用 **Potatso** 替换旧的完整配置二维码入口。已删除 Stash 的生成函数、内置大规则模板、菜单和 `atr qr stash` 命令；生成/查看新版配置时会清除旧客户端二维码记录、对应私有 YAML 和图片。Exclave、Shadowrocket 延续 v1.4.1 的纯节点载荷，其他协议的通用二维码保留。

Potatso 使用用户在 iOS 27.0.1 / Potatso 3.1.0 上实机验证通过的方案：三个协议可同时导入，全部境外流量由单个 `PROXY` 手动选择组决定使用哪个协议，国内直连并保留原广告拦截。不是按聊天、视频等业务给同一 VPS 分配不同“服务器”。

### 入口与导入

- 菜单 **7 → 8 → 4：Potatso 完整 MRS 分流配置与二维码**。
- `atr qr potatso [用户]`：生成/刷新 Potatso 配置和扫码入口，省略用户处理全部用户。
- 安装后的客户端生成、账号展示、`atr qr regenerate [用户]` 也包含 Potatso 输出；`atr qr links [用户]` 保留原节点二维码查看，并刷新 Potatso 短期入口。
- `atr qr revoke [用户]`：删除该用户私有二维码、在线配置副本和本地离线包；公开 MRS 规则缓存保留，避免破坏已导入客户端的后续规则下载。已下载或已导入的凭据不随网址撤销而失效。

在 Potatso 应用内扫描直接 HTTPS 配置地址，选择导入节点、代理组、规则、规则提供者及 DNS。关闭该短期配置地址的 Auto Update，使用 **Rule 模式**，确认所有 MRS 已下载成功，再选择协议连接。MRS 是编译格式，客户端可能不能逐条列出其中的域名；主规则数较少不代表丢失广告列表。

Potatso 可导出脚本已部署的 AnyTLS（Reality/TLS）、HY2、VLESS Reality（Vision/gRPC/XHTTP）、VLESS TLS（Vision/WS/XHTTP）、VMess WS、Trojan。Naive、TUIC、VMess HTTPUpgrade 当前不生成未经验证的映射，会明确列出跳过。用户实机验证覆盖 AnyTLS+Reality、HY2、Xray VLESS+Reality+Vision；其余映射按官方格式实现，未承诺所有客户端版本均完成网络验收。HY2 使用 Potatso/Mihomo 的 password、ports、down 字段；自动模式省略带宽，Potatso 上传由其自身 BBR 处理。TLS/Reality 验证保持开启。

### 内置 MRS 模板

本次默认重新拉取 [Moshel / Johnshall 的 sr_cnip_ad.conf](https://github.com/Johnshall/Shadowrocket-ADBlock-Rules-Forever/blob/release/sr_cnip_ad.conf)，固定提交 `bd1a4e95a4f36ea30055e2ba27975c8601e8a412`，源构建时间 UTC 2026-11-05 23:02:51，源 SHA256 `f6ab800f2c39e4b72e5952fa8804eaf216d350600586c60b8684acc5d91286ad`。

原 53,676 条出站规则，加上既定的私网/系统域名绕过与明确域名策略后为 53,732 条。保留原顺序，将连续的广告域名 REJECT 段编译为 **23 个 MRS 文件**，主规则为 **599 条**；53,156 条广告域名数据未删减，IP 规则、代理例外、国内 GeoIP 和最终代理仍保持原位置。每个二进制文件都反向读取，校验域名匹配覆盖集合一致。节点配置约 32 KB，MRS 合计 483,990 字节，避免已实测启动失败的大型逐条／内联域名配置。

模板和预编译 MRS 全部内嵌于单文件脚本。VPS 生成配置只需要已有的 Python 3 标准库和 qrencode，不会现场安装编译器或访问 GitHub 下载规则。MRS 编译器仅在维护/构建机器使用，固定官方 MetaCubeX/mihomo v1.19.33，下载和执行前核对官方发布元数据及 SHA256。

明确设置引导 DNS `223.5.5.5`、`223.6.6.6`，供原有两个域名形式的 DoH 地址引导解析。原 HTTP 重写与 MitM 不属于本版出站规则实现，未启用解密或安装 CA。规则数据按 **CC BY-SA 4.0** 保留 Moshel / Johnshall 署名及来源，程序代码继续 AGPL-3.0。

### 私有配置与公开规则隔离

节点 YAML、二维码原图和注册表只供 root 读取；需要网站服务的副本仅对专用 Nginx 组可读。二维码本机生成，不调用第三方二维码 API，节点载荷通过 stdin 传入生成器。

只有具备可信且未来五分钟仍有效的证书、域名直接指向本机、已运行受管理 HTTPS 且已应用新版路由时，才签发导入二维码。配置 YAML 与二维码图片共用 **300 秒截止时间**；缺签名/篡改返回 403，合法过期返回 410，撤销或节点变更使旧资源立即失效。刷新会删除上一张 Potatso 导入图片；发布前检查运行中的配置入口和 MRS 入口。私有路径关闭日志/缓存，带 no-store/no-referrer/noindex/nosniff 响应头。

MRS 文件只包含已公开的规则数据，不含密码、UUID、公钥或用户配置。它们位于独立的 `qr/mrs/<快照>/` 目录，通过 HTTPS `/p-rules/<快照>/<内容哈希文件名>.mrs` 下载，独立限流并允许缓存；**不会随私有配置二维码过期或撤销**。旧快照保留以服务已导入配置。它们没有自己的节点连接权限，也不会让外界读取私有 YAML、注册表或本地文件包。

没有可信 HTTPS 或缺少新路由时，不创建明文 HTTP 入口、不生成不可用的一键二维码。只提供本地 YAML 及 `clients/<用户>/potatso-offline.zip` 文件包（含全部 MRS）。离线包需要在客户端导入/关联各个本地 MRS，单独 YAML 不足以完成规则导入；尚未验证客户端可自动批量导入 ZIP。Exclave/Shadowrocket 本地纯节点 PNG 照常可用。

### 升级与维护

升级前保留完整备份。替换已保存的管理脚本后，执行 `atr restart` 应用新路由及独立限流区域，再执行 `atr qr potatso [用户]`。前一命令会重载受管理服务，应安排合适时机；无需重装节点、修改端口或轮换密钥。

本次实机测试的 `/atr-potatso-*` 临时入口与正式 `/p-rules/` 入口不同。正式升级后请重新导入新版生成的配置，再撤下旧测试入口，避免手机继续依赖测试地址。发布构建没有替用户自动升级 VPS，当前供手机使用的测试 MRS 服务也没有因打包被撤下。

以后每次维护/发布，默认重新拉取上游最新规则并编译更新模板，约定见 `AGENTS.md`，工具及复现步骤见 [MAINTENANCE.md](MAINTENANCE.md)。这不是让每台 VPS 在运行时自动追踪上游。下载、语法、许可、编译或覆盖校验失败会报错并保留原模板。

用户已确认当前 MRS 配置功能正常；此前升温已由用户重新确认不是 Potatso 问题。未进行手机功耗/温度仪器测量或长期压力测试。具体本轮代码回归范围见 [TEST-REPORT.md](TEST-REPORT.md)。

## v1.4.1 — AnyTLS+Reality 客户端专用二维码（2026-10-29）

AnyTLS+Reality 现在自动生成 **Exclave** 和 **Shadowrocket** 两张专用二维码，采用用户已实机验证的导入格式：Exclave 使用单节点精简 JSON，Shadowrocket 使用带 SNI、Reality 公钥、Short ID 和指纹的 AnyTLS 链接。在对应应用内扫码；Shadowrocket 格式不是通用 AnyTLS URI，不表示其他客户端也能使用。v2rayNG 不支持此协议组合。

安装、重新生成客户端文件及 `atr qr regenerate [用户]` 会同时生成两张本地 PNG。`atr qr links [用户]` 显示图片路径；只有满足下文可信 HTTPS 条件时，才分别提供 **5 分钟有效的签名图片下载链接**。二维码本身包含节点配置，扫码无需下载远程订阅，不使用外部二维码服务、不新增明文 HTTP 入口。

两种客户端图片分别标记并使用独立随机图片 ID，沿用原有私有目录、权限、签名、过期、撤销及配置变更清理机制。重新生成/撤销处理同一用户的所有客户端图片，已下载或已导入的凭据不会随下载网址过期而失效。其他协议的通用二维码保持原样。

从 v1.4.0 升级前保留备份，替换脚本后执行 `atr qr regenerate` 即可生成新增图片；不要求重装节点、重启代理服务或更换端口/密钥。`atr qr links` 只查看现有图片，不自动生成缺失图片。旧版没有二维码签名入口时仍需按下文说明完成受管理 HTTPS 配置。

本版验证范围及用户实机反馈见 [测试报告](TEST-REPORT.md)。

## v1.4.0 — 按核心安装、v2rayN 导出与私有二维码（2026-10-29）

本版整合实际部署反馈。保留旧节点端口、密钥、Short ID 和旧 Xray 回落结构；替换脚本不会自动把已有节点迁移到新端口。新增部署使用下列流程。

升级前备份安装目录及本脚本所用的 acme.sh 证书记录；替换脚本后执行 `atr restart` 应用渲染并重新生成客户端文件。旧 HY2 不会自动开启 TCP 网站。旧脚本不理解独立 Xray 监听、签名二维码和新的续签钩子；回退须一起恢复旧版完整配置、服务及相关 ACME 记录，不能只替换脚本。

### 安装入口

主菜单 `1.sing-box 核心安装` 列出脚本实现的 12 种组合，顺序为 AnyTLS+Reality、VLESS+Reality+Vision、Hysteria2、Naive、Tuic、VLESS+TLS_Vision+TCP、VLESS+TLS+WS、VMess+TLS+WS、Trojan+TLS、VLESS+Reality+gRPC、VMess+TLS+HTTPUpgrade、AnyTLS+TLS。

主菜单 `2.Xray-core 核心安装` 列出 7 种组合：VLESS+Reality+Vision、VLESS+TLS_Vision+TCP、VLESS+TLS+WS、VMess+TLS+WS、Trojan+TLS、VLESS+Reality+XHTTP、VLESS+XHTTP+TLS。

两者均支持英文逗号多选，回车只选择第一项。首次没有重新安装选项；已有部署默认追加/更新，保留另一个核心的其他协议。选到同名协议时明确处理迁移。清空重装只在已有配置时作为明确选项出现。

新装 Xray 的 WS/VMess+WS/Trojan 默认独立 TLS 监听，不默默增加 TLS Vision。多选时可明确选择共享 TLS Vision 前置，界面会说明需要加入该协议；旧回落结构继续沿用。选择 Xray 时先说明 Reality 兼容性风险，输入目标后再显示实际证书链/协商筛查结果。

### 端口与标准网站

新 Reality 节点默认随机空闲 TCP 端口；重配默认保留原端口。HY2 优先 UDP 443，无法使用时提供其他空闲端口。标准 HTTP/3 安装可启用 Nginx TCP 80/443 配套网站：80 强制跳转 HTTPS，443 与 UDP 入口展示同一套所选伪装内容。检查 TCP 与 UDP 各自的冲突，不停止或覆盖其他网站，不自动移动已有节点。

Hysteria 官方服务端的 listenHTTP/listenHTTPS/forceHTTPS 不会写入 sing-box；TCP 部分由独立 Nginx 实例完成。网站 proxy 继续使用私有网关，file 使用用户的公开目录，string 为固定内容，默认 404 和高级 302 均保留。TCP string 内容限制 2 KiB，避免 Nginx 指令体积问题；HTTP/3 自身的 string 上限沿用原设置。Nginx 专用账号须能读取 file 的 index.html 与 robots.txt，不会擅自开放私人目录。

开启 obfs 后 HTTP/3 伪装停用；若 TCP 网站已经启用，它可继续服务普通 HTTPS，但不发布 HTTP/3 Alt-Svc。已有 HY2 不因升级自动换端口或开启 TCP 网站，菜单 `4 → 9` 可单独设置。

HTTP-01 自动续签会需要临时释放 TCP 80。本版为本脚本管理的 standalone 证书记录配置 pre/post 钩子：只停、恢复自己的 Nginx，恢复失败保留标记；钩子记录纳入配置备份/回滚。已有自定义钩子或未知记录格式不自动覆盖，启用配套网站时会报错停止。DNS API 与手工证书不做这项迁移；真实签发不属于本次测试覆盖。异常中断留下 `acme-http-stopped` 时，核对 ACME 已结束，再执行脚本的 `acme-post` 或手工恢复服务。

### 默认输出 v2rayN 自定义配置

每次部署完成，只展示本次选择节点的分享链接、二维码路径和逐节点配置。文件保存到 `clients/<用户>/v2rayN/`；每个 JSON 只包含一个节点，旁边说明 Core 类型与 SOCKS 端口。Xray 节点生成 Xray JSON，sing-box 节点生成 sing-box JSON，Naive 生成其专用 JSON。AnyTLS+Reality 导入 v2rayN 时仍选择 sing-box 核心；v2rayN 并没有跨核心通用的专属 JSON 格式。

自定义配置仅监听 `127.0.0.1:10818`，在 v2rayN 中填写同样的 SOCKS 端口；分流由 v2rayN 前置处理。若本机该端口已占用，需要同时修改 JSON 及导入项。导出使用真实服务器地址和严格 TLS/Reality 验证，不带 VPS 上的证书绝对路径。私有 CA 需要在客户端另外建立信任，不能关闭验证代替。

结束后可选择额外导出 sing-box 或 mihomo：从已部署且可表达的节点中单选、多选或全选。单选只有一个代理节点，多选生成一个合法聚合配置。保留服务端核心标识与跨核心风险提示；AnyTLS+Reality 不进入 mihomo 列表，Naive 使用专用配置。选择期间配置被另一个终端修改时拒绝发布旧快照。自动生成的全量文件仍用于内部订阅，不再全部打印；菜单 `7 → 9` 可重新按需选择。

### 二维码只在本机生成

使用 qrencode 离线生成 PNG，数据通过标准输入传入，不交给第三方二维码网站，不放进生成工具的命令行。默认保存 `qr/local/<用户>/`，目录/图片仅 root 可读，通过 SSH 查看或下载；没有通用分享 URI 的协议不生成通用二维码，超长内容明确改用链接/JSON。

具备以下条件才输出自己的 HTTPS 图片网址：证书验证通过且覆盖域名、未来 5 分钟仍有效，域名当前 A/AAAA 均指向已知本机地址，存在正在运行的受管理 HTTPS 网站入口，而且 Nginx 支持 secure_link。没有这些条件时只提供终端二维码/本地 PNG，不创建明文 HTTP 二维码服务，也不为了二维码新增公网端口。

网址使用独立随机图片 ID、Nginx secure_link 签名及 **300 秒有效期**，不包含节点 URI。请求时验证签名和期限，篡改/缺签名返回 403，过期返回 410；资源目录不列出，关闭该路径访问日志/错误日志、文件缓存，添加 no-store/no-referrer/noindex 等响应头，并限制下载请求。仅签名图片路径映射到私有 web 副本，原始本地图片、注册表和签名密钥不作为网站目录开放。

配置提交前撤销旧二维码；重新生成会更换图片 ID，撤销直接删除本地与 web 图片，无需等待 Nginx 重启。失效操作不会因回滚恢复旧图片，必要时重新生成。拿到有效网址的人仍可取图，已下载/截图的二维码无法撤回；要让其节点凭据失效，需要重置对应节点凭据。该路径应保持直连，不另加 CDN/外部反向代理。

```bash
atr qr generate [用户]     # 重新生成 PNG，具备条件时显示新的 5 分钟链接
atr qr links [用户]        # 查看图片路径，具备条件时签发新的短期链接
atr qr regenerate [用户]  # 更换图片 ID，使原来的下载链接失效
atr qr revoke [用户]      # 删除该用户全部二维码；不指定用户则处理全部
```

交互入口为 `7 → 8`。二维码文件本身包含完整客户端凭据，应像配置文件一样保管。依赖仍为 Python 3、qrencode 和现有 Nginx，不需要额外的常驻二维码程序。

原生核心、HTTP/HTTPS/HTTP3、签名链接和完整事务的测试结果见 [测试报告](TEST-REPORT.md)。实现依据：[v2rayN 自定义配置](https://github.com/2dust/v2rayN/wiki/Description-of-some-ui#添加自定义配置配置文件)、[qrencode](https://github.com/fukuchi/libqrencode)、[Nginx secure_link](https://nginx.org/en/docs/http/ngx_http_secure_link_module.html)、[Hysteria 网站入口说明](https://v2.hysteria.network/docs/advanced/Full-Server-Config/#httphttps-masquerading)。

## v1.3.2 — HY2 伪装与 Reality 配置、验收（2026-10-29）

新增功能需要 Python 3；安装流程会检查并安装。旧节点的带宽、密钥、Short ID、填充和时间策略不会因替换脚本而自动重置。

### HY2 安装与伪装

新装 HY2 默认选择**标准 HTTP/3，关闭 obfs**，再由用户选择 SQLite、Lua、OpenBSD 或自行输入反代 URL。三项推荐也必须在当前 VPS 重新检测并确认。没有静默选站；本地静态页的默认推荐待后续版本提供。

安装菜单会解释：Salamander 混淆适用于专门阻断 QUIC/HTTP/3、仍放行其他 UDP 的网络。启用后标准 HTTP/3 无法解码，HTTP/3 伪装不生效。切换时明确确认；关闭混淆后可恢复此前保存的伪装配置。混淆密码与用户认证密码分开。

伪装管理可选默认 404、proxy、file、string；302 跳转保留为高级 string 响应形式。file 要求已有公开静态目录及 index.html、robots.txt，不会自动生成或推荐页面。string 从 UTF-8 文件读取，限制体积。反代会重写目标 Host。

### 反代站点评估与保护

检测器在 VPS 使用 GET、校验 HTTPS 证书、限制时间和下载量，不跟随跳转；显示状态码、首页体积、CDN 响应头、Cookie、CSP 和资源评估。Cloudflare/Netlify/Vercel 等特征、Fastly 组合头、Set-Cookie、重定向、不合格状态、过大页面均给出风险；CSP 按内容解释，无法判断不算通过。首页不超过 10 KB 为优选，10–50 KB 可接受，超过 50 KB 不推荐。

输入前会明文提醒：避免 CDN 目标；目标应稳定、无需登录、不重定向、不屏蔽机房 IP；内容应符合自己的域名语义；应选滥用价值低的网站。这些条件有些只能人工判断，一次 200 不能证明长期可用或没有 CDN。每次检测后须确认；拒绝可重新输入，q 可取消。

新建 proxy 使用只监听 127.0.0.1 的独立 Nginx 网关：固定上游与路径、有限静态资源白名单、全局请求/连接限制、每响应限速、小容量缓存、上游异常时的小型本地兜底页，以及禁止收录的 robots.txt。请求参数不会变成任意上游 URL，用户 Cookie、Authorization、X-Forwarded-For 不转发。限流 429 保留，不被兜底页改成成功。

当前测试的 sing-box 1.14.4 没有 Hysteria 官方服务端的 xForwarded 配置字段；此网关使用**全局限流**，不伪称能够按真实访客 IP 限流。HTTP 层限流不防御 QUIC 握手洪泛；首页大小也不等于整站或整月的流量上限。robots.txt 是索引提示，不是访问控制。旧版已配置的直接反代保留，重新配置 proxy 才启用网关。

HY2 菜单新增流量监控：区分主机网卡收发总量、伪装访问日志与经过认证的代理业务。可选择网卡、设置 Mbps 阈值、手动采样或启用每分钟本地 systemd 定时采样；首个样本只建立基线。阈值告警记录在本机，不发外部消息、不自动停节点。sing-box 没有这里可用的 Hysteria trafficStats API，脚本不会编造按用户统计。

v1.3.1 的自适应带宽、官方多端口 URI、双栈端口跳跃和防火墙事务修复继续保留。旧固定带宽保留；新节点可选自适应或固定值。官方 URI 将端口范围放在地址端口段，具体第三方客户端仍须验收。

### Reality 与客户端验收

详细参数流程见下文。`atr status` 显示每个配置标签、dest、SNI、时间策略，以及出口、订阅状态。管理菜单提供原生回环自检、额外客户端探针、外部探针文件、时间策略、AnyTLS 填充和 JSON 导出。

目标检测严格检查命令退出码、完成标志、TLS 版本、证书链长度等；超时、空输出、格式变化均为“无法判断”。筛查通过只证明筛查条件，不代替实际认证。自检区分同核心回环、选定客户端、服务端回连和外部执行声明；未验证、不适用与失败分别显示。

当前实测 sing-box 1.14.4 / mihomo 1.19.33 → Xray 26.10.21 的所测 VLESS+Reality+Vision 组合未通过认证；脚本如实报告，不保证跨核心兼容。额外客户端由用户提供已安装的二进制，不会为此自动替换核心。

升级前保留完整备份。回退不理解本版字段的脚本前，应先关闭新增网关、监控、自定义填充与时间策略，处理独立 Reality 参数并核对旧版支持范围，或恢复旧版完整备份。仅替换旧脚本不能保证理解新状态。完整测试环境、覆盖范围与限制见 TEST-REPORT.md。

参考：[sing-box HY2](https://sing-box.sagernet.org/configuration/inbound/hysteria2/)、[Hysteria 服务端说明](https://v2.hysteria.network/docs/advanced/Full-Server-Config/)、[AnyTLS 填充](https://sing-box.sagernet.org/configuration/inbound/anytls/)、[TLS/Reality 字段](https://sing-box.sagernet.org/configuration/shared/tls/)。

## 特性

- **按核心安装**：sing-box 12 种组合（AnyTLS+Reality 排第一），Xray 7 种组合；单选/多选，支持两个核心按协议共存。
- **sing-box 排第一，Xray-core 排第二**
- **AnyTLS + Reality 一键安装**：安装 sing-box → 询问端口与 Reality SNI（推荐列表 / 自定义输入 / TLS 1.3 可达性检测）→ 生成密钥对 → 配置 AnyTLS 入站使用 Reality → systemd 服务 → 防火墙放行 → 回环握手自检
- **只用正式发布的稳定版内核**：候选版本依次来自 GitHub `releases/latest` API → 重定向探测 → 手动输入；不论来自哪一层，都要再向 GitHub API 核对这个 tag 是正式发布（不是 draft / prerelease）才会下载，核对不了就中止（需要能直连 `api.github.com`，见「安全模型」）。也可以用 `ATR_XRAY_VERSION` / `ATR_SINGBOX_VERSION` 固定版本（同样要核对）。下载后做 SHA256 校验；换内核后做回环握手的互通检查，握手失败自动恢复旧内核
- **配置一致性保护**
  - 所有配置由 `state.json` 经 jq 渲染生成（密码含特殊字符也不会破坏 JSON）
  - 每次改动：渲染 → `sing-box check` / `xray run -test` / `nginx -t` → 备份 → 落盘 → 重启 → 验证端口监听，失败自动回滚
  - 密钥文件只在配置校验通过、事务提交时才落盘，避免「客户端公钥与服务端私钥不匹配」
- **客户端配置自动生成**：安装、改密、添加用户、改 SNI / 端口 / 密钥后自动重新生成全部客户端文件，并提示需要同步到客户端
- **安全默认值**（详见下文「安全模型」）：
  - SOCKS5 入站的来源 IP 白名单不能为空，空白名单不会变成「不限制来源」；白名单在协议嗅探和 DNS 劫持之前检查，非白名单来源的 DNS 请求同样被拒绝
  - 订阅目录只对 root 和 nginx 专用账号 `atr-nginx` 开放，本机其他用户读不到
  - 每个用户一个独立的随机订阅令牌，可单独更换；重置密码时可同时更换订阅链接
  - 内核二进制必须通过 SHA256 校验才会被解压运行，取不到校验值就中止
  - 合并其他机器的订阅时只允许 HTTPS，强制校验 TLS 证书，并校验取回内容的格式
  - sing-box / Xray 的 systemd 单元只保留 `CAP_NET_BIND_SERVICE`，整个系统（含安装目录）对服务只读，服务不能创建 Unix 套接字（连不上 systemd / D-Bus），并开启其他沙箱选项
  - **出口访问模式**：部署时第一个问题就让你选「公网出口」（默认，客户端不能经节点访问本机和内网）还是「允许内网访问」
  - 密码、UUID、私钥、令牌、合并远程订阅用的对等密钥等不会出现在任何进程的命令行上（同机其他用户用 `ps` 看不到）；无法保证这一点时操作直接失败，不会换一种暴露的方式继续
  - 所有会改配置、发布订阅的操作互斥执行（`flock`），拿不到锁就不动；基于过期快照的修改会被拒绝，不会覆盖另一个终端刚提交的内容
  - 配置落盘的每一步（备份、事务标记、核心/nginx 配置、state）和服务的重启/停止都检查结果并核对内容，任何一步失败都不会报告「配置已生效」；回滚本身失败时保留恢复依据，恢复依据还在时拒绝任何新的修改（`status` / `show` / `log` 仍可用，`atr recover` 重试，`atr recover --abandon` 放弃）
  - 撤销（更换订阅链接、重置/关闭对等密钥、删除用户、关闭订阅）在配置提交的同一把锁里生效，不依赖随后的文件发布成不成功；被撤销的令牌同样不会出现在任何命令行上
  - 客户端完整配置里的本地控制接口带随机 secret，secret 为空时干脆不生成控制接口；不再自动下载面板
- 证书：acme.sh HTTP-01、Cloudflare / 阿里云 DNS API、导入已有证书
- 完整的 nginx 架构（独立实例，不修改系统自带 nginx 的配置）：Xray Vision 回落、伪装站 / 302、HTTPUpgrade、订阅、CDN
- 周边功能：用户管理（删除用户至少保留一个）、端口跳跃、添加新端口、alpn 切换、BT 与域名黑名单、分流工具（WARP / IPv6 / Socks5 / DNS / SNI 反向代理）
- 实时日志按 `Ctrl+C` 优雅返回菜单
- BBR / DD：与 v2ray-agent 一样可调用 [ylx2016/Linux-NetSpeed](https://github.com/ylx2016/Linux-NetSpeed)，另提供内置的「仅启用原版 BBR+FQ」

## 环境要求

- root 权限，systemd
- Debian / Ubuntu 系，或 RHEL 系（CentOS / Rocky / AlmaLinux / Fedora 等）；**不支持 Alpine**，也不支持不带 systemd 的容器
- amd64 或 arm64
- 能访问 GitHub（下载内核、规则集）
- 界面语言为中文

## 安装

```bash
wget -P /root -N "https://raw.githubusercontent.com/chaos14sm/AnyTLS-Reality/main/anytls-reality.sh" && chmod 700 /root/anytls-reality.sh && /root/anytls-reality.sh
```

没有 wget 时用 curl：

```bash
curl -fsSL -o /root/anytls-reality.sh "https://raw.githubusercontent.com/chaos14sm/AnyTLS-Reality/main/anytls-reality.sh" && chmod 700 /root/anytls-reality.sh && /root/anytls-reality.sh
```

首次运行会把脚本保存到 `/etc/anytls-reality/anytls-reality.sh` 并注册 `atr` 命令，之后直接输入：

```bash
atr
```

> **不要用 `curl ... | bash` 运行。** 脚本是交互式菜单，管道运行时 stdin 被占用；脚本也不会保存到本机，`atr` 命令和证书续签后的重载钩子都不可用。
>
> `raw.githubusercontent.com` 带有约 5 分钟的缓存，仓库更新后可能要等几分钟才能下载到新版本。
>
> 本脚本以 root 身份运行并会安装内核二进制，请只从你信任的地址下载；通过第三方下载代理获取脚本等于信任该代理。

## 主菜单

菜单编号与 v2ray-agent 保持一致：

| 编号 | 功能 | 说明 |
| --- | --- | --- |
| 1 | sing-box 核心安装 | 全部 12 种已实现组合，单选/多选；默认第 1 项 AnyTLS+Reality |
| 2 | Xray-core 核心安装 | 全部 7 种已实现组合，单选/多选；默认第 1 项 VLESS+Reality+Vision |
| 3 | 一键无域名 AnyTLS+Reality | 只装 sing-box 与 AnyTLS+Reality，不需要域名和证书 |
| 4 | Hysteria2 管理 | 重新配置、卸载、端口跳跃 |
| 5 | REALITY 管理 | 查看各协议参数、修改 SNI/端口、按协议重置密钥与 Short ID、自检、切换共享/独立配置 |
| 6 | Tuic 管理 | 重新配置、卸载、端口跳跃 |
| 7 | 用户管理 | 查看账号 / 订阅、更换订阅链接、合并其他机器的订阅、添加 / 删除用户、重置密码或 UUID、重新生成全部客户端配置 |
| 8 | 伪装站管理 | 模板站点、302 重定向（需要 nginx） |
| 9 | 证书管理 | 立即续签、重新申请（HTTP-01 / DNS API）、导入已有证书、acme 日志 |
| 10 | CDN 节点管理 | |
| 11 | 分流工具 | WARP（IPv4 / IPv6）、IPv6、Socks5、DNS、**出口访问模式**、SNI 反向代理 |
| 12 | 添加新端口 | 仅 Xray 的 VLESS+TLS_Vision 前置 |
| 13 | BT 下载管理 | 禁止 / 允许 BT |
| 14 | 切换 alpn | 仅 Xray 的 VLESS+TLS_Vision 前置 |
| 15 | 域名黑名单 | 屏蔽域名、屏蔽大陆域名 + IP、白名单 |
| 16 | core 管理 | 升级 / 回退 / 启停 / 重启 sing-box 与 Xray，更新 geo 文件，调试日志 |
| 17 | 更新脚本 | 从本仓库的 raw 地址更新（见下文） |
| 18 | 安装 BBR、DD 脚本 | 第三方 tcpx.sh，或内置的原版 BBR+FQ |
| 19 | 查看日志 | sing-box / Xray / nginx / acme 实时日志，脚本操作日志 |
| 20 | 卸载脚本 | |

## 支持的协议

| 协议 | sing-box | Xray | 需要域名 + 证书 |
| --- | :---: | :---: | :---: |
| VLESS+Reality+Vision | ✓ | ✓ | 否 |
| **AnyTLS+Reality** | ✓ | | 否 |
| Tuic | ✓ | | 是 |
| Hysteria2 | ✓ | | 是 |
| Naive | ✓ | | 是 |
| VLESS+TLS_Vision+TCP | ✓ | ✓ | 是 |
| VLESS+TLS+WS | ✓ | ✓ | 是（可走 CDN） |
| VMess+TLS+WS | ✓ | ✓ | 是（可走 CDN） |
| Trojan+TLS | ✓ | ✓ | 是 |
| VLESS+Reality+gRPC | ✓ | | 否 |
| VMess+TLS+HTTPUpgrade | ✓ | | 是（可走 CDN，经 nginx） |
| AnyTLS+TLS（证书） | ✓ | | 是 |
| VLESS+Reality+XHTTP | | ✓ | 否 |
| VLESS+XHTTP+TLS | | ✓ | 是（可走 CDN） |

只选 Reality 类协议时不需要域名。

## AnyTLS + Reality

交互安装：菜单 `3`，或菜单 `1` 选 sing-box 后选 `2`。

非交互安装（`--port` 新装缺省随机，已有节点保留原端口；`--sni` 省略时沿用已有配置，新配置缺省为 `www.microsoft.com`；`--user` 缺省为随机名）：

```bash
atr install-anytls-reality --sni dl.google.com --user alice
```

要点：

- **客户端必须开启 uTLS**，否则 sing-box 会报 `uTLS is required by reality client`。脚本生成的 sing-box 配置已默认开启。
- 公钥、Short ID、SNI 必须与服务端一致；公钥填错时客户端会报 `reality verification failed`。`atr selfcheck`（菜单 5 → 5）会用 sing-box 客户端对本机做一次回环握手来检测这类问题。
- **mihomo / Clash.Meta 官方不支持 AnyTLS + Reality**，所以这个协议只输出 sing-box JSON 和参数说明，没有分享链接，也没有 mihomo YAML。
- Reality 目标域名（SNI）：推荐列表前 5 个（`dl.google.com`、`www.apple.com`、`download-installer.cdn.mozilla.net`、`www.python.org`、`www.amd.com`）证书链较短，sing-box 与 Xray 作服务端都能完成握手。其余域名（如 `www.microsoft.com`、`addons.mozilla.org`）在 **Xray 作服务端**时可能握手失败，脚本会在检测时给出提示；sing-box 作服务端不受影响。
- 修改 SNI：菜单 `5` → `2`；按协议配置时先选协议。命令行见下方，只改 SNI 会保留该配置的密钥和 Short ID，相关客户端需同步。

## 双核心与每协议 Reality 参数（v1.3.2）

同机可以同时运行 Xray 的 VLESS+Reality+Vision 与 sing-box 的 AnyTLS+Reality，使用不同监听端口。每个协议可指定自己的 **dest 主机和端口、SNI、密钥对、Short ID**。dest 可以与 SNI 不同，但目标必须能够正确服务该 SNI。分开目标可以减少配置耦合，不能据此推断密码学强度提高，也不能隐藏同一 VPS IP 的关联。

首次只装一个 Reality 协议时直接配置。首次同时装多个时先配置第一个，后续逐个询问；已有 Reality 再追加协议时也逐个询问。每个新增协议提供三个明确选项：

1. **完整复制已有配置**：dest、SNI、密钥对、Short ID 与该配置的时间策略均复制。
2. **仅复用 dest/SNI**：生成自己的密钥对和 Short ID，新配置时间窗口为 60 秒。
3. **全新独立配置**：独立选择 dest、SNI，生成密钥对和 Short ID，默认 60 秒。

参数配置用 A、B、C…Z、AA… 标识；删除后旧编号不重新分配，展示来源和公钥摘要，不打印私钥。复制是当时的快照：以后修改 A 不会暗中修改由它复制出来的 B。若要同步修改，应明确选择并更新对应协议。

旧版共享状态在首次需要按协议编辑时迁移为等值的每协议参数，不更换密钥或 Short ID；重新配置已有协议默认沿用当前参数。旧 `reality-mode shared|independent` 命令保留为显式管理入口；它可能同步多个协议，执行前应阅读确认和客户端更新提示。

```bash
atr sni www.example.org:443 --protocol anytls_reality --dest 203.0.113.20:443
atr selfcheck --protocol vless_reality_vision --client xray
atr selfcheck --protocol vless_reality_vision --client sing-box --binary /path/to/sing-box
atr selfcheck --protocol vless_reality_vision --client mihomo --binary /path/to/mihomo
```

示例地址须换成真实可用目标。CLI 修改 SNI 会保留密钥与 Short ID；`--dest` 单独控制目标。独立配置需指定协议。状态字段保存在 `protocols.<协议ID>.reality`，渲染和导出始终取对应协议参数。

新生成配置默认限制 60 秒时间差：sing-box 写 duration，Xray 写毫秒。旧配置未设置时保留旧语义（通常不限制，旧 ML-DSA Xray 默认 70 秒也保留），完整复制旧配置不会暗中启用限制。菜单 5 → 9 可明确调整。窗口与 ML-DSA 开关分离；时间异常先检查 NTP，脚本的检测不会擅自修改系统时钟。时间窗口减少重放机会，不取代密钥、认证和时间同步。

AnyTLS 的 `padding_scheme` 默认省略，代表使用核心默认填充，**不是关闭填充**。菜单 5 → 10 可查看、从 UTF-8 文件导入、多行编辑或恢复核心默认；检查格式、重复项、索引和长度预算后交给核心原生校验。自定义策略不保证更安全，可能增加流量或降低兼容性。AnyTLS+Reality 使用专用 sing-box JSON / 订阅导入，没有宣称可跨客户端通用的分享 URI。

同核心自检保留 Reality 公钥验证并实际认证、访问测试站点；普通 TLS 节点的回环自检仍有证书/DNS覆盖限制。Xray 节点由 Xray、AnyTLS 节点由 sing-box 验证。额外客户端测试按用户选择执行；缺少核心标记未验证，选定验收失败不会算通过。

公网入口需要在另一台机器执行。菜单 5 → 12 导出权限受限的 `probe-协议ID.json`，复制至外部主机后执行：

```bash
bash anytls-reality.sh client-test --node probe-anytls_reality.json --client sing-box --binary /path/to/sing-box --external
```

探针使用临时认证 SOCKS、保留公钥与真实目标参数；输出核心版本、二进制哈希和认证转发结果。`--external` 是操作者对执行位置的声明，JSON 明确不自行证明外部位置；从 VPS 自己执行不能证明外部公网入口。临时文件和进程在退出、超时、可处理的中断后清理。

## REALITY 能力与协商检测（v1.3.0）

菜单 **5 → 7**，或执行 `atr reality-capabilities`。诊断与原来的 `atr selfcheck` 分开：自检检查节点能否使用，本项检查指定核心文件的客户端指纹、服务端混合密钥交换和受控协商，不给出笼统的“完全抗量子安全”评级。

```bash
atr reality-capabilities
# 快速检查客户端，不下载参考核心、不运行服务端探针
atr reality-capabilities --quick --no-fetch
# 保存脱敏 JSON；也可用 --json 仅向标准输出写 JSON
atr reality-capabilities --output /root/reality-capabilities.json
# 仅使用指定本机二进制，禁止下载
atr reality-capabilities --sing-box /path/to/sing-box --xray /path/to/xray --no-fetch
atr reality-capabilities --fingerprints chrome,firefox,safari,randomized --samples 5
```

脚本内嵌 Python 标准库探针，只需上传单个 shell 脚本；需要本机有 Python 3，深度探测还需要 openssl 生成一次性证书。不会自动安装系统软件。若已有 Xray，则用它作参考；若没有，默认在私有临时目录取得 Xray **v26.10.21** 参考探针，核对 GitHub 正式发布属性和官方资产 SHA256 后才解压执行，结束后删除。参考版本固定用于复现，不替换、升级或回退生产核心。自动下载支持 amd64/arm64；其他架构可用 `--xray` 指定。`--no-fetch` 可禁止下载，缺少依赖时返回“未能确认”。

| 项目 | 实际验证方法 |
|---|---|
| 核心身份 | 版本、SHA256、可读取的 Go 构建信息及 uTLS 模块版本；不能凭版本或字符串存在推断算法能力 |
| 客户端发送行为 | 临时运行实际 sing-box 的 AnyTLS/VLESS REALITY 客户端，重组 TCP/TLS record 后解析 ClientHello；分别报告 supported_groups、key_share、长度和顺序 |
| 指纹差异 | 默认 chrome、firefox、safari 各 1 次，randomized 每个协议 3 次；`--samples 1–20` 调整随机样本，`--protocol anytls|vless|both` 指定协议 |
| 服务端能力 | 临时 VLESS 入站验证共用 REALITY 层，先做 X25519 经典对照，再做强制 MLKEM 的 Xray 参考对照及 sing-box 测试；须完成认证后的不可预测测试数据转发 |
| 当前目标配置 | 从 state.json 读取 sing-box Reality 协议的 dest、SNI 和目标端口，以一次性密钥构建临时实例，用参考客户端检查本次实际协商；独立配置分别处理并按目标去重 |
| 额外抗量子认证 | 单列为未验证；本版本不主动验证 ML-DSA，不能将混合密钥交换等同于完整抗量子身份认证 |

`--target 域名[:端口]` 可额外指定目标，最多 4 个；`--state 路径` 可指定状态文件；`--timeout 1–15` 设置单次网络操作超时。所有临时服务仅绑定回环，SOCKS 入口有一次性认证，配置、临时目录和报告均限制权限。不修改 state、服务、节点或防火墙。目标握手可能访问配置中的外部 SNI；受控核心能力测试本身只走回环。

JSON 结果中 `supported_verified` 表示服务端在本次参考组合中完成混合交换、REALITY 认证及数据转发；`hybrid_test_failed` 表示混合测试失败、经典与混合参考对照通过，只能描述此版本/探针组合；`unknown` 表示缺少证据或对照不完整；快速模式服务端为 `not_run`。缺失初始 KeyShare 仅描述本指纹的发送行为，不据此断言整个核心不支持算法；HelloRetryRequest 与最终 ServerHello 区分处理。

退出码 0 表示请求的检测范围已完成，**不表示客户端都发送了 MLKEM、所有能力均可用或具有完整抗量子安全**；2 表示参数错误或存在未能确认的必需项目。报告文件使用 600 权限、原子替换，不包含私钥、密码、Short ID 或原始握手报文。

服务端测试使用 VLESS 作为共用 REALITY 层的数据载体，不能用 Xray 客户端直接证明 AnyTLS 应用层互通。当前目标是临时配置仿真，并非正在运行的生产连接抓包；诊断进程环境也可能与 systemd 服务不同。没有可读的 Reality 配置时，只测试核心受控能力。单次成功不证明所有第三方客户端、公网入口或长期安全。

## v1.2.9 状态与防火墙提示

`atr status` 及菜单顶部状态现在显示 Reality 配置方式、出口访问模式和订阅配置状态。旧状态没有 `reality_mode` 时显示 `shared`。订阅的“已启用（配置）”表示已在配置中启用；nginx 运行状态、监听情况仍单独显示，不等于订阅链路健康检查。回退到不支持独立配置的旧脚本前，请先查看此处的 Reality 模式。

HTTP-01 申请前的 80/tcp 放行、卸载时的规则回收统一使用 `fwApplyList` 提示逻辑：nftables 给出手动处理提示，自动操作失败明确报错。HTTP-01 仍会继续尝试申请。卸载遇到自动回收失败时继续清理其余安装内容，最后提示遗留规则并返回非零；nftables 的手动管理提示不算自动操作失败。

## 命令行

```text
atr                                打开交互式管理菜单
atr install-anytls-reality [选项]  非交互一键安装 AnyTLS+Reality
      --port N        监听端口(新装默认随机，已有节点保留原端口)
      --sni host[:p]  Reality SNI(省略沿用已有配置，新配置默认 www.microsoft.com)
      --dest host[:p] 独立指定 Reality dest（省略默认跟随 SNI）
      --user name     首个用户名(默认随机)
      --reality-mode shared|independent  共享/按协议独立（省略沿用当前方式）
      --egress MODE   出口访问模式: public 公网出口(默认，禁止客户端访问本机与内网) | full 允许内网访问
atr status                         查看服务与端口状态
atr show [用户] [1]                查看账号(第二个参数 1 同时显示二维码)
atr sub [用户]                     查看订阅链接
atr selfcheck                      按节点所属核心做真实回环握手测试（Naive 需专用客户端）
atr sni <host[:port]> [--protocol ID] [--dest host[:port]] [--force]  修改对应 Reality SNI
atr reality-mode shared|independent [--from ID]  切换参数方式
atr passwd <用户> [新密码] [--keep-sub]  重置密码(不给则随机)；订阅已启用时默认同时更换订阅链接，--keep-sub 保留旧链接
atr adduser <用户> [uuid] [密码]   添加用户
      (密码参数写成 - 表示从标准输入读取，避免密码出现在 ps / shell 历史里；passwd 同理)
atr deluser <用户>                 删除用户(至少保留一个)
atr recover [--abandon]            上次操作没有恢复完成时: 重试恢复；--abandon 放弃恢复(备份目录保留)
atr restart                        重新生成、校验、应用配置并重启服务
atr repair-users [--apply]         预览或批量修复重复凭据
atr log [sing-box|xray|nginx|acme] 查看日志(Ctrl+C 返回)
atr uninstall                      卸载
atr version | atr help
```

`renew-tls`、`update-geo`、`reload-core`、`apply-hop` 供定时任务和钩子调用，一般不需要手动执行。

## 客户端配置

每个用户的文件保存在 `/etc/anytls-reality/clients/<用户>/`：

| 文件 | 内容 |
| --- | --- |
| `links.txt` | 分享链接（Reality + AnyTLS 没有标准链接，不在其中） |
| `sing-box.json` | 最小可运行的 sing-box 客户端配置 |
| `anytls-reality.json` | AnyTLS+Reality 专用 sing-box 配置，无通用 URI 承诺 |
| `sing-box-full.json` | 带分流规则的 sing-box 完整配置（本地控制接口 `127.0.0.1:9090`，带每用户独立的随机 `secret`） |
| `mihomo-proxies.yaml` | mihomo / Clash.Meta 的 `proxies` 片段 |
| `mihomo-full.yaml` | mihomo / Clash.Meta 完整配置（控制接口同样带随机 `secret`） |
| `naive-client.json` | NaiveProxy 官方客户端配置（安装了 Naive 时） |

控制接口与面板：完整配置里的控制接口只监听回环地址，并且必须带 `secret`（在配置文件的 `experimental.clash_api.secret` / `secret:` 里，每个用户不同）。**不再自动下载面板**：面板代码与控制接口同源，经镜像下载的面板无法验证完整性，被篡改后能直接操作代理。需要面板时，请自己下载并核对发布包，再在配置里加上 `external_ui`，或使用你信任的客户端自带的界面。

Naive 说明：sing-box 的 naive 出站需要 `libcronet.so` 与二进制放在同一目录（官方压缩包里带有；本脚本只安装单个二进制，服务端的 naive 入站不依赖它）。客户端是否带这个库因人而异，所以脚本对 Naive 只提供 `naive+https://` 链接和 NaiveProxy 官方客户端 JSON，不生成 sing-box 出站；mihomo 不支持 Naive。

订阅：菜单 `7` → `2` 启用后（需要 nginx）可用一条链接导入某个用户的全部节点。

- 每个用户有自己的随机订阅令牌（128 位，存在 `state.json` 里），和节点密码 / UUID 没有任何关系。**重置节点密码并不会让已泄露的订阅链接失效**（旧链接仍然能取到新密码），所以重置时会询问是否同时更换订阅链接；也可以在 `7` → `2` → `2` 里单独更换某个用户或全部用户的订阅链接，旧链接立即失效。
- **合并其他机器的订阅**（`7` → `3`）：对方机器先在 `7` → `3` → `5` 开启「对等密钥」，本机添加对方时填写 `域名或IPv4:端口:别名` 和这把密钥，之后本机每个用户的订阅里会带上同名用户在对方机器上的节点（名称加别名后缀）。对等密钥只用于服务器之间合并，和各用户的订阅令牌互相独立，泄露它等于泄露那台机器所有用户的节点；对方用私有 CA 或自签证书时，在添加时提供证书文件路径。证书一律严格校验，取回的内容必须通过格式校验才会合并。
- 从 v1.0.0 升级：旧版靠两台机器共用同一个 salt 来合并订阅，该机制已淘汰。升级后会为每个用户生成新的随机令牌（旧订阅链接失效，需要在客户端重新导入），旧的远程订阅条目可在 `7` → `3` 里导入，补上对方的对等密钥后才会生效。

## 更新与卸载

- **更新脚本**（菜单 `17`）默认从本仓库的 raw 地址下载，下载后会检查 `bash -n` 语法和脚本标识，显示新脚本的 SHA256，确认后才替换（确认默认是 N），并把旧版本备份为 `anytls-reality.sh.prev`。语法与标识检查只能发现损坏的文件，不能证明来源可信，请确认地址是你自己的仓库。在菜单里改过的地址会被记住（保存在 `/etc/anytls-reality/script_url`），优先于默认值。
- **fork 后使用自己的地址**：修改脚本开头的 `ATR_SCRIPT_URL_DEFAULT`，或在菜单 `17` 里输入你自己的 raw 地址。
- **更新内核**：菜单 `16`，只会升级到正式发布的稳定版，也可以回退。换内核后会用本机 sing-box 作客户端，对这个内核承载的协议逐个做回环握手：任何一个握手失败就自动恢复旧内核。Naive、VLESS+Reality+XHTTP、VLESS+XHTTP+TLS（sing-box 客户端不支持，由协议表声明），以及本机没有 sing-box 时的全部协议，无法自动验证：确认之前会列出来，换内核后只确认服务启动与端口监听，请用实际客户端确认。其余协议如果连自检用的客户端配置都生成不出来，按握手失败处理（同样恢复旧内核），不会被当成「无法自动验证」放过。升级 sing-box 时，作客户端的就是新版 sing-box 本身，所以这项检查只能证明新内核自洽，不能证明旧版客户端、mihomo 或 Xray 客户端仍然兼容。
- **卸载**（菜单 `20`）会停止并删除 sing-box / Xray / nginx 服务、nginx 专用账号 `atr-nginx`、全部配置、用户与客户端文件、防火墙放行规则、端口跳跃规则和 `atr` 命令。不会删除：acme.sh 及其证书记录（卸载时可选择删除）、BBR 的 sysctl 配置、系统里已装的软件包。

## 目录与服务

```text
/etc/anytls-reality/
├── state.json            唯一事实来源（权限 600），所有配置由它渲染
├── anytls-reality.sh     脚本本体，/usr/bin/atr 指向这里
├── sing-box/  xray/      内核与配置
├── nginx/                独立 nginx 实例的配置
├── tls/                  证书
├── clients/  subscribe/  客户端配置与订阅文件
├── www/                  伪装站
├── backup/               每次变更前的备份
└── atr.log               脚本操作日志（安装、变更、回滚记录）
```

systemd 服务：`atr-sing-box`、`atr-xray`、`atr-nginx`，以及启用端口跳跃时用于开机恢复规则的 `atr-hop`。v1.2.7 增加 `atr-tls-recover` 依赖单元，在核心/nginx 启动前恢复中断的证书导入；该单元正常完成后显示 inactive (dead)，属于正常的一次性任务。sing-box / Xray 仍以 root 运行，但单元里只保留 `CAP_NET_BIND_SERVICE`，开启了 `NoNewPrivileges`、`PrivateTmp`、`ProtectHome`、`ProtectSystem=strict`，并且**整个安装目录 `/etc/anytls-reality` 对服务只读**（脚本、二进制、配置、state 都改不了；Xray 的日志也不再写文件而是进 journal，`atr log xray` 本来就读那里）。

nginx 是脚本自带的独立实例（配置在 `/etc/anytls-reality/nginx/`，由 `atr-nginx` 服务运行），不会修改系统自带 nginx 的配置。nginx 的 worker 进程以专用系统账号 `atr-nginx`（无登录、无家目录）运行；需要用到 nginx 但系统里没有时，脚本会通过包管理器安装它；刚装好的发行版 nginx 会自动启动并占用 80 端口，脚本会随即停止并取消它的开机自启。如果你的系统里本来就装有并在使用 nginx，不受影响。

## 环境变量

| 变量 | 作用 |
| --- | --- |
| `GITHUB_PROXY` | 给 `https://github.com/` 开头的下载地址加代理前缀（如 `https://example.com/`），默认直连；不影响 `api.github.com` 与 `raw.githubusercontent.com`。使用第三方代理等于信任该代理 |
| `ATR_RULESET_MIRROR` | 生成的 sing-box / mihomo 完整配置里，规则集等 GitHub 资源的下载镜像前缀。默认是第三方镜像 `https://gh-proxy.com/`（与 v2ray-agent 一致），客户端会经它下载规则集；介意的话设为空字符串，客户端将直连 GitHub |
| `ATR_SKIP_FIREWALL=1` | 不修改防火墙，端口需要自行放行 |
| `ATR_XRAY_VERSION=v26.3.27`、`ATR_SINGBOX_VERSION=v1.14.2` | 安装内核时固定版本，不取最新版。仍然要通过 GitHub API 的正式发布核对和 SHA256 校验 |
| `ATR_EXPECTED_SHA256=<64 位十六进制>` | 安装内核时用你自己从可信渠道核对得到的 SHA256 代替自动获取的校验值（API 返回的数据里没有该文件的校验值时使用）。它只补充校验值，不能代替正式发布核对，仍然需要能直连 `api.github.com` |
| `ATR_PUBLIC_IP=<IP>` | 指定本机公网地址：订阅链接用它，「公网出口」模式也直接用它禁止访问本机（不再联网探测）。探测不准时（NAT、CDN/反代、出站经代理）可以用它，或者在菜单 `11` → `6` 里手动补充 |
| `ATR_ALLOW_UNVERIFIED=1` | 取不到校验值时仍然安装（**不推荐**，下载内容的完整性与来源将无法保证）。默认行为是中止 |

防火墙会自动识别：已启用的 ufw、运行中的 firewalld，或默认策略为 DROP / REJECT 的 iptables。放行后会复核规则确实存在；识别到这三种防火墙、却放行失败（命令出错或复核不到规则）时，本次修改自动回滚，因为配置即使生效客户端也连不上，会明确提示失败；也可以用 `ATR_SKIP_FIREWALL=1` 自己管理防火墙。回滚按后端及 IPv4/IPv6（firewalld 则按永久/运行时）记录和删除本次操作前不存在的部分，原有部分保持不变；撤销日志在修改前同步到事务备份目录，进程中断后由 `atr recover` 重放。自动端口操作分别修改 firewalld 的永久和运行时配置，不做全局 reload。没有防火墙时不做任何提示。原生 nftables 的默认拒绝策略不在自动放行的支持范围内：配置照常生效，并给出可以直接执行的 `nft insert rule …` 命令。回收端口失败会明确报错并返回非零；如果新配置已经提交，会说明“配置已生效，但旧规则未完整回收”，需要管理员处理，不报告全部成功。

## 安全模型

- **内核下载**：下载之前先向 GitHub API 核对版本 tag 是正式发布（`draft` 与 `prerelease` 都是 false），不论这个版本来自 releases/latest、网页重定向、手动输入还是 `ATR_*_VERSION`；核对不了就中止，不会退回到「只看版本号格式」。这一步必须直连 `api.github.com`（不经过 `GITHUB_PROXY`，也没有跳过的开关）：纯 IPv6 的机器（2026-10-24 查询，`api.github.com` 没有 AAAA 记录）和出口 IP 被 GitHub API 限流（未认证每小时 60 次）的机器会装不上、也升级不了内核，需要先解决到 `api.github.com` 的连通性。校验值优先取自 GitHub API 的 `assets[].digest`（`api.github.com` 不经过 `GITHUB_PROXY`，即使下载代理不可信，校验值仍来自独立渠道），并且在解压、运行之前完成校验。取不到校验值时中止安装，不会运行未经校验的程序。jq 的引导下载固定为 1.7.1 并校验写死在脚本里的 SHA256。acme.sh 仍按其官方推荐的方式安装（`curl https://get.acme.sh | sh`），这一步信任 acme.sh 上游。
- **SOCKS5 入站**是明文代理：只放行来源白名单内的 IP 访问指定目标，其余一律拒绝；白名单为空会被拒绝，渲染时也不会生成放行规则。
- **进程命令行**：Linux 默认允许任何本机用户读取其他进程的命令行。脚本把全部 `jq` 调用接管了，`--arg` / `--argjson` 的值经由只有 root 能进入的私有临时文件交给 jq，命令行上只剩文件路径；私有临时目录建不出来、参数文件写不进去、或遇到无法这样转换的调用形式时，调用直接失败（返回非零），**不会**退回到把值放在命令行上执行。合并其他机器的订阅时，URL 里带着对等密钥，所以 curl 的 URL 经标准输入（`--config -`）交给它，命令行上只剩 `-fsS -m 15 --proto …` 这类不敏感的选项（URL 里的换行等控制字符会被拒绝，引号和反斜杠会被转义）。订阅目录里的文件名就是令牌，所以发布时复制文件用 shell 重定向而不是 `cp`，设置权限用只带目录路径的递归 `chmod`，结构校验用标准输入读文件，令牌不会出现在这些命令的命令行上；撤销时也不逐个删除以令牌命名的文件，而是按白名单重建目录（见「撤销收口」），被撤销的令牌同样不会出现。对等密钥更是根本不进文件系统路径：本机作为被合并方时，密钥写在 nginx 配置里（`atr_subscribe.conf`，权限 600），由 nginx 自己核对；文件按 `peer/<用户名>/<类型>` 存放，路径里没有密钥，所以创建目录也不需要把它交给任何外部命令（测试里对每一条外部命令的参数做了记录并核对）。Reality 公钥改用 openssl 推导，不再执行 `xray x25519 -i <私钥>`。命令行里直接写密码（`atr passwd 用户 新密码`）仍会出现在 `ps` 和 shell 历史里，请把密码参数写成 `-` 从标准输入读取。
  发布与撤销这条路径上，令牌和对等密钥不会出现在任何外部命令的参数里（测试里对每一条外部命令的参数做了记录并核对），这一项到此关闭。这条线之外还有三项已知、已接受的残留：① acme.sh 用 DNS API 签发或续签证书时，会在它自己调用的 curl / openssl 命令行里带上 Cloudflare Token 或阿里云密钥（第三方代码，本脚本改不了；请使用只授权单个域名 DNS 编辑的 Token、只有 DNS 权限的 RAM 子账号，能用 HTTP-01 时优先用 HTTP-01）；② 管理员自己写在命令行里的密码或 UUID（见上一句；`atr adduser 名 uuid` 的 UUID 目前不能从标准输入读取）；③ v1.2.1 及更早的版本每次发布订阅都会把对等密钥放进 `mkdir` 的命令行，升级不会自动更换它——如果当时服务器上有不受信任的本机用户，建议在菜单里重置一次对等密钥，再把新密钥告诉对端。
- **出口访问模式**（默认「公网出口」）：客户端经节点发出的连接，如果目的地是回环、私网、CGNAT、链路本地（含云厂商元数据 169.254.169.254）、组播/保留地址、IPv4 映射的 IPv6、ULA，或这台服务器自己所有网卡的地址（含公网 IP），一律拒绝；对域名目标，sing-box 先 `resolve` 再匹配（Xray 见下面的限制）。TCP 和 UDP 都生效，且排在 Socks5 入站的放行规则之前。本机网卡地址在每次应用配置时刷新；`atr restart` 发现网卡地址与记录的不一致（换了 IP、加了网卡）时，会先按新地址重新应用一次配置。**NAT 型 VPS**（腾讯云、阿里云、AWS、GCP 等）的公网地址不在网卡上，所以安装、`atr restart` 和菜单 `11` → `6` 会用 Cloudflare trace 探测本机公网地址（只接受合法 IP，失败时保留上次的结果），把它也列入禁止访问；探测超过 7 天没刷新时，打开菜单或执行 `atr status` 会提示一次。在 CDN/反代后面、或出站经过代理/隧道时探测值可能不对，请在菜单 `11` → `6` → `3` 手动补充本机地址（也可以用 `ATR_PUBLIC_IP` 指定，或在 `11` → `6` → `4` 关闭自动探测）。副作用：经由节点访问本机自己的公网 IP 或域名（订阅、伪装站）会被拒绝，这和非 NAT 机器上原有的行为一致。**DNS rebinding 已实测**（私有网络命名空间里用一个会改口的 DNS 服务器：第一次回答公网地址，之后回答 127.0.0.1，TTL 为 0）：sing-box 只解析一次，并且就用这次的结果拨号，不受影响；**Xray 原先的配置会被绕过**（路由检查解析一次，freedom 出站拨号前再解析一次，第二次拿到 127.0.0.1，请求直接打到了本机服务）。现在公网出口模式下 Xray 额外做两件事：① 它的**所有** DNS 服务器（包括「DNS 解锁」里自定义的那台）都带 `unexpectedIPs`（与路由规则同一份地址段），落在这些地址段里的解析结果在 DNS 层就被丢弃，路由检查和拨号前的再解析都经过它；② 直连出站用 `ForceIP`（写在 `streamSettings.sockopt.domainStrategy`，不再用已弃用的 `freedom.domainStrategy`），解析失败就直接失败，不再退回去按域名拨号（退回去等于交给系统解析器再解析一次，绕过过滤）。测试里保留了反例，用来证明新配置的拒绝不是空转：旧配置形态仍然会被绕过；DNS 解锁服务器不带过滤（v1.2.2 的写法）时，解锁规则命中的域名仍然会被绕过；过滤还在、但去掉 sockopt 的 `ForceIP` 时同样会被绕过——过滤和 `ForceIP` 缺一不可。以上在 Xray 26.3.27 与 26.10.21 上都测过；测 DNS 解锁时关掉了 Xray 的 DNS 缓存（它对 TTL 为 0 的回答也会缓存，攻击者可以去赌缓存过期的时机，过滤必须在最坏情况下也成立）。同时覆盖了 IPv4 映射的 IPv6 回答、回环地址排在前面的混合回答、`[::1]` 和只有 AAAA 记录的名字。需要强边界（共享账号、不可信用户）时，仍建议再用防火墙或网络命名空间限制出站。需要经节点访问本机或内网服务时选「允许内网访问」，只在信任所有节点用户时这样做。
- **订阅文件**含全部用户的节点凭据：`/etc/anytls-reality` 为 `root:atr-nginx` 710，`subscribe/` 为 750，文件 640，本机其他用户既不能列目录也不能读文件；没有 nginx 需求时整个目录只有 root 能进入。发布订阅文件的顺序是固定的：先清除已被撤销的内容 → 令牌落到 state → 确认 nginx 已是专用账号模型和当前的订阅配置格式（旧安装会先迁移/重新应用，失败就不发布，绝不降级成「所有人可读」）→ 在每次运行独立的 `mktemp` staging 目录里生成全部文件，逐步检查退出状态 → 校验每个用户的文件齐全、JSON 结构合法 → 设好属主与权限 → 整体换入，旧令牌对应的文件随旧目录一起消失。`atr sub`、`atr restart`、更换订阅链接都走这条路径，所以显示出来的链接一定是已经生效的，被更换的旧链接一定已经失效。
- **并发与失败处理**：改配置（`applyStaged`）、发布订阅、补发令牌、崩溃恢复共用同一把 `flock` 事务锁，锁是可重入的（外层已持锁时内层不会死锁）；拿不到锁、没有 `flock`、锁文件打不开时一律中止，不会在没有锁的情况下修改。交互提示期间不占着锁，而是在提交时核对 `state.json` 的指纹：从读取快照到提交之间如果别的操作改过配置，本次操作会被拒绝并提示重新来过，而不是用旧快照覆盖对方刚改的密码和令牌。订阅发布期间持有同一把锁，所以所有文件来自同一份 state，两个发布进程不会共用暂存目录。发布过程中任何一步失败（磁盘写满、复制/编码/渲染失败、校验不通过、换入失败、令牌写不进 state）都不会发布残缺的文件，并且会关闭订阅；关闭后会再确认目录里确实没有文件了（复查本身失败也按「没删干净」处理，不会当成已经清空），删不掉（例如文件系统只读）时改为停止 `atr-nginx`，确保旧订阅不会继续被提供，停不掉则明确报错。
- **配置事务**（R-02）：落盘前先完整备份当前配置并逐字节核对，再写事务标记，两者没有确认成功就不动 live 文件；核心/nginx 配置和 state 都是「同目录临时文件 + rename」并核对内容；服务和端口验证通过之后，还要再核对一遍落盘的 state/配置确实就是候选内容。任何一步失败就回滚；回滚（逐个文件恢复并核对）本身失败时**保留**事务标记和备份，下次运行脚本会再次尝试恢复，而不是报告成功。标记在成功提交后删不掉时同样明确报错（否则下次运行会把配置回滚到旧版本）。重启服务失败、应该停止的服务没有停下，都算失败，并显示该服务最近的日志。事务标记还在时，任何修改、重启和发布都会被拒绝，新事务不会覆盖它；只读命令 `atr status` / `atr show` / `atr log` 照常可用。排除问题后用 `atr recover` 重试恢复；确认不再需要时用 `atr recover --abandon` 放弃（事务标记改名归档为 `.txn.abandoned.<时间>`，备份目录保留，之后以磁盘上现有的配置为准）。
- **撤销收口**（R-03）：配置提交之后、仍持有同一把锁时，脚本立刻按新的 state 清除发布目录里已失效的内容（旧令牌对应的文件、已删除用户的文件、关闭对等密钥后的 `peer/`、订阅关闭后的整个目录），这一步按白名单重建发布目录：只把仍然有效的文件复制进一个新目录再整体换入，旧目录按固定路径删除，所以被撤销的令牌（以及旧版布局里以对等密钥命名的目录）不会出现在任何命令的命令行上，仍然有效的文件也不会被先删掉；不渲染、不联网，不依赖随后的文件发布。对等密钥由 nginx 配置核对，配置提交并重启 nginx 的那一刻旧密钥就失效。重建失败就清空整个发布目录（下一次发布再恢复有效的链接），连清空也做不到就停止 nginx；nginx 也停不掉，才报告「撤销未完成」。后面的客户端/订阅文件生成失败，只会让**新**链接暂时不可用，不会让**旧**链接复活，并且失败会一路返回到命令行/菜单顶层，不再显示「已重新生成」。进程在提交与清理之间被中断的话，下次启动脚本时会对账并补做清除。每次启动还会按磁盘上的实际状态检查已发布的内容是否完整（每个用户应有的全部订阅类型——sing-box 完整配置只在该用户有 sing-box 节点时才有、对等分享开着时的全部 peer 文件、nginx 订阅配置的格式）：发布失败、换入目录的两步之间被中断、或者刚从旧版 `peer/<密钥>/` 布局升级，都会在同一把锁里按当前配置重新发布；失败只提示，下一次运行会再试（开机时的 `apply-hop` 只清除不发布，留给下一次运行）。订阅或对等分享已关闭时，不会因此被重新打开。也不会把换入时留下的旧目录挪回来——它可能正装着刚被撤销的令牌。
- **以 root 运行的内核**：服务的沙箱阻止它直接改写安装目录（也就改不了管理脚本）和系统目录（`ProtectSystem=strict`，cron 等也写不了），也不能创建 Unix 套接字（`RestrictAddressFamilies=AF_INET AF_INET6 AF_NETLINK`），所以连不上 systemd / D-Bus 去启动沙箱之外的任务——2026-10-25 的实机审计证明，只有只读目录时，root 服务仍能请宿主的 systemd 代它写入安装目录，v1.2.6 因此加了这两项。但它仍以 root 运行，能读取宿主上的大多数文件：内核一旦被攻陷，仍应按已获得 root 权限处理，这不能替代及时升级内核（菜单 `16`）。sing-box 需要 AF_NETLINK（监控网卡），两个内核都不需要 AF_UNIX（用 `strace` 实测）。改用独立的低权限服务账号要处理低端口、TLS 私钥读取、内核更新和证书续签的权限，改动面大，对单人自用的脚本风险大于收益，暂不做。
- **导入已有证书（v1.2.7）**：新旧文件和 manifest 先写入私有暂存目录并核对、同步，再持久化 `.tls-txn` 撤销标记，之后才替换 live 私钥和证书。普通失败立即恢复；SIGKILL 中断后，下次运行 `atr` 或开机时的 `atr-tls-recover` 依赖单元恢复旧文件，完成前不启动需要证书的管理服务。恢复失败保留标记和备份并阻止修改，`atr recover` 可重试；证书事务不支持 `recover --abandon`。证书指纹写入 state，路径不变而证书改变时也会重启核心。导入文件事务与之后的配置事务分别提交；之后的配置变更失败不撤销已经成功提交的证书导入。这是两文件的可恢复事务，不是双文件原子 rename，写入两者之间存在暂态窗口；非脚本管理的其他证书读取者须自行协调。这项事务只覆盖本脚本导入，acme.sh 自身的证书写入仍由上游负责。

## 已知限制与注意事项

- 与 v2ray-agent 的服务名和目录互相独立，但同机使用时端口会冲突（443、申请证书用的 80 等），请为本脚本选择不同端口；依赖 nginx 的协议无法与 v2ray-agent 真正共存。
- 菜单 `18` 的第三方 `tcpx.sh` 包含 DD 重装系统功能（会清空整块磁盘），脚本会在运行前二次确认；不需要时选择「仅启用原版 BBR+FQ」即可。
- 容器或受限虚拟化环境通常不允许修改内核参数，内置 BBR 会在读回验证失败时撤销写入并提示。
- 没有域名证书时仍可以选择 HTTP 明文订阅（会二次确认，并提示风险）；服务器之间的对等订阅则只支持 HTTPS。
- Xray 的 geoip/geosite 数据文件是从 GitHub 下载的，没有做完整性校验（它们不是被执行的程序，但会影响路由）。
- 从 v1.2.0 升级到 v1.2.1：安装依赖时会自动补装 `flock`（util-linux，主流发行版默认自带）；如果它之后被卸载，所有会修改配置的操作都会拒绝执行，重新安装 util-linux 即可。如果提示「配置已被另一个操作修改过」，重新执行一次即可。完整客户端配置里的控制接口 `secret` 为空时不再生成控制接口（正常情况下 secret 总是有的）。
- 从 v1.2.6 升级到 v1.2.7：替换脚本后执行一次 `atr restart`，安装/更新 `atr-tls-recover` 依赖单元。已有配置和证书路径保持兼容；有未完成事务时先执行 `atr recover`。v1.2.6 及更早已发生的无日志证书中断不会自动猜测恢复，需要管理员核对旧 `.import.*` 备份。Xray 26.10.21 的上游互通问题仍然存在，本版本保留警告和升级失败自动回退。

- 从 v1.2.5 升级到 v1.2.6：sing-box / Xray 的单元文件会更新，下一次应用配置或 `atr restart` 时两个内核会各重启一次。选了「公网出口」的 NAT 型 VPS，请执行一次 `atr restart`（或在菜单 `11` → `6` → `2` 里探测），把本机公网地址加进禁止列表；之后打开菜单时如果提示「还没有探测过」，也是这个原因。防火墙放行失败现在会回滚本次修改（见「环境变量」下面的防火墙说明）。
- 从 v1.2.4 升级到 v1.2.5：不需要手动处理。升级后第一次运行 `atr` 时，如果已发布的订阅不完整（例如 v1.2.4 在开机任务里撤下了旧布局、之后一直没有重新发布），会自动补发一次。
- 从 v1.2.2 升级到 v1.2.4：安装和升级内核需要能直连 `api.github.com`（见「安全模型」的「内核下载」）。有未完成的事务时只读命令仍可用，新增 `atr recover [--abandon]`。安装和换内核时，Naive、XHTTP 等无法自动验证的协议不算失败，只列出来（v1.2.3 曾把它们当作验收失败，这类节点的内核因此无法升级或回退；`ATR_ALLOW_UNTESTED_CORE` 已取消）。如果订阅还是 v1.2.1 及更早的 `peer/<密钥>/` 布局，第一次运行任何 `atr` 命令时就会按新布局重新发布一次（nginx 重启一次）；对其他机器的接口不变。
- 从 v1.2.1 升级到 v1.2.2：升级后第一次发布订阅时，如果订阅的 nginx 配置还是旧格式，会先按当前 state 重新应用一次配置（nginx 会重启一次），然后按新的目录布局（`peer/<用户名>/`）发布，旧布局 `peer/<密钥>/` 随旧目录一起消失。对等分享对其他机器的接口（`/s/peer/<密钥>/<用户>/<类型>`）没有变化，对方不需要改动。`/etc/anytls-reality/nginx/conf.d/atr_subscribe.conf` 现在是 600 权限（里面有对等密钥）。选了「公网出口」的 Xray 节点，DNS 与直连出站的写法改变了（见上面「出口访问模式」）。HTTP 明文订阅的两处提示现在明确写出「令牌和全部节点凭据会明文经过网络」。
- **REALITY 跨核心兼容性**：旧测试在 Xray 26.10.21 服务端与 sing-box 1.14.x 客户端间复现过握手失败。v1.2.8 起按节点所属核心自检，Xray 节点用 Xray 客户端，sing-box 节点用 sing-box 客户端；同核心自检通过不保证第三方客户端兼容。请用实际客户端测试后选择核心组合，无需仅因跨核心探针失败就统一降级。可以使用 `atr reality-capabilities` 获取当前核心与目标的实测证据。
- 已在沙箱里用多个并发进程、故障注入（文件复制 / `base64` / `mktemp` / `mv` / `find` 失败、磁盘写满、渲染失败、令牌写入失败；事务里分别让 state 写入、备份、事务标记、核心配置写入失败，让恢复也失败，让写入「成功」但内容被悄悄写坏）测试过上述行为，并用真实的 nginx 核对撤销后旧链接/旧对等密钥确实返回 404；没有在真实多用户 VPS、真实 systemd 和 nginx 降权下验证。
- 从 v1.1.0 升级到 v1.2.0：老安装第一次打开菜单时会被问一次出口访问模式，回车 = 保持现状（允许内网访问），所以不选也不会改变任何行为；已经选过就不再问。控制接口的 `secret` 是新生成的，旧的客户端完整配置需要重新导入。对等订阅里的 HTTP 条目不再生效。

## 致谢

- [mack-a/v2ray-agent](https://github.com/mack-a/v2ray-agent)：界面、菜单结构与交互逻辑的来源
- [SagerNet/sing-box](https://github.com/SagerNet/sing-box)、[XTLS/Xray-core](https://github.com/XTLS/Xray-core)、[acmesh-official/acme.sh](https://github.com/acmesh-official/acme.sh)、[ylx2016/Linux-NetSpeed](https://github.com/ylx2016/Linux-NetSpeed)

## 许可证

本项目派生自以 AGPL-3.0 发布的 v2ray-agent，因此同样以 [GNU AGPL-3.0](LICENSE) 授权。

## 免责声明

本项目仅供学习与技术研究。使用者应遵守所在地区的法律法规，因使用本项目产生的一切后果由使用者自行承担。
