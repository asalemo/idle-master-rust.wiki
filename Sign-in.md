[Home](https://github.com/asalemo/idle-master-rust/wiki/Home) · [Français](https://github.com/asalemo/idle-master-rust/wiki/Connexion)

# Steam sign-in and privacy

## Test one game with Steam

- Use the same account in the Steam desktop client and Idle Master. For this isolated test only, close other games if practical. The settings gear lets you change language or disable Steam artwork before signing in. When enabled, the Steam image server receives displayed AppIDs.
- **Steam QR code** — choose **Sign in to Steam**, scan the QR from the official Steam window with Steam Guard and review the request on your phone. Leave the window open and choose **Use this session** within three minutes. **Stop** cancels the request.
- **Manual entry** — a `sessionid` alone cannot authenticate you. Prefer the QR code. For manual entry, use only your own `steamLoginSecure` value in the masked field, then **Read badges**. Never share that value, a QR or a password. **Saved session** uses the Rust vault. The C# source is optional on Windows.
- Reading badges starts no game. Compare the selected game's remaining drops with its Steam badge. Choose **Select only this game**, verify that exactly one game is selected and choose **Start**. Activity can be visible on Steam and affect playtime. **Stop** ends the pass. A pending request can take up to 20 seconds to finish.
- Decreases are estimates. Check inventory for actual deliveries. Three minutes tests rotation. Steam decides when to award cards.

## Saved sessions and counters

Windows suggests the saved Rust session if the file exists, or **C# 1.12** if only that file exists. The C# source is read-only. On macOS and Linux a preference remembers previous use of a saved session without unlocking the vault at startup unless you opt into reading badges or resuming a queue on startup. Check the source, then choose **Read badges** to validate it with Steam. If it is missing or rejected, choose another source, QR code or manual entry. No other source is tried automatically.

To open the library directly next time, choose **Saved session**, enable **Read my badges on startup**, then click **Read badges**. This option is also available in **Settings**. It starts no games. Automatic queue recovery already includes this check. If you entered only a `sessionid`, **Use saved session** clears the field and verifies the available Rust session. If Steam rejects it, sign in again using the QR code.

When you choose **Remember on this device**, wait for the badge scan to finish. **Diagnostics** confirms when the session is saved and when Steam accepts it on a later visit.

After the list loads, the progress bar tracks individual checks. Idle Master spaces out requests and checks up to 24 non-private games with unclear counters. **Diagnostics** shows confirmed counters, remaining unknowns and deferred checks. **Check counters** runs a full pass. Zero removes a game from the queue. Unreadable counts remain unknown and do not enter the total. Starting a pass rechecks missing counts only for selected games.

## Privacy, recovery and errors

**Remember on this device** is optional. Changing session or closing the app clears a temporary session. Opting in uses protected system storage after validation. **Settings → Forget session** asks for confirmation before removing the Rust session and its local queue. This does not revoke a session on Steam. Diagnostics stay in memory and exclude secrets. Preferences are local.

**Save the queue if interrupted** defaults to off and requires a saved session. Enable it, start a pass, skip one game and stop during the second. Refresh in the same mode. **Restore queue** loads the selection for review. In manual mode, **Resume** starts a fresh pass. Timers and statistics start over.

For live use, the vault protects the account number, timestamp and remaining AppIDs. A snapshot is valid for 24 hours after the last game boundary. Expiration prevents reuse without immediate erasure. A new run replaces it. Completion, disabling recovery or **Delete saved queue** clears it. Temporary sessions and C# imports cannot opt in.

Detection of another game can pause a pass. The rotation timer excludes paused time. It continues when the badge count is unchanged on resume and resets when the count has changed. **Diagnostics → Check counters** checks unresolved badges. Failed privacy checks and expired sessions stop a pass. Check your connection and read the badges again. Unattended recovery requires prior opt-in.

[Installation and language](https://github.com/asalemo/idle-master-rust/wiki/Install) · [Verify cards and rotation](https://github.com/asalemo/idle-master-rust/wiki/Rotation) · [Troubleshoot a stalled game](https://github.com/asalemo/idle-master-rust/wiki/Diagnostics)
