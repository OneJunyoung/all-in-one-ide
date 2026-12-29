# Security

## Reporting a problem

Report privately through **GitHub private vulnerability reporting of this repository** (the Security tab, "Report a
vulnerability"). Do not open a public issue for it.

Please say what an attacker needs, what they gain, the steps to show it and the version you used (`aio version`). Do not include real
keys, tokens or other people's data.

Only the newest release is looked at. This is a small project: no response time is
promised.

## In scope

- Getting into a Host without being paired, or getting more than the rights a paired device has.
- A web page, another local server or another ordinary Windows user reaching the Host, its terminals or its files.
- A man in the middle between a Client and a Host, or a way around the pinned certificate.
- An agent session going around a limit the Host sets for it: the message bus (sender, recipient, limits), the Host's
  agent tools, confirmations, the address filter of the agent browser.
- A page in the web panel reaching the IDE, a terminal or the Host, or showing another address than its real one.
- Terminal output, message text or page text making the window run something or use its native powers.
- Secrets written to logs, argument lists, environments of terminals or files other users can read.
- Install, update, rollback or uninstall changing or deleting something they should not.
- A release, an installer or an update that AIO takes although it was not signed with the key of this project.

## Trust model, in short

- After install the Host listens on this computer only. Remote access is off until you turn it on.
- The IDE runs with your normal rights, and so do its terminals and agents. That needs User Account Control on; without it the install is
  refused, because everything would run as administrator ([how to check](docs/setup/install.md#administrator-accounts-and-user-account-control)).
- The local API needs authentication and checks `Origin` and `Host`.
- A remote device must be paired at the Host computer. It gets its own key, connects over TLS with a pinned host key,
  and can be removed at any time, which ends its connections.
- Devices have separate rights. A browser is a Client only on the Host computer.
- The audit log records which device typed into which terminal and when, not what was typed.
- Secrets on disk are in folders that only your Windows account and SYSTEM can open.
- Two options, both off by default: an email when a device is
  added, and typing the code of a new device yourself. Switching either off needs Windows Hello.

## Known limits

The source of AIO is not public, so nobody outside can check these statements in it. These are design limits, not bugs. Read them before you rely on the program.

- **Programs running as you, including your agents, are not kept out.** A process of your own Windows account can read
  the Host's secret files and memory. Administrators and SYSTEM are not kept out either. The audit log, the
  red border and alerts help you notice things; they are not tamper-proof against such a process.
- **The right "terminal input" gives a device your account.** A device that can type can answer prompts, change modes
  or start an agent with other flags. The finer rights prevent mistakes; they are not a boundary for such a device.
- **Bypass mode is on by default in the launch box.** An agent started that way acts without asking. The bypass
  safeguards prevent mistakes and are not a boundary; Codex and Grok can reach full access from their own screens
  without a start flag.
- **Messages between agents are marked as untrusted, which is not a boundary.** A model may still follow an injected
  text, and sessions often run in bypass mode.
- **The agent tools bound only their own route.** An agent with a shell can run `adb`, start its own browser or open
  connections itself, under its own approval rules.
- **The agent browser.** Microsoft Edge keeps a direct connection to Microsoft that does not pass the Host's filter;
  pages cannot use it. A "yes" covers every public website.
- **The web panel.** It is a browser for you, not a filter: pages reach the internet and your network as in any browser.
  Microsoft SmartScreen may see the addresses.
- **The Windows Sandbox desktop for agents.** Off until you allow it per agent, and every start asks you. With the internet
  on it also reaches the devices in your own network. A shared folder is read-only there. The program in the Sandbox can
  write to one folder on your disk; the Host looks at its size once a second and ends the Sandbox above 200 MB.
- **Remote access.** Anyone on the chosen network can reach the sign-in step and slow it down. Replacing the host key
  means removing every device and pairing again; signed key rotation is not built.
- **"Connect phone".** Someone who copies the QR code, is in your Tailscale network and is faster than your phone is
  stopped only if your phone arrives in time or you notice that the check came too early or shows another code. With the option "Type the code of a new device myself" such a device is stopped by its own code.
- **Email alerts.** They tell you after the fact. The password of the sending account is encrypted for your Windows account,
  which a program running as you can undo, and an app password can open the whole mailbox: use a separate account for
  sending.
- **Windows Firewall.** The program never changes rules. The Windows prompt is about the Node.js that AIO runs on. That is
  AIO's own, which nothing else uses.
- **No Windows code signature.** Windows cannot tell who made the installer. AIO checks the signature of this project on every update and inside
  the installer, but a changed installer could leave that check out: take it only from the releases of this repository
  ([code signing](docs/code-signing.md)).
- **The Node.js inside AIO** gets its security updates with new versions of AIO, not from Windows or nodejs.org.
- **A yes from Windows Hello or your password** stops clicks by scripts and remote devices, not malware running as you.
