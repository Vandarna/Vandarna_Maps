# Vandarna offline maps

Offline basemap packs for Bulgaria, compiled by Vandarna for the Vandarna app.

- **What these are:** raster MBTiles (256 px PNG, zoom 6-15) rendered by us. They are not official OsmAnd or Organic Maps files and do not work as such.
- **Map data:** © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Extract: [Geofabrik, Bulgaria](https://download.geofabrik.de/europe/bulgaria.html).
- **Distribution:** the packs are published here as GitHub Release assets so the Vandarna app can download them. If you reuse them, keep the OpenStreetMap attribution above.

## Contents

The default branch holds only this file, `manifest.json` and `versions.json`. The `.mbtiles` files are never committed; they are assets of the GitHub Releases.

| File | Region | Bounding box (W, S, E, N) |
|---|---|---|
| `west.mbtiles` | Western Bulgaria | 22.30, 41.20, 25.35, 44.25 |
| `east.mbtiles` | Eastern Bulgaria | 25.25, 41.20, 28.70, 44.25 |

- `manifest.json`: bounding boxes, zoom range, format, release tag, download paths.
- `versions.json`: current version, size, SHA-256 and asset name per region.
