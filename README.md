# Vandarna offline maps

Offline basemap of Bulgaria, compiled by Vandarna for the Vandarna app.

- **What this is:** one raster MBTiles file (256 px PNG, zoom 6-15) rendered by us. It is not an official OsmAnd or Organic Maps file and does not work as one.
- **Map data:** (c) [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Extract: [Geofabrik, Bulgaria](https://download.geofabrik.de/europe/bulgaria.html).
- **Coverage:** clipped to Bulgaria's OpenStreetMap admin boundary (relation [186382](https://www.openstreetmap.org/relation/186382)), cut along the coastline so the territorial sea is excluded. Border tiles are transparent outside the country.
- **Distribution:** the pack is published here as a GitHub Release asset so the Vandarna app can download it. If you reuse it, keep the OpenStreetMap attribution above.

## Contents

The default branch holds only this file, `manifest.json` and `versions.json`. MBTiles files are never committed; they are Release assets.

- `manifest.json`: bounding box, zoom range, format, release tag, download URL, and the coverage polygon (GeoJSON) the app draws.
- `versions.json`: current version, size, SHA-256 and asset name.

## Releases

- **2.0.0**: one pack for the whole country (`bulgaria.mbtiles`), clipped to the border.
- **1.0.0**: two rectangular packs (`west.mbtiles`, `east.mbtiles`). Superseded.
