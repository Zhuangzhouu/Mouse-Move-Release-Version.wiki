# 24 Advanced Settings

[[Home-EN|🏠 Home]] · [[Advanced-Settings|🇨🇳 简体中文]]

Data-driven config, with four fully synced entry points (GUI collapsible panel / CLI `-set` / terminal menu / web). All defaults match legacy behavior; enable only what you need.

| Key | Name | Type | Description |
|-----|------|------|-------------|
| `moveAngleJitter` | Angle Jitter | 0–90° | Add ±N degrees of random angle per move for a human-like feel |
| `bounceAccel` | Bounce Accel | bool | Speed up after hitting an edge in Bounce mode |
| `autoReverseMin` | Auto Reverse | 0–120 min | Reverse direction every N minutes (0=off) |
| `maxMoves` | Max Moves | 0–1000000 | Auto-stop after N moves (0=unlimited) |
| `maxRunMin` | Max Duration | 0–1440 min | Auto-stop after N minutes (0=unlimited) |
| `idleResumeSec` | Idle Resume | 0–600 s | Auto-resume after N idle seconds when paused (0=off) |
| `clickBurst` | Click Burst | 1–10 | Clicks per click event |
| `clickGapMs` | Burst Gap | 0–2000 ms | Milliseconds between burst clicks |
| `screenRotateEvery` | Screen Rotate | 0–10000 | Switch display every N moves (0=off) |
| `startPos` | Start Position | center/last/home | Screen center / last position / cursor before start |
| `stopPos` | Stop Position | none/home/center | Stay / before start / screen center |
| `avoidTaskbar` | Avoid Taskbar | bool | Keep the movement area clear of the taskbar |
| `pauseFullscreen` | Pause on Fullscreen | bool | Auto-pause when a fullscreen window is in front (games/presentations) |
| `pauseOnBattery` | Pause on Battery | bool | Auto-pause on battery power to save energy |
| `minimizeStart` | Minimize on Start | bool | Minimize to tray right after starting |
| `soundStartOnly` | Sound Start Only | bool | Beep only on start, not on stop |
| `logMoves` | Log Moves | bool | Write every move coordinate to a log file |
| `smartInterval` | Smart Interval | bool | Lengthen the interval automatically when the system is idle |
| `dualSpan` | Dual Span | bool | Treat multiple displays as one continuous area |
| `idleNoMove` | Idle Only | 0–3600 s | Move only after N idle seconds (0=always move) |
| `uiTheme` | UI Theme | light/dark | 🆕 v1.0 Light/dark palette, instant switch and persisted |
| `topMost` | Always on Top | bool | 🆕 v1.0 Keep the main window above all others |
| `statsPopup` | Stats Popup | bool | 🆕 v1.0 Show a session summary popup on stop |
| `language` | Language | zh/en | 🆕 v1.1 Chinese/English switch, instant refresh |

> 💡 **"Soft pause" model**: for fullscreen / battery / idle-resume-after-manual / idle-only scenarios, the timer keeps running and only skips the current tick while polling for resume conditions — so it can auto-resume when conditions clear, with no manual "Resume" click needed.

---

---

← [[Modes-EN|10 Movement Modes]] · [[Presets-EN|Built-in Presets]] →
