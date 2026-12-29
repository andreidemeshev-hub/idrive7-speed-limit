# iDrive 7 Speed Limit

An offline speed limit app for BMW iDrive 7 head units (MGU), installed through the [MGU Store](https://github.com/robertnisipeanu/mgu-store). It runs on the app runtime from [cauliflowermossgrape/idrive7-apps](https://github.com/cauliflowermossgrape/idrive7-apps).

| App | Version | Internet | Reads from the car |
| :--- | :---: | :---: | :--- |
| [Speed Limit](#speed-limit) | 1.0.13 | No | Position, speed and power state (read-only) |

## Install

1. In the car, open **MGU Store > Sources > Add source** and enter `hexlay/idrive7-speed-limit`.
2. Make sure **cluster-render** is installed (comes with Maps on cluster from `robertnisipeanu/idrive-apps`) for the HUD and cluster signs. Speed Limit does not need `idrive7-renderd` or `mgu-inputgate`.
3. Install Speed Limit. New versions (including monthly map updates) show up in the store.

On older firmware (such as MainApp 6.5.5) the store leaves out any vehicle signal the head unit doesn't know, so the app still installs. The app's log lists what was left out.

## Speed Limit

![Speed Limit](docs/screenshots/speed_limit.png)

> [!NOTE]
> **Georgia only.** The app ships with an offline OpenStreetMap map of Georgia and Georgia's default limits.
> Tested in the car (G15, HU_MGU_01 030_016_002) and it works.

> [!CAUTION]
> ### The limits come from OpenStreetMap and some are wrong or out of date. Always follow the signs on the road.

The speed limit of the road you're on, on the head-up display and on the cluster's phone map, worked out offline.
No internet, no BMW map, and nothing is sent to the car: it only reads the car's position, speed and power state.

- **Page** laid out like Maps on cluster's: Show on (Cluster, HUD, both, Off), red sign over the limit (+5 to +20
  km/h), what to show when there's no limit (nothing or ---), speed cameras, and size and position for each sign.
- **Speed cameras:** a camera ahead on your road within 400 m adds a pill with the distance to the sign.
- **Roads without a limit** show Georgia's legal default with a grey ring: 60 in a settlement, 90 outside, 110 on
  motorways (not their ramps), 20 in living streets.
- **Correct a wrong limit in the car:** on the road, pick its real limit under **This road > Correct its limit**. It
  covers that OpenStreetMap road (both directions, unless the map gives them different limits) and nothing past it,
  is kept by app updates and new maps, and goes by itself once OpenStreetMap has the same limit. **Undo** and
  **Clear all** are there too.
- **Report a problem without SSH:** the drive log (on by default) notes each road and limit change with its place.
  **Show the log as QR codes** puts it on screen, with your corrections: photograph the codes and attach them to a
  [Speed Limit issue](https://github.com/hexlay/idrive7-speed-limit/issues/new?template=speed_limit.yml).
- **A fresh map every month:** OpenStreetMap is read again on the 2nd of each month; when a road, limit or camera
  changed, a new version comes to the MGU Store. Corrections sent in are fixed in OpenStreetMap by a person (never
  from the car), reach every car with the next map, and the car's own correction then goes by itself.
- **Starts with the car and draws no power parked:** stopped, locked or Off, it drops its subscriptions, closes the
  map and gives the displays back. About 1 MB of memory; wakes twice a second while driving, never while parked.
- Needs **cluster-render** (comes with Maps on cluster from `robertnisipeanu/idrive-apps`) for the HUD and cluster.

| Show on | Red sign over the limit |
| :---: | :---: |
| ![Speed Limit show on](docs/screenshots/speed_limit_show_on.png) | ![Speed Limit over the limit setting](docs/screenshots/speed_limit_overspeed.png) |
| **HUD settings** | **Show on: Cluster** (the HUD settings greyed) |
| ![Speed Limit HUD settings](docs/screenshots/speed_limit_hud_settings.png) | ![Speed Limit cluster only](docs/screenshots/speed_limit_cluster_only.png) |
| **Cluster settings** | |
| ![Speed Limit cluster settings](docs/screenshots/speed_limit_cluster_settings.png) | |
| **Speed cameras** | |
| ![Speed Limit speed cameras](docs/screenshots/speed_limit_cameras.png) | |
| **When there's no limit** | **The signs** |
| ![Speed Limit when there's no limit](docs/screenshots/speed_limit_nolimit.png) | ![Speed Limit signs](docs/screenshots/speed_limit_signs.png) |
| **This road** (corrected to 50 km/h) | **The log as QR codes** |
| ![Speed Limit this road](docs/screenshots/speed_limit_road.png) | ![Speed Limit QR log](docs/screenshots/speed_limit_qr.png) |
| **Head-up display** (black is see-through) | **Cluster, over the phone map** |
| ![Speed Limit on the HUD](docs/screenshots/speed_limit_hud.png) | ![Speed Limit on the cluster](docs/screenshots/speed_limit_cluster.png) |

Screenshots are from the emulator; the HUD and cluster pictures are the layers the app sends, not photos. Map data © OpenStreetMap
contributors, [ODbL](https://opendatacommons.org/licenses/odbl/1-0/) (`apps/speed_limit/georgia.pack`, from
Geofabrik's Georgia extract).

## Development

- `python3 kit/tools/build.py speed_limit` builds `dist/speed_limit@<version>.mgu`. It needs `oap-sdk`, extracted from your own head unit with `kit/tools/extract_sdk.js`.
- `node kit/tools/emu.js speed_limit` runs the app in the browser emulator.
- The tests are in `kit/tools/test_*.js` and `kit/tools/test_*.py` and run in CI on Node 8.9.4 and 8.16.2, the versions on the head units.
- Map rebuild: `python3 kit/tools/pack_sli.py georgia-latest.osm.pbf -o apps/speed_limit/georgia.pack` (a
  Geofabrik extract, `https://download.geofabrik.de/europe/georgia/georgia-latest.osm.pbf`; about a minute).
  `node kit/tools/test_speed_limit.js` replays drives through Tbilisi on it; after a build,
  `node kit/tools/test_speed_limit_power.js` checks its wake-ups from start-up to parked. Wrong limits are fixed in
  OpenStreetMap and come in with the next map, never by editing the pack.
- The monthly map: `.github/workflows/speed_limit_map.yml` (also **Actions > Speed Limit map > Run workflow**)
  builds it again, compares it (`kit/tools/sli_diff.py old.pack new.pack`), tests it and pushes a new version
  (`kit/tools/bump_version.py speed_limit`) only when a road, limit or camera changed.
- QR log decoder: `pip install zxing-cpp pillow`, then `python3 kit/tools/qrlog_decode.py photos/` prints the
  log from the photos (the format of idrive7-apps' QR log). With `--osm` it prints the drivers' corrections as roads
  to check and fix in OpenStreetMap, with links to each road and the editor and the tag to set; it also takes a
  decoded log or the car's `corrections.json`.

For the platform itself (signals, renderer, controller input, deploying over SSH) see [idrive7-apps](https://github.com/cauliflowermossgrape/idrive7-apps).

## Credits and license

Built on [cauliflowermossgrape/idrive7-apps](https://github.com/cauliflowermossgrape/idrive7-apps) (MIT): the runtime and vehicle signals. The [MGU Store](https://github.com/robertnisipeanu/mgu-store) is by Robert Nisipeanu.

Released under GPL-3.0-or-later ([`LICENSE`](LICENSE)). The MIT notice of idrive7-apps is kept in [`LICENSE.MIT`](LICENSE.MIT) and ships with every app package. `kit/renderd` keeps its own licence files.

Not affiliated with or endorsed by BMW AG.
