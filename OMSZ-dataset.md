The dataset published by OMSZ _(Országos Meteorológiai Szolgálat)_ has over 50 columns, half of which are marked for future development (marked by 'Q_{columnname}').

# The features

I'll list all features that are mentioned in [the description of the stations (PDF)](https://odp.met.hu/climate/observations_hungary/hourly/historical/Leiras_automata_oras-HABP_1H_hist-hu.pdf) except the ones marked for future development.

All data is hourly
- **Station Number** _[ddddd]_
- **Time** _[YYYYMMDDHHmm]_
- **r:** rainfall amount _[mm]_
- **t:** momentary temperature _[°C]_
- **ta:** average temperature _[°C]_
- **tn:** minimum temperature _[°C]_
- **tx:** maximum temperature _[°C]_
- **v:** momentary horizontal visibility _[m]_
- **p:** momentary instrument level air pressure _[hPa]_
- **u:** relative humidity _[%]_
- **sg:** average gamma dose _[nSv/h]_
- **sr:** global radiation _[J/cm²]_
- **suv:** UV radiation amount _[MED]_
- **fs:** synoptic wind speed _[m/s]_
- **fsd:** synoptic wind direction _[°]_
- **fx:** maximum gust speed _[m/s]_
- **fxd:** maximum gust direction _[°]_
- **fxdat:** maximal gust timestamp _[hh:mm]_
- **we:** momentary weather code _[code]_
- **p0:** momentary sea level air pressure _[hPa]_
- **f:** average wind speed _[m/s]_
- **fd:** wind direction _[°]_
- **et5:** 5cm soil temperature _[°C]_
- **et10:** 10cm soil temperature _[°C]_
- **et20:** 20cm soil temperature _[°C]_
- **et50:** 50cm soil temperature _[°C]_
- **et100:** 100cm soil temperature _[°C]_
- **tsn:** near-surface temperature minimum _[°C]_
- **tviz:** average water temperature _[°C]_

About **we**: I will not be using this feature since only a few stations have it and it's not possible to aggregate it to bigger areas. More info on it is available in the above mentioned PDF file in Hungarian.

