[Home](https://github.com/asalemo/idle-master-rust/wiki/Home) · [Français](https://github.com/asalemo/idle-master-rust/wiki/Installer)

# Installation and language

## Installation

On the [2.3.1 release page](https://github.com/asalemo/idle-master-rust/releases/tag/v2.3.1), choose one package for your system. Compare its hash with `SHA256SUMS.txt` using `Get-FileHash` on Windows, `shasum -a 256` on macOS or `sha256sum` on Linux. The update manifest is signed with Ed25519. Windows has no Authenticode signature and the Mac app is not notarized. Follow your system’s security policy.

**Install the application**

- On Windows x64 the MSI installs for the current user and adds **Idle Master Rust** to the Start menu. Desktop shortcuts stay untouched. WebView2 must be available.
- On Apple Silicon open the DMG and drag **Idle Master.app** into **Applications**. This build lacks Apple notarization. Follow system warnings.
- On Ubuntu 24.04 x64 open the DEB with your package manager and find **Idle Master Rust** in the application menu.

**Use the portable build**

Extract the inner ZIP or tar.gz into a fresh folder.

- **Windows x64** — launch `idle-master-desktop.exe` with WebView2 installed. Keep the engine and `steam_api64.dll` beside it.
- **macOS Apple Silicon** — open `Idle Master.app`. The app has an ad hoc signature and lacks Apple notarization. If your system policy blocks it, use a trusted local build.
- **Linux x64** — extract with `tar -xzf` to preserve executable permissions. Run `./idle-master-desktop` in a graphical session with WebKitGTK 4.1. Keep the engine and `libsteam_api.so` in the same folder.

If the installation is incomplete, extract everything together and choose **Check files**. This checks that the engine and Steamworks library are present and nonempty.

## Language, browsing and updates

Choose any of ten languages using the gear icon. The interface switches immediately. Above 100 games, the arrows change the page. Search, select matches and totals still cover the whole list. Click the current game in the bottom bar to return to its page.

Use **Settings → Updates → Check now**. Automatic checks are off by default. When enabled the app contacts GitHub once per launch after the first successful badge scan, without sending Steam data. The check looks for stable Rust builds for your platform. Choose **Download** and confirm. Quit after the update is ready, then reopen the same shortcut. See [Updates and rollback](https://github.com/asalemo/idle-master-rust/wiki/Updates). Find other prereleases on [GitHub](https://github.com/asalemo/idle-master-rust/releases).

**Linux x64 AppImage.** The host provides GTK 3, WebKitGTK 4.1, D-Bus and OpenSSL 3. Optional storage needs Secret Service. After verification, run `chmod +x IdleMaster-2.3.1-linux-x64.AppImage`, then `./IdleMaster-2.3.1-linux-x64.AppImage`. Without FUSE, append `--appimage-extract-and-run`. Append `--self-test` to check libraries and the offline engine without starting Steam. The Debian 12 and Fedora 44 checks use this command.

[Steam sign-in and privacy](https://github.com/asalemo/idle-master-rust/wiki/Sign-in) · [Verify cards and rotation](https://github.com/asalemo/idle-master-rust/wiki/Rotation) · [Troubleshoot a stalled game](https://github.com/asalemo/idle-master-rust/wiki/Diagnostics)
