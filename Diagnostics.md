[Home](https://github.com/asalemo/idle-master-rust/wiki/Home) · [Français](https://github.com/asalemo/idle-master-rust/wiki/Diagnostics-FR)

# Troubleshoot a stalled game

**2.3.1 · [Catalog and artwork](https://github.com/asalemo/idle-master-rust/wiki/Catalog-and-artwork)** — Find a game and see why an icon sometimes replaces its cover.

**[Updates and rollback](https://github.com/asalemo/idle-master-rust/wiki/Updates)** — Enable automatic checks and learn which version starts if an update fails.

**[Library audit](https://github.com/asalemo/idle-master-rust/wiki/Library-audit)** — Look up an AppID and find out why a game is missing from the queue.

## Diagnostics without signing in

Choose **Diagnostics** on the sign-in screen. It checks the bundled files, readability of the local Steam library index and detected active game count. It also shows your rotation delay. **Refresh** repeats these checks without signing in, unlocking a vault or starting a game. Unverified means the information is unavailable.

**Background games.** Idle Master continues with a warning by default and skips games already running. It manages one game at a time. If you enabled automatic pause, **Continue anyway** disables that preference. The initial rotation delay is **1 h** with no change. Existing preferences are preserved. A shorter delay moves through the queue sooner without accelerating drops.

**Tracked by Steam** means the local client detects the game. The bottom bar shows elapsed time between badge checks. **Diagnostics** records tracking changes. A missing signal alone cannot prove that the game stopped. Check the badge and inventory. Ordinary play generally does not replenish drops once the counter reaches zero. [Steam boosters](https://steamcommunity.com/tradingcards/faq/?l=english) are randomly distributed to eligible accounts.

## What to check next

- **Session rejected** — sign in again using QR. Never share cookies.
- **Unknown count** — choose Check counters in Diagnostics. A missing count is different from zero.
- **Delay reached** — check the last change and the next game. Rotation alone does not confirm a drop.

[Installation and language](https://github.com/asalemo/idle-master-rust/wiki/Install) · [Steam sign-in and privacy](https://github.com/asalemo/idle-master-rust/wiki/Sign-in) · [Verify cards and rotation](https://github.com/asalemo/idle-master-rust/wiki/Rotation)
