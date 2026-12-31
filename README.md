<p align="center"><img src="assets/banner.svg" width="100%" alt="Buildings: 38,201 API endpoints for AI agents. agentpopulation.com."></p>

# Buildings API endpoints

**38,201 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 6,038 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Buildings_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 38,201.

Selection rule: rows whose title contains one of these words: `building, buildings, footprint, footprints, gebaeude`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Buildings_API_Endpoints_AgentPopulation_part01.csv.gz` | 38,201 |
| `data/Buildings_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Buildings_API_Services_AgentPopulation.csv` | 6,038 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| maps.pasda.psu.edu | maps.pasda.psu.edu | 871 |
| ArcGIS organization xH8UmTNerx1qYfXM | services5.arcgis.com | 506 |
| services.pasda.psu.edu | services.pasda.psu.edu | 435 |
| data.ssb.no | data.ssb.no | 375 |
| ArcGIS organization utVR6GjejYAZciWt | services1.arcgis.com | 347 |
| Geospatial Lab (ArcGIS Online) | services4.arcgis.com | 279 |
| api.scb.se | api.scb.se | 271 |
| mapservices.weather.noaa.gov | mapservices.weather.noaa.gov | 267 |
| maps.icgc.cat | maps.icgc.cat | 260 |
| maps2.dcgis.dc.gov | maps2.dcgis.dc.gov | 207 |

## Examples

- [Locally Listed Buildings](https://maps.epsom-ewell.gov.uk/getOWS.ashx?MapSource=EEBC/inspire&service=WFS&version=1.1.0&request=GetFeature&Typename=LocallyListedBuildings) · maps.epsom-ewell.gov.uk · 2026-12-16
- [AKATTO1 ISU Buildings Run1](https://services1.arcgis.com/utVR6GjejYAZciWt/arcgis/rest/services/AKATTO1_ISU_Buildings_Run1/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization utVR6GjejYAZciWt · 2026-12-17
- [Buildings](https://services.arcgis.com/xOD9qWN2fUcwxnUM/arcgis/rest/services/WPRD_Asset_Collector_Base/FeatureServer/3/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Willamalane Park and Recreation District (ArcGIS Online) · 2026-12-19
- [Buildings](https://services1.arcgis.com/WNjnNBUGE2GvnLVk/arcgis/rest/services/Water_Utilities_FALL26__Aerial_Photo_WFL1/FeatureServer/7/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Archdale Planning (ArcGIS Online) · 2026-12-20
- [Raster/AerialPhotography1970s / Footprint](https://mapspublic.aucklandcouncil.govt.nz/arcgis/rest/services/Raster/AerialPhotography1970s/MapServer/38/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · mapspublic.aucklandcouncil.govt.nz · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 36,908, geojson 523, xml 428, csv 342.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
