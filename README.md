<div align="center">

# Crest

**A music and audiobook player for the files on your phone.**<br>
No streaming, no account, no tracking.

[![Release](https://img.shields.io/github/v/release/Jond-ie/crest?include_prereleases&label=release&color=f07c1c)](../../releases)
![iOS 15+](https://img.shields.io/badge/iOS-15%2B-555)
![Jailbreak](https://img.shields.io/badge/rootless-.deb-555)
![TrollStore](https://img.shields.io/badge/TrollStore-.tipa-555)
![Sideload](https://img.shields.io/badge/sideload-.ipa-555)

**[Website](https://jond-ie.github.io/repo/crest/)** · **[Download](../../releases)** · **[Sileo repo](https://jond-ie.github.io/repo)** · **[Report a bug](../../issues)** · **[Discord](https://discord.gg/PGwp7q2xW2)** · **[X @Jond_ie](https://x.com/Jond_ie)**

<img src="screenshots/home.png" width="24%" alt="Home: Play All and Shuffle All, listening time, library numbers, a pinned album and Recently Played"> <img src="screenshots/book.png" width="24%" alt="An audiobook playing: the chapter title, Chapter 1 of 5, 15 s and 30 s skip keys, the next chapters below"> <img src="screenshots/book-upnext.png" width="24%" alt="Up Next for a book: 4 more chapters, 1 h 20 m, each chapter with its length"> <img src="screenshots/books.png" width="24%" alt="The Books tab: a book with its author and the time left">
<img src="screenshots/skins.png" width="24%" alt="Skins: four installed skins, Get Skins and Install from Files"> <img src="screenshots/edit-colours.png" width="24%" alt="Editing a skin's colours: Accent, Background, Panel, Panel Edge, Keys, Key Icons, Display Text and cover corners"> <img src="screenshots/settings.png" width="24%" alt="Settings in four groups: Look, Music, Connections and Crest">

<sub>Screenshots from Crest 1.1.9. Music: knowsur, <i>Nana Wodori</i>; Mathias Klingner, <i>ODDyssey</i>; B.L.Underwood, <i>Electro Excursions for the Modern Age</i> (all CC BY 3.0, Internet Archive). The audiobook is <i>The Happy Prince and Other Tales</i> from LibriVox (public domain).</sub>

</div>

This repo has the releases and the issue tracker. Crest's source code isn't published.

## New in 1.1.9

- **Audiobooks.** .m4b files and books split over several files go in their own Books tab. A book keeps its place when you play music in between, and only finishing it clears that.
- The chapter shows on the player and the Lock Screen. ◀◀ and ▶▶ move by chapter, the skip keys jump 15 s back and 30 s ahead, and Up Next lists the chapters left with the time remaining.
- Sleep Timer can stop at the end of a chapter. Each book has its own speed, separate from your music.
- After a long pause a book steps back 10 seconds so you don't lose the sentence.
- Home has Play All, Shuffle All and your listening time.
- Long-press a skin to edit its colours, or save your changes as a new skin.
- Settings is split into four groups: Look, Music, Connections and Crest.
- With Look for New Music on Open turned off, Crest no longer shows "Scanning…" at every launch.

Everything else is in the [changelog](CHANGELOG.md).

## Install

Downloads are on the **[Releases](../../releases)** page.

| Your phone | Get this | What you get |
|---|---|---|
| **Jailbroken** (Rootless: Dopamine, palera1n…) | the **`.deb`**, or add **`https://jond-ie.github.io/repo`** in Sileo / Zebra | Everything. The repo gives you updates. |
| **TrollStore** | **`Crest_1.1.9_TrollStore_1.tipa`** | Everything, same as the jailbreak build. |
| **Not jailbroken** | **`Crest_1.1.9_Sideload_1.ipa`** with AltStore, SideStore, Sideloadly… | Sandboxed, see below. |

- iOS 15 and up, one build for every iPhone that runs it.
- The TrollStore build is its own app and can sit next to the jailbreak build. Coming from `Crest_1.1.3.tipa`: install the new file and open it once, it copies in your library, playlists and settings. Check them, then delete the old Crest. From `Crest_1.1.3-ts.tipa` it updates in place.
- Sideload updates install over the copy you have. Your music and playlists stay.

> [!IMPORTANT]
> On the sideload build (and maybe TrollStore), add music with **Wi-Fi Transfer** for now. Importing through the Files app may not work there yet.

<details>
<summary><b>What the sideload build can't do</b></summary>

Sideloaded apps run in Apple's sandbox, so:
- It only sees music you put into Crest, and for now that means Wi-Fi Transfer (drag songs in from a computer's browser). It can't see songs synced to the Music app.
- No CarPlay. That needs an entitlement sideloading can't grant.
- The widget only works if your signing tool keeps the app group.
- With a free Apple ID the app has to be re-signed every 7 days. Your sideloading tool does this.
</details>

## Features

### Playback
- FLAC, ALAC, WAV, AIFF, MP3, AAC, Opus, Vorbis, APE, WavPack, Musepack, TAK, TTA, WMA, DSD (DSF/DFF) and CUE sheets.
- Bit-Perfect mode (Settings → Bit-Perfect) sends the song straight to the output with no EQ, effects, volume ramps or mixing, and I checked it sample for sample against the file. A BIT-PERFECT label shows when it is. When it isn't, tap the format chips on Now Playing to see why (the built-in speaker runs at 48 kHz, for example).
- Each song plays at its own sample rate. Crest only resamples when the output can't do the file's rate, and marks it RESAMPLED on the player.
- Gapless, crossfade and [Automix](#automix).
- ReplayGain (track or album) and EBU R128 levelling.
- Plays songs already synced to the Music app on the jailbreak and TrollStore builds. Apple Music downloads and DRM files don't play.
- The queue comes back after a relaunch, paused where you left it.

### Sound
- 16-band parametric or graphic EQ, with AutoEQ headphone profile import.
- A separate EQ for each output: speaker, wired headphones, each Bluetooth device, USB DACs, CarPlay and AirPlay. It switches when the output changes.
- The Deck, one swipe up on the player:
  - Tone: EQ curve, bass, treble, preamp and crossfade knobs, limiter, transitions, ReplayGain.
  - Space: balance, stereo width, reverb (room, hall, plate, church), tempo, mono and key lock.

### Library
- Albums, artists, album artists, years, composers, genres, folders, songs and books. Artist pages show your most played songs. Long lists get an A–Z index.
- Search with filters (format, Hi-Res, decade, Favourites, Unplayed) and inside saved lyrics. A search can be saved as a smart playlist.
- Smart playlists with rules, plus automatic ones (Most Played, Never Played, Hi-Res…), listening history and stats.
- Up Next with Undo, Select and Save as Playlist. Swipe a song to add it to the queue. Keep Playing picks similar songs from your own library when the queue runs out, and nothing is sent online for it.
- Synced lyrics, word by word when the file has them. A tag editor, and Get Info for format, bit depth, sample rate and bitrate.
- Add music with Wi-Fi Transfer (a browser, or FTP on port 2121) from a computer on the same network, or from the Files app on the jailbreak build.
- Play from Navidrome and other Subsonic servers, WebDAV folders, UPnP / DLNA media servers, and folders linked from Files (Google Drive, Dropbox, OneDrive, iCloud Drive, SMB shares). Crest downloads the original file as a song plays, so Bit-Perfect, gapless and Automix work the same.

### Everything else
- Scrobbling to ListenBrainz and Last.fm, off until you connect an account.
- Now Playing widget, Lock Screen widgets (iOS 16+), Lock Screen and Control Center controls. CarPlay on the jailbreak and TrollStore builds, but see Known issues.
- Back up and restore settings and library to one file. Shortcuts through `crest://` links.
- Sleep Timer (including stop after this song or this chapter), a visualizer and a stereo field view.

## Look

- Four player layouts: Deck (acrylic faceplate), Stage (the song on a big LCD with a dot-matrix waveform), Full Bleed (the cover edge to edge) and Minimal.
- Seven accent colours (Mint, Amber, Ice, Rose, Violet, Lime, Orange) on a Graphite or OLED Black base.
- Customize has every look option on one page with a live preview. Skins are `.crestskin` files: install them from Files, edit their colours, or share your own.
- Album pages and Home take their colours from the cover art.
- Covers can be square, a CD, or a vinyl record that turns while the song plays. Albums with no artwork get a generated metal plate with the album's initials.
- Optional L/R VU meters under the waveform, off by default.

## Automix

Automix blends songs the way a DJ would. Albums stay gapless with it on.

- It reads each song's tempo and beat grid and starts the blend on a beat.
- The incoming song is stretched to the outgoing tempo during the blend (say 120 → 124 BPM), then goes back to its own tempo over the next 8 beats.
- The incoming song starts without its bass. Halfway through, on a beat, the basslines swap, so you never hear two at once.
- Echo out: the last beat of the outgoing song repeats and fades while the next song starts on the cut.
- Filter sweep: the outgoing song is filtered away as the new one comes in.
- Loudness is matched across the transition.

<details>
<summary><b>How it's built</b></summary>

- Apple's decoders where they handle the file, and a decode-only FFmpeg build (as its own library) for the rest, all feeding one playback engine.
- The audio session switches to each file's sample rate, so 44.1 kHz and 96 kHz songs both play natively when the output supports it.
- Parametric EQ with per-output presets, a limiter, ReplayGain that never pushes a song past full scale, and Signalsmith Stretch for tempo and key lock.
- An on-device database for smart playlist rules, play counts, ratings and history. Tags are read and written with TagLib.
- SwiftUI for the screens. The parts that redraw every frame (waveform, meters, visualizer, EQ curve) are on Core Animation.
</details>

## Tested on

| Build | Tested |
|---|---|
| Jailbreak | 1.2.1 on iOS 16.0.3 (XR, Rootless). Earlier versions ran on iOS 15.8.6, 16.2, 17.5.1 and 18, and in iOS 18.6.2, 26.6.2 and 27.0.1 vphones. |
| TrollStore | Installs and runs |
| Sideload | A stock iPhone on iOS 27 beta: installs, plays, Wi-Fi Transfer works |
| Big libraries | 23,000 songs scanned, leaving the app mid-scan (iOS 17.5.1) |

## Known issues

- Some book features haven't been tried with audio playing yet: End of Chapter stopping on time, ◀◀/▶▶ between chapters, the 10-second step back, and speed across a book split into several files. Only the code and the self-test cover them so far.
- CarPlay shows a black screen in a real car. If you try it, go to Settings → CarPlay → Share CarPlay Log and attach it to an issue.
- Skins from 1.1.3 and earlier still open, without their pictures and fonts. The Classic (iPod) skin is back in 1.2.0 as a signed skin (Settings → Skins → From Crest).
- One report of playback stopping after a song ends with the phone locked (iPhone SE 1st gen, iOS 15, TrollStore, [#14](https://github.com/Jond-ie/crest/issues/14)). 1.1.3 added a retry; not confirmed fixed.
- One report of 1.1.0 crashing at launch after updating from 1.0.0 on iOS 18.3.1 ([#5](https://github.com/Jond-ie/crest/issues/5)). I don't know the cause yet.
- One report of a USB DAC staying on one rate (RESAMPLED) with Bit-Perfect on. Ask Again under Signal Path asks the DAC again; not confirmed fixed. If a song shows RESAMPLED on a DAC that supports its rate, open an issue with the DAC's name.
- Files import on the sideload build isn't confirmed on a real sideload yet. Wi-Fi Transfer works.
- Linked folders were tested with a folder on the phone. Google Drive, Dropbox, OneDrive and SMB shares haven't been tried yet. UPnP was tested with a small test server, not yet with Plex, Jellyfin or MiniDLNA.

## Bugs and ideas

Open an **[issue](../../issues)** with the build (`.deb`, `.tipa` or sideload `.ipa`), your iOS version and what happened. For a file that won't play or sounds wrong, add its format from Get Info.

Quick questions, or not sure it's a bug: ask in #help on the [Discord](https://discord.gg/PGwp7q2xW2).

## Privacy

No analytics, no ads. Crest only goes online if you turn on scrobbling (ListenBrainz, Last.fm) or online lyrics (LRCLIB), both off by default, or add a server or linked folder yourself. Wi-Fi Transfer only runs while its screen is open and asks for a PIN shown on the phone.

## Open-source parts

Crest uses FFmpeg (LGPL 2.1, as a separate dynamic library), TagLib (MPL 1.1), Opus and Ogg (BSD), utfcpp (Boost) and Signalsmith Stretch (MIT). The full licence texts are in the app under Settings → Open-Source Licenses. **[`third-party/`](third-party)** has the exact FFmpeg build script and the one change made to TagLib, so you can rebuild or replace those parts.

<sub>Crest is © Jond_ie, all rights reserved.</sub>
