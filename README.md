# Switzerland — OpenStreetMap places and cities

The named places and the cities of **Switzerland** (CH), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 202,210 places in 17 part(s) of this repository
- 75,984 cities, towns, villages and hamlets in 6 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **10 cities**, **166 towns** and 75,808 smaller settlements, 75,984 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Basel | city | 47.5581 | 7.5878 |
| Bern | city | 46.9485 | 7.4522 |
| Biel/Bienne | city | 47.1402 | 7.2439 |
| Genève | city | 46.2018 | 6.1466 |
| Lausanne | city | 46.5218 | 6.6327 |
| Lugano | city | 46.0038 | 8.9512 |
| Luzern | city | 47.0521 | 8.3058 |
| St. Gallen | city | 47.4256 | 9.3762 |
| Winterthur | city | 47.4992 | 8.7292 |
| Zürich | city | 47.3745 | 8.5410 |
| Aarau | town | 47.3927 | 8.0444 |
| Adliswil | town | 47.3118 | 8.5249 |
| Aesch BL | town | 47.4682 | 7.5980 |
| Affoltern am Albis | town | 47.2782 | 8.4521 |
| Aigle | town | 46.3179 | 6.9689 |
| Allschwil | town | 47.5511 | 7.5366 |
| Altdorf UR | town | 46.8821 | 8.6414 |
| Altstätten SG | town | 47.3782 | 9.5414 |
| Amriswil | town | 47.5500 | 9.2981 |
| Appenzell | town | 47.3299 | 9.4099 |
| Arbon | town | 47.5149 | 9.4304 |
| Arth | town | 47.0645 | 8.5239 |
| Baar | town | 47.1952 | 8.5254 |
| Baden | town | 47.4737 | 8.3087 |
| Bassersdorf | town | 47.4436 | 8.6299 |
| Bellinzona | town | 46.1921 | 9.0206 |
| Belp | town | 46.8898 | 7.4984 |
| Bernex | town | 46.1747 | 6.0722 |
| Binningen | town | 47.5366 | 7.5701 |
| Birsfelden | town | 47.5542 | 7.6305 |
| Bremgarten AG | town | 47.3515 | 8.3424 |
| Brig | town | 46.3163 | 7.9879 |
| Brugg | town | 47.4825 | 8.2086 |
| Buchs SG | town | 47.1628 | 9.4764 |
| Bulle | town | 46.6191 | 7.0581 |
| Burgdorf | town | 47.0571 | 7.6238 |
| Bussigny | town | 46.5513 | 6.5537 |
| Bülach | town | 47.5172 | 8.5407 |
| Carouge | town | 46.1847 | 6.1397 |
| Cham | town | 47.1824 | 8.4611 |
| Chiasso | town | 45.8355 | 9.0290 |
| Chur | town | 46.8548 | 9.5265 |
| Chêne-Bougeries | town | 46.1964 | 6.1854 |
| Crissier | town | 46.5539 | 6.5773 |
| Davos | town | 46.7962 | 9.8237 |
| Delémont | town | 47.3616 | 7.3544 |
| Dietikon | town | 47.4051 | 8.4031 |
| Dübendorf | town | 47.3970 | 8.6186 |
| Ebikon | town | 47.0812 | 8.3385 |
| Ecublens VD | town | 46.5258 | 6.5621 |
| Effretikon | town | 47.4283 | 8.6870 |
| Einsiedeln | town | 47.1286 | 8.7500 |
| Emmen | town | 47.0752 | 8.2840 |
| Frauenfeld | town | 47.5562 | 8.8963 |
| Fribourg | town | 46.8056 | 7.1613 |
| Gland | town | 46.4239 | 6.2655 |
| Glarus | town | 47.0422 | 9.0674 |
| Glattbrugg | town | 47.4326 | 8.5648 |
| Goldau | town | 47.0512 | 8.5508 |
| Gossau SG | town | 47.4156 | 9.2494 |

The other 116 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
