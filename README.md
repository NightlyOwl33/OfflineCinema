# Offline Cinema

A desktop download queue and offline media library for Windows 10/11 x64 and macOS 14 or later (Apple silicon and Intel). The interface is available in Ukrainian and English.

[Download the latest release](https://github.com/NightlyOwl33/OfflineCinema/releases/latest)

## Installation

Choose a platform ZIP under **Assets**. The GitHub-generated source archives contain the public documentation only.

- **Windows** — Extract the entire Windows x64 Portable ZIP to a writable folder. Keep `Offline Cinema.exe` next to `resources`. Run the EXE. If prompted, install Microsoft Edge WebView2 Runtime.
- **macOS** — Extract the Universal macOS ZIP and drag `Offline Cinema.app` into Applications. The updater needs write access to the enclosing folder. You can also use a writable Applications folder in your home directory.

The Windows build has no Authenticode certificate. The macOS app is ad-hoc signed and has no Apple Developer ID or notarization. Your operating system may display a warning or block launch. Verify the source and the SHA-256 digest on the release page before running a download.

## Switch languages

Ukrainian is the default. Go to **Налаштування → Мова інтерфейсу → English**. To switch back, choose **Settings → Interface language → Українська**. The app remembers the language on this device. File names and media titles stay in their original language.

## Save and watch

1. Select **New download**. Use **Video / series** for a supported page or playlist, **File** for a direct link, or **Torrent** for a magnet link or torrent file.
2. Choose the format and select the items to download. Some websites block automated requests or offer streaming only.
3. Wait for completion before disconnecting. Open **Library** to play saved media. If playback fails, use the external player option.

Closing the app pauses unfinished tasks. Resume them from the queue after reopening. Removing a task leaves downloaded files on disk. Never store personal files inside the app bundle or the Windows resources directory.

Only save content you have permission to download. BitTorrent shares your IP address with peers and may upload pieces while downloading. The app does not bypass DRM or paywalls.

## Updates

Starting with 1.3.1, automatic updates are enabled by default. The app checks GitHub at startup and every six hours while open. It downloads the complete platform ZIP and compares its SHA-256 digest with GitHub release metadata. After the update is ready, quit the app, wait a few seconds and reopen it.

For a metered connection, turn off automatic updates in **Settings** and use **Check for updates** manually. If an update fails, download the latest platform ZIP and replace the app while it is closed. Versions before 1.3.1 require a manual upgrade.
