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

Closing the app pauses unfinished tasks. Resume them from the queue after reopening. Removing a task leaves downloaded files on disk. Completed tasks disappear from the queue automatically when you delete their last file or folder. Paused and failed tasks stay available for retry. Never store personal files inside the app bundle or the Windows resources directory.

Only save content you have permission to download. BitTorrent shares your IP address with peers and may upload pieces while downloading. The app does not bypass DRM or paywalls.

## Gallery and series

Open **Library** to see local previews. The heart saves a favorite. The eye changes watched status. Playback to the end in the built-in player marks an episode watched automatically. For external players, use the eye manually. The library also has filters for favorites, in-progress, watched and unwatched items.

Open a series card to choose a season and episode. **Continue** opens a saved position, and **Next episode** moves through the list in order. The gallery groups filenames such as **River.S02E04.mp4**, **River 2x04.mkv**, and **River/Season 2/04.mp4**. The pencil icon lets you change the series, season and episode or detach an item. These edits and the preview cache stay in local app data. They do not rename or change videos.

Paste up to 50 links, one per line, or select entries from a supported playlist. To number the downloads together, enable **Download as a series** and enter the title, season and first episode. The queue numbers selected episodes in source order. Quality choices apply to supported video pages. Direct files and torrents keep their original formats.

## Your video folders

Select **Library → Folders → Add folder** and choose a directory on your computer. Repeat to add more. The library scans subfolders and plays the original files in place. Choose a folder name to filter the gallery, or **Show all** to see everything. **Refresh** checks for changes immediately. While the library is open it also checks periodically. If a drive is offline, reconnect it and refresh. **Disconnect** removes the source from the library and leaves the files untouched.

## Player

Double-click the video or press **F** to toggle full screen. **Esc** returns to the previous window, then closes the player. Press **Space** to pause or resume, **← / →** to skip ten seconds, **↑ / ↓** to change volume and **M** to mute. The player remembers volume, playback speed and framing on this device.

**Fit to screen** keeps the complete picture. **Fill screen** crops the edges when the aspect ratios differ. Select **CC** to load a local UTF-8 SRT or WebVTT subtitle file up to 5 MB for the current video. Select it again to remove the subtitles. Playback depends on the codecs available to the system WebView. For unsupported formats use the external player button in the upper right.

## Updates

Starting with 1.3.1, automatic updates are enabled by default. The app checks GitHub at startup and every six hours while open. It downloads the complete platform ZIP and compares its SHA-256 digest with GitHub release metadata. After the update is ready, quit the app, wait a few seconds and reopen it.

For a metered connection, turn off automatic updates in **Settings** and use **Check for updates** manually. If an update fails, download the latest platform ZIP and replace the app while it is closed. Versions before 1.3.1 require a manual upgrade.
