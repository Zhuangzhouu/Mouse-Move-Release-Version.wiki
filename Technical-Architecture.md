# Technical Architecture

[[Home-EN|🏠 Home]] · [[Architecture|🇨🇳 简体中文]]

**Single implementation**: the repo maintains one pure-PowerShell script `Run-GUI.ps1` (~2760 lines). The earlier C# / Python implementations are archived in `archive-others/` and can be safely deleted.

**Layered design**:

- **Platform backend**: the engine only calls `Set-MousePosition` / `Get-MousePosition` / `Send-Click` / `Get-DisplayBounds`. Windows uses inline C# P/Invoke (user32.dll), macOS uses osascript, Linux uses xdotool.
- **Platform-independent engine**: the `$cfg` config table plus `Reset-Engine` / `Next-Move` / `Do-Step` / `Apply-Once` / `Begin-RunCore` / `Stop-MoverCore`.
- **Three UI choices**: Windows = WinForms; macOS/Linux = terminal menu or web (HttpListener + embedded HTML, mouse loop and service share one thread).
- **Data-driven**: `$script:advSchema` (24 metadata entries) drives GUI / CLI / web / terminal / serialization; `$script:i18n` (135 keys) drives text on all four ends.

**Directory structure**:

```text
Run-GUI.ps1          ★ Core main program (cross-platform)
run_gui.bat          ★ Windows double-click entry
run_gui.sh           ★ macOS/Linux entry (passes through args)
build_exe.bat        Generate the exe launcher
Launcher.cs          exe launcher source
AutoMouseMover.ico   App icon (multiple sizes)
AutoMouseMover.exe   Compiled artifact (optional)
setup.iss            Inno Setup packaging script
README.md            Project readme
Wiki.md / Wiki.en.md This Wiki (Chinese / English)
Wiki.html            Single-file HTML Wiki
archive-others/      Archived legacy implementations (can delete)
```

---

---

← [[FAQ-EN|FAQ]] · [[Changelog-EN|Version History]] →
