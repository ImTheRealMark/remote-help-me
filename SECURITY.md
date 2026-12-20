# Security

Mark Help Me is a family remote-help app. Security reports are
welcome via GitHub private vulnerability reporting (enable it in
repository settings) or by contacting the owner directly. Please do
not open public issues with exploit details.

Design rules that must not regress:

- Same Wi-Fi only; no server or outside endpoints.
- Approval + Share-screen consent every session; control separate.
- Unknown requesters: Security Check, NO first.
- Banking pause clears/blocks control, highlights and messages.
- No microphone, no background work when closed.
- History: counts only, never content or message text.
- Never commit signing keys, passwords or personal data.
