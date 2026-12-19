[Home](https://github.com/asalemo/idle-master-rust/wiki/Home) · [Français](https://github.com/asalemo/idle-master-rust/wiki/Mises-a-jour) · [Download 2.3.1](https://github.com/asalemo/idle-master-rust/releases/tag/v2.3.1)

## Enable automatic checks

**Checks are automatic once enabled. Downloads always require your approval.** If you use 2.1.0 or earlier, [install 2.3.1 manually](https://github.com/asalemo/idle-master-rust/wiki/Install) once. The steps below also apply to portable builds.

1. Click the gear icon and open **Settings → Updates**.
2. Enable **Automatically check for updates**. This option is off by default.
3. To check immediately, click **Check now**. You can also use this button with automatic checks turned off.

When enabled, Idle Master checks GitHub once per launch after the first successful badge scan. If no scan succeeds, use the manual button. The check sends no Steam data to GitHub. Only newer stable releases for your system are offered.

## Update without interrupting the queue

1. When a release is available, open **Settings → Updates**. Click **Download** next to the version number and confirm. Your queue continues during the download.
2. Wait for **Update ready**. The app verifies the Ed25519 signature on the manifest and checks the package against its SHA-256 digest. If verification fails, the current version stays in place.
3. After the queue finishes, quit Idle Master completely. If you minimized it to the system tray, choose **Quit** from the tray icon menu. Minimizing alone does not activate the update.
4. Reopen **the same shortcut**. The version number in **Settings** shows which version started.

Keep the original installation or extracted portable folder. It remains the entry point. Updates live in `.idle-master-updates` under your home directory. Preferences and saved sessions stay in place, though Steam may still ask you to sign in again.

## When does the previous version return?

The launcher waits for the interface to start and the app to confirm that the bundled engine and Steam library are present.

| Situation | What happens |
|---|---|
| The package is damaged or the new version fails before confirming startup | The launcher tries the last confirmed version, then the original installation if needed. |
| No confirmation within 60 seconds | The launcher leaves the process running and skips this version on the next launch. Quit normally if possible, then reopen the shortcut. |
| A problem occurs after startup was confirmed | Automatic rollback does not cover this case. See [Diagnostics](https://github.com/asalemo/idle-master-rust/wiki/Diagnostics). |

**Example.** You install 2.2.0 manually. If the first integrated update fails at startup, the launcher can reopen 2.2.0. It will not automatically switch to a separately installed copy of 2.1.0.

There is no button to select an older version. Rollback affects program files only. It does not restore earlier settings or queue progress. To keep an interrupted selection, see [queue recovery](https://github.com/asalemo/idle-master-rust/wiki/Rotation).
