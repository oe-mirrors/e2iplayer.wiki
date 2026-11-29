# Controls and navigation

How to use E2iPlayer with the remote control: the start screen, the lists inside a host, favourites, search and the coloured markers.

> **Tip:** inside a host, **BLUE** → **Help** shows a short key overview on the TV.

---

## Starting E2iPlayer

- **Plugin browser** → E2iPlayer, or
- **BLUE** while watching TV (extension list) → E2iPlayer, or
- **Main menu** → E2iPlayer (if switched on).

Which of these entries exist is set in *Settings → Basic configuration*. See [Settings explained](https://github.com/oe-mirrors/e2iplayer/wiki/E2iPlayer-settings).

---

## The start screen (hosts and groups)

E2iPlayer calls the sites it supports **hosts** (or services). By default they are sorted into **groups** (*Movies and series*, *Live*, *German*, *English*, *Music*, …) and shown as icons. The layout depends on *Settings → Skin → Hosts list type*:

- **Graphic services selector** (icon grid, default)
- **List view** (list with icons; each row shows the host's title and its key, e.g. `https://aniworld.to/ (aniworld)`, or `aniworld.to (aniworld)` with *Settings → Skin → Host titles in lists* = *Short name*)
- **Simple list** (text only, fastest; no reordering or group editing, but [folders](#folders-inside-a-group) work)

With *Enable hosts groups* switched off, you get one list of all hosts instead of groups.

Some groups worth knowing:
- **Worldwide**: hosts that work in every country and language, e.g. YouTube, Dailymotion, Twitch, Vimeo, TED, SHOUTcast, Mixcloud. They stay in their language/topic groups as well.
- **IPTV Portals**: your own IPTV accounts, *Xtream IPTV* and *Stalker Portal (MAG)*. Both can sort their categories and lists (*Sort the list:* Default / A-Z / Z-A in the host settings), hide categories by words (*Hide categories containing (comma separated):*) and also read the accounts / portals of other IPTV plugins on the box (Xtream: X-Streamity and GT IPTV Player Pro, Stalker: EStalker and GT IPTV Player Pro; read only, can be switched off in the host settings).
- **Adult**: the XXX host as its own group.
- **News**: news channels and sites (e.g. Euronews, Al Jazeera, DW, TVN24). Its icon can also be used for your own folders.
- **Language groups**, e.g. *German*, *English*, *Arabic*, *Polish*, *Greek*, *Latino*, *Dutch*, *Turkish*, *Portuguese* and *Nordic* (Swedish, Norwegian, Finnish and Danish hosts).
- **User defined**: favourites, local media, URL list, E2iPlayer info and the [Group search](#group-search).
- **Torrent**: the torrent hosts. Only shown while torrent playback is switched on, see [Torrents with TorrServer](https://github.com/oe-mirrors/e2iplayer/wiki/Torrents-with-TorrServer).

The group icons carry the group's name. The group titles show how many hosts are in the group, e.g. *German (12)*, *All (200)*. In the icon grid the tile size is *Settings → Skin → Service icon size* (135x135 by default on FHD/WQHD skins, 100x100 on HD).

Below the icons (or the list) an **info line** shows the selected host's name and the date of its last change, e.g. `Host: youtube, Last Modified: 05.10.2026` (for the XXX host its version). Useful when you report a problem.

### Keys

| Key | Function |
|---|---|
| **OK** | Open the group, folder or host. A PIN-protected host asks for the PIN first (see [Settings → Security](https://github.com/oe-mirrors/e2iplayer/wiki/E2iPlayer-settings#5-security-configuration)). |
| **EXIT** | Back from a folder to its group, from a group to the group list. On the group list: close E2iPlayer. |
| **MENU** | Open the E2iPlayer **settings**. |
| **RED** | **Enable reordering** / **Disable reordering** (see below). |
| **GREEN** | **Disable/Enable groups**: choose which groups are shown. |
| **YELLOW** | Open the **Download manager**. |
| **BLUE** | **More** menu (see below). |
| **INFO** / **EPG** / **HELP** | Open the **Info screen** (About, System information, debug log). |
| **1–9** | **T9 letter jump** (with *T9 letter jump in lists* on): jumps to the next group or host whose name starts with one of the key's letters (2 = A B C). Pressed again within a second = next letter; after a pause = next entry with the same letter. Works in every view and every group, also *All*; off while reordering. |

> On images other than openATV, Egami and Pure2, the icon grid looks slightly different: only BLUE (*More*) and MENU are shown, and the tiles *All* and *Configuration* are at the end of the list. Everything else is in the BLUE menu.

### BLUE "More" menu on the start screen

Depending on where you are, it offers:

| Option | What it does |
|---|---|
| **Add host … to group** | Adds the selected host to another group. |
| **Move to folder...** | In a group: puts the selected host into one of the group's folders or into a new one (see [Folders inside a group](#folders-inside-a-group)). |
| **Remove from folder** | Inside a folder: puts the selected host back into the group. |
| **New folder...** | In a group: creates a folder in this group. |
| **Select hosts for this folder...** / **Rename** / **Change folder icon** / **Delete folder** | On a folder (*Select hosts …* also inside a folder): see [Folders inside a group](#folders-inside-a-group). |
| **Enable / Disable reordering mode** | Same as RED. |
| **Sort by name** | Sorts the current list alphabetically (folders first). |
| **Search** | Find a host by name in the current list; in a group also the hosts inside its folders (shown as *Name [Folder]*). Several matches open a list. |
| **Download manager** | Opens the download manager. |
| **Disable/Enable services** | Switch hosts on or off (on the host list and in *All*). |
| **Disable/Enable groups** | Choose which groups are shown (on the group list). |
| **Reset to defaults** | Resets the order and hidden entries of **this list** to the default. Only shown when you changed something. In a group with folders it deletes the folders too (you are asked first); not offered inside a folder. |
| **Hide "…" group** | Hides the selected group. |
| **Remove "…" item** | Removes the selected host from this group, also from inside a folder (it stays available in *All*). |
| **Settings** | Same as MENU. |
| **Info** | Opens the Info screen (About, System information, debug log). |

### Arranging hosts and groups

- **Change the order:** RED (or BLUE → *Enable reordering mode*), select an entry, **OK** to pick it up (*MOVE: …*), move it with the arrow keys, **OK** to drop it. RED again to finish. The order is saved automatically.
- **Hide a group:** BLUE → *Hide "…" group*, or untick it with **GREEN** (*Disable/Enable groups*). To show it again, tick it with GREEN.
- **Your own group:** the group *User defined* starts with favourites, local media, URL list, E2iPlayer info and Group search. Add more hosts to it with BLUE → *Add host … to group*.
- **All hosts:** the group **All** always contains every enabled host.
- **Switch a host off completely:** BLUE → *Disable/Enable services*, or *Settings → Service configuration → Services configuration*.
- **Undo everything in a list:** BLUE → *Reset to defaults*.

### Folders inside a group

A long group can be split into your own **folders**, e.g. *Sport*, *Religion*, *Movies* and *Series* inside the group *Arabic*. The default groups stay as they are; the folders are only an extra layer inside a group.

- **Create a folder:** in a group, BLUE → **New folder...** → enter a name. The list *Select hosts for this folder...* opens right away: tick the hosts that belong into the folder and save with **GREEN**.
- **Open a folder:** **OK**. **EXIT** goes back to the group. When you leave a host you opened from a folder, you are back in that folder.
- **Put one host into a folder:** BLUE on the host → **Move to folder...** → choose a folder, or **New folder...** to create one with this host in it. Inside a folder the same list also has **Remove from folder**, and BLUE on a host offers **Remove from folder** directly.
- **Folder menu** (BLUE on a folder):
  - **Select hosts for this folder...**: every host of the group with a tick. **OK** or **LEFT/RIGHT** ticks or unticks a row, **BLUE** ticks all / none, **YELLOW** goes back to the state when the list was opened, **GREEN** saves, **EXIT** asks *Save changes?*. The folder's hosts come first, then the group's own hosts, then the hosts of other folders with *[folder name]* behind them. Ticked hosts move into the folder (also out of another folder), unticked hosts of the folder go back to the group.
  - **Rename**: change the name. Empty names and the name of another folder of the same group are not accepted.
  - **Change folder icon**: the plain folder icon (*Default*) or one of the group icons (*Movies and series*, *Sport*, *Music*, *Documentary*, …).
  - **Delete folder**: after a question, the folder is removed and its hosts go back to the group, at the folder's place.
- **OK on an empty folder** opens *Select hosts for this folder...* directly.
- **Display:** a folder shows *Name (number of hosts)*. In the icon grid, a folder with the plain folder icon has its name written on the icon; a folder with a group icon shows that icon's own label. The header inside a folder shows *Group / Folder* (not in the icon grid of other images, which has no header line).
- **Order:** folders are moved like hosts (RED). *Sort by name* puts the folders first.
- A host is always in **one place**: in the group itself or in exactly one folder of that group. The group title (e.g. *Arabic (42)*) counts the hosts in the folders too, and *Add host … to group* knows that a host is already in the group.
- Folders work in every group except **All**, in all three list types.
- Hosts that are hidden right now (switched off, torrent playback off) keep their place in the folder and come back there.
- Only one folder level: there are no folders inside folders.

**Favorites** and **LocalMedia** (files on your HDD/USB) are also shown as hosts.

---

## Inside a host

A host shows lists of categories, videos, search entries and so on. The footer only shows keys that do something for the selected item.

### Keys

| Key | Function |
|---|---|
| **OK** | Open the category / play the video. A locked folder asks for the PIN. |
| **EXIT** | One level back: to the list you opened this one from. If you paged through the list (next page, jump, first / previous / last page, CH+ / CH−), EXIT skips all these pages in one step - use **CH−** for one page back. While a list is loading: cancel loading. |
| **RED** | **Close**: back to the host/group selection. |
| **GREEN** / **RECORD** | **Download** the selected video (only for items that can be downloaded). See [Download manager](https://github.com/oe-mirrors/e2iplayer/wiki/Download-manager). |
| **YELLOW** | **Refresh** the current list. |
| **BLUE** / **OPTION** | **More** menu (see below). |
| **MENU** | Item actions: favourites, watched status, host-specific actions (see below). |
| **INFO** / **EPG** | Show details (description, cover, extra info) of the selected item, with the title's backdrop behind it (*Settings → Skin → Backdrop (fanart)*). On a film or series: **BLUE** *Trailer* (see [Trailer](#trailer)). |
| **PLAY** | **Autoplay**: plays the list from the selected item on, one after another. A short countdown runs between items (*Autoplay start delay*). EXIT or STOP in the player, or EXIT during the countdown, stops it. See [Playlists and selection](https://github.com/oe-mirrors/e2iplayer/wiki/Playlists-and-selection). |
| **CH+** | **Next page**, if the list has a "next page" entry. |
| **CH−** | **One page back**: to the page before (after a jump to page 78, CH− opens page 77, then 76, …). On page 1 it does nothing. Both CH keys do nothing while a list is loading. |
| **1–9** | **T9 letter jump**: jumps to the next entry starting with that letter (2 = A B C, 3 = D E F, …). Pressing the same key again within a second takes its next letter (4, 4 = H); after a pause it starts at the first letter again, so 2, pause, 2 steps through the entries with A (like Enigma2's movie list). |
| **0** | Play with automatic player selection. |
| **TEXT** | **Poster grid on / off** (only shown for lists that bring their own pictures). See [Poster grid](#poster-grid). |

**Number keys with T9 switched off** (*T9 letter jump in lists* = No):

| Key | Function |
|---|---|
| 1 | Play with the first player, with buffering |
| 2 | Play with the second player, with buffering |
| 3 | Play with the first player, without buffering |
| 4 | Play with the second player, without buffering |
| 8 | Start autoplay |

Keys 1–4 also remember that player for this host. With T9 on (default), 1–9 only jump, also when no entry starts with the letter, so typing a letter with several presses never starts a video or autoplay.

**Selection mode** (BLUE → *Select*): **OK** marks or unmarks the row instead of opening it, **EXIT** ends the selection mode. See [Playlists and selection](https://github.com/oe-mirrors/e2iplayer/wiki/Playlists-and-selection#selection-mode-marking-rows).

### BLUE "More" menu inside a host

| Option | When | What it does |
|---|---|---|
| **Add to User Links** / **Edit User Links** | YouTube, URL list, XXX | Save a link (e.g. a YouTube channel) in your own link list, or edit that list (see below). |
| **Add item to favorites** / **Edit favorites** | Items that can be saved | Save the item in a favourites group / open the favourites manager. |
| **Set active movie player** / **Change active movie player** | Always | Choose which player this host uses: *Auto selection based on the settings*, or a player with/without buffering. Stored per host. |
| **Play all from here** / **Select** / **Select all** | Lists with at least two video, audio or picture rows | Start autoplay at the selected row, or switch on the selection mode (OK marks rows). |
| **Play / Download / Add … to favourites / Remove … from favourites marked items (n)**, **Unselect all** | Selection mode | What can be done with the marked rows. |
| **Randomize a playlist** / **Undo shuffle**, **Reverse a playlist** / **Undo reverse** | Lists with more than one playable item | Shuffle or reverse the playable items of the list (toggles, the header shows *shuffled* / *reversed*). |
| **Download all items of this page** | Lists with at least two video/audio rows that can be saved as favourites (not in the XXX host) | Batch download of the page. |
| **Poster grid on** / **Poster grid off** | Lists with pictures | Same as the **TEXT** key, see [Poster grid](#poster-grid). |
| **Configure host** | Always | The host's own settings (logins, quality, proxy, …), if it has any, and its PIN protection. |
| **Edit search history** | Hosts with search | Rename, sort or delete previous searches. |
| **Download manager** | Always | Opens the download manager. |
| **Find item** | Lists with more than one entry | Type part of a title. One match jumps to it, several matches open a list. |
| **Help** | Always | Short key overview. |
| **Exit** | Always | Close E2iPlayer. |

The list functions (autoplay, selection, shuffle/reverse, batch download) are explained on [Playlists and selection](https://github.com/oe-mirrors/e2iplayer/wiki/Playlists-and-selection).

### Poster grid

With *Settings → Skin → Poster grid for lists with pictures* on (default off), or after **TEXT** / BLUE → *Poster grid on*, lists whose items bring their own pictures are shown as a grid of posters with the title below. Lists without pictures stay normal lists. The switch is the setting itself: it applies at once and stays for all hosts.

- **Arrow keys** move between the tiles (LEFT / RIGHT continue in the row before / after), **CH+ / CH−** still page through the host's pages, OK / INFO / GREEN / MENU work as in the list.
- Portrait posters are shown in two rows; when most pictures of the list are landscape (video thumbnails), the tiles are 16:9 in three rows. *Number of rows* (below the poster grid setting) sets 1-4 rows instead: fewer rows give bigger posters.
- With the built-in skin the grid takes the place of the cover and part of the description. Other skins keep their layout; their cover box shows the picture of the selected tile.
- Favourite, download, selection and watched markers are drawn on the poster.
- Posters load while they are shown. A poster that could not be loaded shows a red X and is loaded again later.
- The selected item stays selected when you switch between list and grid.

### MENU "Select action" inside a host

| Option | What it does |
|---|---|
| **Add item to favorites** | Save the item in a favourites group (you choose the group or create a new one). |
| **Remove from favorites (…)** | Shown when the item is already a favourite: removes it from all groups. |
| **Set watched** / **Unset watched** | Mark the item as watched or not watched (for hosts with watched support, e.g. the mediathek hosts and favourites). |
| **Trailer** | Film and series rows (see [Trailer](#trailer)). |
| Host-specific actions | Some hosts add their own entries, e.g. in favourites groups with YouTube channels: *YouTube channels: sort by newest upload* / *original order*. |

### Trailer

**MENU → Trailer** on a film or series row (in every host except YouTube and XXX; not on list folders like *Action* or on live channels), or **BLUE** *Trailer* on its INFO page, looks for trailers of the title:

1. the host's own trailer of the row (a YouTube link or a direct video),
2. TMDb, when a TMDb API key is set (*Settings → Metadata providers*): the trailers and teasers of the title, the wanted language first,
3. a YouTube search for `<title> <year> <search words>` (Shorts left out). The videos whose title fits the film best come first, then the ones with the search words and *trailer*.

A list of the hits opens; **OK** plays the trailer in your player (with its description and chapters in the player's MENU). Afterwards the list is shown again. Trailers get no watched mark and can't be downloaded.

Settings (*Settings → Metadata providers*): *Trailer language*, *Words added to the trailer search*, *Play the first trailer at once* (no list, the first hit plays). See [Settings explained](https://github.com/oe-mirrors/e2iplayer/wiki/E2iPlayer-settings#4-metadata-providers-configuration).

---

## Searching

Hosts with a search function show these entries:

- **Search**: opens the keyboard. The last search is already filled in (*Remember last search entry*). Suggestions appear while typing, if enabled.
- **Search history**: your previous searches. OK searches again.
- **Edit search history**: rename, sort and delete entries.
- **Delete search history**: deletes all entries of this host.

In the search history list, the number keys always jump to the entry starting with that letter.

### Search history editor

| Key | Function |
|---|---|
| **OK** / **BLUE** | Rename the entry |
| **RED** | Delete the entry |
| **GREEN** | Enable/disable reordering (OK picks up and drops, UP/DOWN moves) |
| **YELLOW** | Save |
| **MENU** | Options: *Add new entry*, *Sort A-Z*, *Sort Z-A*, *Reset to saved order*, *Enable reordering*, *Fix/Unfix jump target* |
| **INFO** | Help |
| **1–9** | T9 letter jump |

### Group search

The host **Group search** (in the group *User defined*) searches all hosts of one group at once:

1. Open it and pick a group, then enter the search term.
2. Every host of the group that has a search is asked, six at a time (at most 45 s per host). **EXIT** during the search lists what was found until then.
3. You get one row per host with hits (per search type of the host); its description lists the first titles. The last row says how many hosts were asked.
4. **OK** opens that host's own result list. From there the host works as if you had opened it yourself: next page, links, INFO, watched flag, favourites, download.

Skipped: hosts locked with a PIN, hosts without a search, the XXX host (own search) and YouTube. Message boxes and captchas of the asked hosts are collected instead of popping up, and nothing goes into their search history.

The [web interface](https://github.com/oe-mirrors/e2iplayer/wiki/Web-interface#search) also has a search across all active hosts.

---

## Selecting a link

Many videos are available from several hosters (mirrors):
- With **one** link, playback starts right away.
- With **several** links, the **Select link** list opens. Choose one.
- With *Backdrop (fanart)* on, the title's backdrop is shown behind the list.
- If a link fails, you get *"No valid links available."* and the list opens again. The failed link is shown **in red**, so you can pick another one.
- A link you already chose while the host is open gets a tick and grey text. The marks are forgotten when you leave the host.

**Without the list** (*Settings → Players & playback*):
- **Default video quality**: when the links are the qualities of one video (e.g. 1080p / 720p / 480p), the one closest to your choice starts right away: the highest one not above it, or the lowest one when all are above it. *Best* takes the highest. *Ask* (default) shows the list as before.
- **Select link automatically**: the mirrors are tried one after the other: your quality first, then the next lower ones, mirrors without a quality in their name, the higher ones last. Mirrors that already failed and trailers are skipped. A mirror that cannot be resolved, or whose stream stops in the external player before the picture starts, is skipped without a message; the status line shows *Trying link 2 of 5*. Only the last mirror shows its error, and if it cannot be resolved either, the list opens for a choice by hand. Leaving the player with EXIT never switches to another mirror.
- In an automatic choice, H.264 links wider than 1920 pixels (e.g. 2592x1080) are left out when there is something else: most receivers play only the sound of them.
- Autoplay always chooses this way, also with *Select link automatically* off.

**DASH (MPD) links** are listed like HLS qualities: one row per video × audio track, named `[audio language, codec, channels] bitrate, resolution, video codec, HDR, fps`, the main audio first. VP9, AV1 and Dolby Vision tracks come last (many boxes can't play them, but you can still pick them by hand), DRM-protected tracks are left out. The chosen quality is really played: the player gets a local MPD with only that video and audio.

---

## Favourites

### Adding
In a host: **MENU** (or BLUE) → **Add item to favorites** → choose a group, or **Add new group of favorites** (with name and description).

### Watching
Open the host **Favorites** on the start screen. Your groups are listed there, and in each group the saved items.

A group with more than one YouTube channel also shows **Newest videos (all YouTube channels)**: the latest uploads of these channels, newest first (switch it off in the Favorites host settings: *Show "Newest videos" of all YouTube channels in a group*). **INFO** on one of these videos shows its full description from YouTube. The age of the video is only in the description, not in the title, so it doesn't end up in the file name of a download.

### Several items at once
In a host list or inside a favourites group: BLUE → **Select**, mark the rows with OK, then BLUE → **Add marked items to favourites (n)** or **Remove marked items from favourites (n)**. See [Playlists and selection](https://github.com/oe-mirrors/e2iplayer/wiki/Playlists-and-selection#what-happens-with-the-marked-rows).

### Favourite sites of the XXX host
The XXX host keeps its own list of favourite **sites**: **MENU** on a site in its main menu → *Add item to favorites* / *Remove from favorites*. Favourite sites get the favourite star at the end of the row, and the folder **+++ Favorites +++ (n)** at the top of the XXX main menu lists them, grouped like the main menu, with a search over these sites only. The list is stored in the config folder (`hostxxx/xxxfavorites.txt`).

### Favorites manager
Open it with BLUE → **Edit favorites**.

**Group view:**

| Key | Function |
|---|---|
| **OK** | Open the group |
| **RED** | Remove group |
| **GREEN** | Add new group |
| **YELLOW** | Enable/disable reordering (UP/DOWN moves, LEFT/RIGHT moves a page, OK ends) |
| **BLUE** | Edit name and description |
| **MENU** | Sort A-Z / Z-A |
| **1–9** | T9 letter jump |
| **EXIT** | Close (asks *"Save changes?"* if something changed) |

**Inside a group:** **RED** remove item, **GREEN** copy the item to another group, **BLUE** rename, **EXIT** back to the groups.

---

## User Links (link list editor)

Some hosts use your own link lists:
- **URL list**: *Videos*, *Live streams*, *User files*
- **XXX**
- **YouTube**: channels you saved with *Add to User Links*
- **Webstream → RSS / Atom feeds**: your own feeds (`feedlist.txt`, see below)

Open it with BLUE → **Edit User Links**.

| Key | Function |
|---|---|
| **OK** | Edit the line |
| **RED** | Delete the line |
| **GREEN** | Enable/disable reordering (UP/DOWN moves the row, OK saves, EXIT cancels) |
| **YELLOW** | Move the link to another group (or a new group) |
| **BLUE** | Sort A-Z / Z-A |
| **MENU** | **Add new entry**: name, link and group by hand |
| **EXIT** | Close |

With *TV picture in the menus (MiniTV)* the editor is shown full screen with the TV picture top right.

**Editing the list files by hand** (`ytlist.txt`, `urllist.txt` and `feedlist.txt` in the folder set in the host settings, default `/hdd/`; `xxxlist.txt` in the folder of the XXX host's settings): a line with only `[Group]` puts the following lines into that group, separator lines like `=====` are skipped, and a line with only a link is listed with host and id as its title. A BOM at the start of the file does no harm.

What a saved link opens:
- **YouTube channel**: one folder per tab the channel really has (Videos, Shorts, Live, Podcasts, Courses, Releases, Playlists, Home), with the channel picture. A link to a tab (`/shorts`, `/live`, `/playlists`, …) opens that tab; playlists are listed completely, not only the first 100 videos.
- **Dailymotion user or playlist page** (URL list): a folder with the owner's videos and playlists, or the playlist's videos.
- **Pictures and audio** (URL list): picture links (also `.webp`, `.gif`, `.avif`) and audio links get their own row type and can be saved as favourites; local paths play like `file://` links.

### RSS / Atom feeds (Webstream)

The host **Webstream** has a section **RSS / Atom feeds** that reads your own `feedlist.txt` (lines `[group] title;url`, like `urllist.txt`). There are no preset entries.

- Each entry of a feed is listed with its date (local time) and title; the text is in the INFO view.
- Podcasts: audio / video attachments play directly. Links E2iPlayer knows (e.g. YouTube channel feeds) are resolved.
- A plain text file (e.g. a commit log) opens as text, one item per entry.
- An address without a feed shows *"No RSS / Atom feed at this address."*; a missing or empty `feedlist.txt` shows the reason and the path.
- BLUE → *Edit User Links* opens `feedlist.txt` in the link list editor.

---

## Coloured titles and markers

Items in the lists can be coloured and marked:

| Marking | Meaning | Default colour |
|---|---|---|
| Title grey + badge on the icon | **Watched** | grey |
| Title yellow + badge on the icon | **Started**, not finished | yellow |
| Title green + download symbol at the end of the row | **Downloaded** (file still exists) | green |
| Download symbol (in progress) at the end of the row | In the download queue / downloading | — |
| Title cyan + star at the end of the row | **In your favourites** | cyan |
| Tick on the item icon | **Marked** in the selection mode | — |

- **Started** is set automatically when playback starts.
- **Watched** is set automatically when you stop after more than 95 % of the video (with the external players).
- Seasons and series are marked from the state of their episodes.
- Set or remove it manually with **MENU** → *Set watched* / *Unset watched*.
- A recording of a **live** stream (GREEN on a live row) gets no downloaded marker; the next broadcast is a new one.

Colours and switches are in *Settings → Service configuration* (*Allow watched flag to be set*, *Mark downloaded items*, *Mark favourite items*). Watched status and favourites can be deleted in *Settings → Storage → Detail/expert mode*.

---

## Info screen

Start screen **INFO** (or **BLUE** → **Info**), or **INFO** in the settings.

| Key | Function |
|---|---|
| **LEFT / RIGHT** | Switch page: *About*, *System*, *Log* |
| **UP / DOWN** | Scroll |
| **GREEN** | Save the page to `/tmp` (for bug reports) |
| **YELLOW** | *Log* page: auto refresh on/off |
| **BLUE** | *Log* page: clear the debug log |
| **OK / EXIT** | Close |

The **System** page lists the receiver (CPU architecture, kernel, free RAM, date and time, whether IPv6 is in use), the download and buffering folders with their free space, and every tool and Python module E2iPlayer uses, each with its version or *not installed*. For a missing one it says what does not work without it (e.g. HLS downloads, JavaScript hosts, subtitles, torrents, *ffprobe*: no file details on INFO in the player, *exteplayer3png*: no image subtitles, *e2ipow*: slower captcha check on Byse). A tool that is installed but crashes or cannot be executed shows *installed, does not start (path)*.

See [How to create debug logs](https://github.com/oe-mirrors/e2iplayer/wiki/How-to-create-debug-logs) for details.
