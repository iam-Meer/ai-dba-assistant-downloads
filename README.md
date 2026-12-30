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

## First launch (the app is not code-signed yet)

The installers are not yet signed, so your system will warn you the first time. This is
expected for a tester build:

- **Windows** — SmartScreen may say "Windows protected your PC". Click **More info → Run
  anyway**.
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

Please report problems (what you did, what you expected, what happened, your OS) to the
address you were given when you joined the test.
