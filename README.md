# KWall (`openwrt-kwall`)

面向现代 OpenWrt 22.03+ / Kwrt 深度重构的高性能透明代理客户端与服务端套件，采用 **纯 `fw4 / nftables` 单一原子防火墙数据面** 与 **纯 `Sing-Box 1.14+ / sing-box-extended` 单核全协议架构**，兼顾低配硬路由内存安全、千兆硬件加速分流与零断流交互体验。

本仓库由两个协同维护的软件包组成：

* **`luci-app-kwall`**：按需懒加载 LuCI 控制面板、全协议订阅与配置转换引擎、三级自适应无损重载管线、`fw4 / nftables` 原子透明转发脚本与二阶智能选路守护进程。
* **`sing-box-extended`**：针对路由器闪存与内存深度精简的 `shtorm-7/sing-box-extended` 核心软件包，内置无损依赖裁剪补丁与 `kwall_slim` 编译标签双向感知机制。

> **项目渊源与上游声明**：本项目源自 [kiddin9/openwrt-kwall](https://github.com/kiddin9/openwrt-kwall)，其代码基于 [Openwrt-Passwall/openwrt-passwall](https://github.com/Openwrt-Passwall/openwrt-passwall)（`GPL-3.0`）与 [shtorm-7/sing-box-extended](https://github.com/shtorm-7/sing-box-extended)（`GPL-3.0-or-later`）进行重构与二次开发。上游项目由 **kiddin9（Kwrt / [openwrt.ai](https://openwrt.ai/)）** 维护；本仓库是独立 fork，由仓库所有者维护本仓库的代码调整、构建工作流与 APK 软件源发布。上游项目及原作者的版权和许可声明保持不变。

## KWall OpenWrt 25.12 APK 软件源

本仓库提供面向 **OpenWrt 25.12** 的第三方 APK 软件源，软件包由本仓库的 GitHub Actions 从已发布的 Release 构建索引并发布到 GitHub Pages。

| 项目 | 信息 |
| :--- | :--- |
| 软件源索引（packages.adb） | [打开 APK 软件源索引](https://joshuagpt.github.io/openwrt-kwall/25.12/aarch64_cortex-a53/packages.adb) |
| 签名公钥 | [下载 kwall-repo.pem](https://joshuagpt.github.io/openwrt-kwall/kwall-repo.pem) |
| 软件源主页 | [KWall APK Feed](https://joshuagpt.github.io/openwrt-kwall/) |
| 适用版本 | OpenWrt 25.12.x |
| 目标平台 | mediatek/filogic |
| 软件包架构 | aarch64_cortex-a53 |
| 包管理器 | apk |

### 添加软件源（OpenWrt 25.12）

操作方式与 Nikki 等第三方软件源类似：**添加一次签名公钥和软件源地址**，之后即可通过 LuCI「系统 → 软件包」刷新列表、搜索和管理软件包。OpenWrt 25.12 使用 APK 包管理器，以下命令适用于本仓库当前发布的 `aarch64_cortex-a53` 软件源。

先通过 SSH 登录路由器，执行：

```sh
# 1. 下载并检查 KWall 软件源签名公钥
mkdir -p /etc/apk/keys
wget -O /tmp/kwall-repo.pem \
  https://joshuagpt.github.io/openwrt-kwall/kwall-repo.pem &&
grep -q "BEGIN PUBLIC KEY" /tmp/kwall-repo.pem &&
grep -q "END PUBLIC KEY" /tmp/kwall-repo.pem &&
cp /tmp/kwall-repo.pem /etc/apk/keys/kwall-repo.pem

# 2. 添加 KWall APK 软件源（重复执行不会重复写入）
mkdir -p /etc/apk/repositories.d
KWALL_REPO='https://joshuagpt.github.io/openwrt-kwall/25.12/aarch64_cortex-a53/packages.adb'
touch /etc/apk/repositories.d/kwall.list
grep -qxF "$KWALL_REPO" /etc/apk/repositories.d/kwall.list ||
  echo "$KWALL_REPO" >> /etc/apk/repositories.d/kwall.list

# 3. 更新软件包索引
apk update

# 4. 查询 KWall 软件包，确认软件源已生效（此步骤不会安装软件）
apk search -x luci-app-kwall
apk search -x luci-i18n-kwall-zh-cn
apk search -x sing-box-extended
```

如果 `apk update` 成功，且上述查询能找到对应软件包，就表示软件源已添加成功。之后可在 LuCI「系统 → 软件包」中刷新并搜索 `kwall`。

**重要：首次验证时不要直接安装软件包。** 尤其是 `sing-box-extended`：它是 KWall 配套的定制核心，当前发布版本可能与设备上已有的官方 `sing-box` 冲突或发生替换。请先核对版本、依赖和冲突关系，再决定是否安装。添加软件源和更新索引本身不会替换现有核心。

如需移除该软件源，可删除 `/etc/apk/repositories.d/kwall.list` 和 `/etc/apk/keys/kwall-repo.pem`，再执行 `apk update`；这不会自动卸载已经安装的软件包。

### 当前发布的软件包

- **luci-app-kwall**：KWall LuCI 主程序
- **luci-i18n-kwall-zh-cn**：简体中文语言包
- **sing-box-extended**：KWall 定制版 sing-box 核心

### 使用说明与注意事项

1. 请先确认设备运行 **OpenWrt 25.12.x**，且软件包架构为 **aarch64_cortex-a53**；其他版本或架构请勿直接使用此索引。
2. 按照下方“添加软件源”步骤导入签名公钥并配置软件源，然后更新 APK 索引。
3. 这是由本仓库维护的**第三方软件源**，并非 OpenWrt 官方软件源。安装前请检查软件包版本、依赖关系及其对现有系统组件的影响。
4. 当前索引中的 **sing-box-extended** 与 OpenWrt 官方 **sing-box** 是不同的软件包。若设备已安装其他 sing-box 核心，请先核对包间冲突、替换关系和版本要求，不要直接覆盖现有可用环境。
5. **kwall-repo.pem** 是公开签名公钥，可以分发；用于签名的私钥必须由仓库维护者妥善保管，**不得上传到仓库或公开分享**。

> 软件包以 [GitHub Releases](https://github.com/Joshuagpt/openwrt-kwall/releases) 中的发布版本为准；软件源主页会显示最近一次发布所对应的 Release。



## 一、 100% 独立命名空间与零冲突隔离

KWall 从软件包层到 Linux 内核网络栈均采用 **100% 独立命名空间**，不包含任何读取、修改或迁移传统代理插件配置的逻辑，可在同一固件内与其他网络组件互不干扰地并存：

| 隔离维度 | KWall 独立命名空间 | 架构说明 |
| :--- | :--- | :--- |
| **软件包与权限** | `luci-app-kwall` / `luci-i18n-kwall-zh-cn` / `sing-box-extended` | 独立软件包名、菜单路由（`admin/services/kwall`）、`rpcd` ACL 与 `PROVIDES:=sing-box` |
| **UCI 与运行目录** | `/etc/config/kwall`、`kwall_server`、`/etc/kwall/*`、`/usr/share/kwall/*` | 持久化配置与 `.srs` 缓存落盘存储；高频测速、落地地区与热重载快照全量驻留 `/tmp/etc/kwall*` 内存盘，零闪存磨损 |
| **LuCI 模块与静态资源** | `luci.kwall.*`、`/luci-static/resources/view/kwall/*` | 1 个轻量路由入口 + 按需懒加载业务控制器，静态 JS/CSS 携带版本指纹强缓存 |
| **防火墙表 / 集合 / 链** | `nftables` `inet kwall` 表、`kwl_*` 集合、`KWL_*` 链、`/var/etc/kwall.include` | 纯 `fw4` 原生原子事务加载，彻底移除 `fw3 / iptables / ipset` 历史包袱 |
| **内核路由表 / 标记 / 组** | TProxy `table 998`、TUN `kwl-tun` (`table 106`)、`0x4b005731` / `0x4b005732`、`DIRECT_GID=9922` | 独立 `fwmark`（`KWL1` / `KWL2`）、策略路由优先级与核心/并发测速内核直连豁免组 |
| **本地默认协同端口** | 外置 DNS `1253`、透明转发起点 `2041`、本地监听与 API 起点 `2070` / `2078` / `2090` / `29090` | 默认错开常见代理端口，支持运行时端口占用自动顺延探测与 `flock` 跨服务无竞态同步 |

## 二、 核心架构与工程演进

### 1. 纯 `fw4 / nftables` 原子数据面与硬件加速协同

* **国内直连满速卸载、代理流量精准旁路**：依托单一 `inet kwall` 表与动态 `nftset` 实现大陆与局域网网段内核直通，通过双向 `ct mark` 精准旁路 `fw4` Flowtable 软件/硬件卸载——国内直连流量跑满硬件加速，代理流量稳走内核栈不丢包，并内置 IPv6 与 WebRTC 防泄漏护栏。
* **`O(1)` 内核级设备访问控制**：摒弃消耗大量内存的多核心实例 ACL，统一收敛至 `nftables` 集合级设备访问控制（支持全屋默认接管黑名单内核直通、白名单代理、主机游戏高端口直通保 NAT1，以及局域网设备独立绑定简洁分流出口），`<30ms` 热生效，并自动检测基于非静态 DHCP 租约 IP 的分流漂移风险。

### 2. 三级自适应无损重载引擎（告别盲目全量重启）

点击 **`[保存并应用]`** 或快捷切换时，后台自动计算 `firewall_hash` 与 `topology_hash` 并路由至最小开销执行级，同时在前端实时反馈本次生效级别：

| 重载级别 | 触发条件 | 耗时量级 | 底层执行动作与保活范围 |
| :--- | :--- | :--- | :--- |
| **Tier 1 · API 热切** | 仅切换主节点、默认出站或分流通道节点指向 | `~15ms` | 调用 Clash API 热切 Selector、自动触发 `POST /cache/fakeip/flush` 并仅断开旧代理连接，不杀核心、不刷防火墙、国内连接零断流 |
| **Tier 2 · 核心热换** | 修改节点参数、订阅、分流规则或自定义域名列表（防火墙拓扑未变） | `~150–250ms` | 先经 `sing-box check` 预校验，在 `kwall_dnsmasq_sync.lock` 互斥锁下平滑替换核心进程、自动恢复 `kwl-tun` (`table 106`)、刷新动态 DNS `nftset` 并 `SIGHUP` `dnsmasq`，免拆防火墙且完整保留 `.srs` 缓存库 |
| **Tier 3 · 全量重建** | 透明转发端口、静态 IP 集合或内核 L7 旁路状态发生变更 | 秒级原子切换 | 原子重建 `inet kwall` 表与核心配置；除显式执行“清空缓存集”外，全程保留 `singbox_global.db` 二进制规则集缓存 |

### 3. 双模 DNS 分治、七层确定性自定义规则与协议防卡顿

* **双模最优 DNS 管线**：
  * **简洁分流模式**：采用 Sing-Box 1.14+ 原生 `evaluate + match_response (race: true) + route (speculative: true)` 并发竞速与响应级国内 IP 二次兜底架构，单核内部零拷贝完成未知域名解析与分流判定。
  * **单节点模式**：采用 `chinadns-ng` 双上游并发防污染，在将 DNS 响应返回给局域网客户端**之前**完成内核 `nftset` 原子写入，根除首包走错路由问题。
* **自定义规则列表全模式贯通**：简洁分流完整接管模式下原生接入六大自定义列表（`block_host/ip`、`direct_host/ip`、`proxy_host/ip`），按 **拦截 → 设备策略 → 高特异性代理子域名提权（`#--5`） → 直连 → 用户代理 → 分流通道 → 默认兜底** 确定性顺序匹配，支持私网/异地组网网段穿透，并通过 `/var/lock/kwall_dnsmasq_sync.lock` 与 `openwrt-adblock` 实现零竞态双向协同。
* **Server-First 协议免嗅探防呆**：针对非 UDP 入站采用 Sing-Box 逻辑复合规则（`type: "logical", mode: "and"`），精准豁免 `21 / 22 / 23 / 25 / 110 / 143 / 587 / 3306 / 5900` 等服务端先发包 TCP 端口的 300ms 嗅探等待，同时完整保留 `465 / 993 / 995` 隐式 TLS SNI 识别与高端口 BitTorrent L7 嗅探拦截。

### 4. 二阶香港优先智能选点、6 类测速归因与 AI 实测落地防封

* **二阶零等待智能选点**：首次导入或无活动节点启动时，一阶通过 `DIRECT_GID (9922)` 非阻塞并发探测在亚秒级优先锁定最低延迟香港节点（自动过滤流量/到期公告卡并降权 `>=2x` 高倍率节点，回国模式则优先大陆节点），并将真实 RTT 种子跨重启预热至首页；二阶由后台守护进程免打扰完成 HTTP 204 端到端校准（需同时快 `>=25ms` 且 `>=20%` 方可同区无感择优热切），杜绝中转“TCP 假活”与跨区误跳。
* **6 类失败归因与零磨损新鲜度缓存**：节点测速失败自动细分归因为 **`DNS 失败`、`连接拒绝`、`TLS 握手失败`、`连接重置 / EOF`、`连接超时`、`HTTP 状态码异常`**（点击徽章可查原始错误摘要），测速结果与相对新鲜度时间戳持久化于 `/tmp/etc/kwall/delays_cache.json`，刷新页面不丢失、不写闪存。
* **AI 优选池实测落地防伪造**：内置三级出口地理探针（`ipinfo.io` → `api.ip.sb` → `cloudflare/cdn-cgi/trace`），自动识别“备注标称日本/美国、实际出口落地香港”的伪造或广播节点，将实测落入受限地区（`HK / MO / CN / RU / BY / IR / KP`）的节点自动剔除出 `AI 服务 (_ai_sticky)` 候选池。

### 5. 全协议订阅兼容、订阅节点锁参保护与路由器底线自愈

* **全生态订阅与原生 Xray / Clash / Sing-Box 配置解析**：万能导入完整支持订阅 URL（`Clash.Meta → v2rayN → KWall` 多级 UA 自动降级协商）、客户端一键协议（`clash://`、`sing-box://`、`mihomo://`、`v2rayng://`、`xray://`、`hiddify://`、`sub://`）、分享链接、含 `proxy-providers` 的 Clash YAML、Sing-Box JSON 及 **原生 Xray v25+/v26 JSON**（含 `[...]` 多节点数组、`dialerProxy` 链式前置代理、无 TLS 裸 VLESS Encryption + Vision、43 位 `spki` 指纹补齐与 SS 插件自动转换）。
* **订阅节点参数锁定（`user_edited`）与订阅优先去重**：手动修改订阅节点的备注、分组、地址、端口或链式代理后，系统自动记录原始快照（`sub_orig`）并锁定已改字段，后续定时更新订阅绝不冲掉用户自定义修改，同时支持离线一键恢复原始订阅参数；连接指纹安全去重默认优先保留活跃订阅节点、清理手工重复粘贴副本，并自动创建 `pre_dedup` 快照与迁移全部分流引用。
* **小内存路由器自适应护栏与崩溃紧急自愈**：
  * **自适应 `GOMEMLIMIT` 软上限**：仅对物理内存 `<= 512MB` 的硬路由按约 `45%` 内存动态注入 `96–240 MiB` Go 运行时软内存上限以防突发连接触发内核 OOM Kill；`> 512MB` 大内存机型与软路由保持完全无限制，零 GC 吞吐损耗。
  * **核心连续崩溃直连自愈（`KW-SAFE-001`）**：若主核心因极端错误配置连续崩溃重启达上限（`10` 次），`monitor.sh` 在确认无并发配置锁后自动卸载 `nftables` 透明劫持并清理临时 `dnsmasq` 转发规则，优先恢复全屋局域网正常国内上网与 DNS 解析，同时在面板置顶提示 `KW-SAFE-001` 故障码与修复指引。

### 6. 深度精简定制版 `sing-box-extended` 引擎

* **前沿协议与游戏 NAT1**：原生支持 **XHTTP（SplitHTTP / XMUX / 上下行 CDN 分离）**、**mKCP**、**VLESS Encryption（后量子加密）**、**REALITY `X25519MLKEM768`**、**Rmux**，以及 TUN / TProxy 下的 **`endpoint_independent` Full-Cone NAT1** 映射。
* **邻居发现与二进制规则编译**：内置 Netlink 邻居表发现（`find_neighbor`）与 `/tmp/dhcp.leases` 实时监听，连接流自动关联局域网设备名与 MAC；支持远程 AdGuard / Clash 规则集自动转译编译为高性能 `.srs`。
* **`kwall_slim` 无损瘦身**：通过编译标签隔离补丁默认剥离未使用的集群 `grpc / protobuf`、`certmagic / acmez / zap`、`dbus`、`yaml.v3`、`tor` 与桌面调试 CLI，未压缩二进制缩减约 **25%～30%**（节省约 8～10.5 MB，空载内存降低约 3～5 MB），且 LuCI 前端可根据核心编译标签自动显隐扩展协议。

## 三、 工作区导航与交互设计

顶栏收敛为 **5 大核心工作区**（加按需显隐的 **服务端**），全站保持 **「顶栏工作区 + 单排子标签」两级扁平导航**，外层 100% 遵循原生 LuCI 容器规范，无缝适配 `vantage`、`bootstrap`、`argon`、`material` 等亮 / 暗色主题：

| 顶栏工作区 | 单层子标签 | 核心能力与交互体验 |
| :--- | :--- | :--- |
| **总览与基本设置** | `基本设置` / `智能优选` | 双行运行看板（核心物理内存 **`VmRSS` 徽章**、启动防红闪过渡态、国内/海外连通测速、七平台流媒体与 AI 解锁探测、实测落地 IP / 国旗 / ASN 自动回写、`KW-*` 结构化故障自愈横幅、一键启停与 **⚡ 节点快捷切换**）；空节点自动展开 **万能导入**；境内出海 / 海外回国一键切换 |
| **节点与订阅** | `订阅与概览` / `节点列表` / `偏好与过滤` | 订阅流量色阶进度条与到期预警、订阅独立私有 DNS 隔离；Unicode 国旗安全的 **首尾保留省略号**（保留开头国旗与末尾节点编号）；6 类测速失败归因与新鲜度提示、**AI 候选池落地地区实测校验**、**订阅节点锁参徽章与一键重置**、**订阅优先安全去重**、浮动批处理条与侧滑快速编辑抽屉（内置单节点/链式代理隔离实测） |
| **分流与设备** | `分流规则` / `设备访问控制` / `分流参数` / `自定义规则列表` / `规则库与更新` | `O(1)` 设备访问控制（**非静态 DHCP 租约漂移预警 + 一键静态绑定 MAC**）；顶部 **「试一试」 `<3ms` 双层静态推演 + 一键闭环钉选直连/代理**；一键跳转 **7 站点分流矩阵自检**；分流规则绑定节点丢失预警；自定义规则编辑器支持快速检索、一键格式化去重与 URL `#fragment` 智能识别；远程 AdGuard / Clash 规则编译 `.srs`；异地组网网段一键直连豁免 |
| **系统与高级** | `DNS 高级` / `转发配置` / `核心设置` / `Socks 配置` / `系统与维护` / `组件更新` | 顶部动态推导 **当前 DNS 查询路径**（点击步骤直接定位配置项）、免重启 **刷新 DNS 与 FakeIP 缓存**、按域名 DNS 复写与 AdGuardHome / MosDNS 协同端口；TProxy / Redirect / TUN (NAT1) 切换；四大模块勾选备份、**公开分享脱敏备份导出**、**恢复前配置与规则行数 Diff 差异预览**、5 份本地防呆自动快照与语义脱敏诊断包 |
| **连接与诊断** | `实时连接` / `分流诊断` / 四通道实时日志 | 分流通道流量占比条、活跃连接 **`-排除词` 与 `"精确短语"` 检索**、**同源同目标 `×N` 折叠聚合**、**EMA 平滑实时速率**、一键清空 DNS/FakeIP 缓存及双粒度域名钉选（支持一键撤销）；**7 站点端到端分流矩阵真实验证**（静态推演 vs 实测出站一致性比对 + AI 落地风控告警 + 一键修复）与六维并发故障定责；四通道日志框选自动冻结刷新 |
| **服务端** | 按需动态显隐 | 多协议入站服务端（VLESS REALITY / Decryption / XHTTP / mKCP / Hysteria2 / TUIC / AnyTLS 等）与多用户独立分流；启用服务端或勾选常驻时显示于顶栏，默认收纳于 `系统与高级 -> 系统与维护` |

## 四、 国内宽带静默护栏与智能调度

以下五大护栏无需任何手动开关，随网络拓扑自动静默生效：

1. **国产 App 私有 HTTPDNS 防绕过**：跟随 `DNS 重定向` 在防火墙层对商业私有 HTTPDNS 专用 IP 的 `80/443` 快速返回 `TCP RST / ICMP Unreachable`（位于 `direct_ip` 白名单之后，绝不误伤 `223.5.5.5` / `1.12.12.12` 等公共 DoH），并在核心 DNS 层拦截 `httpdns.*` 调度域名，促使客户端 `<5ms` 回退标准 DNS 管线。
2. **工业级 `FakeIP Filter` 免污染白名单**：开启 FakeIP 时自动前置主流操作系统联网探针、游戏主机 STUN / NAT 域名、局域网域名、NTP 域名与国内本地认证域名，并自动合并用户 `direct_host` 与 `domains_excluded`。
3. **无 RTC 电池硬路由冷启动裸 IP NTP 抢救**：`UDP 123` 与主流 NTP 域名全程强制直连；开机检测到系统时间未同步时，先通过公共 NTP **裸 IP**（零 DNS 依赖）执行 3 秒硬超时极速校时再拉起核心，彻底消除断电重启后 TLS / REALITY / DoH 证书时间死锁。
4. **国内双栈宽带海外 `AAAA` 精细剥离**：国内直连与 FakeIP 白名单域名完整保留原生 `A + AAAA` 双栈解析以跑满国内 IPv6 带宽；同时利用 Sing-Box `query_type: ["AAAA"]` 规则精准剥离代理域名 IPv6 解析，消除海外无效 IPv6 引发的首屏等待卡顿。
5. **直连加密 DNS 动态公网 `/24` 隐私 ECS**：启动及 PPPoE 重拨时自动提取 WAN 合法公网 IPv4（严格排除 `100.64.0.0/10` CGNAT 与私网网段）并截断为 `x.x.x.0/24`，仅注入直连 DoH 通道以命中省内就近 CDN。

此外，`AI 服务 (_ai_sticky)` 优选池独立采用 `chat.openai.com/cdn-cgi/trace` 边缘探针配合 `30000ms` 粘性容差防止频繁跳 IP 触发风控；`Hysteria2` 多端口节点默认启用 **BBR** 拥塞控制并自动补齐 `30s` 端口跳跃间隔；全模式底层内置高端口 `bittorrent` 嗅探与公共 Tracker 直连保护。

## 五、 支持协议与特性矩阵

| 类别 | 核心引擎 | 支持协议与传输层特性 |
| :--- | :--- | :--- |
| **客户端主力出站（默认内置）** | **`sing-box-extended`（`>= 1.14.10`）** | **VLESS**（REALITY `X25519MLKEM768` / Post-Quantum `Encryption` / Vision / **XHTTP (SplitHTTP + XMUX + 上下行分离)** / **mKCP** / WS / gRPC-lite / HTTPUpgrade / QUIC）、**VMess**、**Trojan**、**Shadowsocks**（SS-2022 / SIP003 / `v2ray-plugin` / `obfs-local` / **ShadowTLS v3**）、**Hysteria 2**（端口跳跃 / BBR / Brutal / Realms）、**TUIC v5**、**AnyTLS**、**Snell v4–v6**、**WireGuard / AmneziaWG**、**Cloudflare WARP / MASQUE**、**SOCKS5**、**HTTP**（全系支持 `smux / yamux / h2mux / rmux`、uTLS 指纹、TLS 分片与 SNI 伪造） |
| **客户端扩展出站（按需编译）** | **`sing-box-extended`（Kconfig 可选）** | **Mieru**（`BUILD_MIERU`，TCP/UDP 多路抗封锁）、**SSH**（`BUILD_SSH`，免服务端 SSH 隧道）、**Sudoku**（`BUILD_SUDOKU`，ASCII 熵伪装 + HTTP Mask）、**AdGuard TrustTunnel**（`BUILD_TRUSTTUNNEL`，HTTP/2 & HTTP/3 伪装）；前端与订阅引擎根据核心编译标签自动感知显隐 |
| **客户端独立核心（可选外置）** | **NaiveProxy / Hysteria 2 官方核** | **NaiveProxy**（原生 Chromium C++ 网络栈抗深度指纹探测，大闪存推荐）、**Hysteria 2 官方客户端**（支持 `pinSHA256` 证书指纹固定 / Realms / Gecko） |
| **服务端多协议入站** | **`sing-box-extended` / Hysteria 2** | **VLESS**（含 REALITY / Decryption / XHTTP / mKCP）、**VMess**、**Trojan**、**Shadowsocks**（含 SS-2022）、**Hysteria 2**、**TUIC v5**、**AnyTLS**、**Naive**、**SOCKS5**、**HTTP**（及可选编译的 **Mieru / Sudoku / TrustTunnel**、ACME / Cloudflare Origin CA 自动签发续期）与多用户独立分流 |

## 六、 编译选项与固件定制指南

### 1. `luci-app-kwall` 编译选项（`LuCI -> 3. Applications -> luci-app-kwall`）

`luci-app-kwall` 默认依赖本仓库提供的 `sing-box-extended`，外围组件可按机型闪存大小按需裁剪：

| 配置项（`CONFIG_PACKAGE_luci-app-kwall_*`） | 功能说明与自动关联依赖 | 默认值 |
| :--- | :--- | :---: |
| `Nftables_Transparent_Proxy` | `fw4 / nftables` 透明代理支持（自动关联 `firewall4`、`nftables`、`kmod-nft-tproxy`、`kmod-nft-socket`、`kmod-nft-nat`、`kmod-nf-reject`、`kmod-nf-reject6`） | `y` |
| `INCLUDE_ChinaDNS_NG` | 集成 `chinadns-ng`（单节点模式与混合防污染 DNS 原子写 `nftset` 支持） | `y` |
| `INCLUDE_Hysteria` | 集成独立 `hysteria` 官方客户端二进制 | `n` |
| `INCLUDE_NaiveProxy` | 集成独立 `naiveproxy` Chromium 网络栈客户端（自动过滤不支持的 CPU 架构） | `n` |

### 2. `sing-box-extended` 核心编译选项（`Network -> Web Servers/Proxies -> sing-box-extended`）

`sing-box-extended` 默认启用 `-s -w -buildid=` 符号剥离与 `kwall_slim` 精简标签，仅开启路由器高频刚需的 **7 项黄金基线**（`BUILD_CLASH_API=y`、`BUILD_GVISOR=y`、`BUILD_MASQUE=y`、`BUILD_QUIC=y`、`BUILD_SDNS=y`、`BUILD_UTLS=y`、`BUILD_WIREGUARD=y`），可直接适配 32MB～128MB 常规闪存机型。

针对 **大闪存设备（x86_64 软路由、ARM64 eMMC / TF 卡或 256MB+ 大分区机型）**，可在 `.config` 中追加以下配置解锁全协议扩展：

```ini
# 大闪存满血协议扩展（SquashFS 固件压缩后合计仅增加约 1.2MB）
CONFIG_SING_BOX_EXTENDED_BUILD_SUDOKU=y
CONFIG_SING_BOX_EXTENDED_BUILD_TRUSTTUNNEL=y
CONFIG_SING_BOX_EXTENDED_BUILD_SSH=y
CONFIG_SING_BOX_EXTENDED_BUILD_MIERU=y
# 软路由兼做公网/DDNS 回家服务端（自动签发续期 TLS 证书）时开启：
CONFIG_SING_BOX_EXTENDED_BUILD_ACME=y
# x86_64 / arm64 大闪存补齐原生 Chromium 栈 NaiveProxy 客户端出站：
CONFIG_PACKAGE_luci-app-kwall_INCLUDE_NaiveProxy=y
```

> **编译避坑提示**：
>
> 1. **切勿开启 `CONFIG_SING_BOX_EXTENDED_BUILD_GRPC=y`**：关闭时核心默认采用内置高性能零反射 `grpc-lite`（兼容 99.9% Xray/V2Ray gRPC 节点）；开启后反而退化至高内存占用的官方 `google.golang.org/grpc` 库。
> 2. **切勿关闭 `CONFIG_SING_BOX_EXTENDED_BUILD_GVISOR`**：KWall 的 `mixed` TUN 栈及纯用户态 WireGuard / WARP / MASQUE 隧道均依赖 `gvisor` 用户态网络栈。
> 3. **打入 SquashFS 固件底包时切勿套用 UPX 压缩**：SquashFS 已具备全局 XZ/ZSTD 块压缩，二次 UPX 不仅恶化整体固件压缩率，还会导致每次进程启动额外多占 25～35 MB 物理内存。

### 3. 源码引入与编译命令

**方式一：克隆至 OpenWrt / Kwrt `package/` 目录编译（推荐）**

```sh
# 若编译树尚未包含 chinadns-ng / tcping / naiveproxy 等基础依赖源，可按需引入
git clone --depth=1 https://github.com/Openwrt-Passwall/openwrt-passwall-packages.git package/kwall-packages

# 克隆本仓库（包含 luci-app-kwall 与精简定制版 sing-box-extended）
git clone --depth=1 https://github.com/kiddin9/openwrt-kwall.git package/openwrt-kwall

make menuconfig
make package/sing-box-extended/compile V=s
make package/luci-app-kwall/compile V=s
```

**方式二：通过 `feeds.conf.default` 引入**

```sh
echo "src-git kwall_packages https://github.com/Openwrt-Passwall/openwrt-passwall-packages.git;main" >> feeds.conf.default
echo "src-git kwall https://github.com/kiddin9/openwrt-kwall.git;main" >> feeds.conf.default

./scripts/feeds update -a
./scripts/feeds install -a -f -p kwall_packages
./scripts/feeds install -a -f -p kwall
```

## 七、 快速上手与闭环排障

1. **一键导入与智能接入**：打开 **总览与基本设置**，在自动展开的 **万能导入** 框内粘贴机场订阅地址、分享链接或拖拽 Clash YAML / Sing-Box JSON / Xray JSON 文件，点击 **导入并启用**——系统将在亚秒级优先接入最快香港低延迟节点并后台完成 HTTP 204 真实校准；需要按应用精细分流时，可在 **分流与设备 -> 分流规则** 启用单核 **简洁分流**。
2. **全屋设备直通、静态绑定与游戏 NAT1**：进入 **分流与设备 -> 设备访问控制**，可为 NAS / 下载机开启黑名单内核直通、为游戏主机开启高端口直通或配合 TUN/TProxy Full-Cone 获取 NAT1；若局域网设备按动态 IP 配置了规则，点击列表中的 **绑定 MAC** 即可一键写入静态 DHCP 租约防止 IP 漂移。
3. **外置 DNS 与 Adblock 零劫持协同**：在 **系统与高级 -> DNS 高级** 开启 **外置 DNS 协同模式**，将 KWall 暴露的纯净分流 DNS（默认 `127.0.0.1:1253`）设为 AdGuardHome 或 MosDNS 的唯一上游，即可同时保留客户端真实 IP 统计与无污染分流；同机安装 `openwrt-adblock` 时自动通过文件锁协同刷新，无需额外配置。
4. **分流矩阵自检、实时钉选与脱敏备份**：在 **分流与设备** 顶部可通过 **「试一试」** `<3ms` 静态推演任意域名/IP 命中路径，或点击 **分流矩阵自检** 对国内外、流媒体及 AI 代表站点执行真实流量探测与一致性比对；在 **连接与诊断 -> 实时连接** 中用 `-排除词` 筛选目标连接并一键钉选直连/代理；提交 Issue 或分享配置时，可在 **系统与高级 -> 系统与维护** 勾选 **导出脱敏备份**（自动抹除密钥、UUID 与订阅 Token），还原配置前亦可直观预览节点与规则增删 Diff。

## 八、 开源许可与版权声明

本项目基于 [GNU General Public License v3.0 (GPL-3.0)](luci-app-kwall/LICENSE) 开源发布：

* Original work Copyright (C) 2018-2020 L-WRT Team
* Original work Copyright (C) 2021-2025 xiaorouji
* Original work Copyright (C) 2026 Openwrt-Passwall Organization
* Sing-box-extended upstream Copyright (C) SagerNet / shtorm-7
* Modified & independent derivative work Copyright (C) 2026 kiddin9 ([openwrt.ai](https://openwrt.ai/))