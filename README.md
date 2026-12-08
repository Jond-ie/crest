<div align="center">

# Crest

**A music player for your own songs that plays them exactly as good as the files are.**<br>
No streaming, no account, no tracking. Looks like hi-fi gear, not an Apple Music clone.

[![Release](https://img.shields.io/github/v/release/Jond-ie/crest?include_prereleases&label=release&color=f07c1c)](../../releases)
![iOS 15+](https://img.shields.io/badge/iOS-15%2B-555)
![Jailbreak](https://img.shields.io/badge/rootless-.deb-555)
![TrollStore](https://img.shields.io/badge/TrollStore-.tipa-555)
![Sideload](https://img.shields.io/badge/sideload-.ipa-555)

**[Website](https://jond-ie.github.io/repo/crest/)** · **[Download](../../releases)** · **[Sileo repo](https://jond-ie.github.io/repo)** · **[Report a bug](../../issues)** · **[X @Jond_ie](https://x.com/Jond_ie)**

<img src="screenshots/player.png" width="24%" alt="Now Playing in the Deck layout: acrylic panel, dot-matrix display, aluminium keys"> <img src="screenshots/stage.png" width="24%" alt="Stage layout: the song on a big LCD with a dot-matrix waveform"> <img src="screenshots/fullbleed.png" width="24%" alt="Full Bleed layout: the cover edge to edge"> <img src="screenshots/album.png" width="24%" alt="Album page in its cover's colours, the cover edge to edge">
<img src="screenshots/home.png" width="24%" alt="Home: Play All and Shuffle All, listening time and library numbers, pinned albums, recently played"> <img src="screenshots/albums.png" width="24%" alt="Library: Albums, Artists, Songs, Playlists and Genres tabs over the album grid"> <img src="screenshots/artist.png" width="24%" alt="Artist page: picture, Play and Shuffle, top songs, albums"> <img src="screenshots/deck-tone.png" width="24%" alt="The Deck: EQ curve, knobs, presets, transitions and levelling">
<img src="screenshots/customize.png" width="24%" alt="Customize: layouts, skins and colours with a live preview">
<img src="screenshots/book.png" width="24%" alt="An audiobook playing: the chapter title, Chapter 1 of 5, 15 s and 30 s skip keys, the next chapters below"> <img src="screenshots/books.png" width="24%" alt="The Books tab: a book with its author and the time left"> <img src="screenshots/settings.png" width="24%" alt="Settings in four groups: Look, Music, Connections and Crest">

<sub>Music in the screenshots, all CC BY 3.0 from the Internet Archive: knowsur, <i>Nana Wodori</i>; Meho, <i>Are We Alone</i> and <i>Hibernation</i>; Sciurid, <i>Burning Bright</i>; B.L.Underwood, <i>Electro Excursions for the Modern Age</i>; Yukiga Futte Uresii, <i>Halscape</i>; Mathias Klingner, <i>ODDyssey</i>; cdrx, <i>Moody Dancefloor</i>. The audiobook is <i>The Happy Prince and Other Tales</i> from LibriVox (public domain).</sub>

</div>

Crest plays **your own files**: no streaming, no account, no tracking.

> **New in 1.1.9:** audiobooks. .m4b books get their own Books tab, keep their place when you play music in between, and show the chapter on the player and the Lock Screen. ◀◀ and ▶▶ move by chapter, the skip keys jump 15 s back and 30 s ahead, Sleep Timer can stop at the end of a chapter, and each book keeps its own speed. Home has Play All, Shuffle All and your listening time, skins can be edited with a long-press, and Settings is in four groups. With Look for New Music on Open off, Crest no longer shows "Scanning…" at every launch. 1.1.8 fixed CUE albums being re-read at launch and the crash report Copy button. The full list is in the [changelog](CHANGELOG.md).
> This repo holds the releases and the issue tracker; Crest's own source code isn't published.

### Highlights
- **Bit-Perfect mode**: the file reaches your DAC or headphones untouched, proven sample for sample
- **FLAC, ALAC, DSD, Opus and ~15 more formats**, each at its own sample rate
- **The Deck**: EQ curve, knobs, reverb, tempo and key lock, one swipe up from the player
- **Audiobooks** with chapters, your place kept and a speed for each book
- **Automix**: beat-matched, tempo-matched DJ transitions that keep albums gapless
- **16-band parametric EQ** with AutoEQ import and a separate EQ for every output
- **Smoked Acrylic Hi-Fi** look with 7 accent colours and OLED Black
- **Jailbreak, TrollStore or sideload**: no jailbreak needed

---

## Made for you if…

| You… | Crest… |
|---|---|
| rip CDs or buy FLAC | plays every song lossless, at its own sample rate |
| have odd formats | plays APE, WavPack, DSD and CUE sheets too |
| listen to whole albums | stays gapless, even with Automix on |
| want it to flow like a DJ set | blends songs on the beat with Automix |
| switch between AirPods, a car and a speaker | keeps a separate EQ for each and switches by itself |
| found your headphones on AutoEQ | imports the curve |
| have some songs way louder than others | evens them out with ReplayGain |
| sing along | shows synced lyrics, word by word when the file has them |
| have years of songs in the Music app | brings them in with your plays and favourites, no copies (jailbreak / TrollStore) |
| listen to audiobooks | shows chapters, keeps your place and a speed for each book |
| track what you listen to | scrobbles to ListenBrainz and Last.fm |
| aren't jailbroken | has TrollStore and sideload builds |

---

## Install

Downloads are on the **[Releases](../../releases)** page. Pick the one for your phone:

| Your phone | Get this | What you get |
|---|---|---|
| **Jailbroken** (Rootless: Dopamine, palera1n…) | the **`.deb`**, or add **`https://jond-ie.github.io/repo`** in Sileo / Zebra | Everything. The repo gives you updates. |
| **TrollStore** | **`Crest_1.1.9_TrollStore_1.tipa`** | Everything, same as the jailbreak build. |
| **Not jailbroken** | **`Crest_1.1.9_Sideload_1.ipa`** with AltStore, SideStore, Sideloadly… | Sandboxed: see below. |

- **iOS 15 and up.** One build runs on every iPhone that can run iOS 15.
- **TrollStore is now its own app** (it can sit next to the jailbreak build). Coming from `Crest_1.1.3.tipa`: install the new file and open it once; it copies in your library, playlists and settings. Check them, then delete the old Crest. Coming from `Crest_1.1.3-ts.tipa`, it updates in place.
- **Sideload** updates install over the copy you have; your music and playlists stay.

> [!IMPORTANT]
> **Sideload (and possibly TrollStore): add music with Wi-Fi Transfer for now.**
> Importing through the Files app may not work on those builds yet. Wi-Fi Transfer is tested and works.

<details>
<summary><b>What the sideload build can't do</b></summary>

Sideloaded apps run in Apple's sandbox, so:
- It only sees music you put **into Crest**, and for now that means **Wi-Fi Transfer** (drag songs in from a
  computer's browser). It can't see songs synced to the Music app.
- No CarPlay (that needs an entitlement sideloading can't grant).
- The widget only works if your signing tool keeps the app group.
- With a free Apple ID, the app has to be re-signed every 7 days (your sideloading tool does this).
</details>

---

## Features

### Playback
- **Formats:** FLAC, ALAC, WAV, AIFF, MP3, AAC, Opus, Vorbis, APE, WavPack, Musepack, TAK, TTA, WMA,
  DSD (DSF/DFF) and CUE sheets.
- **Bit-Perfect mode** (Settings → Bit-Perfect): the song goes straight to the output, with no EQ, effects,
  volume ramps or mixing in between. Checked sample for sample against the file. A **BIT-PERFECT** label shows when
  it really is; tap the format chips on Now Playing to see why when it isn't (for example the built-in speaker runs at 48 kHz).
- **Each song at its own sample rate:** Crest only resamples when the output can't do the file's rate, and says so
  (the RESAMPLED tag on the player).
- **Gapless**, **crossfade** and **[Automix](#how-automix-works)**.
- **ReplayGain** (track / album) and EBU R128 loudness levelling.
- Plays the songs already synced to the **Music app** (jailbreak / TrollStore; not Apple Music downloads or DRM).
- The queue comes back after a relaunch, paused where you left it.

### Sound
- **16-band parametric EQ** (or graphic), **AutoEQ** headphone profile import.
- **A separate EQ per output**: speaker, wired headphones, every Bluetooth device, USB DACs, CarPlay and AirPlay.
  Crest switches when the output changes.
- **The Deck** (swipe up on the player):
  - **Tone**: EQ curve, bass / treble / preamp / crossfade knobs, limiter, transitions, ReplayGain.
  - **Space**: balance, stereo width, reverb (room, hall, plate, church), tempo, mono and key lock.

### Library
- Albums, artists, album artists, years, composers, genres, folders and songs; **artist pages** with your most played
  songs; an A–Z index on long lists.
- **Search** with filters (format, Hi-Res, decade, Favourites, Unplayed), inside saved lyrics, and saved as a smart
  playlist. **Smart playlists** with rules, automatic ones (Most Played, Never Played, Hi-Res…), listening history
  and stats.
- **Up Next** with Undo, Select, Save as Playlist and **Keep Playing**: similar songs from your own library when the
  queue runs out (nothing is sent online).
- **Synced lyrics** (word by word where the file has it), a tag editor, and file info (format, bit depth, sample
  rate, bitrate).
- Add music with **Wi-Fi Transfer** from any computer on the same network, or from the **Files** app (jailbreak
  build; see the note under Install).

### Everything else
- **Scrobbling** to ListenBrainz and Last.fm (off until you connect an account).
- **Now Playing widget**, **Lock Screen widgets** (iOS 16+), **CarPlay** (jailbreak / TrollStore), lock screen and
  Control Center controls.
- **Back up and restore** settings and library to one file; Shortcuts through `crest://` links.
- Sleep timer (including "stop after this song"), visualizer and a stereo field view.

---

## Themes and the look

Crest is meant to feel like hi-fi gear you'd want on a shelf, not another flat list of songs.

| | |
|---|---|
| **Style** | "Smoked Acrylic Hi-Fi": smoked glass panels over a near-black brushed base, spun-aluminium round keys, square-cut chips, and a dot-matrix display for the song title (bundled pixel font) |
| **Accent colours** | Mint · Amber · Ice · Rose · Violet · Lime · Orange. The accent runs through the buttons, waveform, knob rings, glows and the dot-matrix ink |
| **Base** | Graphite, or **OLED Black** for a fully black background |
| **Customize** | Every look choice on one page with a live preview: layout, colours, background, the buttons under the keys, the mini player, Home and album pages. **Share as Skin** saves it as a `.crestskin` |
| **Layouts** | **Deck** (acrylic faceplate), **Stage** (the song on a big LCD with a dot-matrix waveform), **Full Bleed** (the cover edge to edge) and **Minimal** |
| **Album pages and Home** | Take their colours from the cover art; Full Bleed runs the album cover edge to edge |
| **Cover shapes** | Square, a CD, or a vinyl record that turns while the song plays |
| **No artwork?** | Crest generates a cover: an anodised metal plate with the album's initials and a colour stripe |
| **VU meters** | Optional L/R meters under the waveform (Customize; off by default, no cost when off) |
| **Feel** | Knobs with drag and detents, latching shuffle / repeat keys, haptics on the controls |

---

## How Automix works

Automix is a DJ-style transition engine, not a plain crossfade.

| Step | What happens |
|---|---|
| **On the beat** | Reads each song's tempo and beat grid and starts the blend exactly on a beat, so both songs stay locked |
| **Tempo match** | The incoming song is stretched to the outgoing tempo during the blend (e.g. 120 → 124 BPM), then glides back to its own tempo over its next 8 beats |
| **Bass swap** | The incoming song comes in without its bass; halfway, on a beat, the basslines swap, so two basslines never fight |
| **Echo out** | The last beat of the outgoing song repeats and fades (each repeat quieter and darker) while the next song starts on the cut |
| **Filter sweep** | The outgoing song is filtered away as the new one comes in |
| **Loudness** | Matched across the transition. **Albums stay gapless** even with Automix on |

---

## Under the hood

<details>
<summary><b>How it's built</b></summary>

- **Decoding:** Apple's own decoders where they handle the file, and a decode-only FFmpeg build (as its own
  library) for everything else, all feeding one playback engine.
- **Sample rates:** the audio session switches to each file's own rate, so a 44.1 kHz song and a 96 kHz song both
  play natively when the output supports it. Crest marks the songs it has to resample.
- **EQ and effects:** parametric EQ with per-output presets, a limiter, ReplayGain that never pushes a song past
  full scale, and a time-stretcher (Signalsmith Stretch) for tempo and key lock.
- **Library:** an on-device database with smart-playlist rules, play counts, ratings and history; tags are read
  and written with TagLib.
- **Interface:** SwiftUI for the screens, with the parts that redraw every frame (waveform, meters, visualizer, EQ
  curve) on Core Animation, so scrolling and the player stay smooth even on an A13.
- About **20,000 lines** of Objective-C and Swift, plus the open-source parts below.
</details>

---

## Tested on

| Build | Tested |
|---|---|
| Jailbreak (Rootless and RootHide) | 1.1.9 on iOS 16.0.3 (XR): the Books tab, chapters, Up Next, the new menus, paste in Get Info and the built-in self-test (RootHide not run on a phone this time); 1.1.8 on iOS 16.0.3 (XR): the saved library with a CUE album and the crash report buttons; 1.1.7 checked by the built-in self-test on iOS 16.0.3 (XR) and in an iOS 18.6.2 virtual iPhone; 1.1.6 in an iOS 26.6.2 virtual iPhone (going back from album pages); 1.1.5 there too (Search, album pages, new settings); 1.1.4 on iOS 16.0.3 (XR): every screen and the built-in self-test; 1.1.4 also installed, launched and passed the self-test in iOS 18.6.2, 26.6.2 and 27.0.1 virtual iPhones (RootHide); earlier versions on iOS 15.8.6 (A10), iOS 16.2 (A13), iOS 17.5.1 (A13) and iOS 18 (A13) |
| TrollStore | Installs and runs |
| Sideload | A stock iPhone on **iOS 27 beta**: installs, plays, Wi-Fi Transfer works |
| Big libraries | 23,000 songs scanned, leaving the app mid-scan (iOS 17.5.1) |
| Not yet | CarPlay in a real car, lots of weird files: reports welcome |

## What's next
Nothing here is promised, and reports from other iPhones help most:
- **CarPlay in a real car** shows a black screen so far. If you try it, **Settings → CarPlay → Share CarPlay Log** and attach it to an issue.
- **USB DAC reports:** if a song still shows **RESAMPLED** on a DAC that supports its rate, open an issue with the DAC's name.

## Known issues (1.1.9)
- Some audiobook parts haven't been tried with audio playing yet: End of Chapter stopping on time, ◀◀/▶▶ between chapters, the 10-second step back after a long pause, and Speed across a book split into several files. They're covered by the code and the self-test only.
- The crash report Copy crash (crest#24) wasn't reproduced here; 1.1.8 removes that Copy button. 1.1.5's new settings were checked in an iOS 26 virtual iPhone; the visualizer settings and Get Info as a button or gesture weren't tried with music playing yet. 1.1.4 was run on a real iPhone on iOS 16 only; iOS 18, 26 and 27 were checked in virtual iPhones. Not tested on iOS 15 or 17 yet. If something looks wrong, open an issue.
- CarPlay shows a black screen in a real car so far (see "What's next" above).
- Skins from 1.1.3 and earlier still open, without their pictures and fonts. The Classic (iPod) skin is gone.
- One report of playback stopping after the song ends when the phone is locked (iPhone SE 1st gen, iOS 15, TrollStore; [#14](https://github.com/Jond-ie/crest/issues/14)). 1.1.3 added a retry; not confirmed fixed.
- One report of 1.1.0 crashing at launch after updating from 1.0.0 on iOS 18.3.1 ([#5](https://github.com/Jond-ie/crest/issues/5)); the cause isn't known yet.
- One report of a USB DAC staying on one rate (**RESAMPLED**) with Bit-Perfect on. **Ask Again** under Signal Path asks the DAC again; not confirmed fixed.
- Files import on the sideload version hasn't been confirmed on a real sideload yet; **Wi-Fi Transfer** always works.

## Bugs and ideas
Open an **[issue](../../issues)** with:
1. the build (`.deb` / `.tipa` / sideload `.ipa`),
2. your iOS version,
3. what happened. For files that won't play or sound wrong, add the format (Crest shows it under **Get Info**).

## Privacy
No analytics, no ads. Crest only goes online if you turn on **scrobbling** (ListenBrainz / Last.fm) or **online
lyrics** (LRCLIB); both are off until you switch them on. **Wi-Fi Transfer** only runs while its screen is open and
asks for a PIN shown on the phone.

## Open-source parts
Crest uses FFmpeg (LGPL 2.1, as a separate dynamic library), TagLib (MPL 1.1), Opus and Ogg (BSD), utfcpp (Boost)
and Signalsmith Stretch (MIT). Full license texts are in the app (**Settings → Open-Source Licenses**).
**[`third-party/`](third-party)** has the exact FFmpeg build script and the one change made to TagLib, so you can
rebuild or replace those parts.

<sub>Crest itself is © Jond_ie, all rights reserved.</sub>
