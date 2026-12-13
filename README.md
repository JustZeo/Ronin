<img src="assets/logo.png" width="88" alt="RONIN">

# RONIN

**Your Games. Your Rules.**

A Windows x64 launcher for your local games. Scan folders, choose launch files, customize artwork and track playtime in one library.

**[Official website](https://ronin-web-eight.vercel.app/)** · [Releases](https://github.com/JustZeo/Ronin/releases) · [Changelog](CHANGELOG.md) · [Report an issue](https://github.com/JustZeo/Ronin/issues/new/choose)

![RONIN home screen with the game carousel and library](assets/screenshots/home.jpg)

## v.0.1.1 for Windows x64

Compatible archives now extract in one 7-Zip pass, with each file checked against its expected size and checksum.

In **Discover**, choose **All genres → Free to play** to filter the catalog. Search and sorting work within the selection. Free games open a publisher website, catalog redirect or Steam listing when available.

Use **Downloads** for authorized direct links and local archives. RONIN prefers installed 7-Zip and supports standard ZIP files through Windows. Removing a cancelled entry clears its history and leaves files on disk.

## Get started

1. Download a Windows x64 build from Releases when available. GitHub’s source archives contain documentation and images only.
2. For the portable build, extract the entire archive to a writable folder. Keep `ronin-core.exe` beside `Ronin.exe` and open `Ronin.exe`.
3. Select **Add game → Scan a folder**. Check uncertain matches under **Library → Review** before launching.

Press **F11** for fullscreen. Hover over the home carousel to pause it, or click the active dot to keep the current game on screen.

## Update a portable installation

Open **Settings → About** to check for signed updates. Automatic checks run hourly while RONIN is open. Choose **Restart to update** when ready. Private releases require repository access and GitHub CLI sign-in.

Users of higher-numbered preview builds should install the latest stable version manually because version numbering has restarted.

For a manual update, close RONIN, including its tray instance, and back up the folder. Replace only the two executables. Keep your database, artwork, preferences and logs in place.

[Privacy](PRIVACY.md) · [Security](SECURITY.md) · [License](LICENSE.md) · [Third-party notices](THIRD-PARTY-NOTICES.md)
