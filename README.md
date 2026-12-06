# Geodata sources used by Open Dive Directory

## OpenStreetMap

Geodata from [OpenStreetMap](https://openstreetmap.org/copyright) is shared
under the [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/1.0/).

OSM geodata is fetched and refreshed each day using the Overpass API.

- Dive sites
- Dive shops
- Dive clubs
- Hyperbaric facilities

## Natural Earth

<https://www.naturalearthdata.com/>

Natural Earth is a public domain map dataset available at 1:10m, 1:50m, and 1:110 million scales.
Natural Earth is supported by NACIS (North American Cartographic Information Society).

Natural Earth data is not refreshed automatically.

### Resolution

- 1:10m
- 1:50m
- 1:110m

### Resources

| Resource                      | 1:10m     | 1:50m     | 1:110m   |
| ----------------------------- | --------- | --------- | -------- |
| Land polygons                 | 3.12 MB   | 446.47 KB | 68.07 KB |
| Lakes                         | 2.24 MB   | 246.69 KB | 23.07 KB |
| Minor islands                 | 307.44 KB |           |          |
| Reefs                         | 174.12 KB |           |          |
| Shallow bathymetry (0 – 200m) | 1.14 MB   |           |          |

### URLs

Natural Earth provide zip files which contain ESRI shapefile bundles.
All data uses the WGS84 datum.

#### 1:10m

- <https://www.naturalearthdata.com/http//www.naturalearthdata.com/download/10m/physical/ne_10m_land.zip>
- <https://www.naturalearthdata.com/http//www.naturalearthdata.com/download/10m/physical/ne_10m_lakes.zip>
- <https://www.naturalearthdata.com/http//www.naturalearthdata.com/download/10m/physical/ne_10m_minor_islands.zip>
- <https://www.naturalearthdata.com/http//www.naturalearthdata.com/download/10m/physical/ne_10m_reefs.zip>
- <https://www.naturalearthdata.com/http//www.naturalearthdata.com/download/10m/physical/ne_10m_bathymetry_L_0.zip>

#### 1:50m

- <https://www.naturalearthdata.com/http//www.naturalearthdata.com/download/50m/physical/ne_50m_land.zip>
- <https://www.naturalearthdata.com/http//www.naturalearthdata.com/download/50m/physical/ne_50m_lakes.zip>

#### 1:110m

- <https://www.naturalearthdata.com/http//www.naturalearthdata.com/download/110m/physical/ne_110m_land.zip>
- <https://www.naturalearthdata.com/http//www.naturalearthdata.com/download/110m/physical/ne_110m_lakes.zip>

## Formats available

| Format                                        | File extension    |
| --------------------------------------------- | ----------------- |
| GeoJSON Feature Collection                    | `.geojson`        |
| GeoJSON sequence (new-line delimited GeoJSON) | `.geojsonl`       |
| Flat geobuf                                   | `.fgb`            |
| MBTiles                                       | `.mbtiles`        |

## Build automation

GitHub Actions fetches the source data, processes it, and commits the results.

The OpenStreetMap Overpass API is used to query OSM geodata. Node modules
reformat the OSM data into compact GeoJSON.

Natural Earth data is fetched as a zip file and extracted to ESRI shapefile
format. [GDAL](https://gdal.org/) converts the shapefile to compact GeoJSON.

For all sources, GDAL is used to convert compact GeoJSON to the remaining
formats.
