# The phone app

For Android 13 or newer on a phone with an arm64 processor, which is every current one. There is no app for the iPhone. The app is free and not in the Play Store: you install it from a file.
It shows the sessions and terminals of AIO on your computer, and brings its questions and permission requests as notifications. Without AIO on a Windows 11 computer it does nothing.

## Get it

1. On the phone, open **[aio.apk](https://github.com/OneJunyoung/all-in-one-ide/releases/latest/download/aio.apk)**. The easy way: AIO on the computer shows this address as a QR code
   in its first steps, under **Connect your phone**; scan that with the camera of the phone. When **Settings > Devices > Connect phone** already shows a code, **No AIO app on the phone yet?** under it
   leads there too.
2. The browser may say that this kind of file can harm the phone. That is said of every app that does not come from a store. Keep the file only if the address starts with
   `github.com/OneJunyoung/all-in-one-ide`.
3. Open the file. Android asks once whether **this browser** may install apps: **Settings**, **Allow from this source**, back, **Install**. You can take that permission away again afterwards.
4. Play Protect may offer to scan the app, because it does not know it. Let it scan.
5. Install [Tailscale](https://tailscale.com/) on the phone and on the computer and sign in on both with the same account.
6. On the computer: **Settings > Devices > Connect phone**. On the phone: open **AIO** and scan the code that the computer shows now. It is another one than the QR code of the
   download. Compare the short code on both, then confirm on the computer with Windows Hello.

A practice at the first start shows how it works, without a computer.

## Updates

The app gets its new versions from your own computer, once that has a newer AIO: on Wi-Fi by itself, and it goes in while you do not use it. Android asks once to allow AIO
as a source (**Allow from this source**). Android takes an update only when it has the same signature as the app you have. You can also install the newer `aio.apk` over it, as above.

After an update, open the app once to use your voice again; messages come without that.

## What it may do

| Permission | For |
|---|---|
| Camera | the QR code. The picture stays on the phone |
| Notifications | questions and permission requests, and the line that says that the app is connected |
| Microphone, Bluetooth | only for voice, which is optional and off at first. Speech is recognised on the phone, with a model that you download yourself |
| Show over other apps | only for the floating button, which is optional |
| Run in the background, no battery limits | to stay connected |
| Install apps | its own updates from your computer |

It has no account, no advertising and no analytics. More in [Privacy](../PRIVACY.md).

## When it does not work

| What you see | What to do |
|---|---|
| "App not installed" | an app with the same id and another signature is there: remove that one first. You then have to pair again |
| "App not compatible with your phone" | the phone has an older Android than 13, or no arm64 processor |
| Android or the maker of the phone does not let you install files at all | some makers and organizations switch it off; look for "install unknown apps" in the settings of the phone. A phone that an organization manages: ask its administrator |
| The app does not find the computer | it says what it found. Mostly: Tailscale is off, or signed in with different accounts |

## Remove it

Take the phone away on the computer first (**Settings > Devices**, **Revoke**), then uninstall the app as any other one. With that, its key and its settings are gone from the phone.

Google has announced that from 2027 on Android will ask every maker of an app for a proof of identity, also outside the Play Store. What that means for this app will stand here in time.
