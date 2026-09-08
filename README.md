# Sri Lanka Administrative Divisions / ශ්‍රී ලංකාව

Open dataset of Sri Lanka's administrative hierarchy — 9 provinces, 25 districts, 339 Divisional Secretariat Divisions (DSDs), and 14,043 Grama Niladhari Divisions (GNDs). This repository provides structured, bilingual (Sinhala + English) reference data with geographic coordinates and postal codes at every level. Designed for developers, researchers, government agencies, and AI agents.

Licensed under CC-BY-4.0. Browse the hierarchy through GitHub's folder navigation, download aggregate files in JSON/CSV/NDJSON, or integrate directly via raw URLs.

## Overview

| Item | Details |
|------|---------|
| Province | 9 |
| District | 25 |
| Divisional Secretariat | 339 |
| GN Division | 14,043 |
| Coordinates | ✅ Included (all levels) |
| Postal Codes | ✅ Included (gn division level) |
| Formats | JSON, NDJSON, CSV |
| License | CC-BY-4.0 |
| Last Updated | 2026-09-08 |
| Website | [openadmindata.org/lk](https://openadmindata.org/lk/) |
| API | [openadmindata.org/api/lk](https://openadmindata.org/api/lk/) |
| Flag | [PNG](https://onlygames.me/flags-png/lk/) · [CDN](https://www.freeflags.org/cdn/) · [CSS](https://www.freeflags.org/css/) · [Collections](https://www.freeflags.org/collections/) |
| National Anthem | [🎵 Listen & Download Sri Lanka National Anthem MP3](https://onlygames.me/national-anthems/lk/) |
| Statistics | [GDP](https://nationdata.org/gdp/country/lka) · [Population](https://nationdata.org/population/country/lka) — via [NationData.org](https://nationdata.org) |

## Browse by Province

| # | Province | Districts | Divisional Secretariats | GN Divisions | Link |
|---|----|----|----|----|------|
| 1 | මධ්‍යම පළාත (Central) | 3 | 41 | 2,223 | [Browse](divisions/central-lk2/) |
| 2 | නැගෙනහිර පළාත (Eastern) | 3 | 44 | 1,101 | [Browse](divisions/eastern-lk5/) |
| 3 | උතුරු මැද පළාත (North Central) | 2 | 29 | 989 | [Browse](divisions/north-central-lk7/) |
| 4 | වයඹ පළාත (North Western) | 2 | 46 | 2,158 | [Browse](divisions/north-western-lk6/) |
| 5 | උතුරු පළාත (Northern) | 5 | 34 | 921 | [Browse](divisions/northern-lk4/) |
| 6 | සබරගමුව පළාත (Sabaragamuwa) | 2 | 29 | 1,148 | [Browse](divisions/sabaragamuwa-lk9/) |
| 7 | දකුණු පළාත (Southern) | 3 | 50 | 2,121 | [Browse](divisions/southern-lk3/) |
| 8 | ඌව පළාත (Uva) | 2 | 26 | 886 | [Browse](divisions/uva-lk8/) |
| 9 | බස්නාහිර පළාත (Western) | 3 | 40 | 2,496 | [Browse](divisions/western-lk1/) |

## Data Files

| File | Format | Description |
|------|--------|-------------|
| [all-province.json](data/all-province.json) | JSON | All 9 province records |
| [all-district.json](data/all-district.json) | JSON | All 25 district records |
| [all-dsd.json](data/all-dsd.json) | JSON | All 339 divisional secretariat records |
| [gnd-by-province/](data/gnd-by-province/) | JSON | 14,043 gn divisions split by province |
| [all-flat.json](data/all-flat.json) | JSON | Levels 1-3 flat array |
| [all-flat.ndjson](data/all-flat.ndjson) | NDJSON | Streaming format |
| [all-flat.csv](data/all-flat.csv) | CSV | Spreadsheet format |
| [hierarchy.json](data/hierarchy.json) | JSON | Nested tree |
| [schema.json](data/schema.json) | JSON Schema | Data schema |

## Quick Start

### Python

```python
import json

with open("data/all-province.json", "r", encoding="utf-8") as f:
    data = json.load(f)

for r in data:
    print(f"{r['name']['local']} ({r['name']['en']}) — {r['children_count']['district']} districts")
```

### JavaScript

```javascript
import { readFileSync } from "fs";

const data = JSON.parse(readFileSync("data/all-province.json", "utf-8"));
console.log(`Total: ${data.length} provinces`);
```

## Schema

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `level` | integer | 1=province, 2=district, 3=divisional secretariat, 4=gn division |
| `level_name` | object | Level label (local + English) |
| `name.local` | string | Name in local script |
| `name.en` | string | English name |
| `name.slug` | string | URL-safe slug |
| `parent` | object/null | Parent division reference |
| `ancestors` | array | Full ancestor chain |
| `children_count` | object | Count of children per level |
| `zip_codes` | array | Postal codes (where available) |
| `geo.lat` | string | Latitude (WGS84) |
| `geo.lon` | string | Longitude (WGS84) |

Full schema: [data/schema.json](data/schema.json)

## Hierarchy Browse

```
divisions/{province-slug}/
divisions/{province-slug}/{district-slug}/
divisions/{province-slug}/{district-slug}/{dsd-slug}/
```

GN Divisions are listed inline in each divisional secretariat's README.

## AI Integration

- [llms.txt](docs/llms.txt) — Quick reference for AI agents
- [llms-full.txt](docs/llms-full.txt) — Summary with per-province links
- [Per-province data](docs/llms-full/) — Full data by province

## Citation

```
Sri Lanka Administrative Divisions Dataset (CC-BY-4.0)
URL: https://github.com/open-admin-data/sri-lanka-administrative-divisions
```

See [CITATION.cff](CITATION.cff) for machine-readable citation.

## License

- **Data**: [CC-BY-4.0](LICENSE)

## Related

- [Open Admin Data](https://openadmindata.org) — Browse, search and explore administrative divisions for every country
- [open-admin-data](https://github.com/open-admin-data) — GitHub organization with all country repos
- [ListBase](https://www.listbase.org) — Structured reference data for every country
- [FreeFlags.org](https://www.freeflags.org) — Free flag images for every country
- [Flag CDN](https://www.freeflags.org/cdn/) — Hotlink flag images directly
- [Flag CSS](https://www.freeflags.org/css/) — CSS flag sprites for web projects
- [Flag Collections](https://www.freeflags.org/collections/) — Curated flag image packs
