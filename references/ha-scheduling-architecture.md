# HA 侧「到点启动指定海尔程序」完整架构

目标：用户说「17:00 启动本地智慧洗」，到点自动 按压开机 → 设程序 → 启动，并且能同时排多条（洗衣/干衣并发）。

## 三层分工

```
① 决定「何时 + 什么程序」    面板三个 helper / 一条任务自动化
② 到点 + 把程序名塞进 variables    自动化（只干这一件事）
③ 分流、开机、查忙、设程序、启动    脚本 script.haier_run_program（全部业务逻辑）
④ UniHome uSS → 海尔云 → H9
```

ESP32 舵机只在第 3 步「H9 离线」时用，是物理按电源键的兜底；设程序与启动不经 ESP32。

## 实体清单

| 用途 | 实体 | 说明 |
|---|---|---|
| 启动时刻 | `input_datetime.hai_er_qi_dong_shi_ke` | has_date + has_time |
| 程序 | `input_select.hai_er_cheng_xu` | 137 项 = 洗衣 91 + `干:` 前缀干衣 46 |
| 预约启用 | `input_boolean.hai_er_yu_yue_qi_yong` | 触发条件；脚本第 2 步自己置 off |
| 结果 | `input_text.hai_er_xi_yi_jie_guo` | 面板显示，替代坏掉的 persistent_notification |
| 主引擎 | `script.haier_run_program` | `fields.program`，`mode: queued` / `max: 10` |
| 单槽自动化 | `automation.hai_er_ding_shi_zhi_xing_cheng_xu`（id `haier_timed_program`） | 只能存一条 |
| 任务自动化 | `automation.hai_er_ren_wu_*`（id `haier_job_YYYYMMDD_HHMM_xxxxxx`） | 每条命令一个 |

## 参数传递（唯一入口）

```yaml
- action: script.turn_on
  target: {entity_id: script.haier_run_program}
  data:
    variables:
      program: "{{ states('input_select.hai_er_cheng_xu') }}"   # 键名必须等于脚本 fields 的键
```

- `variables` 是 HA 里传参的唯一途径；键名对不上不报错，脚本拿到空值后卡在分流。
- automation 本身**没有 fields**，所以「共享一个脚本 + 各带各的参数」只能靠每条自动化自己的 `variables`。
- REST 等价写法（实测 200 且参数生效）：
  ```
  POST /api/services/script/turn_on
  {"entity_id":"script.haier_run_program","variables":{"program":"智能云洗"}}
  ```
  `script.turn_on` 立即返回，脚本后台跑，调用方不必等 60 s。

## 脚本 7 步

1. 解析：`prog` = program 去掉 `干:` 前缀；`unit` = dryer 若以 `干:` 开头 或（名字不在洗衣 options 里且在干衣 options 里），否则 washer。用 options 成员判断，别维护第二张表。
2. 关掉 `input_boolean.hai_er_yu_yue_qi_yong`（单槽模式只跑一次）。
3. 离线（`sensor..._sheng_yu_dai_ji_shi_jian` 为 `unavailable/unknown`）→ **按压-判定循环**（见下面「离线分支」）→ 三轮仍不上线则写「✗ PROG/筒 舵机或机器无响应」并 stop。
4. 按筒查忙（见下表）→ 忙则写「跳过：PROG —— 洗衣机正在运行」→ stop，不碰设备。
5. 按 unit 设程序：干衣 `select..._gan_yi_ji_cheng_xu_she_ding`，洗衣 `select..._xi_yi_ji_xi_yi_cheng_xu`。
6. `delay 00:00:05` → 下发「启动」：干衣 `select..._gan_yi_ji_yun_xing_zhuang_tai`，洗衣 `select..._xi_yi_ji_xi_yi_ji_hong_gan_fang_shi`（选项值 `启动`）。
7. `delay 00:00:03` → 写「已启动：PROG（机型）时间」。

等 5 s 是因为云端要先吃掉设程序那条，连发会被覆盖。

### 按筒判忙（洗烘可并发）

| 筒 | 传感器 | 空闲值 |
|---|---|---|
| 洗衣机 | `sensor..._xi_yi_ji_xi_di_jie_duan` | `待机/未启动`、`结束` |
| 干衣机 | `sensor..._gan_yi_ji_cheng_xu_yun_xing_jie_duan` | `待机状态`、`程序结束` |

这四个字串是照海尔 App 抄的，H9 上线后要用真实值校准一次。

## 五条硬规则（违反任一条都是静默失败）

1. **必须 `script.turn_on`，不能 `action: script.haier_run_program`**。后者阻塞：HA 等脚本跑完（离线时 60 s+），期间一旦重载 trigger，整次调用被取消，结果文本和开关状态都写不进去。实测表现为「Running actions → Running script sequence → Initialized trigger」然后什么都没有。
2. **`mode: queued` + `max: 10`**。`mode: single` + `max_exceeded: silent` 在第二条命令到来时静默丢任务，与「同时下多条」直接冲突。
3. **结果写 `input_text.set_value`，不要 `persistent_notification.create`**。2026.12.x 上它返回 `[]`、无实体、无 DB 记录，纯假成功。
4. **冲突按筒判断**，看目标筒的阶段传感器即可；离线不算忙。
5. **`rest_command` 失败会打断整个脚本**：按压那跳 HTTP 超时会抛 `Timeout when calling resource …`，脚本当场 abort——后面的等待、判忙、结果写入全不执行，表现是「启用开关已关、结果栏空白、没有任何报错」。所以该动作必须写 `continue_on_error: true`；排查用 WS `trace/list`（`domain:script, item_id:haier_run_program`）看 `script_execution` 是 `finished` 还是 `error`。

## 任务型（多条并发）

```yaml
id: haier_job_20261227_0200_a1b2c3
triggers: [{trigger: time, at: "02:00:00"}]
conditions: [{condition: template, value_template: "{{ now().strftime('%Y-%m-%d') == '2026-12-27' }}"}]
actions: [{action: script.turn_on, target: {entity_id: script.haier_run_program}, data: {variables: {program: "智能云洗"}}}]
```

- 程序名写死在这条自动化里；自动化无法接收参数。
- 任务**不会自己删除**（HA 自动化无法引用自身 id 去自杀）。建任务前先 `purge_expired()` 清掉计划时刻已过的旧任务；从 id `haier_job_YYYYMMDD_HHMM` 解析时刻。
- 走行 API 建/改自动化用 `GET/POST /api/config/automation/config/{id}`，HA 自己写回 `automations.yaml` 并 reload，不用重启；先 GET 存一份 `.bak_*.json` 可回滚。

## 槽位模式（多任务的主力做法）

用户每晚组合不同（只洗 / 洗+漂 / 洗+烘+漂），**不要每次新建自动化**，用 3 个常驻槽位。实测实体 ID 是中文名转的拼音，不是英文 slug：

| 用途 | 实体 |
|---|---|
| 槽位N 时刻 | `input_datetime.hai_er_cao_wei_{N}qi_dong_shi_ke`（`has_date:false` / `has_time:true`） |
| 槽位N 程序 | `input_select.hai_er_cao_wei_{N}cheng_xu`（137 项） |
| 槽位N 启用 | `input_boolean.hai_er_cao_wei_{N}qi_yong` |
| 槽位N 自动化 | `automation.hai_er_cao_wei_{N}dao_dian_zhi_xing`（id `haier_slot{N}_run`） |

```yaml
triggers:   [{trigger: time, at: input_datetime.hai_er_cao_wei_1qi_dong_shi_ke}]
conditions: [{condition: state, entity_id: input_boolean.hai_er_cao_wei_1qi_yong, state: "on"}]
actions:
  - {action: script.turn_on, target: {entity_id: script.haier_run_program},
     data: {variables: {program: "{{ states('input_select.hai_er_cao_wei_1cheng_xu') }}"}}}
  - {action: input_boolean.turn_off, target: {entity_id: input_boolean.hai_er_cao_wei_1qi_yong}}
```

- `time` trigger 的 `at` 可直接写 `input_datetime` 实体；旧单槽自动化一直这么用，已跑通。
- 末尾 `turn_off` 自己那个开关就是一次性语义，不需要日期条件模板，也不会像 `turn_off` 拷错目标那样把别的任务一起关掉（复制 YAML 建多条时，每条必须指向自己的开关）。
- 建 helper 用 WS `input_datetime/create`（`has_date:false`、`has_time:true`、`initial:"02:00:00"`）/ `input_select/create`（`options` 直接灌现有 137 项）/ `input_boolean/create`。
- 改时间用 `input_datetime/set_datetime` + `{"time":"01:00:00"}`；只有时间的实体不吃 `datetime` 字段。
- 建完一律是 `off`，**不开就不跑**；每次报状态都要带三个开关的 on/off，别只报时间。
- 面板：`lovelace/config`（`url_path:"haier-servo"`）读 → 每槽一张 `entities` 卡（时刻/程序/启用）替换旧单槽卡 → `lovelace/config/save` 同 url_path 写回；动手前存 `.bak_lovelace_*.json`。
- 超出三个仍然走下面的「任务型」临时建、`purge_expired()` 清。

## 时区（同一台机器两种时钟）

- HA `GET /api/config` → `time_zone = Asia/Shanghai`。`input_datetime` 里填 17:00 就是北京时间 17:00，不用换算。
- X2 上的 **Hermes cron 容器是 UTC**（`docker exec hermes date` 比北京时间慢 8 h）。在那边建定时任务必须 −8 h 换算，否则晚 8 小时触发。
- `hermes cron create` 的计划参数只接受 **ISO-8601**（`2026-12-26T17:00:00`）；列表里显示的 `once at 2026-12-26 17:00` 只是回显格式，按它抄回去会报 `Invalid schedule`。
- 容器里 `--script` 只认文件名，路径固定在持久卷 `/opt/data/scripts/`（宿主机 `/root/.hermes` 的 bind mount），不是 `~/.hermes/scripts`。
- `--script` **不支持传参数**，所以每条命令都得一个独立脚本文件；这是它与「HA 一条自动化带一个变量」最实际的差别。`--no-agent` 可让任务不唤醒大模型、直接跑脚本。

### 离线分支（按压-判定-再按）

```yaml
- if: [{condition: template, value_template: "<H9 离线>"}]
  then:
    - repeat:
        count: 3
        sequence:
          - if: [{condition: template, value_template: "<H9 离线>"}]   # 已上线绝不按：同一个键再按会把开着的机器按关
            then:
              - {action: rest_command.esp32_servo_press, continue_on_error: true}
              - {wait_template: "<H9 在线>", timeout: "00:00:30", continue_on_timeout: true}
    - if: [{condition: template, value_template: "<H9 离线>"}]
      then:
        - {action: script.turn_on, target: {entity_id: script.haier_result},
           data: {variables: {line: "✗ {{ prog }}/{{ 筒 }} 舵机或机器无响应"}}}
        - {stop: "按压三轮仍未上线"}
```

- 循环里每轮都要重新判在线：只判一次会导致机器已开机时再按一下把它关掉。
- 失败文案必须与「未开机」分开：装置没通电和机器按了没反应是两种故障，混写会让人去查洗衣机。
- 代价是 轮数×(HTTP 超时 + 每轮等待)，轮数别调大；想缩短首判时间只能加探测实体（要改 yaml + 重启核心）。

## 时序参数与可模板化边界

等待时长都能做成面板可调的 `input_number`，**不用改脚本**：`delay`、`wait_template` 的 `timeout`、`repeat` 的 `count` 都接受 Jinja 模板（建个临时脚本 POST 上去再回读即可验证，验完 DELETE）：

```yaml
- delay: "{{ states('input_number.haier_settle') | int }}"
- wait_template: "{{ ... }}"
  timeout: "{{ states('input_number.haier_wait_online') | int }}"
  continue_on_timeout: true
- repeat: {count: "{{ states('input_number.haier_press_rounds') | int }}", sequence: [...]}
```

唯一不能模板化的是 `rest_command` 的 `timeout`——yaml-only，改一次要重启核心。

## 为什么定时留在 HA 而不是 Hermes

HA 容器和 Hermes 都跑在常开的 X2 上，可靠性相当；差别在可观测性与维护面：
- 留在 HA：界面可见、可一键停用、有 `last_triggered` 与追踪、日志同源、备份一起走。
- 放 Hermes cron：HA 里看不到任务、取消要经 Hermes、日志两边对不上。
- 运行在 Windows 上的 Hermes 实例**不能**承担定时（半夜关机即丢任务，且无补跑）。

两边都没有「错过后补跑」：X2 恰好在触发点重启，HA 的 time trigger 也会错过。需要补跑就另加「启动后检查是否有漏任务」的逻辑。

## 面板操作（教用户自己设）

1. 先跑 `date` 取当前时刻——长对话里早先查过的时间会过期，拿它推算“还有多少分钟”会错；然后再开 `http://192.168.1.253:8123/haier-servo`。
2. 点「海尔启动时刻」右侧铅笔 → **日期必须改成今天**、时间填目标点。改到已经过去的时刻，要明确告诉用户“今天不会再跑，从明天生效”（并核对 `last_triggered` 确认今天是否已经跑过）。
3. 程序下拉选目标项，干衣必须选带 `干:` 的。
4. **最后**打开「海尔预约启用」——顺序固定为 时间 → 程序 → 开关，避免配置途中越过整点误触发。
5. 到点后看结果栏时间戳是否为本次时刻；或 设置 → 自动化 → 追踪 看 `已触发`。
6. 取消＝把开关拨回 off，不删任何东西。

REST 等价：`input_datetime/set_datetime`（`"datetime":"YYYY-MM-DD HH:MM:SS"`）→ `input_select/select_option` → `input_boolean/turn_on`。

## 未验证部分（H9 离线时的诚实边界）

- 脚本第 5、6 步（设程序、下发启动）**从未真正跑通过**：H9 一直离线，每次都在第 3 步 stop。
- 四个「空闲」字串、以及 `启动` 选项值都要等 H9 上线实测校准。
- 舵机尚未装到洗衣机上，所有按压测试都是空转。

## 面板布局（`url_path:"haier-servo"`，masonry 视图）

- 视图类型默认 masonry：**每张顶层卡 = 整列宽**。想要「槽位卡和「按一次电源键」按钮一样宽」，就把三张 `entities` 卡**直接平铺**在 `views[0].cards` 里，顺序：槽位1 / 槽位2 / 槽位3 / button / 状态。
- ⚠ 不要把三张槽位卡包进 `horizontal-stack` 或 `grid(columns:3)`：那样每张只剩 1/3 宽，手机上看是三条窄缝——用户明确否掉了（“把三个挤在一列”）。`grid(columns:2)` 包按钮也一样，把「按一次电源键」拆出来单独成卡即可。
- 精简时删过两张卡：`紧急松开舵机`（script.haier_release_servo）与 `立即按上面的设置执行一次`（它引用的是旧单槽的 `input_select.hai_er_cheng_xu`，删掉正好避免按错）。**删 lovelace 卡不等于删脚本**，两者都还能服务调用；需要时再做一个「按槽位N跑一次」的按钮。
- 改面板一律：`lovelace/config` 读 → 先存 `bak_lovelace_*.json` → 改 → `lovelace/config/save` 同 url_path → 再读一遍回显 `cards` 确认结构。
- 三个槽位卡是 `entities` 卡（时刻 / 程序 / 启用 三行竖排），不是 three-of-one-row。

## 执行者可能是 X2 的 Hermes（QQ 机器人的入口）

- 用户长期目标：不用开 HA，qqbot 对 Hermes 说「几点启动洗衣/干衣」→ Hermes 改槽位。
- 必须核实的两个前提：① 技能在 X2（`/root/.hermes/skills/smart-home/haier-h9-washer`，容器里 `/opt/data/...`，bind mount 同一棵树）；② 容器里有可用 HA 凭据。
- 凭据检查：`docker exec hermes sh -c 'echo ${#HASS_TOKEN}'` → 为 0 就是空键，`curl $HASS_URL/api/` 返 401，此时 QQ bot 收到话也改不了。修法：在宿主 `/root/.hermes/.env` 填 `HASS_URL=http://192.168.1.253:8123` + 长期令牌。
- X2 容器 network_mode=host，可直接访问 `192.168.1.253:8123`；里面用环境变量 + `curl`，不要照搬宿主机那套 `docker exec homeassistant ...` 现签 JWT。
- 跨机同步技能的最小流程（已在 X2 验过两）：本地 `tar czf x.tgz <skill>` → `scp` 到 X2 → 解压到 `/root/.hermes/skills/<category>/` → `md5sum` 两边一致 → `docker exec hermes hermes skills list | grep <name>` 出现 `enabled`。
