# TPLink Guard — Home Assistant 自定义集成

周期性登录 TP-Link 路由器，读取在线终端表并与本地名单比对，把"谁在家、谁在线、有没有陌生设备"集中成一组聚合实体，供 HA 自动化与 Node-RED 直接消费。

- **陌生终端**：不在白名单中的终端一律视为陌生，可推送通知
- **客人来访**：白名单内单独标记客人手机，统计在家 / 外出人数与昵称
- **分组在线**：网关、ASR 语音、服务器、路由器、AP、自定义设备等分组各自统计在线数
- **数据全部通过实体属性暴露**：自动化 / Node-RED 直接读取，无需在脚本里硬编码设备信息

> 本项目为社区作品，与 TP-Link 官方无关。仅在本机轮询路由器，不向任何外部服务发送数据。

## 目录

- [功能特性](#功能特性)
- [工作原理](#工作原理)
- [前置要求](#前置要求)
- [安装](#安装)
- [配置](#配置)
- [名单文件](#名单文件)
- [实体与属性](#实体与属性)
- [自动化与 Node-RED](#自动化与-node-red)
- [服务](#服务)
- [目录结构](#目录结构)
- [常见问题](#常见问题)
- [免责声明](#免责声明)

## 功能特性

- 使用路由器原生 SLP JSON 接口（`stok` 登录 + `/ds` 数据接口），账号 / 密码 / 管理端口均可配置，无须官方集成或云平台
- 刷新周期可配置（默认 60 秒，范围 5～86400 秒）
- 读取 `host_management/host_info` 在线终端表；另读取 `dhcpd/dhcp_static` 统计静态分配数；读取设备型号与固件版本
- **本地登录礼让**：当你在路由器 Web 管理界面登录、挤掉集成的会话时，集成自动礼让 5 分钟（期间只读缓存 + 继续 IP 探测），期满自动重登，避免互相踢线
- **MAC / IP 双兜底判定**：路由器常把在线设备误标为 `state=offline`（有线网关、双 MAC 设备尤甚）。名单中填了 IP 的条目会额外做 LAN 探测，MAC 命中或 IP 探测通任一成立即在线
- **离线判定模式**（`device.txt` 第 5 列）：`both` 默认、`mac` 仅 MAC（省探测）、`ip` 仅探测（离线判定最快，不受路由器滞留窗口影响）
- 名单文件按修改时间自动重载，也支持服务手动重载；增删终端只改 TXT 一行，无需重启 HA
- 全网数据收敛为**一组聚合实体**，不逐台创建传感器（仅 `device.txt` 中的终端生成 `device_tracker`）
- 自带本地 LOGO（`custom_components/tplink_guard/brand/`）

## 工作原理

```
   ┌────────────┐   登录(stok)/ds     ┌──────────────┐
   │  TP-Link   │ ──────────────────→ │  集成协调器   │
   │  路由器    │ ←────────────────── │ Coordinator  │
   └────────────┘   host_info/static  └──────┬───────┘
                                             │ 并发探测(ICMP→TCP)
   ┌────────────┐                            ↓
   │  名单 TXT  │ ──→ 白名单 / 客人 / 设备 / 分组 / AP 比对
   └────────────┘                            │
                                             ↓
                                  聚合实体 + 结构化属性
                                             │
                                    HA 自动化 / Node-RED
```

1. 每个刷新周期登录路由器拉取 `host_info`、静态分配表与设备信息；
2. 与各名单 TXT 比对，得到在线 / 离线 / 陌生 / 客人等结果；
3. 对名单中填了 IP 的条目并发探测（先 ICMP，失败回退 TCP 80/443/22，单条超时 2 秒）；
4. 结果写入聚合实体的 state 与属性；名单文件变化自动重载。

## 前置要求

- 一台可通过 Web 管理接口登录的 TP-Link 路由器。管理端口可配置（默认 `80`；部分机型使用其它端口，例如部分企业级型号使用 `1101`，请以实际设备为准）
- Home Assistant（支持自定义集成与配置向导，建议较新版本）
- 密码编码算法来自路由器前端脚本的逆向实现，可能因固件版本不同而失效（见[免责声明](#免责声明)）

## 安装

1. 把 `custom_components/tplink_guard/` 整个目录复制到 HA 配置目录下的 `custom_components/`。
2. 把 `examples/` 下的示例复制为 `custom_components/tplink_guard/lists/` 下的实际名单文件（文件名去掉 `.example`）：

   | 示例文件 | 实际文件 | 用途 | 是否必需 |
   |---|---|---|---|
   | `whitelist.example.txt` | `whitelist.txt` | 白名单 | 必需 |
   | `guestphone.example.txt` | `guestphone.txt` | 客人手机名单 | 可选 |
   | `device.example.txt` | `device.txt` | 设备终端名单（生成 tracker） | 可选 |
   | `network.example.txt` | `network.txt` | 网络基础设施合并名单（AP / ASR / 网关 / 服务器 / 路由） | 可选 |

   按你自己的终端填写；不需要的分组可留空文件（或空分区），对应实体仍会创建但计数为 0。
   `network.txt` 是 v1.6.18 起的合并格式：一个文件用 `[ap] / [asr] / [gateway] / [server] / [router]` 分区代替原来的五个单独 TXT（`ap.txt`、`asr.txt`、`gateway.txt`、`server.txt`、`router.txt`）。**`network.txt` 存在时优先生效**，五个旧文件会被忽略；旧文件也可以继续使用（向后兼容），但请不要同时维护两份。
3. 重启 Home Assistant。
4. 在 HA 中进入「设置 → 设备与服务 → 添加集成」，搜索 `TPLink Guard`，按提示填写主机、端口、用户名、密码及刷新周期等。
5. 完成后可在集成的「配置 / 选项」里随时修改刷新周期与名单路径，保存后自动重载。

> **隐私**：密码只保存在 HA 的 `.storage/core.config_entries` 中，不会写入本项目的日志或文件。
>
> **升级**：名单存放在集成目录内的 `lists/` 子目录。更新集成时请只覆盖代码文件，**不要删除 `lists/`**。旧版本把名单放在 `/config` 根目录的路径会被自动重定向到 `lists/`，无需手动修改。

## 配置

| 配置项 | 默认值 | 说明 |
|---|---|---|
| 主机地址 | `192.168.1.1` | 路由器管理地址 |
| 管理端口 | `80` | 部分机型非标准端口，按实际填写 |
| 用户名 / 密码 | `admin` / — | 路由器 Web 管理账号 |
| 刷新周期 | `60` 秒 | 范围 5～86400；越小越实时，但 API 调用越频繁 |
| 白名单路径 | `lists/whitelist.txt` | 必需 |
| 客人手机名单路径 | `lists/guestphone.txt` | — |
| 设备终端名单路径 | `lists/device.txt` | — |
| 网络基础设施合并名单路径 | `lists/network.txt` | v1.6.18 起为一个文件（分区 `[ap]/[asr]/[gateway]/[server]/[router]`），存在时优先生效；旧的五个单独路径字段已从配置界面移除 |
| 匹配方式 | `both` | `mac` / `ip` / `both`，用于白名单身份识别 |

## 名单文件

所有名单都是**无引号、逗号分隔的纯文本**，统一规则：

- 以 `#` 开头的整行是注释；行尾 `#` 后的内容也是注释（**因此名称字段里不要出现 `#`**）
- 空行自动跳过
- 文件保存后下一个刷新周期（默认 60 秒）内自动重载，无需重启 HA
- MAC 统一写成 `AA-BB-CC-DD-EE-FF` 形式（大小写、`:` 或 `-` 分隔均可识别）

### 白名单 `whitelist.txt`

格式：`MAC, IP, 名称`。IP 可选（动态 / 无 IP 留空写成 `MAC,,名称`），第 3 列及之后为名称。不在白名单中的终端视为陌生。

```
# 这是注释
AA-BB-CC-DD-EE-01, 192.168.1.10, 台式机
AA-BB-CC-DD-EE-02,, 只写名称也可以
```

### 客人手机名单 `guestphone.txt`

格式：`MAC, IP, 姓名, 昵称`。**只有同时存在于白名单中的 MAC 才算客人手机终端**，否则不生效。姓名 / 昵称用于来访统计的在家 / 外出列表显示。

```
AA-BB-CC-DD-EE-01, 192.168.1.140, 张三, 三哥
AA-BB-CC-DD-EE-02, 192.168.1.141, 李四, 小李
```

### 设备终端名单 `device.txt`

格式：`MAC, IP, 显示名, 实体名[, 离线判定模式]`。名单中每台终端生成一个 `device_tracker.tplink_guard_<实体名>` 实体（在线 `home` / 离线 `not_home`）。

| 列 | 含义 |
|---|---|
| 1 MAC | 终端 MAC，用于比对路由器在线表 |
| 2 IP | 可选 LAN 探测地址；填写后 MAC 不在线但 IP 可达时仍判在线 |
| 3 显示名 | 前端显示名称（可中文） |
| 4 实体名 | 生成实体 ID，如 `desktop_pc` → `device_tracker.tplink_guard_desktop_pc`；省略时按路由器主机名生成 |
| 5 模式（可选） | `both`（默认）/ `mac` / `ip`，见下表 |

**离线判定模式（第 5 列）**：

| 模式 | 判定方式 | 适用场景 |
|---|---|---|
| 留空 / `both` | MAC 命中**或** IP 探测通即在线，两者都失败才离线（默认，行为同旧版） | 一般设备 |
| `mac` | 只看路由器 MAC 表，**完全不做探测**（省探测开销） | 无 IP 或不想被 ping 的设备 |
| `ip` | 只看 IP 探测，探测失败下一轮（≤刷新周期）即离线，**不受路由器滞留窗口影响** | 固定 IP 的常开设备，如 NAS、网关 |

> `ip` 模式但 IP 列为空时会自动退回默认模式；未知模式值按默认处理。

```
AA-BB-CC-DD-EE-01, 192.168.1.10, 台式机, desktop_pc
AA-BB-CC-DD-EE-02,, 设备A, dev_a, mac
AA-BB-CC-DD-EE-03, 192.168.1.30, 网络存储, nas, ip
```

### 网络基础设施合并名单 `network.txt`

v1.6.18 起推荐使用合并名单：一个文件分五个区，分区标记为 `[ap]`、`[asr]`、`[gateway]`、`[server]`、`[router]`，各区保留自己原有的行格式与 `#` 注释。**该文件存在时优先生效**，原来的 `ap.txt` / `asr.txt` / `gateway.txt` / `server.txt` / `router.txt` 会被忽略；删掉 `[xxx]` 分区即清空该分组，分区名写错会在日志中告警。

```
[ap]
AA-BB-CC-DD-EE-01, 192.168.1.11, Living Room AP, living_ap
AA-BB-CC-DD-EE-02, 192.168.1.12, Bedroom AP, bedroom_ap

[asr]
AA-BB-CC-DD-EE-11, 192.168.1.91, 客厅音箱, keting_speaker
AA-BB-CC-DD-EE-12,, 卧室音箱, woshi_speaker

[gateway]
AA-BB-CC-DD-EE-21, 192.168.1.4, 客厅网关, living_gateway
AA-BB-CC-DD-EE-22,, 多模网关, multimode_gateway

[server]
AA-BB-CC-DD-EE-31, 192.168.1.125, HA主机, haos

[router]
, 192.168.1.1, 主路由, main_router       # 无 MAC、只有 IP
AA-BB-CC-DD-EE-41,, 旁路由, backup_router
```

五个分区的行格式统一为 `MAC,IP,中文名,英文名`（`[ap]` 区自 v1.6.19 起也带第 4 列英文名）。分区先后顺序不影响功能，可按喜好排列。

### AP 名单 `ap.txt`（旧版单独文件，仍兼容）

格式：`MAC, IP, 名称`（或与合并名单一致的四列 `MAC, IP, 中文名, 英文名`，第 4 列可选）。AP 由路由器 AC 管理，**不会出现在 `host_info` 终端表里**，因此集成直接对第 2 列 IP 做探测（ICMP → TCP）；IP 为空（`MAC,,名称`）的行跳过。第 3 列名称用于列表属性显示。

```
AA-BB-CC-DD-EE-01, 192.168.1.11, Living Room AP
AA-BB-CC-DD-EE-02, 192.168.1.12, Bedroom AP
```

> AP 探测与路由器 Web 会话无关：集成处于登录礼让期间，AP 状态仍正常刷新。

### 分组在线名单 `gateway.txt` / `asr.txt` / `server.txt` / `router.txt`（旧版单独文件，仍兼容）

四份名单共用格式 `MAC, IP, 中文名, 英文名`，IP 动态或为空时用 `,,` 跳过（如 `MAC,,中文名,英文名`）：

```
# gateway.txt
AA-BB-CC-DD-EE-01, 192.168.1.4, 客厅网关, living_gateway
AA-BB-CC-DD-EE-02,, 多模网关, multimode_gateway
# router.txt
, 192.168.1.1, 主路由, main_router       # 无 MAC、只有 IP
AA-BB-CC-DD-EE-03,, 旁路由, backup_router
```

判定规则：

- **MAC**（12 位十六进制）：比对路由器在线终端表，设备换 IP 也能识别
- **IP**（IPv4）：直接 LAN 探测。IP 列非空时为补充判定，可修正路由器把在线设备误标 `state=offline` 的情况；MAC 命中或 IP 探测通任一成立即在线
- 第一列本身是 IPv4 的行（如主路由 / 交换机，它们不在自己的终端表里）直接探测该 IP
- 名单只接受 MAC 或 IP，不读取 HA 实体状态；增删一行即可，无需改代码或重启

## 实体与属性

实体名称与 ID 全部使用英文，术语统一为 `terminal` / `guest phone` / `device`。每组只保留一个 `*_online_count` 主实体，计数与列表作为属性挂载。

| 实体 ID | 名称 | 状态 | 主要属性 |
|---|---|---|---|
| `sensor.tplink_guard_all_online_count` | All Online Count | 在线终端总数（个） | `whitelist_all_count / whitelist_online_count / whitelist_offline_count / whitelist_all_list / whitelist_online_list / whitelist_offline_list`；`static_ip_count / static_ip_enabled / static_ip_limit`；`unknown_online_count / unknown_online_list / unknown_online_detail` |
| `sensor.tplink_guard_guest_visit_count` | Guest Visit Count | 在家客人数（人） | `guest_all_count / guest_all_list / guest_home_count / guest_home_list / guest_nick_list / guest_out_count / guest_out_list / guest_detail / update_time` |
| `sensor.tplink_guard_device_online_count` | Device Online Count | 设备在线数（个） | `device_all_count / device_online_count / device_offline_count / device_all_list / device_online_list / device_offline_list / update_time` |
| `sensor.tplink_guard_ap_online_count` | AP Online Count | 在线 AP 数（个） | `ap_all_count / ap_online_count / ap_offline_count / ap_all_list / ap_online_list / ap_offline_list / update_time` |
| `sensor.tplink_guard_gateway_online_count` | Gateway Online Count | 网关在线数（台） | `gateway_all_count / gateway_online_count / gateway_offline_count / gateway_all_list / gateway_online_list / gateway_offline_list / update_time` |
| `sensor.tplink_guard_asr_online_count` | ASR Online Count | ASR 在线数（个） | `asr_*` 同上 7 项 |
| `sensor.tplink_guard_server_online_count` | Server Online Count | 服务器在线数（台） | `server_*` 同上 7 项 |
| `sensor.tplink_guard_router_online_count` | Router Online Count | 基础设施在线数（台） | `router_*` 同上 7 项 |
| `sensor.tplink_guard_firmware_model` | Firmware Model | 路由型号 | `hardware_version / firmware_version / router_mac` |
| `device_tracker.tplink_guard_<实体名>` | 由 `device.txt` 生成 | `home` / `not_home` | `mac / ip / hostname / source / mode / last_update` |

**陌生终端明细** `unknown_online_detail` 是结构化数组，每项含：

```
mac / ip / hostname / ssid / ap_name / connect_date / connect_time / rssi / freq_name / type
```

其中 `hostname` 是设备上报名（可判断设备类型），`ap_name` 是连接的 AP（可推断位置），`connect_date + connect_time` 是本次连接时间——这些字段适合放进通知文案。

**tracker 的 `source` / `mode`**：

- `source`：本次判定依据，`mac` / `ip` / `mac+ip` / 空（离线）
- `mode`：该条目的离线判定模式，`both`（默认）/ `mac` / `ip`

> 列表类属性（如 `*_list`）以 `｜` 分隔，无内容时显示「无」；`unknown_online_list` 为逗号分隔的 IP 串，无陌生终端时为 `none`。

> **实体 ID 说明**：HA 2026.11 起新安装的实体 ID 由实体名转写派生（`_attr_suggested_object_id` 被忽略），因此所有实体统一使用英文名称与 `tplink_guard_` 前缀。已注册实体 ID 不会随版本自动改变；需要自定义 ID（如 `device_tracker.desktop_pc`）可在「设置 → 设备与服务 → 实体」里改名，集成不会覆盖手动改名。

## 自动化与 Node-RED

- **客人来访**：读 `sensor.tplink_guard_guest_visit_count`。state 为在家人数，`guest_home_list / guest_out_list` 为在家 / 外出姓名列表，`guest_nick_list` 为在家昵称，`guest_detail` 为来访文字说明。
- **陌生终端**：读 `sensor.tplink_guard_all_online_count` 的属性。`unknown_online_count` 为陌生在线数，`unknown_online_list` 为 IP 串，`unknown_online_detail` 为结构化明细（含设备名、位置、上线时间）。
- **触发建议**：用 template 监听 `unknown_online_list` 的变化，而不是 `numeric_state above: 0`——后者在陌生终端从 1 台变 2 台时不会再次触发。若用属性变化触发，建议加"仅出现新 IP 才放行 + 定时节流"的逻辑，避免每轮刷新刷屏。

`examples/automations.yaml` 提供了陌生终端告警、离线清除、客人上线提醒的 HA 自动化示例。

`node-red/` 目录本地保存了可直接导入的 Node-RED 通知流（监听 `all_online_count` 的属性变化，推送到企业微信 / HA Companion App）。这些流含个人网络与账号信息，**已通过 `.gitignore` 排除，不在仓库中**，如需请参考上文思路自行编写。

## 服务

| 服务 | 说明 |
|---|---|
| `tplink_guard.reload_whitelist` | 立即从配置路径重新读取全部名单（白名单、客人、设备、分组、AP）并刷新实体状态。名单变化通常会自动重载，此服务用于手动强制刷新。 |

## 目录结构

```
custom_components/tplink_guard/   # HA 自定义集成源码
  brand/                          # 本地 LOGO
  lists/                          # 实际名单（含个人信息，被 .gitignore 排除，不进仓库）
  __init__.py  api.py  const.py   # 入口 / 路由器 API / 常量
  coordinator.py                  # 数据协调、探测与判定
  sensor.py  device_tracker.py    # 聚合实体 / 设备 tracker
  binary_sensor.py  config_flow.py  whitelist.py  ap.py
  manifest.json  strings.json  services.yaml  translations/
examples/                         # 脱敏示例名单与自动化示例
  *.example.txt  automations.yaml
LICENSE                           # MIT
```

真实名单文件（`custom_components/tplink_guard/lists/` 下各 `.txt`）含个人网络信息，已通过 `.gitignore` 排除。

## 常见问题

- **某台设备一直显示离线 / 离家？** 该设备可能被路由器误标为 `state=offline`。在对应名单第 2 列填上它的**静态 / 固定 IP**作为探测兜底；若该 IP 是 DHCP 动态分配的则会漂移，建议先在路由器做静态绑定，或把 IP 留空退回纯 MAC。
- **为什么离线判定慢？** 总延迟 = 路由器内部滞留窗口（无线约 1～2 分钟、有线/ARP 老化几分钟，不可配置）+ 集成刷新周期。想要固定 IP 常开设备秒级离线，把它在 `device.txt` 标 `ip` 模式，或缩短刷新周期。
- **不想对某设备做 ping（如电池 IoT）？** 把它的 IP 列留空，或在 `device.txt` 用 `mac` 模式。
- **登录路由器 Web 页面时集成会不会把人踢下线？** 不会。检测到会话被挤占会礼让 5 分钟，期间只读缓存 + 继续 IP 探测。
- **注释怎么写？** 行首或行尾加 `#` 即失效该条；名称里不要含 `#`。
- **HA 重启后陌生终端没通知？** 若使用 Node-RED 属性变化触发，注意勾掉"忽略前状态为 null/unknown"，并在流里做冷启动补报与节流。

## 免责声明

本项目的路由器登录密码编码算法来自设备前端脚本，属于逆向实现，可能因固件版本不同而失效。使用风险自负。本项目与 TP-Link 官方无任何关联。
