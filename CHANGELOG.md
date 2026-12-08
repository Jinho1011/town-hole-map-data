# Changelog

## 2026-12-08 — Initial release (`data/mapo`)

- **Game repo commit**: `Jinho1011/town-hole` @ `559afec` (`Jinho1011/m5.2-game-feel-ui`)
- **Inputs**:
  - Overture Maps Foundation `buildings/building` release `2026-11-18.0` (`sha256: 61408430f8645337`)
  - Geofabrik OSM `south-korea.osm.pbf` snapshot `2026-11-24` (`sha256: 5f698b9eecb45ca2`)
- **District**: `mapo` (`마포구`, 1 district, 5 GeoJSON layers)
  - `buildings.geojson.gz`: **20,397** features (20,398 in boundary, 0 underground, 1 military area excluded, 17,687 OSM tag matches)
    - `footprint_source`: `osm` 17,683 / `overture_zenodo` 2,714
    - `height_source`: `osm_height` 2,056 / `osm_levels` 3,222 / `estimated_neighbor` 7,997 / `estimated_rule` 7,122
    - `use`: `other` 11,664 / `shop` 4,003 / `house` 2,456 / `apartment` 1,772 / `public` 384 / `office` 116 / `industrial` 2
  - `roads.geojson.gz`: **6,725** features
  - `rail_water.geojson.gz`: **274** features (`rail` 245, `water` 22, `rail_area` 7)
  - `points.geojson.gz`: **1,205** features (`highway=bus_stop` 390, `bus_platform` 390, `highway=crossing` 353, `highway=traffic_signals` 72)
  - `military.geojson.gz`: **1** feature (`kind=military`)
- **CI Release (`ci-maps`)**: Published `maps.tar.gz` containing 16 pre-baked Mapo stage zone chunk bundles (Produced Work under ODbL 4.5(b)) with zero government surveying data.
