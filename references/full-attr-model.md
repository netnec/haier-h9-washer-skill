全量属性模型见 `C:\Users\YourUser\.haier\attr_map_<DEVICE_ID>.json`(128 可写 + 64 只读，含每字段 desc/operationType/value/defaultValue/valueRange)。

重新拉取：`C:/Users/YourUser/AppData/Local/hermes/hermes-agent/venv/Scripts/python.exe C:/Users/YourUser/.haier/haier.py read <DEVICE_ID> --json`

只读状态字段(判断运行/余量/诊断，不可写)：washerPowerStatus/dryerPowerStatus 上电、washerRemoteCtrValid/dryerRemoteCtrValid 远程控制有无、washerDoorStatus/washerDoorLockStatus/dryerDoorStatus/dryerDoorLockStatus 门/锁、remainingTimeHH/remainingTimeMM 剩余时分、remainingMainWashTime 剩余主洗、laundryCyclePhase/dryerCyclePhase 当前阶段、laundryCycleStatus 程序运行中、washerMessage/dryerMessage 提示信息、remainingDetergentStatus/remainingSoftenerStatus/remainingDispersantStatus 洗涤剂/柔顺/助洗余量、totalWashCycle/totalWaterUsed/washerTotalElectricityUsed 累计、washerActualWeight 实测衣重、clothesRecogResult/Num 衣物识别、dirtyLevel 脏污度、各 *SysDiagResult 系统诊断、remainingResnTime 剩余预约、currentWashCycle 周期内次数。
