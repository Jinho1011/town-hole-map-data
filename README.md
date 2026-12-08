# Town Hole map data

Town Hole(모바일 게임)이 쓰는 서울 지도 가공 데이터입니다. 이 저장소의 데이터베이스(`data/`)는 **Open Database License (ODbL) 1.0**으로 공개하며, Overture 내 Qian Shi et al. 보완 풋프린트는 **CC BY 4.0**을 따릅니다.

- **건물 윤곽·속성**: Overture Maps Foundation (Buildings theme, `2026-11-18.0`) · © OpenStreetMap contributors · Qian Shi et al. (Zenodo 8174931, CC BY 4.0)
- **도로·철도·물·정류장·군사시설 영역**: © OpenStreetMap contributors (https://www.openstreetmap.org/copyright)
- **비대상 분리**: 게임 코드, 셰이더, 게임 아트, 사운드, 게임 앱 안의 구운 메시 파일(제작물, Produced Work — 릴리스 `ci-maps`의 `maps.tar.gz` 포함)은 ODbL 4.5(b)에 따라 이 라이선스의 share-alike 대상이 아닙니다.
- **정부 측량성과 배제**: 이 저장소와 릴리스 자산에는 브이월드(V-World)·국토교통부 GIS건물통합정보·수치지형도·항공영상 등 정부 측량성과 데이터나 속성이 일절 포함되어 있지 않습니다.

데이터를 이용하면 같은 라이선스(ODbL-1.0)로 공유하고 출처를 표시해야 합니다. 자세한 조건과 가공 규칙은 [`LICENSE`](LICENSE), [`NOTICE.md`](NOTICE.md), [`ALGORITHMS.md`](ALGORITHMS.md)를 참고하세요.

- **스냅샷**: Overture `2026-11-18.0` (`sha256: 61408430f8645337`), OSM Geofabrik `south-korea.osm.pbf` `2026-11-24` (`sha256: 5f698b9eecb45ca2`)

## 저장소 구조

```text
town-hole-map-data/
├── README.md
├── LICENSE                  # ODbL 1.0 전문
├── NOTICE.md                # 출처 표기
├── ALGORITHMS.md            # 가공·단순화·5단계 높이 추정·군사필터 규칙 (ODbL 4.6(b))
├── CHANGELOG.md             # 스냅샷 및 구별 데이터 변경 이력
└── data/
    └── <구 slug>/           # 예: mapo (마포구)
        ├── buildings.geojson.gz    # Overture/OSM 윤곽 + 5단계 추정 높이
        ├── roads.geojson.gz        # OSM highway=* 선형
        ├── rail_water.geojson.gz   # OSM railway=*, natural=water / landuse=railway
        ├── points.geojson.gz       # 버스 정류장·횡단보도·신호등
        └── military.geojson.gz     # landuse=military 등 제외 영역
```

### `buildings.geojson.gz` 속성

이름(`name`, `name:*`, `names`)·주소·지번은 포함하지 않으며 게임에 필요한 5개 속성만 유지합니다.

- `height_m`: 건물 높이(m)
- `floors`: 층수(원본 태그가 있을 때만 기록, 없으면 `null`)
- `height_source`: `osm_height` | `osm_levels` | `estimated_neighbor` | `estimated_rule` | `default`
- `footprint_source`: `osm` | `overture_zenodo`
- `use`: `other` | `house` | `apartment` | `shop` | `office` | `public` | `industrial`
