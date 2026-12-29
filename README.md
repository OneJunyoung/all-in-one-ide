# AIO: All In One IDE

[한국어](README.ko.md)

> **For now AIO works on Windows 11 (Intel or AMD) and with phones that have Android 13 or newer. Nothing else is supported.**

> **AI agents asked to install this:** follow [docs/setup/install-by-agent.md](docs/setup/install-by-agent.md). It has the checks, the exact
> commands, what they print and when to stop.

A Windows workspace for running several AI coding agents and terminals side by side. One background program on your
computer, the **Host**, owns every terminal. The IDE window, a second computer and a phone are **Clients** that show
the same live terminals.

It is for people who run agent CLIs (Claude Code, Codex, Grok, OpenCode, Antigravity) for long stretches and want
them to keep running when a window closes, to see at a glance which one needs an answer, and to reach them from
another device.

## Download

| For | File | Needs |
|---|---|---|
| The computer | [AIO-Setup.exe](https://github.com/OneJunyoung/all-in-one-ide/releases/latest/download/AIO-Setup.exe) | Windows 11, Intel or AMD |
| The phone (optional) | [aio.apk](https://github.com/OneJunyoung/all-in-one-ide/releases/latest/download/aio.apk) | Android 13 or newer |

1. Open `AIO-Setup.exe` with a normal double-click. It installs for your user only, asks for no administrator rights and brings all it needs along.
2. **Windows warns you:** "Windows protected your PC". The program is free and not signed yet, so Windows does not know who made it. Press **More info**, then
   **Run anyway**, if you downloaded it from this page. How to check the file, and what to do when Windows blocks it:
   [Install](docs/setup/install.md#1-install). What protects you without a signature: [code signing](docs/code-signing.md).
3. Start **AIO - All In One IDE** from the Start menu. A welcome page leads through language, theme and the AI tools, and later shows how to
   [connect a phone](docs/phone-app.md).

AIO updates itself from the releases of this page, at a moment when nobody uses the PC. You can switch that off. To remove it: Windows **Settings > Apps > Installed apps**.

It is an early version. macOS, Linux, iPhone, Windows 10 and Windows on ARM are not supported.

## Read this first: agents act without asking

For Claude Code, Codex, Grok and OpenCode the launch box **Allow bypass** is checked by default. An agent started that way
changes files and runs commands without asking you first. Untick the box to be asked, or turn the default off in Settings > Agents. See [SECURITY.md](SECURITY.md).

## Read this too: keep User Account Control on

**Do not use this program with administrator rights.** Everything it starts has the rights of your Windows account. With User Account
Control (UAC) off, an administrator's terminals and AI agents all run as administrator, without any Windows prompt: an agent that makes a
mistake or is tricked can then change the whole computer, and so can a paired phone or second PC that may type. The install is refused for
such an account. Turn UAC on, or use a standard account:
[how to check and what to do](docs/setup/install.md#administrator-accounts-and-user-account-control).

## Free to use, closed source

AIO is free, for private and for business use. You may not change it, pass it on or sell it; the short text is in [the terms](LICENSE). Its source is not public:
this repository holds the guides, and its [releases](https://github.com/OneJunyoung/all-in-one-ide/releases) hold the files. Questions, wishes and errors are welcome in the
[issues](https://github.com/OneJunyoung/all-in-one-ide/issues).

## What works today

- Terminals and agent sessions in tabs and split panes. They keep running when the window closes and when the Host
  restarts. After a reboot, earlier sessions are offered for restore; nothing starts until you confirm.
- Start buttons for Claude Code, Codex, Grok, OpenCode (including a DeepSeek route) and Antigravity CLI, with a folder
  picker. A first-run setup helps you install and sign in to them.
- A workspace map (map, list and board) of projects, sessions and sub sessions, with mode badges.
- Messages between agent sessions, with limits and a log you can read.
- Shared tools for agents: one MCP server registry, shared skills, a key store and per-agent profiles.
- Session programs (what each session started, with memory), a system monitor and a tool versions panel.
- A second PC that runs this program can open this one's terminals after pairing. Each computer keeps its own tabs, panes and text size, and
  the one in use decides how wide a terminal is.
- A phone app for Android: sessions, terminals, and questions and permission requests as notifications. It connects over Tailscale ([how to get it](docs/phone-app.md)).
- Android devices and emulators (list, screen, screenshot, recording, APK install), with optional agent tools.
- Choosing which internet connections agents use, and a browser without a window for agents, which you can watch.
- A separate Windows desktop for agents in Windows Sandbox, off until you allow it in Settings. Needs Windows 11 24H2 or later, in an edition with Windows Sandbox.
- A web panel beside the terminals for searching and reading pages, cut off from the IDE, and nine colour themes for the window.
- Updates by themselves from signed releases, with a switch; the version before can be brought back; start at sign-in.
- The interface is in English, Korean, Japanese, Simplified Chinese or Spanish. It starts in the display language of Windows, or in English when that
  one is not there; change it in Settings (⚙) > 언어 / Language. No native reader has checked the last three yet: corrections are welcome.

## Requirements

To run:

- Windows 11, x64, with User Account Control on (the Windows default).
- The Microsoft Edge WebView2 Runtime (part of current Windows 11).
- PowerShell 7 (`pwsh`) is recommended and is what new terminals use; without it they use Windows PowerShell.
- The agent CLIs you want to use, with your own accounts. None is bundled; the first-run setup helps you install them. Some of them come through npm and
  need [Node.js](https://nodejs.org/) on the computer. AIO itself brings its own.
- Optional: Tailscale (phone), `adb` and scrcpy (Android), Chrome or Edge (agent browser).

## Connect a phone

The **Connect phone** button (Settings > Devices) uses Tailscale: install it on the computer and the phone and sign in
to the same account. It never opens the computer to your local network by itself. The app is a file you install yourself, not one of the Play Store:
[Get the phone app](docs/phone-app.md).

## Where data lives

| Folder | Holds |
|---|---|
| `%LOCALAPPDATA%\Programs\AllInOneIDE` | the installed program |
| `%LOCALAPPDATA%\Programs\AllInOneIDE Setup` | what "Installed apps" uses to remove it |
| `%LOCALAPPDATA%\AllInOneIDE` | keys, paired devices, sessions, logs, imported skills |
| `%APPDATA%\AllInOneIDE` | settings, keybindings, presets |
| `%LOCALAPPDATA%\dev.allinoneide.desktop` | the window's browser profiles, with the sign-ins and cookies of the web panel |

The program has no account of its own and sends no telemetry to a server of this project. Agent CLIs, tool version
checks, the look for new versions on GitHub and the pages you or an agent open do use the internet. Email alerts for new devices are off until you
set them up. All of it is in [Privacy](PRIVACY.md).

## Links

- [User guide](docs/guide.md) · [Phone app](docs/phone-app.md) · [Install, update, uninstall](docs/setup/install.md) · [Install with an AI agent](docs/setup/install-by-agent.md)
- [Security](SECURITY.md) · [Privacy](PRIVACY.md) · [Code signing](docs/code-signing.md)
- [Terms of use](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md)
