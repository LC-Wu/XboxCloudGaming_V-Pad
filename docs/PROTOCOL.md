# V-Pad Link 通信协议（v1）

> 用于连接手机手柄、电脑端桥接器与 V-Pad 扩展。所有消息都是**UTF-8 JSON 文本帧**，
> 字段名取短名以降低手机端带宽与序列化开销。协议版本为 `proto: 1`。

---

## 1. 端点

桥接器默认监听 `0.0.0.0:47810`（可用 `--port` 修改），提供两个 WebSocket 端点：

| 端点 | 谁连接 | 鉴权 |
|---|---|---|
| `ws://<PC-IP>:47810/pad?t=<六位配对码>` | 手机（浏览器 / 原生 App） | 必须带正确 `t` |
| `ws://127.0.0.1:47810/extension` | V-Pad 扩展内容脚本 | 仅接受回环来源，无需配对码 |

- 握手成功即建立连接；手机鉴权失败会先收到一条 `error`，随后以 `4001` 关闭。
- 文本帧上限 1MB（实际帧 < 1KB），服务端每 15s 发 ping，30s 无 pong 判定断线。
- 所有连接关闭时，桥接器会向扩展广播 `{"t":"reset"}`，让按键立刻松开。

---

## 2. 手机 → 桥接器

### 2.1 hello

```json
{"t":"hello","v":1,"name":"Pixel 9 · Chrome","platform":"Linux armv8l"}
```

| 字段 | 类型 | 说明 |
|---|---|---|
| `name` | string | 设备名，显示在电脑端面板，最长 40 字符 |
| `platform` | string | 可选，`navigator.platform` |

桥接器收到后会更新状态并广播给所有扩展连接。

### 2.2 pad

```json
{
  "t": "pad",
  "seq": 1287,
  "b": [1,0,0,0,0,1,0,0,0,0,0,0,0,0,0],
  "lt": 0,
  "rt": 0.82,
  "ax": [0.42,-0.55,0.1,0],
  "ts": 1796259296241
}
```

| 字段 | 类型 | 范围 | 说明 |
|---|---|---|---|
| `seq` | number | 单调递增 | 序号，调试 / 丢帧观察用；重连后从 0 开始 |
| `b` | number[15] | 0 或 1 | 按钮数组，顺序见下表（**不含 LT/RT**） |
| `lt` / `rt` | number | 0~1 | 模拟扳机，0 = 松开，1 = 按到底 |
| `ax` | number[4] | -1~1 | `[左X, 左Y, 右X, 右Y]`，Y 轴向上为 -1 |
| `ts` | number | ms | 手机本地时间，仅调试用，桥接器不依赖它排序 |

按钮顺序（与 `src/core.js` 的 `REMOTE_BUTTON_ORDER` 一致）：

```
0 A   1 B   2 X   3 Y   4 LB   5 RB
6 View  7 Menu  8 LS  9 RS
10 DUp  11 DDown  12 DLeft  13 DRight  14 Guide
```

> 设计取舍：LT/RT 独立成 0~1 的模拟量，因为 Xbox 标准映射里扳机本身有 `value`；
> 其余按钮是数字量。这样赛车/射击游戏能拿到线性油门。

### 2.3 ping / pong

```json
// 手机 → 桥接器
{"t":"ping","ts":1796259296241}
// 桥接器 → 手机（原样回显 ts）
{"t":"pong","ts":1796259296241}
```

手机用 `Date.now() - pong.ts` 计算 RTT，显示在顶栏；每 2s 一次。

### 2.4 stats

```json
{"t":"stats","rtt":8}
```

每 2s 上报一次；桥接器缓存并转发到扩展面板（约 1 次/秒节流）。
`rtt` 单位 ms，用于在电脑端显示手机 Wi-Fi 质量。

### 2.5 bye（可选）

```json
{"t":"bye"}
```

主动断开；桥接器关闭连接并广播 `reset`。

---

## 3. 桥接器 → 扩展

### 3.1 hello-ok

连接建立后立即发送：

```json
{
  "t": "hello-ok",
  "proto": 1,
  "bridge": {
    "version": "1.0.0",
    "proto": 1,
    "port": 47810,
    "ips": ["192.168.1.7", "10.0.0.5"],
    "token": "123456",
    "dashboard": "http://127.0.0.1:47810/",
    "pad": "http://192.168.1.7:47810/pad?t=123456"
  }
}
```

`ips` 已按"192.168 > 10 > 172.16-31"排序并跳过虚拟网卡。扩展面板用第一个地址展示给用户。

### 3.2 status

```json
{
  "t": "status",
  "phone": {"connected": true, "name": "Pixel 9 · Chrome", "rtt": 8, "since": 1796259296241},
  "bridge": {"version": "1.0.0", "port": 47810, "ips": ["192.168.1.7"], "token": "123456"}
}
```

- 连接建立时发一次；
- 手机上线/下线、改名时发一次；
- 之后每 2s 广播一次，用于刷新延迟显示。

未连接时：`{"connected": false}`。

### 3.3 pad

与手机发来的 `pad` 相同字段，桥接器只做结构校验与转发，不改数值：

```json
{"t":"pad","seq":1287,"b":[...],"lt":0,"rt":0.82,"ax":[0.42,-0.55,0.1,0]}
```

扩展收到后：

1. 校验 `b.length === 15 && ax.length === 4`（relay 形状检查）；
2. 用 `performance.now()` 打上接收时间 `ts`；
3. `postMessage` 给主世界；
4. 主世界 `XCM.sanitizeRemoteFrame()` 逐项校验并夹紧，写入 `remote` 状态；
5. 下一次 `getGamepads()` 读取时叠加到虚拟手柄。

### 3.4 reset

```json
{"t":"reset"}
```

手机断开、桥接器关闭连接、或服务端主动要求清空时发送。
扩展收到后把远程状态置为过期，下一帧所有远程按键松开。

### 3.5 ping / pong

扩展每 2.5s 发 `{"t":"ping","id":1,"ts":...}`，桥接器回 `{"t":"pong","id":1,"ts":...}`。
面板上的"延迟"优先显示手机的 RTT，没有时显示这条回环 RTT。

### 3.6 request-status

扩展可主动请求一份 `status`：

```json
{"t":"request-status"}
```

### 3.7 error

```json
{"t":"error","code":"token","message":"配对码不正确"}
```

| code | 含义 |
|---|---|
| `token` | 配对码错误，随后关闭 4001 |
| `forbidden` | 非回环地址访问 `/extension`，关闭 4003 |
| `replaced` | 被新的手机连接替换，关闭 4002 |
| `too many extensions` | 扩展连接数超限，关闭 4004 |

---

## 4. 状态机

```
手机：
  idle ──connect()──▶ connecting ──open──▶ connected
                        ▲                    │
                        └──── close/error ◀──┘     指数退避 0.5s → 5s

扩展 relay：
  idle ──start()──▶ connecting ──open──▶ open ──close──▶ retrying ──▶ connecting
                       │                                  │
                       └──── error（无桥接器）─────────────┘
```

- 扩展与手机都会在页面可见性变化、网络恢复时主动重连。
- 扩展在 9s 内收不到任何消息会主动断开重连（处理"半开连接"）。
- 手机在 15s 周期性 ping 一次，配合浏览器后台挂起后的恢复。

---

## 5. 时间与顺序

- `pad` 帧不要求严格有序；扩展只保留最新一帧，旧帧到达会被覆盖。
- `seq` 只用于调试显示，不参与丢帧判断（TCP 本身可靠，不存在乱序）。
- 扩展不信任手机时间戳，统一用本地 `performance.now()` 判断新鲜度（900ms）。
- 因此手机必须至少每 900ms 发一帧；当前实现每 200ms 心跳，按住不动也不会掉。

---

## 6. 版本与兼容

- 所有消息可带 `v` / `proto`；当前均为 `1`。
- 新增字段必须可选；旧客户端忽略未知字段。
- 修改 `b` / `ax` 语义属于破坏性变更，需要升 `proto`。
- 若未来支持多手柄，计划在 `pad` 中增加 `index: 0..3`，桥接器按连接分配。

---

## 7. 示例：一次完整的按下

```
手机  → {"t":"hello","v":1,"name":"Pixel 9 · Chrome"}
桥    → {"t":"hello-ok","proto":1,"bridge":{...}}
桥    → {"t":"status","phone":{"connected":true,"name":"Pixel 9 · Chrome"},"bridge":{...}}
手机  → {"t":"pad","seq":1,"b":[1,0,0,0,0,0,0,0,0,0,0,0,0,0,0],"lt":0,"rt":0,"ax":[0,0,0,0]}
桥    → 扩展 {"t":"pad","seq":1,"b":[1,...],"lt":0,"rt":0,"ax":[0,0,0,0]}
扩展  → 页面 postMessage {source:"vpad-relay", type:"pad", frame:{...}}
页面  → navigator.getGamepads()[0].buttons[0].pressed === true
```
