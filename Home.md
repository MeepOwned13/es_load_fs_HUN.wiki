Welcome to the Hungarian Elecricity Load Forecasting wiki!

# Goal

Forecast the electricity load of **Hungary** for the next couple hours using Deep Learning techniques and time-series data. Datasets like these generally have **autoregressive** features and are usually influenced by external variables such as weather, holiday identifiers and time identifiers. The goal is to test multiple **Neural Networks** and time-series forecasting techniques.

# Data

OMSZ _(Országos Meteorológiai Szolgálat)_ shares current and past weather data in their database: [link to OMSZ data used](https://odp.met.hu/climate/observations_hungary/hourly/) <br>
[More details on the OMSZ dataset](https://github.com/MeepOwned13/es_load_fs_HUN/wiki/OMSZ-dataset)

MAVIR _(Magyar Villamosenergia-ipari Átviteli Rendszerirányító Zrt.)_ shares up-to-date electricity load data in their database: [link to MAVIR data used](https://mavir.hu/web/mavir/rendszerterheles)

Used the above mentioned datasets to make a dataset which uses country-wide averages and has proper fields for time-series prediction: [wiki page of dataset used for EDA](https://github.com/MeepOwned13/es_load_fs_HUN/wiki/Country%E2%80%90wide-dataset)

# Steps

1. Gather data from websites mentioned in the **"Data"** section
2. Perform EDA _(Exploratory Data Analysis)_
3. Choose at least 3 different Neural Network types and compare their performance
4. Test out 2 approaches to forecasting
5. Evaluate and illustrate performance via metrics and graphs
6. Choose final model and approach that provide the best results