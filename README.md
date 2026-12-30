# AI DBA Assistant — downloads

Installers for the **AI DBA Assistant** desktop app. The application source code is
private; this repository only hosts the installers so testers can download them.

## Download (latest: 0.51.0)

Open the **[latest release](../../releases/latest)** and download the file for your system:

| System | File |
|---|---|
| Windows 10 / 11 (64-bit) | `AI.DBA.Assistant.Setup.0.51.0.exe` |
| macOS (Apple Silicon / M-series) | `AI.DBA.Assistant-0.51.0-arm64.dmg` |
| macOS (Intel) | `AI.DBA.Assistant-0.51.0.dmg` |
| Linux (AppImage, most distros) | `AI.DBA.Assistant-0.51.0.AppImage` |
| Linux (Debian / Ubuntu) | `ai-dba-assistant-desktop_0.51.0_amd64.deb` |

## Supported systems

This is the computer the **app itself** runs on. The databases it monitors can be on any
operating system — that is separate.

| OS | Supported | Notes |
|---|---|---|
| **Windows** | **10 and 11, 64-bit (x64)** | Not Windows 7/8/8.1, not 32-bit, not Windows-on-ARM. **Windows Server 2016 / 2019 / 2022** works too, but only with the **Desktop Experience** (a GUI) — not Server Core. |
| **macOS** | **11 Big Sur or later** | Separate builds for Intel (`.dmg`) and Apple Silicon (`-arm64.dmg`). macOS support is **experimental** — please report any launch problems. |
| **Linux** | **64-bit desktop distros, glibc 2.28+** | Ubuntu 20.04+, Debian 10+, Fedora, RHEL / Rocky / Alma 8+, and similar. Use the `.AppImage` (most distros) or the `.deb` (Debian / Ubuntu). x64 only — no ARM Linux. A graphical desktop is required. |

## First launch (the app is not code-signed yet)

The installers are not yet signed, so your system will warn you the first time. This is
expected for a tester build — **you do not need to disable any security feature.**

- **Windows** — SmartScreen may say "Windows protected your PC". Click **More info → Run
  anyway**. Leave SmartScreen on; the prompt only appears once.
  *(If your PC has **Smart App Control** turned on — a stricter, newer Windows 11 feature —
  it may block the app with no "Run anyway" option. That is rare; if it happens, please tell
  me and test on another machine for now.)*
- **macOS** — the app will not open on a double-click. **Right-click the app → Open**, then
  confirm in the dialog. You only need to do this once.
- **Linux (AppImage)** — make it executable first: `chmod +x AI.DBA.Assistant-0.51.0.AppImage`,
  then run it.

When it opens, create your administrator account on the sign-in page and follow the guide.

## Guide

**[AI-DBA-Assistant-Guide.pdf](AI-DBA-Assistant-Guide.pdf)** — setup and a picture of every
feature.

## Verify your download (optional)

Every release lists a SHA-256 next to each file. To check it matches, on **Windows
PowerShell**:

```powershell
Get-FileHash .\AI.DBA.Assistant.Setup.0.51.0.exe
```

on **macOS / Linux**:

```bash
shasum -a 256 AI.DBA.Assistant-0.51.0.AppImage
```

and compare with the value shown on the release page.

## Feedback

Please report problems (what you did, what you expected, what happened, and your OS) to the
address you were given when you joined the test.
