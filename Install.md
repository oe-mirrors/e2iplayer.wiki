# Install E2iPlayer

How to install, update and remove E2iPlayer, and which additional programs it uses.

---

## Requirements

- An Enigma2 receiver (ARM or MIPS) with a **Python 3** image, e.g. OpenATV 7.x and newer or another OE-Alliance based image.
- A working internet connection on the box.
- A HDD, USB stick or network drive is recommended for downloads, buffering and the cache (the internal flash is small).

> This version of E2iPlayer is for **Python 3 images only**. The install script stops with an error on a Python 2 image.

---

## Install from the feed (recommended)

The best way is the normal feed installation. E2iPlayer and its helper programs then come from your image's feed and are updated together with the image.

1. **Menu → Plugins** (or *Extensions*) → **GREEN** (*Download plugins*).
2. Open the category **Extensions** (on some images *IPTV*).
3. Select **E2iPlayer** and install it.
4. Restart the Enigma2 GUI if you are asked to.

Open E2iPlayer from the plugin list. Where else it appears (main menu, extensions list, …) can be set in *Settings → Basic configuration*, see [Settings explained](https://github.com/oe-mirrors/e2iplayer/wiki/E2iPlayer-settings).

---

## Install or update with the install script (console)

If E2iPlayer is not available in your feed, or you want the **newest development state** right away, use the install script. Connect to your receiver via SSH or Telnet (e.g. `ssh root@<box-ip>`) and run:

```bash
wget -q "https://raw.githubusercontent.com/oe-mirrors/e2iplayer/refs/heads/python3/e2iplayer_install.sh" -O - | /bin/sh
```

If `wget` fails with an SSL/HTTPS error (some images only have the limited BusyBox wget), use curl:

```bash
curl -fsSL "https://raw.githubusercontent.com/oe-mirrors/e2iplayer/refs/heads/python3/e2iplayer_install.sh" | /bin/sh
```

The script itself downloads with **curl** when it works, otherwise with **wget**. HTTP errors (404, rate limit) stop the download instead of saving an error page; a second try skips the certificate check. If neither tool is installed, it says so (`opkg install curl`).

What the script does:

1. Installs missing helper packages from the feed: `enigma2-plugin-extensions-e2iplayer-deps`, `enigma2-plugin-extensions-ppanel`, PyCurl (`python3-pycurl`) and duktape. On OpenPLI it also installs `libcrypto-compat` if needed.
2. Checks that the image uses Python 3.
3. Downloads the current state of the `python3` branch from GitHub and unpacks only the plugin folder. This needs about 100 MB in `/var/volatile/tmp` (RAM). On boxes with little RAM (e.g. DM800SE), where less is free, the script uses `/home/root/_workdir/tmp` (flash) instead and removes it again at the end.
4. Checks that the new plugin was unpacked completely. Only then it **deletes the installed E2iPlayer plugin folder** (`/usr/lib/enigma2/python/Plugins/Extensions/IPTVPlayer`) and copies the new one in its place. The native subtitle parser (`_subparser.so`, not part of the source archive) is kept. If the download or unpacking fails, your installed E2iPlayer stays as it is.
5. Asks whether the Enigma2 GUI should be restarted now (*y*/*n*, default yes). Don't restart while a recording is running.

The output is also written to `/home/root/_workdir/_e2iplayer_install.log` (send this file along when you report an install problem).

> **Your settings are kept.** They are not stored in the plugin folder: the options are in `/etc/enigma2/settings`, favourites, search history, host order etc. in the config folder (default `/etc/enigma2/IPTVPlayer/`). Only files you added **inside** the plugin folder yourself (e.g. your own host files or logos) are lost. Keep a copy of them.

> The script installs the newest state of the `python3` branch. It may contain changes that are not in the feed yet, and it is replaced by the next feed update if E2iPlayer is also installed from the feed.

---

## Updating

- **Installed from the feed:** update the image/plugins as usual (*Menu → Setup → Software management → Software update*, the exact path depends on the image). E2iPlayer and its helper programs are updated with it.
- **Installed with the script:** just run the script again. It replaces the plugin with the current version.
- **What is new?** The **E2iPlayer info** host (in the host list) and the *Information* page of the [web interface](https://github.com/oe-mirrors/e2iplayer/wiki/Web-interface#information) show how far your installed version is behind the current one and the changes since then.
- Sites and hosters change all the time. If a host stops working, update first, many problems are already fixed. See [Troubleshooting / FAQ](https://github.com/oe-mirrors/e2iplayer/wiki/Troubleshooting-FAQ).

---

## Helper programs

E2iPlayer uses several external programs. Most of them are in the package **`enigma2-plugin-extensions-e2iplayer-deps`** or in your image's feed. Without them the related function is simply not available (or E2iPlayer uses a slower fallback).

| Program / package | Used for |
|---|---|
| **e2iplayer-deps** (`hlsdl`, `f4mdump`, `lsdir`, `cmdwrap`, subtitle parser, `e2ipow`, `exteplayer3png`) | HLS/m3u8 buffering and downloads, continuing HLS downloads (hlsdl v0.31+), streams whose segments are hidden in PNG pictures (hlsdl v0.41+ decodes them itself, with older versions E2iPlayer does it), f4m streams, the fast subtitle parser, the fast captcha check of Byse (`e2ipow`), image subtitles (PGS/DVB) in exteplayer3 (`exteplayer3png`) |
| **exteplayer3** | External player *eplayer3* (recommended, plays most streams). Version **188** or newer plays many streams without buffering and brings resume at the start position, embedded audio covers, forced subtitles, dual mono, DTS/TrueHD conversion, ClearKey and more track details for *Playback info*; E2iPlayer finds out by itself what the installed version can do. |
| **gstplayer** | External player *gstplayer* |
| **ffmpeg** / **ffprobe** | DASH playback and downloads, joining separate audio/video (e.g. YouTube), picture conversion (WebP/AVIF covers to JPEG); `ffprobe` gives the file details and the chapters of local files in the player |
| **wget** / **curl** | Normal file downloads (Settings → Downloading → *Program for file downloads*) |
| **curl-impersonate** | Requests with the TLS fingerprint of Chrome: sites whose Cloudflare only checks that fingerprint open without a captcha, and HLS streams of servers that refuse every normal client play and download. In the openATV / OE-A feed it is installed together with `e2iplayer-deps`; on other images search the feed for `curl-impersonate`. |
| **rtmpdump** | RTMP streams |
| **duktape** / **QuickJS** | JavaScript engine some hosts need to decode their links. *VidCore / VidUp / VidFast* need **QuickJS** (`qjs`, package `quickjs`) to resolve on the box. |
| **PyCurl** (`python3-pycurl`) | Alternative HTTP library, can help with TLS/SSL problems (*Use the PyCurl for HTTP(S) requests*) |
| **Pillow** (`python3-pillow`) | Converting WebP/AVIF thumbnails, fitting the cover on the LCD, the backdrop pictures and the blurred background of the player's INFO panels |
| **unzip** / **unrar** | Packed subtitles downloaded from subtitle sites |
| **TorrServer** | Torrent playback. Not in any feed, you install it yourself: see [Torrents with TorrServer](https://github.com/oe-mirrors/e2iplayer/wiki/Torrents-with-TorrServer). |

Package names can differ slightly between images. Search the feed for the program name.

**Which of them are installed?** Open the Info screen (**BLUE** → *Info* → page *System*). It lists every program with its version, or "not installed". The same list is on the *Information* page of the web interface.

---

## Manual installation (FTP)

1. Download the repository from GitHub ([python3 branch as .zip](https://github.com/oe-mirrors/e2iplayer/archive/refs/heads/python3.zip)) and unpack it on your PC.
2. Copy the folder **`IPTVPlayer`** to `/usr/lib/enigma2/python/Plugins/Extensions/` on the receiver (replace the old folder if there is one).
3. Install the helper programs from the feed (see above), at least `enigma2-plugin-extensions-e2iplayer-deps`.
4. Restart the Enigma2 GUI.

---

## Uninstall

**From the feed:** *Menu → Plugins* → **RED** (*Remove plugins*) → select **E2iPlayer** → remove, then restart the GUI.

**Manually:** delete the folder `/usr/lib/enigma2/python/Plugins/Extensions/IPTVPlayer` (FTP or `rm -rf` in the console) and restart the GUI.

Your data is not removed automatically. If you want to delete everything:
- the config folder (default `/etc/enigma2/IPTVPlayer/`),
- the cache folder (default `/hdd/IPTVCache/`),
- the lines starting with `config.plugins.iptvplayer.` in `/etc/enigma2/settings` (only edit this file while Enigma2 is stopped),
- your downloads in the downloads folder (default `/hdd/movie/`) if you don't need them any more.

The folders you use are shown in *Settings → Storage configuration*.
