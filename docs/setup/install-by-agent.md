# Install AIO with the help of an AI agent

For an AI coding agent (Claude Code, Codex or another one) that a person asked to install this program, and for that person. A person who
installs by hand reads [install.md](install.md).

**For the person:** open your agent and say:

> Install AIO: All In One IDE from https://github.com/OneJunyoung/all-in-one-ide on this computer. Follow `docs/setup/install-by-agent.md` in it.

It is one file and takes about a minute. The source of AIO is not public, so there is nothing to build.

## Rules for the agent

1. Work in a normal terminal. Never open one as administrator, never change User Account Control, Windows Defender, firewall rules, file
   owners, folder permissions or execution policies of the system, and never work around a refusal of the installer.
2. Ask the person before each program you install on the computer. Say what it is for and that Windows may show a prompt of its own.
3. Never type or ask for a password, a token or a one-time code. Sign-ins are done by the person.
4. Change nothing on the computer to make a step pass. Read a failing step's output, look at the table in [install.md](install.md#1-install), then ask.
5. Start no agent session and send nothing to other computers. Pairing a phone or a second PC is a later step of the person.
6. The installer is not signed yet. Tell the person so before you run it, with the result of the check in section 2. Never switch off SmartScreen, Smart App Control or a
   virus scanner, and take the file only from the releases of this repository.

## 1. Check the computer

Run these in PowerShell. They change nothing.

| Check | Command | Needed |
|---|---|---|
| Not installed yet | `Test-Path "$env:LOCALAPPDATA\Programs\AllInOneIDE\current.json"` | `False`. `True`: AIO is there already; see [Afterwards](#4-afterwards) |
| Windows | `[Environment]::OSVersion.Version; $env:PROCESSOR_ARCHITECTURE` | build 22000 or higher (Windows 11), `AMD64`. Anything else: stop, AIO does not work there |
| Normal rights | `([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)` | `False`. **`True`: stop**, see [Administrator accounts](install.md#administrator-accounts-and-user-account-control) |
| WebView2 | `Get-ItemPropertyValue 'HKLM:\SOFTWARE\WOW6432Node\Microsoft\EdgeUpdate\Clients\{F3017226-FE2A-4295-8BDF-00C3A9A7E4C5}' pv` | a version (part of Windows 11) |
| PowerShell 7 | `pwsh --version` | recommended, not required |

## 2. With the installer

Say what you will do and ask the person. Then:

```powershell
$folder = Join-Path $env:TEMP ("aio-" + [guid]::NewGuid()); New-Item -ItemType Directory $folder | Out-Null
$release = Invoke-RestMethod https://api.github.com/repos/OneJunyoung/all-in-one-ide/releases/latest
$asset = $release.assets | Where-Object name -eq 'AIO-Setup.exe'
Invoke-WebRequest $asset.browser_download_url -OutFile "$folder\AIO-Setup.exe"
"$($release.tag_name)  $($asset.digest)"; (Get-FileHash "$folder\AIO-Setup.exe").Hash
```

The two numbers must be the same (GitHub writes `sha256:` before its own; large and small letters do not matter). If not, delete the file and stop. Tell the person the version, that the
number is right, that the file is not signed, and that AIO has [terms of use](../../LICENSE): free to use, not to be changed, passed on or sold.
The command below does not show them, so ask for a yes to both. Then:

```powershell
$run = Start-Process "$folder\AIO-Setup.exe" -ArgumentList '/VERYSILENT', '/SUPPRESSMSGBOXES', "/LOG=`"$folder\setup.log`"" -Wait -PassThru
$run.ExitCode
```

`0`: it is in; go on with [Check the result](#3-check-the-result) and delete `$folder`. Any other number: AIO was not installed or updated; the last lines of `setup.log` say why. When a window of Windows stops
the file, leave it to the person. The person can also open the file themselves in place of this step.

## 3. Check the result

```powershell
& "$env:LOCALAPPDATA\Programs\AllInOneIDE\bin\aio.exe" version
```

Its `id` line shows the version. Then ask the person to open the Start menu, type `AIO` and start **AIO - All In One IDE**. A welcome page opens; it
leads through the language, the theme and the AI tools. Tell the person before they start an agent there: the box **Allow bypass** is ticked
at first, and an agent started with it changes files and runs commands without asking.

## 4. Afterwards

| Wish | What to do |
|---|---|
| Updates by themselves | on with the installer; the switch is in AIO: Settings > Updates |
| Update at once | the person opens the newest `AIO-Setup.exe`; it asks before it goes on while agents run (without a window it stops there and changes nothing). |
| Back to the version before | `& "$env:LOCALAPPDATA\Programs\AllInOneIDE\bin\aio.exe" rollback` |
| Start with Windows | in AIO: Settings > Host computer > Start at sign-in |
| Phone or second PC | in AIO: the first steps in the Sidebar have a guide for each. The person does it, because it needs Windows Hello. The phone app: [phone-app.md](../phone-app.md) |
| Remove | the person does it in Windows Settings > Apps > Installed apps, or as in [install.md, Uninstall](install.md#7-uninstall) |

Anything else: show the person the command and its last lines, and say what you would try. Do not guess with rights, deletions or other versions.
