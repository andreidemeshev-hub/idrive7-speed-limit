# iDrive 7 Speed Limit

An offline speed limit app for BMW iDrive 7 head units (MGU), installed through the [MGU Store](https://github.com/robertnisipeanu/mgu-store). It runs on the app runtime from [cauliflowermossgrape/idrive7-apps](https://github.com/cauliflowermossgrape/idrive7-apps).

| App | Version | Internet | Reads from the car |
| :--- | :---: | :---: | :--- |
| [Speed Limit](#speed-limit) | 1.0.13 | Optional (OTA maps) | Position, speed and power state (read-only) |

## Install

1. In the car, open **MGU Store > Sources > Add source**, enter `hexlay/idrive7-speed-limit`, and pick the **Releases** channel.
2. Make sure **cluster-render** is installed (comes with Maps on cluster from `robertnisipeanu/idrive-apps`) for the HUD and cluster signs. Speed Limit does not need `idrive7-renderd` or `mgu-inputgate`.
3. Install Speed Limit. App updates arrive only when a new version is published to the **Releases** channel (`catalog` + `speed_limit@<version>`), never from commits pushed to `main`. Monthly map updates download directly inside the app under **Map > Country and map updates** without needing an app update.

On older firmware (such as MainApp 6.5.5) MGU Store automatically strips any vehicle signal the head unit doesn't know and links the unit's own donor `oap-sdk` on install, so the app installs cleanly without building on the car.

## Speed Limit

![Speed Limit](docs/screenshots/speed_limit.png)

> [!NOTE]
> **Georgia built in, any country over the air.** The app ships with Georgia ready offline, and can download other
> countries/regions and monthly OpenStreetMap updates directly in the car (via `mgu-uplink`) without updating the app.
> Tested in the car (G15, HU_MGU_01 030_016_002) and it works.

> [!CAUTION]
> ### The limits come from OpenStreetMap and some are wrong or out of date. Always follow the signs on the road.

The speed limit of the road you're on, on the head-up display and on the cluster's phone map, worked out offline from
OpenStreetMap packs. Driving is 100% offline, no BMW map is used, and nothing is sent to the car: it only reads the
car's position, speed and power state. Internet (through MGU Store's `mgu-uplink`) is used only when you check for
monthly map updates or switch countries.

- **iDrive 7 split-pane page** laid out like Maps on cluster: in-place value lists (`Show on`, `Red sign over the
  limit`, `When there's no limit`, `Speed cameras`), size sliders and position buttons for each sign, with live preview
  illustrations and explanations beside every setting.
- **Country switching & monthly OTA map updates (no app update needed):** open **Map > Country and map updates** while
  online to update your active country or switch to another country/region published from `maps/countries.json`.
  Switching countries deletes the old country map to stay inside the head unit's disk quota while keeping your custom
  road corrections (`data/corrections.json`) intact and applying the new country's legal default limits automatically.
- **Speed cameras:** a camera ahead on your road within 400 m adds a pill with the distance to the sign.
- **Roads without a limit** show your active country's legal default with a grey ring (e.g. Georgia: 60 in a
  settlement, 90 outside, 110 on motorways, 20 in living streets; Germany: 50 / 100 / unlimited / 7).
- **Correct a wrong limit in the car & export via phone-scannable QR:** on the road, pick its real limit under
  **This road > Correct its limit**. It covers that OpenStreetMap way, survives app updates, map updates and country
  switches, and removes itself once OpenStreetMap has the same limit. Open **This road > Export corrections (QR)** to
  scan a phone-friendly QR code: either **All corrections** (opens a pre-filled GitHub issue with all roads) or any
  individual road (opens `osm.org/edit?way=<id>` directly on your phone).
- **Debug drive log:** the drive log (on by default) notes each road and limit change with its place. **Drive log >
  Show the log as QR codes** puts the full compressed log on screen for bug reports.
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

## Add your country or region (Pull Request)

We maintain Georgia by default, and any user can add another country or region by opening a small Pull Request:

1. **Find your Geofabrik extract** on [download.geofabrik.de](https://download.geofabrik.de/) and note its path after
   `https://download.geofabrik.de/` (for example `europe/armenia/armenia-latest.osm.pbf` or
   `europe/germany/bayern-latest.osm.pbf`).
   > **Size limit (~55 MiB per pack):** BMW iDrive 7 gives each app a fixed disk quota (`maxDiskUsage`, 80 MiB here).
   > Small and medium countries (e.g. Georgia ~15 MiB, Armenia, Baltics, Switzerland, Austria, Greece, Netherlands) fit
   > as a single country. Large countries (Germany, France, Italy, Poland, UK, USA) exceed 55 MiB as one file — add
   > Geofabrik **sub-regions** instead (e.g. `germany-bayern`, `germany-baden-wuerttemberg`).
2. **Add an entry to [`maps/countries.json`](maps/countries.json)** with a unique lowercase slug `id`, display `name`,
   `geofabrik` path, and your country's legal default limits in km/h (`0` means no default limit, e.g. German motorways):

   ```json
   {
     "id": "germany-bayern",
     "name": "Germany - Bavaria",
     "geofabrik": "europe/germany/bayern-latest.osm.pbf",
     "defaults": {
       "living": 7,
       "urban": 50,
       "rural": 100,
       "motorway": 0
     }
   }
   ```

3. **Validate and test locally** (optional, CI also checks `maps/countries.json` on every PR):

   ```sh
   python3 kit/tools/build_maps.py --validate
   python3 kit/tools/build_maps.py --only germany-bayern --out dist/maps
   ```

4. **Open a Pull Request.** Once merged to `main`, the **Speed Limit maps** GitHub Actions workflow automatically
   builds your country/region, publishes it to the rolling [`maps`](https://github.com/hexlay/idrive7-speed-limit/releases/tag/maps)
   release, and rebuilds it on the 2nd of every month. Drivers can immediately pick it in the car under
   **Map > Country and map updates** and receive monthly updates without reinstalling or updating the app.

## Development

- `python3 kit/tools/build.py speed_limit` builds `dist/speed_limit@<version>.mgu` and `.tgz` (pass `--no-sdk` to build a public MGU Store release package without `oap-sdk`; the car links its own donor SDK on install).
- Releasing a new app version to MGU Store: run **Actions > Release > Run workflow** (or push tag `speed_limit@<x.y.z>` / `v<x.y.z>`). It builds the SDK-free `.tgz`, attaches it to the versioned release, and updates the rolling `catalog` release (`catalog.json` + `speed_limit.png`). Pushes to `main` never trigger app updates in the Store.
- `node kit/tools/emu.js speed_limit` runs the app in the browser emulator.
- The tests are in `kit/tools/test_*.js` and `kit/tools/test_*.py` and run in CI on Node 8.9.4 and 8.16.2, the versions on the head units.
- Map rebuild: `python3 kit/tools/build_maps.py --out dist/maps` builds every country in `maps/countries.json` (or
  `--only georgia`) into `<id>.pack` + `<id>.pack.gz` + `maps.json`. Individual packs can also be built with
  `python3 kit/tools/pack_sli.py <extract.osm.pbf> -o <out.pack> --id <slug> --region "<Name>" --defaults 20,60,90,110`.
- The monthly map workflow: `.github/workflows/speed_limit_map.yml` (runs on the 2nd of each month, whenever
  `maps/countries.json` changes on `main`, or manually via **Actions > Speed Limit maps > Run workflow**) builds all
  configured countries, updates the rolling `maps` GitHub Release for in-car OTA updates, and keeps the committed
  Georgia fallback pack in sync.
- OSM corrections / QR decoder: `python3 kit/tools/qrlog_decode.py --osm <URL | SLFIX1 | corrections.json | photos/>`
  prints a Markdown checklist with OpenStreetMap iD editor links and 1-click JOSM Remote Control links
  (`http://127.0.0.1:8111/load_object?...`) to review and upload road speed limits to OpenStreetMap. (Decoding photos
  needs `pip install zxing-cpp pillow`; URLs, `SLFIX1` text and `corrections.json` use Python's standard library only.)

For the platform itself (signals, renderer, controller input, deploying over SSH) see [idrive7-apps](https://github.com/cauliflowermossgrape/idrive7-apps).

## Credits and license

Built on [cauliflowermossgrape/idrive7-apps](https://github.com/cauliflowermossgrape/idrive7-apps) (MIT): the runtime and vehicle signals. The [MGU Store](https://github.com/robertnisipeanu/mgu-store) is by Robert Nisipeanu.

Released under GPL-3.0-or-later ([`LICENSE`](LICENSE)). The MIT notice of idrive7-apps is kept in [`LICENSE.MIT`](LICENSE.MIT) and ships with every app package. `kit/renderd` keeps its own licence files.

Not affiliated with or endorsed by BMW AG.
