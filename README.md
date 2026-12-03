[README.md](https://github.com/user-attachments/files/35800093/README.md)
<a name="zh" id="zh"></a>

# V-Pad · xCloud 虚拟手柄

> **⬇️ 直接下载 / Direct download（最新版 / latest）**
>
> - **中文便携版**：[V-Pad-Link-portable.zip](https://github.com/LC-Wu/XboxCloudGaming_V-Pad/releases/latest/download/V-Pad-Link-portable.zip)（约 34MB，Windows 10/11）
> - **English portable**：[V-Pad-Link-portable-en.zip](https://github.com/LC-Wu/XboxCloudGaming_V-Pad/releases/latest/download/V-Pad-Link-portable-en.zip)（~34MB, Windows 10/11）
>
> [全部版本 / All releases](https://github.com/LC-Wu/XboxCloudGaming_V-Pad/releases) · [中文](#zh) · [English](#en)

用**键盘鼠标**，或者直接用**手机**，在 Xbox Cloud Gaming 网页版里充当一个 Xbox 手柄。

免费、无广告、无账号、无遥测；电脑端**不装驱动、不装内核组件、不需要管理员权限**。

| 模式 | 手机端 | 电脑端 | 适合 |
|---|---|---|---|
| 键鼠 | — | 浏览器扩展 | 没有手柄，用 WASD + 鼠标玩 |
| 手机 | 打开网页 / 加到主屏幕 | 浏览器扩展 + 一个用户态小程序 | 躺在沙发上玩，手感接近真手柄 |

![手机手柄](docs/images/pad.png)

<p align="center"><em>手机端：横屏、双摇杆、ABXY、肩键/扳机，局域网延迟 5~15ms</em></p>

## 简介 / Overview

### 中文

V-Pad 是一个**非官方**的虚拟 Xbox 手柄，专门解决 **Xbox Cloud Gaming 网页版**“没有手柄就进不了游戏”的问题。电脑端由一个零权限浏览器扩展和一个本地用户态桥接器组成：扩展把键盘鼠标或手机输入翻译成标准 Xbox 手柄，桥接器负责手机与电脑之间的局域网连接。手机端不用安装 App，打开网页（或添加到主屏幕）就能当手柄。

**主要优势**

- **真正免驱动**：不安装 ViGEmBus、vJoy 等内核驱动，不修改系统，不需要管理员权限；扩展只在页面内接管 `navigator.getGamepads()`。
- **手机就是手柄**：手机和电脑连同一个 Wi-Fi 即可，典型局域网延迟 5–15ms；横屏/竖屏可手动切换，不依赖手机自动旋转。
- **没有手柄也能玩**：键盘 WASD + 鼠标直接映射为标准 Xbox 手柄；键鼠和手机可以同时使用。
- **零权限、零注册、零遥测**：扩展不申请任何浏览器权限，不读取 Cookie，不上报数据；V-Pad 本身不需要账号，配对和操作数据只在局域网内传输。
- **为手机手感做的细节**：双摇杆、ABXY、肩键/扳机、方向键、View/Xbox/Menu、L3/R3 双击锁定；支持震动（取决于设备和浏览器）、全屏（浏览器支持时）、安全区适配，以及横竖屏各自保存的按钮布局与大小。
- **便携、跨平台**：Windows 10/11 便携包自带 Node.js 运行时，解压双击 `start.bat` 即可；源码可在 Windows / macOS / Linux + Node.js 18+ 运行；手机端支持现代 iOS / Android 浏览器，iPhone 可用 Safari「添加到主屏幕」。
- **免费、无广告、无额外账号**：不依赖额外的云端服务，所有功能都在本地或局域网完成。

> 适用边界：V-Pad 只对**浏览器里的云游戏**有效，不能把手机变成系统级手柄，也不适用于读取系统 XInput 的本地游戏。

### English

V-Pad is an **unofficial** virtual Xbox controller for **Xbox Cloud Gaming in the browser**. A zero-permission browser extension and a small local user-space bridge work together: the extension turns keyboard/mouse or phone input into a standard Xbox gamepad, while the bridge connects the phone to the PC over the local network. There is nothing to install on the phone—open the web page (or add it to your home screen) and play.

**Highlights**

- **Truly driver-free** — no ViGEmBus, vJoy, kernel driver, or admin rights. The extension only patches `navigator.getGamepads()` inside the page.
- **Your phone as a gamepad** — connect over the same Wi-Fi/LAN, with typical latency of 5–15 ms. Manual portrait/landscape modes work even when auto-rotate is off.
- **Keyboard and mouse fallback** — WASD + mouse are mapped to a standard Xbox pad; keyboard/mouse and phone can be used together.
- **Zero permissions, no sign-up, no telemetry** — the extension requests no browser permissions, reads no cookies, and sends no data. V-Pad itself requires no account; pairing and input stay on your LAN.
- **Built for real phone ergonomics** — dual sticks, ABXY, bumpers/triggers, D-pad, View/Xbox/Menu, and L3/R3 double-tap lock; haptics where supported, fullscreen where the browser allows it, safe-area handling, and separate custom button layouts/sizes for portrait and landscape.
- **Portable and cross-platform** — the Windows 10/11 portable build bundles Node.js; unzip and double-click `start.bat`. The source runs on Windows, macOS, and Linux with Node.js 18+. Works in modern iOS/Android browsers; on iPhone, use Safari's Add to Home Screen.
- **Free, no ads, no extra account** — no additional cloud service; everything runs locally or on your LAN.

> Scope: V-Pad works only with **cloud gaming in the browser**. It is not a system-level controller and does not work with local games that read XInput.

---

## 它解决什么问题

xCloud 跑在真实的 Xbox 主机上，而 Xbox 主机上绝大多数游戏只认手柄。微软因此把网页版的输入
限制为手柄，浏览器里没有 `gamepadconnected` 事件时游戏就会提示"请连接手柄"。

V-Pad 在页面主世界改写 `navigator.getGamepads()`，凭空造一个标准 Xbox 手柄对象，
再把键鼠 / 手机输入翻译成按钮与摇杆数据。**操作系统里根本不需要存在一个手柄**，
所以不需要 ViGEmBus、vJoy 这类内核驱动——这就是"免驱动"的来源。

```
手机网页手柄 ──Wi-Fi──▶ V-Pad Link（电脑，用户态）──127.0.0.1──▶ 浏览器扩展 ──▶ Gamepad API
```

> 边界：它只对**浏览器里的云游戏**有效。本地 3A 游戏读的是系统 XInput，V-Pad 管不到。

---

## 30 秒上手（手机模式）

### 1. 安装扩展

1. 打开 `edge://extensions`（Chrome 用 `chrome://extensions`）
2. 打开 **开发人员模式**
3. 点 **加载解压缩的扩展**，选中你解压出来的便携版文件夹（源码版则选中本文件夹）
4. 打开 <https://play.xbox.com> 并登录

需要 Edge / Chrome **111 或更高**（`content_scripts` 的 `world: "MAIN"` 从这个版本开始支持）。

### 2. 启动电脑端桥接器

**方式 A：便携版（推荐，电脑不用装 Node）**

下载 [V-Pad-Link-portable.zip](https://github.com/LC-Wu/XboxCloudGaming_V-Pad/releases/latest/download/V-Pad-Link-portable.zip)，解压到任意目录，双击 `start.bat`。
包内已经带了扩展（`manifest.json` / `src/` / `icons/`）、手机页面和 Node 运行时，
扩展安装时直接选中这个文件夹即可。

> 不要双击 `bridge\server.js`：它是 Node 脚本，Windows 默认会用“Windows Script Host”
> 打开并报 `800A03F6 无效字符`。只双击 `start.bat`（它负责调用包内的 `node.exe`）。

**方式 B：源码运行（开发用，需要 Node.js 18+）**

```bat
:: 双击 bridge\start.bat，或：
npm run link
```

首次运行如果弹出 Windows 防火墙提示，请允许「专用网络」。
启动后会自动打开配对页，显示**二维码**和 **6 位配对码**。

![配对页](docs/images/dashboard.png)

### 3. 手机扫码

1. 手机和电脑连同一个 Wi-Fi（同一网段）；
2. 用手机相机 / 浏览器扫二维码，或手动打开配对页上的「手机地址」；
3. 输入 6 位配对码，横屏握持即可开始。

> 手机页面可以「添加到主屏幕」，下次像 App 一样打开；配对码会记在本机，通常不再需要输入。

### 4. 开始游戏

在电脑上打开 `play.xbox.com` 进入游戏。扩展面板里可以看到「手机已连接」，
右上角会显示延迟。键鼠和手机可以同时用。

---

## 手机端界面

手机页面**第一次打开会先选横屏还是竖屏**，选完固定保存，不依赖系统自动旋转；
之后点顶部手机图标或设置里的「界面方向」随时切换。

![首次选择方向](docs/images/startup.png)

![扩展面板](docs/images/panel.png)

| 操作 | 说明 |
|---|---|
| 左摇杆 / 右摇杆 | 圆形限位、径向死区、轻微指数曲线，松手回中 |
| A / B / X / Y | 支持多点同时按，按下有震动反馈 |
| 方向键 | 独立四向键，不与摇杆冲突 |
| LT / RT | 按下即到底；协议已支持 0~1 模拟量 |
| LB / RB | 顶部肩键 |
| View / Xbox / Menu | 中上排 |
| L3 / R3 | 摇杆下方小按钮；**双击锁定长按**（奔跑常用），再次双击解除，单击仍是普通点按 |
| **方向切换** | **首次打开先选横屏或竖屏**，之后固定；顶部最右侧手机图标可随时切换，设置里也能改 |
| **编辑布局** | 设置第一项「编辑按键布局」：拖动控件、拖右下角绿点缩放，横竖屏各存一套 |
| 齿轮 | 配对码、震动、双击 L3/R3 锁定、左手模式、调试信息、死区、界面缩放、全屏、重连、编辑按键布局、恢复默认布局 |

- 顶栏实时显示连接状态与延迟；
- **不会自动翻转的手机也能用**：点顶部方向按钮或首次打开时的「横屏模式 / 竖屏模式」，
  界面会整体旋转 90°，不需要系统自动旋转；转反了点「翻转 180°」即可；
- 竖屏模式下肩键/扳机/系统键会出现在拇指够得着的中部，摇杆和 ABXY 留在底部；
- 锁屏 / 切后台 / 断网时，扩展会在 **900ms** 内自动松开所有按键，不会卡键。

![竖屏模式](docs/images/pad-portrait.png)

<p align="center"><em>竖屏模式：肩键/系统键集中在中部，横竖屏随时手动切换</em></p>

### 自定义按钮布局与大小

![布局编辑](docs/images/layout-edit.png)

1. 手机页面顶部齿轮 → 设置第一项「编辑按键布局」；
2. 按住任意控件拖动位置；拖它右下角的**绿色圆点**缩放（约 0.55× ~ 1.9×）；
3. 顶部工具栏可以「重置当前方向」「取消」「保存」；
4. **横屏和竖屏各存一套布局**，改横屏不影响竖屏；
5. 想还原：设置 →「恢复默认布局」。

可自由摆放的单元：左肩键组（LT/LB）、右肩键组（RB/RT）、View/Guide/Menu、方向键、左摇杆、ABXY、右摇杆。
强制横屏（界面被旋转 90°）时拖拽方向也会自动换算；左手模式会镜像布局，编辑时按未镜像坐标显示。

没有自定义过的方向，默认布局会**按你选的界面方向、屏幕短边和控件实际大小实时计算**：
竖屏视口下强制横屏也会用横屏的紧凑尺寸，不会因为长宽比不同而互相压住；
旧版本保存过的布局会在升级后自动回退到自适应默认（需要的话重新进编辑器保存即可）。

### L3 / R3 双击锁定（奔跑）

有些游戏是「长按 L3 + 方向键」奔跑，一直按着摇杆很累：

- **双击 L3**（或 R3）→ 锁定为持续按下，按钮会变成绿色并显示「锁定」；
- **再次双击** → 解除锁定；
- 单击仍然是普通点按，不影响原来的操作；
- 设置 →「双击 L3/R3 锁定」可以整体关闭这个行为；
- 断线、切后台、进布局编辑时会自动清掉锁定，避免卡键。

![L3 锁定](docs/images/l3-locked.png)

---

## 电脑端面板

按 **F9** 显示/隐藏，面板右上角是键鼠配置，新增「手机手柄 · 局域网」分区：

| 控件 | 作用 |
|---|---|
| 启用手机手柄 | 关闭后扩展不再连接桥接器 |
| 地址 / 配对码 | 桥接器自动上报，点「复制」可发到手机 |
| 打开配对页 | 在电脑浏览器打开二维码页面 |
| 重新连接 | 手动重连桥接器 |
| 延迟 | 手机↔桥接器的应用层 RTT，用于判断 Wi-Fi 质量 |

面板状态含义：

- **未找到桥接器**：桥接器没启动，或端口不是 47810；
- **等待手机**：扩展已连上电脑端，等手机连接；
- **手机已连接**：链路正常。

---

## 默认键位（键鼠模式）

| 手柄键 | 动作 / 平台（默认） | 射击 | 赛车 |
|---|---|---|---|
| A | J | 空格 | 空格 |
| B | K | C | L |
| X | U | R | K |
| Y | I | F | C |
| LB / RB | Q / E | Q / E | Q / E |
| LT / RT | 1 / 2 | 鼠标右键 / 左键 | S / W |
| 左摇杆 | WASD | WASD | A / D 转向 |
| 右摇杆 | 鼠标 | 鼠标 | 鼠标 |
| 方向键 | ↑ ↓ ← → | ↑ ↓ ← → | ↑ ↓ ← → |
| LS / RS 按下 | C / V | 左Shift / V | 左Shift / V |
| View / Menu | Tab / 回车 | Tab / 回车 | Tab / 回车 |
| Xbox 键 | H | H | H |

点某一行的 **改** 后按目标键（键盘键或鼠标左/右/中键）即可改绑；**Esc** 取消；**×** 清除绑定。
同一个键只会被一个位置占用。

**F8** 临时开关映射（浏览游戏库、输入搜索词时建议关掉），**F9** 显示/隐藏面板。

---

## 系统要求

| 部分 | 要求 |
|---|---|
| 浏览器 | Edge / Chrome 111+（`world: "MAIN"`） |
| 电脑端 | Windows 10/11；便携版无需安装任何运行时 |
| 源码运行 | Windows / macOS / Linux + Node.js 18+ |
| 手机端 | 任意现代手机浏览器（Safari / Chrome / Edge），无需安装 App |
| 网络 | 手机与电脑在同一局域网（同一 Wi-Fi，且路由器未开"访客隔离"） |

### 发布包

| 文件 | 内容 |
|---|---|
| [V-Pad-Link-portable.zip](https://github.com/LC-Wu/XboxCloudGaming_V-Pad/releases/latest/download/V-Pad-Link-portable.zip) | 中文便携版：Node 运行时 + 扩展 + 桥接器 + 手机页面 + 说明（约 34MB） |
| [V-Pad-Link-portable-en.zip](https://github.com/LC-Wu/XboxCloudGaming_V-Pad/releases/latest/download/V-Pad-Link-portable-en.zip) | English portable build：Node runtime + extension + bridge + phone page + instructions（约 34MB） |

重新生成便携版：

```powershell
powershell -ExecutionPolicy Bypass -File tools\make_portable.ps1
```

---

## 常见问题

**手机页面打不开 / 一直转圈**
地址必须是电脑的**局域网 IP**（如 `http://192.168.1.7:47810/pad`），不能用 `127.0.0.1`。
先确认手机和电脑在同一 Wi-Fi；再检查 Windows 防火墙是否放行了专用网络；公司/酒店 Wi-Fi 常开客户端隔离，会直接挡掉。

**面板显示「未找到桥接器」**
扩展只是接收端，电脑上必须有一个桥接器进程在跑。面板现在会显示它正在尝试的完整地址
（默认 `ws://127.0.0.1:47810/extension`）：
- 没启动：双击便携版的 `start.bat`，或源码版 `bridge\start.bat` / `npm run link`；
- 启动窗口一闪而过：在命令行里运行看报错，常见是端口被占用（换 `--port`，但扩展默认连 47810）；
- 刚更新过扩展：在 `edge://extensions` 点刷新，并重新打开云游戏页面（旧页面不会注入新的内容脚本）。

**手机不会自动横屏 / 界面方向不对**
第一次打开会先让你选「横屏模式 / 竖屏模式」，选完固定，不依赖手机自动旋转；
之后点顶部最右侧手机图标或设置里的「界面方向」可以改。转反了点「翻转 180°」。
从竖屏切到横屏后，右上角会短暂出现「切回竖屏」按钮（4.5 秒），手机还没转过来时也能一键撤回。

**按钮挡画面 / 想换位置或大小**
设置第一项「编辑按键布局」，拖动控件调整位置，拖右下角绿点缩放；横竖屏各存一套，点「保存」生效。
改乱了点「重置」，或设置 →「恢复默认布局」。

**横屏时设置面板滑不动**
已改成**应用内拖动滚动**（不再依赖浏览器原生滚动）：
在抽屉里上下拖动；如果界面被旋转了 90°（强制横屏），左右拖动；从输入框、文字、按钮上开始拖也可以，
轻点按钮/开关仍正常；滑块和下拉框上不会触发滚动。
全屏状态下同样可用。刷新一次手机页面即可生效（看到版本号 `1.2.0-layout5` 就是新页面）。

**控件位置看起来重叠 / 错位**
默认布局现在按屏幕尺寸与控件实际大小实时计算，不同长宽比的手机不会互相压住；
如果之前保存过旧版布局，升级后会先回到自适应默认。仍不满意：设置 →「恢复默认布局」。

**全屏后按键压到刘海 / 右摇杆发涩 / 设置栏滑不动**
全屏会把页面铺到前摄挖孔和系统手势条下面。新版会按当前横竖屏把安全距离换到正确的一侧：
强制横屏时，刘海那一侧对应的是"左"、手势条对应的是"右"，不会再错加到上下边。
刷新手机页面后看到版本号 `1.2.0-layout5` 即已生效；如果仍有遮挡，可在设置里把「界面缩放」调到 95% 左右。

**把这个工具发给别人，要注意什么？**
只发 `V-Pad-1.2.0.zip`（扩展）对方一定会看到「未找到桥接器」——扩展不含桥接器。
请发 `V-Pad-Link-portable.zip`，让对方按「解压 → 加载扩展 → 双击 start.bat → 扫码」操作；
或者等 v1.2 的手机直连 / 蓝牙 HID 版本，那条路不需要电脑端程序。

**手机显示「配对码不正确」**
配对码在电脑配对页上，6 位数字；如果桥接器用 `--token` 指定过，以启动日志为准。
手机右上角「更换配对码」可以重新输入。

**手机显示「已被另一台手机替换连接」**
同一时刻只支持一台手机；新连接会顶掉旧连接。旧手机会停止自动重连，点「重新连接」可抢回。

**按键卡住 / 松开没反应**
正常链路下不会：手机数据 900ms 未更新，扩展会自动松开所有远程按键。
如果还卡，切一下云游戏页面或按 F8 再开。

**延迟显示 20ms 以上**
看 Wi-Fi：优先 5GHz；远离微波炉/蓝牙音箱；关掉手机省电模式。
电脑端如果同时有大流量下载，也会影响。

**手机锁屏后断连**
浏览器在锁屏/后台会挂起 WebSocket。回到前台会自动重连。
原生 App（前台服务、锁屏保活）在路线图 v1.2。

**iPhone 上不全屏**
iOS Safari 对元素全屏支持有限，按钮可能无效；可以「添加到主屏幕」后从主屏幕打开，
或直接横屏使用。局域网 Wi-Fi 模式在 iOS 上可用，蓝牙 HID 模式 iOS 不支持。

**游戏里还是提示"未连接控制器"**
看面板状态是否「运行中」。若显示「当前页面未启用」，检查域名 / 路径是否为云游戏页；
刷新一次页面（扩展必须在页面脚本之前注入）。

**鼠标视角一顿一顿**
把灵敏度降到 10 以下，或换「方向键控制」模式。

**全屏后看不到面板**
面板会自动挂到全屏元素里，再按一次 F9。

**改了键位后想撤销**
点「恢复默认」回到动作预设。

---

## 已知限制

- **只在网页版生效**。Xbox PC 应用通过系统 XInput 读手柄，浏览器扩展管不到；
  那种场景需要 ViGEmBus 这类内核驱动方案（或者用路线图里的蓝牙 HID 模式）。
- **手机端目前是网页**，所以：不能后台锁屏保活、没有原生震动强度控制、不能模拟蓝牙 HID。
  原生壳与蓝牙模式在 v1.2 / v1.3。
- **一次只支持一台手机**（多手柄在 v2.0）。
- **扳机目前是数字按压**；协议已经支持 0~1 模拟量，滑动手势在 v1.1。
- **布局自定义以控件组为单位**（ABXY、方向键、摇杆、肩键组等），组内单个字母/方向键不单独拖动。
- **摇杆没有力反馈 / 自适应扳机**。
- 没有震动回传（云游戏的震动还到不了手机），规划中。
- 电脑端源码运行需要 Node.js 18+；便携版已内置 Node 运行时，用户无需安装。
- 手机端全屏、横屏锁定在 iOS 上受系统限制。

---

## 技术原理

```
manifest.json
  ├─ content_scripts #1  world: "MAIN"     src/core.js + src/app.js
  │     改写 Gamepad API、键鼠捕获、面板、远程帧校验
  └─ content_scripts #2  (默认隔离世界)    src/relay.js
        WebSocket 客户端（连 127.0.0.1:47810），postMessage 交给主世界

bridge/server.js   零依赖 HTTP + WebSocket
  ├─ /            本机配对页（二维码 / 配对码 / 状态）
  ├─ /pad         手机手柄页面（CSP、无外链）
  ├─ /api/status  本机状态 JSON（仅回环）
  ├─ ws /pad      手机（6 位配对码）
  └─ ws /extension 扩展（仅回环）
```

几个关键点：

1. **必须 `world: "MAIN"`**。普通内容脚本跑在隔离世界，改的是另一个 `navigator` 副本，
   页面看不到；只有主世界改写才生效。
2. **网络必须放在内容脚本，不能放 Service Worker**。实测 Edge 158 的 MV3 Service Worker
   里 WebSocket 会在 3ms 内被强制断开；内容脚本连回环/局域网都稳定，且不需要 host 权限、
   不受页面 CSP 影响、不触发本地网络权限弹窗。
3. **同一文件不会在两个世界各注入一次**（Chrome 按文件去重）。所以 relay 不依赖 `core.js`，
   主世界负责最终帧校验。
4. **同时改 `Navigator.prototype` 和实例**，兼容 `navigator.getGamepads()` 与
   `Navigator.prototype.getGamepads.call(navigator)`。
5. **用 `event.code` 而不是 `event.key`**，不受输入法、大小写、键盘布局影响。
6. **手机输入是"或"关系**：键鼠与手机任意一边按下都生效；摇杆以手机的模拟量为准。
7. **900ms 过期 + reset 双保险**：手机断网/锁屏时不会卡键。

更细的实测结论、失败模式、协议字段见：

- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
- [docs/PROTOCOL.md](docs/PROTOCOL.md)
- [docs/PRODUCT.md](docs/PRODUCT.md)（路线图：原生 App、蓝牙 HID、手机直连）

---

## 开发与测试

```bash
npm test          # core / integration / relay / bridge，共 60 项
npm run test:e2e  # 真实 Edge + 扩展 + 桥接器 + 模拟手机
npm run link      # 启动桥接器
```

- `test/core.test.js`（28 项）：手柄结构、映射、预设、远程帧校验与合并；
- `test/integration.test.js`（11 项）：用 `vm` 加载 `app.js`，验证 `getGamepads` 改写、
  `/play` 判定、F8 开关、配置持久化、非 Xbox 域名不注入；
- `test/relay.test.js`（12 项）：连接、握手、帧转发、断线 reset、配置切换；
- `test/bridge.test.js`（9 项）：静态资源、配对页、状态 API、错误配对码、完整转发链路、
  ECONNRESET 回归；
- `test/e2e/run.js`：真实浏览器端到端，验证"手机 → 桥接器 → 扩展 → Gamepad API"全链路。

E2E 需要本机安装 Edge（或设置 `VPAD_EDGE` 指向 Chromium 内核浏览器）。它会自动生成一个
匹配 `127.0.0.1` 的测试扩展副本，不会动你的正式扩展。

图标由 `tools/make_icons.py` 用 Pillow 绘制，无第三方素材。

### 目录

```
V-Pad/
├── manifest.json          扩展清单（v1.2.0，零权限）
├── src/
│   ├── core.js            纯逻辑：手柄对象、预设、远程帧校验/合并
│   ├── app.js             主世界：Gamepad 改写、键鼠、面板
│   └── relay.js           隔离世界：WebSocket 传输
├── bridge/
│   ├── server.js          零依赖 HTTP + WS + 配对
│   ├── lib/ws-server.js   精简 RFC 6455 服务端
│   └── start.bat          Windows 启动器
├── app/                   手机手柄页面（桥接器托管）
│   ├── index.html
│   ├── app.css
│   ├── app.js
│   ├── manifest.webmanifest
│   └── icon.svg
├── vendor/qrcode.js       MIT，二维码生成（配对页使用）
├── docs/
│   ├── ARCHITECTURE.md    架构与浏览器实测结论
│   ├── PROTOCOL.md        WebSocket 协议
│   ├── PRODUCT.md         产品方案与路线图
│   └── images/            截图
├── test/                  core / integration / relay / bridge / e2e
├── tools/                 图标生成、预览、便携版打包
└── release/               打包产物（不在仓库中，见 Releases）
```

---

## 安全与合规

- 扩展 **不申请任何权限**（没有 `permissions` / `host_permissions`），不联网、不读 cookie、不上报数据；
- 只匹配 `https://play.xbox.com/*`、`https://www.xbox.com/*`、`https://xbox.com/*`
  （`www.xbox.com` 仅 `/play` 路径生效）；
- 桥接器只监听局域网，配对需要 6 位配对码；`/extension` 只接受本机回环连接；
- 手机页面无外链、无第三方统计；CSP 限制为仅加载自身资源；
- 所有功能在局域网内完成，不经过任何服务器。

**风险提示**：伪造 Gamepad API 属于绕过站点"必须用手柄"的产品限制，可能触及 Xbox 服务条款。
单机自用风险很低；联机竞技场景可能被视为不公平输入方式。请自行判断，风险自负。
另外全平台手柄价格不高，能买硬件的话原生体验仍然最好。

---

## 路线图

| 版本 | 内容 |
|---|---|
| v1.0 | 当前：扩展 1.2 + 桥接器 + 手机网页手柄 + 端到端测试 |
| v1.1 | 单文件 exe、mDNS 发现、震动回传、扳机滑动手势、布局预设 |
| v1.2 | Android 原生壳（前台服务/保活）、手机直连（电脑端零程序） |
| v1.3 | 蓝牙 HID 模式（Android，系统级手柄，iOS 不支持） |
| v2.0 | 多手机、4 手柄、WebRTC 跨网络 |

参考项目：[Alexprox7/OpenGamepad](https://github.com/Alexprox7/OpenGamepad)（手机手柄的产品形态与 UI 思路）。
V-Pad 的差异点是"电脑端零驱动 + 免安装 + 零权限扩展"，专注浏览器云游戏。

---

## 免责声明

本项目为个人学习用途的非官方工具，与 Microsoft / Xbox 无任何关联。
Xbox、Xbox Cloud Gaming 等名称与标识归 Microsoft 所有。

---

<a name="en" id="en"></a>
## English

**English documentation.** This section mirrors the Chinese documentation above; the Chinese section is the primary reference. Screenshots and download links are shared.

[中文](#zh) · [English](#en)

### The problem it solves

Xbox Cloud Gaming runs on real Xbox consoles, and most games only accept a controller. The web player therefore expects a gamepad; without one, the game shows “connect a controller.”

V-Pad patches `navigator.getGamepads()` in the page's main world and creates a standard Xbox gamepad object. Keyboard/mouse or phone input is translated into buttons and stick values. No gamepad needs to exist in the operating system, so no ViGEmBus/vJoy kernel driver is required.

```text
Phone web gamepad --Wi-Fi--> V-Pad Link bridge (PC, user space) --127.0.0.1--> browser extension --> Gamepad API
```

> Scope: browser-based cloud gaming only. Local games that read XInput directly are not supported.

### Quick start

1. Download the portable zip from the top of this page and unzip it anywhere.
2. In Edge open `edge://extensions` (Chrome: `chrome://extensions`), enable **Developer mode**, click **Load unpacked**, and select the extracted folder (the one containing `manifest.json`).
3. Double-click `start.bat`. Allow **Private networks** if Windows Firewall asks. The pairing page opens with a QR code and a 6-digit code.
4. Open `https://play.xbox.com` and sign in.
5. Put the phone on the same Wi-Fi. Scan the QR code or open the **Phone URL**, then enter the pairing code.
6. Hold the phone in landscape and play. The extension panel (F9) should show **Phone connected**.

> Do not double-click `bridge\server.js`. Windows may open `.js` with Windows Script Host and report `800A03F6 Invalid character`; use `start.bat`, which calls the bundled `node.exe`.

### Phone controls

| Control | Notes |
|---|---|
| Left / right stick | Circular gate, radial dead zone, light response curve; recenters on release |
| A / B / X / Y | Multi-touch friendly; vibration on supported Android browsers |
| D-pad | Independent four-way buttons |
| LT / RT | Digital press by default; the protocol supports 0–1 analog values |
| LB / RB | Shoulder buttons |
| View / Guide / Menu | Center system row; Guide uses the Xbox sphere mark |
| L3 / R3 | Small buttons under the sticks; **double-tap to lock** a held press, double-tap again to release |
| Settings (gear) | Pairing code, vibration, L3/R3 lock, left-handed mode, orientation, dead zone, UI scale, fullscreen, reconnect, layout editor, reset layout |

**Orientation and fullscreen.** The first time the phone page opens, choose **Landscape** or **Portrait**. The choice is saved and the layout does **not** follow auto-rotation. Change it later with the top-right phone icon or **Settings → Interface orientation**.

The interface rotates itself 90° when the chosen orientation differs from the browser viewport, so it works on phones with rotation lock. If the direction is inverted, use **Flip 180°**. After switching portrait → landscape, a **Switch back to portrait** button appears at the viewport top-right for 4.5 seconds.

The in-page fullscreen button works on most Android browsers. On iPhone Safari the Fullscreen API is limited; use **Add to Home Screen** instead.

**Settings drawer.** The drawer uses app-driven drag scrolling because the game area locks browser touch gestures:

- Normal landscape: drag up/down. Rotated interface: drag left/right.
- A drag may start on an input, text, or button; a tap still works.
- Sliders and drop-downs do not trigger scrolling; it also works in fullscreen.

**Custom layout.** Open **Settings → Edit button layout**. Drag a control to move it; drag the green dot at its bottom-right to resize (about 0.55×–1.9×). Press **Save** to apply. Landscape and portrait layouts are stored separately. **Reset** discards the edit; **Settings → Reset default layout** restores both.

**L3/R3 double-tap lock.** Double-tap **L3** or **R3** to lock it as held. This is useful for sprinting while using the D-pad. Double-tap again to release; a single tap remains a normal press. It can be disabled in Settings.

### Desktop panel

Press **F9** to show/hide the panel. The right side contains keyboard/mouse settings and a **Phone gamepad · LAN** section.

| Control | Effect |
|---|---|
| Enable phone gamepad | When off, the extension stops connecting to the bridge |
| Address / pairing code | Reported by the bridge; **Copy** sends it to the phone |
| Open pairing page | Opens the QR pairing page in the PC browser |
| Reconnect | Reconnects to the bridge manually |
| Latency | Application-level RTT between phone and bridge, useful for Wi-Fi quality |

Panel states:

- **Bridge not found** — the bridge is not running, or it is not on port 47810.
- **Waiting for phone** — the extension is connected to the PC; the phone is not connected yet.
- **Phone connected** — the link is working.

### Default keyboard mapping

| Gamepad | Action / Platform (default) | Shooter | Racing |
|---|---|---|---|
| A | J | Space | Space |
| B | K | C | L |
| X | U | R | K |
| Y | I | F | C |
| LB / RB | Q / E | Q / E | Q / E |
| LT / RT | 1 / 2 | Right mouse / Left mouse | S / W |
| Left stick | WASD | WASD | A / D steer |
| Right stick | Mouse | Mouse | Mouse |
| D-pad | Arrow keys | Arrow keys | Arrow keys |
| LS / RS click | C / V | Left Shift / V | Left Shift / V |
| View / Menu | Tab / Enter | Tab / Enter | Tab / Enter |
| Xbox button | H | H | H |

Click **Change** on a row, then press the target key (keyboard key or left/right/middle mouse button). **Esc** cancels; **×** clears the binding. A key can be bound to only one action.

**F8** temporarily toggles mapping (turn it off when browsing the library or typing in search). **F9** shows/hides the panel.

### Requirements and packages

| Part | Requirement |
|---|---|
| Browser | Edge / Chrome 111+ (`world: "MAIN"`) |
| PC (portable) | Windows 10/11; no runtime installation needed |
| PC (source) | Windows / macOS / Linux + Node.js 18+ |
| Phone | Any modern mobile browser (Safari / Chrome / Edge); no app install |
| Network | Phone and PC on the same LAN/Wi-Fi; guest/client isolation must be off |

| Package | Contents |
|---|---|
| [V-Pad-Link-portable.zip](https://github.com/LC-Wu/XboxCloudGaming_V-Pad/releases/latest/download/V-Pad-Link-portable.zip) | Chinese portable build: Node runtime + extension + bridge + phone page + manual (~34MB) |
| [V-Pad-Link-portable-en.zip](https://github.com/LC-Wu/XboxCloudGaming_V-Pad/releases/latest/download/V-Pad-Link-portable-en.zip) | English portable build: same contents, English UI/docs (~34MB) |

Rebuild the portable package:

```powershell
powershell -ExecutionPolicy Bypass -File tools\make_portable.ps1
```

### Troubleshooting

- **Phone page does not open / keeps loading:** use the PC's LAN IP (for example `http://192.168.1.7:47810/pad`), not `127.0.0.1`. Confirm both devices are on the same Wi-Fi, allow **Private networks** in Windows Firewall, and avoid guest/hotel Wi-Fi with client isolation.
- **Panel says “Bridge not found”:** start `start.bat`; check that port 47810 is free; refresh the extension at `edge://extensions` and reopen the Xbox page.
- **Wrong orientation:** choose landscape/portrait on first open; change it with the top-right phone icon or Settings → Interface orientation; use **Flip 180°** if inverted. Portrait → landscape shows a 4.5-second **Switch back to portrait** button.
- **Buttons cover the screen / wrong position:** Settings → **Edit button layout**; drag and resize, then Save. Use **Reset** or **Reset default layout** to start over.
- **Settings drawer will not scroll:** drag inside the drawer. If the UI is rotated 90°, drag left/right. Drags can start on inputs, text, or buttons; sliders and drop-downs do not scroll.
- **Controls overlap:** the default layout is computed from screen size; reset the layout if an old saved layout is in use. Adjust **UI scale** to ~95% if needed.
- **Safe-area or fullscreen issues:** the layout maps safe-area insets to the correct edge under rotation. Refresh the phone page; if controls are still clipped, set UI scale to ~95%.
- **“Pairing code incorrect”:** use the 6-digit code on the bridge pairing page. If the bridge was started with `--token`, use the code from the console.
- **“Another phone replaced this connection”:** only one phone can be connected at a time. The newest connection wins; use **Reconnect** on the phone you want.
- **Buttons feel stuck:** the extension releases all remote buttons after 900 ms without a phone frame. If it persists, switch away from the Xbox page and back, or press **F8** twice; check Wi-Fi stability.
- **High latency:** prefer 5 GHz Wi-Fi, use Ethernet for the PC when possible, and close bandwidth-heavy tabs/downloads. Occasional 20–40 ms on Wi-Fi is normal.
- **Phone disconnects when locked:** browsers suspend WebSockets in the background; returning to the foreground reconnects. A native app with a foreground service is on the roadmap.
- **Game still says “no controller”:** check the panel state, confirm the domain/path is the cloud gaming page, and reload the page so the extension injects before the page scripts.
- **Mouse look stutters:** lower sensitivity below 10 or switch to D-pad control mode.
- **Panel invisible in fullscreen:** the panel attaches to the fullscreen element; press **F9** again.
- **Undo rebinding:** click **Reset** to return to the Action preset.

### iPhone / iPad

- Use **Safari**. Add the page to the Home Screen (**Share → Add to Home Screen**) for a fullscreen-like experience; the in-page Fullscreen API is limited on iPhone.
- iOS does not support the Vibration API, so vibration feedback is unavailable. Buttons and sticks work normally.
- If iOS asks for **Local Network** permission, allow it.
- Newer iOS supports the Wake Lock API; on older versions set Auto-Lock to Never while playing.
- The phone page is a normal web app; no App Store install is required.

### Known limitations

- **Browser cloud gaming only.** The Xbox PC app reads XInput directly; a browser extension cannot patch it. That case needs a kernel driver such as ViGEmBus, or the planned Bluetooth HID mode.
- **The phone client is a web page.** It cannot keep a WebSocket alive while locked/backgrounded, has no native vibration-intensity control, and cannot emulate Bluetooth HID. A native shell and Bluetooth mode are planned for v1.2/v1.3.
- **One phone at a time.** Multi-phone/four-gamepad support is planned for v2.0.
- **Triggers are digital by default.** The protocol already supports 0–1 analog values; trigger-slide gestures are planned.
- **Layout editing works on control groups** (ABXY, D-pad, sticks, shoulder group, etc.); individual letters/directions inside a group cannot be dragged separately.
- **No force feedback or adaptive triggers.**
- **No vibration passthrough** from the cloud game to the phone yet.
- **Source needs Node.js 18+.** The Windows portable build bundles Node, so end users do not install it.
- **iOS limits fullscreen and orientation lock.**

### How it works

```text
Xbox Cloud Gaming page (Edge/Chrome)
  └─ content script #1 (MAIN world)  patches Gamepad API, keyboard/mouse, panel
       ▲ postMessage
  └─ content script #2 (isolated)   WebSocket relay
       ▲ ws://127.0.0.1:47810/extension
  V-Pad Link bridge (Node.js, user space)
       ▲ ws://<PC-LAN-IP>:47810/pad?t=<token>
  Phone browser (PWA served at /pad)
```

Key points:

1. **`world: "MAIN"` is required.** An ordinary content script runs in an isolated world with a different `navigator`; only a main-world patch is visible to the page.
2. **The WebSocket lives in a content script, not a Service Worker.** In testing, Edge 158 forcibly closed MV3 Service Worker WebSockets within 3 ms; content scripts are stable for loopback/LAN, need no host permission, are not affected by page CSP, and do not trigger a local-network permission prompt.
3. **The same file is not injected into both worlds** (Chrome de-duplicates by file). The relay therefore does not depend on `core.js`; the main world performs final frame validation.
4. **Patch both `Navigator.prototype` and the instance**, covering `navigator.getGamepads()` and `Navigator.prototype.getGamepads.call(navigator)`.
5. **Use `event.code`, not `event.key`**, so input methods, case, and keyboard layout do not matter.
6. **Phone and keyboard/mouse are OR-ed.** Either side can press; stick values come from the phone when it is active.
7. **900 ms expiry plus reset** prevents stuck buttons when the phone loses Wi-Fi or is locked.

More detail (Chinese docs): [Architecture](docs/ARCHITECTURE.md) · [Protocol](docs/PROTOCOL.md) · [Product](docs/PRODUCT.md).

### Development and tests

Requirements: Node.js 18+ (Node 24 recommended) and Edge/Chrome 111+.

```bash
npm test          # core / integration / relay / bridge, 60 tests
npm run test:e2e  # real Edge + extension + bridge + simulated phone
npm run link      # start the bridge
```

- `test/core.test.js` (28): gamepad shape, mapping, presets, remote-frame validation/merge.
- `test/integration.test.js` (11): loads `app.js` in `vm`, verifies `getGamepads` patch, `/play` detection, F8 toggle, config persistence, and no injection on non-Xbox domains.
- `test/relay.test.js` (12): connect, handshake, frame forwarding, disconnect reset, config switching.
- `test/bridge.test.js` (9): static assets, pairing page, status API, wrong pairing code, full forwarding path, ECONNRESET regression.
- `test/e2e/run.js`: real browser end-to-end path from phone → bridge → extension → Gamepad API.

E2E needs Edge installed (or `VPAD_EDGE` pointing to a Chromium-based browser). It creates a test extension copy matching `127.0.0.1` and does not touch your normal extension. Icons are drawn by `tools/make_icons.py` with Pillow; no third-party artwork is used.

Source layout:

```text
manifest.json              Extension manifest (MV3, zero permissions)
src/core.js                Pure logic: gamepad object, presets, remote frame validation
src/app.js                 Main world: Gamepad patch, keyboard/mouse, panel
src/relay.js               Isolated world: WebSocket transport
bridge/server.js           Zero-dependency HTTP + WS + pairing
bridge/lib/ws-server.js    Minimal RFC 6455 server
app/                       Phone gamepad page (served by the bridge)
vendor/qrcode.js           MIT QR rendering
docs/                      Architecture, protocol, product, screenshots
test/                      core / integration / relay / bridge / e2e
tools/                     Icons, previews, portable build
release/                   Build artifacts (not in the repo; see Releases)
```

### Security and compliance

- The extension requests **zero permissions** (no `permissions` / `host_permissions`), makes no external requests, reads no cookies, and sends no telemetry.
- It matches only `https://play.xbox.com/*`, `https://www.xbox.com/*`, and `https://xbox.com/*` (`www.xbox.com` only on `/play`).
- The bridge listens on the LAN; pairing requires a 6-digit code; `/extension` accepts only loopback connections.
- The phone page has no external links or third-party analytics; CSP allows only its own resources.
- Everything runs locally or on your LAN. Do not port-forward port 47810 to the internet.
- The pairing token is stored locally in `%LOCALAPPDATA%\V-Pad\link.json`; do not share that file.
- Only run builds you trust: the extension injects code into the Xbox page, and the bridge accepts input from your LAN.

**Risk notice:** faking the Gamepad API bypasses the site's “controller required” product restriction and may conflict with Xbox's terms of service. Solo use is low risk; competitive multiplayer may consider it an unfair input method. Use at your own risk. A real hardware controller remains the best experience when available.

### Roadmap

| Version | Content |
|---|---|
| v1.0 | Current: extension 1.2 + bridge + phone web gamepad + end-to-end tests |
| v1.1 | Single-file exe, mDNS discovery, vibration passthrough, trigger-slide gestures, layout presets |
| v1.2 | Native Android shell (foreground service/keep-alive), phone-direct mode (no PC program) |
| v1.3 | Bluetooth HID mode (Android system-level gamepad; iOS unsupported) |
| v2.0 | Multiple phones, four gamepads, WebRTC across networks |

Reference: [Alexprox7/OpenGamepad](https://github.com/Alexprox7/OpenGamepad) for the phone-gamepad form factor and UI inspiration. V-Pad's difference is **zero PC driver + no installation + zero-permission extension**, focused on browser cloud gaming.

### Disclaimer

This is an unofficial personal/educational project. It is not affiliated with Microsoft or Xbox. Xbox, Xbox Cloud Gaming, and related names and marks belong to Microsoft. Faking the Gamepad API may conflict with Xbox's terms of service; use at your own risk. A real hardware controller remains the best experience when available.
