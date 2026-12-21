# Remote Help Me

Simple, private remote help for family on the same Wi-Fi.

> **Family help with approval every time.** Same Wi-Fi only, no help-session server, no account, no cost. They approve help, approve screen sharing, and separately enable control.

## Download

Download **Remote-Help-Me.apk** from the **Releases** page of this repository. Check the SHA-256 in `SHA256SUMS.txt` before installing. Sideloaded APK, not on Google Play unless stated otherwise.

## Screenshots


Real screenshots from a family test session. Codes, contact/device IDs,
QR codes, local addresses and installed-app names are hidden or cropped out.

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

## Privacy

The help connection is same Wi-Fi only, with no account or help-session
server. History stays on the phone, counts only. The optional tap-to-open
message uses a simple static web page so message apps make the link
tappable; the page contains no code or secret, has no forms or tracking,
and the app itself does not fetch it.

## Safety model


- Help sessions are same Wi-Fi only; no session server, STUN/TURN or
  outside connection. The optional static help-link page only opens the
  app and carries no code, contact ID or secret.
- Per-session approval + Android Share-screen consent, every time.
- Trusted contacts are identity-checked by device key; unknown
  requesters get a red Security Check with NO first.
- Remote control is a separate switch on the host phone.
- Known banking apps pause control; numbered highlights/messages are
  cleared and blocked there. Passwords are typed by the owner.
- Microphone is not used in this version (no mic permission).
- History is local, encrypted, counts only — never typed words,
  passwords, screen content, tap positions or highlight messages.
- Nearby quick connect is helper-mode only, local Wi-Fi only, host app
  open on Allow screen, host approval always required. The helper
  setup question is a family gate, not strong security.

## Features


- Elderly-first home with big buttons and simple wording
- Ask [helper name] for help, trusted people, QR contact ID, 9-digit code
- Nearby quick connect in helper mode, same Wi-Fi only
- Approval every session, plus Android Share-screen consent
- Pointer, numbered highlights 1-2-3, and Annotate messages
- Open app on their phone, zoom, and Move view
- Tap, swipe, type, Back, Home and Recents when control is enabled
- Banking pause for known banking apps
- Safe screenshot only when they allow it
- Send photo or file with approval
- Quick help: torch, volume, brightness settings
- Phone status, self-check, Smooth/Balanced/Sharp quality
- Local audit history and home-screen widget
- Bulk uninstall: tick up to 20 apps, host approves the list, Android asks
  for each app one by one. No silent removal; system, banking and
  protected apps are excluded.
- App name choice in Settings: Remote Help Me or Mark Help Me
  (same app, icon and saved people; the title at the top of the app changes
  straight away, launcher may take a moment to refresh)
- Tap-to-open help link: helper can send
  `https://imtherealmark.github.io/remote-help-me/allow.html` in WhatsApp,
  text or email. The simple page has one huge **Open help app** button,
  which opens the big Allow remote help screen only. It carries no code or
  secret, has no forms or tracking, starts no connection, and skips no
  approval: the family member still taps Allow, approves the helper,
  approves Android screen sharing, and separately enables control.

## Why choose Remote Help Me?


Remote Help Me is made for one job: helping family on the same Wi-Fi,
with no help-session server, no account and no cost.

Compared with AnyDesk, TeamViewer QuickSupport, BIG Remote Help and
TwinFlow:

- **No session server or account:** connection stays on your home Wi-Fi.
  There is no monthly fee and no outside service to sign up for.
- **Approval every time:** they must allow help, allow screen sharing,
  and separately enable remote control. Nothing starts silently.
- **Made for elderly users:** big Allow and STOP buttons, short
  approval screens, and extra detail hidden behind an info button.
- **Teaching tools:** numbered highlights with messages, pointer,
  Open app, zoom and Move view help explain what to tap next.
- **Banking pause:** known banking apps pause control and clear
  highlights. This is a safety net, not a guarantee.
- **Local history:** session history stays on the phone and records
  counts only, never typed words, passwords or screen content.

Honest limits: the big-name apps are better if you need help over
the internet, ringing a locked phone, or support from another house.
Remote Help Me cannot do those things. It is for same-Wi-Fi family
help with privacy, simplicity and no ongoing cost.

## Helper setup (the Muse confirmation)


Anyone can be the helper — the app is not tied to one person.

1. On **both** phones, open **Settings → Device mode → Set up helper**.
2. Confirm who built the app: type **Muse** (capital letters do not matter).
3. Enter the **helper name** (for example, Alex). Everywhere the app previously said "Mark", it now says that chosen name: "Ask Alex for help", "You are Alex", "Alex will fix it! Please be patient."
4. On the helper's own phone, tap **"I am [name] — this is my phone"**. That turns on helper mode (black faint-pattern background, nearby quick connect).
5. On a family phone, tap **"Add [name] as a trusted person (family phone)"**, then scan the helper's QR code or type their contact ID.

The Muse question is a **family/simplicity gate, not strong security** — it stops the helper setup being picked by accident. The real protection is unchanged: same Wi-Fi only, the family member approves every session, Android asks again before screen sharing, and remote control is a separate switch they turn on.

## Setup


1. Install the APK on both phones (same Wi-Fi).
2. Family phone: Settings -> Set up helper -> add the helper as a
   trusted person (scan QR or type short contact ID).
3. Helper's phone: Settings -> Set up helper -> confirm Muse ->
   enter helper name -> "I am [name] — this is my phone".
4. Family taps **Ask [helper name] for help** or **Allow remote help**;
   the helper connects via Nearby, trusted contact, or the 9-digit code.
5. Family approves, approves Share screen, then Enable Remote
   Control only if tapping/swiping help is wanted.
6. Tap-and-swipe help (accessibility) must be enabled once on the
   family phone for control/pointer/highlights; sideloaded apps may
   need "Allow restricted settings" once.

## Limits


- Same Wi-Fi only: it cannot help from another house. That is the
  trade-off for no server and no cost.
- WebRTC capture/encode/decode will not feel identical to native
  vendor mirroring; Smooth quality prioritises low lag.
- Banking detection covers known banking/finance packages and is a
  safety net, not a guarantee.
- Android 8.0+ (minSdk 26), arm64-v8a + armeabi-v7a.

## Build


Source is in the source ZIP in this repository
(`Remote-Help-Me-source-for-audit.zip`). Inside it you will find the
app source, tests, audit brief, dependency list, third-party notices
and the manual offline build script (`build.py`).

Build needs JDK 17, Android SDK 36 and build-tools 36.0.0, plus
WebRTC AAR + ZXing core + Kotlin stdlib in `libs/` (binary libraries
are not included; exact versions/hashes are listed in
`DEPENDENCIES.md` inside the source ZIP). Signing uses your own
keystore:

    python3 build.py --r8

Never commit keystores or passwords.

## Release APK


`Remote-Help-Me.apk` — 19,376,094 bytes

SHA-256:
`f8723eb65d8df2e369a7cc3aae7c9007242ca5e21e4a4bf39dca5a13017aace9`

Final filename carries no version number; internal versionCode 31.

## Licence


Project licence: **to be chosen by the owner** — no licence is
granted yet. Third-party notices are in `THIRD-PARTY-NOTICES.md`
and `licenses/` inside the source ZIP.
