<p align="center"><img src="assets/banner.svg" width="100%" alt="Nicaragua: 139 API endpoints for AI agents. agentpopulation.com."></p>

# Nicaragua API endpoints

**139 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 5 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Nicaragua_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 139 rows; the `part` files hold all 139.

Selection rule: rows where `country` is `NI` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-17 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Nicaragua_API_Endpoints_AgentPopulation_part01.csv.gz` | 139 |
| `data/Nicaragua_API_Endpoints_AgentPopulation_Sample.csv` | 139 |
| `data/Nicaragua_API_Services_AgentPopulation.csv` | 5 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| UNIVERSIDAD NACIONAL AGRARIA (ArcGIS Online) | services6.arcgis.com | 98 |
| Departamento de Cuencas Hidrograficas/SANAA (ArcGIS Online) | services.arcgis.com | 18 |
| Geotecnologias Nicaragua (ArcGIS Online) | services3.arcgis.com | 17 |
| MARENA (ArcGIS Online) | services3.arcgis.com | 5 |
| Observatorio de Recursos naturales ACCH (ArcGIS Online) | services3.arcgis.com | 1 |

## Examples

- [MO CS shape](https://services6.arcgis.com/N6ACd7VxjnIsHptG/arcgis/rest/services/MO_CS_shape/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · UNIVERSIDAD NACIONAL AGRARIA (ArcGIS Online) · 2026-12-17
- [Zona del Triángulo Minero](https://services6.arcgis.com/N6ACd7VxjnIsHptG/arcgis/rest/services/Zona_del_Tri%C3%A1ngulo_Minero/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · UNIVERSIDAD NACIONAL AGRARIA (ArcGIS Online) · 2026-12-17
- [Áreas protegidas del Norte y Centro de Nicaragua](https://services6.arcgis.com/N6ACd7VxjnIsHptG/arcgis/rest/services/%C3%81reas_protegidas_del_Norte_y_Centro_de_Nicaragua/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · UNIVERSIDAD NACIONAL AGRARIA (ArcGIS Online) · 2026-12-17
- [Límites municipales](https://services6.arcgis.com/N6ACd7VxjnIsHptG/arcgis/rest/services/L%C3%ADmites_municipales/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · UNIVERSIDAD NACIONAL AGRARIA (ArcGIS Online) · 2026-12-17
- [Construcciones](https://services3.arcgis.com/J3moWJZeQO2Mo0vc/arcgis/rest/services/Cartograf%C3%ADa_Nicaragua/FeatureServer/7/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Geotecnologias Nicaragua (ArcGIS Online) · 2026-12-19

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 138, geojson 1.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
