# Install, update and roll back (Windows)

AIO: All In One IDE installs per user, without administrator rights and without a service. It works on Windows 11 with an Intel or AMD
processor. An AI agent can do it for you: [install-by-agent.md](install-by-agent.md).

## 1. Install

1. Download [AIO-Setup.exe](https://github.com/OneJunyoung/all-in-one-ide/releases/latest/download/AIO-Setup.exe) from the
   [releases of this project](https://github.com/OneJunyoung/all-in-one-ide/releases), and from nowhere else.
2. Open it with a normal double-click, not with **Run as administrator**.
3. Windows shows **Windows protected your PC**, because the file is not signed yet. Press **More info**, then **Run anyway**.
4. Accept the terms, then press **Install**. It takes under a minute on most computers. Then start AIO, or later: type `AIO` in the Start menu.

It brings its own Node.js, which only AIO uses. It downloads nothing. It checks its own content against the signature of this project before it puts anything in, so
a changed file is refused. Open a newer `AIO-Setup.exe` over an installed AIO and it updates it; the same one repairs it; an older one changes nothing.
Terminals and agents stay open.

**Check the file first**, if you want to. The page of each release shows its SHA-256:

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\AIO-Setup.exe"
```

The same number means that the download is complete and is the file of that page.

| What you see | What to do |
|---|---|
| The browser says the file is not commonly downloaded | choose to keep it |
| **Windows protected your PC** has no **Run anyway** | right-click the file, **Properties**, tick **Unblock**, **OK**, open it again. On a computer that an organization manages, ask its administrator |
| **Smart App Control blocked an app that may be unsafe** | AIO cannot run on this computer for now: Smart App Control lets only signed or well-known programs run. Do not switch it off just for AIO. There is no date for a signed version ([code signing](../code-signing.md)) |
| The virus protection reports it | do not switch it off. Compare the SHA-256, then report the false alarm to its maker and to us in an issue |
| "it does not run with administrator rights" | see [Administrator accounts](#administrator-accounts-and-user-account-control) |
| WebView2 is missing | let the installer open Microsoft's page, install it there, open the file again |

Without questions, for a script: `AIO-Setup.exe /VERYSILENT /SUPPRESSMSGBOXES /LOG=<file>`. That accepts the [terms](../../LICENSE). An exit code other than 0 means that AIO was not installed or updated; the log says why.
It installs into the default folder, or into the one the variable `AIO_INSTALL_ROOT` names.

### Administrator accounts and User Account Control

AIO is made for normal rights. An administrator account is fine while User Account Control (UAC) is on: Windows then starts programs
with normal rights and asks before one gets more. **With UAC off the install is refused.** This is on purpose:

- Every terminal and every agent would run as administrator, with no Windows prompt in between. A mistake, or an agent tricked by a page or a
  file, could change system folders, services, the firewall, the virus protection and other users' files. With **Allow bypass** nothing asks at all.
- A paired phone or second PC with the "terminal input" right would hold an administrator terminal, also after it is lost or stolen.
- Windows gives new files to the Administrators group instead of you, and the IDE refuses to keep its keys in such a folder.
- Files made that way can refuse you once UAC is on again.

**Check.** Open a normal terminal (not **Run as administrator**) and run:

```powershell
([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
```

`False` is right. `True` means that this terminal has administrator rights.

**If it says `True`:**

1. Close the terminal and open it from the Start menu without **Run as administrator**. In Windows Terminal, also check that the profile
   setting **Run this profile as Administrator** is off. Check again.
2. Still `True`: UAC is off. Open Start, type `UAC`, choose **Change User Account Control settings**, set the slider to **Always notify** or to
   the default one step below, choose **OK**, restart Windows and check again.
3. Still `True` after the restart: a policy keeps it off (**User Account Control: Run all administrators in Admin Approval Mode**), often on a
   computer that an organization manages. Ask its administrator, or use a standard account.

The built-in account named **Administrator** is different: the install works there, but Windows gives it administrator rights without asking,
so the risks above apply in full. Use another account.

Do not work around the refusal, for example by changing the owner of the folders: it would hide the message and keep every risk.

## 2. What goes where

```
<root>\                       private folder (only you can open it)
  AllInOneIDE.exe             launcher; starts the current version's window
  AllInOneIDE.ico             icon of the Start-menu shortcut
  bin\aio.exe                 CLI launcher; runs the current version's aio CLI
  bin\node.exe                Node.js of AIO (only when it came with the installer)
  current.json                the only pointer: current and previous version id, node.exe path
  update.lock                 held while update, rollback or cleanup runs
  staged\                     binaries the terminal holders run from
  tmp\                        private temp files
  versions\<id>\              one immutable copy of a build per version (id = semver+hash)
```

The data root `%LOCALAPPDATA%\AllInOneIDE` is separate: keys, pairing, sessions, state. The install root and the data
root never overlap (the CLI refuses). Update, rollback and cleanup never touch the data root. The installer has a folder of its own beside it,
`%LOCALAPPDATA%\Programs\AllInOneIDE Setup`, with the program that "Installed apps" of Windows starts.

## 3. Update

**By itself.** AIO looks for signed releases on GitHub two minutes after its start and every six hours, loads a newer one, checks it
and installs it while nobody uses the PC. **Settings > Updates** shows what it does and has the switch: install, only tell, or do not look. `aio update --release` installs a
release that the Host has loaded, with the same checks. Files: `updates\` in the data root. The phone app that belongs to
the version is loaded there only when a paired phone wants it.

**With the installer.** Open the newer `AIO-Setup.exe`.

The new version is copied, verified and smoke-tested before anything switches. A running window closes and the new one reopens by itself. Terminals and agents keep running, and agent
sessions are never restarted or resumed. Claude may show a short, non-blocking hook error during the few seconds without a Host.

If the new Host does not come up, the CLI rolls back by itself and prints both reasons.

`--restart task|direct` chooses how the new Host starts:

- `task` (default): runs the per-user Launch task, so the window opens as after a normal sign-in.
- `direct`: starts the Host from the CLI. Use it only in a script outside an IDE terminal. From inside an IDE terminal the new Host would end up in the terminal holder's job and could die with it; the CLI does not retry that and tells you to re-run with `--restart task` from outside.

## 4. Roll back and clean up

```powershell
aio rollback            # back to the previous version (re-verified and smoke-tested first)
aio versions            # installed versions; marks current, previous and in-use
aio version             # product version, id, protocol versions, install root
```

After every successful update or rollback the CLI keeps 3 versions (current, previous and one more) plus anything a
running Host, window or terminal holder still uses, and deletes the rest and old `staged\` entries.

## 5. Autostart

```powershell
aio autostart on        # start the window in the tray at your sign-in
aio autostart off
aio autostart status
```

The same switch is in the IDE: **Settings** (gear in the title bar) > **Host computer** > **Start at sign-in**.

This is a per-user scheduled task (logon trigger, runs as you with the least privilege, no stored password, normal
priority), not a Windows service. A service could not use your agent CLI logins and config. A Host on a headless PC
that must come back after a reboot needs Windows auto sign-in, which stores a sign-in secret on the machine: decide that trade-off yourself.

## 6. Recovery

**Files of AIO are missing** (a virus scanner took one, AIO does not open, or it cannot be removed): AIO must not run. If it is in the tray, choose **Stop Host...** > **Stop Host and
close all terminals** in its menu, or **Quit (agents keep running)** when it says that the Host is not running; if it is not, restart the computer. Then, before you open AIO, open the newest `AIO-Setup.exe` (the version you have or a newer one). It finds
the damage and puts AIO in anew. When that fails, the files are as they were before. Your data stays.

If the launchers refuse to start (`aio.exe` and `AllInOneIDE.exe` never guess a version), run the CLI of an installed
version directly, bypassing the launcher:

```powershell
dir <root>\versions
node <root>\versions\<id>\packages\host\dist\cli.js rollback
```

Without Node.js on the computer, use `<root>\versions\<id>\runtime\node.exe` in place of `node`. This needs a readable `current.json` that names a previous version. If `current.json` itself is damaged, every
reader, including `rollback` and `install`, refuses it. Do not hand-edit it. Delete `<root>\current.json` (it is
only a pointer), then open `AIO-Setup.exe` again. Versions with the same content are reused, not copied again.

## 6a. Remote access (off by default)

Other computers on your network can reach this Host only after you turn on remote access: Settings > Remote access,
or `aio remote address <ip>`, `aio remote port <n>` (default 47614) and `aio remote on`. The Host listens on that
one address with TLS 1.3; only paired devices can sign in. `aio remote` shows the state and the fingerprint that
devices pin.

Windows Firewall: the Host never changes firewall rules. On the first start of the listener Windows may ask about the
Node program the Host runs under. "Allow" allows that whole program on the network types you tick; it is AIO's own `bin\node.exe`. "Cancel" can store a block rule for it, and a
block rule wins over any allow rule. If Node was
allowed earlier, by you or another tool, Windows does not ask again and the port may already be open, also on Public
networks. The Remote access pane shows a narrower rule as one command to run in an administrator PowerShell
(this program, TCP, the chosen address and port, Private networks only) and a command that lists the rules for this
Node program. To remove a rule whose Action is Block, delete it under Inbound Rules in Windows Defender Firewall with
Advanced Security (administrator). `Get-NetConnectionProfile` in PowerShell shows whether a network is Private or Public.

Turning remote access off closes the listener and ends every remote connection. `aio remote reset-key` moves the
Host key aside; a new key is made when the listener next starts. It is refused while any device is paired (revoke
them first; every device pairs again).

## 7. Uninstall

**Installed with `AIO-Setup.exe`:** Windows **Settings > Apps > Installed apps**, **AIO - All In One IDE**, **Uninstall**. It asks first, because it closes AIO, every terminal and
the AI sessions in them. Your data stays; it names the folders.

**On the command line**:

```powershell
aio uninstall                    # or <root>\bin\aio.exe uninstall
aio uninstall --yes              # no typed confirmation
aio uninstall --stop             # closes AIO and all terminals first
aio uninstall --delete-data      # also deletes your data, after its own typed confirmation
```

Without `--stop`, stop everything before: in the tray choose **Stop Host...** and then **Stop Host and close all
terminals**, then **Quit (agents keep running)**. It then stops or kills nothing itself. It refuses, and changes nothing, while a Host
answers, a terminal holder is alive or a program of this install is running. `aio host stop` keeps the terminals
running, so it is not enough while a terminal is open. After the command line, remove the entry under "Installed apps" too, if there is one.

It shows what goes and what stays, then asks you to type `uninstall`.

**Removed:** the two scheduled tasks of this install root (autostart and Launch), the Start-menu shortcut if it starts
this install, `<root>\bin` from your user `Path`, and in the install root: the version
folders, the launchers and their icon, `current.json`, `update.lock`, `staged\`, `tmp\` and then the root itself.

The Grok hook file the Host wrote (`%USERPROFILE%\.grok\hooks\aioide-asks.json`) runs a script in your data. It is
removed only with `--delete-data` (and only when it is the Host's own); otherwise the command prints its path.

**Left alone and listed:** every file or folder the installer did not create, and every junction or symbolic link
(links are never followed). The install root then stays, holding only those. A folder that does not look like an
install (no readable `current.json` and no version with a valid manifest) is refused.

**Your data stays** unless you pass `--delete-data`:

| Folder | Holds |
|---|---|
| `%LOCALAPPDATA%\AllInOneIDE` | keys, paired devices, sessions, logs, imported skills, message attachments |
| `%APPDATA%\AllInOneIDE` | `settings.json`, keybindings, presets and the other settings files |
| `%LOCALAPPDATA%\dev.allinoneide.desktop` | the window's own browser profiles, with the sign-ins and cookies of the web panel |

`--delete-data` asks you to type `delete my data`; `--yes` does not cover that question, and without a terminal it is
refused. Deleting the data removes every pairing, so devices must pair again. It is refused while `AIO_DATA_DIR` or
`AIO_CONFIG_DIR` is set; delete such a folder by hand.

**Limits.**

- The command runs from inside the folder it removes. `bin\aio.exe` and the loaded native module cannot be deleted
  while it runs, so they are moved to a new folder `%TEMP%\aio-uninstalled-...` and the command prints their paths.
  Delete that folder afterwards. If they cannot be moved (`%TEMP%` on another drive), they stay and are listed.
- Anything else that is in use stays and is listed; the exit code is then 1. What the command runs from is then kept too,
  and it prints how to run it again.
- A Host or holder of **any** install of yours counts as running, because they share the data folder.
- It does not remove: Windows Firewall rules you added, the Node.js of the computer, agent CLIs, your agent CLIs' own settings, or the
  empty task folder `\AllInOneIDE\` in Task Scheduler.
