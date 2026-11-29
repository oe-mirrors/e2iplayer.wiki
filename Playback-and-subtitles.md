# Playback and subtitles

Which player E2iPlayer uses, the keys during playback, audio tracks, picture format, subtitles and resuming.

---

## The players

| Player | Description |
|---|---|
| **external eplayer3** (`exteplayer3`) | E2iPlayer's own FFmpeg-based player. Plays almost everything, has its own subtitles, audio track choice, RAM buffer and software audio decoding. **Recommended.** |
| **external gstplayer** (`gstplayer2` or `gstplayer`) | E2iPlayer's own GStreamer-based player. An alternative if eplayer3 has problems with a stream. If `/usr/bin/gstplayer2` is installed (oe-mirrors/iptvplayer-bin-components, also used by ServiceApp) it is used automatically, otherwise the old `gstplayer`. |
| **internal** | A small player inside E2iPlayer, using Enigma2's own playback and the keys of your image's movie player. |
| **standard** | The normal movie player of your image. |
| **auto** | Takes the best available: external eplayer3 → external gstplayer → internal → standard. |

The external players are only offered when they are installed (`/usr/bin/exteplayer3`, `/usr/bin/gstplayer2` or `/usr/bin/gstplayer`). The Info screen (BLUE → *Info* → *System*) shows whether they are installed.

### Which player is used?

In *Settings → Players & playback* there are **four slots**:

- *First* / *Second movie player without buffering mode*
- *First* / *Second movie player in buffering mode*

All four are *auto* by default. With both external players installed, *auto* gives eplayer3 as first and gstplayer as second player.

**Per host** you can choose a different player: in the host, **BLUE** (*More*) → **Set active movie player**. The choice is remembered for this host. *Auto selection based on the settings* removes it again.

**Quick choice with the number keys** in a host list (when T9 is off or no entry matches the letter):

| Key | Plays with |
|---|---|
| 1 | first player, with buffering |
| 2 | second player, with buffering |
| 3 | first player, without buffering |
| 4 | second player, without buffering |
| 0 | automatic choice (and forgets the per-host choice) |

---

## Buffering mode

Normally the player gets the stream address directly. In **buffering mode**, E2iPlayer first downloads the stream into a file and the player plays that file while the download continues.

- Used automatically for some links (e.g. f4m, links with special headers), otherwise as set in *Settings → Buffering*: HLS/m3u8 **on**, HTTP **off**, RTMP **off** by default.
- The **buffering screen** shows the cover of the title next to the animation, the percentage, the downloaded size and the speed. Playback starts when *Video buffer size* is reached (default 2 MB).
- Keys on the buffering screen:
  - **OK**: start playback now (when enough data is there)
  - **RECORD**: move the buffer to the download manager and keep downloading
  - **EXIT**: cancel
- **EXIT** or **STOP** in the player while the download is still running asks *"Stop playing?"*:
  - **Stop**: ends the playback (EXIT in this window too, so EXIT twice still leaves).
  - **Continue**: straight back into the player at the same position.
  - **Rebuffer**: wait until a new buffer of *Video buffer size* has arrived (live streams start again with a fresh buffer). Only offered while the download runs.
  
  After the download has finished, EXIT closes the player directly. When the player reads the buffer empty, it rebuffers on its own.
- With **exteplayer3 188 or newer** many streams that needed buffering before (disguised HLS segments, separate audio and video, some TLS 1.3 servers) are played directly. The *[HLS/M3U8] buffering* setting stays in charge.
- *"Whole file must be downloaded to start playback!"*: this MP4 has its index at the end. Wait, or use external eplayer3 without buffering, which starts much faster.
- The buffer file is written to the *Buffering location* (default: the downloads folder). Use a HDD/USB stick, not the flash.
- **DASH live streams** in buffering mode start 30 s behind live and read those 30 s at once (ffmpeg 6.1+), so the player has a margin against network stalls.
- **HLS live streams** start about 2 minutes behind live by default. If that delay bothers you (e.g. live sports), set *[HLS/M3U8] live stream starts behind live* in *Settings → Buffering* to a shorter value.

---

## Keys during playback (external eplayer3 / gstplayer)

| Key | Function |
|---|---|
| **OK** / **PLAY** / **PAUSE** | Play / pause (PAUSE also resumes, for remotes with one play/pause key) |
| **LEFT / RIGHT** | Move the seek position in 5 s steps. Hold the key for bigger steps. The jump happens one second after the last press. |
| **1 / 4 / 7** | Jump back (step size from your image's seek settings) |
| **3 / 6 / 9** | Jump forward |
| **UP / DOWN** | Move the subtitles up/down (with external subtitles). In the *Synchronize* window: change the subtitle delay. With the info panel open and a long description: turn its pages. |
| **INFO** / **EPG** | Open the **info panel** over the running video together with the info bar (see [Info panel](#info-panel-info)); a second press shows **Playback info**, a third (or EXIT) closes it |
| **BLUE** / **SUBTITLE** | Subtitle menu |
| **GREEN** / **YELLOW** / **AUDIO** | Audio track menu |
| **RED** | Video options (picture format, video mode) |
| **MENU** | Player menu |
| **8** | Loop on/off (repeats the video) |
| **RECORD** | Buffering mode only: stop playback and continue the download in the download manager |
| **CH+** / **CH−** | Next / previous playable item of the list you started from (videos and audio; PIN-protected items are skipped). Live TV stays off in between. In a *Play marked items* run only the marked items. Not for files played from the download manager. |
| **>\|** / **\|<** | With [chapters](#chapters): next / previous chapter. Without chapters (and on the last chapter, or in the first seconds of the first one) like CH+ / CH−. |
| **EXIT** | Close the open window, hide the info bar, or stop playback (in buffering mode with the download still running: the *Stop playing?* choice, see [Buffering mode](#buffering-mode)) |
| **STOP** | Stop playback |

- Fast forward / rewind (FF/REW, trick play) is not supported by the external players.
- Seeking only works within the part that is already available (in buffering mode: already downloaded; the jump keys and the seek bar stop a few seconds before the end of the downloaded part). **Live streams cannot be seeked.**
- The exact keys for 1/3/4/6/7/9 and STOP depend on your image's key settings.

### Player menu (MENU)

- **Configuration**: the external player settings (subtitle look, info bar, …). Some changes only apply after restarting the video: *"Some changes will be applied only after movie player restart."* See [Settings explained](https://github.com/oe-mirrors/e2iplayer/wiki/E2iPlayer-settings#external-movie-player-config).
- **Subtitles**
- **Audio tracks** (when the video has several)
- **Video options**
- **Show playlist** (only during autoplay, see [Autoplay](#autoplay))
- **Chapters** (only when the video has [chapters](#chapters)): list with times, the current one marked, OK jumps there
- **Description**: the host's INFO page of the running video (cover, details, whole text); without one the description of the link, the file or the list row
- **Stop playback with buffer save** (buffering mode only)

### Audio tracks

**GREEN**, **YELLOW** or **AUDIO** opens *Select audio track*. The tracks are shown as `[codec] name`. Your choice is remembered for this video. If the stream has no audio track information: *"Information about audio tracks not available."*

With exteplayer3 188, a **dual mono** track (two languages on the left and right channel) also offers *Dual mono: Left* / *Stereo* / *Right*.

No sound with AC3/EAC3/DTS/AAC? Try the software decoder for that format in the external player config (*Use software decoder for the …*), or let exteplayer3 188 convert DTS / TrueHD to AC3 / E-AC-3 (*Convert … to*, see [Settings explained](https://github.com/oe-mirrors/e2iplayer/wiki/E2iPlayer-settings#external-movie-player-config)).

**YouTube 5.1:** the YouTube host setting *Audio 5.1 (AC-3 / E-AC-3)* (default off) takes the 5.1 track of a video when it has one, instead of the stereo AAC track. It is off by default because on some Vu+ boxes the AC-3 / E-AC-3 track hangs in exteplayer3 after seeking back and pausing.

### Video options (RED)

- **Video policy**, **Video policy for 4:3**, **Aspect**: picture format (letterbox, pan&scan, stretch, …). The picture changes while you move through the list. The choice is remembered for this video.
- **Video mode**: switch the output resolution (e.g. 1080p / 2160p). You are asked *"Is this message displayed correctly?"*. Without an answer it switches back after 10 seconds. When you leave the player, the previous mode is restored.

Only options your box supports are shown.

### Info bar

The look depends on *Settings → Skin → Player Skin*:
- **modern** (default): a dark floating panel with the title's poster, title, a meta line (host, length, year, genre, country), the rating of the host's page (e.g. *IMDb 7.2*), badges of the playing formats (4K, HEVC / H.265, 10bit, HDR10, DV, frame rate, 5.1, DTS-HD MA, the shown subtitles, video bitrate), a play/pause button with the key hints, a progress bar and a row with video, video codec, audio, audio codec and subtitles.
- **modern small**: the same look, smaller and more transparent, without that last row (its values are in the badges and on *Playback info*).
- **classic** and the colour themes: the former bar with title, progress bar (with the buffered part), times, play/pause and loop icon, the player logo and the video information, e.g. `h264 1920x1080p, 25fps, 16:9, HLS` (the last part is the **stream type**), and the audio format.

In every skin:
- During autoplay the line `Playlist n/m`, e.g. `Playlist 3/10 (marked, shuffled)`.
- With [chapters](#chapters) the current chapter in front of the title, and marks on the progress bar at the chapter boundaries.
- The title is shown as the host gives it (the file name of a download keeps its cleaned form).
- It hides after *Info bar timeout* (default 5 s) and stays visible while paused.
- A clock (*Video player OSD clock format*) can be set in *Settings → Skin*.
- The front display (LCD/VFD) shows title, cover, progress and times (*Settings → Skin → LCD / VFD*, see [Settings explained](https://github.com/oe-mirrors/e2iplayer/wiki/E2iPlayer-settings#6-skin-configuration)).

While a stream opens, the external player shows the title's cover in the middle of the screen (until the picture starts, at most 60 s).

### Info panel (INFO)

**INFO** during playback opens a panel over the running video, together with the info bar. It shows:
- title and cover, host, link and server
- video and audio formats. For local files and the buffer file: container, profile, bit depth, HDR, channels and bitrates (read with `ffprobe`); for streams the bitrate from the link list
- the rows and the text of the host's INFO page (fetched in the background when the playback starts; until then the description of the list row). A long description is split into pages: **UP / DOWN** turn them.

**INFO a second time** shows **Playback info**: the video, audio and subtitle track in three columns (codec, profile, resolution, frame rate, bit depth, pixel format, HDR, colour space, bitrate, channels, sample rate, language, format, and the current song of a radio stream). The values come from the player (exteplayer3 188 reports most of them; older players and gstplayer show what they report) and, for local files, from `ffprobe`. **INFO a third time** or **EXIT** closes it.

The panels are opaque with rounded corners. Their background is the title's backdrop, blurred and darkened, or plain dark (*Settings → Skin → Background of the INFO panels*). Files played from the download manager or the web interface show only the data of the player and the file. The panel is added to every player skin, also to skins of other authors; a skin can set its place and width (`"infoPanel": {"x", "width", "compact"}` in its `settings.json`).

### Chapters

A video gets chapters from:
1. A chapter list in its **description** (`0:00 Intro`, `04:27 Part 2`, …, like on YouTube): at least 2 chapters, the first at 0:00, each at least 10 s long. This works for streams (e.g. YouTube) and for downloaded files with their sidecar `.txt`.
2. Otherwise the chapters inside a local **MKV / MP4** (read with `ffprobe`), or the chapter list exteplayer3 188 reports for a stream.

Then:
- **>\|** / **\|<** jump to the next / previous chapter. **\|<** within the first 3 s of a chapter goes to the one before, later to the start of the current one.
- **MENU → Chapters** lists them with their times; OK jumps there.
- The info bar shows the current chapter in front of the title and marks on the progress bar (not for live streams).
- **CH+ / CH−** always go to the next / previous item.

Downloaded YouTube videos get the same chapters in the MKV and as Enigma2 cut marks.

---

## Subtitles

**BLUE** or **SUBTITLE** during playback opens *Select subtitles track*:

| Entry | What it is |
|---|---|
| **None** | Subtitles off |
| `[codec] name` | Subtitles **inside the video** (embedded) |
| `[lang] title` | External subtitles already loaded for this video |
| **Synchronize** | Shift the timing of the external subtitles (see below) |
| `[lang] title (Download suggested)` | Subtitles offered by the host. Selecting one downloads it. |
| **Load** | Load a subtitle file from the box (starts in the video's folder for local files) |
| **Download** | Search and download subtitles from subtitle websites (see below) |

Your choice is remembered for this video.

### Timing and position
- **Synchronize**: **UP / DOWN** move the subtitles earlier/later in 0.5 s steps. The window shows the delay (e.g. `+1.5s`). The delay is saved for this subtitle.
- Without the Synchronize window, **UP / DOWN** move the subtitles higher or lower on the screen. The position is saved.

### Downloading subtitles
1. **BLUE** → **Download**.
2. Confirm or simplify the movie title (*"Confirm the title of the movie"*).
3. Choose a provider (*"Select subtitles provider:"*), then the subtitles.
4. *'Subtitles "…" downloaded correctly.'*: they are loaded right away.

If nothing is found: *"Simplify the title and try again."* (e.g. without year or episode title).

**Providers:**

| Provider | Needs |
|---|---|
| OpenSubtitles.org REST, OpenSubtitles.org API, OpenSubtitles v3 (Stremio) | — (OpenSubtitles.org login optional, *Settings → Subtitles*) |
| OpenSubtitles.com API | your own free API key (*Settings → Subtitles*), login optional (more downloads per day) |
| SubSource.net, SubDL.com | — (optional API key: the official API is searched as well) |
| Subf2m, Subtitlecat (incl. machine translations), YTS Subs, MovieSubtitles.org, IndexSubtitle.cc, JustSubtitles.com | — |
| Wyzie Subs | Free API key from store.wyzie.io (*Settings → Subtitles*) |
| Titlovi.com | Free titlovi.com account (*Settings → Subtitles*) |
| Napisy24.pl, Napiprojekt.pl | Polish; Napisy24 login optional; Napiprojekt needs the subtitle parser extension |
| Subs.ro | Romanian |
| Prijevodi-Online.org | Croatian/Serbian; series without account, movies need a login (the site currently asks for a captcha at login, which E2iPlayer cannot solve) |
| Titulky.com | Czech/Slovak, only listed with Enigma2 language Czech or Slovak; login optional, otherwise the site's captcha and countdown are shown |
| Subtitles Mora (archive.org) | Arabic, only listed with Enigma2 language Arabic |
| YouTube | Only when the video comes from YouTube |

Providers for your Enigma2 language come first. Subtitles of the same release as the playing stream (resolution, source, group) are listed first. Removed because the sites are gone or blocked: OpenSubtitles.org WWW, Podnapisi.net, Subscene.com, PopcornSubtitles, Subtitles.gr.

Downloaded subtitles are stored in the cache folder (`<cache folder>/Subtitles/`) and can be cleaned up in *Settings → Storage → Detail/expert mode*. Packed subtitles need `unzip` / `unrar` on the box.

### Subtitle files next to the video
With *Automatically turn on external subtitles* (on by default), a file with the same name as a local video (e.g. `movie.srt` for `movie.mp4`) is loaded automatically, as long as you haven't chosen another subtitle for this video before. Subtitles saved with a download (`movie.de.srt`, `movie.en.srt`, see *Subtitles* in *Settings → Downloading*) are found too: the box language first, then English, then any other.

### Formats
- **Always supported:** SRT, WebVTT (`.vtt`), MPL/MPL2, SSA/ASS, MicroDVD, SubViewer and TMPlayer (also in `.sub` / `.txt` files; the content decides the format, not the extension).
- **With the subtitle parser extension** (`_subparser`), also: SMI, RT, DKS, JSS, PSB, TTML.

The extension is also faster. When it fails on a file, the Python parsers are tried. The Info screen (*System* page) shows whether it is installed. It can be switched off with *Use subtitles parser extension if available*.

- **YouTube auto-generated subtitles** are cleaned before they are shown (no word timestamps or tags in the text, no flickering in-between lines).
- **Only forced subtitles** (exteplayer3 188): an entry in the subtitle menu and a setting in the external movie player config show only the forced parts of a track.
- **Image subtitles** (PGS from Blu-ray, DVB, XSUB) inside the video are listed and shown as pictures with exteplayer3 when `exteplayer3png` (from `e2iplayer-deps`) is installed and the exteplayer3 build supports it. The Info screen shows whether it is there.
- **DASH (MPD) subtitles**: subtitle files of the MPD (WebVTT, TTML, SRT) are offered as external subtitles. Segmented subtitles of a VOD stream (TTML or WebVTT in many small pieces) are joined on the box to one `.vtt`; the download window shows *NN% (done / all segments)* meanwhile. Tracks for the hard of hearing are named *SDH*.

### Look
Font size, colour, background, border, shadow, position and line wrapping are set in the **external movie player config** (MENU → *Configuration* during playback). Most changes are visible immediately. See [Settings explained](https://github.com/oe-mirrors/e2iplayer/wiki/E2iPlayer-settings#external-movie-player-config).

---

## Resuming playback

With *Remember last watched position* (external movie player config, off by default):
- When you **stop** a video, the position is saved.
- The next time you play the same video, playback **continues automatically about 5 seconds before** that point (no question). exteplayer3 188 starts right there instead of starting at the beginning and jumping.
- *Skip video shorter than [min]* keeps short clips out of it.
- Only with the external players.

The positions are stored together with audio/subtitle choices in the movie metadata cache (`<cache folder>/MovieMetaData/`). *Delete movie metadata cache now* also deletes all saved positions.

---

## Playing downloads and local files

- **Download manager:** OK on an item → *Play with [...] player* (first or second player). Works for finished downloads, running downloads and files in the *Archive*. See [Download manager](https://github.com/oe-mirrors/e2iplayer/wiki/Download-manager).
- **LocalMedia host:** browse the drives of your box and play files directly (never with buffering).

---

## Autoplay

**PLAY** (or BLUE → *Play all from here*) in a host list plays all items one after another, starting at the selected item. Before each item a countdown runs (*Autoplay start delay*, default 3 s). The first link of each item is used; items without a working link are skipped. **EXIT** or **STOP** in the player ends autoplay. With BLUE → *Randomize a playlist* / *Reverse a playlist* you can change the order first, with BLUE → *Select* and *Play marked items* you play only the rows you marked.

During autoplay the external players show `Playlist n/m` in the info bar, and **MENU → Show playlist** lists the items of the run: OK on one of them jumps there. All details: [Playlists and selection](https://github.com/oe-mirrors/e2iplayer/wiki/Playlists-and-selection).

To go through a list by hand instead, use **CH+ / CH−** in the player: the player closes and the next / previous item of the list starts.

## Audio playback

- **Poster:** the title's picture (else the host logo) stays on the screen, small in the middle or full screen (*Poster during audio playback* in the external movie player config). With *Backdrop (fanart)* the darkened backdrop is behind it. exteplayer3 188 also shows the cover embedded in MP3 / FLAC / M4A / MKV files.
- **Current song:** the song a radio stream reports (ICY title or the title / artist tags) is shown above the poster, in the info bar, on *Playback info* and in the screensaver.
- **Screensaver:** after 5 seconds without a key the external player shows the cover or host logo, title, playing time, audio format and clock, moving on black. The first key press only ends it. Delay or off: *Settings → Screensaver configuration* (see [Settings explained](https://github.com/oe-mirrors/e2iplayer/wiki/E2iPlayer-settings#15-screensaver-configuration)).

---

## Playback problems

| Problem | Try |
|---|---|
| Stutters / stops | Lower quality, *RAM buffer size* for eplayer3 (external player config), or buffering mode |
| No sound | Software decoder for that audio format (external player config) |
| Wrong picture format | RED → *Video policy* / *Aspect* |
| Player doesn't start | Other player (BLUE → *Set active movie player*); check the Info screen whether it is installed |
| gstplayer problems | Use eplayer3. In buffering mode: check *gst-ifdsrc* on the Info screen (*System*) and reinstall it if it is "not loadable" |
| Subtitles out of sync | BLUE → *Synchronize* |
| Message with `FF_ERROR` / `GST_ERROR` | The player's error comes with a short explanation in front of it (timeout, connection failed, host not found, access forbidden, file not found, unreadable data, unplayable format, missing GStreamer plugin, DRM without key). Usually: try another mirror. |

**DRM:** streams with ClearKey keys that the host provides play with exteplayer3 188 (the keys go to the player). Other players, and streams without keys, show *"Video with DRM protection."*

More in [Troubleshooting / FAQ](https://github.com/oe-mirrors/e2iplayer/wiki/Troubleshooting-FAQ#links-and-playback).
