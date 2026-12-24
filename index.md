---
layout: policy
lang: en
title: Privacy policy
---

[Nederlands](/MP3-FolderPilot-Privacy/nl/) · [English](/MP3-FolderPilot-Privacy/) · [Español](/MP3-FolderPilot-Privacy/es/) · [Deutsch](/MP3-FolderPilot-Privacy/de/) · [Français](/MP3-FolderPilot-Privacy/fr/) · [Português (Brasil)](/MP3-FolderPilot-Privacy/pt/) · [हिन्दी](/MP3-FolderPilot-Privacy/hi/) · [Bahasa Indonesia](/MP3-FolderPilot-Privacy/id/) · [日本語](/MP3-FolderPilot-Privacy/ja/) · [Italiano](/MP3-FolderPilot-Privacy/it/) · [العربية](/MP3-FolderPilot-Privacy/ar/) · [한국어](/MP3-FolderPilot-Privacy/ko/)

**MP3 FolderPilot** for Android plays and organizes music in a folder you choose. The app has no internet permission and sends no data to Networkings Software, advertisers or analytics services. It has no accounts, ads, tracking or remote crash reporting.

## Android Auto · 1.1.2

Android Auto is on by default. Turn it off in Settings on your phone. Android Auto and the connected car can display folder and file names, titles, artists, albums, small covers, pinned folders, favorites, the queue and playback state. Google may process voice commands. FolderPilot searches locally, has no microphone or internet permission and keeps no search or listening history.

The connection uses the same player and selected music folder. Connecting alone does not start playback in FolderPilot. You can play folders, select songs and, where supported, control favorites, the queue, shuffle and repeat. Tap the trash icon once in Android Auto to move the current track to trash after 10 seconds. Tap the X during the countdown to cancel. On your phone you have 6 seconds. FolderPilot checks the car connection locally. The action stops without existing write access, when the track changes or if the connection drops. Restore the track from Trash on your phone. The switch is stored locally until changed or reset. Turning it off blocks new library requests. Standard Android media controls remain available. Your car’s and Google’s settings and policies also apply to information already displayed and to voice requests.

## Access to your music

You choose a folder in Android’s folder picker. Android can grant access to all files and subfolders there. The player reads file names, audio, tags and artwork to browse and play your music. It keeps only read access between sessions. For changes such as moving a song or creating a folder, Android may ask you to select the same folder again for write access. You can cancel.

A foreground media service keeps music playing when the screen is off. Android can display the track title and controls on your lock screen and on connected playback devices.

## What the app remembers

The app stores settings in its private storage on your device until you change or reset them. In **Settings → Privacy**, the following options are on by default.

* **Folder memory** saves the selected folder, last location, favorites, pinned folders and up to three recent move destinations.
* **Playback position** saves one track, the playback time and whether it was playing. Automatic playback resumes by default if the track is available and folder and position memory are on. You can disable automatic playback separately.
* **Queue memory** saves references to the current and upcoming tracks.

* **Remember library** For faster startup, a remembered folder uses a local index by default. It stores paths, names, size, modification time, title, artist, album and duration. No music or artwork. Clear it in Privacy. Disabling memory, switching roots or resetting also clears it.

Start faster with a local index and background refresh. See progress while scanning. Totals include all subfolders. Hidden names and known system folders are skipped.

Searches, the running sleep timer and artwork are temporary. The app keeps no listening history or search log.

## How favorites work

Tap the heart to mark a track as a favorite. FolderPilot keeps a list of file paths relative to your chosen music folder. For example, it remembers `Jazz/Blue.mp3`. It does not copy the song or edit its tags. Tap the heart again to remove just the favorite.

When you move a track in FolderPilot, its favorite follows it. Moving or renaming it in another app can break the link. **Sending a track to Trash removes its favorite.** After restoring the file, tap the heart again to add it back.

With folder memory on, the list is stored privately on your device between sessions. Turning it off clears the saved list. Favorites can still appear during the current session. Choosing a different root folder or resetting the app clears the list.

## How Trash works

On your phone and in the web player, the selected track moves to trash automatically after 6 seconds. You can cancel or move it right away. Write access is required. Restore the track from Trash.

Removing a track moves the actual file to the visible `FolderPilot Prullenbak` folder under your chosen music folder. For example, `Jazz/Blue.mp3` becomes `FolderPilot Prullenbak/Jazz/Blue.mp3`. This is separate from Android’s system trash. FolderPilot reads this folder to show removed items and keeps no separate deletion history.

Before moving a folder without music, the app checks names and attributes, including hidden entries. During folder and trash checks, if a possible audio file starts with `._`, the app reads up to 218 header bytes locally to identify AppleDouble metadata. It does not save or transmit the header. Recognized metadata files count as extra files and stay with the folder during removal and recovery. Unidentified audio still blocks removal. The whole folder moves to a separate recovery location inside Trash, including all subfolders and files. Other apps with access can read, change or sync these files.

**Restore** returns an item to its original location without overwriting an existing file. If you change music folders, select the original folder again to see its Trash. You can also use a file manager. Items stay there until restored, moved or deleted. FolderPilot never empties Trash automatically.

**Empty Trash permanently deletes the listed tracks and folders, including everything inside those folders.** Review the list carefully. It may include music added manually. To confirm, enter the total number of tracks and folders shown, counting each removed folder once, then choose Delete. FolderPilot has no cloud backup and cannot undo this action.

## Clearing app data

Turn off folder memory to clear saved library references and release persistent folder access. Access may continue for the current session. Resetting all settings stops playback, clears preferences and releases saved access. Resetting or uninstalling the app leaves music and trash in place.

## Website, Google Play and contact

Google handles store downloads and any purchases under its [privacy policy](https://policies.google.com/privacy). GitHub Pages hosts this policy and logs visitors’ IP addresses for security under the [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). This page uses no analytics or tracking scripts.

For privacy questions, email **Networkings Software** at [networkingssoftware@gmail.com](mailto:networkingssoftware@gmail.com). If you contact us, we use your email address and message to respond. Please leave out private files and personal details that are unnecessary for your question.
