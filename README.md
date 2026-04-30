# FamilyCable

A locally-hosted, schedule-driven streaming service for Apple TV and browsers — because not everything needs to be on demand.

FamilyCable mimics classic cable TV. You define channels, point it at your media library, and set a weekly programming schedule. Viewers tune in and watch whatever is currently airing. If nothing is scheduled, the channel is dark.

---

## How It Works

```
[ Your Media Files ]
        │
        ▼
[ Jellyfin ]  ── scans & indexes all content
        │
        ▼
[ ErsatzTV ]  ── builds schedule, outputs HLS stream per channel + XMLTV EPG
        │
   ┌────┴────┐
   ▼         ▼
[Apple TV]  [Browser]
```

---

## Requirements

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (Mac/Windows) or Docker Engine (Linux)
- Your media files organized on disk (see layout below)

---

## Getting Started

**1. Clone and configure**

```bash
git clone <this-repo> ~/familycable
cd ~/familycable
```

Edit `docker-compose.yml` and update the media volume path to point at your actual media:

```yaml
- ~/Movies/content:/media:ro # ← update this
```

**2. Start the stack**

```bash
docker compose up -d
```

**3. Open the UIs**

| Service  | URL                   |
| -------- | --------------------- |
| Jellyfin | http://localhost:8096 |
| ErsatzTV | http://localhost:8409 |

**4. Set up Jellyfin**

- Complete the setup wizard at `http://localhost:8096`
- Add libraries pointing to `/media/movies`, `/media/tv`, etc.
- Let it scan and match metadata (10–30 min first run)
- Generate an API key: Dashboard → API Keys → New Key

**5. Connect ErsatzTV to Jellyfin**

- Go to **Media Sources → Add Jellyfin**
- URL: `http://localhost:8096`, paste your API key
- Click **Sync**

**6. Create channels and schedules**

- **Channels → Add Channel** — name it, pick a number, set stream mode to HLS
- **Collections** — group content (e.g. "Saturday Morning Cartoons", "Family Movies")
- **Schedules** — define time slots and attach collections to channels

---

## Watching

**Browser**

Open `player/index.html` in Safari or Chrome, or paste a channel URL directly into VLC:

```
http://localhost:8409/iptv/channel/1.m3u8
```

**Apple TV**

Install **Channels DVR** or **Infuse** on Apple TV, then add:

- M3U playlist: `http://<your-ip>:8409/iptv/channels.m3u`
- EPG guide: `http://<your-ip>:8409/iptv/xmltv.xml`

Replace `<your-ip>` with your server's local IP (`ifconfig | grep "inet "` on Mac).

---

## Media Folder Layout

```
/your/media/
├── movies/
│   └── The_Wizard_of_Oz_1939/
├── tv/
│   └── Little_House_on_the_Prairie/
├── home/
│   └── Christmas_2019.mp4
└── psa/
    └── USDA_nutrition_1985.mp4
```

---

## Project Layout

```
familycable/
├── docker-compose.yml
├── README.md
├── config/
│   ├── jellyfin/        # Jellyfin config (auto-generated)
│   └── ersatztv/        # ErsatzTV config & SQLite database
├── cache/
│   └── jellyfin/
└── player/
    └── index.html       # Browser HLS player
```

---

## Common Tasks

**Add new media**
Drop files into the appropriate `/media` subfolder, then in Jellyfin go to Dashboard → Scan All Libraries.

**Update a schedule**
Open ErsatzTV at `http://localhost:8409` → Schedules. Changes take effect on the next time slot.

**Restart services**

```bash
docker compose restart
```

**View logs**

```bash
docker compose logs -f jellyfin
docker compose logs -f ersatztv
```

**Stop everything**

```bash
docker compose down
```

---

## Resources

- [ErsatzTV Docs](https://ersatztv.org/docs/intro)
- [Jellyfin Docs](https://jellyfin.org/docs/)
- [Channels DVR](https://getchannels.com) — best Apple TV IPTV client
- [Infuse](https://firecore.com/infuse) — alternative Apple TV client
- [HLS.js](https://github.com/video-dev/hls.js) — browser HLS player
- [Tailscale](https://tailscale.com) — watch away from home over VPN
