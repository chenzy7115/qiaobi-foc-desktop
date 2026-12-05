# QiaoBi FOC Studio

**QiaoBi FOC 电机控制器的 Windows 桌面上位机 —— 参数整定、实时遥测、手感实验室、体检测试与轨迹工具。**

<img src="assets/icon.png" width="96" alt="QiaoBi FOC Studio 图标">

![Version 0.1.0](https://img.shields.io/badge/version-0.1.0-blue.svg)
![Windows 10/11 x64](https://img.shields.io/badge/Windows-10%2F11%20x64-0078D6.svg)
![Protocol v1.2](https://img.shields.io/badge/Protocol-v1.2-green.svg)
![License: proprietary](https://img.shields.io/badge/license-proprietary-lightgrey.svg)

[English](README.md) | 简体中文

QiaoBi FOC Studio 是 QiaoBi FOC 电机控制器的桌面配套软件。它通过 USB 串口或
WiFi 连接设备，可以获取电机控制权、整定电流 / 速度 / 位置三环参数、查看实时
遥测曲线、设计手感（KNOB）效果、运行设备端体检测试、备份与对比设备配置、
记录与回放遥测数据，以及编辑并下发轨迹。

**本软件不含任何设备端代码**，它只使用 QiaoBi FOC 协议通信，因此
**任何实现该协议的设备都可以使用这个软件**：

- 固件（开源，GPL-3.0）：<https://github.com/chenzy7115/qiaobi-foc>
- 协议规范：<https://github.com/chenzy7115/qiaobi-foc/blob/main/docs/PROTOCOL.md>

本仓库**只发布 Windows 安装包**，不公开源码。

---

## 界面截图

> 截图使用协议兼容的演示设备拍摄：未连接真实电机，也从未使能输出。

**控制 —— 模式、目标、参数与实时遥测**

<img src="assets/screenshots/control.png" width="880" alt="控制页：实时遥测曲线">

**上电前安全检查与连接**

<img src="assets/screenshots/safety-check.png" width="880" alt="六项上电前安全检查">

<img src="assets/screenshots/connect.png" width="880" alt="连接设备：USB 串口、WiFi 自动发现或设备热点">

**设备现状、控制权与 WiFi**

<img src="assets/screenshots/device-state.png" width="880" alt="设备现状、网络状态与控制权">

**手感 —— KNOB 效果与 LINK 联动**

<img src="assets/screenshots/haptics.png" width="880" alt="手感实验室：KNOB 效果与 LINK 联动">

**测试 —— 带推荐值的标定计划**

<img src="assets/screenshots/tests.png" width="880" alt="体检测试计划">

**配置备份 —— 读取、对比与恢复**

<img src="assets/screenshots/config-backup.png" width="880" alt="配置备份与逐字段对比">

**记录回放 —— CSV 遥测与目标重发**

<img src="assets/screenshots/record-replay.png" width="880" alt="遥测记录与跟踪误差统计">

**轨迹 —— 形状编辑与 TRAJ 执行**

<img src="assets/screenshots/trajectory.png" width="880" alt="轨迹编辑器">

**关于页与暗色主题**

<img src="assets/screenshots/about.png" width="880" alt="关于页">

<img src="assets/screenshots/control-dark.png" width="880" alt="暗色主题下的控制页">

---

## 下载

| | |
|---|---|
| 最新版本 | [v0.1.0](https://github.com/chenzy7115/qiaobi-foc-desktop/releases/latest) |
| 文件 | `foc-desktop-0.1.0-setup.exe`（123,046,005 字节，约 118 MiB） |
| SHA-256 | `52263b3e5e9eeda80fc9e28a3c4e1da8d7635ee0080b56e1d754b65b229f0bce` |

校验下载文件（cmd 或 PowerShell 均可）：

```
certutil -hashfile foc-desktop-0.1.0-setup.exe SHA256
```

> **安装包未做代码签名。** 首次运行时 Windows SmartScreen 会提示
> "Windows 已保护你的电脑"，选择 **更多信息 → 仍要运行** 即可。

## 系统要求

- Windows 10 或 11，64 位
- 一台实现了 QiaoBi FOC 协议的设备 —— 参考固件为
  [qiaobi-foc](https://github.com/chenzy7115/qiaobi-foc)
- 使用 USB 串口：需要已安装驱动的 USB 转串口适配器（例如 CH340）
- 使用 WiFi：电脑与设备处于同一局域网
- 不需要联网 —— 全部功能都通过 USB 串口或本地网络完成

## 安装

1. 运行 `foc-desktop-0.1.0-setup.exe`。
2. 安装为当前用户模式：不需要管理员权限，可修改安装目录。默认路径：
   `%LOCALAPPDATA%\Programs\QiaoBi FOC Studio`。
3. 卸载时保留预设与设置，位于 `%APPDATA%\foc-desktop`。

软件没有自动更新，新版本请查看
[Releases](https://github.com/chenzy7115/qiaobi-foc-desktop/releases) 页面。

## 快速上手

1. **安全检查** —— 启动后软件会显示 6 项上电前检查：移除螺旋桨、电机固定
   牢靠、使用限流电源、硬件急停可用、用户在场、已确认要连接的串口或设备。
   勾选确认后才能继续。该勾选不持久化，每次启动都会重置。
2. **连接设备** —— 三选一：
   - **USB 串口** —— 插入设备后在界面中选择对应端口（固定 115200 8N1）。
     软件会列出可用端口，不硬编码任何端口号。
   - **WiFi** —— 软件通过 mDNS（`_qiaobifoc._tcp.local`）自动发现设备；
     若网络屏蔽组播，会退化为扫描本机子网，也始终可以手动填写 IP。
     设备若配置了访问 token，软件会以 `ws://<ip>:80/ws?token=…` 连接。
   - **设备热点（配网）** —— 连接设备自带的 `QiaoBiFOC-…` 热点（开放网络，
     `192.168.4.1:80`），用 WiFi 向导填写网络名称与密码。软件最多等待
     60 秒让设备入网，随后自动重新发现并连接。WiFi 凭据只保存在内存中，
     不落盘、不写日志。
3. **设备页** —— 查看连接状态、网络状态与当前控制权归属。
4. **控制页** —— 先获取控制权，再点击「使能输出」并二次确认。若控制权在
   其他客户端，接管需要显式确认并先发送 `STOP`；协议没有强制抢占。
5. **调参** —— 选择模式（`TORQUE`、`VEL`、`POS`、`VELPOS`），发送目标值，
   调整 PID / 变化率 / `LIMIT` / `OC` / `MAXVEL`，同时观察角度、速度、
   电流、电压实时曲线。
6. **停止** —— 结束时按 STOP 或失能输出。

界面支持简体中文与英文。

## 功能一览

| 页签 | 作用 |
|---|---|
| **设备** | 连接状态、WiFi 状态、控制权归属 |
| **控制** | 模式与目标值、环路参数、角度 / 速度 / 电流 / 电压实时曲线 |
| **手感** | 七种 KNOB 效果（`DETENT`、`DAMPING`、`SPRING`、`ENDSTOP`、`FRICTION`、`INERTIA`、`TEXTURE`）、LINK 齿轮联动与双边力反馈，以及预设库的保存 / 加载 / 导入 / 导出 |
| **测试** | 十一项设备端体检测试，并给出 PID / `LIMIT` / `OC` / `MAXVEL` / 手感推荐值；每一项都需你确认后才下发，并回读校验 |
| **配置备份** | 设备全量快照导出为 JSON、与设备逐字段对比、恢复后回读校验 |
| **记录回放** | 遥测记录为 CSV（上限 20 万行）、目标序列重放、平均 / 最大 / RMSE |
| **轨迹** | 形状与点位编辑、上传并在设备上执行、跟踪误差 |

## 安全机制

软件的设计原则是「不确认就不会动」：

- 连接或上电前必须确认 6 项安全检查，且该确认每次启动都会重置。
- 使能输出需要显式二次确认；未使能时无法写入目标值。
- 本机力矩上限默认 **0.4 A**，可在 0.1 A–20 A 之间调整；实际生效值取
  「本机上限」与「设备 `LIMIT`」中的较小者。调高上限需要确认，且只能在
  未使能时修改。
- 测试电流幅值上界 0.4 A。
- 链路断开时立即停止续租、丢弃控制权、不重放命令；重连后不会静默重新
  获取控制权。
- 显式断开前会先发送 `STOP`；设备故障锁存会释放控制权。
- 电流纪律：**0.1 A 起步**，正常 **≤ 0.4 A**，**> 0.5 A 立即硬中止**。

## 协议兼容性

软件实现 **QiaoBi FOC 协议 v1.2**，并向下兼容 v1.1 与 v1.0。协议文档即契约：

<https://github.com/chenzy7115/qiaobi-foc/blob/main/docs/PROTOCOL.md>

设备需要满足：

- **版本与快照** —— 应答 `VER?`（含 `PROTO`）以及 `GET` 快照行。
- **串口** —— 行文本命令，需能放进 64 字节命令缓冲，最多 6 个令牌；
  遥测以 CSV 行推送（`STD` = 5 列，`EXT` = 10 列），并需支持
  `STREAM EXT` / `STREAM OFF`。
- **WebSocket** —— JSON 文本帧：客户端发送 `cmd`、`sub`、`ping`；
  设备发送 `hello`、`tlm`、`resp`、`pong`、`lock`。遥测订阅频率 1–50 Hz
  （默认 20 Hz），最多 3 个并发客户端。
- **握手** —— WebSocket 下软件先等待 `hello`，再依次执行
  `VER?` → `LOCK?` → `GET`；串口下直接执行 `VER?` → `LOCK?` → `GET`。
- **控制锁** —— 报告 `PROTO` 1.1 及以上的设备必须实现 `LOCK` 命令族
  （`ACQUIRE`、`RELEASE`、`RENEW`、`MODE`、`LEASE`；租期 1000–30000 ms，
  默认 3000 ms）并广播 `lock` 帧。v1.0 设备没有控制锁，软件会退化为
  「本地建议式」控制，并提示不要在多台电脑上同时操作。

命令在客户端侧同样按只读 / 安全方向 / 控制 / 全局分类并集中门禁。

软件已针对参考固件完成验证；第三方协议实现尚未测试 —— 如果你要自己实现，
请以协议文档为准。

## 第三方软件

安装包内含以下开源组件，各自遵循其许可证：

| 组件 | 版本 | 许可 |
|---|---|---|
| Electron | 45.6.0 | MIT |
| React / React DOM | 19.3.1 | MIT |
| zustand | 5.1.0 | MIT |
| serialport | 13.0.0 | MIT |
| ws | 8.23.1 | MIT |
| multicast-dns | 7.2.5 | MIT |
| dns-packet | 5.6.1 | MIT |

Electron 与 Chromium 的许可文本（`LICENSE.electron.txt`、
`LICENSES.chromium.html`）随已安装的应用一同分发，详见
[THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md)。

## 常见问题

**Windows 提示应用不安全。** 安装包未做代码签名，SmartScreen 首次运行会
警告。可选择「更多信息 → 仍要运行」，或先校验上面的 SHA-256。

**该选哪个 COM 口？** 软件会列出它能看到的端口，选择属于你设备的那个；
如果列表为空，请检查 USB 转串口驱动。

**WiFi 找不到设备。** mDNS 发现失败时会退化为子网扫描，也可以手动填写
IP。请确认电脑与设备在同一网络，且防火墙允许本地连接。

**需要联网吗？** 不需要，全部功能通过 USB 串口或本地网络完成。

**我的数据存在哪里？** 预设与设置位于 `%APPDATA%\foc-desktop`；
WiFi 凭据不落盘、不写日志。

## 许可

专有许可，见 [LICENSE](LICENSE)。本仓库只分发已编译的安装包，
不公开也不授权任何源代码。
