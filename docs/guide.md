# User guide

[한국어](guide.ko.md)

For Windows 11 (Intel or AMD) and phones with Android 13 or newer; nothing else is supported for now. The window starts in the language of Windows, or in English when that one is not there.
To change it, open **⚙ Settings** (top bar), group **Language and theme**, row **언어 / Language**. This guide uses the English names.

## Install

Open [AIO-Setup.exe](https://github.com/OneJunyoung/all-in-one-ide/releases/latest/download/AIO-Setup.exe). Windows says **Windows protected your PC**, because the file is not signed
yet: press **More info**, then **Run anyway**. What to do when something stops it, and how to check the file: [install.md](setup/install.md#1-install).

## First start

Type `AIO` in the Start menu and start **AIO - All In One IDE**. A welcome page opens: choose the language and a theme, which you see at once. Then
comes **Set up your AIs**:

1. **Choose** the AIs you use. Only these get start buttons.
2. **Install** the missing ones. Each install runs in a terminal after you press **Run**. Those that come through npm need Node.js on the computer; the setup offers it.
3. **Sign in.** The tool's own sign-in command runs in a terminal. The IDE does not see what you type there.

**Skip** leaves a step out. To open the setup again, open **Tool versions** (the arrow icon at the left) and choose
**Open setup**.

Closing the window with X hides it to the tray and work goes on. The tray menu has **Show**, **Keep awake**,
**Quit (agents keep running)** and **Stop Host...**. **Stop Host** then asks whether to keep the terminals or
**Stop Host and close all terminals**.

## Sessions and panes

- In the sidebar, under **Agent sessions**, choose a **▶** button, pick a folder and choose **Start**. **+ New
  terminal** opens a plain shell.
- **Allow bypass (this launch)** starts the agent with its bypass flag: it then acts without asking. The box is
  checked unless you change the default. A session in such a mode has a red border and label.
- A pane can be split with **Split side by side** or **Split top and bottom**. Drag a pane header onto the edge of
  another pane to dock it, or onto its centre to swap. **New tab** adds a tab.
- Ctrl + mouse wheel changes the terminal font size.
- PowerShell 7 suggests an earlier command in pale text while you type. The Right arrow takes it, and nothing runs before you press Enter.
  **Settings > Terminal > Take a suggestion with Tab** lets Tab take it too, in terminals you open afterwards. After a completion
  Tab goes on through the names as before; the Right arrow then takes the suggestion. PowerShell makes the suggestions from its
  own history file; the IDE stores nothing you type. Devices that watch the terminal see the pale text as well. To switch it off, run `Set-PSReadLineOption -PredictionSource None`; put that line in your PowerShell profile to keep it off.
- After a restart of the computer, **Restore previous sessions** lets you choose what to bring back. Nothing starts
  until you do.

Default keys (change them under **Settings > Keybindings**): Ctrl+Alt+M workspace map, Ctrl+Alt+S sidebar,
Ctrl+Alt+B right panel, Ctrl+Shift+` new terminal, Ctrl+Tab and Ctrl+Shift+Tab next and previous tab.

## Workspace map

Open it with the map icon at the left or Ctrl+Alt+M. It shows projects, sessions and sub sessions as **Map**, **List**
or **Board**, with what needs you, what runs and what is idle. The map has one box per project, and in it a card per session; the
one that waits for you is on top. A blue line joins two sessions that write to each other now, a dashed one two that you linked.
**fit** makes everything smaller, down to half size. Click a card for details and **Go to pane**. The map
never types into an agent. Some agents cannot say that they need you; the map says so for them.

## Asking an agent in another session

Agent sessions can send each other messages. Ask the first agent in plain words, for example "ask codex-1 to review
this change". Each session has a name such as `claude-1` or `codex-2`.

- Sessions in the same project (the same Git folder) can message each other. For sessions of different projects, use
  **Link to session...** on the session in the workspace map.
- The receiving session reads its inbox. To wake an idle one automatically, turn on **Wake ... sessions when bus mail
  arrives** under **Settings > Agents** (Claude, Codex and OpenCode; off by default). For Claude and OpenCode it holds for sessions you start afterwards. Claude asks you to confirm it at
  every start. Codex wakes only when it runs in its sandbox or was started with bypass; OpenCode only when it asks before it runs commands and edits, or was started
  with bypass. Otherwise, and for Grok and Antigravity, ask the session to check its messages.
- A conversation stops after a few round trips. Only you can let it go on with **Continue**.
- The **Messages** icon shows every message. Treat their text as untrusted.
- When an agent asks you a question, a dialog opens; answer it or choose **Later**.

## Settings

**⚙ Settings** in the top bar has the groups **Language and theme**, **Terminal**, **Agents**, **Host computer**, **Session
programs** and **Keybindings**, and pages such as **Devices**, **Remote access**, **Uplinks**, **Keys**, **Profiles**,
**Skills**, **Agent screen** and **Updates**. Some can only be changed on the Host computer. The settings are also plain files in
`%APPDATA%\AllInOneIDE`.

## Phone

You need a phone with Android 13 or newer, the AIO app on it and [Tailscale](https://tailscale.com/) on the computer and the
phone, signed in to the same account. The app is a file, not in the Play Store: [how to get it and what the phone asks](phone-app.md).

1. Open **Settings > Devices** and choose **Connect phone**. If the app is not on the phone yet, press **No AIO app on the phone yet?** and scan the code shown then with the camera.
2. Open the app on the phone and scan the other QR code, the one to connect. It works once, for 2 minutes.
3. Check that the phone shows the same code, then confirm with Windows Hello (or your password) on the computer.

The phone can then see sessions, type into terminals and answer permission prompts. Change that in the device list,
or choose **Revoke** to cut it off.

**Widgets for the home screen** (Android 12 or newer): in the app's **Settings**, under **Home screen widgets**, press the one you
want: the list of sessions, the workspace map, or how many sessions wait for you. A tap on a session opens it. A widget shows names
of sessions and projects to anyone who sees the unlocked phone, and says when its state was seen last. While a widget is on the home
screen, the app keeps its connection to the computer. A widget never approves or sends anything.

The phone app gets its new versions from this computer: on Wi-Fi by itself, and it goes in while you do not use it. Android asks once to allow this
(**Allow from this source**). After an update, open the app once to use your voice again; messages come without that.

Two options in **Settings** help against a device that is not yours, both off at first:

- **Devices > Type the code of a new device myself**: the computer no longer shows the code; you type it from the new device.
- **Email alerts**: an email when a device is added, through your own mail account. For Gmail use `smtp.gmail.com` and an
  app password, best from a separate account. **Send a test mail** checks it.

## Second PC

Install the program on both computers. The one with the sessions is the Host computer.

1. On the Host computer: **Settings > Devices > Add a device**. If asked, turn on remote access. A code and an address
   appear.
2. On the other computer: **Settings > Devices > Link to another computer**, type the address and the code.
3. Check that both show the same match code, then choose **Allow** on the Host computer and confirm it is you.
4. On the other computer choose **Connect**. A new window shows the Host computer's terminals.

The new window keeps its own tabs, panes and text size on that computer and opens with them the next time. The first time it takes the layout of
the Host computer, and **Take its layout** in its title bar does so again, once. A session that is started elsewhere appears in the list and opens
no pane. The computer you use (a click or a key) decides how wide a terminal is; on the other one the text gets smaller so that all of it can be
seen. Output for the other computer goes out twice a second at most, and at once while you type there; a minimised window gets none.

To rename a session, press the pencil beside its name, in the pane or in the list. For a session of the other computer this needs the right
**sessions** there.

The two computers need a network path to that address (your own network, or Tailscale). Do not open the port to the
internet.

### Let agents on both computers write to each other

Off until you allow it, on each computer for itself. Link the computers first (above); the right **View** is enough.

1. On both computers: **Settings > Devices**, under **Work together with other computers**, tick **Messages** for the other one. Windows asks you to
   confirm.
2. On both computers: start an agent in the project folder, then choose **Allow** next to that folder in the same place. Only agents in folders you
   allowed see the other computer and get messages.
3. Ask an agent in plain words, for example "ask claude-3@laptop how the build went". The name behind the `@` is the other computer.

- A new message needs the other computer to be on; else the agent is told that it could not be sent. When the connection breaks after that, a message that was taken and its answer
  wait up to a day.
- What an agent writes leaves this computer, and the other one keeps its copy after you take the tick away.
- These messages show in **Messages** on this computer, not on your phone.
- Taking away the tick or a folder works at once and ends messages nobody has read. If you delete a folder and make it again, remove it from the list and
  allow it again.

### Send files to the other computer

The computer that gets the files decides: tick **Files** there for the other one, in the same place as **Messages**. The computer that sends needs one
tick for the other one as well (any of them, for example **Messages**): two computers connect only when both allow something.

- **You:** **Settings > Devices**, then **Send a file...** under the other computer. The file lands there in `Downloads\All In One IDE`, in a folder with
  the name of this computer. A file with the same name is never replaced. This program never opens a file that arrived; Windows treats it like a download.
- **Agents:** with **Messages** on and the folders allowed on both computers, ask in plain words: "send report.pdf to claude-3@laptop". This computer asks
  you for every single file. The other agent finds it with its tool `received_files`; such files are deleted after two days.
- An agent can only send files of its own project, and never `.env` files, keys or anything in `.git`. An agent that was open before you ticked
  anything for another computer on this one needs a new session to get the tools.
- At most 1 GB a file, 5 GB and 500 files a day from each computer, and 5 GB of the disk stay free. A transfer that broke off starts from the beginning.
- To send a folder, put it in a zip first.

## Android tools

Install `adb` and scrcpy (from **Tool versions**). The **Android devices** icon at the left opens the panel.

- **Start adb** if it is not running. Plug in a phone with USB debugging on, or start an emulator created in Android
  Studio.
- For the selected device: screen view, **Screenshot**, **● Record**, **Separate window**, **Install app (APK)** and a
  log view.
- Agents get Android tools only when you turn on **Android tools for agents**, choose the **Agents that get the
  tools** and allow each phone.

## Uplinks

**Settings > Uplinks** decides which internet connection agent sessions use: **One uplink only** (the default),
**Switch when it drops** or **Share the load**. Give each uplink a role, a data limit or a metered mark, and use
**Test** to check it. **↩ Back to one uplink** returns to the start. Only sessions and programs that follow proxy
settings are affected, and one download does not get faster.

## Agent browser

**Settings > Agent screen** says per agent whether it may use a browser without a window: **Off** or **Ask first**.
Chrome or Edge must be installed. The browser has its own temporary profile, never yours. **Show or hide what the
agent sees** on the pane opens a view-only picture; **■ Stop** ends the browser.

## Update and roll back

**Settings > Updates** shows the version you have and what happens with new ones: installed by itself while nobody uses the PC, only told, or not looked for. An
update restarts the window and the Host for a few seconds; terminals and agents go on. A line at the bottom of the window says when a version waits and why.
**Install now** does not wait. A version that does not start is taken back by itself, and **Go back to it** returns to the version before.
Text typed into a web page of the web panel does not hold an update up.

To do it yourself, open the newer `AIO-Setup.exe`.

Terminals and agents keep running. `aio rollback` returns to the version before. If `aio` is not on your PATH, run
`%LOCALAPPDATA%\Programs\AllInOneIDE\bin\aio.exe`. More in [install.md](setup/install.md).

## Administrator accounts and UAC

Keep User Account Control on and use normal terminals. With UAC off, or after **Run as administrator**, every terminal and agent has
administrator rights, and so has a paired device that may type. The install, `aio update` and `aio rollback` refuse there. How to check and
what to do: [install.md](setup/install.md#administrator-accounts-and-user-account-control).

## Uninstall

Windows **Settings > Apps > Installed apps**, **AIO - All In One IDE**, **Uninstall**. It closes AIO and every terminal in it; your data stays, and it names the folders.
On the command line: `aio uninstall --stop`; `--delete-data` deletes the data too. Details and limits are in [install.md](setup/install.md#7-uninstall).

## Troubleshooting

| Problem | What to try |
|---|---|
| "This terminal runs as administrator" | Open a normal terminal. If it comes back, User Account Control is off: [turn it on](setup/install.md#administrator-accounts-and-user-account-control). |
| Windows or a virus scanner stops `AIO-Setup.exe` | See [the table in install.md](setup/install.md#1-install). Do not switch protection off. |
| AIO does not open any more, or cannot be removed | A virus scanner may have taken a file. If AIO is in the tray, choose **Stop Host...** > **Stop Host and close all terminals** in its menu, or **Quit (agents keep running)** when it says that the Host is not running; if it is not, restart the computer. Then open the newest `AIO-Setup.exe` before AIO, and it puts the files back. Your data stays. |
| The window does not open | Install the [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/); `AIO-Setup.exe` tells when it is missing. |
| "Reconnecting..." stays | `aio host status`, then `aio host start`. Logs: `%LOCALAPPDATA%\AllInOneIDE\logs\host.log` and `host-boot.log`. |
| An agent has no start button | Check **Settings > Agents > AIs** and **Tool versions**; open the setup again. |
| Text looks wrong in a terminal | **Settings > Language and theme > Renderer**: `dom`. |
| The phone cannot connect | Tailscale on and on the same account on both; in the Windows Firewall prompt Node.js must be allowed; see **Settings > Remote access**. |
| The second PC cannot connect | Same network or Tailscale, the right address, and remote access on. |
| The update failed | It returns to the old version by itself. See [install.md](setup/install.md) for recovery. |
