# TickShield for Windows

TickShield watches setup windows and unticks preselected offers such as extra toolbars, browser extensions and homepage changes. You can also ask it to hold a supported setup window until you decide whether to continue.

**[Download TickShield for Windows 10 or 11 (x64)](https://github.com/GoblinRules/TickShield-Releases/releases/latest/download/TickShieldSetup.exe)** · [Release notes and checksums](https://github.com/GoblinRules/TickShield-Releases/releases/latest)

## Get started

1. Run **TickShieldSetup.exe**. Windows asks for administrator permission. The installer sets up elevated startup so TickShield can also work with installers that run as administrator. The watchdog service is optional.
2. Find the shield in the Windows notification area. If it’s hidden, open **Show hidden icons** by the clock.
3. **Right-click the shield** to open the menu. **Monitoring** starts on. Turn on **Confirm new installs** if you want TickShield to ask before you continue in a supported wizard. This option starts off.
4. Open an installer as usual. Review its choices before clicking **Next** or **Install**. Some setup pages hide offers in controls TickShield can’t read.

### Tray menu and settings

| Main menu | Settings |
| --- | --- |
| ![TickShield tray menu with Monitoring and Confirm new installs switched on](docs/screenshots/tray.png) | ![Settings with notifications, deep mode, startup, watchdog status and updates](docs/screenshots/settings.png) |

A green switch with the knob on the right means **on**. Select **Settings** for less frequent changes. Use the back arrow or **Esc** to return. Press **Esc** on the main menu to close it.

- **Monitoring** watches for offers and enables automatic confirmation. Turning it off pauses both. Your confirmation preference is saved.
- **Scan now** checks the current windows once, even while monitoring is paused.
- **Open status** shows recent changes. You can also double-click the tray icon.
- **Quit TickShield** stops the watchdog and closes the tray app.

## When TickShield asks about an installation

![Automatic confirmation for Python showing the reason, verified publisher, installer path and Cancel as the default](docs/screenshots/confirmation.png)

**If you didn’t start the installation, choose Cancel.** The prompt above uses Python as an example. A verified publisher identifies who signed the file. The displayed app name can come from the wizard itself. If TickShield can’t verify the signature, it shows **Unknown publisher**.

| What you see | Cancel | Continue |
| --- | --- | --- |
| **Setup waiting for your decision** | Asks the running wizard to close. It may ask you to confirm exit. | Unlocks the wizard for this run only. |
| **Review before opening** | Leaves the file unopened. | Opens the selected installer once. |

**Cancel** is selected initially. **Enter** activates the selected button, **Tab** moves between buttons and **Esc** cancels. If Windows keeps the prompt in the background, click the tray icon once or select the notification. The wizard stays blocked while a decision is pending.

### Review an installer before it starts

Choose **Start → TickShield → Confirm an installer**, then select a local EXE or MSI. This works while monitoring is paused. Windows still handles SmartScreen and administrator prompts. TickShield can skip confirmation for a verified routine update.

**Timing matters.** Automatic confirmation starts after a recognized setup window opens. Setup may already have unpacked files or made changes. Blocking input cannot stop background work or undo changes. A setup program can ignore a close request or open a different window.

Silent or command-line installs, shared Windows Installer hosts, Store and MSIX installs, background services, other sessions, and some custom or localized wizards can bypass automatic confirmation. Standard access also limits what TickShield can do with elevated windows.

## Review changes

Choose **Open status** to see up to the last 500 offers TickShield unticked. The newest entries appear first. The example below uses sample history.

![TickShield status window showing monitoring, startup and three example unticked offers](docs/screenshots/status.png)

## Settings

| Option | What it does |
| --- | --- |
| Tray warnings | Shows notifications for unticked offers and confirmations waiting in the background. |
| Deep installer mode | Uses native helpers to check some custom setup controls. Turn it off to use the standard scanner alone. |
| Normal startup | Starts TickShield at sign-in with standard user permissions. |
| Elevated startup | Uses a Windows scheduled task to start with administrator permissions. This is the installer default. |
| Watchdog service | Displays whether the optional service that keeps the tray app running is active. |
| Automatic updates | Downloads and installs newer versions of TickShield. Enabled by default, even when monitoring is paused. |

### Update TickShield

Open **Settings → Check for updates** to check manually. TickShield asks before installing a manual update. Automatic checks run 30 seconds after launch and every 12 hours. These controls update TickShield itself.

No GitHub account or command-line tools are needed. The updater checks the version, SHA-256 checksum and detached signature before starting setup. For a manual download, use the EXE. The accompanying `.sig` file is for the updater. Windows checks the publisher separately. If an older build can’t check for updates, [run the latest installer](https://github.com/GoblinRules/TickShield-Releases/releases/latest/download/TickShieldSetup.exe) once.

## Troubleshooting

- **No prompt?** Check that **Monitoring** and **Confirm new installs** are both on. TickShield can skip a newer version of the same product when it verifies the installed app and installer signatures and matches the publisher.
- **A setup helper is listed?** Some WiX installers use `wixstdba.exe`. **Verified setup helper publisher** applies only to that helper. Its signature alone cannot qualify the app for the update exemption.
- **Missed offer or update error?** In File Explorer, open `%APPDATA%\TickShield`. Check `diagnostics.log` and, for deep mode, `native-hook.log`. Logs can include local paths and window titles. Remove personal details before sharing them.
- **Uninstalling?** Open Windows **Settings → Apps**, find **TickShield**, and choose **Uninstall**. Setup removes the startup task and optional watchdog service.
