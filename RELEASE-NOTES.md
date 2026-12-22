# Release notes

Optional help-request notifications for family who cannot find the app.

## What is new

- **Listen for help requests** in Settings on the family phone. It is **off by default**: off means no listener service and no extra battery use.
- When turned on, a trusted helper on the same Wi-Fi can tap **Request help — notify [name]** on the contact card. The family phone shows **Accept / Decline**.
- **Accept only opens the Allow screen.** Nothing is shared until family taps Allow, approves the helper, approves Android screen sharing, and separately enables control.
- Battery warning is shown before turning it on. While on, it uses some battery listening on Wi-Fi and shows a small ongoing notification with **Turn off**.
- Same Wi-Fi only. No push server, account or internet route. Only saved trusted contacts can request; requests are authenticated, expire after 90 seconds, cannot be replayed, and are rate-limited.
- Tap-to-open help link and app-name choice from v1.6 remain.
- New foreground-service type permission is only for this optional listener. No microphone, location, contacts, SMS or broad storage permission.

## Simple test

1. Install v1.7 on both phones and join the same Wi-Fi.
2. Family phone: **Settings → Listen for help requests → Turn on**. Allow notifications.
3. Close the app on the family phone.
4. Helper phone: open the family contact card and tap **Request help — notify [name]**.
5. Family taps **Accept**, then **Allow remote help**, approves the helper and Android screen sharing.
6. Turn listening off in Settings or from the ongoing notification to stop extra battery use.

After a phone restart, open the app once so listening can restart.

APK: `Remote-Help-Me.apk`, 19392478 bytes
SHA-256: `62f30f84c6c190a0ec1f3a8b5047d989ff4d61f224ada1b73a33c1f24ccd6e59`

## Remote Help Me v1.6 (versionCode 31)

- Tappable help link for WhatsApp, text and email: the helper sends
  `https://imtherealmark.github.io/remote-help-me/allow.html`. The simple
  page has one huge **Open help app** button for family who cannot find
  the app. Tapping it opens the big Allow remote help screen only.
- The page and links are not keys: no code, name, contact ID or secret,
  no forms or tracking on the page, and the app does not fetch the page.
  Opening the link starts no listening, sharing or connection. All
  approvals remain: Allow, approve the helper, Android Share-screen
  consent, and separate Enable control.
- App name choice now changes the title at the top of the start screen
  straight away, as well as the home-screen name. Same app, icon and
  saved people.
- No new permission or background work. Help sessions remain same-Wi-Fi
  only, with no session server or account.

APK: Remote-Help-Me.apk, 19376094 bytes,
SHA-256 f8723eb65d8df2e369a7cc3aae7c9007242ca5e21e4a4bf39dca5a13017aace9

## Remote Help Me v1.4 (versionCode 28)

- Bulk uninstall in Tools: controller ticks up to 20 removable apps,
  host approves the full list, then Android shows its own uninstall
  prompt for each app. Cancelling offers Skip or Stop. No silent
  removal, root or Device Owner. System, banking/finance, default
  home/dialer/SMS/browser, device-admin, accessibility and this app
  are protected. History records counts only.
- Home-screen name switch in Settings: choose Remote Help Me or
  Mark Help Me. Same app, icon and saved people; choice is remembered
  on that phone and the launcher may take a moment to refresh.
- New permission REQUEST_DELETE_PACKAGES only lets the app ask
  Android for its uninstall prompt; it cannot remove apps silently.

APK: Remote-Help-Me.apk, 19326942 bytes,
SHA-256 12ac8cddb27b819742e462ffbaeab6836a1d6620f3974bbf7b8a3099a1e716fa

## Remote Help Me — final build (versionCode 16)

- Numbered highlights: tap places 1, 2, 3... on the host screen,
  mirrored on the controller; markers disappear after ~8 seconds and
  numbering restarts at 1 once all are gone or cleared.
- Annotate (directly under Highlight): optional message next to a
  marker, edit/clear via Save to last highlight; never stored.
- Banking pause clears/blocks markers and messages; session end
  clears them. Pointer unchanged.
- Earlier: app-wide redesign, controller sidebar session, Open app,
  zoom + Move view, patient waiting wording, short approval screens,
  helper mode + nearby quick connect, QR contacts, self-check, safe
  screenshot, file send, audit history.

APK: Remote-Help-Me.apk, 19326942 bytes,
SHA-256 566d4f27d8e443922170dc8deb025293c272948967719b3f5549e5b7ce6f82fc

## Helper setup (the Muse confirmation)

Anyone can be the helper — the app is not tied to one person.

1. On **both** phones, open **Settings → Device mode → Set up helper**.
2. Confirm who built the app: type **Muse** (capital letters do not matter).
3. Enter the **helper name** (for example, Alex). Everywhere the app previously said "Mark", it now says that chosen name: "Ask Alex for help", "You are Alex", "Alex will fix it! Please be patient."
4. On the helper's own phone, tap **"I am [name] — this is my phone"**. That turns on helper mode (black faint-pattern background, nearby quick connect).
5. On a family phone, tap **"Add [name] as a trusted person (family phone)"**, then scan the helper's QR code or type their contact ID.

The Muse question is a **family/simplicity gate, not strong security** — it stops the helper setup being picked by accident. The real protection is unchanged: same Wi-Fi only, the family member approves every session, Android asks again before screen sharing, and remote control is a separate switch they turn on.
