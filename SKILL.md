---
name: haier-h9-washer
description: "Use when 操作海尔 H9 洗干套装(<DEVICE_ID>)：云与 UniHome 本地控制、程序下发。"
version: 1.0.0
metadata:
  hermes:
    tags: [Smart-Home, Haier, 海尔, 洗干套装, H9, Y12BLD12U1, washer, dryer, cloud]
---

# 海尔叠黛和美 H9 洗干套装 (Y12BLD12U1) 云控制

独立技能，不装 HomeAssistant。资产在 `~/.haier/`：`haier.py`(读/写/登录 CLI) + `haier_login.py`(交互式登) + `config/haier_token.json`(token 缓存) + `attr_map_<DEVICE_ID>.json`(全量属性模型 192 字段)。协议 2026-12-16 通道实测闭环(网关层)，真写待通电上线验证。

## When to Use

- 读/写 H9 云属性、判断某个字段能不能写、追踪 `BatchCmdResult`
- 在 HA 里查/改 H9 实体、做定时启动或面板预约
- 设计「到点启动指定程序」的自动化、排查定时不触发 / 结果写不进去
- 判断本地直连、找 IP、抓 localKey 的可行性

**设备特征**：云里是**一台**"洗干套装机"(deviceId=`<DEVICE_ID>`, deviceType=`0500500H`)——叠放式共用一个智控中枢，**不是两台**。属性模型同时含 washer* / dryer* / 共享字段。叠黛和美"洗烘联动"(wdLinkageStatus) 是中枢自动做的，云端不用你管。

⚠ **注册名陷阱**：`deviceinfos[].productNameT` 是 `H9 Y12BLD12U1(干)`（带"干"），但 192 字段模型是**洗+烘合一**的——别被名字里的"干"误导成只有烘干机，`washer*` 字段全在同一模型里。

**跑 CLI 用 Hermes venv python**（自带 aiohttp）：
```
C:/Users/YourUser/AppData/Local/hermes/hermes-agent/venv/Scripts/python.exe C:/Users/YourUser/.haier/haier.py [list|read|set] ...
```
- `list` 列设备(带在线态)；`read <DEVICE_ID> [--json]` 读全量属性实时值；`set <DEVICE_ID> attr=value attr2=v2` 写属性；`login` 重登；`--all` 顺带读全部设备。
- 无有效 token 时先跑 `haier_login.py`(getpass 输密码，不进聊天) 写 token 缓存；之后零登录复用，token 失效自动 refresh、再失效才账号密码重登(密码只存 `~/.haier/config/credentials.json`，不写 token 文件)。

## 认证与协议（来自 wangty163/haier 集成逆向，已抽掉 HA 依赖固化进 haier.py）

**App 来源凭证**(App 客户端，clientId 任意稳定 uuid4 即可，首次生成后落盘 token 文件复用)：
- `appId=MB-UZHSH-0001`，`appKey=5dfca8714eb26e3a776e58a8273c8752`
- 签名 = `sha256( url.path + (query?path?query) + compactJSON body(去\t\r\n空格) + appId + appKey + timestamp毫秒 )`
- POST 一律要带 `Content-Type: application/json`(漏了会 415 Unsupported Media Type)。

**端点**：
| 用途 | 端点 |
|---|---|
| 登录 | POST `zj.haier.net/oauthserver/account/v1/login` body=`{"username","password","phoneType":"iPhone16,2"}`(紧凑JSON) → `data.tokenInfo.{accountToken,refreshToken,expiresIn}` |
| 刷新 | POST `zj.haier.net/api-gw/oauthserver/account/v1/refreshToken` body=`{"refreshToken"}` |
| 用户信息 | GET `account-api.haier.net/v2/haier/userinfo` `Authorization: Bearer <token>`(兼做 token 存活探测) |
| 设备列表 | GET `uws.haier.net/uds/v1/protected/deviceinfos` |
| 读属性 | POST `uws.haier.net/shadow/v1/devdigitalmodels` body=`{"deviceInfoList":[{"deviceId"}]}` → `detailInfo[deviceId]`(JSON串).attributes ——**离线影子也能读全量模型(值域/可写性)，不用等通电** |
| 写通道 | POST `uws.haier.net/gmsWS/wsag/assign` body=`{clientId,token}` → `agAddr`(`http://`换`wss://`)，拼 `wss://<agAddr>/userag?token=<token>&agClientId=<clientId>` |

**App v3 登录接口（从 App logcat 原文抓到，未验证可复用）**：`POST zj.haier.net/api-gw/oauthserver/account/v3/smsVerificationCode`，body=`{"phoneNumber":<加密串>,"scenario":"login"}`，头带 `appId=MB-UZHSH-0000`、`appKey=f50c76fbc8271d361e1f6b5973f54585`、`appVersion=11.4.0`、`clientId`、`uniqueDeviceId`、`timestamp`，`signType=SHA256`。这是 **App 自己的 appId/appKey**，与上面 wangty163 那套 `MB-UZHSH-0001` 是两套凭证；phoneNumber 与 body 都是加密串，抄下来也只能看格式，不能直接重放。

**写指令**：一次性 WS 连接，发 `HeartBeat` 后发 `BatchCmdReq`(topic，content.data[0]={deviceId, cmdArgs:{attr:value,...}})。HA 集成本身是 fire-and-forget，**判写成功不能靠发没发出，要看 `BatchCmdResult`**。

## ⭐ 写成功的判定（本次实测定死，2026-12-16）

`BatchCmdResult.content.data` 是**双重编码** JSON 串：先 `json.loads(data)` 得外层，外层 `detailInfo[i]` 有**两种互斥形态**（别只找 outResultDetail，成功帧里根本没有它）：

**形态 A（成功）**：`detailInfo[i]` 带 `execResultCode`/`execResult`/`execResultInfo`，**没有 outResultDetail**。判成功：`execResult is True 且 execResultCode=="00000"`。成功帧里读不到 `code`/`success` 键（那是形态 B 的）——**拿 `code` 去判成功会打出 `code=None`，不代表失败**。

**形态 B（失败/幂等）**：`detailInfo[i]` 带 `outResultDetail`（又是一个 JSON 串），再 `json.loads` 一次得 `{code,info,success}`。子码：
- `code=03002`/info=设备不在线 → **物理机没到，影子的 value 不会变**(旧值读回是误导，别当成功)；通电上线后重跑同一命令才闭环。
- `code=000014`/info=控制请求与设备当前状态一致 → **设备真应答了(帧到物理机了)，但目标值=当前值，幂等无动作**。这是"写通道已通"的确认信号：离线时只会回 03002，能收到 000014 说明网关→物理机链路通了。此时值本就没变，不读回也正常，别当成失败。
- 其他 code → 按 info 提示处理。

⚠ 无论哪种形态，**网关回"成功"都不等于值已变**——必须再 HTTP 读 `devdigitalmodels` 读回目标字段确认 value 已变（有字段是"网关透传成功但固件忽略"，读回才是终判）。`BatchCmdResp`(errNo:0) 只代表**网关层收到**，不代表设备执行了——别拿它判成功。

**设备在线与否**看 `deviceinfos[].online`(list 里能看到)。离线时 `washerPowerStatus/dryerPowerStatus` 影子可能仍显示 true(滞后)，**以 `online` 字段为准**判断能否真写。

## ⭐ 通电但离线的诊断（03002 的真正含义）

`online` 与 `powerStatus` 是**两个独立事实**，别混：
- `online=false` + `washerPowerStatus=true` = **插着电但 WiFi 没连到海尔云**（掉线/没配网/路由器 2.4G 故障），**不是没插电**。
- 这种状态下发任何写帧都会回 `03002`，**跟你要写的字段对不对无关**——先别改参数，先修网络。
- **修复动作在用户侧**：App 里该设备显示离线→重连/重新配网（或长按机身网键 5 秒进 C9 配网）；查路由器 2.4G（本机只认 2.4G）。**不要**反复重发同一写帧当"重试"——网络不修好，每次都是 03002。
- 上线判据：`haier.py list` 里 `online` 变 `true`；之后才发幂等自检帧（`buzzerDisabled=false`，当前值）期望 `code=0`，再验 `onOffStatus`/`remotePowerOn`。

## H9 关键可写字段（完整 128 可写 + 64 只读见 attr_map_<DEVICE_ID>.json，此表只列高频）

> 值域是**模型静态定义**(离线可读)，可信；但"这个值 App 端叫什么"需通电后 App 切档+云读回逐档核实(同美的 Lua 表方法论)。

**洗衣**：`laundryCycle`(程序 0空流程/1羽绒/2混合/3筒自洁/4速洗/5单漂洗/6单脱水/7牛仔/8内衣/9爱婴/10棉麻/11化纤/12窗帘/13衬衣/14童装/15轻柔/16煮洗/17羊毛/18空气洗/19快洗29/20大物/21运动服/22摇篮柔洗/23即时洗/24真丝/25记忆洗/26护色洗/27手洗…)、`washTemp`[0-100水温]、`spinSpeed`[0-1600 步10 脱水]、`rinseTimes`[0-10 漂洗次数]、`soakPrewashSelection`(0无/1单浸泡/2单预洗)、`washerResnTime`[0-24 步0.5 预约小时]、`washerDryMode`(洗后烘 0无/1强/2弱/3熨烫/4=120min/5=90/6=60/7=30/8=150/9=180/10智能/11=210)、`washerDryLevel`(1强/2中/3弱/4不加热/5性能)、`texture`(衣物材质 1棉麻/2衬衣/…/20快洗)、`stainType`(特渍 0不设定/1酒渍/…)、`weight`[0-25]、`detergentPercent`[0-255 投放比例]、`remotePowerOn`(模型 desc 为"远程开机启用"，但**实测固件忽略，写 true 读不回、不可用**，别当远程开洗前提)。
**开关类**(true/false 语义开关，很多默认 baseline 是 `true` 表示"该功能默认开"，写 `false`=关功能)：`soakWashStatus` 浸泡洗、`steamWashStatus` 蒸汽洗、`fastDryStatus` 快烘、`wdLinkageStatus` 洗烘联动、`buzzerDisabled`(true=蜂鸣静音，**幂等自检安全值，当前 false**)、`childLockStatus`(true=童锁) 等。
**烘干(独立烘干机部分)**：`dryCycle`(0空/1棉麻/2化纤/3混合/4毛巾/5家纺/6衬衣/…/14羽绒/15羊毛/16丝绸/17清新/18支架烘/19暖衣/20被子/21大件/22浴巾/23快速20/24快速30/25工装/26校服/27尿布)、`dryerDryLevel`(0定时/1特低即熨/2较低即穿/3普通储藏/4较高特干/5特高)、`dryMode`(1正常/2节能/3快速)、`dryerTempLevel`(1冷风/2低温/3中温/4高温)、`dryerWindForceLevel`[0-20 风力]、`dryerResnTime`[0-24 步0.5 预约]、`dryerDryTime`[0-65535 定时分钟]、`dryerAirWashMode`(1标准/2除皱/3暖衣/4袪味/5蓬松/6除潮/7除醛/8除菌/9养护)、`antiCreaseTime`[0-20 防皱]。
**启动/状态**：`onOffStatus`(true开机/false关机，整机)、`washerRunningMode`/`dryerRunningMode`(1启动/2暂停)、`washerReturnStandby`/`dryerReturnStandby`(1=回待机)、`unlockShutdown`(1=解童锁关机)、`stopCurrentAlarm`(执行)。

### 三个"开机/远程"字段的区别（别猜，按这个语义发）
| 字段 | 性质 | 语义 |
|---|---|---|
| `remotePowerOn` | **权限开关**（设定值，模型语义） | 设计意图：true=允许云端远程操控、写 false 则后续远程帧可能被拒收。⚠ **本机实测固件忽略它（写 true 读不回），别按此表实际用它**——见本表下方实测对照。 |
| `onOffStatus` | **动作** | true=实际通电、false=断电，对应 App 的"开关机"按钮 |
| `washerRemoteCtrValid` / `dryerRemoteCtrValid`（**只读**） | 状态回显 | "远程控制有无"的实际生效结果，配合 `remotePowerOn` 判断远程能力是否真可用 |

远程开洗实际顺序（2026-12-16 通电后实测）：`onOffStatus=true`（通电）→ 设 `laundryCycle`/`washTemp`/`spinSpeed`/`washerDryMode` → `washerRunningMode=1`（启动）。⚠ **不要先写 `remotePowerOn=true`**：实测 3 次写 true，网关回 00000 成功，但读回**始终 false**——这台固件静默忽略它，它不是可用的"远程解锁"开关（同 washTemp 能落地 vs remotePowerOn 落不了地的对照）。远程控制可用与否看只读回显 `washerRemoteCtrValid`/`dryerRemoteCtrValid`（在线时自动变 true），不靠写 remotePowerOn。
**组命令(带"组命令"的字段)**：`mainWashTime/Speed/StopTime/RotateTime/WaterLevel`、`rinseSpeed/StopTime/RotateTime`、`soakPrewashTime/Temperature/Speed/StopTime/RotateTime`、`grRinseTime`、`constantTempStatus`——这些是"当前程序流程里改某段"的细粒度参数，一般切程序后由固件排程，云端只改选段。

**别写的字段**：`washerResetOpt`/`dryerResetOpt`(恢复出厂，0=除水电全重置/1=重置用户参数)、`sendTestCmd`(生产测试命令)、`forceDelete`(强制删除设备)、`maxSpinIntDry`/`getAllProperty`/`getAllAlarm`/`stopCurrentAlarm`(执行型一次性命令，乱发有副作用)。`airWashPara1..36` 是超级空气洗的 36 个原始参数，日常不用。

## 关机不断网（联网待机，2026-12-16 实测定死）
用户痛点：洗/烘程序结束后机器自动断电→断网，要手动开面板才能再远程。

**根因（官方说明书 + 海尔专利 CN108625094 + hOn 海外固件三方互证）**：程序结束 → 进待机 → 待机倒计时结束 → 断电+取消物联。待机时长来自 App **场景里的「自动延长待机」= 480 分钟（8 小时）**；`remainingStandbyTime` **单位是分钟，不是秒**（2026-12-19 用户确认）：刚开机/场景生效后从 480 递减，实测首读 477 = 已过 3 分钟。⚠ 早期笔记误当秒读成“8 分钟默认待机”，已纠正。

**⚠ 语义纠错（2026-12-25 实测定死）：`standbyTime` 是「亮屏待机时长」，不是「联网待机窗口」。**
设 `standbyTime=1` → 1 分钟后息屏，`remainingStandbyTime` 立刻重置为 **2** 并开始 2 分钟倒计时，**2 分 01 秒后全部实体 unavailable**（实测 14:36:26 息屏 → 14:38:27 断网）。设 65535 只是让屏幕连亮 45 天，屏幕不可能真的亮那么久，所以它不是「长期在线开关」。`remainingStandbyTime` 有两个阶段：亮屏期按 standbyTime 递减，**息屏后固定重置为 2（固件常量，无属性可改）**。

**真正决定「息屏后能不能联网」的是 `standbyTimeExtended`，而它只读、改不动**：`extended=on` 时息屏后走长待机（实测 40 分钟端口全程 UP）；`extended=off` 时走固定 2 分钟断网。而 extended 只由面板/App 场景控制，云端与 UniHome 都写不了（UniHome 的 `set_props` 直接 `raise NotSupported: not writable`）。**结论：想让机器「息屏仍联网」在不改硬件的前提下做不到，物理按压装置不可省。**

- ⚠ `standbyTime` 本身读回恒为 `<无>`（不返回设定值），**判生效看 `remainingStandbyTime`（只读）有没有跳**，别盯 standbyTime。

**⭐ 上下游关系（用户 2026-12-28 口径，采纳并统一到本节）：`standbyTime`（HA 的 `number.*_she_ding_dai_ji_shi_jian`）**只写不读**，写入的值由设备转给 `remainingStandbyTime`（HA 的 `sensor.*_sheng_yu_dai_ji_shi_jian`）并开始倒计时；判生效只能写一个**明显大的值**（如 30/480/1440），等 5~10 秒读 remaining 是否≈该值。**写 ≤ 2 的小值是陷阱**：设备立刻息屏，remaining 随即显示固件常量 **2**，看起来像“没写进去”，实际已生效（只是切到息屏后那段固定 2 分钟）。recorder 实证（12-28）：17:51–17:53 remaining 反复 480↔2 交替，就是“写入/唤醒→重置满值”与“息屏→固定 2”两个阶段在打架。

**UniHome 侧能不能写 `standbyTime`：能，它不拦。** 三层都没拦：① 服务 `unihome.set_property` 只做用户权限检查（`_authorize_device_call`），没有属性白名单、也不抛 `NotSupported`；② number 平台 `async_set_native_value` 有完整实现（clamp 到 0–65535 → `async_set_roles`）；③ 属性模型 `writable.standbyTime op=I`。但⚠ **机器 `unavailable` 时调 `number.set_value` 返回 `[]`（不报错）却什么都没发**——实体不可用就直接空转，这是“看着成功实际没写”的坑；验证必须趁在线，且用与当前 remaining 不同的值。
- 开机态（`onOffStatus=true`，没按关机）息屏后**网络一直通**（实测 4 分钟+，186 实体全在线，port 全程 UP）——但那时 `*_yuan_cheng_kong_zhi_you_wu` 已变 off，即「TCP 活着、控制授权关闭」。别把「端口通」当成「能发命令」。
- `remotePowerOn` **不是**这个开关：云端直写实测 3 次读回始终 false（固件忽略）；UniHome 走本地通道能写能读，但机器重启后会复位成 off。
- **掉电（拔插头/关空开）任何云端字段都救不了，只能面板手动开机。**
- ⚠ **云写 `onOffStatus=false`（等效按电源键关机）后不能远程唤醒（2026-12-19 实测）**：写 false 成功、8 秒后排 `在线=True`、`remainingStandbyTime=393`；约 1 分钟后 `在线=False` 掉线，随后写 `onOffStatus=true` 直接回 **S03002 设备离线**，3 分钟 6 次轮询再没回来。同瞬间 `washerRemoteCtrValid`/`dryerRemoteCtrValid` 从 true 变 false。
- **因此 `remainingStandbyTime` 不是“联网待机窗口”**，而是关机后的休眠断电计时；联网不跟随它。要远程控制就必须保持 `onOffStatus=true`；关机后 **约 2 分钟内仍可远程唤醒**（HA 侧实测：按关机后 27 s 在 HA 里按开机成功；另一轮按关机后 122 s 全部 130 实体转 `unavailable`，此后写不回），超过这个窗口才只能去人按电源键。判据一律用 recorder 时间戳算，见「14. 远程唤醒窗口」一节。
- **续命（保持长期在线）**：`remainingStandbyTime` 按**分钟**递减（12-19 实测 417→416 跨约 2 分钟，即每次上报 −1 分钟，**上报有节流，别当秒表**）。只要在倒数到 0 之前**再发一次 `standbyTime=65535`**，倒计时就重新跳满、机器继续联网——反复续命可事实上长期在线。cron 间隔要小于当前起点（默认 480 分钟），例如每 4h 写一次，省得手动盯归零点。
- 命令：`haier.py set <DEVICE_ID> standbyTime=65535`
- ⚠ **掉电/面板重新开机会把待机设定清回默认起点 480 分钟**（12-16 写满 65535 → 12-19 复电只读到 430，说明已过 50 分钟，沿 480 递减）→ “设一次永久有效”不成立，必须归零前反复续命；判生效只看 `remainingStandbyTime` 是否回到 65535。
- 换算口径：65535 **分钟** = 45 天 12 小时 15 分；480 分钟 = 8 小时。报"几点断电"按剩余分钟数从当前时刻加，别按整点。

**`standbyTime` vs `standbyTimeExtended` 关系（2026-12-16 实测）**：三字段分工——`standbyTime`（可写，设定多少**分钟**，读不回值恒 null）、`remainingStandbyTime`（只读，按分钟倒数，判生效看它）、`standbyTimeExtended`（**只读**，desc="延长待机时间标志有无"，当前=true，即 App 场景里"自动延长待机（480 分钟）"功能的开关标志）。**实测：写 standbyTime（36000↔65535）时 extended 全程保持 true 不变** → 它不被 standbyTime 数值驱动，是**面板/App 场景侧的独立开关**，云端只能读、改不动。联系：extended=true 是"长待机不断网"总开关，开着 standbyTime 分钟数才真正生效成超长联网待机；**extended 只保证当前这轮走长待机，倒计时归零不会自动重置**——要长期在线仍需在归零前重写 standbyTime 续命（或 cron）。⚠ extended=false 分支（走默认 2 分钟短自动关机）未实测属推断；若被面板/恢复出厂置 false，云端改不回，要 App/面板重新开。

## 局域网直连能力（2026-12-18 实测，本机 H9）

**结论：协议层完全打通，只卡在 localKey。** 下面每条都是实测，不是推测。

### 1. UDP 7083 发现协议（免密钥、免账号、免云）—— 最可靠的找 IP 办法
海尔自家的 `UDISCOVERY_UWT`，单播一个帧就回设备身份。设备**不响应 mDNS**，DHCP 换 IP 后靠它重找：

```python
import socket, struct
PORT=7083; MAGIC=b"Haier"; CMD_SEARCH=0x6915; CMD_DEVICE_INFO=0x684D
payload=bytearray(56); payload[0x10:0x15]=b"2.0.0"; payload[0x18:0x25]=b"UDISCOVERY_SDK"
frame = MAGIC + struct.pack(">I",CMD_SEARCH) + b"\x00"*8 + struct.pack(">I",56) + bytes(payload)
# 单播到候选 IP:7083（广播需绑定本地 7083 端口，单播不需要）
```
回应字段：`0x15`deviceId(文本) · `0x25`uPlusId(BCD，hex 后**与云端 wifiType 逐字节一致**，可用来确认是同一台) · `0xE5`IP · `0xF5`端口(56800) · `0xFD`SDK版本 · `0x115`协议标签 · TLV `0x03`云状态(**1000=已连云**，1010=重试，1006=断开)。
本机实测：`dev=<DEVICE_ID>, ip=192.168.1.110, port=56800, sdk=2.17, tag=UDISCOVERY_UWT, cloud=1000`。

### 2. TCP 56800（uSS 本地控制口）—— 握手是明文，不需要 key
开放即说明模块跑的是海尔自家 LAN 栈（国行也一样，**enapt 文档里"智家不支持"的说法只意味着没人做过，不代表端口不开**）。

uSS 帧：`>IHBBIHH` = (info_code=0xEA60+type, len+0x0A, type_byte, flag, sn, 0, session) + payload。
握手四步全明文：`HELLO(0)` → `HELLO_RESP(1)` → `HELLO_DONE(2)` → `HELLO_DONE_RESP(3)`。
- HELLO payload = deviceId 右补 0 到 32 字节，type_byte=0x01
- HELLO_RESP payload = `status(BE32) || localKey版本(BE32)`，**session 由设备分配**，且后续要用设备回的 type_byte
- 本机实测：`status=1, session=14567, localKey版本=154`，握手后设备立即主动推 `0xEAC4` 状态帧(213B)

### 3. 唯一障碍：localKey（业务数据 AES-128-CBC）
key = `MD5(localKey的32位hex字符串，按ASCII)`，IV = 16 个 0，密文尾部带 5-6 位 ASCII 数字尾标。
**智家云 API 不下发它**：`devicelocalkey`/`devicekey`/`devicesecret`/`devicedetail`/`deviceinfo` 五个候选端点全回 `1701404 未发现服务实例`；`deviceinfos` 只给 `wifiType`（正是 uPlusId）。

拿 key 的两条路（未验证）：
- **抓海尔智家 App 包**（mitmproxy + 手机装证书，进设备详情页触发一次）——成功率取决于智家 App 是否真做局域网控制；若它纯云，这条路就断。
- **enapt `haismart-extractor`**（`haismart-keys --username x --region 66`）只认 Haismart/U+ 平台账号，智家账号大概率不通，但成本低可试一次。

### 4. 即使拿到 key，限制依旧
- 模块**同时只接受 1 个 TCP 连接**（另一个客户端连上会让双方都异常）。
- 洗衣机 `远程控制标志`(washerRemoteCtrValid) 洗完/开门/拧旋钮即失效，必须面板重开——本地与云端同样受限。
- `devdigalmodels` 云读仍是"改前确认、改后验证"的最省事手段；局域网只在需要摆脱云依赖时才值得投入。

### 已有可参考实现
| 项目 | 适用 | 说明 |
|---|---|---|
| `enapt/haismart-local` | Haismart/U+ 平台 | uSS 协议最权威的 MIT 实现，`uss.py` 里有握手/加解密/组命令全部细节 |
| `zheng59/haier-esdk-local` | eSDK 一代 | 56800 **明文** EPP，无认证，连上就能收发（本机不是这代，握手即知） |
| `paveldn/haier-esphome` | 硬件替换 | 洗衣机里确是 ESP32-for-Haier 模块；但作者结论：能**监看**、难控，且换掉就丢 App |

### 5. 海尔智家 App 反编译结果（v11.4.0，2026-12-18 实测）
APK 来源：豌豆荚 25pp（`android-apps.25pp.com` 直链，v11.4.0 / 119041914 B / md5 c5b0d0c91ed6d943bbfe33390f755587）。包名 `com.haier.uhome.uplus`。
**不用装 jadx 也能先取结论**：APK 是 zip，DEX/so 里的字符串直接正则抽就行（`re.findall(rb"[\x20-\x7e]{5,}", data)`）。

关键发现（逐条都有字符串为证）：
- **App 真有完整局域网控制**：`com.haier.uhome.control.local.{api,handler,service,search,ota,json}` 整套类；`libOSDK.so`(uSDK) + `liball-in-one.so`(UWT/HRDP) + `libdatajar.so`(LocalHRDPDevice/HRDPNativeService/hrdpScanResume)。含 `UDISCOVERY_SDK`、`CMD_GET_UWT_PARAMETER_REQ`，与我们 UDP 7083 探测到的 `UDISCOVERY_UWT` 对得上。
- **localKey 是 32 位 hex**：`key is NULL or input is NULL or localkey_len is not 32`、`SecretKeyDeriver: localKey is not a hex string!`，带版本 `localkey_vers`。
- **localKey 走 MQTT 长连接，不是 HTTP**：`uss_acu_mqtt_make_localkey_req` / `uss_acu_mqtt_parse_localkey_rsp` / `cae_cloud_user_request_localkey` / `sdk_cloud_user_get_localkey` / `uss_dex_cu_get_localkey_request_inter`。**这就是为什么五个 HTTP 端点全 404 —— 压根没这个 HTTP 接口。**
- **App 会把 key 落盘**：`write localkey filepath:%s`、`stored localkey len mismatch %d`、`uhos_devdata_load_localkey`。→ **拿到 root 的手机可直接从 App 私有目录读出来**，比 MITM/фrida 都省事。
- 反编译定位：`refreshLocalKey()` 在 `classes6.dex`；类名在 `libdatajar.so`（360 壳把 dex 方法体抽空了，但类名/方法名在 so 里反而齐全）。

得到 key 后的用法：`AES-128-CBC`，`key = MD5(localKey 的 32 位 hex 按 ASCII)`，IV=16 个 0，直接用 enapt `uss.py` 的握手+解包即可读状态、发 grSetDAC 控制。

### 6. 想用 MuMu 模拟器抽 key：做到哪一步、卡在哪（2026-12-18 实测）
结论：**环境全部打通，但模拟器拿不到 key，卡在“App 需先看到设备在同一局域网”**。

能做的（都已验证）：
- MuMu 实例 root：`MuMuManager.exe setting -v <idx> -k root_permission -val true` + 重启实例；`MuMuManager.exe setting -v <idx> -a` 回读确认。
- adb：`MuMuManager.exe adb -v <idx> connect`（端口 = 16384 + 32×索引），`adb root` 后 `uid=0(root)` 可用。
- 装应用：`adb install`；把应用数据拉下来：`adb shell "cp -r /data/data/<pkg>/{files,shared_prefs} /sdcard/hdump"` + `adb pull`。
- **`databases/usdk_os.db` 的 `cloud_device` 表是宝藏**：含 `dev_id` / `uplus_id` / `product_code` / `control_strategy` / `up_router`，登录后自动写入，可用来确认“App 已认到设备”。

卡死的三处：
1. **MuMu 网络桥接不支 Wi-Fi**：`setting -k net_bridge_open -val true` 写入后回读仍为 `false`，`net_bridge.enabled` 不可写，重启后 IP 仍是 `10.0.2.15/24`。桥接驱动本身已装（`MuMuVMMNetLw NDIS6 Bridged`），问题在网卡类型。本机只有 WLAN → 必须接 USB 有线网卡才能桥到 192.168.1.x。
2. **SELinux 禁止改 IP**：`ip addr add 192.168.1.200/32 dev wlan0` 报 `Operation not permitted`，即使 adb root。不能靠加副地址骗过“同网段”判断。
3. **localKey 不是登录就取，而是“首次尝试本地控制”才取**：登录后 `usdk_os.db` 已认到设备，但 `files/`、`shared_prefs/`、`databases/` 全搜不到 localkey；logcat 里 `localkey/uss/hrdp/UWT` 一条不出；打开再退出设备详情页也不触发。

剩余可行路径（按性价比）：
- **PC 接 USB 有线网卡 + MuMu 桥接到以太网** → 模拟器拿到 192.168.1.x → 触发本地模式 → key 落盘。成本 ~30 元，成功率最高。
- **真机 root**（手机本身就在家里 Wi-Fi，天然同网段）→ 打开设备页 → 读私有目录。最干净。
- **frida 强调**：root 的 MuMu + frida-server（x86_64），调 `uss_dex_cu_get_localkey_request_inter_byId`（带 usertoken + deviceId）直接向云端要 key。可行但需反推函数签名，1-2 小时起。

⚠ 教训：先验证“模拟器能不能进目标网段”再装 App 登录，否则会白跑一轮。

### 7. 桥接成功后的事实（2026-12-18，MuMu 实例 2）
- **MuMu 网络桥接必须先有有线网卡且驱动正常**（Wi-Fi 不行）。桥接生效后：模拟器拿到 `192.168.1.114/24`，`ping 192.168.1.110` 通，哏里 `brd 192.168.1.255` 可以广播了。
- **桥接后 adb 端口变了**：不再是 `127.0.0.1:16448`，而是 `<模拟器IP>:5555`（如 `192.168.1.114:5555`）。用扫 5555 端口找 IP 比查界面快。
- **App 进去设备页就会拉起 uSS 本地模块**：logcat 出现 `[USS] uss version:[USS_VER_2.1.1_...local...]` + `uss protocol v1/v2`；uAnalytics 里能看到 `prot=local  subSys=ucom`、`autoGetRouterInfo(ssid=...)` 事件。→ 证明 App 真会走局域网。
- **但 localKey 仍然不落盘**：files/ shared_prefs/ databases/ 全搜不到 localkey；`usdk_os.db` 只有 `cloud_device`；`rust.upstorage.db` 的 `simple_path_tree` 只有业务缓存。→ **key 只在内存里**。
- **模拟器内点击设备卡片可用 uiautomator 自动化**：`adb shell uiautomator dump /sdcard/ui.xml` 后解析 `text="洗干套装机&..." bounds="[x1,y1][x2,y2]"`，取中心 `input tap`。Flutter 页也能出语义节点。

### 8. frida 在 MuMu 上走不通？（2026-12-18 结论已被 2026-12-19 推翻，见第 10 节）
当时的失败是**版本与架构选错**，不是 frida 不能用于 MuMu：
- 用 **arm64 版** frida-server：能跑、`--version` 正常、27042 能连，但 `enumerate_processes()` 报 `frida.NotSupportedError: unable to load libart.so: dlopen failed`（模拟器系统是 x86_64，App 的 so 靠 MuMu ARM 翻译层跑）。
- 用 **frida 17.x**：Java 桥已被移出核心，脚本里 `Java` 未定义，钩子无从下手。
→ 正确组合是 **frida 16.7.19 + x86_64 server**，实测在 MuMu 实例 3 上 Java 桥与钩子全部可用（第 10 节）。

### 9. MuMu 抽 localKey 的最终结论（2026-12-18，穷尽尝试）
**结论：MuMu 里拿不到 key**。但顺便打通了 frida 基座，记下来存以后用。

工具链事实：
- **frida 17 已从核心移除 Java 桥**（脚本里 `Java` 未定义）。要 Java 钩子必须用 **frida 16.x**（python 包与设备上的 frida-server 主版本要一致）：`pip install frida==16.7.19` + `frida-server-16.7.19-android-x86_64`。
- MuMu 系统是 **x86_64**，所以下 **x86_64 版 frida-server**（不是 arm64）。arm64 版能跑、27042 能连，但 `enumerate_processes()` 报 `unable to load libart.so: dlopen failed`。
- GitHub 直连下不动，用 `https://gh-proxy.com/<github url>` 镜像（实测 206 可用；ghfast.top / ghproxy.net / ghp.ci 不通）。git-bash 没有 `xz`，用 Python `lzma` 解压。
- frida-server 后台起法：`adb shell "cd /data/local/tmp; nohup ./frida16 -l 0.0.0.0:27042 >/tmp/f16.log 2>&1 &"`；大扫描卡死后 `kill -9` 重起即可。
- **frida 17 API 变更**：`Memory.readByteArray(p,len)` 没了，改 `p.readByteArray(len)`（报 `not a function` 就是这事）。一次性正则 25MB 会把脚本卡到 transport timeout，要分块 + `setTimeout(step,0)` 异步。
- **frida spawn 流程坑**：`dev.resume()` 必须传 pid（`dev.resume(pid)`）；spawn 后立即 `enumerateLoadedClassesSync()` 返回 0 个类，要 `setTimeout` 延时 8s 再装 hook。

在 MuMu 里查过而**都没有 key**的地方：文件（files/shared_prefs/databases/usdk_os.db/rust.upstorage.db）、Java 对象（`DeviceInfo.localInfo` 只有 ipv4/port/protocol=UWT_DEV_SAFE，`localKeyFlag=0`；`cloudInfo`、`QCDeviceInfo` 也没有）、native 数据段 hex 串（liball-in-one/libOSDK/libdatajar 共 26 个候选全部验证失败）、`__android_log_print` 拦截（`localkey:%s` 这类日志运行时根本不发）。
**猜测**：key 由 ARM native 以二进制形式自管理，frida x86_64 无法 hook 被翻译的 ARM 代码。

有效的**验证手段**（比猜强）：拿候选 key 去解密设备推送的加密帧（AES-128-CBC, key=MD5(hex), IV=0），MD5 完整性过了才是真 key。脚本 `mumu/verify_key.py`（`grab_frame()` + `try_key()`）。

## 10. frida 在 MuMu 上实测可用（2026-12-19，推翻第 8 节旧结论）

**可用组合**：MuMu 实例 3（Android 12）+ `frida-server 16.7.19 android-x86_64` + PC 侧 `frida==16.7.19`（Hermes venv 里）。已验证：`enumerate_processes()` 出 83 个进程、`typeof Java === 'object'`、能 attach 智家主进程并 `Java.perform` 装钩子。

实操要点（每条都踩过）：
- **实例 2（Android 15）镜像会损坏**：任意重启都回 `{"errcode": -202, "errmsg": "vm not ready, can not connect adb !!"}`，关 root / 关桥接 / taskkill 全部 MuMu 进程再起都无效。处理办法：`MuMuManager.exe create -n 1 -ver 12` 新建实例（Android 12 比 15 轻且稳），`control -v <idx> launch` 后 `adb` 端口 **16480** 立即就绪。
- **别靠文件名认 frida-server**：同目录重名文件容易被 17.27.4 覆盖，推设备前先 `./fs16 --version` 确认是 `16.7.19`，否则又掉进“Java 未定义”。
- **进程名是本地化的**：主进程在 `ps`/frida 列表里叫 **`海尔智家`**，不叫 `com.haier.uhome.uplus`（只有 `:tools` 子进程用包名）。按包名精确匹配会找不到进程，要 `if p.name == pkg or '海尔智家' in p.name`。
- **frida-server 后台起法**（实例 3 实测有效）：`su -c 'cd /data/local/tmp && ./fs16 -l 0.0.0.0:27042 &'` → `ps -A | grep fs16` 有进程、`netstat -ltn | grep 27042` 在听；PC 侧 `frida.get_device_manager().add_remote_device("127.0.0.1:27042")`（需先 `adb forward tcp:27042 tcp:27042`）。
- **不要在脚本里同步扫全量类**：`Java.enumerateLoadedClassesSync()` + 逐类 `Java.use` 扫 26k 类会卡住 JS 线程，`script.load()` 直接 `frida.TransportError: timeout was reached`。
- **带病的钩子会污染进程**：上一次 session 崩掉后残留的 trampoline 会让后续 `load()` 一律超时；此时必须 `am force-stop` 重启 App 再挂。
- **自愈式钩子（`frida/hook4.py`）能用，但首轮必须分片**：`Java.perform` 里先立刻钩目标接口，再用 `setInterval` 每 20s 重扫一轮（只钩方法名含 `localkey` 的，互斥表防重复）。⚠ 若一轮 `pass()` 里同步扫完 2.6 万类，`load()` 虽然会返回，但会把 App 主线程拖死——实测表现为**停在「温馨提示」页点「同意」毫无反应**；每 tick 只扫 ~1200 类并让出才行。
- **挂钩时机：等用户过完同意页、登录成功再挂**。key 是「进设备详情页」那一刻才请求的，晚挂完全来得及；早挂正好在用户必须点按钮时冻住界面。已经卡死的复位：kill 钩子进程 → `am force-stop com.haier.uhome.uplus` → `monkey -p com.haier.uhome.uplus -c android.intent.category.LAUNCHER 1` 重拉（干净进程才清得掉残留 trampoline），代价是用户要重新登录，动手前先说。
- **钩点首选接口方法**：`Java.use("com.haier.uhome.usdk.base.api.IGetLocalKeyCallback").onDeviceLocalKeyGet`（签名 `onDeviceLocalKeyGet(ErrorConst, String)`，第二参即 key）。
- **不要在 uiautomator 上指望**：`uiautomator dump` 偶发 `ERROR: null root node returned by UiTestAutomationBridge`（frida 附着时更容易触发），别把它当唯一取证手段。
- **登录页是 TBS WebView，控件全不可见**：`com.tencent.tbs.core.webkit.WebView` 渲染，`uiautomator dump` 只出一个覆盖全屏的空节点 `[0,0][1600,900]`、`text` 全空——别在 WebView 页上找控件或坐标，改看 logcat。
- **「点了没反应」先用 logcat 判定，不要靠猜**：App 会把每次云端请求原文打在 `D/ReceiveEngineImpl`（`signRequestForSignRequest` 里含 url/method/headers/body，随后 `gioTrackWithVariable` 里含 `result` 与 `retCode`）。例：点「获取验证码」后出现 `.../v3/smsVerificationCode` 且 `retCode=00000` → 点按有效、网络通，问题在验证码未填满或协议未勾选；之后完全没有新请求 → 按钮真没被触发。
- **截图在 MuMu 上不可靠**：`adb exec-out screencap -p` 出 0 字节，`su -c 'screencap -p /data/local/tmp/s.png'` 也只有几 KB 黑图（GPU 直出）。取证优先级：logcat > `uiautomator dump` > 截图。

命令、钩子脚本结构与复位步骤见 `references/mumu-frida-localkey.md`。

## 11. 结论定死：MuMu 抽 key 原理性不可行（2026-12-19，穷尽后收口）

不要再在模拟器里试 native 钩子，**架构层面就断**，每条都有取证：

- **APK 只有 `arm64-v8a` 一个 ABI**（扫描 `lib/<abi>/` 集合 = `{'arm64-v8a'}`，无 x86_64）。MuMu 靠 **houdini 转译**跑它 → 进程是 x86_64、ARM 代码是翻译出来的副本。frida(x86_64) 的 `Interceptor.attach` 打在原映射上**对执行流无效**。
- **找库不能用模块名**：APK 直映射的库 `Process.findModuleByName("liball-in-one.so")` 返回 null（`enumerateModules()` 289 个里也没有）。正确姿势是按 `Process.enumerateRanges('r--'/'rw-')` 过滤 `r.file.path` 含 `all-in-one`（实测 4 段，路径 `/data/app/.../lib/arm64/liball-in-one.so`）。
- **签名串能扫到、表项反查为 0**：`(Ljava/lang/String;[I)Ljava/lang/String;` 在 `0x4690966` 命中，但按“指向该串的 8 字节指针”扫 rw- 反查 `JNINativeMethod` 得 `n=0` → 表在 houdini 侧，x86_64 视角不可见。**这就是硬墙**。
- **360 加固把 dex 封进 so**：`lib/arm64-v8a/libdatajar.so`(24.7MB) 是 ELF 壳，内部**没有** `dex\n03` 魔数；APK 里 6 个 `classes*.dex` 全部搜不到 `uSDKDevice`/`getLocalKey`/`encryptDataWithLocalKey`。→ **静态分析拿类名/方法体的路也断**（androguard 扫 6 个 dex，`getLocalKey` 类方法命中 0）。
- **运行时名字全混淆**：`Java.enumerateLoadedClassesSync()` = 21066 类，正则 `/LocalKey|Localkey|localkey|USSNative|uSDKDevice|UssDevice|OSDK/` 命中 **0**。所以“反射找声明 native getLocalKey 的类”这条路无效（diag 里看到的 `uSDKDevice` 是 APK 字符串，不是运行期类名）。
- **key 确实不落盘**（这次是全目录二进制级搜）：`grep -rlao -i localkey /data/data/com.haier.uhome.uplus` 只命中腾讯 X5 的 `libmttwebview.so`（巧合字符串）。`databases/usdk_os.db` 的 `cloud_device` 只有 `dev_id/uplus_id/dev_tmp_id/product_code`；`databases/rust.upstorage.db` 的 `simple_path_tree`（109 行 KV）只有 `userdomain_device_list`（含 `wifiType`=`uplus_id`、`pid=PID_CF067T002`、`bindType=SoftAP`）和洗护程序缓存。
- **key 走云端按需下发（native MQTT/CAE 通道）**：`sdk_cloud_proxy_down_get_all_dev_localkey_rsp`、`cae_cloud_user_get_gw`、`cae_cloud_user_reg_localkey_err_cb`、`ucom_dm_entry_get_cache_data`、`set localkey ok,ver<%d>`。既然传输在 arm64 native TLS 里，MITM/iptables 透明代理也**得先能 hook native 才能绕 pin → 同样被 houdini 挡住**。

**因此只剩两条确定性路线**：① arm64 真机 + root（Magisk → frida-server arm64 原生钩 `getLocalKey`，或直接读私有目录里 `write localkey filepath:%s` 落下的文件）；② 真机免 root 重打包插 frida-gadget（赌 360 不校验签名，大概率失败）。**没有真机就必须放弃本地控制**，回到云端 `haier.py`。

⚠ 另一条教训：**验证任何 key 都必须洗衣机在线**。这次收口时 192.168.1.0/24 全段 56800 无开放、ARP 无 `ac-b7-22`，设备整机离线（`userdomain_device_list` 里 `isOnline=False`）——没设备在线就别开工，先让用户通电联网。


## 12. 程序下发顺序与 CLI 现状（2026-12-19 实测）

- **CLI 只有 `list` / `read` / `set`**（`~/.haier/haier.py` 里只有 `set_attributes`）——**没有 `start`/`pause`**。启动是控制指令不是属性写；`onOffStatus=true` 只等于“开机”，不等于“启动洗涤”（`washerRunningMode=1` 才是启动，但当前 CLI 未实现该链路，要启动得先补）。
- **改程序与启动必须分两步按序发，不能合批**：程序号是参数派生物（写 `laundryCycle=56` 后设备自改 `washTemp` 0→30、`weight` 5→25、时长 25→67min）。合批会得到“程序是智慧洗、参数是单漂洗”的混合态，且失败归因不出。顺序：写程序 → 等 `BatchCmdResult` → 回读确认 `laundryCycle`+`washerLocalProgName1`+`phase=0` → 再发启动（间隔 2~3s）。**唯一可合批的情形**：程序已确定后只调水温/转速/漂洗次数等并列参数。
- **面板任何操作都会把 `washerRemoteCtrValid` 打成 false**（干衣机侧 `dryerRemoteCtrValid` 独立，可仍为 true）；云端写不回，必须面板长按“启动/暂停”或按远程/WiFi 图标重开。
- **面板会因 `washerDryMode=10` 存在而停在烘干设置页**：只要 `dryProgFlag=false` + `washerDryStatus=false`，就只是界面焦点在烘干参数，不代表进了烘干流程。
- 读状态解析姿势：`read --json` 头部带 `[token]/共N台设备/=== 属性 ===` 前缀，要从 `=== 属性` 后第一个 `[` 做 `json.JSONDecoder().raw_decode()`；直接 `json.loads` 会 `Extra data` 报错。
- 洗衣机程序 91 项 + 干衣机 46 项 + 烘干 14 项 + 提示码全表见 `references/program-enums.md`（含 55 vs 56 差异实测）。

## 13. 面板电源键时长语义（物理按键 / 舵机开机方案的前提）

H9 是**物理电源键**开机，同一个键按时长分三档，**超时即滑进配网模式**：

| 按住时长 | 结果 |
|---|---|
| **2 s** | **开机**（说明书原文「开机时，长按 2 秒」） |
| **2 s** | **关机**（说明书原文「关机时，长按 2 秒」；开机态下） |
| **≥5 s（按住不放，开机态同样会进）** | 显示 **`C9` = Wi-Fi 配网模式**，约 2 分钟内不配网则超时退出 |

`C9` **不是故障码**，是"进入被搜索/配置模式"的提示；用户侧看到的就是"长按开机键不松手，过一会儿报 C9"。佐证：维修案例里有面板电源键卡住（主开关短接）导致上电自动开机并停在 C9 的。用户实测：**机器已经开机后再一直按住同样会进 C9** —— 阈值只跟持续时长有关，与当时是开是关无关，所以按压装置在任何状态下都必须远短于 5 s。

推论 —— 做外部按压装置（舵机/推杆）必须遵守：

- **自动按压取 1.5~2 s，固件里把上限硬卡在 3 s**。按 4 s 已经在危险边缘：舵机行程误差 + 臂端弹性拖尾就能跨过 5 s，机器被挂到配网态，远程控制直接失效、严重时要重新绑定。
- 装置必须自带"按 N 毫秒后强制回位"的内部闭环 + 上电自复位（`on_boot` 回位），**不能由上位机发"按下/松开"两条命令** —— 上位机断连就变成永久按住 = 必然 C9。控制逻辑（定时、重试、判断）仍放 HA，装置只做原子动作。
- C9 也有正面用途：真要重新配网时让装置长按 5 s 即可；但只做手动按钮，绝不写进定时自动化。
- 开机后到能读到状态其实很快（用户实测"几乎感觉不到"），等待要写成条件判断（关键实体由 `unavailable` 变可用即继续，另给 30 s 兜底超时），不要写死 `delay`。

**落地实现**：ESP32 + 舵机按压电源键的完整固件/接线/供电/防误拍均在技能 `esp32-servo-h9`（工程 `C:/Users/YourUser/esp32_servo`，含 NVS 配网 + AP 兜底 + OTA 双槽 + 异步 `startPress(ms)` 状态机 + `REST/PRESS` 行程标定）。HA 侧触发有两条路：**已落地的是 `rest_command`**（唯一需要改一次 `configuration.yaml` + 重启核心的地方，换取零延迟和标准服务调用）；备选是让装置主动轮询一个 `input_boolean`（HA 置 on → 装置压完自置 off），不改 yaml，代价是约 1 s 延迟且装置里要存 HA 长期令牌。选型与实现细节看 `esp32-servo-h9`，那儿才是维护入口。

**⚠ 先核对 HA 脚本到底调的是谁**：巡检 `scripts.yaml` 里「物理开机」类脚本时，看它的 `action` 是 `button.*` 设备实体还是装置的 HTTP 端点。调 `button.haier_h9_*` 之类实体本质仍是属性写（云端或 UniHome），机器一离线就必然空转（写帧回 `03002`）——而这正是要上舵机的理由，装了装置却还调设备实体等于没装。装置端点必须用**固定地址**（mDNS 名或路由器静态 DHCP 绑定），DHCP 换 IP 后 `rest_command` 会静默失败，排查成本极高。

## 14. 远程唤醒窗口与「云模式」（HA/UniHome 侧，2026-12-25 实测）

### 关机后只有约 2 分钟能叫醒
```
13:10:37  switch.xi_gan_tao_zhuang_ji = off    ← 在 HA 里按关机
13:11:04  switch.xi_gan_tao_zhuang_ji = on     ← 27 s 后远程开机，成功
11:01:36  switch = off
11:03:38  130 实体全部 unavailable             ← 122 s 后彻底离线
```
和说明书那句「打开物联功能，程序结束后 2 分钟（物联功能有效）用户如果没有其它操作，产品将自动关机」是同一件事：关机后电源板仍供电、Wi-Fi 模块还活约 2 分钟，之后断电。
**因此「定时洗衣」不能被远程开机替代**（机器闲几小时后窗口早过），物理按键装置的前提不变；远程开机只救「刚关掉想反悔」。

### HA 实体映射（判远程能力别猜字段名）
| 云属性 | 实体 |
|---|---|
| `onOffStatus`（整机开关机） | `switch.xi_gan_tao_zhuang_ji`（无后缀，friendly_name=「洗干套装机」） |
| `remotePowerOn`（授权远程开机） | `switch..._xi_yi_ji_yuan_cheng_kai_ji_qi_yong_zhuang_tai`（「远程开机启用状态」） |
| `washerRemoteCtrValid` / `dryerRemoteCtrValid` | `binary_sensor..._xi_yi_ji_yuan_cheng_kong_zhi_you_wu` / `..._gan_yi_ji_yuan_cheng_kong_zhi_you_wu` |
| `laundryCycle`（洗衣程序，91 项） | `select..._xi_yi_ji_xi_yi_cheng_xu` |
| 洗衣机启动/暂停 | `select..._xi_yi_ji_xi_yi_ji_hong_gan_fang_shi` |
| `dryCycle`（干衣机程序，46 项） | `select..._xi_yi_ji_gan_yi_ji_cheng_xu_she_ding` |
| 干衣机启动/暂停 | `select..._xi_yi_ji_gan_yi_ji_yun_xing_zhuang_tai` |

⚠ **实体 slug 是乱映射出来的，别按名字猜，动手前一律 `/api/states` 核实存在**：`select..._xi_yi_ji_yun_xing_zhuang_tai` 看着最像「洗衣机运行状态」，实际 **404 不存在**；真正的洗衣机启动是 `select..._xi_yi_ji_xi_yi_ji_hong_gan_fang_shi`（slug 写着“烘干方式”，`friendly_name` 才是「洗衣机运行状态」）。判定优先级：**`friendly_name` > slug**。Haier 之外，凡 UniHome 生成的实体都适用这一条。

⚠ **启动选项值是 `启动` / `暂停`，不是 `1=启动`**。旧脚本写的 `option: "1=启动"` 从未生效过——`select.select_option` 传非枚举值会失败且不会让整条脚本明显报错。设程序、启动这两步**必须在机器在线时实测**，别照着写好的配置宣布能跑。

⚠ **干衣机程序要加 `干:` 前缀**：洗衣机 91 项与干衣机 46 项大量同名（棉麻/化纤/羽绒/内衣/空气洗…），合并成一个下拉时同名永远路由到洗衣机，必须靠前缀区分。

⚠ **口语程序名对不上实名**：H9 没有叫「智慧烘干」的程序；「智慧洗」可指 `智能云洗` / `本地智慧洗` / `智慧洗烘 (智慧洗烘)` 三个。做别名表（`智慧洗→智能云洗`、`漂洗→单漂洗`、`快洗→快洗29`），并且每次创建任务都把「原话 → 实际程序名」打印给用户确认——点错程序比不执行更糟。⚠ 2026-12-26 复查：干衣机 46 项里**已经没有「单烘干」**，旧别名 `烘干→单烘干` 会落空（`resolve()` 找不到候选直接报错）。别名表要按当次 `options` 现查现对，别照抄历史表。⚠ 本用户口语说「智慧洗」时**实际指的是 `本地智慧洗`**（不是别名表里的 `智能云洗`，也不是 `智慧洗烘`）——按 `本地智慧洗` 解析并在汇报里回显「你说 X → 实跑 Y」，拿不准先问；别名表把它改对之前别默默按别名走。

⭐ **面板档位 → 云端枚举实测对照（2026-12-26 转盘逐档 + 云读回，已验）**：

| 面板档位 | 云端 `laundryCycle` 名 | 备注 |
|---|---|---|
| AUTO / 智慧 | `本地智慧洗` | 待机 480 分钟 |
| 衬衣 | `衬衣` | |
| 大物 | `大物/大件洗` | |
| 羽绒 | `羽绒` | |
| 快速 | `速洗/快速洗` | 不是快洗29/58/FPA快洗30 |
| 丝绸 | `真丝` | 洗衣机报「真丝」、干衣机报「丝绸」，两套枚举不同 |
| 羊毛 | `羊毛` | |
| 云程序 | `卡片洗` | **待机跳成 1440 分钟(24h)**，即说明书「云模式延长待机 24 小时」，可作交叉验证 |
| 单脱水 | `单脱水` | |
| 漂+脱 | `单漂洗` | 枚举里没有「漂+脱」合并档 |
| 顽渍洗 | `加强洗` | |
| 筒自洁 | `筒自洁` | |

干衣机侧同期读到（已验，首尾两次都落到 `混合/混纺` 即转回「智慧」档）：

| 面板档位 | 云端 `dryCycle` 名 |
|---|---|
| 智慧 / AUTO | `混合/混纺` |
| 衬衣 | `衬衣` |
| 大物 | `大件/大物`（注意顺序与洗衣机相反：洗衣机叫 `大物/大件洗`） |
| 羽绒 | `羽绒` |
| 定时 | `定时` |
| 快速 | `快速` |
| 丝绸 | `丝绸` |
| 羊毛 | `羊毛/羊毛-支架` |
| 云程序 | `云程序` |

干衣机枚举里确实有叫 `云程序` 的项（洗衣机侧没有，对应项叫 `卡片洗`，且 `卡片洗` 会把待机抬到 1440 分钟）。

排查手法：开机态（不是待机）下逐档拨，每 2 s 读 `select...xi_yi_cheng_xu`；或事后拉 `/api/history/period/<UTC起点>?filter_entity_id=<select>&minimal_response` 回放档位序列——比猜名字快且可复现。

⚠ 上文「固件忽略 `remotePowerOn`」是**云端直写**得出的结论；UniHome 走本地 uSS 通道，这个开关能读能写、能稳定保持 `on`。两套通道的结论不能互相套用。

### 「云模式」= 可覆盖日常节奏的省事路径（说明书事实，HA 侧尚未验证）
说明书《智慧物联功能》：选「云模式」，烘干/空气洗模式下干衣机自动延长待机 24 小时；洗涤模式下自动锁门并延长待机 24 小时；**计时时间到或程序结束，延长待机自动失效**。洗涤程序表与烘干程序表里都有「云模式」一项。
→ 若在程序结束后那 2 分钟窗口内让 HA 把程序切成「云模式」，机器可保持在线 24 小时、期间直接远程启动下一桶，省掉物理按键。局限：一洗就失效、24 小时到也失效，只覆盖「每天洗」的节奏，覆盖不了隔几天洗。
**验证方法（不用守着）**：切完云模式就别再动它，隔 3~5 小时看是否仍 `available`，次日早上再看一次；两次都在线才算成立。

### 说明书取处（联网章节）
- **10kg 版 H9**（G100288B12SU1 + HGS100-F288U1）有完整网页/PDF，含《智慧物联功能》全章：`https://www.notice-facile.com/zh/manual/3289069/haier+h9`
- **12kg 版 `Y12BLD12U1`**（本机）没有公开 PDF，只能在海尔智家 App → 服务 → 说明书查询按型号取；联网章节两版一致。

### 取证方法（实体已 unavailable 时）
- 最后已知状态：`/config/.storage/core.restore_state` 的 `data[].state`（含 `last_changed`），比「查不到」有用。
- 量窗口：recorder `states` 连 `states_meta`，按 `states.last_updated_ts` 排序；**`states_meta` 没有 `last_changed` 列**（写 `s.last_changed` 报 `no such column`），转本地时间用 `datetime(st.last_updated_ts,'unixepoch','+8 hours')`。
- 查某实体**真实取值分布**（判「这个字段到底有没有用」最快的办法）：在 X2 上只读打开 recorder 库，别走 REST——
  ```python
  sqlite3.connect('file:/opt/ha/config/home-assistant_v2.db?mode=ro', uri=True)
  # 最近记录：SELECT m.entity_id, s.state, datetime(s.last_updated_ts,'unixepoch','+8 hours')
  #          FROM states s JOIN states_meta m ON s.metadata_id=m.metadata_id
  #          WHERE m.entity_id LIKE '%关键字%' ORDER BY s.last_updated_ts DESC LIMIT 30
  # 取值分布：… GROUP BY s.state ORDER BY COUNT(*) DESC
  ```
  `/api/history/period/...` 可能直接回 `[]`（同一条数据在库里明明有），此时**不要**下「没有历史」的结论，改查库。

### 采集到的观测必须落盘
用户会追问「上次逐档点的数据你都没保存吗」。从 recorder 反推出的表、逐档实测值、参数对照，**当场写成文件**（`C:\Users\YourUser\hermes-work\uiot\`，如 `haier_program_params_observed.json`）再答话——对话会被压缩，只留在回复里的表等于没存。

## 15. UniHome 侧的写路径与采样（实测）

### 三条通道先分清（云 WS / uSS 56800 / UniHome miio_lan）

> 旧标题「洗衣机写属性走云 WS，本地 uSS 只读」只对 **Haier 自家 uSS 56800** 成立；本机 UniHome 走 **miio_lan**，读写都在本地。

⭐ **面板切程序会导入参数，HA 写属性不会**（2026-12-29 实测对照，决定后续方案）：

| 触发方式 | 程序字段 | 洗涤水温(2:19) |
|---|---|---|
| 面板切到「单漂洗」16:08:59 | 单漂洗 | 16:09:00 **30→0**（1 秒内） |
| 面板切回「本地智慧洗」16:11:00 | 本地智慧洗 | 16:11:21 **0→30** |
| HA 写 2:147=单漂洗 06:00:00 | 单漂洗 | 整晚一直 30，**无任何变化** |

即：机器的“载入程序默认参数”由其自身 UI 事件驱动，属性写入只改值不触发导入。设备模型里也没有 import/load 类字段；`washerDefSetAllowed=false` 说明这台不支持“设默认参数”。**结论：要跑非默认参数，必须显式把参数随程序一起下发（`set_properties` 一帧多属性），不能只写 2:147。**

参照的社区结论：hOn 的 `startProgram` 是带 settings 的命令；海尔 App 发 `deviceOperate` 带 `activateParam{userDeviceModeId, userDeviceModeStatsSimpleList}`；banto6/haier #130（同机型家族）分步写程序/参数从未同步（`completed:false`），无解。


⭐ **但 UniHome 走的是另一条本地通道 `miio_lan`，读写都在本地**（2026-12-29 日志实证）：`known_devices` 里该设备 `sources: ["miio_lan"]`；`home-assistant.log` 每条读写都标 `src=miio_lan`，`set_props haier:<DEVICE_ID> n=1 40ms res=[(2,147,0,'miio_lan')]` —— 返回码 0、几十毫秒。**别把“uSS/56800 只读”的旧结论套到 UniHome 上：那是两条不同的本地路径。** 关键 prop：`2:147`=洗衣程序、`2:100`=启动位（启动/暂停）、`2:140`=洗涤阶段。

⚠ **别把 `rt prop` 日志当设备回执**：`custom_components.unihome.runtime rt prop ... 2:147='单漂洗'` 的时间戳常常**早于** `hub set_props`（实测早 26 ms），那是乐观写入的回显。判“设备收到了”只能看 `set_props ... res=[(siid,piid,0,'miio_lan')]` 的返回码；而且设备事后不一定再上报该字段，所以「设备此刻到底是什么程序」只能靠面板确认。

⭐ 属性级细节（prop 号对照表、`operationType` I/G/IG 语义、四条写入通道、本机无 actions、共享面板不可读写、从 recorder 反推程序→参数表的方法与窗口污染坑、**属性名→siid:piid 全表怎么建、拿日志流量做完整性审计、大 JSON 从 SBC 回传的坑**）见 `references/unihome-local-props.md`。
⚠ **下面这段只对 `haierlan`(uSS) 那条通道成立，别套到本机**：`_transport_haierlantransport_2_2.py` 里非 LHPA200 设备的写会落到云端（`raise TransportError("haier cloud session not connected for digital-model control")`），本地 `_uss_part_3._encode_command_for_target` 只实现了**空调**与 **LHPA200** 两个编码器。而本机 UniHome 走 `miio_lan`，`unihome.set_property` 是本地 40 ms 就回 code 0，**根本不经过云**。凡「本地只读 / 必须走云」的结论，先确认当时测的是哪条 transport，再下判断。

### 三种「不能写」的报错要分清
| 报错 | 谁拒的 | 含义 |
|---|---|---|
| `NotSupported: haier uSS attribute not writable: <attr>` | UniHome 编码器 | 本地通道没有该设备的写编码，本就不支持 |
| `set failed: 2.125 (standby-time-extended): not writable` | UniHome 的 spec 检查 | 写请求**没发出去**，等于 profile 判 `writable=False` |
| `no property 1.151 in spec` | profile 过滤 | 该属性不在 `prof.attrs` 里，piid 路由不到 |

### 只写属性会被 profile 整个丢掉（补丁）
`_lib/unihome/platforms/haier/profiles.py` 的 STEP 分支只有两条路：`writable and readable → number`、`elif readable → sensor`，**缺 `elif writable`**。结果 `standbyTime`（writable=True / readable=False）既不出实体也不进 `prof.attrs`。
补一个 `elif writable:` 分支生成 number 实体即可（先备份 `.bak`、改完 `docker restart homeassistant`）。注意该文件缩进是 **3 空格**不是 4，patch 锚点按 3 空格写。补齐后 `prof.attrs` 长度会变（本机 181→184），新实体名是**拼音**（`number..._she_ding_dai_ji_shi_jian`），grep `standby` 搜不到，要 grep `dai_ji`。

### 采样：uSS 直连拿不到全量，改用 HA API
`uss_read_status(..., active_query=True)` 连上后只回保活帧（实测 `attrs count: 0`）。要全量快照就用 HA REST `/api/states` 筛 `xi_gan_tao_zhuang_ji` 的 186 个实体，同时记 `last_changed`，每 5 s 一次——读 API 吃 HA 缓存，不抢设备那唯一一条本地会话。

### 程序表里的「云模式」叫「智能云洗」
`laundryCycle` 的 `data=57` 描述是「智能云洗」，干衣机侧 `dryCycle` 的 `data=42` 是「云程序」。**只切程序不会置 `standbyTimeExtended`**（实测选完 extended 仍 off），说明书说的「锁门并延长待机」发生在启动那一刻；这一步尚未验证。

### 判「息屏」看 `*_yuan_cheng_kong_zhi_you_wu`
该 binary_sensor 由 on 翻 off 的时刻就是息屏时刻（本机实测 15:18:34 干衣机 / 15:18:38 洗衣机），比屏幕肉眼观察更准；但那时 TCP 仍然通，`port UP` 不代表能发命令。

## 16. HA 侧定时「到点启动指定程序」（2026-12-26 实测）

**分工**：自动化只管「到点 + 传程序名」，脚本管全部业务。参数传递只有一条路——`script.turn_on` 的 `variables`。

| 层 | 实体 | 职责 |
|---|---|---|
| 时刻 | `input_datetime.hai_er_qi_dong_shi_ke` | `time` trigger 的 `at`（含日期，日期不对永不触发） |
| 程序 | `input_select.hai_er_cheng_xu`（137 项） | 传进 `program` |
| 启用 | `input_boolean.hai_er_yu_yue_qi_yong` | 触发条件；脚本第 2 步自己置 off |
| 主引擎 | `script.haier_run_program`（`fields.program`，`mode: queued`/`max: 10`） | 分流→开机→查忙→设程序→启动→写结果 |
| 结果 | `input_text.hai_er_xi_yi_jie_guo` | 面板显示 |

五条硬规则，错一条都是**静默失败**：
1. 自动化动作必须 `script.turn_on`，**不能写 `action: script.haier_run_program`**——后者阻塞，等脚本跑（离线时 60 s+）期间重载 trigger 会取消整次调用，结果和开关都写不进去。
2. 脚本必须 `mode: queued` + `max`；`mode: single` + `max_exceeded: silent` 在第二条命令到来时**静默丢任务**。
3. 结果写 `input_text.set_value`，**不用 `persistent_notification`**——2026.12.x 上它返回 `[]`、无实体、无 DB 记录，纯假成功。
4. 冲突按**筒**判断（洗衣/干衣各查各的阶段传感器），不看整机——洗和烘能同时用。
5. **`rest_command` 失败会中断整个脚本**（2026-12-27 实证）：ESP32 没通电时 `rest_command.esp32_servo_press` 会抛 `Timeout when calling resource …`，脚本当场 abort——后面的「等上线→写失败记录」全不执行，表现就是**槽位开关已被关掉、结果栏一片空白、没有任何报错**。排查方法：WS `trace/list`（`domain:script, item_id:haier_run_program`）看那次 `run` 的 `script_execution` 是 `finished` 还是 `error`，`error` 字段就写着超时的 URL；`trace/get` 能看到断在哪一步。修法：该动作必须写 `continue_on_error: true`，让脚本自己走完并落结果。

⚠ **UniHome 的写是“乐观写入”：实体状态变了不代表设备收到**（2026-12-29 扒源码 + 实例实证）。`_entity_unihomeentity_1_1.py` 的 `async_set_roles()` 先 `_show_optimistic(out)` 把界面改成新值，再 `await rt.async_set(...)`，最后 `_end_optimistic()`——**全程不等设备确认**。所以 `select.*_xi_yi_cheng_xu` 改成 `单漂洗` 只能当“我发过这个值”，不能当“机器已经是这个程序”。

**实例（致命）：2026-12-29 06:00 槽位2**——脚本 06:00:00 写程序 `单漂洗`（实体立即显示为该值）→ 06:00:05 发`启动` → 机器实际跑的是**本地智慧洗**：阶段 `称重→洗涤进水→洗涤(27min)→排水→中间脱水→最终脱水`，单漂洗不该有“洗涤”。结果栏却写 `✓ 单漂洗/洗 启动`（只要启动命令发出去就记成功）。**结论：设程序后必回读、启动后必验阶段，不能只看实体状态。**

⭐ **主脚本现已改成「设程序→轮询等目标→重试→不符则中止」+「启动后阶段校验」（2026-12-29，共 8 步；每分支 8 个动作）**：写程序 → `delay 3`（等乐观值落定）→ **`wait_template states(select)==prog, timeout 00:00:12, continue_on_timeout`**（读到目标立即继续，不必干等）→ 仍不符则重设一次（同样 delay3→wait12）→ 再不符写 `✗ {prog}/{筒} 程序未生效（设备报 X）` 并 `stop`（**绝不启动**）→ 过了才 `启动前再写一次程序 + delay 3 + 下发启动`；第6步 `delay 00:01:30`；第7步校验 `if prog in ['单漂洗','单脱水'] and 阶段 in ['洗涤进水','洗涤','洗涤排水']` → 写 `⚠ {prog}/洗 程序未生效：机器在洗涤` 并 stop；第8步才写 `✓`。备份 `bak_haier_run_program_before_verify.json`。
⚠ **仍待验的假设**：写入方向的枚举索引可能和读方向不一致（读“漂+脱”读出 `单漂洗`，写回去的 index 可能偏一位）。验证办法：机器在线、不启动，写 `单漂洗` 后**看机器面板档位灯**是否真跳到「漂+脱」——面板是唯一地面真值，实体状态不可信。若真偏位，回读也救不了，必须建“名字→索引”映射表。

⭐ **2026-12-26 真机首次在线，三个字串实测对上了**（之前只是照 App 抄的）：洗衣机 `sensor..._xi_yi_ji_xi_di_jie_duan` 空闲值 = `待机/未启动`；干衣机 `sensor..._gan_yi_ji_cheng_xu_yun_xing_jie_duan` 空闲值 = `待机状态`；离线判据 `sensor..._sheng_yu_dai_ji_shi_jian` 从 `2.0`（数值，浮点串）→ 70 秒后全部实体 `unavailable`，即“离线 = 剩余待机 unavailable”成立。另：两筒都在 `暂停` + 空闲阶段时，程序实体仍存着上次选的程序（洗=本地智慧洗、干=混合/混纺），所以读 select 只能当“设定值”而不是“正在跑的程序”。

⭐ **离线分支必须「按一次→判一次→再按」并给出明确报错**（用户 2026-12-27 定死）：不能只按一次然后默默等，也不能让超时打断脚本。现在的写法（第 3 步）：`repeat count:3` → 每轮先 `if 离线` 才 `rest_command.esp32_servo_press`（`continue_on_error: true`）+ `wait_template 上线`（`timeout 00:00:30`、`continue_on_timeout: true`）；**已上线就不再按**（同一个键再按会把开着的机器按关）。三轮后仍离线 → 用 `script.haier_result` 写 `✗ {prog}/{筒} 舵机或机器无响应` 然后 `stop`。这一句要跟「未开机」分开写，因为 ESP32 断电和 H9 没响应是两回事。最坏耗时 3×(10 s 超时 + 30 s 等待) ≈ 120 s。
⚠ 若还想做到「一秒钟就分辨出是 ESP32 没通电」：HA 现在只有 `rest_command`（yaml-only、无返回值、失败只能靠超时），主机上**没装** `rest` / `ping` 集成；要真探测必须往 `configuration.yaml` 加 `rest`/`ping` 的 `binary_sensor` 并**重启核心**（`rest.reload` 也要先加载过才有）。不改就不做，重试已经能兜住。

一次性任务＝每条命令一个自动化：`time at HH:MM:SS` + 条件 `now().strftime('%Y-%m-%d') == 'DATE'`，程序名写死在该自动化的 `variables.program`（automation 没有 `fields`）。任务不会自删，建前先 `purge_expired()`。

时区：HA `time_zone = Asia/Shanghai`，`input_datetime` 填的就是北京时间。**但 X2 上 Hermes cron 容器是 UTC**（同一台机两种时钟），那边必须 −8 h 换算；`hermes cron create` 只吃 ISO-8601（`2026-12-26T17:00:00`），显示的 `once at ...` 只是回显；`--script` 只认文件名、路径固定在 `/opt/data/scripts/`（= 宿主机 `/root/.hermes` 的 bind mount）、不支持传参，所以每条命令要一个自带程序名的独立脚本；`--no-agent` 让它跑 shell 不唤醒大模型。Hermes cron 的脚本模式因此**做不了「一条命令传不同参数」**，要传参还得是 HA 的 `script.turn_on` + `variables`。

**HA 长期令牌只能走 WebSocket**（2026-12-26 实测）：`POST /auth/long_lived_access_token` 和 `/api/auth/...` 一律 **404**（该 REST 端点已删），必须用 WS 命令 `auth/long_lived_access_token`（参数 `client_name` / `lifespan` 天）；吊销用 `auth/delete_refresh_token`（`refresh_token_id`），删完立刻 401。临时调试更省事的仍是拿 `.storage/auth` 里 `jwt_key` 现签 1 小时 JWT（`iss` = 该 refresh_token 的 id），`haier_schedule.py` 的 `token()` 就是这么做的并带 401 自动重签。

⚠ **改自动化 `alias` 不会改界面显示名**：实体注册表里若有手动设过的 `name`，界面照旧显示它（`original_name` 才是新 alias、`modified_at` 会跳）。改时间后顺手核对 `friendly_name`，否则会出现「配置 17:20、界面写 17:30」这种自相矛盾；`entity_id` 同样不会跟着 alias 变（`automation.chuang_lian_mei_tian_17_00guan_bi` 改到 17:20 后 ID 仍带 `17_00`）。清掉覆盖用 WS `config/entity_registry/update`（`{"entity_id":..., "name": null}`），清完 `friendly_name` 才回落到 alias——否则界面长期显示一个和实际时刻不符的名字。

**⭐ 多任务用「三槽位」，不要每次新建自动化**：用户每晚要跑的组合不固定（只洗 / 洗+漂 / 洗+烘+漂），所以做成 3 个常驻槽位——每槽 = 1 个 `input_datetime`（`has_date:false`，只有时间）+ 1 个 `input_select`（137 项）+ 1 个 `input_boolean`，三槽共用同一个 `script.haier_run_program`。自动化只**引用实体**、不写死值，所以改时间/程序/开关永远不碰自动化；超出三个才临时建任务自动化、跑完 `purge_expired()` 清。

**⭐ 槽位分配规则（用户 2026-12-26 定死，必守）**：写之前先读三个 `input_boolean`，**只挑 `off` 的那个槽位写**（从槽位1 起取第一个未启用的），**绝不覆盖正在等待执行的已启用槽位**。三个全 `on` 时不要强行覆盖，先回报用户，由他决定腾哪一个、或临时新建第 4 条任务自动化。写入顺序：先 `set_datetime` + `select_option`，**最后**才 `input_boolean.turn_on`（先开开关再改值，万一撞上整点会拿旧值误触发）。写完必须回读三个值并汇报「哪个槽位、什么时刻、什么程序、哪个筒」，同时顺带说明其余已启用槽位会不会一起跑。用户自己点面板、和你通过 API 改，走的是同一批服务调用（`input_datetime.set_datetime` / `input_select.select_option` / `input_boolean.turn_on|off`），没有隐藏机制——所以他能自己动，不必等你。

⚠ **用中文 name 建的 helper，`entity_id` 是拼音**：`input_datetime/create` 传 `name:"海尔槽位1启动时刻"` 得到的是 `input_datetime.hai_er_cao_wei_1qi_dong_shi_ke`，不是你以为的英文 slug。建完必须回读 `/api/states` 按 `friendly_name` 反查真实 ID，再拿它去写引用它的自动化；照英文假设写会静默指向不存在的实体。

⚠ **自动化不写长 description**：用户明确要求把「①17:00 触发 ②…⑩」那种步骤说明删掉，别名 + `at` 自解释即可。要清就 `GET config/automation/config/{id}` → `pop("description")` → POST 回同一端点。

⚠ **面板布局（masonry 视图）**：用户要「每个槽位卡和按钮同宽」——masonry 下每张顶层卡天然满列宽，所以把三个槽位的 `entities` 卡**直接平铺**进 `views[0].cards`（槽位1/2/3 → 按钮 → 状态）。包进 `horizontal-stack` 或 `grid(columns:3)` 会把三张挤成窄列，用户明确否掉（“把三个挤成一列”）。面板只留「按一次电源键」+ 三槽位；`紧急松开舵机`、`立即按上面的设置执行一次` 两个按钮已被要求删掉——删卡不动脚本，`script.haier_release_servo` / `script.haier_run_program` 仍可用服务调用。

⚠ **沟通方式（用户偏好）**：他说「不要操作，只讲解」「一步一步讲给我，教我怎么去设定」时，只给界面步骤（+ 等价服务调用），**不要动手**；说「商量好之后再行动」时，任何 HA / X2 的写操作先讲方案等确认。问「怎么设置」不等于授权你去设。

⚠ **X2 上的 Hermes 要能自己调 HA 才算闭环**：先验 `docker exec hermes sh -c 'echo ${#HASS_TOKEN}'`——为 0 说明 `.env` 里 `HASS_URL`/`HASS_TOKEN` 是空键，`curl $HASS_URL/api/` 返 401，QQ bot 收到话也动不了 HA。补法：在宿主 `/root/.hermes/.env`（容器里是 `/opt/data/.env`）填 `HASS_URL=http://192.168.1.253:8123` + 一个长期令牌。容器里别照搬 `docker exec homeassistant ...` 现签 JWT 那套（那是宿主机/Windows 侧的做法），直接 `curl -H "Authorization: Bearer $HASS_TOKEN" $HASS_URL/api/...`；Windows 上的 `haier_schedule.py` 在 X2 上没有。

完整 7 步脚本、按筒判忙表、槽位模式完整定义与面板操作步骤见 `references/ha-scheduling-architecture.md`。

⚠ **在 X2 的 Hermes 容器里调 HA 用 `.env` 里现成的令牌，不用签 JWT**：`/opt/data/.env` 有 `HASS_TOKEN`（长期令牌，183 字符）与 `HASS_URL=http://127.0.0.1:8123`（容器 host 网络，直通），直接 `curl -H "Authorization: Bearer $HASS_TOKEN" $HASS_URL/api/...` 即可。注意：`docker exec hermes sh -c 'echo $HASS_TOKEN'` 那种裸 shell **不会加载 .env**，变量看起来是空——据此判断“没配令牌”是误判，要 `grep ^HASS_TOKEN /opt/data/.env` 才看得到。`haier_schedule.py`（Windows 上那份用 ssh 进 homeassistant 签 JWT）在 X2 容器里跑不了（无 docker、无 ssh key），需要用它的地方改成本段这条 curl 路径。

## 方法论（新字段/新机型照做）
1. 读全量模型：`haier.py read <id> --json`(离线就行) → 看 `valueRange.dataList`(LIST 枚举,每项 data+desc) 或 `dataStep`(STEP min/max/step)。
2. 通电上线后逐档核实值域：App 切某程序/档位 → 云读回两次一致(看对应字段 value 变没变) → 入表。跟 midea-washer 的"值名实测可信、按表查别猜"同规矩。
3. 远程开洗链路：`onOffStatus=true`(通电) → 设好 `laundryCycle`/`washTemp`/`spinSpeed`/`washerDryMode` 等 → `washerRunningMode=1`(启动)；预约用 `washerResnTime`+`washerResnStatus`。
4. **判「这个字段能不能设 / 这个数是什么」不能只看属性模型**：`writable`、`op`、`desc` 只代表设计意图。反例：`writable.standbyTime` 看着可写、`number..._she_ding_dai_ji_shi_jian` 也确实建出了实体，但 recorder 里它长期只有 `unknown/unavailable`，真正在动的是只读的 `remainingStandbyTime`（480→…→8→2→0 的分钟倒计时）。**先查 recorder 里该实体有没有真值、值怎么变（§14 取证方法），再回答「能不能设」**——拿模型直接下结论会被用户用记忆当场纠正，且往往要连改两轮。**不要先写 `remotePowerOn`**（实测固件忽略，不是可用开关，见上表）。**写成功判据：形态 A 看 `execResultCode=00000`，但终判永远是 HTTP 读回目标字段 value 已变，不是网关回 code。**

## 踩过的坑
- **POST 漏 Content-Type → 415**：uws 三个 POST(devdigitalmodels/gmsWS assign/refreshToken) 都得显式加。
- **BatchCmdResult 双重 JSON 编码**：content.data 是串、里面 outResultDetail 又是串，要 json.loads 两次。
- **refreshToken 绑签发它的 appId**：换客户端(app vs wxapp)刷会 43005，CLI 固定用 app 来源(MB-UZHSH-0001)+固定 clientId(uuid4 存 token 文件)。
