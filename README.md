# Valhalla on Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/valhalla)

Self-hosted [Valhalla](https://valhalla.github.io/valhalla/) routing engine in one
click — routes, time/distance matrices, isochrones and map matching over any
OpenStreetMap region you point it at. An open-source alternative to the Google
Distance Matrix and Routes APIs, the Mapbox Matrix and Directions APIs, and hosted
openrouteservice: you pay Railway for the container's CPU, memory and volume, not
per request, and no API key, quota or matrix-size cap sits between you and the
router.

## When to use it

- **Matrices for route optimisation.** An NxN time/distance matrix for VROOM,
  OR-Tools or your own solver, up to 500 locations per request out of the box.
- **Directions, ETAs and isochrones in your own app**, with no per-request fees.
- **Map matching** raw GPS traces onto the road network.
- **Stock Valhalla did not work on Railway.** A 502 from a healthy container,
  `Exceeded max locations: 20`, or a router other services cannot reach over
  private networking — each is fixed here; see [What you get](#what-you-get).

Not included: geocoding, map tiles and live traffic data. Valhalla routes over the
OpenStreetMap road network; pair it with a geocoder and a tile server if you need
those.

## At a glance

| | |
| --- | --- |
| Deploy | [railway.com/deploy/valhalla](https://railway.com/deploy/valhalla) |
| Image | `ghcr.io/kolebjak/railway-valhalla:latest` (`linux/amd64`, `linux/arm64`) |
| Engine | Valhalla 3.9.3, upstream [HTTP API](https://valhalla.github.io/valhalla/api/) unchanged |
| Endpoints | `/route`, `/sources_to_targets`, `/isochrone`, `/trace_route`, `/trace_attributes`, `/optimized_route`, `/locate`, `/height`, `/status` |
| Default region | Monaco — set `tile_urls` to any `.osm.pbf` extract |
| Matrix limit | 500 locations, 250,000 pairs (upstream: 50, and 20 for `truck`) |
| Required | A volume at `/custom_files` |
| License | MIT |

## What you get

`ghcr.io/valhalla/valhalla-scripted:3.9.3` with an entrypoint that makes it behave
on Railway:

- **Binds `$PORT`.** The stock image hardcodes 8002, which Railway will not route to.
- **Raises the matrix limits.** Stock Valhalla caps matrices at 50 locations, and
  at 20 for `truck` (`Exceeded max locations: 20`). No environment variable exists
  for this upstream, so the generated config is patched on every boot — for every
  matrix-capable costing, not a chosen few. Needed by anything that builds an NxN
  matrix — VROOM, OR-Tools, your own solver.
- **Defaults to one server thread.** A container reads the *host* core count (32+ on
  Railway) and Valhalla spawns a worker per thread. Left at the upstream default,
  the service OOMs under load.
- **Builds the tile extract**, so workers mmap one shared archive instead of each
  holding a private tile cache.
- **Downloads the extract itself**, retried and resumable, instead of upstream's
  single unretried `curl` where one refused connection fails the whole deploy. If
  it still cannot fetch, it probes a control host and says whether the problem is
  the file host or the service's own egress.
- **Answers on whichever port the edge targets.** Railway injects `PORT=8080`
  but creates the public domain against the Dockerfile's exposed 8002. When those
  disagree the edge returns 502 against a healthy container, so the service
  listens on both.
- **Answers on IPv6.** Valhalla's zmq listener cannot bind IPv6 — `tcp://[::]:PORT`
  dies with `No such device`, `tcp://*:PORT` quietly binds IPv4 only — and Railway's
  private network is IPv6-only. The router listens on loopback and a dual-stack
  proxy owns `$PORT`, so public and private-network callers both reach it.

## Setup

Deploying with nothing set gives you a working router over Monaco, so you can see
it answer before committing to a region. Two things to change after that:

1. **`tile_urls`** — one or more `.osm.pbf` URLs, space separated. Grab your region
   from [the osm.fr mirror](https://download.openstreetmap.fr/extracts/):
   `https://download.openstreetmap.fr/extracts/europe/monaco-latest.osm.pbf`. Unset, it falls back to
   Monaco and says so in the deploy log.

   Geofabrik is the better-known source, but Railway cannot reach it — connections
   to `download.geofabrik.de` are refused at TCP level from a deployed service, so
   the default points at osm.fr instead. Its paths do not match Geofabrik's, so
   browse the mirror rather than rewriting a Geofabrik URL by hand.
2. **A volume mounted at `/custom_files`.** Tiles live here. Without a volume every
   deploy rebuilds them from scratch.

### First boot takes a while

Tiles are built before the service accepts traffic. Monaco takes about a minute;
a country takes tens of minutes; a continent takes hours and wants a large volume.
The deployment log is the honest progress bar. Subsequent boots reuse the volume
and start in seconds.

Because of this, **do not set a healthcheck path** on this service — any healthcheck
window is shorter than a real first tile build, and Railway will kill the deploy
mid-build.

### Upgrading the image

Tiles built by the previous image (Valhalla 3.7.0) keep working on 3.9.3: the
service starts on them without a rebuild. Fixes to how tiles are built only show up
in new tiles. To get them, set `force_rebuild=True` for one deploy, then set it back,
or every boot rebuilds. The rebuild reuses the extract already on the volume.

## Configuration

Added by this template:

| Variable | Default | What it does |
| --- | --- | --- |
| `PORT` | `8002` | Set by Railway (8080 there). Listeners bind it *and* 8002. |
| `VALHALLA_MAX_LOCATIONS` | `500` | Max locations per matrix request, every costing. |
| `VALHALLA_MAX_MATRIX_PAIRS` | `250000` | Max source×target pairs. Keep it at `VALHALLA_MAX_LOCATIONS²`, or the smaller limit binds first. |
| `VALHALLA_INTERNAL_PORT` | `8102` | Loopback port Valhalla itself listens on, behind the proxy. |
| `server_threads` | `1` | Worker threads. See below before raising. |

Passed through to the upstream image (see its
[documentation](https://github.com/valhalla/valhalla/tree/master/docker) for the
full list):

| Variable | Default | What it does |
| --- | --- | --- |
| `tile_urls` | Monaco | Space-separated `.osm.pbf` URLs. Falls back to Monaco with a warning. |
| `build_admins` | `True` | Admin areas. Needed for country-crossing logic. |
| `build_time_zones` | `True` | Timezone database. Needed for time-dependent routing. |
| `build_elevation` | `False` | Elevation tiles. Large; only for bike/foot grades. |
| `build_tar` | `True` | Pack tiles into one mmap-able extract. Leave on. |
| `force_rebuild` | `False` | Rebuild tiles even when the volume has them. |
| `serve_tiles` | `True` | Set `False` to build tiles and exit. |

### Raising `server_threads`

Memory scales with threads, but far less steeply while `build_tar=True`, because
workers share one mmap'd extract instead of each caching tiles privately. Raise it
in small steps and watch the memory graph — the safe number depends on your region
size and matrix width, so measure rather than copy a number from anywhere.

## Using it

Valhalla's [HTTP API](https://valhalla.github.io/valhalla/api/), unchanged:

```bash
curl "$VALHALLA_URL/status"

curl "$VALHALLA_URL/route" -H 'Content-Type: application/json' -d '{
  "locations":[{"lat":43.7384,"lon":7.4246},{"lat":43.7325,"lon":7.4189}],
  "costing":"auto"
}'
```

From another Railway service in the same project, use the private network:
`http://${{valhalla.RAILWAY_PRIVATE_DOMAIN}}:${{valhalla.PORT}}`. Private
networking carries no egress cost and keeps the router off the public internet.
It works because of the dual-stack proxy described above; stock Valhalla is not
reachable over Railway's IPv6-only private network.

Need vehicle routing (multi-stop optimisation) on top? See the companion
**VROOM + Valhalla** template.

## Image

`ghcr.io/kolebjak/railway-valhalla` — built for `linux/amd64` and `linux/arm64` on
every change to `Dockerfile` or `entrypoint.sh`, once both have booted with Monaco
and passed `test.sh`. This is what the Railway template deploys. Pull it directly if
you would rather not build:

```bash
docker run -p 8002:8002 -v valhalla-tiles:/custom_files \
  -e tile_urls=https://download.openstreetmap.fr/extracts/europe/monaco-latest.osm.pbf \
  ghcr.io/kolebjak/railway-valhalla:latest
```

## Local development

```bash
docker compose up --build     # builds Monaco, ~1 minute
./test.sh http://localhost:8002
```

`test.sh` checks `/status`, a real route, and a 25-location matrix — the last one
fails on a stock image, so it proves the limit patch is live. Override the host
port with `VALHALLA_HOST_PORT=8102` if 8002 is taken.

## License

MIT
