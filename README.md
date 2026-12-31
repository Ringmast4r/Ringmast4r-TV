![Ringmast4r TV](docs/visuals/hero.webp)

<div align="center">

`Web` [`Docker`](https://www.docker.com/) [`ErsatzTV`](https://ersatztv.org/) `IPTV` - Run your own 24/7 cable TV station from your media library: themed channels, a Prevue-style guide, and a CRT-green web player. Built on ErsatzTV.

![Docker](https://img.shields.io/badge/Docker-7F1D7B?style=for-the-badge&labelColor=101722) ![ErsatzTV](https://img.shields.io/badge/ErsatzTV-7F1D7B?style=for-the-badge&labelColor=101722) ![IPTV](https://img.shields.io/badge/IPTV-7F1D7B?style=for-the-badge&labelColor=101722) ![HLS](https://img.shields.io/badge/HLS-7F1D7B?style=for-the-badge&labelColor=101722)

[![Stars](https://img.shields.io/github/stars/Ringmast4r/Ringmast4r-TV?style=flat-square&color=7F1D7B)](https://github.com/Ringmast4r/Ringmast4r-TV/stargazers)
[![Forks](https://img.shields.io/github/forks/Ringmast4r/Ringmast4r-TV?style=flat-square&color=7F1D7B)](https://github.com/Ringmast4r/Ringmast4r-TV/network/members)
[![Repo Size](https://img.shields.io/github/repo-size/Ringmast4r/Ringmast4r-TV?style=flat-square&color=7F1D7B)](https://github.com/Ringmast4r/Ringmast4r-TV)
[![Last Commit](https://img.shields.io/github/last-commit/Ringmast4r/Ringmast4r-TV?style=flat-square&color=7F1D7B)](https://github.com/Ringmast4r/Ringmast4r-TV/commits/main)

</div>

---

# RINGMAST4R // TV

## `> what_is_this`

Turn your own media library into a 24/7 cable TV station: themed channels that run
around the clock, a Prevue-style scrolling guide on channel 1, and a CRT-green web
player you can open on anything with a browser. You join every show mid-program,
like real cable. There is no on-demand, no pause, no library browsing. It is TV.

![Ringmast4r TV](player/og-image.png)

Built on [ErsatzTV](https://ersatztv.org/) (the fake-live-TV engine), [hls.js]
(browser playback), nginx, and Docker. This repo is the full recipe: the player,
the proxy config that makes browser playback actually work, channel-building
SQL, a tag taxonomy, a commercials downloader, and every gotcha that cost us a
weekend so it does not cost you one.

## `> screens`

The channel guide scrolls through the current and next programs. This recording uses an offline sample schedule in the web player.

![Ringmast4r TV · interface](docs/visuals/walkthrough.webp)

<p align="center"><img width="32%" alt="Channels" src="docs/visuals/tile-1.webp"> <img width="32%" alt="Program guide" src="docs/visuals/tile-2.webp"> <img width="32%" alt="Web player" src="docs/visuals/tile-3.webp"></p>

<a id="what-you-get"></a>
## `> what_you_get`

- 24/7 channels built from folders or tag queries (Movies, Horror, Cartoons,
  Sci-Fi, Westerns, Commercials, whatever your library supports).
- Channel 1 is a client-side TV guide: NOW/NEXT per channel, live clock,
  auto-scroll, built from the engine's XMLTV feed, zero transcode cost.
- A watch page with channel flipping (arrows, number keys with a digit buffer so
  99 works), mobile drawer, tap-to-unmute, an on-screen status overlay that says
  WHY a channel is dark, and console logging for every tune.
- Schedules are pinned to the wall clock and cost nothing until someone tunes
  in; video only transcodes while somebody is watching.
- Optional: a retro commercials channel fed from archive.org (script included).
- Optional: the same channels on a real tube TV, from a Raspberry Pi 3B with an
  IR remote and a Prevue-style guide. See [crt/](crt/README.md).

<a id="quickstart"></a>
## `> quickstart`

1. Install Docker (with the NVIDIA container toolkit if you have a GPU).
2. Clone this repo and edit `docker-compose.yml`: point the media volume at your
   library (read-only, and point at subfolders, never a drive root).
3. Edit `player/default.conf`: put your LAN IP (and public hostname if you have
   one) into the `sub_filter` list. This step is what makes HLS work in a
   browser; the comments in the file explain the trap.
4. `docker compose up -d`
5. Open the engine UI at `http://<host>:8409`, add your media as a library,
   let it scan, then build channels (UI, or SQL recipes in
   [docs/CHANNELS.md](docs/CHANNELS.md)).
6. Watch at `http://<host>:8410`.

Full walkthrough with channel SQL, schedules and troubleshooting:
[docs/SETUP.md](docs/SETUP.md).

<a id="the-one-rule"></a>
## `> the_one_rule`

**Never scan the library and stream at the same time if your media sits on a
slow filesystem** (ntfs-3g FUSE, some network mounts). Both are heavy I/O; on a
single-threaded FUSE driver they starve each other and can take the whole host
down. Scan with the player off, then stream. War story and recovery steps in
[docs/GOTCHAS.md](docs/GOTCHAS.md).

<a id="hardware-reality-check"></a>
## `> hardware_reality_check`

| Setup | Experience |
|-------|-----------|
| Any x86 box, CPU only | Works. Cap the transcode profile at 480p veryfast and exclude 4K sources; software x264 cannot do 4K live. 480p is period-correct for the CRT aesthetic anyway. |
| NVIDIA GPU (NVENC) | 720p/1080p live transcode is effortless. Use the `-nvidia` image. The card has the speed for many channels, but GeForce drivers cap simultaneous encodes at about 8 for the whole machine: see [GOTCHAS 10](docs/GOTCHAS.md) to lift it. |
| Media on ext4/xfs/zfs | No special care needed. |
| Media on ntfs-3g / FUSE | Read the one rule above. Seriously. |

Match the transcode resolution to your sources: if most of your library is SD,
a 1080p profile just upscales noise and wastes bandwidth.

<a id="repo-layout"></a>
## `> repo_layout`

| Path | What |
|------|------|
| `docker-compose.yml` | Engine + player, one command up |
| `player/index.html` | The watch page (single file, no build step) |
| `player/default.conf` | nginx: static page + `/iptv/` proxy + the URL rewrite that makes HLS work on LAN and tunnel |
| `docs/SETUP.md` | Full build walkthrough |
| `docs/CHANNELS.md` | Channel recipes: folder collections and tag-driven SmartCollections, raw SQL included |
| `docs/GOTCHAS.md` | Every trap we hit, with fixes |
| `docs/TAG-TAXONOMY.md` | A locked tag vocabulary (TMDB-aligned) so channels stay queryable |
| `docs/COMMERCIALS.md` | The retro commercials channel |
| `scripts/dl_commercials.py` | archive.org commercials/bumpers downloader with .nfo sidecars |
| `scripts/setup-windows-shares.ps1` | Optional: feed channels from a Windows PC over SMB |
| `scripts/find_unfinished_copies.py` | Finds interrupted copies (good header, blank body) that kill a channel while they air |
| `scripts/test_all_channels.sh` | Tunes every channel one at a time inside the engine container and saves a frame from each |
| `crt/` | Optional: play the channels on a real CRT from a Raspberry Pi (FieldStation42 setup, patch, channel configs, 480p relay, guide digest) |

<a id="going-public-optional"></a>
## `> going_public_optional`

The player works great LAN-only. If you expose it (for example through a
Cloudflare Tunnel to the player port), remember there is no auth built in:
anyone with the URL can watch. Gate it with your tunnel provider's access
rules, and only serve content you have the rights to distribute.

<a id="credits"></a>
## `> credits`

[ErsatzTV](https://github.com/ErsatzTV/ErsatzTV) does the heavy lifting.
[hls.js](https://github.com/video-dev/hls.js) plays it.
[The Internet Archive](https://archive.org) supplies the retro commercials.
Aesthetic: every cable box and Prevue Guide channel of the 1990s.

MIT licensed. Build your own station.

---

## `> architecture`

Channel schedules live in ErsatzTV. The web player reads the channel lineup and XMLTV program times through nginx. The guide and video share the same channel numbers.

## `> tech_stack --full`

Docker Compose starts the services. ErsatzTV manages the schedule, nginx routes requests, and HTML, CSS and JavaScript display the station. The browser uses hls.js for HTTP Live Streaming.

## `> related_projects`

[Television](https://github.com/Ringmast4r/Television) · [ErsatzTV](https://ersatztv.org/)

![Ringmast4r TV](docs/visuals/foot.webp)
