# Security

Remote Help Me is a family remote-help app. Please do not open public
issues with exploit details. Use GitHub private vulnerability reporting
if enabled, or contact the owner directly.

Design rules that must not regress:

- Help sessions are same Wi-Fi only; no session server or outside
  session endpoints.
- The static help-link page carries no code or secret, has no
  forms/tracking, and is not fetched by the app. It only opens the
  Allow screen.
- Optional request notifications are off by default. When the phone
  owner turns them on, only authenticated saved trusted contacts on
  the same Wi-Fi can send an expiring, replay-protected request.
  Accept only opens the Allow flow.
- Approval and Android Share-screen consent every session; control is
  a separate switch.
- Unknown requesters get Security Check with NO first.
- Banking pause clears/blocks control, highlights and messages.
- No microphone. No listening service when the setting is off.
- History records counts only, never content or message text.
- Never commit signing keys, passwords or personal data.
