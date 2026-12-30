# MuMu 里钩智家 App（frida 16.7.19 x86_64）— 命令与脚本结构

目标：在 MuMu 模拟器内钩 `com.haier.uhome.uplus`，抽 `localKey` 或读写 uSDK。

## 0. 环境前提（一次做好）

```bash
# 实例（Android 12 最稳；Android 15 镜像会坏回 errcode -202 vm not ready）
MuMuManager.exe create -n 1 -ver 12
MuMuManager.exe setting -v 3 -k root_permission -val true
MuMuManager.exe control -v 3 launch
MuMuManager.exe adb -v 3 connect            # 端口 = 16384 + 32×实例号
adb -s 127.0.0.1:16480 shell "su -c id"     # 确认 root

# frida-server：必须 16.x + android-x86_64；推上去先验版本号
adb -s 127.0.0.1:16480 push frida-server-16.7.19-x64 /data/local/tmp/fs16
adb -s 127.0.0.1:16480 shell "su -c 'chmod 755 /data/local/tmp/fs16'"
adb -s 127.0.0.1:16480 shell "su -c '/data/local/tmp/fs16 --version'"   # 必须回 16.7.19

# 起服务（前台 nohup / timeout 都会静默退出，用脚本 + & 才行）
cat > start16.sh <<'EOF'
#!/system/bin/sh
cd /data/local/tmp
./fs16 -l 0.0.0.0:27042 &
sleep 3
ps -A | grep fs16
netstat -ltn 2>/dev/null | grep 27042
EOF
adb push start16.sh /data/local/tmp/ && adb shell "su -c 'sh /data/local/tmp/start16.sh'"
adb forward tcp:27042 tcp:27042
```

PC 侧：Hermes venv 里的 `frida==16.7.19`；`frida.get_device_manager().add_remote_device("127.0.0.1:27042")`。

## 1. 找进程：名字是本地化的

```python
for p in dev.enumerate_processes():
    if p.name == "com.haier.uhome.uplus" or "海尔智家" in p.name:
        pid = p.pid
```

主进程显示为 `海尔智家`；只有 `com.haier.uhome.uplus:tools` 用包名。只按包名精确匹配会「找不到进程」。

## 2. 观察 App 而不装钩子：logcat 是首选

```bash
P=$(adb shell pidof com.haier.uhome.uplus)
adb logcat -d -v brief | grep -aE "\b$P\b" | tail -40
adb logcat -d -v brief | grep -a ReceiveEngineImpl | tail -8 | cut -c1-320
```

- `D/ReceiveEngineImpl` → `signRequestForSignRequest`：完整 url / method / headers（appId、appKey、clientId、uniqueDeviceId、timestamp、signType）/ body。
- 紧跟的 `gioTrackWithVariable`：`result` + `retCode`（`00000` = 成功）。
- 判断“按钮有没有被触发”就靠它：没有新请求行 = 没触发；有请求且 retCode 00000 = 触发且成功。
- 登录页是 TBS WebView（`com.tencent.tbs.core.webkit.WebView`），`uiautomator dump` 只返回一个空的全屏节点，看不到控件；`screencap` 在 MuMu 上产 0 字节/黑图。取证优先级：logcat > uiautomator > 截图。

## 3. 钩子脚本结构（`frida/hook5.py` 这段实测可用）

顺序：**先让用户过完同意页并登录成功，再挂钩**——key 是进设备详情页那一刻才请求的，晚挂来得及；早挂正好卡在用户必须点按钮的时机。

```javascript
Java.perform(function () {
  // a) 接口方法（首选钩点）
  var I = Java.use("com.haier.uhome.usdk.base.api.IGetLocalKeyCallback");
  I.onDeviceLocalKeyGet.overloads.forEach(function (ov) {
    ov.implementation = function () {
      send({HIT: "iface", args: [String(arguments[0]), String(arguments[1])]});
      return ov.apply(this, arguments);
    };
  });

  // b) 按名过滤类（便宜）——实测只命中接口本身，实现类不在已加载列表里
  var cand = Java.enumerateLoadedClassesSync().filter(function (n) {
    var l = n.toLowerCase();
    return l.indexOf("localkey") >= 0 || l.indexOf("getkey") >= 0;
  });

  // c) native 符号：别硬猜 libOSDK.so，先枚举模块名再找含 localkey 的导出
  Process.enumerateModules().forEach(function (m) {
    var hits = m.enumerateExports().filter(function (e) {
      return e.name && e.name.toLowerCase().indexOf("localkey") >= 0;
    });
    if (hits.length) send({module: m.name, exports: hits.map(function (h) { return h.name; })});
  });

  // d) 兜底：找实现接口的活对象，拿到真实实现类名再钩它
  setTimeout(function () {
    Java.perform(function () {
      var found = [];
      Java.choose("com.haier.uhome.usdk.base.api.IGetLocalKeyCallback", {
        onMatch: function (o) { found.push(o.getClass().getName()); },
        onComplete: function () { send({live_impls: found}); }
      });
    });
  }, 20000);
});
```

`live_impls` 为空说明此刻没有活动的设备会话（还没进设备页）——先让用户进页面，再重试 `Java.choose`。

## 4. 绝对不要同步扫全量类

`Java.enumerateLoadedClassesSync()` + 逐类 `Java.use` 扫 2.6 万类：
- 在 `Java.perform` 里同步跑 → `script.load()` 直接 `frida.TransportError: timeout was reached`，钩子根本没装上；
- 即便放到 `setInterval` 里但每轮同步扫完 → `load()` 会返回，但 App 主线程被拖死，表现为**停在「温馨提示」页点「同意」毫无反应**。

正确做法：每 tick 只处理 ~1200 类、用 `setInterval` 让出，或干脆按类名过滤后再 `Java.use`。

## 5. 进程被带病钩子污染后的复位

上一次 session 崩掉后残留的 trampoline 会让后续每次 `load()` 都超时。复位步骤：

```bash
adb shell "am force-stop com.haier.uhome.uplus"
adb shell "monkey -p com.haier.uhome.uplus -c android.intent.category.LAUNCHER 1"
```

干净进程才清得掉残留；代价是用户要重新登录（先跟用户说）。
