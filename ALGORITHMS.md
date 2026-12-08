# Processing Algorithms (ODbL 4.6(b))

This document describes the deterministic transformation pipeline used to produce the derivative databases in `data/<district>/` from OpenStreetMap and Overture Maps inputs (matching `Jinho1011/town-hole` commit `559afec`).

## 1. Input Sources

- **Buildings**: Overture Maps Foundation `buildings/building` (release `2026-11-18.0`, Seoul bbox `126.70, 37.40, 127.30, 37.75`) enriched by spatial intersection against OpenStreetMap buildings extracted from Geofabrik `south-korea.osm.pbf` (`2026-11-24`).
- **Roads, Rail, Water, Points, Military Areas**: Pure OpenStreetMap layers extracted from `south-korea.osm.pbf` within each district's OSM `boundary=administrative` (`admin_level=6`) polygon.
- No government surveying datasets or aerial imagery tiles are used anywhere in the pipeline.

## 2. Filtering, Privacy, and Exclusion Rules

1. **District Clipping**:
   - Buildings are selected where the Overture geometry centroid lies inside the district boundary polygon.
   - Roads, rail/water features, and military polygons are selected where they intersect the district boundary (`military.geojson.gz` geometries are clipped to the boundary).
   - Points (`highway=bus_stop`, `bus_platform`, `highway=crossing`, `highway=traffic_signals`) are selected inside the district boundary.
2. **OSM Building Enrichment**:
   - Each Overture building is matched against intersecting OSM buildings using overlap ratio `intersection_area / min(area_ovt, area_osm)`. The OSM polygon with the highest ratio `> 0.3` supplies `height`, `building:levels`, `building` type, and `roof:colour` if missing on the Overture record.
3. **Exclusions**:
   - **Underground**: Records with `is_underground == true` are removed.
   - **Military**: Records with OSM `building=military`, Overture `class="military"` / `subtype="military"`, or centroid falling inside any OSM `landuse=military` / `military=*` / `building=military` polygon are removed.
   - **Names & Identifiers**: All OSM `name` / `name:*`, Overture `names`, addresses, and parcel identifiers are stripped and never exported.

## 3. Geometry Simplification (EPSG:5179 -> EPSG:4326)

1. Geometries are projected from WGS84 (`EPSG:4326`) to Korea 2000 / Unified CS (`EPSG:5179`, metres) and repaired with `shapely.make_valid`.
2. Each polygon part is simplified with `shapely.simplify(q, 0.25, preserve_topology=True)` (0.25 m tolerance).
3. Polygon fragments with area `< 2.0 m²` and interior courtyard rings with area `< 4.0 m²` are discarded.
4. Processed geometries are projected back to `EPSG:4326` and coordinates are rounded to 6 decimal places.

## 4. Building Use Classification (`use`)

First non-generic tag among `(overture.class, osm.building, overture.subtype)` (ignoring `""`, `"yes"`, `"building"`, `"roof"`, `"outbuilding"`, `"construction"`) maps deterministically to one of 7 categories:

- `apartment`: `apartments`, `dormitory`, `officetel`
- `house`: `house`, `residential`, `terrace`, `semidetached_house`, `detached`, `bungalow`, `villa`
- `office`: `office`
- `shop`: `commercial`, `retail`, `hotel`, `mall`, `supermarket`, `parking`, `kiosk`, `shop`
- `public`: `school`, `university`, `college`, `kindergarten`, `hospital`, `clinic`, `public`, `civic`, `church`, `temple`, `religious`, `cathedral`, `chapel`, `mosque`, `shrine`, `library`, `museum`, `theatre`, `stadium`, `sports_centre`, `train_station`, `transportation`, `shelter`, `government`, `fire_station`, `police`, `education`, `medical`, `entertainment`
- `industrial`: `industrial`, `warehouse`, `factory`, `greenhouse`, `container`, `agricultural`, `manufacture`, `storage_tank`, `hangar`
- `other`: all remaining/unclassified buildings (including Zenodo ML footprints without OSM tags)

## 5. Five-Tier Deterministic Height Estimation

Buildings in the district are sorted deterministically by `(round(centroid_y_5179, 2), round(centroid_x_5179, 2))` and assigned sequential index `id = 0 .. N-1`. Height `height_m` is resolved in 5 tiers:

1. **Tier 1 (`osm_height`)**: First positive numeric value from Overture `height` or matched OSM `height`, clamped to `[2.5, 250.0]` m.
2. **Tier 2 (`osm_levels`)**: First positive numeric value from Overture `num_floors` or matched OSM `building:levels`, clamped to `[1.0, 80.0]` floors and multiplied by floor height `3.5 m` (for `office`/`public`/`industrial` or tall commercial/warehouse tags) or `3.0 m` (all others), clamped to `[2.5, 250.0]` m.
3. **Tier 3 (`estimated_neighbor`)**: If Tiers 1–2 are absent, search known Tier 1–2 neighbours within `60 m`, then `120 m` (in EPSG:5179). Prefer neighbours with the same `use` if `>= 3` exist, otherwise use all known neighbours if `>= 3` exist. Height is the median neighbour height clamped to `[3.0, 45.0]` m.
4. **Tier 4 (`estimated_rule`)**: If fewer than 3 known neighbours exist within `120 m`, use `use` + `raw_tag` + footprint area `area_m2` + deterministic seed `crc32("<scope>:<id>")` across floor-stepped (3 m) ranges:
   - `apartments`/`dormitory`/`officetel`: `30–51 m` (`200–1200 m²` log interpolation)
   - `office`/`hotel`: `18–42 m` (`150–1500 m²`)
   - `commercial`/`school`/`public`/etc.: `9–21 m` (`100–1200 m²`)
   - `house`/`residential`/`retail`/`industrial`/etc.: `6–12 m` (`50–350 m²`)
   - Unclassified (`other`): `<60 m² -> 6 m`, `60–120 -> 6–9 m`, `120–250 -> 9–15 m`, `250–500 -> 12–21 m`, `500–1000 -> 15–30 m`, `>=1000 -> 18–36 m`.
5. **Tier 5 (`default`)**: Fallback `9.0 m` when geometry area is missing or non-positive.

*(Note: For in-game 3D meshes, roof colours prioritize OSM `roof:colour` / Overture `roof_color` tags and otherwise use a deterministic per-use/style palette seeded by `crc32("<zone_id>:roof:<id>")`.)*
