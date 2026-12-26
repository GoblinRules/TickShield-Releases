# TickShield for Windows

[Download TickShield for Windows 10 or 11 (x64)](https://github.com/GoblinRules/TickShield-Releases/releases/latest/download/TickShieldSetup.exe) · [Release notes and checksums](https://github.com/GoblinRules/TickShield-Releases/releases/latest)

TickShield runs in the system tray and looks for preselected offers in supported setup wizards. To ask before continuing in a wizard, enable **Monitoring** and **Confirm new installs** in the tray menu. **Cancel** is selected by default. **Continue** applies to that launch only.

Automatic checks start after a wizard opens. Silent installers, custom wizards, shared Windows Installer hosts and changes made before a wizard appears can escape detection. For a choice before an EXE or MSI starts, use **Start → TickShield → Confirm an installer**. Windows handles SmartScreen and elevation as usual.

## Updates

Version 0.4.1 and later check this public repository for updates. No GitHub account or GitHub CLI is required. If you have an earlier version, run the latest installer once to switch to this update channel. Use **Check for updates** in the tray to check manually.

The updater verifies the release version, SHA-256 checksum and detached signature before launching setup. For a manual installation, download the EXE. The accompanying .sig file is for the updater. The update signature is separate from Windows publisher verification.

