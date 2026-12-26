# NRadio 插件助手

NRadio 官方 NROS 路由器使用的 SSH 菜单脚本。

- 当前版本：`V3.3.7`（2026-12-26）
- 公开版本：以 GitHub Releases 页面为准
- 当前功能：NROS 3.0 的 APK 安装、NROS 2.x 的 IPK 安装、MAX / Ultra 新旧 SD 挂载、OpenClash + AdGuard 联合设置、基站时段监听，以及 8080 原生页面与双栈多线分流。
- 公网页：[https://nradio.mayebano.shop/](https://nradio.mayebano.shop/)
- GitHub Releases：[发布页](https://github.com/561410590/ssh-nradio-plugin-installer/releases)

## 当前维护状态

总脚本与支持页使用 `V3.3.7`。本地打开支持页时下载工作区脚本，在线下载指向 GitHub `main`。

## Mesh组网插件 1.20.1-4

- 本地配套包：`luci-app-nradio-roaming_1.20.1-4_all.ipk`；[本地下载入口](40-server-web/mayebano-support/nradio-mesh.ipk)。
- 无线重载或换信道后恢复节点发现与重连，保留已授权设备名单。
- 完善 NRadio 中继接入 Q6000、节点拓扑、信号速率与同步状态显示。
- Q6000 无线互联按机型和驱动适配；级联组网需控制器与中继配套升级。

## AK68-798 透传插件 1.2.0-5

- [本地安装包](40-server-web/mayebano-support/luci-app-nradio-ak798-bridge_1.2.0-5_all.ipk)：`luci-app-nradio-ak798-bridge_1.2.0-5_all.ipk`。
- 安装在 C5800（NROS 2.2.15），管理连接的 AK68-798；提供启用透传、恢复路由和状态查看。
- 从 NROS 应用商店本地安装；工作流检查包名、版本、权限、配置格式及 Shell / JavaScript 语法。

## QoS 应用商店插件 1.0.24

- 当前下载包：`luci-app-nradio-qos-pro_1.0.24-1_all.ipk`；支持页固定入口为 [nradio-qos-pro.ipk](https://ghproxy.vip/https://github.com/561410590/ssh-nradio-plugin-installer/raw/refs/heads/main/40-server-web/mayebano-support/nradio-qos-pro.ipk)。在 NRadio 应用商店选择本地安装，配置真实带宽后启用。
- VPN 与双线路联动：启停、VPN 重连和后台检查同步站点路由的 mwan3 排除集合；失败显示诊断，VPN-only 恢复保留限速队列。
- C8-788：依据 `HC-WT9302 / HCMT7987-NAND / NROS 2.2.12.n0.c1` 实机输出适配 `eth3` 蜂窝出口及原厂双栈全宽 mark 分类顺序。
- 合并 IPv6 多地址跟踪、减少队列重建、未保存输入保护和请求超时处理。本地回归与安装包检查通过；实机 VPN 连通性和限速数值需按设备验收。
- 本节说明独立的 QoS 插件更新。

## 适用设备

支持以下官方 NROS 设备：

| 设备 | 机型代号 | NROS 范围 |
| --- | --- | --- |
| `NRadio_C8-688` | `HC-WT9104` | NROS 2.x |
| `NRadio_C8-668` | `HC-WT9108` | NROS 2.x |
| `NRadio_C8-788` | `HC-WT9302` / `HCMT7987-NAND` | NROS 2.x（小容量 NAND 受限配置） |
| `NRadio_C5800-650` | `HC-WT9120` | NROS 2.x |
| `NRadio_C5800-688` | `HC-WT9126` | NROS 2.x |
| `NRadio_NBCPE` | `HC-WT9111` / `NRADIO-WT9111` | NROS 2.x |
| `NRadio_C2000MAX` | `HC-WT9303` | NROS 2.x；已核对 3.0.1 固件元数据 |
| `NRadio_C2000Pro` | `UDX710` / `RG200U-CN` | NROS 2.x（有限兼容） |
| `NRadio_AK68-798` | `HC-WT9194` / `HCMT7987-S256` | NROS 2.x（16 MiB NOR 轻量模式） |
| `NRadio_C2000Ultra` | `HC-WT9500` / `HCMT7987-SNSD` | NROS 2.x；3.0.1 插件实测范围见支持页 |
| `NRadio_N5000` | N5000 | NROS 2.x；已核对 3.0.1 固件元数据 |

标准 OpenWrt 不适用。脚本不是应用商店安装包，也不是固件升级包。

## 安装

先在 NRadio 后台系统安全页开启 SSH，保存并应用。

`NRadio_C8-788` 不能通过隐藏链接开启 SSH。先下载 [SSH 管理 IPK](https://ghproxy.vip/https://github.com/561410590/ssh-nradio-plugin-installer/raw/refs/heads/main/40-server-web/mayebano-support/nradio-ssh-manager.ipk)，在 NRadio 应用商店选择本地安装；安装完成后打开“SSH 管理”并启用 SSH。

`NRadio_AK68-798` 在“更多 → 备份/恢复”上传 [SSH 2222 配置包](https://ghproxy.vip/https://github.com/561410590/ssh-nradio-plugin-installer/raw/refs/heads/main/40-server-web/mayebano-support/AK68-798-SSH-2222.nr)，恢复后重启，使用 LAN 地址和 TCP 2222 登录。配置包不修改 root 密码。

SSH 登录路由器后，在终端执行：

```sh
cd /tmp && wget -O ssh-nradio-plugin-installer.sh https://ghproxy.vip/https://github.com/561410590/ssh-nradio-plugin-installer/raw/refs/heads/main/00-current/ssh-nradio-plugin-installer.sh && sh ssh-nradio-plugin-installer.sh
```

出现 NRadio 脚本菜单后，再按菜单编号继续。

不要把脚本上传到应用商店，也不要当固件升级包使用。

## 功能清单

当前 5 个功能分类：

| 功能分类 | 内容 |
| --- | --- |
| 常用插件安装 | swap（C2000MAX / C2000Ultra）、哈基米、Web SSH、AdGuardHome、OpenList、MosDNS、DDNS-GO、MT5700 WebUI、Open-Box、Docker（C8/C5800 扩展盘、C2000Ultra SD 卡） |
| VPN / 组网 / 路由向导 | EasyTier、ZeroTier、OpenVPN |
| 游戏加速器 | 奇游、雷神、状态读取和卸载链 |
| 应用商店与页面美化 | 卡片视觉、状态徽标、手机保存按钮兼容、原厂还原、C2000Pro / AK68-798 轻量应用商店、OpenWrt LuCI 8080、Argon 主题与 iStore 插件接入 |
| 设备维护与检测 | 统一体检、哈基米依赖修复、封版工具箱、C8/C5800 eMMC 存储扩展、PicoClaw / 鲲鹏小龙虾迁移与还原、通用卸载链、风扇控制、首页 CPU/5G 温度、基站时段监听 V10、硬件加速管理 |

## V3.3.7 更新

- 完整应用商店保留宽屏四列和手机单列，长版本号可换行。系统盘与扩展盘用量分别在 80% 和 90% 变色提醒。
- C5800-688 适配 NROS 2.4.3 多线策略，沿用原厂权重。DNS 排除已离线的线路，IPv6 叠加按需补充 NAT66。
- 联合设置修正 OpenClash 节点 DNS 覆写，保留 AdGuardHome 手动订阅、自定义规则和允许列表。手机隐私订阅可单独启用。

## V3.3.6 更新

- 脚本核对 OpenWrt 发行版与包数据库，21.02 用 opkg 安装 IPK，25.12 用 apk 安装 APK。运行 `sh /root/ssh-nradio-plugin-installer.sh --package-platform` 可查看识别结果。
- C2000Ultra 3.0.1 实机验证了 MosDNS 查询和 DDNS-Go 重启后的管理端口。隔离固件验证了 iStore 与 QuickStart 页面。Docker 客户端可运行，容器服务仍缺少与该固件内核 ABI 匹配的模块。

## V3.3.5 更新

- 适配 C5800-688 NROS 2.4.1，应用商店重装保留原厂存储字段。
- 更新 Open-Box、EasyTier 和 DDNS-GO，按实际安装版本显示 OpenList、MT5700 WebUI 和 AdGuardHome。
- 修正 OpenVPN 的 TUN 补装，去掉首次设密对重新挂载 `/proc` 的依赖。
- 更新 OpenClash + AdGuard 联合设置的域名清单下载源及同步逻辑。

## V3.3.0 更新

- 适配 C2000MAX NROS 2.3.5 的 `/mnt/storage/data`，MAX / Ultra 继续兼容 `/tmp/storage/*` 与 `/mnt/app_data`，核对 SD 分区挂载来源。MAX 2.3.5 已确认存储识别，Ultra 新固件尚未实机验证。
- AdGuardHome `1 > 4 > 1` 完整安装、`1 > 4 > 2` 核心补装；候选包和核心按实际 HTTP 响应耗时排序下载。
- `1 > 11` 联合设置读取当前 YAML、保留用户分流与上游设置，接入原厂多线模式、在线出口和权重。多线模块修正旧保存权重覆盖原厂当前权重的问题，固定出口规则优先。
- 应用商店 `4 > 1` 顶部与“更多”入口共用布局，大屏四列，移除搜索框，统一普通操作弹窗，仅保留右上角关闭与必要操作；重装商店保留 infocd 运行。5800 桌面页面已确认，MAX / Ultra 和手机布局尚未实机验收。
- 当前监听组件为独立基站时段监听 V10，每 10 秒记录退频、低频滞留和稳定恢复时间；按插件时段及限制尝试自动搜网，保留原厂设置与频段列表。旧智能频段 v7 / v8 不再是当前组件。
- 同步 OpenClash 快捷按钮、AdGuard 弹窗和下载兼容修订。总脚本版本日期保留 `2026-10-19`，网页说明包含 `2026-10-20` 的后续修订。

## V3.2.6 更新

- C8-688、C5800-650、C5800-688、NBCPE 开启存储扩展且 rootfs_2nd 挂载正常时，8080 iStore 将插件、新增依赖及缓存直接安装到扩展盘。未开启扩展时及 MAX、Ultra 等其他机型沿用 overlay。
- 修复命令转义、递归目录链接重复创建和 LuCI、Argon 依赖识别；C5800-688 已完成百度网盘插件的扩展盘安装。
- Argon 菜单复用当前页面数据，减少额外请求；深色样式独立加载并使用缓存，省去相同 RPC 地址的重复探测和无用设备查询。
- 版本日期更新为 `2026-10-03`。

## V3.2.5 更新

- 修复 Argon 实时连接统计解析及首次采样，8080 监听跟随已生效的 LAN 地址变化。
- 登录背景支持 JPEG 和大写扩展名，按所选来源读取必应壁纸或本地文件；插件同步覆盖 OpenVPN、AdGuardHome 模板及中文翻译。
- Bootstrap 补齐管理权、挂载点、Swap、防火墙四页及网络诊断；DHCP / DNS 表单加入缓存条目数、同时查询全部上游 DNS 和静态租约 DUID。

## V3.2.4 更新

- 修复雷神安装依赖别名和旧内核模块名兼容；缺少 NETEM 时提示能力受限。C5800-688 已完成安装并接入应用商店。
- 补齐 Argon 8080 四个防火墙页面，修正网络诊断、表单资源、RPC 请求及登录会话；C5800-688 已确认防火墙菜单和基本设置页面显示。
- OpenVPN 商店弹窗统一四页导航，实例列表置前，区分配置、账号和证书缺失；AdGuardHome 优化统计卡、设置分组、趋势与日志显示。
- 完善应用商店更新弹窗的状态判断、超时和重复点击处理，轻量入口统一名称及图标；SSH 菜单统一编号、输入提示和返回入口。
- Docker 支持 C2000Ultra 已挂载 SD 卡，优化概览和手机布局；此项新版实机效果待验证。
- 本地仓库工作流、问题模板、版本文档和文件校验清单同步 V3.2.4 / 2026-09-28。

## V3.2.3 更新

- `4 > 4` 使用 Argon 登录页，恢复 OpenClash 六个中文标签及静态资源；AdGuardHome、OpenVPN 使用原生 LuCI 配置页面。
- 概况恢复动态数据和 WAN 信息，型号保留 `NRadio_` 前缀；5800 按实际线路显示单或双 WAN，其他机型显示单 WAN。Swap 分开显示总容量、已用和空闲。
- 缺少 iStore 时自动安装；安装插件后刷新 8080 路由、所属菜单和静态资源。文件变化检测通过 Lua 文件接口读取，取消对 `stat` 命令的依赖。
- 修复 OpenVPN 配置导入、AdGuardHome 配置重载失败提示；重复安装复用缓存包，资源准备完成后更新页面。
- AdGuardHome 密码只需输入一次，由核心生成并应用密码；等待服务就绪后确认登录，再同步后台账号。商店弹窗提供概览、基础设置、手动配置和运行日志四个标签。
- `4 > 1` 适配完整应用商店的顶部与“更多”入口。MAX / Ultra 使用顶部布局须满足 NROS 2.3.3.1 及以上且存在原厂顶部入口；其余沿用原布局。桌面三列，加入工具栏吸顶、刷新重试、标签左右切换及长名称展开。

### Argon 8080 安装

在脚本中选择 `4 > 4`，完成后访问 `http://路由器LAN地址:8080/`。已有实例再次选择此项即可更新；更新后可按 `Ctrl + F5` 刷新页面。iStore 安装的插件可从商店“打开”或对应菜单进入。

## V3.2.2 更新

- 加入 `4 > 4` Argon 8080 入口，首次安装可直接创建 Argon 实例。
- 完善应用商店卡片、插件弹窗和轻量商店 IPK 上传。

## V3.2.1 更新

- 加入 AdGuardHome 后台账号引导，修复商店弹窗数据读取与重复导航。
- 完善 OpenClash 加密 DNS 设置和 Ultra MT5700 信号读取。

## V3.2.0 更新

- `5 > 5 > 2` 新增 IPv4/IPv6 多线加权分流，使用 NROS 已有 WAN 接口配置出口和权重。
- 支持双栈 IP、网段及目标端口固定出口、IPv6 NAT66、双栈连接数和线路合计速率查看。
- 后台跟踪线路上下线；多个连接共享多线带宽，单个连接保持同一出口。
- C5800-688 双线路双栈访问已验证；工作流接入 15 项本地分流测试及内嵌源码一致性检查。
- 本地支持页及下载包同步 Mesh 1.20.1-4、AK68-798 透传插件 1.2.0-5；版本日期为 `2026-09-14`。

## V3.1.0 更新

- `5 > 11` 硬件加速管理：开启原厂 HNAT、关闭硬件加速并保留软件卸载、查看当前状态。
- 优化应用商店应用栏、打开按钮与操作弹窗，修复标签文字重叠；首页 CPU / 5G 切换按钮仅显示名称。
- 分别显示保存配置、HNAT 实际开关、IPv4/IPv6 卸载规则与 BIND 数量；零绑定显示“尚未观察到硬件命中”。
- 修复 HNAT 状态读取遇到内核日志滚动时误报未知；默认切换保留专用备份与失败恢复，也支持显式无备份模式。开启和关闭均持久保存。
- 首页温度组件更新到 `20260912-6`：打开页面立即采样，按后台新样本计算网速，重复样本和页面刷新不清零；双线路分别计算。
- MT5700 双线路适配更新到 `20260912-2`：补齐 CPE / CPE1 实时速率上报、重复样本去重、真实零速率显示，以及页面独立暂停和重连恢复。
- 版本日期为 `2026-09-12`；本地工作流覆盖 HNAT 状态读取、内嵌脚本语法、配套包与 SHA-256 清单。C5800-688 已实测双线路上报、暂停隔离和重连恢复。

## V3.0.9 更新

- `5 > 3` 修复重复规则跳过重载，同域 HTTP 订阅可同步设置下载策略。
- 域名分流可同时设置经所选策略访问的加密 DNS，重载时清理缓存并核对生效设置。
- 本地支持页同步 V3.0.9 / 2026-09-11，配套 Mesh 1.20.1-2，下载入口及安装命令使用 ghproxy.vip。

## V3.0.7 更新

- GitHub 资源下载加入 `gh-proxy.com` 优先与官方地址自动回退，覆盖哈基米、OpenList、EasyTier、MT5700 WebUI、Web SSH 等安装资源；下载过程显示实际传输进度并支持断点续传。
- `NRadio_C2000Ultra` 接入 C2000MAX 的 SD 卡检测和 Swap 管理：`1 > 1` 默认创建 512 MiB，允许扩容至 2048 MiB；统一体检和应用商店同步显示 Swap 状态。
- MT5700 WebUI 的 C5800 适配按实际 `cpe / cpe1` 显示单线或双线；单线占满一行，只有 `cpe1` 时使用对应连接，双线路的详情、AT 与计划保持隔离。
- AdGuardHome 安装后统一路由器本机与局域网普通查询的 DNS 链，保留已有域名专用上游，并仅按实际变更重启相关服务。
- 更新应用商店 V3、插件弹窗、8080 原生 LuCI 总览、首页 CPU / 5G 温度切换及 5G 连接监听。

## V3.0.6 更新

- 5G 连接监听改为路由器后台常驻服务，每 10 秒记录线路、网络、频段和基站变化；关闭 LuCI 页面后继续记录。
- 修复 4G 频段被误标为 N 频段：LTE 使用 B 前缀，NR 使用 N 前缀。
- 智能频段状态、只读预览、立即执行和运行日志并入 5G 连接监听 LuCI 页面；CLI 子菜单只保留安装或更新、卸载。
- C5800-688 页面新增智能频段可逆启停；停用后系统自行管理频段，连接监听继续运行，可直接重新启用。
- 设备维护菜单按机型连续编号；5G 连接监听继续支持 C5800-650、C5800-688 和 C2000MAX，智能频段仅向 C5800-688 开放。
- 删除安装结束后的重复终验，页面按钮改为稳定网格布局；5G 连接监听组件版本更新到 `20260903-4`。

## V3.0.5 更新

- 新增 `NRadio_C2000Ultra`：识别 `HC-WT9500 / HCMT7987-SNSD`，开放原厂完整应用商店、OpenWrt LuCI 8080、奇游映射及默认通用菜单，保留各机型专属功能限制。
- 新增 `NRadio_AK68-798`：识别 `HC-WT9194 / HCMT7987-S256`，使用 16 MiB NOR 轻量模式。
- `4 > 4` 为 C2000Pro / AK68-798 轻量应用商店；完整应用商店功能对这两个机型隐藏。
- AK68-798 开放 `5 > 10` 首页 CPU 温度显示和统一体检。
- 支持页新增 AK68-798 SSH 2222 恢复教程与 `AK68-798-SSH-2222.nr` 下载。
- Repository checks 校验配置包封装头、gzip/tar 结构、唯一文件、Dropbear 内容、SHA-256、网页链接、Vercel 路由和校验清单。

## V3.0.0 更新

- `SCRIPT_VERSION` 保持 `V3.0.0`，当前本地构建日期为 `2026-08-30`；公开正式 Release 日期仍为 `2026-08-29`。
- 新增 `NRadio_C8-788`：识别 `HC-WT9302 / HCMT7987-NAND`，按 128 MB NAND 小容量配置开放 OpenClash、奇游/雷神、应用商店维护、统一体检、首页温度和风扇控制。
- 新增 `1 > 9 MT5700 WebUI V3.0.0`：安装 `semi-tcpweb` V3.0.0；NRadio 应用商店可打开和卸载，入口跳转 `/5700/`，不安装上游标准 LuCI 菜单包。
- `5 > 11` 调整为仅限 `NRadio_C5800-650 / C5800-688` 的“5G 连接监听”，提供安装或更新与原厂恢复式卸载。
- TTYD / Web SSH 下载允许过期证书环境，移除旧 ttyd 文件所有权拦截和安装尾部失败式校验；访问默认免登录，不再生成或传递 Basic Auth 用户名密码。
- 新增 `4 > 3 OpenWrt 原版 LuCI（8080）`，使用独立目录和独立 uhttpd 监听，不替换 NRadio 80 端口界面。
- 修复 8080 安装链改走 NRadio 主站默认主题的问题；安装结束再次恢复 `/luci-static/nradio`。
- 首页温度、主副 5G 显示、运营商与卡名链继续独立维护；智能频段 v7 在读频段前后核对当前 SIM，SIM 未知或切换中时停止控制。
- 修复智能频段 v7 运行文件缺少 `process_starttime()` 和 `ensure_runtime_dir()` 的问题。
- 兼容 NROS 2.2.12 应用商店手机保存按钮与固件接口差异；保留固件已有功能，只补缺少的接口。
- 支持页加入 C8-788 SSH 管理 IPK 下载和应用商店安装说明；总脚本下载仍指向 `00-current/ssh-nradio-plugin-installer.sh`。
- README、CHANGELOG、CHECKSUMS 和 Repository checks 已同步到 V3.0.0 / 2026-08-30 本地构建。

## V2.9.9 更新

- `SCRIPT_VERSION` 更新为 `V2.9.9`，发布日期 `2026-08-20`。
- 兼容 NROS 2.2.12 官方运营商卡名：固件原生 `sim_name` 优先，官方值为空时才回退精确 ICCID 映射；无有效 ICCID 时不跨页面持久化卡名缓存。
- 同时兼容新固件状态对象与旧固件双参数 `format_isp_info()`，覆盖新旧运营商字段和双卡显示。
- 修复 C2000MAX 应用商店系统状态默认折叠导致 Swap 指标不可见：首次收到 MAX 状态自动展开，用户手动折叠后不再强制重开。
- C2000MAX 已完成纯 SCP 上传和 `4 > 1` 应用商店 V3 五步重跑；`appcenter`、`uhttpd` 与实时 Swap 状态正常。
- 支持页、README、CHANGELOG、CHECKSUMS 和 Repository checks 已同步到 V2.9.9 正式发布口径；Release 资产只包含单一总脚本与校验清单。

## V2.9.8 更新

- 补齐 OpenVPN DNS 清理与 C2000Pro Web SSH 变量，生成的通用卸载助手改为自包含事务链。
- 网页卸载任务加入 PID、退出码、日志、全局锁和超时恢复，避免陈旧 `running` 阻塞后续操作。
- Docker 安装与卸载加入系统文件清单、校验算法和旧残留安全比对；用户改过或被其他软件包接管的文件不删除。
- 下载链兼容 BusyBox/GNU wget 并回退 `uclient-fetch`；隐藏输入在中断时恢复回显，诊断脱敏覆盖更多凭据格式。
- 智能频段当前运行代码以内嵌 v7 为准；独立 `nradio-smart-band.sh` 不属于运行或公开发布依赖。

## V2.9.5 更新

- `SCRIPT_VERSION` 更新为 `V2.9.5`，发布日期 `2026-08-13`。
- 修复应用商店 V3 共享接入链，避免 OpenClash 及其他插件在 LuCI、图标和应用商店接入阶段因旧模板锚点误判而停止。
- OpenClash 安装依赖与 NRadio 定制固件实际能力对齐，移除无法从 21.02.7 feed 安装且不属于官方 IPK 依赖的 `kmod-inet-diag`、`kmod-nft-tproxy`。
- 智能频段、奇游、雷神、MosDNS、DDNS-GO 和 ttyd 撤除固定 MD5/SHA256 安装门禁；继续保留 shell 语法、压缩包可读、IPK 存在和二进制可运行等实际可用性检查。
- 撤除应用商店事务目录、通用 `.bak`、OpenClash 自定义规则、5G 聚合、WebSSH 和 Docker 的持久备份写入；应用商店美化与原厂还原直接执行。
- 支持页同步 `V2.9.5 / 2026-08-13`，预告机型更新为 `NRadio_N5000`，并完成手机首屏五等分导航、双按钮和双列版本面板适配。
- 安全准则收紧为仅限 NROS 2.x；明确本项目是 SSH 脚本，不是应用商店安装包，禁止从应用商店安装。
- README、CHANGELOG、CHECKSUMS 和 GitHub Actions 检查规则已同步；正式发布内容由 `main` 的 Repository checks 验证。

## V2.8.5 更新

- `SCRIPT_VERSION` 更新为 `V2.8.5`，发布日期 `2026-08-10`。
- 完整 `nradio-smart-band v5` 源码内嵌总脚本；上传、下载、保存和发布只需 `ssh-nradio-plugin-installer.sh`，不依赖旁置脚本。
- 新增 `5 > 8 智能频段管理（C5800-688）`：安装或更新、状态、只读模拟、立即执行、日志、卸载均可从中文菜单完成。
- 智能频段策略改为联网健康优先：移动/广电 N28/N41 链路健康时只记录，不再因频段变化频繁 CFUN；IPv4 连续失败后先软恢复，CFUN 仅作带冷却和次数限制的最终手段。
- `5 > 1` 统一体检加入智能频段脚本权限、语法、内嵌 SHA256、cron 唯一性、准确任务行和只读状态检查。
- 支持页升级为 V2.8.5：增加单一总脚本和智能频段状态摘要、历史版本折叠、复制失败提示、键盘焦点、阅读进度与移动端适配。
- 2026-08-11 支持页新增 `NRadio_C2000Ultra` 与后续更名为 `NRadio_N5000` 的“即将支持、暂未适配”预告卡片；未把两款机型加入总脚本识别或功能放行。
- 总脚本、网页和仓库资料已同步至 GitHub `main`，并纳入 `v2.8.5` 正式发布。

## V2.8.0 更新

- `SCRIPT_VERSION` 更新为 `V2.8.0`，发布日期 `2026-08-03`。
- 修复状态值单引号转义；OpenVPN 与 EasyTier 状态文件加入 `NRADIO_STATE_FORMAT='2'`，主脚本、内嵌卸载脚本和生成的 EasyTier 路由脚本拒绝加载旧版无标记状态文件。
- 下载、GitHub API、CDN 探测、EasyTier 状态查询及集成下载链移除不安全 TLS 参数，恢复证书校验。
- `ensure_opkg_update()` 失败时显式返回失败；OpenClash、MosDNS、DDNS-GO、ZeroTier、EasyTier、奇游和雷神等安装入口立即停止，不再带着失败的软件源状态继续安装。
- 奇游与雷神入口脚本继续执行固定 SHA256 校验。
- C5800-688 已运行 `5 > 1` 统一体检：26 PASS、2 WARN、0 FAIL、4 SKIP；核心运行状态通过。
- 当前仅完成本地同步和实机验证；GitHub Release 与公网仍为 `V2.7.5`。

## V2.7.5 更新

- `SCRIPT_VERSION` 更新为 `V2.7.5`，发布日期 `2026-08-02`。
- 新固件已内置 FanControl controller、CBI 或温度模板时，同时跳过内容写入和 `chmod`，避免 OverlayFS 生成 upper 覆盖；该保护同时用于 `NRadio_C8-688` 和 `NRadio_C2000MAX`。
- 保留 OpenClash `v0.47.133` 调试日志标签页兼容、六标签页、iframe 黑屏兜底和原版页面修复。
- 独立维护脚本 `00-current/nradio-smart-band.sh` 更新至 v3：跳过禁用接口、清理旧重试死锁、使用 2 小时冷却和 12 小时重试窗口，并记录实时频段信息。
- C5800-688 / NROS `2.2.8.n0.c0` 已完成现场验证，启用链路保持 NR N1，默认路由不中断。
- 当前脚本 SHA256 和大小见下方“脚本校验”及 [CHECKSUMS.txt](CHECKSUMS.txt)。

## V2.7.0 更新

- 适配 C2000MAX NROS `2.2.8.n0.c1` 固件内置 FanControl LuCI 文件。
- ROM 已有 controller、CBI、`temperature_ajax.htm` 或 `temperature.htm` 时跳过 heredoc 覆盖；固件缺失的美化模板、配置和后台服务继续生成。

## V2.6.5 更新

- OpenWrt 21.02.7 活跃 feed 切换为阿里云源，镜像顺序调整为阿里云、OpenWrt 官方、清华备用。
- OpenClash `v0.47.133` 新增 `Debug Logs` 空状态提示和生成日志后的状态更新。

## V2.6.0 更新

- 新增 `NRadio_C2000Pro` / UDX710 / RG200U-CN 识别及 NROS `2.1.8.n0.c1` 有限兼容。
- 为 C2000Pro 生成最小应用商店兼容层，同时隔离 C2000MAX 存储卡、C8/C5800 `rootfs_2nd`、风扇与 5G 聚合逻辑。

## V2.5.0 更新

- `5 > 6` 新增哈基米依赖检查修复，检查 OpenClash 配置、服务、核心、`ASN.mmdb` 和 `Model.bin`。
- `5 > 1` 增加封版摘要；`5 > 7` 新增脱敏诊断报告、备份清单和动作日志工具箱。

## V2.3.0 更新

- `SCRIPT_VERSION` 更新为 `V2.3.0`，发布日期 `2026-06-13`。
- PicoClaw / 鲲鹏小龙虾接入 C8/C5800 `rootfs_2nd` 应用迁移与还原链，覆盖 `5 > 4 > 5` 和 `5 > 4 > 6`。
- 新增迁移项 `/usr/bin/picoclaw`、`/usr/bin/picoclaw-launcher`、`/.picoclaw`，复用现有 `nradio-apps` 软链记录和服务停启流程。
- 本次只处理已安装 PicoClaw / 鲲鹏小龙虾的落盘迁移，不负责安装插件、登录模型、OpenClash 规则或账号凭据。
- 公网页同步 V2.3.0 版本口径。
- 当前脚本 SHA256：`3f912f428e44a725ed014f6a461d01661d2ded436d5fbec74a3e79e7e59b1243`（大小 1902378 字节）。

## V2.2.5 更新

- `SCRIPT_VERSION` 更新为 `V2.2.5`，发布日期 `2026-06-09`。
- OpenClash 应用商店 iframe 弹窗保留原逻辑，补入黑屏兜底、重载按钮和原版页面顶层跳转。
- OpenClash 保留六个官方标签页：运行状态、插件设置、覆写设置、配置订阅、配置管理、运行日志。
- OpenClash 原版页面隐藏 OEM 顶栏、footer、首页、蜂窝、上网、Wi-Fi、终端和更多，并修复半屏显示。
- 公网页同步 V2.2.5 版本口径，补入 V2.2.0 C2000MAX swap 状态卡日志和 V2.2.5 OpenClash 兼容日志。
- 当前脚本 SHA256：`2666c42c23cddc22ade3911eff0571c967d69821d0cadd3691bb7719a26c6c93`（大小 1899977 字节）。

## V2.2.0 更新

- 应用商店系统状态卡新增 C2000MAX 虚拟内存指标，读取 swap 总量、用量和百分比。
- 非 C2000MAX 自动隐藏 swap 指标，C2000MAX 未启用 swap 时显示“未启用”。

## V2.1.5 更新

- 新增 `NRadio_C5800-650` / `HC-WT9120` 识别，按 NROS 2.x 口径放行。
- Docker / `rootfs_2nd` 扩展盘链补入 C5800-650。
- 缺 NRadio 应用商店环境时，启动层直接退出并提示缺失路径。

## V2.1.0 更新

- Docker 加入常用插件安装菜单第 8 项，仅支持 `NRadio_C5800-688` / `NRadio_C8-688`。
- Docker 安装前要求已启用 `rootfs_2nd` eMMC 扩展盘，下载缓存、feed index、工作目录、IPK 缓存、手动解包目录、备份和 `data-root` 均固定在 `/mnt/rootfs_2nd_data/nradio-apps/docker`。
- Docker LuCI 页面写入 `nradioadv/system/docker`，应用商店入口、图标、状态接口和异步卸载链同步接入。
- Docker 安装链修复 overlay 打满和系统路径污染风险：大体积 Docker 二进制保留扩展盘软链，小依赖库复制到系统路径。
- 公网页同步 V2.1.0 版本口径，当前里程碑改为 Docker 扩展盘安装链接入，历史更新卡只保留 V2.0.70。
- 当前脚本 SHA256：`ec15ab95aca25528f85ed57b1bf2fbc7d243222b2fa1d2262e480892f4da50bd`（大小 1872225 字节）。

## V2.0.70 更新

- 5G 负载均衡支持副 5G / 蜂窝权重设置，保存后自动提交并重启 `mwan3`，避免 UCI 已变但运行态仍停留在旧比例。
- 新增 **C8/C5800 eMMC 存储扩展**，支持将 `rootfs_2nd` 接入为扩展盘，并提供应用迁移、还原和第二系统烧录保护。
- OpenClash / AdGuardHome 还原支持 hybrid 保留策略，overlay 空间不足时保留大项子链接，避免误删扩展盘真实内容。
- OpenClash 扩展盘迁移和哈基米分流助手重载前新增 `ASN.mmdb` 有效性校验，缺失或异常时先停止并提示补齐。
- 修复 OpenList 在 C8/C5800 存储扩展后 `/mnt/app_data/openlist` 断链目标缺失导致安装失败的问题；安装链会识别符号链接并先修复扩展盘目标目录。
- 修复 DDNS-GO 迁移到扩展盘后以 `ddns-go` 用户启动失败的问题，迁移/还原菜单会修正 `nradio-apps` 路径可穿透权限。
- OpenVPN 页面升级到 Mk5 深色玻璃界面，pass 7 至 pass 10 精修已回写总脚本，补强标题、摘要卡、按钮、日志、诊断区、弹窗和小屏防溢出细节。
- AdGuardHome 与应用商店页面美化继续回写总脚本，AdGuardHome 状态页精修、应用商店 pass 3 至 pass 6、系统卡片内存显示、OpenVPN 版本号短显示和 C2000MAX 1 号卡白条修复已进入安装输出。
- 公网页同步 V2.0.70 版本口径，并保留粉色主题视觉精修。
- 本地全量 bug 扫描收口：安装链移除 `base64` / `gzip` 依赖路径，OpenList / DDNS-GO 归档校验改为 tar 自检，MosDNS 解压前补齐 `unzip` 依赖兜底，应用商店 iframe 关闭与外层布局清洗链同步修复。
- 常用插件菜单中的 **扩容 swap 虚拟内存** 仅支持 `NRadio_C2000MAX`，菜单文案同步标明限制。
- 当前脚本 SHA256：`b4aad4ddabde87ce3f4eff2890a4193eb474cf757e9788307fab75ee441b155f`（大小 1702232 字节）。

## V2.0.50 更新

- 新增 **DDNS-GO** 插件（常用插件菜单第 7 项），包含三件套安装、OEM 包装页、图标、应用商店注册、异步卸载链和虚拟内存接入。
- DDNS-GO 首次安装会在启动服务前设置 Web 登录账号密码，并初始化 `/etc/ddns-go/ddns-go-config.yaml`。
- 修复 `opkg print-architecture` 中 `noarch` 排在前面时导致 DDNS-GO 架构误判的问题。
- 补强应用商店 `package_list` 路由校验、旧路由清理、异步卸载日志、同插件并发锁和 opkg 锁等待。
- C2000MAX 安装 OpenList 时自动改用 lite 包，并把下载包与解压目录放到存储卡，降低 `/tmp` 内存占用和文件过大导致的安装失败风险。
- 公网页同步 V2.0.50 已发布口径，补入 DDNS-GO、应用商店卡片布局和 AdGuardHome 内页二次重新美化说明。
- 当前脚本 SHA256：`e32fc09076793822635c65e174e32caf55ab9ecf8e6f9039cccbf5ab635e188a`（大小 1163194 字节）。

## 版本记录

- `V3.0.6`：5G 后台持续监听、4G B 频段识别、智能频段 LuCI 整合与可逆启停。
- `V3.0.5`：C2000 Ultra 与 AK68-798 适配、SSH 2222 恢复教程和可靠性更新。
- `V3.0.0`：全机型 5G 连接优化、OpenWrt LuCI 8080、智能频段 v7、首页双 5G 与温度显示、NROS 2.2.12 页面兼容。
- `V2.9.9`：NROS 2.2.12 官方卡名原生优先、旧固件 ICCID 回退、C2000MAX Swap 状态自动展开。
- `V2.9.8`：卸载事务与全局锁、Docker 文件清单、wget 后备、终端回显恢复和诊断脱敏收口。
- `V2.9.5`：应用商店 V3 共享接入修复、OpenClash 定制固件依赖收口、固定安装哈希与持久备份撤除、支持页手机适配。
- `V2.8.5`：智能频段 v5 内嵌总脚本、`5 > 8` 中文管理、联网健康优先策略与支持页交互优化。
- `V2.8.0`：状态文件注入防护、TLS 校验恢复、opkg 失败阻断，并完成 C5800-688 统一体检。
- `V2.7.5`：FanControl ROM 文件完全免写、OpenClash 新 LuCI 兼容保留、C5800-688 智能频段 v3 现场验证。
- `V2.7.0`：C2000MAX NROS 2.2.8 固件内置 FanControl 文件识别。
- `V2.6.5`：OpenWrt feed 切换阿里云源，适配 OpenClash v0.47.133 调试日志页。
- `V2.6.0`：新增 C2000Pro 机型识别与最小应用商店兼容层。
- `V2.5.0`：哈基米依赖检查修复、封版摘要和封版工具箱。
- `V2.3.0`：PicoClaw / 鲲鹏小龙虾接入扩展盘迁移与还原链。
- `V2.2.5`：OpenClash iframe 黑屏兜底、原版页面顶层跳转、六标签保留、OEM 顶栏隐藏和半屏修复。
- `V2.2.0`：C2000MAX 应用商店系统状态卡补入 swap 虚拟内存显示。
- `V2.1.5`：C5800-650 / HC-WT9120 支持、NROS 2.x 口径放行、应用商店缺失启动阻断。
- `V2.1.0`：Docker 扩展盘安装链接入、C8/C5800 rootfs_2nd 落盘、Docker LuCI 页面、应用商店入口和卸载链接入。
- `V2.0.70`：5G 负载均衡权重设置、mwan3 运行态生效修复、OpenVPN Mk5 pass10、AdGuardHome 状态页精修、应用商店显示修复、C2000MAX 1 号卡白条修复和公网页粉色视觉精修。
- `V2.0.60`：C8/C5800 eMMC 存储扩展、OpenList 存储扩展断链修复、hybrid 应用还原、DDNS-GO 迁移权限修复、OpenClash ASN.mmdb 防丢失校验、C2000MAX swap 菜单限制。
- `V2.0.55`：统一体检增强、哈基米傻瓜分流助手、OpenList C2000MAX 风险提示和哈基米规则生效修复。
- `V2.0.50`：DDNS-GO 集成，OpenList C2000MAX 安装链降内存，应用商店和 AdGuardHome 页面重新美化，卸载链和校验链补强。
- `V2.0.40`：EasyTier / MosDNS 修复，AdGuardHome 内页重新美化并补齐监听和统计链路。
- `V2.0.35`：新增 MosDNS 插件。
- `V2.0.30`：雷神卸载残留清理。
- `V2.0.25`：应用商店原厂还原入口与版本头更新。
- `V2.0.20`：OpenVPN 控制台界面升级。
- `V2.0.15`：奇游 / 雷神源切换。
- `V2.0.10`：风扇定时策略。
- `V2.0.7`：新增 `NRadio_C8-668`。
- `V2.0.6`：奇游状态与应用商店标记收口。
- `V2.0.3`：风扇控制增强。
- `V2.0.2`：FanControl 路由、奇游 / 雷神阶段提示和 SHA256 日志补齐。
- `V2.0.1`：风扇控制支持 `NRadio_C8-688` / `NRadio_C2000MAX`。
- `V2.0.0`：默认下载脚本切到正式版。

## 文件

| 文件 | 用途 |
| --- | --- |
| `00-current/ssh-nradio-plugin-installer.sh` | V3.3.7 单一总脚本，包含 NROS 3.0 软件包适配、基站时段监听及设备维护 |
| `00-current/nradio-smart-band.sh` | 历史独立开发校验源；旧智能频段已退役，不是当前运行或发布依赖 |
| `40-server-web/mayebano-support/index.html` | V3.3.7 支持页入口，2026-12-26 更新 |
| `40-server-web/mayebano-support/AK68-798-SSH-2222.nr` | AK68-798 SSH 2222 配置恢复包 |
| `40-server-web/mayebano-support/nradio-ssh-manager.ipk` | C8-788 在 NRadio 应用商店本地安装的 SSH 管理包 |
| `40-server-web/mayebano-support/nradio-mesh.ipk` | NROS 应用商店本地安装的 Mesh 组网包 |
| `40-server-web/mayebano-support/luci-app-nradio-ak798-bridge_1.2.0-5_all.ipk` | 安装在 C5800 的 AK68-798 透传管理包 |
| `40-server-web/mayebano-support/nradio-qos-pro.ipk` | NROS 应用商店本地安装的 QoS 限速包 |
| `40-server-web/mayebano-support/ai_studio_code.html` | 历史支持页源稿，仍保留 V2.2.5 展示口径 |
| `40-server-web/mayebano-support/wechat-donate.png` | 微信支持图片 |
| `CHECKSUMS.txt` | 当前公开文件校验 |
| `CHANGELOG.md` | 版本记录 |
| `CONTRIBUTING.md` | 反馈和贡献说明 |
| `SECURITY.md` | 安全反馈 |

## 发布前校验

本地准备发布前，以下文件必须同步：

- `README.md`
- `CHANGELOG.md`
- `CHECKSUMS.txt`
- `.github/workflows/repo-check.yml`
- `vercel.json`
- `00-current/ssh-nradio-plugin-installer.sh`
- `40-server-web/mayebano-support/index.html`
- `40-server-web/mayebano-support/AK68-798-SSH-2222.nr`
- `40-server-web/mayebano-support/nradio-ssh-manager.ipk`
- `40-server-web/mayebano-support/nradio-mesh.ipk`
- `40-server-web/mayebano-support/luci-app-nradio-ak798-bridge_1.2.0-5_all.ipk`
- `40-server-web/mayebano-support/nradio-qos-pro.ipk`

建议本地先跑：

```sh
git diff --check -- README.md CHANGELOG.md CHECKSUMS.txt .github/workflows/repo-check.yml 00-current/ssh-nradio-plugin-installer.sh 40-server-web/mayebano-support/index.html
sh -n 00-current/ssh-nradio-plugin-installer.sh
bash -n 00-current/ssh-nradio-plugin-installer.sh
```

`CHECKSUMS.txt` 记录 V3.3.7 配套文件的 SHA-256 与字节数，涵盖总脚本、支持页及网页资源、AK68-798 SSH 配置包、四个插件 IPK 和 `vercel.json`。

## 脚本校验

当前脚本：

```text
SHA256  f92864d114795682546e948fd520179f9b499da627c7f72fb6a40d9e9cd5ca82
Bytes   4137133
Path    00-current/ssh-nradio-plugin-installer.sh
```

更多校验值见 [CHECKSUMS.txt](CHECKSUMS.txt)。

## 反馈

- 反馈问题前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。
- 安全相关反馈请阅读 [SECURITY.md](SECURITY.md)。
- 提交 issue 时不要公开 root 密码、Cookie、SSH 地址、私有密钥或完整现场备份。

## 开源许可证

本项目使用 [MIT License](LICENSE) 开源。
