# iDrive 7 Speed Limit

An offline speed limit app for BMW iDrive 7 head units (MGU), installed through the [MGU Store](https://github.com/robertnisipeanu/mgu-store). It runs on the app runtime from [cauliflowermossgrape/idrive7-apps](https://github.com/cauliflowermossgrape/idrive7-apps).

| App | Version | Internet | Reads from the car |
| :--- | :---: | :---: | :--- |
| [Speed Limit](#speed-limit) | 1.1.0 | Optional (OTA maps) | Position, speed and power state (read-only) |

## Install

1. In the car, open **MGU Store > Sources > Add source**, enter `hexlay/idrive7-speed-limit`, and select the **Releases** channel.
2. Make sure **cluster-render** is installed (ships with Maps on cluster from `robertnisipeanu/idrive-apps`) for the HUD and cluster signs. Speed Limit does not need `idrive7-renderd` or `mgu-inputgate`.
3. Install **Speed Limit**.
   - **App updates** come strictly from the **Releases** channel (`catalog` + versioned `speed_limit@<version>` releases), never from commits pushed to `main`.
   - **Monthly map updates & country switches** download directly inside the app under **Map > Country and map updates** (via `mgu-uplink`) without updating the app itself.

On older firmware (such as MainApp 6.5.5), MGU Store automatically strips any vehicle signal the head unit does not expose and links the unit's own donor `oap-sdk` on install, so the app installs cleanly without building on the car.

## Speed Limit

![Speed Limit split-pane iDrive 7 UI](docs/screenshots/speed_limit.png)

> [!NOTE]
> **Georgia built in, any country over the air.** The app ships with Georgia ready offline and can download other
> countries/regions and monthly OpenStreetMap updates directly in the car (via `mgu-uplink`) without updating the app.
> Tested in the car (G15, HU_MGU_01 030_016_002) and it works.

> [!CAUTION]
> ### The limits come from OpenStreetMap and some are wrong or out of date. Always follow the signs on the road.

Speed Limit displays the current road's speed limit on the head-up display (HUD) and on the cluster's phone map using
compact offline OpenStreetMap packs. Driving is 100% offline, no BMW map is used, and nothing is written to any vehicle
ECU — the app only reads position, speed and vehicle power state. Internet (through MGU Store's `mgu-uplink`) is used
only when you open **Country and map updates** to check for updates or switch countries.

### Features

- **Native BMW iDrive 7 split-pane UI** matching Maps on cluster (`LT_State_Regular_ContentHidden` + `ContentPreview`):
  in-place value lists (`Show on`, `Red sign over the limit`, `When there's no limit`, `Speed cameras`, `Correct its
  limit`), section dividers, live size sliders and position controls for both displays, glowing vector preview
  illustrations, and contextual hints explaining why a disabled control is greyed out.
- **Country switching & monthly OTA map updates (no app update needed):** open **Map > Country and map updates** while
  online to update your active country or switch to another country/region published from
  [`maps/countries.json`](maps/countries.json). Downloads stream through gzip straight to disk with SHA-256 and size
  verification, replace the previous country pack to stay inside the head unit's disk quota, keep your custom road
  corrections (`data/corrections.json`) untouched, and automatically apply the new country's legal defaults.
- **Speed cameras:** a fixed speed camera ahead on your road within 400 m attaches a distance pill to the sign (counting
  down as you approach and turning red when over the limit).
- **Country-aware defaults for untagged roads:** roads without an OSM `maxspeed` tag show your active country's legal
  default with a grey ring (for example Georgia: 60 urban / 90 rural / 110 motorway / 20 living street; Germany:
  50 / 100 / unlimited / 7).
- **In-car road corrections & phone-scannable OSM QR export:** while on a road with a wrong limit, set its real limit
  under **This road > Correct its limit**. Overrides survive app updates, monthly map updates, and country switches,
  and clear themselves once OpenStreetMap has the same limit. Open **This road > Export corrections (QR)** to scan a
  phone-friendly QR code:
  - **All corrections (GitHub / OSM):** opens a pre-filled GitHub issue on your phone with every saved road in compact
    `SLFIX1` format (automatically paginated for effortless scanning).
  - **Single road (OSM editor):** highlight any road in the list to scan a direct `https://osm.org/edit?way=<id>` QR
    code with the exact OSM tag (`maxspeed=...`) shown underneath.
- **Debug drive log:** records road and limit transitions with coordinates and heading; **Drive log > Show the log as QR
  codes** puts the compressed log on screen for bug reports without SSH.
- **Zero parked power draw:** when parked, locked or turned off, Speed Limit drops all position/speed subscriptions,
  closes the map pack, returns the HUD and cluster layers to BMW, and schedules zero timers. Wakes twice a second while
  driving (once every 2 s while stopped at a light).
- **Requires `cluster-render`** (comes with Maps on cluster from `robertnisipeanu/idrive-apps`) for HUD and cluster
  rendering.

### Screenshots

| Show on (in-place value list) | Red sign over the limit |
| :---: | :---: |
| ![Show on value list](docs/screenshots/speed_limit_show_on.png) | ![Red sign over the limit](docs/screenshots/speed_limit_overspeed.png) |
| **Speed cameras** | **When there's no limit** |
| ![Speed cameras](docs/screenshots/speed_limit_cameras.png) | ![When there's no limit](docs/screenshots/speed_limit_nolimit.png) |
| **This road** (corrected to 50 km/h) | **Export corrections (phone-scannable OSM QR)** |
| ![This road section](docs/screenshots/speed_limit_road.png) | ![Export corrections QR](docs/screenshots/speed_limit_export.png) |
| **Country and map updates (OTA)** | **Drive log as QR codes** |
| ![Country and map updates](docs/screenshots/speed_limit_maps.png) | ![Drive log QR](docs/screenshots/speed_limit_qr.png) |
| **Cluster sign settings** | **HUD sign settings** |
| ![Cluster settings](docs/screenshots/speed_limit_cluster_settings.png) | ![HUD settings](docs/screenshots/speed_limit_hud_settings.png) |
| **Show on: Cluster** (HUD greyed + contextual hint) | **Sign states & camera pills** |
| ![Cluster only with disabled hint](docs/screenshots/speed_limit_cluster_only.png) | ![Speed limit signs](docs/screenshots/speed_limit_signs.png) |
| **Head-up display** | **Cluster, over the phone map** |
| ![Speed Limit on the HUD](docs/screenshots/speed_limit_hud.jpg) | ![Speed Limit on the cluster](docs/screenshots/speed_limit_cluster.jpg) |

App screens are captured from the iDrive 7 emulator (`1920x720`); the HUD and instrument cluster images are illustrative
renders of how the `cluster-render` overlays appear in the car. Map data © OpenStreetMap contributors,
[ODbL](https://opendatacommons.org/licenses/odbl/1-0/) (built-in `apps/speed_limit/georgia.pack` from Geofabrik's
Georgia extract).

## Exporting corrections to OpenStreetMap

1. In the car, open **This road > Export corrections (QR)**.
2. Scan **All corrections (GitHub / OSM)** with your phone camera to open a pre-filled GitHub issue listing all saved
   roads, or scroll to a specific road and scan its direct `osm.org/edit?way=<id>` QR code.
3. On a PC, turn any `SLFIX1` block, GitHub issue URL, `data/corrections.json`, or QR log photos into an OpenStreetMap
   checklist with iD editor links and **1-click JOSM Remote Control** links (`http://127.0.0.1:8111/load_object?...`):

   ```sh
   python3 kit/tools/qrlog_decode.py --osm "<GitHub URL or SLFIX1 file or corrections.json or photos/>"
   ```

   (`URLs`, `SLFIX1` text, and `corrections.json` need Python's standard library only; decoding photos needs
   `pip install zxing-cpp pillow`.)

Once your edits are uploaded to OpenStreetMap, the next monthly map rebuild automatically brings them to every car and
clears matching local overrides.

## Add your country or region (Pull Request)

We maintain Georgia by default, and anyone can add another country or region with a small Pull Request:

1. **Find your Geofabrik extract** on [download.geofabrik.de](https://download.geofabrik.de/) and note its path after
   `https://download.geofabrik.de/` (for example `europe/armenia/armenia-latest.osm.pbf` or
   `europe/germany/bayern-latest.osm.pbf`).
   > **Size limit (55 MiB uncompressed per pack):** BMW iDrive 7 enforces a per-app disk quota (`maxDiskUsage`, 80 MiB
   > here). Small and medium countries (e.g. Georgia ~15 MiB, Armenia, Baltics, Switzerland, Austria, Greece,
   > Netherlands) fit as a single country. Large countries (Germany, France, Italy, Poland, UK, USA) exceed 55 MiB as
   > one file — add Geofabrik **sub-regions** instead (e.g. `germany-bayern`, `germany-baden-wuerttemberg`).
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

3. **Validate and test locally** (optional — CI validates `maps/countries.json` on every PR):

   ```sh
   python3 kit/tools/build_maps.py --validate
   python3 kit/tools/build_maps.py --only germany-bayern --out dist/maps
   ```

4. **Open a Pull Request.** Once merged to `main`, the **Speed Limit maps** GitHub Actions workflow automatically
   builds your country/region, publishes it to the rolling
   [`maps`](https://github.com/hexlay/idrive7-speed-limit/releases/tag/maps) release, and rebuilds it on the 2nd of
   every month. Drivers can immediately pick it in the car under **Map > Country and map updates** and receive monthly
   updates without reinstalling or updating the app.

## Development & Releasing

- **Build locally:** `python3 kit/tools/build.py speed_limit` builds `dist/speed_limit@<version>.mgu` and `.tgz` (pass
  `--no-sdk` to build a public SDK-free MGU Store package; the car links its own donor `oap-sdk` on install).
- **Run in the browser emulator:** `node kit/tools/emu.js speed_limit` (renders the `1920x720` ID7 split-pane UI and
  live preview illustrations in your browser).
- **Release to MGU Store:** run **Actions > Release > Run workflow** (choose `bump`: `none` / `patch` / `minor` /
  `major`, optional `dry_run`), or push a version tag (`speed_limit@<x.y.z>` or `v<x.y.z>`). The workflow runs all tests
  on Node 8.16.2, builds an SDK-free `speed_limit@<version>.tgz`, publishes the versioned release, and updates the
  rolling `catalog` release (`catalog.json` + `speed_limit.png`). Pushes to `main` never trigger app updates in the
  Store.
- **Monthly OTA map builds:** [`.github/workflows/speed_limit_map.yml`](.github/workflows/speed_limit_map.yml) runs on
  the 2nd of each month, whenever `maps/countries.json` changes on `main`, or manually via **Actions > Speed Limit
  maps > Run workflow**. Locally: `python3 kit/tools/build_maps.py --out dist/maps` (or `--only georgia`).
- **Tests:** `kit/tools/test_*.js` and `kit/tools/test_*.py` run in CI on Node **8.9.4**, **8.16.2** (the exact head
  unit Node versions), and Node **22**.

For the underlying platform (signals, renderer, controller input, SSH deployment) see
[idrive7-apps](https://github.com/cauliflowermossgrape/idrive7-apps).

## Credits and license

Built on [cauliflowermossgrape/idrive7-apps](https://github.com/cauliflowermossgrape/idrive7-apps) (MIT): the runtime
and vehicle signals. The [MGU Store](https://github.com/robertnisipeanu/mgu-store) and the split-pane iDrive 7 UI design
pattern are by Robert Nisipeanu ([idrive-apps](https://github.com/robertnisipeanu/idrive-apps)).

Released under GPL-3.0-or-later ([`LICENSE`](LICENSE)). The MIT notice of idrive7-apps is kept in
[`LICENSE.MIT`](LICENSE.MIT) and ships with every app package. `kit/renderd` keeps its own licence files.

Not affiliated with or endorsed by BMW AG.
