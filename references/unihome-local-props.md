# UniHome 本地（miio_lan）属性层速查

## 通道判定
- `known_devices` 里设备 `sources: ["miio_lan"]`，即本地直连，不经过海尔云。
- `home-assistant.log` 每条带 `src=miio_lan`；写日志形如 `hub set_props haier:<DEVICE_ID> n=1 40ms res=[(2,147,0,'miio_lan')]`。
- 返回码 0 = 设备接受了这一帧（几十毫秒往返）。它**不代表**程序参数被载入，也不代表设备事后会再上报该字段。

## 属性号（siid:piid）对照

| 中文 | 属性名 | op | siid:piid |
|---|---|---|---|
| 洗衣程序 | laundryCycle | IG | 2:147 |
| 洗衣机运行状态(启动/暂停) | washerRunningMode | I | 2:100 |
| 洗衣机洗涤阶段 | laundryCyclePhase | R | 2:140 |
| 洗涤水温 | washTemp | IG | 2:19 |
| 脱水速度 | spinSpeed | IG | 2:8 |
| 设定漂洗次数 | rinseTimes | IG | 2:2 |
| 设定主洗时间 | mainWashTime | IG | 2:65 |
| 程序类别 | programClass | G | 2:1 |
| 主洗水位 | mainWashWaterLevel | G | 2:45 |
| 漂洗转速 | rinseSpeed | G | 2:6 |
| 洗衣云程序启动来源 | washerCloudProgSrc | G | 2:82 |
| 洗衣云程序编号 | washerCloudProgId | G | 2:93 |
| 干衣机程序 | dryCycle | IG | 2:34 |
| 干衣机运行状态 | dryerRunningMode | IG | 2:97 |
| 干衣云程序来源 / 编号 | dryerCloudProgSrc / Id | G | 2:76 / 2:71 |
| 设定待机时间 | standbyTime | I | 2:146 |
| 实测衣物重量 | washerActualWeight | R | 2:29 |
| 程序是否已运行 | laundryCycleStatus | R | 2:152 |
| 远程控制有无 | washerRemoteCtrValid | R | 2:101 |
| 门锁状态 | washerDoorLockStatus | R | 2:167 |
| 开关机状态 | onOffStatus | I | 2:75 |
| 童锁状态 | childLockStatus | I | 2:157 |

**反向查法**：entity registry 的 `unique_id` 末两段就是 `siid_piid`，例如 `haier:<DEVICE_ID>_select_2_147` = 2:147（洗衣程序）。拿到日志里的数字后去 registry 反查名字，比猜快。

### 建「属性名 → siid:piid」全表的可靠做法（顺序不能错）

1. **数字模型本身没有 piid**：`.storage/unihome.haier_account` → `data._digital_models[<型号>].attrs` 只有 `name`/`desc`/`valueRange`，grep 数字命中 0 次。别想从里面读地址。
2. 唯一权威来源是 entity registry 的 `unique_id`：`haier:<did>_<platform>_<siid>_<piid>`。**`platform` 可能含下划线**（`binary_sensor`），正则必须 `[a-z_]+`——用 `[a-z]+` 会静默漏掉所有 binary_sensor 实体，把 30 多个有地址的字段误报成“无实体”。
3. 用 `desc`（实体 `original_name` 去掉 `洗衣机 `/`干衣机 ` 前缀）关联模型与实体；先确认锚点 piid 随模型顺序**单调递增**，再对少数无实体字段按顺序插值。
4. 插值结果要再用实体名核一次：`onOffStatus`=2:75、`childLockStatus`=2:157（后者的实体名是「洗衣机童锁」，与模型 desc「童锁状态」不同字，纯 desc 匹配会漏）。
5. **button 平台实体不可信**：`detergentBStatus`、`constantTempStatus` 被暴露成 button，`unique_id` 与 `programClass`(2:1)、`rinseTimes`(2:2) **撞号**；这两个字段在设备上不单独占 piid，按“无独立地址”处理，别拿 button 的号去写。
6. 真正无地址的只有 8 个：4 个 `*LocalProgName*`、`getAllProperty`、`getAllAlarm`、`detergentBStatus`、`constantTempStatus`。

### 完整性审计：拿设备真实流量验收字段表

- 抽出现过的全部属性：`grep -ao 'haier:<did> [0-9]\{1,2\}:[0-9]\{1,5\}' home-assistant.log | awk '{print $2}' | sort -u`
- 与表内 piid 集合做差：**流量有、表里没有 = 真漏项**；表里有、流量没有的通常是 G 型只写字段（设备只在你写时才应答），不算漏。
- 本机实测：120 个 prop 全覆盖、0 漏项；192 项 = 184 个有地址 + 8 个无地址。
- 与开源项目比对要认清层级：hOn 的 `appliance_data.attributes` 是 `parName` 层（`loadCapacityWash`/`interfaceType`/`waterHard` 这类出厂配置），与 miio 属性不是同一层，没有能直接 diff 的名单；banto6 运行时解析、`haismart-local` 是厂商字节图。**验收用流量，别指望抄别人的字段表。**

### 实体 `friendly_name` 与 `entity_id` 会错位（本机 3 处）

| piid | 名称（可信） | slug 实际含义（错位） |
|---|---|---|
| 2:107 | 快烘功能状态 | 智慧洗衣程序状态 |
| 2:108 | 防皱浸泡功能状态 | 柔顺剂自动投放 |
| 2:114 | 浸泡洗功能状态 | 干衣机光等离子 |

→ 认功能只信 `friendly_name` 与 `unique_id` 里的 piid，别按 slug 猜。

### 把大 JSON 从 SBC 拿回本地：别走 ssh stdout

- 超过约 20 KB 的 JSON 经 terminal stdout 回传会被控制字符破坏（`json.loads` 报 `Invalid control character`），重试无用。
- 可行两条：① 远端 `json.dump()` 写 `/tmp/x.json`，再 `scp root@<host>:/tmp/x.json "C:/.../x.json"`；② 远端用 `echo <base64> | base64 -d | python3 -` 执行脚本。**不要**把脚本 `json.dumps` 后塞进双引号命令——`\n` 会变字面两字符，python 直接语法错。
- 成品全量表：`C:\Users\YourUser\hermes-work\uiot\H9_全部192项属性.csv` / `.md`（siid:piid、op、读写、范围、当前值、地址来源、实体 ID）。

## operationType：I / G / IG（决定能不能单写）

- `I` = 单属性读写（如 `washerRunningMode`、`standbyTime`）。
- `G` = **组命令**，只写、设计上要成组下发（水位、转速、各段时长、云程序编号/来源、程序类别）。
- `IG` = 两者都行（`laundryCycle`、`washTemp`、`spinSpeed`、`dryCycle`）。

推论：`laundryCycle` 是 IG，所以能单独写 → **只改程序名，机器不载入该程序的参数**；而参数里的 G 型字段单独写不生效/不同步（社区 banto6 那批“云程序编号从未同步 `completed:false`”就是这类）。

## 四条写入通道（由细到粗）
1. HA 服务 `unihome.set_property`（`siid`/`piid`/`value`）→ 单属性，最常用。
2. `rt.hub.set_props(did, {(siid,piid): value, ...})` → **一次写多个属性**（dict 形式）。
3. miio 原语 `set_properties`，`params=[{"did":…,"siid":…,"piid":…,"value":…}, …]`，传输层按 `batch_size` 分块（`transports/miio_lan/_transport_miiolantransport_4_4.py`）。这是“程序 + 参数一帧下发”最直接的形态。
4. `unihome.send_command`（`did`/`method`/`params`，需 admin）→ 直接 `transport.request`，可发上面的 `set_properties`；日志判成功看返回是否 `ok`/`0`。

**本机没有 actions**：`unihome_spec/index.json` 里 `aiid` 出现 0 次、`actions` 0 次，属性模型 192 字段也无动作段 → 服务 `unihome.call_action` 对本机无用，别在那条路上花时间。

## 共享面板（洗衣/烘干同一块屏）
- 模型里**没有**“当前界面/焦点/页面”字段；`onOffStatus` 是整机开关机，`washerPowerStatus`/`dryerPowerStatus` 两筒**同步变化**（同为 on、同为 unavailable），反映整机通断，不能用来判界面。
- 没有可写的切换字段、没有 aiid → **读不到也切不了**，要切只能物理按面板的场景切换键。
- 对外说法：海尔叫「一屏智控 / 场景聚合」，属纯本地 UI，不进协议。

## 从 recorder 反推「程序 → 参数」表
1. `ssh root@192.168.1.253`，`sqlite3.connect('file:/opt/ha/config/home-assistant_v2.db?mode=ro', uri=True)`。
2. `states JOIN states_meta`，按 `last_updated_ts` 排序；时间转本地用 `datetime(ts,'unixepoch','localtime')`。
3. 取程序实体（拼音 id）的每次状态变化作为时间轴；参数实体按 **exact entity_id** 取，别按英文属性名匹配（`entity_id` 全是拼音）。
4. **事件窗口用 `(T, 下一条程序变更时刻]`，不要用固定 60~150 秒**：机器上报慢于人手点按，固定窗口会把下一个程序的参数算给上一个程序，得出“单漂洗水温 30”这种错值。
5. 每个参数取窗口内**第一个**变化值即为该程序的导入结果。
6. 只有部分参数会上报（水温、转速、材质、类别）；`rinseTimes`、`mainWashTime` 常年 `unknown`，采不到。
7. 结果立即落盘 JSON（`C:\Users\YourUser\hermes-work\uiot\haier_program_params_observed.json`）。

已确证对照（多次重复）：**单漂洗 → 水温 0℃**；本地智慧洗 → 30℃；加强洗 → 90℃ / 转速 600；羽绒 → 40℃；大物/大件洗 → 0℃。

## 同类实现的外部结论（省一次调研）
| 项目 | 与本机关系 | 结论 |
|---|---|---|
| enapt/haismart-local | 海尔本地协议（36 类/165 型） | 明文写：洗衣机程序属“组命令块”，**全网无抓包证明怎么发给非空调设备**，故保持只读 |
| Zuz666/uplus-reborn | 双筒 HWD120 本地集成 | 按筒建模（upper/lower 各一套状态），**没有面板界面字段** |
| Andre0512/pyhOn (hOn) | 欧洲云 | `startProgram` 是**带 settings 的命令**（程序 + 参数一次发）——能跑通的设计 |
| banto6/haier | 云端 + 实验性本地 uSS | 新增 `send_raw_command(attrs)` 绕过属性层；分步写程序/编号从未同步成功 |

上述共同指向：**不存在“选程序就自动导入参数”的协议能力**，要跑非默认参数必须把程序与参数作为一条指令一起下发。
