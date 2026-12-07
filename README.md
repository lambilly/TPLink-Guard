# TPLink Guard

一个 Home Assistant 自定义集成：周期性登录你的 TP-Link 路由器，读取在线终端表，与本地名单比对，把"谁在家、谁在线、有没有陌生设备"整理成一组聚合实体，供自动化与 Node-RED 直接消费。

- **陌生终端告警**：不在白名单里的终端一律视为陌生，附带设备名 / 位置 / 上线时间，可直接推送通知
- **客人来访统计**：白名单内单独标记客人手机，统计在家 / 外出人数与昵称
- **分组在线监控**：AP、ASR 语音终端、网关、路由、服务器等分组各自统计在线数
- **数据全部走实体属性**：自动化 / Node-RED 读取属性即可，无需在脚本里硬编码任何设备信息

> 本项目为社区作品，与 TP-Link 官方无关。仅在本机轮询路由器，不向任何外部服务发送数据。

---

## 目录

- [它解决什么问题](#它解决什么问题)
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

---

## 它解决什么问题

家用路由器能看到"哪些设备连着"，但这些信息散落在管理页面里，HA 用起来并不顺手。TPLink Guard 把它们变成一组可直接读取的实体：

| 你关心的事 | 对应的实体 / 属性 |
|---|---|
| 现在有几台设备在线 | `all_online_count` 的状态值 |
| 有没有陌生设备接入 | `all_online_count` 的 `unknown_online_count` / `unknown_online_detail` |
| 客人到了没、是谁 | `guest_visit_count` 的状态值与 `guest_home_list` / `guest_nick_list` |
| 网关 / NAS / AP 掉线了没 | 各分组的 `*_online_count`，或 `device.txt` 生成的 tracker |
| 我的静态 IP 分配用了多少 | `all_online_count` 的 `static_ip_count` / `static_ip_limit` |

核心特性：

- 使用路由器原生 Web 接口（`stok` 登录 + `/ds` 数据接口），账号、密码、管理端口均可配置，**不需要官方集成或云平台**
- 刷新周期可配置（默认 60 秒，范围 5～86400 秒）
- **MAC / IP 双兜底判定**：路由器常把在线设备误标为 `state=offline`（有线网关、双网卡设备尤甚）。名单里填了 IP 的条目会额外做 LAN 探测，MAC 命中或 IP 探测通，任一成立即判在线
- **离线判定模式**（`device.txt` 第 5 列）：`both` 默认、`mac` 仅比对不探测、`ip` 仅探测（离线判定最快，不受路由器滞留窗口影响）
- **本地登录礼让**：当你在路由器 Web 页面登录、挤掉集成的会话时，集成自动礼让 5 分钟（期间只读缓存 + 继续 IP 探测），期满自动重登，避免互相踢线
- 名单文件按修改时间自动重载，增删终端只改 TXT 一行，无需重启 HA
- 全网数据收敛为**一组聚合实体**，不逐台创建传感器（只有 `device.txt` 里的终端生成 `device_tracker`）
- 自带本地 LOGO（`custom_components/tplink_guard/brand/`）

---

## 工作原理

```
   ┌────────────┐   stok 登录 / /ds   ┌──────────────┐
   │  TP-Link   │ ──────────────────→ │  集成协调器   │
   │  路由器    │ ←────────────────── │ Coordinator  │
   └────────────┘  host_info / static └──────┬───────┘
                                             │ 并发 LAN 探测 (ICMP → TCP)
   ┌────────────┐                            ↓
   │  名单 TXT  │ ─→ 白名单 / 客人 / 设备 / 网络设备比对
   └────────────┘                            │
                                             ↓
                                  聚合实体 + 结构化属性
                                             │
                                    HA 自动化 / Node-RED
```

每个刷新周期：

1. 登录路由器，拉取 `host_management/host_info` 在线终端表、`dhcpd/dhcp_static` 静态分配表，以及设备型号与固件版本；
2. 与各名单 TXT 比对，得出在线 / 离线 / 陌生 / 客人等结果；
3. 对填了 IP 的条目并发探测（先 ICMP，失败回退 TCP 80/443/22，单条超时 2 秒）；
4. 结果写入聚合实体的状态与属性；名单文件变化后下一个周期自动重载。

> AP 由路由器 AC 管理，不会出现在 `host_info` 里，因此网络设备名单里的 AP 行（以及主路由、交换机这类"不在自己终端表里"的设备）全靠 IP 探测判断在线。这部分与 Web 会话无关，登录礼让期间照常刷新。

---

## 前置要求

- 一台可通过 Web 管理接口登录的 TP-Link 路由器。管理端口可配置（默认 `80`；部分机型使用非标准端口，请以实际设备为准）
- Home Assistant（需支持自定义集成与配置向导，建议较新版本；实体 ID 规则按 HA 2026.11 设计）
- 密码编码算法逆向自路由器前端脚本，可能因固件版本不同而失效（见[免责声明](#免责声明)）

> **兼容性说明**：本集成目前仅在 **TL-R498GPM-AC** 路由器上测试通过，其他 TP-Link 型号尚未测试。由于不同固件的 Web 接口和密码编码算法可能存在差异，在其他型号上不一定能正常工作，欢迎反馈测试结果。

---

## 安装

1. 把 `custom_components/tplink_guard/` 整个目录复制到 HA 配置目录下的 `custom_components/`。

2. 把 `examples/` 下的示例复制为集成目录内 `lists/` 下的实际名单文件（文件名去掉 `.example`）：

   | 示例文件 | 实际文件 | 用途 | 是否必需 |
   |---|---|---|---|
   | `whitelist.example.txt` | `whitelist.txt` | 白名单 | 必需 |
   | `guestphone.example.txt` | `guestphone.txt` | 客人手机名单 | 可选 |
   | `device.example.txt` | `device.txt` | 设备终端名单：其中每一台设备都会生成一个 `device_tracker` 实体 | 可选 |
   | `phone.example.txt` | `phone.txt` | 手机名单：生成 `sensor.tplink_guard_phone_online_count`（统计自己家人的手机在线数） | 可选 |
   | `network.example.txt` | `network.txt` | 网络设备名单（AP / ASR / 网关 / 路由 / 服务器） | 可选 |

   按自己的终端填写即可；不需要的分组留空文件或空分区，对应实体仍会创建但计数为 0。

3. 重启 Home Assistant。

4. 进入「设置 → 设备与服务 → 添加集成」，搜索 `TPLink Guard`，按提示填写主机、端口、用户名、密码及刷新周期等。

5. 完成后可在集成的「配置 / 选项」里随时修改刷新周期与名单路径，保存后自动重载。

> **隐私**：密码只保存在 HA 的 `.storage/core.config_entries`，不会写入本项目日志或文件。
>
> **升级**：名单存放在集成目录内的 `lists/` 子目录。更新集成时只覆盖代码文件，**不要删除 `lists/`**。旧版本把名单放在 `/config` 根目录的路径会被自动重定向到 `lists/`。

---

## 配置

| 配置项 | 默认值 | 说明 |
|---|---|---|
| 主机地址 | `192.168.1.1` | 路由器管理地址 |
| 管理端口 | `80` | 非标准端口按实际填写 |
| 用户名 / 密码 | `admin` / — | 路由器 Web 管理账号 |
| 刷新周期 | `60` 秒 | 范围 5～86400；越小越实时，API 调用越频繁 |
| 白名单路径 | `lists/whitelist.txt` | 必需 |
| 客人手机名单路径 | `lists/guestphone.txt` | — |
| 设备终端名单路径 | `lists/device.txt` | — |
| 手机名单路径 | `lists/phone.txt` | 生成 `sensor.tplink_guard_phone_online_count`，见下文 |
| 网络设备名单路径 | `lists/network.txt` | 一个文件、五个分区，见下文 |
| 匹配方式 | `both` | `mac` / `ip` / `both`，用于白名单身份识别 |

---

## 名单文件

所有名单都是**无引号、逗号分隔的纯文本**，统一规则：

- 行首 `#` 开头是整行注释；行尾 `#` 之后也是注释（**因此名称字段里不要出现 `#`**）
- 空行自动跳过
- 文件保存后下一个刷新周期（默认 60 秒）内自动重载，无需重启 HA
- MAC 写成 `AA-BB-CC-DD-EE-FF` 形式；大小写、`:` 或 `-` 分隔都能识别

### 白名单 `whitelist.txt`

格式：`MAC, IP, 名称`。IP 可选（动态 / 无 IP 留空写成 `MAC,,名称`），第 3 列及之后为名称。不在白名单中的终端视为陌生。

```
# 这是注释
AA-BB-CC-DD-EE-01, 192.168.1.10, 台式机
AA-BB-CC-DD-EE-02,, 只写名称也可以
```

### 客人手机名单 `guestphone.txt`

格式：`MAC, IP, 姓名, 昵称`。**只有同时存在于白名单中的 MAC 才算客人手机**，否则不生效。姓名 / 昵称用于来访统计的在家 / 外出列表显示。

```
AA-BB-CC-DD-EE-01, 192.168.1.140, 张三, 三哥
AA-BB-CC-DD-EE-02, 192.168.1.141, 李四, 小李
```

### 手机名单 `phone.txt`

格式：`MAC, IP, 使用者, 手机型号, 判定模式`，用于生成 `sensor.tplink_guard_phone_online_count`（统计自己家人的手机在线数）。**与客人手机名单 `guestphone.txt` 是两回事**：这份名单统计"自家人手机在不在线"，不参与来访判定；客人名单统计"客人来访"。

- **第 5 列判定模式**（可选，与 `device.txt` 一致）：
  - `ip` —— 只用 IP 探测判在线/离线（ping 通=在用，不通=没在用）。适合固定 IP、按"手机在不在用"判断的场景；探测由集成内置并发执行，跟随本集成刷新周期，不依赖 HA 的 ping 集成
  - `mac` —— 只看 MAC 是否命中路由器在线终端表
  - `both` / 留空 —— MAC 或 IP 任一通即在线（默认）
- 若实体用途是"判断人在不在家"，建议用 `both`（避免手机休眠锁屏时被误判离线）；若只判断"手机在不在用"且有固定 IP，用 `ip` 最直接
- `ip` 模式必须填 IP 列；IP 列留空时自动退回 `both`。DHCP 动态 IP 的手机请把 IP 列留空、用 `mac`/`both`，避免探测到已漂移的旧地址
- 第 3 列「使用者」仅作留档；第 4 列「型号」用于 `phone_all_list` / `phone_online_list` / `phone_offline_list` 与 `phone_detail` 显示（如 `Nova13 | Nova12`）
- 旧的 3 列格式 `MAC, IP, 名称` 仍兼容，型号回退为名称、模式按 `both`

```
70-A7-03-95-88-62, 192.168.1.61, ding, Honor, ip
30-A9-98-7D-5E-AE, 192.168.1.62, lam, Nova13, ip
DC-D4-44-72-54-A5, 192.168.1.63, susu, Nova12, ip
```

> **升级说明**：本实体替代了旧 Node-RED 里的 `sensor.phone_online_count` 模板传感器，8 个属性名（`phone_all_count` / `phone_online_count` / `phone_offline_count` / `phone_all_list` / `phone_online_list` / `phone_offline_list` / `phone_detail` / `update_time`）保持一致，单位「部」。实体 ID 统一为 `sensor.tplink_guard_phone_online_count`（与其他实体相同的 `tplink_guard_` 前缀），旧的无前缀 ID 会在集成加载时自动迁移。升级时请删除 Node-RED 流里的旧 `sensor.phone_online_count` 模板实体，并把所有引用旧 ID 的自动化 / 显示推送配置改为新 ID，再重启 HA。

### 设备终端名单 `device.txt`

格式：`MAC, IP, 显示名, 实体名[, 离线判定模式]`。名单中每台终端生成一个 `device_tracker.tplink_guard_<实体名>` 实体（在线 `home` / 离线 `not_home`）。

| 列 | 含义 |
|---|---|
| 1 MAC | 终端 MAC，比对路由器在线表 |
| 2 IP | 可选 LAN 探测地址；填写后 MAC 不在线但 IP 可达时仍判在线 |
| 3 显示名 | 前端显示名称（可中文） |
| 4 实体名 | 组成实体 ID，如 `desktop_pc` → `device_tracker.tplink_guard_desktop_pc`；省略时按路由器主机名生成 |
| 5 模式（可选） | `both`（默认）/ `mac` / `ip`，见下表 |

**离线判定模式（第 5 列）**：

| 模式 | 判定方式 | 适用场景 |
|---|---|---|
| 留空 / `both` | MAC 命中**或** IP 探测通即在线，两者都失败才离线（默认） | 一般设备 |
| `mac` | 只看路由器 MAC 表，**完全不做探测** | 无 IP 或不想被 ping 的设备 |
| `ip` | 只看 IP 探测，探测失败下一轮（≤刷新周期）即离线，**不受路由器滞留窗口影响** | 固定 IP 的常开设备，如 NAS、网关 |

> `ip` 模式但 IP 列为空时自动退回默认模式；未知模式值按默认处理。

```
AA-BB-CC-DD-EE-01, 192.168.1.10, 台式机, desktop_pc
AA-BB-CC-DD-EE-02,, 设备A, dev_a, mac
AA-BB-CC-DD-EE-03, 192.168.1.30, 网络存储, nas, ip
```

### 网络设备名单 `network.txt`

一个文件、五个分区，分区标记为 `[ap]`、`[asr]`、`[gateway]`、`[router]`、`[server]`。**五个分区行格式完全一致**：

```
MAC,IP,中文名,英文名
```

- IP 动态或为空时用 `,,` 留空（如 `MAC,,中文名,英文名`）
- 第 1 列也可直接写 IP（如主路由本身就是网关，不在自己的终端表里）：`,192.168.1.1,主路由,main_router`
- MAC 比对路由器在线终端表；带 IP 的行额外做 LAN 探测
- 删掉某个 `[xxx]` 分区即清空该分组；分区名写错会在日志中告警
- 分区先后顺序不影响功能

```
[ap]
AA-BB-CC-DD-EE-01, 192.168.1.11, 客厅AP, keting_ap
AA-BB-CC-DD-EE-02, 192.168.1.12, 主卧AP, zhuwo_ap

[asr]
AA-BB-CC-DD-EE-11, 192.168.1.91, 客厅音箱, keting_speaker
AA-BB-CC-DD-EE-12,, 卧室音箱, woshi_speaker

[gateway]
AA-BB-CC-DD-EE-21, 192.168.1.4, 客厅网关, living_gateway
AA-BB-CC-DD-EE-22,, 多模网关, multimode_gateway

[router]
, 192.168.1.1, 主路由, main_router
AA-BB-CC-DD-EE-41,, 旁路由, backup_router

[server]
AA-BB-CC-DD-EE-31, 192.168.1.125, HA主机, haos
```

各分区用途：

| 分区 | 用途 | 判定特点 |
|---|---|---|
| `[ap]` | 路由器 AC 管理的 AP | 不在 `host_info` 里，靠 IP 探测 |
| `[asr]` | 语音 / 音箱类终端 | MAC 比对 + IP 探测 |
| `[gateway]` | 网关、蓝牙代理 | MAC 比对 + IP 探测 |
| `[router]` | 主路由、旁路由、交换机等网络设备 | 多为纯 IP 探测 |
| `[server]` | NAS、主机、中控等服务器 | MAC 比对 + IP 探测 |

---

## 实体与属性

实体名称与 ID 全部使用英文，术语统一为 `terminal` / `guest phone` / `device`。每组只保留一个 `*_online_count` 主实体，计数与列表作为属性挂载。

| 实体 ID | 名称 | 状态 | 主要属性 |
|---|---|---|---|
| `sensor.tplink_guard_all_online_count` | All Online Count | 在线终端总数（个） | `whitelist_all_count / whitelist_online_count / whitelist_offline_count / whitelist_all_list / whitelist_online_list / whitelist_offline_list`；`static_ip_count / static_ip_enabled / static_ip_limit`；`unknown_online_count / unknown_online_list / unknown_online_detail`；`update_time` |
| `sensor.tplink_guard_guest_visit_count` | Guest Visit Count | 在家客人数（人） | `guest_all_count / guest_all_list / guest_home_count / guest_home_list / guest_nick_list / guest_out_count / guest_out_list / guest_detail / update_time` |
| `sensor.tplink_guard_device_online_count` | Device Online Count | 设备在线数（个） | `device_all_count / device_online_count / device_offline_count / device_all_list / device_online_list / device_offline_list / update_time` |
| `sensor.tplink_guard_phone_online_count` | Phone Online Count | 手机在线数（部） | `phone_all_count / phone_online_count / phone_offline_count / phone_all_list / phone_online_list / phone_offline_list / phone_detail / update_time` |
| `sensor.tplink_guard_ap_online_count` | AP Online Count | 在线 AP 数（个） | `ap_all_count / ap_online_count / ap_offline_count / ap_all_list / ap_online_list / ap_offline_list / update_time` |
| `sensor.tplink_guard_gateway_online_count` | Gateway Online Count | 网关在线数（台） | `gateway_*`（同上的 7 项） |
| `sensor.tplink_guard_asr_online_count` | ASR Online Count | ASR 在线数（个） | `asr_*`（同上的 7 项） |
| `sensor.tplink_guard_router_online_count` | Router Online Count | 网络设备在线数（台） | `router_*`（同上的 7 项） |
| `sensor.tplink_guard_server_online_count` | Server Online Count | 服务器在线数（台） | `server_*`（同上的 7 项） |
| `sensor.tplink_guard_firmware_model` | Firmware Model | 路由器型号 | `hardware_version / firmware_version / router_mac` |
| `device_tracker.tplink_guard_<实体名>` | 由 `device.txt` 生成 | `home` / `not_home` | `mac / ip / hostname / source / mode / last_update` |

**陌生终端明细** `unknown_online_detail` 是结构化数组，每项含：

```
mac / ip / hostname / ssid / ap_name / connect_date / connect_time / rssi / freq_band / connect_type
```

其中 `mac` 统一为 `AA-BB-CC-DD-EE-FF` 显示格式；`hostname` 是设备上报名（可判断设备类型），`ap_name` 是所连 AP（可推断位置），`connect_date + connect_time` 是本次连接时间，`freq_band` 是频段、`connect_type` 是连接类型——这些字段很适合放进通知文案。

**tracker 的 `source` / `mode`**：

- `source`：本次判定依据，`mac` / `ip` / `mac+ip` / 空（离线）
- `mode`：该条目的离线判定模式，`both`（默认）/ `mac` / `ip`

说明：

- 列表类属性（如 `*_list`）以 `｜` 分隔，无内容显示「无」；`unknown_online_list` 为逗号分隔的 IP 串，无陌生终端时为 `none`
- HA 2026.11 起新安装的实体 ID 由实体名转写派生（`_attr_suggested_object_id` 被忽略），因此实体统一用英文名与 `tplink_guard_` 前缀，包括 `sensor.tplink_guard_phone_online_count`；旧版无前缀的手机实体 ID 会在集成加载时自动迁移。已注册实体 ID 不会随版本自动改变；需要自定义 ID 可在「设置 → 设备与服务 → 实体」里改名，集成不会覆盖手动改名

---

## 自动化与 Node-RED

- **客人来访**：读 `sensor.tplink_guard_guest_visit_count`。状态是在家人数，`guest_home_list / guest_out_list` 为在家 / 外出姓名，`guest_nick_list` 为在家昵称，`guest_detail` 为来访文字说明。
- **自家人手机在线**：读 `sensor.tplink_guard_phone_online_count`（由 `phone.txt` 驱动）。状态是在线手机数，`phone_online_list / phone_offline_list` 为在线 / 离线手机型号（如 `Nova13 | Nova12`），`phone_detail` 为「Nova13 | Nova12手机在线。」。该实体与其他实体一样使用 `tplink_guard_` 前缀。
- **陌生终端**：读 `sensor.tplink_guard_all_online_count` 的属性。`unknown_online_count` 为陌生在线数，`unknown_online_list` 为 IP 串，`unknown_online_detail` 为结构化明细（含设备名、AP、SSID、上线时间）。
- **触发建议**：用 template 监听 `unknown_online_list` 的属性变化，而不是 `numeric_state above: 0`——后者在陌生终端从 1 台变 2 台时不会再次触发。属性变化触发建议再加"仅新 IP 才放行 + 定时节流"，避免每轮刷新刷屏。

`examples/automations.yaml` 提供陌生终端告警、离线清除、客人上线提醒的 HA 自动化示例。

`node-red/` 目录本地保存了可直接导入的通知流（监听 `all_online_count` 的属性变化，推送到企业微信 / HA Companion App）。这些流含个人网络与账号信息，已通过 `.gitignore` 排除，不在仓库中——如需请参考上面的思路自行编写。

---

## 服务

| 服务 | 说明 |
|---|---|
| `tplink_guard.reload_whitelist` | 立即从配置路径重新读取全部名单（白名单、客人手机、设备终端、手机与网络设备名单）并刷新实体状态。名单变化通常会自动重载，此服务用于手动强制刷新。 |

---

## 目录结构

```
custom_components/tplink_guard/    # HA 自定义集成源码
  brand/                           # 本地 LOGO
  lists/                           # 实际名单（含个人信息，不进仓库）
  __init__.py  api.py  const.py    # 入口 / 路由器 API / 常量
  coordinator.py                   # 数据协调、探测与判定
  whitelist.py  ap.py              # 名单解析 / AP 探测与状态生成
  sensor.py  device_tracker.py     # 聚合实体 / 设备 tracker
  binary_sensor.py                 # 二进制传感器框架（当前无实例）
  config_flow.py                   # 配置 / 选项向导
  manifest.json  strings.json  services.yaml  translations/
examples/                          # 脱敏示例名单与自动化示例
  *.example.txt  automations.yaml
LICENSE                            # MIT
```

真实名单文件（`custom_components/tplink_guard/lists/` 下各 `.txt`）含个人网络信息，已通过 `.gitignore` 排除。

---

## 常见问题

- **某台设备一直显示离线 / 离家？** 多半是路由器把它误标为 `state=offline`。在对应名单第 2 列填上它的**静态 / 固定 IP**作探测兜底；若该 IP 是 DHCP 动态分配的会漂移，建议先在路由器做静态绑定，或把 IP 留空退回纯 MAC。
- **为什么离线判定慢？** 总延迟 = 路由器内部滞留窗口（无线约 1～2 分钟、有线 / ARP 老化几分钟，不可配置）+ 集成刷新周期。想让固定 IP 常开设备更快离线，在 `device.txt` 里标 `ip` 模式，或缩短刷新周期。
- **不想对某设备做 ping（如电池 IoT）？** 把它的 IP 列留空，或在 `device.txt` 用 `mac` 模式。
- **登录路由器 Web 页面时集成会不会把人踢下线？** 不会。检测到会话被挤占会礼让 5 分钟，期间只读缓存 + 继续 IP 探测，期满自动重登。
- **注释怎么写？** 行首或行尾加 `#` 即失效该条；名称里不要含 `#`。
- **设备拿过 DHCP 地址，但 HA 里显示不在线？** 路由器的「客户端列表 / DHCP 租约表」会保留曾获取过 IP 的设备（哪怕人已离开），而集成读的是 `host_info` 终端管理表——只有实际产生过流量的终端才会出现。让设备连上 Wi-Fi 实际用一下，约 1 分钟后即可识别。
- **HA 重启后陌生终端没通知？** 若用 Node-RED 属性变化触发，注意取消"忽略前状态为 null / unknown"，并在流里做冷启动补报与节流。

---

## 免责声明

本项目的路由器登录密码编码算法来自设备前端脚本，属于逆向实现，可能因固件版本不同而失效。本集成目前仅在 TL-R498GPM-AC 型号上测试通过，其他 TP-Link 路由器未测试，不保证兼容。使用风险自负。本项目与 TP-Link 官方无任何关联。
