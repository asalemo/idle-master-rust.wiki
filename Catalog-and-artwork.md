[Home](https://github.com/asalemo/idle-master-rust/wiki/Home) · [Français](https://github.com/asalemo/idle-master-rust/wiki/Catalogue-et-pochettes) · [Version 2.3.1](https://github.com/asalemo/idle-master-rust/releases/tag/v2.3.1)

## Find a game

After the badges load, open **Catalog → Include account games** while the queue is stopped. Search by title or AppID, then select a game to see its details. **Check this AppID** reads the badge without starting the game.

The catalog combines badges, installations detected on this computer and games returned by Steam on request. Its total can differ from your account total. The queue only lists games selected for card drops.

- Choose **Installed**, **Not installed** or **Cards left** from **All**. Narrow the results with **Filter by reason**.
- **0** means Steam reports no regular drops left. **—** means the count is unknown. [Why is a game missing from the queue?](https://github.com/asalemo/idle-master-rust/wiki/Library-audit)
- Select **Check boosters** before filtering by **Eligible according to Steam**. **Unverified** does not rule out eligibility.
- **Show more** adds the next 50 rows. Search already covers the entire loaded list. Private titles stay hidden.

## Why does the cover look different?

Idle Master stops at the first image it can display.

1. **Local cover** — Steam can store this in a nested folder or use a localized version.
2. **Online cover** — Idle Master requests the portrait from Steam.
3. **Local banner** — the full landscape image fits inside the cover area so the title stays readable.
4. **Online banner** — Steam may still have a banner for a game with no portrait.
5. **Local icon** — small icons keep their original size to avoid stretching.

If none loads, the game’s initials appear. This can happen with old beta builds. You can still check the badge.

## If all images are missing

Check **Settings → Show Steam artwork**. Turning it off disables both local image reads and online artwork requests. When enabled, online image requests send the AppID to Steam. The badge cache setting only affects counters.
