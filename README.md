# Sierra Leone — OpenStreetMap places and cities

The named places and the cities of **Sierra Leone** (SL), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 18,182 places in 2 part(s) of this repository
- 9,400 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **7 cities**, **69 towns** and 9,324 smaller settlements, 9,400 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Bo | city | 7.9621 | -11.7366 |
| Freetown | city | 8.4790 | -13.2680 |
| Kambia | city | 9.1251 | -12.9193 |
| Kenema | city | 7.8860 | -11.1864 |
| Koidu | city | 8.6423 | -10.9716 |
| Makeni | city | 8.8882 | -12.0442 |
| Waterloo | city | 8.3390 | -13.0696 |
| Baiima | town | 8.1090 | -11.8489 |
| Bambara Town Community | town | 8.4866 | -13.2282 |
| Baoma | town | 8.2748 | -10.6579 |
| Bendu | town | 8.6975 | -11.0144 |
| Bendugu | town | 9.5338 | -10.9568 |
| Binkolo | town | 8.9533 | -11.9779 |
| Blama | town | 7.8742 | -11.3448 |
| Bo Waterside | town | 7.0121 | -11.3745 |
| Bonthe | town | 7.5273 | -12.5020 |
| Bumbuna Town | town | 9.0452 | -11.7450 |
| Bumpe | town | 7.8914 | -11.9045 |
| Daru | town | 7.9915 | -10.8459 |
| Fairo | town | 7.0909 | -11.4046 |
| Falaba | town | 9.8555 | -11.3211 |
| Gbangbatok | town | 7.8064 | -12.3836 |
| Gbentu | town | 9.9416 | -11.6443 |
| Gbondapi | town | 7.3197 | -11.8500 |
| Gerihun | town | 7.9309 | -11.5783 |
| Hastings | town | 8.3873 | -13.1387 |
| Ibo Town | town | 8.4658 | -13.1899 |
| Jaiama Nimiyama | town | 8.5406 | -11.2446 |
| Joru | town | 7.6916 | -11.0550 |
| Kabala | town | 9.5877 | -11.5501 |
| Kailahun | town | 8.2820 | -10.5552 |
| Kamabai | town | 9.1493 | -11.9598 |
| Kamakwie | town | 9.4963 | -12.2413 |
| Koindu | town | 8.4611 | -10.3364 |
| Kukuna | town | 9.3975 | -12.6658 |
| Lakka | town | 8.3981 | -13.2656 |
| Lungi-Town | town | 8.6402 | -13.2266 |
| Lunsar | town | 8.6871 | -12.5437 |
| Madina | town | 9.2882 | -12.6722 |
| Magburaka | town | 8.7228 | -11.9492 |
| Makatic | town | 9.0061 | -12.9466 |
| Matotaka | town | 8.6556 | -11.8566 |
| Mattru Jong | town | 7.6071 | -12.1800 |
| Mile 91 | town | 8.4666 | -12.2144 |
| Mokanji | town | 7.9004 | -12.1922 |
| Moribatown | town | 7.7905 | -12.2980 |
| Moyamba | town | 8.1593 | -12.4314 |
| Musaia | town | 9.7597 | -11.5714 |
| Njala | town | 8.1136 | -12.0740 |
| Panguma | town | 8.1848 | -11.1314 |
| Pendembu | town | 8.0987 | -10.6939 |
| Pepel | town | 8.5867 | -13.0553 |
| Port Loko | town | 8.7647 | -12.7854 |
| Potoru | town | 7.5057 | -11.4786 |
| Pujehun | town | 7.3566 | -11.7213 |
| Rokupr | town | 9.0129 | -12.9488 |
| Sainya | town | 9.8376 | -12.3786 |
| Sami | town | 8.4674 | -13.2284 |
| Samura Town | town | 8.4414 | -13.1774 |
| Segbwema | town | 7.9967 | -10.9496 |
| Serabu | town | 7.7910 | -12.0518 |
| Sinkunia | town | 9.8633 | -11.4289 |
| Sullima | town | 6.9694 | -11.5753 |
| Sumalia Town | town | 8.4678 | -13.2297 |
| Sumbuya | town | 7.6492 | -11.9624 |
| Taiama | town | 8.1998 | -12.0614 |
| Temne Town | town | 8.4077 | -13.1539 |
| Tikonko | town | 7.8810 | -11.7840 |
| Tintafor | town | 8.6284 | -13.2173 |
| Tongo | town | 8.2189 | -11.0604 |
| Torma Bum | town | 7.4159 | -12.0065 |
| Wongo Town | town | 8.4578 | -13.1961 |
| Yeida | town | 8.7164 | -11.2290 |
| Yengema | town | 8.6188 | -11.0445 |
| Yomadu | town | 8.7438 | -11.1046 |
| Zimmi | town | 7.3123 | -11.3103 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
