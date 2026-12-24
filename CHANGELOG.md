# Changelog

Each version as published on the Jond_ie repo (https://jond-ie.github.io/repo/). Dates are when the package went up on the repo.

## 1.2.1 (2026-12-23)

- **WebDAV and UPnP songs** download and play again. In 1.2.0 Crest asked those servers for the wrong address.
- **Servers on plain `http://`** with a normal domain name connect. iOS blocked them before.
- **Interrupted syncs** keep the songs of any folder that didn't answer, and say the sync was incomplete.
- **Server songs** play after a relaunch with Look for New Music on Open turned off.
- **Mobile Data MP3s** play again after their download finishes, and after Remove Downloads.
- **Fidelity** only checks a server song once the original is downloaded, never the Mobile Data MP3. Earlier results are cleared, so tap Check Fidelity again.
- **EQ:** Undo and Redo include the graphic EQ's faders.
- **Server audiobooks** show their chapters once downloaded.
- **FTP** in Wi-Fi Transfer only takes a file from the device that signed in.
- **Linked folders** read the tags of files that are already on the iPhone. Songs were listed by file name, with no artist, until they had been downloaded and the library was scanned again. ([#30](https://github.com/Jond-ie/crest/issues/30))
- **Tags of a downloaded song** (WebDAV and linked folders) show up in the library right away.
- **Opus `.m4a` files** show their cover. ([#30](https://github.com/Jond-ie/crest/issues/30))
- **Song changes in Now Playing** no longer flash black with Background set to Blurred Cover. The last cover stays until the next one is ready, then fades. ([#32](https://github.com/Jond-ie/crest/issues/32))
- **Audiobooks (`.m4b`)** in WebDAV and linked folders are listed.
- **Server songs that come back** after going missing stay in the library with Look for New Music on Open turned off.

## 1.2.0 (2026-12-20)

- **More places to play from:** Navidrome and other Subsonic servers, WebDAV folders, UPnP / DLNA media servers, and folders linked from Files (Google Drive, Dropbox, OneDrive, iCloud Drive, SMB shares). Crest downloads the original file as a song plays, so Bit-Perfect, gapless and Automix work the same.
- **Classic:** the whole app as a 2007 iPod classic, with a click wheel. Settings → Skins → From Crest.
- **Sound:** Crossfeed, Loudness, Night, Channel Delay, Key, and Fidelity in Get Info (true peak, dynamic range, fake hi-res and lossy-source checks).
- **Engine:** gapless joins stay clean when the output resamples, no gap when the sample rate changes on the speaker or Bluetooth, seeks and skips without clicks, exact seeks in Opus and server MP3s.
- **FTP** in Wi-Fi Transfer, Romanized lyrics, Start Radio, and more. The full list is under Changelog.

## 1.1.9 (2026-12-08)

**New**

- **Home:** one Play All and one Shuffle All, then a stats panel: your listening time with a bar per day or month, next to up to three library numbers. Choose the time (All Time, Last 7 Days, Last 30 Days, This Year) and the numbers in Customize → Home. Tap the panel for Your Listening.
- **Home:** the Last Played card is off, because the mini player already shows that song. Turn it back on in Customize → Home → Shelves. Your Library now sits at the top, and Pinned shows covers like the other shelves. With nothing pinned, Pinned shows a one-line tip on how to pin; × closes it for good.
- **Audiobooks:** .m4b files are read, and a Books tab appears once you have a book. Books stay out of Albums, Artists, Songs, Search, Home and the stats; they only show in Books. A book picks up where you stopped, even in a book split over several files, and the player's ⋯ menu lists its chapters.
- **Chapters in the player:** a book with chapters shows the chapter's name in the player, the mini player and on the Lock Screen, and the progress bar and times cover the chapter. Up Next lists the chapters still to come (tap one to go there), on the player and on the full Up Next screen, and Lyrics shows the whole chapter list.
- **A book keeps its place:** switch to music and come back whenever you like. Only finishing a book clears its place; restarting it by accident no longer does, and lots of long songs can't push it out.
- **Book controls:** ◀◀ and ▶▶ step through chapters (◀◀ goes to the start of the chapter first). The skip buttons jump 15 s back and 30 s ahead. Sleep Timer has **End of Chapter**. **Speed** (0.75× to 2×) in the ⋯ menu is kept per book, and music keeps its own. After a pause of 10 minutes or more, a book steps back 10 seconds so you can find your place.
- **Up Next:** swipe up on the Up Next tray under the player to open the full Up Next screen. For a book it shows the chapter you're in and how many chapters and how much time are left.
- **Pasting works** in Get Info and every other text field (jailbreak build).
- **Tidier ⋯ menu and Customize:** VU Meters shows only on Deck, Bookmarks only for books and long tracks, and Signal Path only where the format line can't be tapped. Customize has far less explanatory text, and the Minimal options show only on Minimal.
- **Skins:** the list shows a small preview of each skin. Long-press one to edit its colours, reset it, save it as a new skin, share it or delete it. Turning a skin off or resetting it can be undone for a few seconds.
- **Settings** is split into pages: Look, Music, Connections and Crest.
- **Minimal:** Hide Buttons and Cover Edge to Edge, in Customize (crest#27).
- The selected tab in the tab bar is easier to see.

**Fixed**

- With **Look for New Music on Open** off, Crest still showed "Scanning…" at every launch and rebuilt the Folders view, which took a long time on big libraries. It now opens straight to the saved library (crest#25).
- **Full Bleed album pages:** long album titles are smaller and wrap to two lines instead of running off the screen (crest#26).
- Changing the layout or a colour while a skin was on turned the skin off or undid your changes to it.
- Settings didn't show a change made somewhere else (a skin, a Customize option) until you closed and reopened it.
- The queue could be lost if Crest was closed before it finished loading your library.
- With Shuffle and Repeat All on, Next at the end of the queue started the same order again. It reshuffles now.
- Turning Shuffle on during the last song, then off again later, brought back an old order.
- Changing Crossfade length or Crossfade Inside Albums while a song played could cut the next song short.
- A song whose length couldn't be read counted as played the moment it started. It now counts after 4 minutes.
- Albums with a different artist on each song (compilations) now play without gaps between songs.
- Wi-Fi Transfer waits longer after each round of wrong PINs.
- Jumping somewhere while paused (a chapter, a bookmark) and then closing Crest brought you back to the old spot.
- The Bookmarks list in the ⋯ menu read from the last bookmark up, and the Sleep Timer list from 90 minutes down.
- Tapping a book in Books while it was already loaded started it again from the beginning.
- **Play from the Start** on a book now clears its saved place in every part of the book, so it really starts over. Bookmarks stay.
- A pinned book showed on Home and the CarPlay Home screen. On a book, the ⋯ menu says Go to Book and has no Pin.
- Restoring a backup on a phone whose music folder sits somewhere else lost book places, bookmarks and book speeds.
- Album EQ presets could be lost when Crest updated how it names albums.
- If copying your library from the old version failed, Crest never tried again.
- Dragging the Crossfade slider while a song played could make the app stutter.
- A crash caused by running out of stack left no crash report.
- After you saved new tags in Get Info, the player, the mini player and the Lock Screen kept the song's old title until the next song.

## 1.1.8 (2026-12-07)

**Fixed**

- With **Look for New Music on Open** off, Crest still read every music folder at launch if any album was split by a CUE sheet. It now opens with the saved library, CUE songs included (crest#25).
- Tapping **Copy** in the "Crest closed unexpectedly" share sheet could close Crest later, when iOS read the copied report (seen on iOS 16.0.1). The share sheet no longer offers Copy; a new **Copy Report** button copies the report as plain text (crest#24).

## 1.1.7 (2026-12-05)

**New**

- **Crossfade Inside Albums** (Settings → Crossfade): when one album plays in order, its songs follow each other without a gap, as the album was made. Turn this on to crossfade or Automix them too. Off by default (crest#20). The Deck's Transition hint mentions the album rule.

**Fixed**

- Playing a song whose cover iOS couldn't save as a small JPEG (for the widget, the Watch, downloaded artwork or Edit Album Info) closed Crest on iOS 18. Covers are now saved as plain sRGB pictures, and a cover that still can't be saved is skipped instead (crest#23).

## 1.1.6 (2026-12-05)

**Fixed**

- **iPhone Duo:** the sideload and TrollStore builds use the whole inner screen again. 1.1.5 showed them at normal iPhone size there, because the build change that fixed iOS 26 also made the Duo treat Crest as an older app (crest#19). iOS 26 keeps the 1.1.5 fix.
- **Album pages (Centred cover):** a strip of the blurred cover no longer stays over Home for a moment after you go back (crest#21).

## 1.1.5 (2026-12-04)

**New**

- **Get Info everywhere:** Get Info can be a player button (Customize → Buttons) and a cover gesture (tap, double-tap or hold).
- **Album pages:** ⋯ at the top right holds Select Songs, Edit Album Info and Add to Playlist (crest#17).
- **Artist Separators** (Settings → Library): songs tagged "Alice/Bob" or "Alice & Bob" show under each artist. Type the marks your tags use. Off until you set it (crest#17).
- **Look for New Music on Open** (Settings → Library): turn it off and Crest opens with your library as it was, without reading your folders. Rescan Library or pull down on a list to pick up new files (crest#17).
- **Visualizer settings** (Settings → Visualizer): how often the look changes (or never), how strongly it reacts, and colours from the album cover (crest#17).
- **Song Info:** a Sample Rate row for every format, AAC and MP3 too (crest#17).

**Fixed**

- On iOS 26, the TrollStore and sideload builds lost the Search field and showed a dark bar over the top of album covers. Those two builds were made with a newer iOS SDK than the jailbreak build, so iOS 26 gave them its new bar style, which Crest's own bars don't expect (crest#18). The jailbreak packages were not affected.
- "1 albums", "1 minutes" and similar counts now read correctly.

## 1.1.4 (2026-12-04)

**New**

- **Customize:** one page for how Crest looks, with a live preview. Layout, colours, background, the buttons under the keys, the mini player, Home's shelves and album pages. Choices the current layout doesn't use are dimmed, with a line saying why. Share as Skin turns your setup into a .crestskin file.
- **Three Now Playing layouts:** Deck (an acrylic faceplate), Stage (the song on a big LCD with a dot-matrix waveform) and Full Bleed (the cover edge to edge), next to Minimal.
- **Player buttons:** pick up to five tools for the row under the keys and put them in any order. The round keys can be five, three, or skip back 15 / forward 30 seconds for mixes and audiobooks.
- **Home:** a Last Played card in the album's colours, shelves in any order, any smart playlist as a shelf, Pinned as a quick grid.
- **Library:** Album Artists, Years and Composers tabs; albums filtered, sorted and shown as a list; artist pages with your most played songs; an A–Z index on long lists.
- **Album pages:** each one takes its colours from the cover. Full Bleed runs the cover edge to edge; once you scroll, a bar with the cover and title takes over the top. Disc headings and more by the artist.
- **Search:** filters for format, Hi-Res, decade, Favourites and Unplayed; search inside saved lyrics; save a search as a smart playlist.
- **Up Next:** Undo, Select, Save as Playlist, By Album, a sleep timer key, and **Keep Playing**: when the queue runs out, similar songs from your own library carry on. Nothing is sent online.
- **Automatic playlists:** Favourites, Most Played, Recently Played, Recently Added, Never Played, Long Tracks and Hi-Res.
- **EQ for a song, album, folder or genre**, and a **volume limit per output**.
- **Fade on Pause**, **hold Previous or Next to seek**, **Resume When Headphones Return** (off by default).
- **Skins for the whole app**, with Get Skins in Settings. Skins are colours and choices only: Crest no longer loads pictures or fonts from them.
- **Cover shapes:** a CD, or a vinyl record that turns while the song plays.
- **Widgets:** Cover, Pinned and LCD Line for the Lock Screen (iOS 16 and later).
- **Back up and restore** settings and library to one .crestbackup file. **Shortcuts** through crest:// links.
- **If Crest crashes,** it says so on the next launch and offers a report to share. Nothing is sent by itself.

**Changed**

- **CarPlay** rebuilt: shuffle and repeat show their state, the playing song is marked, playlists and pins update as you change them, and connecting mid-song opens Now Playing.
- Opening and closing Now Playing is quicker and follows your finger on a pull-down. Settings, Customize and album pages open quicker, and lists scroll without hitches.
- Searching a big library is about twice as fast, sorting by title three times as fast (measured with 50,000 songs).
- Text follows the Text Size setting; VoiceOver reads the song position and the round buttons by name; Reduce Motion stops sliding, spinning and bouncing.
- Removed: the Classic (iPod) skin.

**Fixed**

- A song you hadn't played before started 6–10 dB louder than the rest (crest#15).
- A FLAC or Opus file with old-style tags or a damaged header could crash Crest on every launch.
- Surround files whose sample rate had to change could crash Crest.
- A song that won't open is skipped with a message instead of stopping the queue.
- After a call, music only carries on if it was playing before it.
- Opening Crest from a widget, a link or a skin file while it was closed only opened the app.
- Picking a file (AutoEQ import, a cover, a skin) did nothing on some jailbreak installs.
- The visualizer and VU needles ran about 0.2 s ahead of the sound on Bluetooth and in the car.

## 1.1.3 (2026-11-27)

- **Fixed:** Crest closed when a song ended with the phone locked, if the next song's file couldn't be opened at that moment. On Repeat One the song now plays again, and any other next song is tried again every few seconds while the current one plays. Thanks to EpicFrisian for the crash logs.

## 1.1.2 (2026-11-26)

- **Artist pages:** Play, Shuffle and Shuffle Albums. Shuffle Albums plays the artist's albums in a random order, each one start to finish.
- **Featured artists:** a song tagged "Artist A feat. Artist B" sits with the rest of Artist A's songs, and shows under **Appears On** on Artist B's page.
- **Tap the artist** on an album page to open their page.
- **Album columns:** the grid button on Albums and artist pages picks Automatic or 2 to 6 columns.
- **Back to the playing song:** swipe Now Playing down and the song list behind it scrolls to the playing song.
- **Fixed:** levelling sometimes skipped the next song, and Settings was cut off on 4-inch iPhones. Tempo is greyed out while Bit-Perfect is on, since Bit-Perfect plays songs untouched.

## 1.1.1 (2026-11-17)

- **Crest Music folder:** music in **On My iPhone → Crest Music** in the Files app plays in Crest, and Add from Files and Wi-Fi Transfer copy into it. **Open Crest's Folder** under Library → Add Music takes you there.
- **Fixed:** songs put in the old "Crest" folder in Files never showed up; the jailbroken app isn't allowed to read that folder. Move them into Crest Music.
- **Small screens:** on the iPhone SE (1st gen) and other 4-inch iPhones, the cover on Now Playing is bigger and the keys are smaller.
- **A new library** shows Add from Files and Wi-Fi Transfer buttons on Home.

## 1.1.0 (2026-11-10)

- **Car Mode** (Minimal player): the cover edge to edge, then only the song and the scrubber. Tap with two fingers to play or pause; double-tap with two fingers to go in or out.
- **Cover art download:** missing covers are looked up on the iTunes Store and the Cover Art Archive. Get Info → Change Artwork → Find Online lets you pick one.
- **Resume and bookmarks:** long files (20 minutes or more by default; Settings → Resume) start again where you left them. ⋯ → Bookmarks saves points in any song.
- **Full-screen visualizer:** six presets that react to bass, mids, treble and beats. ⋯ → Full-Screen Visualizer, or double-tap the cover.
- **Skins:** `.crestskin` files change Now Playing, the mini player and the accent colour. Settings → Skins; Share Template gives you a starting file.
- **Background Visuals:** a soft light that moves with the music behind the song on Now Playing, in the mini player, and at the top of Home. Settings → Background Visuals: Off, Subtle or Strong. It stops when nothing is playing and stays still in Low Power Mode or with Reduce Motion on.
- **Play and Shuffle on Home:** start the whole library in one tap.
- **The Deck is a solid panel** with Tone and Space at the top, presets (Flat, Bass, Treble, Loud, Warm) and plainer names (No Clipping, Full EQ, Crossfade, Levelling, Keep Pitch). Tap any control or turn a knob to see what it does.
- **A heart replaces the five stars.** Songs you rated 4 or 5 stars are favourites now. Home has a Favourites shelf, and smart playlists have a Favourite rule.
- **Now Playing matches the mini player:** the song sits in the same display, with the same keys. The small visualizer over the cover is gone; double-tap the cover for the full-screen one.
- **USB DACs:** Crest asks the DAC for the song's sample rate a second time and waits longer for it to switch. This may help DACs that stayed on one rate; it isn't confirmed on a DAC yet. Signal Path (tap DIRECT or RESAMPLED) now shows what was asked and has an Ask Again button.
- **Fixed:** the Deck's preamp could read "-0.0"; the EQ curve stayed lit after turning the EQ off from the Deck; cover search could come back empty or with blank thumbnails.

## 1.0.0 (2026-11-01)

- **Out of beta.** Thanks to everyone who tested and sent requests.
- **Every song at its own sample rate, one after another.** When a song ended and the next one had a different rate (say 44.1 kHz, then 96 kHz), the next one was quietly converted to the old rate. Now Crest switches the output between them, with a very short pause only where the rates differ. Albums at one rate stay gapless. Crossfade and Automix still play both songs at one rate while they blend.
- **USB DACs that switch rates a moment late** no longer get stuck converting everything to one rate.
- **Classic:** turn the whole app into an iPod classic, with a click wheel you can really turn. Settings → Appearance → Player Skin. Browse by Playlists, Artists, Albums, Songs and Genres. The cover on the right now shows in full (it was cut in half).
- **CarPlay log:** if CarPlay acts up, Settings → CarPlay → Share CarPlay Log and send it in an issue.
- **VU Meters** now also shows greyed out in the Classic player, with the reason.

## 1.2.0~beta4.1

- **Fixed:** Beta 4 shipped with the plain fallback screens on iOS 15 to 17 (the newer look didn't load). 4.1 brings the normal screens back everywhere.
- **VU meters in the Minimal Player:** the ⋯ menu now shows the VU Meters item greyed out with the reason (they only fit the Crest Player). It was missing on iOS 15.
- **Files import on sideloads:** picking music in Files now shows the import and the result, and the picker accepts every audio type. Still needs testing on a real sideload.
- **Plus Beta 4:** shuffle an artist from Search, no 50-song search limit, covers you add show right away.

## 1.2.0~beta4

- **Shuffle an artist:** a shuffle button next to each artist in Search plays all their songs, from every album, in random order.
- **More search results:** songs in Search no longer stop at 50.
- **Covers:** a cover you add in Get Info now shows right away. Crest also finds folder art named cover, folder, front, album or AlbumArt (any case, jpg or png), and prefers a FLAC's front cover.

Thanks to HalfManHalfDragon on Discord for these.

## 1.2.0~beta3

- **Bit-Perfect mode:** your songs reach the output exactly as they are in the file, with nothing in between. Tested sample for sample. A **BIT-PERFECT** label shows when it really is, and tapping the format chips on Now Playing tells you why when it isn't (Settings → Bit-Perfect).
- **Minimal Player:** a calm, big-type layout for Now Playing, if you prefer it (Settings → Appearance).
- **Big libraries:** you see the scan progress ("1,240 of 5,800 songs"), Crest saves as it goes, and it no longer closes during or after a long scan (thousands of songs in one album, or leaving the app mid-scan). Tested with 23,000 songs.
- **Fixed:** the lyrics page could slide off the screen with no way out (with real cover art).
- **iOS 15 fixes:** the Settings, Add and EQ Done buttons and the Deck icon were missing.

