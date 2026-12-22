# Remote Help Me

**Simple remote help for family on the same Wi-Fi.**

Big buttons. Plain words. Approval every time. No session server, no account and no cost.

> The person being helped always stays in control. They approve the helper, approve screen sharing, and separately switch on tap-and-swipe control.

## Start here

1. **Install** `Remote-Help-Me.apk` from the latest release on both phones.
2. **Put both phones on the same Wi-Fi.**
3. **Set up the helper once** using the steps below.
4. Family taps **Allow remote help**, or the helper sends the tap-to-open link.
5. Family approves the helper and Android screen sharing. Tap **STOP** any time to end.

**Download:** open the **Releases** page and download `Remote-Help-Me.apk`. It is a sideloaded APK and is not on Google Play unless stated otherwise. Check it against `SHA256SUMS.txt` if you want to verify the file.

## Screenshots

Real screenshots from a family test session. Codes, contact/device IDs, QR codes, local addresses and installed-app names are hidden or cropped out.

| Helper home | Security Check |
|---|---|
| <img src="screenshots/home-helper-mode.jpg" width="360" alt="Helper home screen"> | <img src="screenshots/security-check.jpg" width="360" alt="Security Check approval screen"> |

| Active session | Controller highlights |
|---|---|
| <img src="screenshots/session-active.jpg" width="360" alt="Active session with STOP SHARING"> | <img src="screenshots/controller-highlights.jpg" width="360" alt="Controller with numbered highlights"> |

| Tools | Bulk uninstall |
|---|---|
| <img src="screenshots/controller-tools-uninstall.jpg" width="420" alt="Controller Tools with Uninstall apps"> | <img src="screenshots/bulk-uninstall-picker.jpg" width="360" alt="Bulk uninstall app picker with names hidden"> |

| Home-screen name choice | How you are protected |
|---|---|
| <img src="screenshots/settings-name-switch.jpg" width="360" alt="Settings home-screen name choice"> | <img src="screenshots/protection.jpg" width="360" alt="How you are protected"> |

## Which phone does what?

| Family phone | Helper phone |
|---|---|
| Taps **Allow remote help** | Taps **Help [name]** or sends a request/link |
| Approves the helper by name | Sees the family phone screen after approval |
| Approves Android screen sharing | Can point, highlight and explain |
| Separately enables tap-and-swipe control | Can tap/swipe/type only if control is enabled |
| Can tap **STOP** at any time | Cannot start silently |

## Two easy ways to start

### 1. Tap-to-open help link

Best when family cannot find the app.

1. Helper opens the family contact card.
2. Helper taps **Send tap-to-open link** and sends it by WhatsApp, text or email.
3. Family taps the link, then the huge **Open help app** button.
4. The app opens on **Allow remote help**. Family taps Allow and approves the helper.

The link is:

`https://imtherealmark.github.io/remote-help-me/allow.html`

The page is a simple static page with one big button. It has no code, name, contact ID or secret, no forms and no tracking. The app does not fetch the page. Opening it starts no connection and skips no approval.

### 2. Optional request notifications

Best when family often cannot find the app and both phones stay on the same Wi-Fi.

1. On the family phone, open **Settings → Listen for help requests**.
2. Read the battery warning, then turn it **on**. It is **off by default**.
3. Helper opens the family contact card and taps **Request help — notify [name]**.
4. Family gets an **Accept / Decline** notification.
5. **Accept only opens the Allow screen.** Family still taps Allow, approves the helper, approves Android screen sharing, and separately enables control.

Battery, plainly:

- **Off:** no listener service and no extra battery use.
- **On:** some battery use while listening on Wi-Fi. A small ongoing notification shows it is on and has a **Turn off** button.
- Same Wi-Fi only. No push server, account or internet route.
- After a phone restart, open the app once so listening can restart.

Only saved trusted contacts can send a request. Requests are authenticated, expire after 90 seconds, cannot be replayed, and are rate-limited.

## First setup, once

Anyone can be the helper. The app is not tied to one person.

### Helper phone

1. Open **Settings → Device mode → Set up helper**.
2. Confirm who built the app: type **Muse**. Capital letters do not matter.
3. Enter the helper name, for example Alex.
4. Tap **I am [name] — this is my phone**.

### Family phone

1. Open **Settings → Device mode → Set up helper**.
2. Confirm who built the app: type **Muse**.
3. Enter the same helper name.
4. Tap **Add [name] as a trusted person (family phone)**.
5. Scan the helper phone QR code, or type the helper contact ID from **Settings → Your contact ID** on the helper phone.

The Muse question is a family/simplicity gate, not strong security. It stops helper setup being picked by accident. Real protection is same Wi-Fi only, trusted-contact identity checks, approval every session, Android screen-share consent and separate control.

### Tap-and-swipe control

Viewing and highlights work without remote control. For the helper to tap, swipe or type:

1. On the family phone, open **Settings → Tap-and-swipe help settings**.
2. Enable **Remote Help Me control** in Android Accessibility settings.
3. Sideloaded apps may need **Allow restricted settings** once.
4. During each session, family still taps **Enable control** separately.

## Safety and privacy

- **Same Wi-Fi only.** Help sessions do not use a session server, STUN/TURN, account or outside connection.
- **Approval every time.** Allow, approve helper, Android Share-screen consent, then separate Enable control.
- **Trusted contacts** are identity-checked by device key. Unknown requesters get a red Security Check with **NO** first.
- **Banking pause.** Known banking apps pause control and clear/block highlights and messages. This is a safety net, not a guarantee. Passwords should be typed by the phone owner.
- **No microphone.** This version has no microphone permission.
- **Local history.** History stays on the phone, is encrypted, and records counts only: never typed words, passwords, screen content, tap positions or highlight messages.
- **Nothing listening by default.** Optional request notifications are off unless the family phone owner turns them on in Settings.
- **Tap link carries no secret.** It only opens the Allow screen.

## Features

- Elderly-first home screen with big buttons and simple wording
- Ask helper for help, trusted people, QR contact ID and 9-digit code
- Tap-to-open WhatsApp/text/email help link
- Optional trusted-contact request notifications, off by default
- Nearby quick connect in helper mode, same Wi-Fi only
- Pointer, numbered highlights 1-2-3 and Annotate messages
- Open app, zoom and Move view
- Tap, swipe, type, Back, Home and Recents when control is enabled
- Banking pause for known banking apps
- Safe screenshot only when family allows it
- Send photo or file with approval
- Quick help: torch, volume and brightness settings
- Phone status, self-check and Smooth/Balanced/Sharp quality
- Local audit history and home-screen widget
- Bulk uninstall: tick up to 20 apps, family approves the list, Android asks for each app one by one. No silent removal; system, banking and protected apps are excluded.
- App name choice: **Remote Help Me** or **Mark Help Me**. Same app, icon and saved people. The title at the top of the app changes straight away; the launcher may take a moment to refresh.

## Honest limits

- Same Wi-Fi only: it cannot help from another house. That is the trade-off for no server and no cost.
- It cannot ring a locked phone or start silently.
- Request notifications need the family phone to have listening turned on, notifications allowed, and both phones on the same Wi-Fi. Guest Wi-Fi/client isolation, VPNs and router discovery blocking can stop local finding.
- Banking detection covers known banking/finance packages and is a safety net, not a guarantee.
- Screen quality will not feel identical to native vendor mirroring. Smooth quality prioritises low lag.
- Android 8.0 or newer, arm64-v8a and armeabi-v7a.

## Permissions

| Permission | Why |
|---|---|
| Internet / network state / Wi-Fi multicast | Same-Wi-Fi discovery and direct phone-to-phone connection. No session server. |
| Notifications | Session Stop notification and optional Accept/Decline help requests. |
| Foreground service / media projection | Keeps an approved screen-sharing session visible with Stop. |
| Foreground service special use | Only for the optional request listener the owner turns on in Settings. Off by default. |
| Camera | Only while scanning a trusted person QR code in the app. Nothing recorded. |
| Request delete packages | Only asks Android to show its own uninstall prompt. No silent removal. |

No microphone, location, contacts, SMS or broad storage permission.

## Build from source

Source is in `Remote-Help-Me-source-for-audit.zip`. It contains app source, tests, the static help-link page and the manual offline build script.

Build needs JDK 17, Android SDK 36 and build-tools 36.0.0, plus WebRTC AAR, ZXing core and Kotlin stdlib in `libs/`; binary libraries are not included in the source ZIP. Signing uses your own keystore.

```sh
python3 build.py --out Remote-Help-Me.apk
```

Never commit keystores or passwords.

## Release APK

`Remote-Help-Me.apk` — 19,392,478 bytes

SHA-256: `62f30f84c6c190a0ec1f3a8b5047d989ff4d61f224ada1b73a33c1f24ccd6e59`

Final filename carries no version number. Internal versionCode 32.

## Licence

Project licence: **to be chosen by the owner**. No licence is granted yet. Third-party components keep their own licences.
