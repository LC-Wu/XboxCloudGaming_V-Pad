# V-Pad Link 架构说明

> 目标：让手机在局域网里变成 Xbox 云游戏的虚拟手柄，**电脑端零驱动、零内核组件、零管理员权限**。
> 本文记录方案取舍、浏览器实测结论、数据链路与失败模式，方便后续维护与扩展。

---

## 1. 为什么是"扩展收数据"而不是"虚拟手柄驱动"

传统手机手柄 App（Monect、DroidPad、各类"手机当手柄"工具）在电脑端都要装一层东西：

- **ViGEmBus / vJoy**：内核驱动，安装要管理员权限、要重启、会和其他手柄工具冲突；
- 或者 **DS4Windows / 手柄映射器**：用户态但要常驻、要配置、经常和反作弊打架；
- 或者 **游戏内注入 / Hook XInput**：更重，风险更高。

V-Pad 的现有形态是一个浏览器扩展，它已经在 `play.xbox.com` 的**主世界**改写了
`navigator.getGamepads()`，凭空造出一个标准 Xbox 手柄。云游戏页面读到的就是这个假手柄，
**根本不需要操作系统层面存在手柄**。

所以手机端只要把按键数据送进这个扩展即可：

```
手机浏览器（触控 UI）
      │  Wi-Fi / WebSocket
      ▼
电脑端 V-Pad Link（用户态小进程，无驱动）
      │  127.0.0.1 / WebSocket
      ▼
V-Pad 扩展 relay（内容脚本，隔离世界）
      │  window.postMessage
      ▼
V-Pad 扩展 app（主世界）
      │  改写 navigator.getGamepads()
      ▼
Edge 里的 Xbox 云游戏页面
```

这不是"模拟一个系统手柄"，而是"把输入直接注入网页的 Gamepad API"。
因此它对 **浏览器里的云游戏** 有效，对本地原生游戏无效——这是必须如实说明的边界。

---

## 2. 浏览器能力实测（Edge 158 / Chromium 158，2026-12）

方案不是拍脑袋定的，几个关键结论都做了真实浏览器验证：

| 问题 | 实测结论 | 影响 |
|---|---|---|
| 扩展 Service Worker 能不能长连 WebSocket？ | **不能**。连接建立约 3ms 后被强制断开（`ECONNABORTED`），加 `chrome.runtime.getPlatformInfo` 保活也无效 | 放弃 MV3 background 方案 |
| 内容脚本（隔离世界）能不能连 `ws://127.0.0.1`？ | **能**，双向通信稳定 | 用它做传输层 |
| 内容脚本能不能连局域网 `ws://192.168.x.x`？ | **能**，双向通信稳定 | 为"手机直连、免电脑端程序"预留 |
| 需要 `host_permissions: ["<all_urls>"]` 吗？ | **不需要**。权限全空也能连回环与局域网 | 保持扩展"零权限"卖点，安装无吓人提示 |
| 页面 CSP `default-src 'none'; connect-src 'none'` 会不会拦住？ | **不会**，内容脚本的网络请求不受页面 CSP 限制 | 不怕 xbox.com 收紧 CSP |
| 普通 HTTPS 页面能不能连 `ws://127.0.0.1`？ | Chrome 147+ 起受 Local Network Access 限制，需要权限弹窗；扩展上下文（有 host 权限时）豁免 | 网络必须放在扩展里，不能放页面脚本 |
| `world: "MAIN"` 内容脚本能与隔离世界共享同一个文件吗？ | **不能**。同一文件不会在两个世界各注入一次（按文件去重），隔离世界读不到主世界的 `window.XCM` | relay 不依赖 core.js，主世界负责校验 |
| 隔离世界里 `window.XCM` 能读到主世界挂的属性吗？ | **不能**。必须读 `globalThis.XCM`（隔离世界自己的全局） | 已在 relay 注释中标注 |

> LNA 相关背景：Chrome 142 默认开启本地网络访问限制，147 起覆盖 WebSocket；
> 扩展只要具备必要 host 权限就仍可访问本地网络。V-Pad 走"扩展内容脚本"路线，
> 避开了普通网页会遇到的权限弹窗。
> 参考：<https://developer.chrome.com/docs/modern-web-guidance/guides/security/local-network-access>

---

## 3. 组件职责

### 3.1 扩展（本仓库根目录）

| 文件 | 世界 | 职责 |
|---|---|---|
| `src/core.js` | MAIN + 纯逻辑 | 手柄对象、键位预设、远程帧校验与合并 |
| `src/app.js` | MAIN | 改写 `navigator.getGamepads()`、键鼠捕获、配置面板、消费远端手柄帧 |
| `src/relay.js` | ISOLATED | WebSocket 客户端、重连/心跳、`postMessage` 双向桥 |

- 主世界负责**最终校验**：`XCM.sanitizeRemoteFrame()` 会丢弃缺字段、含 NaN、越界的帧。
- relay 只做"形状检查"（15 个按钮 + 4 个轴），因为 Chrome 不会在隔离世界再注入一份 `core.js`。
- 键鼠与手机是"或"关系：任意一边按下都生效；摇杆值以手机模拟量为准。
- 手机数据 900ms 未更新即视为过期，按钮自动松开，避免断网后卡键。
- 状态通过 `data-vpad-relay` 属性写在 `<html>` 上，便于排查内容脚本是否生效。

### 3.2 电脑端桥接器 `bridge/`

- **零第三方依赖**，只用 Node 内置模块；自带一个精简的 RFC 6455 WebSocket 服务端（`lib/ws-server.js`）。
- 一个 HTTP 服务同时提供：
  - `/` 本机配对页（二维码、配对码、手机连接状态）；
  - `/pad` 手机手柄页面（静态资源，带 CSP）；
  - `/api/status` 本机状态 JSON；
  - `/healthz` 健康检查；
  - WebSocket：`/pad`（手机）、`/extension`（扩展，**只允许回环地址**）。
- 配对码 6 位数字，首次运行随机生成并保存在本机（`%LOCALAPPDATA%\V-Pad\link.json`），
  之后重启不变，手机可长期免配对。
- 端口默认 `47810`，可用 `--port` 改；改端口时扩展端点需要在面板里配置 `?vpad-endpoint=` 或改默认值。
- 手机连接数 1（新连接替换旧连接），扩展连接数 ≤ 24（广播给所有 frame，避免 iframe 场景丢数据）。

### 3.3 手机端 `app/`

- 纯静态 HTML/CSS/JS，由桥接器托管（`http://<PC-IP>:47810/pad`），手机浏览器直接打开，
  不需要装 APK / 上架应用商店；可"添加到主屏幕"。
- 横屏优先、Pointer Events 多点触控、`touch-action:none`、全屏 + 屏幕常亮。
  方向由用户**首次进入时选择横屏/竖屏并固定保存**（不再有 auto），
  是否做 90° CSS 旋转只取决于"当前视口方向 vs 所选方向"，不跟随手机传感器切换布局。
- 不再调用 `screen.orientation.lock`：锁屏方向会和手动切竖屏/横屏打架，是之前切来切去卡住的根源之一。
- 控件拆成 7 个可拖拽单元，用绝对定位 + 归一化坐标（相对 `.pad` 的百分比）排布。
  未自定义时，默认坐标按 `.pad` 尺寸和控件实际大小实时计算（`customModes` 标记），
  避免不同长宽比手机上互相压住；用户自定义过的方向才保存固定坐标。
- 紧凑尺寸由 `body.ui-landscape.compact-1/compact-2`、`body.ui-portrait.narrow` 控制，
  依据"所选界面方向 + 屏幕短边"判断，而不是 CSS `orientation` 媒体查询——
  竖屏视口下强制横屏时媒体查询会一直认为是竖屏，这正是之前 ABXY 压到肩键的原因。
- 强制旋转 90° 时，摇杆和布局编辑的屏幕位移都会换算回 app 本地坐标，保证摇杆跟手、拖动方向不反。
- L3/R3 在 320ms 内二次按下会切换"锁定"，锁定后持续发送 `LS/RS = 1`，再次双击解除；
  `resetInputs()`（断线、切后台、进入编辑、切方向/全屏）会清掉锁定和卡住的 pointerId，避免卡键/失灵。
- 全局 `touch-action: none` 保证摇杆拖动不会被浏览器当成页面滚动；设置抽屉改用
  Pointer Events 手动驱动 `scrollTop`，并按 `rot-cw` / `rot-ccw` 换算拖动方向，
  从文字输入框上开始拖动也可以滚动；普通横屏、强制旋转横屏和全屏下都能滑。
- 采样：`requestAnimationFrame`，有变化时最快 125Hz，按住不动时 200ms 心跳（防止扩展判过期）。
- 发送前做 3 位小数取整，单帧约 150~200 字节，60Hz 时约 10KB/s，Wi-Fi 压力可忽略。

---

## 4. 数据链路与延迟预算

```
触摸 pointerdown
  → JS 状态更新（<0.1ms）
  → 下一帧 rAF 打包发送（0~16.7ms，取决于屏幕刷新率）
  → 手机 Wi-Fi → 路由器 → PC（典型 3~10ms）
  → 桥接器解析 + 转发（<0.5ms）
  → 回环 WebSocket（<0.3ms）
  → relay 校验 + postMessage（<0.5ms）
  → 云游戏页下一帧读取 getGamepads()（0~16.7ms）
```

局域网内"手机到 PC"通常可做到 **5~15ms**，加上采样与渲染帧，端到端手感接近本地无线手柄。
真正的瓶颈是云游戏本身的串流延迟（通常 20~60ms），不是这条链路。

面板上的"延迟"是手机↔桥接器的应用层 RTT（ping/pong），用于判断 Wi-Fi 质量，
**不包含**云游戏串流延迟。

---

## 5. 安全模型

| 面 | 措施 |
|---|---|
| 手机接入 | 6 位配对码；WS 握手时校验 `?t=`；错误直接 4001 关闭 |
| 局域网其他设备 | 只能拿到 `/pad` 静态页面与 JS，拿不到配对码；`/` 与 `/api/status` 仅回环可访问 |
| 局域网冒充扩展 | `/extension` 仅接受 `127.0.0.1` / `::1` 来源 |
| 恶意网页 | 普通网页受 LNA 限制，无法直连桥接器；扩展内容脚本只匹配 xbox.com 域名 |
| 数据内容 | 只有按键与摇杆数值，不采集、不上报、不联网到第三方 |
| 扩展权限 | `permissions` / `host_permissions` 全为空 |

已知残余风险：

- 本机任意进程都能连回环端点，理论上可伪造手柄输入（本机已被攻破时意义不大）。
- 配对码是 6 位数字，局域网内可暴力枚举（每次连接失败都会断开，速度受限）。
  后续可升级为"配对码 + 设备确认"或 TLS。
- 扩展注入 Gamepad API 属于绕过站点"必须用手柄"的产品限制，存在账号合规风险，README 已如实提示。

---

## 6. 失败模式与恢复

| 场景 | 行为 |
|---|---|
| 桥接器没启动 | relay 以 0.4s→5s 退避重连；面板显示"未找到桥接器" |
| 手机锁屏/切后台 | WS 断开或心跳超时；relay 发 `reset`，扩展 900ms 内松开所有键 |
| Wi-Fi 抖动 | WS 断开后手机与扩展各自重连；配对码不变，自动恢复 |
| 桥接器重启 | 扩展 ≤5s 重连；手机 ≤5s 重连；按键状态自动清零 |
| 两台手机抢连 | 新连接替换旧连接，旧手机收到 `replaced` 提示 |
| 端口被占用 | 启动时报错并提示换端口 |
| 电脑有多个网卡 | 优先 192.168 / 10 / 172.16-31，跳过 Hyper-V / VMware / Tailscale 等虚拟网卡；配对页显示地址，选错可手动改 URL |
| 页面是全屏 | 面板会挂到全屏元素内；手机端不受影响 |

---

## 7. 测试

```bash
npm test          # core / integration / relay / bridge，共 59 项
npm run test:e2e  # 真实 Edge + 扩展 + 桥接器 + 模拟手机
```

E2E 会：

1. 生成一个匹配 `127.0.0.1` 的测试扩展副本；
2. 启动真实 `bridge/server.js`；
3. 启动 Edge（headless 或 headed）加载扩展；
4. 打开本地测试页，确认 `navigator.getGamepads()` 返回 17 按钮 / 4 轴的 Xbox 手柄；
5. 用 Node WebSocket 客户端扮演手机，发送 A / RB / RT / 左摇杆；
6. 通过 CDP 读取页面里的 Gamepad 对象，确认数值生效；
7. 发送松手帧，确认按键释放。

本机实测结果：

```
初始手柄: {"count":4,"id":"Xbox 360 Controller (XInput STANDARD GAMEPAD)","buttons":17,"axes":4}
桥接器上的扩展连接数: 1
手机输入已生效: {"a":true,"rb":true,"lx":0.5,"ly":-0.5,"rx":0.25,"ry":0,"rt":1}
松手后: {"a":false,"rb":false,"lx":0,"ly":0,"rx":0,"ry":0,"rt":0}
✅ E2E 全部通过：手机 → 桥接器 → 扩展 → Gamepad API
```

---

## 8. 后续可扩展点

- **手机直连（无电脑端程序）**：内容脚本已实测可直连 `ws://<手机IP>:<port>`。
  只要手机 App 内置一个兼容 `/extension` 协议的 WS 服务端，即可完全去掉桥接器。
- **蓝牙 HID**：Android 可作为 BLE HID 外设，Windows 自带 HID 驱动，Chrome 直接识别为标准手柄；
  这条路连扩展都不需要，但 iOS 不支持，且需要原生开发。
- **多手柄**：协议预留 `seq` / 连接维度，桥接器可扩展成 4 个手机各占一个 `index`。
- **震动回传**：改写 `vibrationActuator.playEffect`，把云游戏震动转发到手机 `navigator.vibrate`。
- **单文件 exe**：已提供内置 Node 运行时的 Windows 便携版（`tools/make_portable.ps1`，33MB zip）；
  后续可用 Node SEA 把 `app/` 作为资源嵌入单个 exe，进一步减小分发体积。
