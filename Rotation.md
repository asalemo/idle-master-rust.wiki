[Home](https://github.com/asalemo/idle-master-rust/wiki/Home) · [Français](https://github.com/asalemo/idle-master-rust/wiki/Rotation-FR)

# Verify cards and rotation

## Verify cards and rotation

1. In **Settings**, leave **Check new cards in Steam inventory** enabled. This is on by default. Notifications and history are optional. Pick two non-private games and note each Steam badge count.
2. Set rotation to **3 min**. You can browse and search the preliminary library while individual checks run. Wait for the final selection before starting. **Diagnostics** separates the 2024 Summer and Winter Sale badges from absent, empty and unrecognized game counters.
3. In **Statistics**, compare decreases with **Cards seen in inventory**. The engine takes an in-memory baseline at the beginning of the pass. After a decrease it looks for new cards from the same game. Trades or purchases may add cards too, so avoid both during the test. If Steam is slow or returns an incomplete inventory, check Steam directly. A badge decrease alone never confirms receipt.
4. After 180 active seconds without a change, **Diagnostics** should show the rotation. A decrease resets the timer. Pauses suspend it. The estimate uses the last two active hours and requires at least three drops during that time.
5. Record the game, before and after counts, new cards visible in Steam, rotation time and next game. Restore **1 h** after testing. Rotation without a new card does not confirm delivery.

**Background operation.** The tray button hides the window after creating the icon. Restore or quit from its menu. Relaunching the program also restores it. Closing the window normally ends the pass. Login startup only opens the application by default. Resume on open is a separate choice.

**Local data.** Optional history stores daily confirmed totals across all accounts on this device. Disable it or use **Clear history** to delete it. Days outside the last 30 calendar days are removed on startup or the next write. Notifications omit account and game names. Your operating system may retain them. Inventory data stays in memory during the pass.

## Rotation and statistics

1. In **Settings → Rotation profile**, **Balanced** starts at 60 min. **Large library** starts at 30 min and selects yield sorting. After observing at least two drops for a game, the engine waits twice its mean active time per card, rounded up to a minute and limited to 30–120 min or 15–45 min respectively. **Quiet** waits 2 h. Changing the delay selects fixed mode. The footer shows the applied limit.
2. **Diagnostics** reads Steam playtime alongside the badge. Several unchanged readings over 15 min, or 65 min for whole hours, are a hint. Steam updates can lag. Missing or unchanged playtime never causes rotation by itself.
3. To test deferral, select one game, set **3 min**, and complete two passes with no drops, starting it again between passes. It stays visible but leaves the selection for 24 h. Choose **Retry now** or add the game individually. Progress resets attempts. Manual skips do not count.
4. **Statistics** separates badge decreases from new inventory cards. Today and week since Monday use local time and receipts since launch or saved on this device. The hourly rate excludes pauses. **Possible booster packs** lists non-private games with explicit zero counts. Search by name or AppID. Only [Steam](https://steamcommunity.com/tradingcards/faq/) confirms eligibility.
5. **Local badge cache** defaults to off. Enable it and refresh twice within 10 min. Diagnostics shows reused individual counts for ambiguous rows. **Check counters**, automatic recovery and live starts always get fresh data. AppIDs, durations, drops, attempts and last counts linked to an account fingerprint are usable for 24 h. Expired data is discarded on read. Disabling the cache erases the stored copy. Without it, learning and deferrals last only in memory.
6. To test **Resume on open**, remember a Rust session and enable queue saving. After a manual stop, re-enable automatic recovery and reopen the app. It verifies the account and saved selection. Saved games get priority within the 24 automatic checks for missing counters. The displayed count excludes deferred games and the remaining games keep their saved order. If none qualify, no other library game replaces them. Choose **Cancel** within 10 s or let the pass begin. Without a valid snapshot no game starts. **Stop** disables automatic recovery.

| Game | Badge before → after | New cards | Unchanged time | Next game |
|---|---|---|---|---|
| … | … | … | … | … |

[Installation and language](https://github.com/asalemo/idle-master-rust/wiki/Install) · [Steam sign-in and privacy](https://github.com/asalemo/idle-master-rust/wiki/Sign-in) · [Troubleshoot a stalled game](https://github.com/asalemo/idle-master-rust/wiki/Diagnostics)
