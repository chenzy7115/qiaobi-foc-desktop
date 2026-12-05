# QiaoBi FOC Studio

**Windows desktop studio for QiaoBi FOC motor controllers — PID tuning, real-time telemetry, haptics lab, health tests and trajectory tools.**

<img src="assets/icon.png" width="96" alt="QiaoBi FOC Studio icon">

![Version 0.1.0](https://img.shields.io/badge/version-0.1.0-blue.svg)
![Windows 10/11 x64](https://img.shields.io/badge/Windows-10%2F11%20x64-0078D6.svg)
![Protocol v1.2](https://img.shields.io/badge/Protocol-v1.2-green.svg)
![License: proprietary](https://img.shields.io/badge/license-proprietary-lightgrey.svg)

English | [简体中文](README.zh-CN.md)

QiaoBi FOC Studio is the desktop companion for QiaoBi FOC motor controllers. It
connects over USB serial or WiFi, lets you acquire control of the motors, tune
the cascaded current / velocity / position loops, watch live telemetry, design
haptic "knob" effects, run on-device calibration tests, back up and diff device
configuration, record and replay telemetry, and edit trajectories.

**The application contains no device-side code.** It speaks the QiaoBi FOC
protocol, so **any device that implements that protocol can be used with this
software**:

- Firmware (open source, GPL-3.0): <https://github.com/chenzy7115/qiaobi-foc>
- Protocol specification: <https://github.com/chenzy7115/qiaobi-foc/blob/main/docs/PROTOCOL.md>

This repository publishes the **Windows installer only**. No source code is
published here.

---

## Screenshots

> Captured with a protocol-compatible demo device. No motor was connected and
> the output was never enabled.

**Control — modes, targets, parameters and live telemetry**

<img src="assets/screenshots/control.png" width="880" alt="Control tab with live telemetry curves">

**Pre-power safety check and connection**

<img src="assets/screenshots/safety-check.png" width="880" alt="Six-item pre-power safety check">

<img src="assets/screenshots/connect.png" width="880" alt="Connect device: USB serial, WiFi discovery or device hotspot">

**Device state, control ownership and WiFi**

<img src="assets/screenshots/device-state.png" width="880" alt="Device state, network status and control lock">

**Haptics — KNOB effects and LINK coupling**

<img src="assets/screenshots/haptics.png" width="880" alt="Haptics lab: KNOB effects and LINK coupling">

**Tests — calibration plan with recommended values**

<img src="assets/screenshots/tests.png" width="880" alt="Calibration test plan">

**Config backup — read, compare and restore**

<img src="assets/screenshots/config-backup.png" width="880" alt="Configuration backup and field-by-field comparison">

**Recording & replay — CSV telemetry and target replay**

<img src="assets/screenshots/record-replay.png" width="880" alt="Telemetry recording with tracking error summary">

**Trajectory — shape editor and TRAJ execution**

<img src="assets/screenshots/trajectory.png" width="880" alt="Trajectory editor">

**About and dark theme**

<img src="assets/screenshots/about.png" width="880" alt="About dialog">

<img src="assets/screenshots/control-dark.png" width="880" alt="Control tab in dark theme">

---

## Download

| | |
|---|---|
| Latest release | [v0.1.0](https://github.com/chenzy7115/qiaobi-foc-desktop/releases/latest) |
| File | `foc-desktop-0.1.0-setup.exe` (123,046,005 bytes, about 118 MiB) |
| SHA-256 | `52263b3e5e9eeda80fc9e28a3c4e1da8d7635ee0080b56e1d754b65b229f0bce` |

Verify the download (cmd or PowerShell):

```
certutil -hashfile foc-desktop-0.1.0-setup.exe SHA256
```

> **The installer is not code-signed.** Windows SmartScreen shows
> "Windows protected your PC" on first run. Choose **More info → Run anyway**.

## Requirements

- Windows 10 or 11, 64-bit
- A device that implements the QiaoBi FOC protocol — the reference firmware is
  [qiaobi-foc](https://github.com/chenzy7115/qiaobi-foc)
- USB serial: a USB-to-serial adapter with its driver installed (for example
  CH340)
- WiFi: the PC and the device on the same local network
- No internet connection is required — everything runs over USB serial or your
  local network

## Install

1. Run `foc-desktop-0.1.0-setup.exe`.
2. The installer is per-user: no administrator rights, and you can change the
   installation directory. Default: `%LOCALAPPDATA%\Programs\QiaoBi FOC Studio`.
3. Uninstalling keeps your presets and settings in `%APPDATA%\foc-desktop`.

There is no automatic update — check the
[Releases](https://github.com/chenzy7115/qiaobi-foc-desktop/releases) page for
newer versions.

## Getting started

1. **Safety check** — on launch the app shows a six-item pre-power checklist:
   propeller removed, motor securely mounted, current-limited power supply,
   hardware emergency stop available, you are present, target port or device
   identified. Tick the confirmation to continue. The confirmation is not
   persisted and resets on every launch.
2. **Connect** — pick one of:
   - **USB serial** — plug in the device and select its port in the UI
     (115200 8N1, fixed). The app lists the ports it can see; it does not
     hardcode one.
   - **WiFi** — the app discovers devices over mDNS (`_qiaobifoc._tcp.local`).
     If multicast is blocked on your network it falls back to scanning the
     local subnet, and you can always type the IP address by hand. If the
     device has an access token configured, the app connects with
     `ws://<ip>:80/ws?token=…`.
   - **Device hotspot (provisioning)** — connect to the device's own
     `QiaoBiFOC-…` hotspot (open network, `192.168.4.1:80`) and use the WiFi
     wizard to give it your network name and password. The app waits up to
     60 s for the device to join and then reconnects automatically. WiFi
     credentials are kept in memory only — never written to disk or logs.
3. **Device tab** — check the connection status, the network state and who
   currently holds control.
4. **Control tab** — acquire control, then press **enable output** and confirm.
   If another client holds control, taking over requires an explicit
   confirmation and sends `STOP` first; there is no forced preemption.
5. **Tune** — choose a mode (`TORQUE`, `VEL`, `POS`, `VELPOS`), send targets,
   adjust PID / ramp / `LIMIT` / `OC` / `MAXVEL`, and watch the live angle,
   velocity, current and voltage curves.
6. **Stop** — press STOP or disable the output when you are done.

The interface is available in Simplified Chinese and English.

## What you can do

| Tab | What it does |
|---|---|
| **Device** | Connection status, WiFi state, control ownership |
| **Control** | Modes and targets, loop parameters, real-time angle / velocity / current / voltage curves |
| **Haptics** | The seven KNOB effects (`DETENT`, `DAMPING`, `SPRING`, `ENDSTOP`, `FRICTION`, `INERTIA`, `TEXTURE`), LINK gearing and bilateral force feedback, plus a preset library with save / load / import / export |
| **Tests** | Eleven on-device calibration tests with recommended PID / `LIMIT` / `OC` / `MAXVEL` / haptic values; each item is applied only after you confirm it, then read back and verified |
| **Config backup** | Full device snapshot as JSON, field-level diff against the device, restore with read-back verification |
| **Recording & replay** | Telemetry recording to CSV (up to 200,000 rows), target-sequence replay, average / max / RMSE |
| **Trajectory** | Shape and point editing, upload and execution on the device, tracking error |

## Safety

The application is built so that nothing moves by accident:

- The six-item pre-power checklist must be confirmed before connecting or
  powering up, and the confirmation resets on every launch.
- Enabling the output requires an explicit confirmation, and targets cannot be
  written while the output is disabled.
- A local torque cap defaults to **0.4 A** and can be adjusted between 0.1 A
  and 20 A. The effective limit is the smaller of your local cap and the
  device's own `LIMIT`. Raising the cap requires confirmation and is only
  possible while the output is disabled.
- Test current amplitude is capped at 0.4 A.
- If the link drops, the app stops renewing its lease, drops control and does
  not replay commands. Reconnecting does not silently re-acquire control.
- An explicit disconnect sends `STOP` first, and a latched device fault
  releases control.
- Current discipline: start at **0.1 A**, keep normal operation at or below
  **0.4 A**, and hard-abort above **0.5 A**.

## Protocol compatibility

The app implements **QiaoBi FOC protocol v1.2** and stays backward compatible
with v1.1 and v1.0. The specification is the contract:

<https://github.com/chenzy7115/qiaobi-foc/blob/main/docs/PROTOCOL.md>

What a device must provide:

- **Version and snapshot** — answer `VER?` (including `PROTO`) and the `GET`
  snapshot lines.
- **Serial** — line-oriented text commands that fit the 64-byte command buffer
  with at most 6 tokens. Telemetry arrives as CSV lines (`STD` = 5 columns,
  `EXT` = 10 columns), and `STREAM EXT` / `STREAM OFF` must be supported.
- **WebSocket** — JSON text frames. The client sends `cmd`, `sub` and `ping`;
  the device sends `hello`, `tlm`, `resp`, `pong` and `lock`. Telemetry
  subscription is 1–50 Hz (20 Hz by default), and at most 3 clients may be
  connected at once.
- **Handshake** — over WebSocket the app waits for `hello`, then issues
  `VER?` → `LOCK?` → `GET`. Over serial it issues `VER?` → `LOCK?` → `GET`.
- **Control lock** — a device that reports `PROTO` 1.1 or newer must implement
  the `LOCK` family (`ACQUIRE`, `RELEASE`, `RENEW`, `MODE`, `LEASE`; lease
  1000–30000 ms, 3000 ms by default) and broadcast `lock` frames. A v1.0
  device has no lock, so the app falls back to advisory control and warns you
  not to operate from several computers at once.

Commands are classified as read-only / safety / control / global and gated
centrally on the client side as well.

The app is validated against the reference firmware. Third-party
implementations of the protocol are untested — if you build one, the protocol
document is what the app expects.

## Third-party software

The installer bundles these open-source components, each under its own license:

| Component | Version | License |
|---|---|---|
| Electron | 45.6.0 | MIT |
| React / React DOM | 19.3.1 | MIT |
| zustand | 5.1.0 | MIT |
| serialport | 13.0.0 | MIT |
| ws | 8.23.1 | MIT |
| multicast-dns | 7.2.5 | MIT |
| dns-packet | 5.6.1 | MIT |

Electron and Chromium license texts (`LICENSE.electron.txt`,
`LICENSES.chromium.html`) ship with the installed application. See
[THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).

## FAQ

**Windows says the app is unsafe.** The installer is not code-signed, so
SmartScreen warns on first run. Choose *More info → Run anyway*, or verify the
SHA-256 above first.

**Which COM port should I pick?** The app lists the ports it can see — select
the one that belongs to your device. If nothing appears, check the USB-serial
driver.

**The device is not found over WiFi.** mDNS discovery falls back to a subnet
scan, and you can enter the IP address manually. Make sure the PC and the
device are on the same network and that the firewall allows local connections.

**Does it need internet access?** No. Everything runs over USB serial or your
local network.

**Where is my data stored?** Presets and settings live in
`%APPDATA%\foc-desktop`. WiFi credentials are never written to disk or logs.

## License

Proprietary — see [LICENSE](LICENSE). This repository distributes the compiled
installer only; no source code is published or licensed here.
