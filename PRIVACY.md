# Privacy

AIO: All In One IDE and its phone app have no account, no server of this project, no advertising and no analytics. **This project receives nothing about you.** What you do stays on
your devices, except for what is listed here. These connections go to others, whose own rules hold for them.

## What the program on the computer sends

| To | When | What | Switch it off |
|---|---|---|---|
| GitHub (`api.github.com` and its download servers) | two minutes after the start and every six hours, and when a new version is loaded | a request for the releases of AIO, with your internet address as with every request. The public edition sends no sign-in | **Settings > Updates** |
| npm registry, Microsoft (winget) | while the first setup, **Tool versions** or the right panel with the system monitor is open, at most every six hours; and when you install a tool | the names of the tools that are installed (agent tools, PowerShell, adb, scrcpy) | keep these closed; the first setup opens once |
| Microsoft (`www.msftconnecttest.com`) | when you press **Test** in **Settings > Uplinks** | a plain request for a fixed text, over the connection you test | do not press it |
| The makers of the agents you start (for example Anthropic, OpenAI, xAI, Google) | when you use an agent | what the agent reads and what you write to it. That is the agent's own program and your own account; AIO does not see or change the connection, unless you choose an internet connection for it | do not start the agent |
| Your paired devices | when you pair a phone or another computer | what you see on them, encrypted, straight from your computer | remove the device |
| Your own mail account | only when you set up email alerts: a device is added | the name of the device and the time | off at first |
| Web pages | when you open a page in the web panel, or an agent opens one with the tools you allowed | as in any browser. The panel is drawn by Microsoft Edge WebView2; its SmartScreen may see addresses | - |

Connections between your devices go over Tailscale when you use it. Tailscale is a service of its own with an account of its own; it passes the connections on without being able to read them.

## What stays on the computer

Settings, sessions, the messages between agents, logs, keys and the list of paired devices are in folders that only your Windows account can open
([which ones](README.md#where-data-lives)). Logs hold no text that you or an agent wrote. The record of actions names which device typed into which terminal and when, not what.
Removing AIO leaves these folders. Delete them by hand afterwards, or remove AIO with
`& "$env:LOCALAPPDATA\Programs\AllInOneIDE\bin\aio.exe" uninstall --stop --delete-data` in PowerShell in place of **Installed apps**: that deletes them too, after a question of its own.
The entry under **Installed apps** stays then; press **Uninstall** there afterwards to take it away.

## The phone app

- It talks to your own paired computers only, and to the addresses below when you ask for it.
- Voice is optional. The wake word, the recognition of speech and the voice lock run on the phone. Recordings are not sent; the recognised text of a command goes to your computer.
  Speech models are downloaded from GitHub and Hugging Face only when you press the button for it.
- Answers are read aloud by the speech engine of Android that you choose. That is another app, with its own rules.
- The QR scanner is Google's ML Kit and works on the phone. The part that would send usage statistics to Google is taken out of the app.
- Your voiceprint and the recordings for the wake word stay on the phone. Removing the app deletes them.

## Reports

When you open an issue on GitHub, it is public. Take names, keys and paths out of logs before you attach them. Security problems: [SECURITY.md](SECURITY.md).

Changes of this page can be seen in its history.
