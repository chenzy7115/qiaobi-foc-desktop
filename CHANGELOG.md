# Changelog

## Unreleased

### Documentation

- Interface screenshots for every tab, the safety check, the About dialog and
  the dark theme (English and Simplified Chinese README).

## v0.1.0 — 2026-12-05

First public release of the Windows installer.

### Added

- **Device** — connection status, WiFi state, control ownership.
- **Control** — `TORQUE` / `VEL` / `POS` / `VELPOS` modes, targets, PID / ramp /
  `LIMIT` / `OC` / `MAXVEL` parameters, real-time angle / velocity / current /
  voltage curves.
- **Haptics** — the seven KNOB effects, LINK gearing and bilateral force
  feedback, preset library with save / load / import / export.
- **Tests** — eleven on-device calibration tests with recommended values,
  per-item confirmation and read-back verification.
- **Config backup** — full JSON snapshot, field-level diff, restore with
  read-back verification.
- **Recording & replay** — telemetry CSV recording (up to 200,000 rows),
  target-sequence replay, average / max / RMSE.
- **Trajectory** — shape and point editing, upload and execution, tracking
  error.
- **Connections** — USB serial (115200 8N1), WiFi over WebSocket with mDNS
  discovery and subnet-scan fallback, device-hotspot provisioning wizard.
- **Safety** — six-item pre-power checklist, enable confirmation, local torque
  cap (0.4 A by default), auto-disable on link loss.
- Interface available in Simplified Chinese and English.

### Known limitations

- The installer is not code-signed, so Windows SmartScreen warns on first run.
- No automatic update — check the Releases page for newer versions.
- Validated against the reference firmware (protocol v1.2); third-party
  implementations of the protocol are untested.
