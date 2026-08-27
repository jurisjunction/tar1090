# Flight Tracker Architecture

## Purpose

This Raspberry Pi receives live ADS-B aircraft data from an RTL-SDR dongle and makes it available privately to Dad over Tailscale. The custom page previously built under `/home/raspberry/flightmap` was a first pass; this fork of `wiedehopf/tar1090` is now the intended map foundation.

## Current physical and OS setup

- Headless Raspberry Pi on the home network.
- Wi-Fi is connected to `Three Peas_EXT`.
- RTL-SDR dongle is used as the radio receiver.
- Tailscale is installed and the Pi is registered as `fr24-pi`.

## Data flow

```text
RTL-SDR dongle
    |
    v
dump1090-mutability  (decoder)
    |-- writes JSON state to /run/dump1090-mutability/
    |-- serves HTTP on 127.0.0.1:8080
    `-- serves Beast output on 127.0.0.1:30005
              |
              v
fr24feed  (FlightRadar24 feeder)
    |
    `-- local status page on 127.0.0.1:8754

tar1090 (this fork, installed and running)
    `-- reads /run/dump1090-mutability/aircraft.json
```

## Existing services and ports

| Service | Port | Purpose |
| --- | ---: | --- |
| `dump1090-mutability` | `8080` | Decoder HTTP interface |
| `dump1090-mutability` | `30005` | Beast output consumed by FR24 |
| `fr24feed` | `8754` | FR24 feeder status page |
| `flightmap` | `8090` | First-pass custom map server |
| `fr24proxy` | `8091` | Proxy that adds a map link to the FR24 page |
| `tar1090` | systemd service | Compresses decoder JSON for the map |
| `lighttpd` | `80`, `8504` | Serves tar1090 at `/tar1090/` and on its own port |
| Tailscale HTTPS | `443` | Private access for Dad |

## Existing custom app

The first-pass app lives at `/home/raspberry/flightmap` and is intentionally kept as a fallback while this tar1090 fork is brought up.

Its main pieces are:

- `app.py`: serves `/map`, reads decoder JSON, enriches aircraft metadata, records track history into SQLite, proxies MapTiler tiles and RainViewer weather.
- `fr24_proxy.py`: serves `/` by proxying FR24 on `127.0.0.1:8754` and injecting a link to `/map/`.
- `static/index.html`: Leaflet frontend.
- Systemd units `flightmap.service` and `fr24proxy.service`.
- udev/hotplug files to restart the decoder when the RTL-SDR dongle appears.
- `docs/plans/sid-star-live-matching.md`: saved plan for on-click SID/STAR identification using Navigraph and an LLM tie-break.

The custom app is not the source of truth for future development and is not currently version controlled.

## Version-control plan

- Upstream: `https://github.com/wiedehopf/tar1090.git`
- Origin/fork: `git@github.com:jurisjunction/tar1090.git`
- Local working copy: `/home/raspberry/projects/tar1090`
- Working branch: `pi-custom`

## tar1090 integration notes

- Keep the existing `dump1090-mutability` decoder and FR24 feeder unchanged.
- Point tar1090 at the decoder with `/run/dump1090-mutability tar1090` in `/etc/default/tar1090_instances`.
- Install/test the fork from the local checkout with `sudo ./install.sh test`.
- tar1090 is available locally at `/tar1090/` and on `http://127.0.0.1:8504/`.
- Tailscale serves `https://fr24-pi.tail411754.ts.net/tar1090/` by proxying the path to `http://127.0.0.1:8504/`.
- The current FR24 root and custom `/map/` remain available as fallbacks.

## Secrets and sensitive files

- `/etc/flightmap.env` contains the MapTiler key and is owned by root.
- `/etc/fr24feed.ini` contains the FR24 feeder key.
- Never commit secrets, `.env` contents, or runtime database files to the repository.
