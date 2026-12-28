# Data: London air quality and ULEZ

Downloaded 7 and 12 December 2026. Open data.

## Raw data

| File | What it is | Source |
|---|---|---|
| `laqn_sites.csv` | 64 London monitoring sites that measured NO2 from 2017 or earlier through 2025: code, name, borough, site type, latitude/longitude | London Air Quality Network (Imperial College London), https://api.erg.ic.ac.uk/AirQuality/Information/MonitoringSiteSpecies/GroupName=London/Json |
| `laqn_no2_daily_2016_2025.csv` | Daily mean NO2 (µg/m³), 1 Jan 2016 – 31 Dec 2025, 233,792 rows. `R` = ratified, `P` = provisional | https://www.londonair.org.uk/london/asp/downloadsite.asp |
| `raw/` | Same data, one CSV per site, as downloaded | as above |
| `boundaries/ulez_central_2019.geojson` | Central ULEZ boundary (from 8 Apr 2019) | GLA, London Datastore via data.gov.uk: https://www.data.gov.uk/dataset/ultra-low-emissions-zone-20191 |
| `boundaries/ulez_inner_2021.geojson` | Inner London ULEZ boundary (from 25 Oct 2021) | https://www.data.gov.uk/dataset/e15b5e97-63c6-4075-bb52-5e4ba09f4f7f/inner-ultra-low-emissions-zone-expansion-20211 |
| `boundaries/ulez_londonwide_2023.geojson` | London-wide ULEZ boundary (from 29 Aug 2023) - not used in the final notebook | https://www.data.gov.uk/dataset/7bc24b56-e460-43c7-bc01-3b73cfed8c1d/london-wide-ultra-low-emission-zone-20231 |
| `boundaries/london_boroughs_2024.geojson` | 33 London borough boundaries (Dec 2024) | ONS Open Geography Portal, Local Authority Districts December 2024 |

## Clean data (`clean/`, made by the notebook)

| File | What it is |
|---|---|
| `sites_with_zones.csv` | Sites + ULEZ zone (Central / Inner / Outer) and number of good years |
| `no2_daily_clean.csv` | Daily NO2 with year, month, weekday, site name, site type and zone. 14 negative readings set to missing |
| `no2_monthly_site.csv` | Monthly mean per site, only months with at least 75% of days measured |
| `no2_annual_site.csv` | Annual mean per site, only years with at least 75% of days measured |

**Core sites:** 42 sites with a valid annual mean in at least 8 of the 10 years, excluding industrial sites. Use these for trends so changes are not caused by sites joining or dropping out.
