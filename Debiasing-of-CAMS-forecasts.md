## What are the CAMS forecasts?
CAMS is the Copernicus Atmosphere Monitoring Service, part of the Copernicus Programme of the European Union. Within GAW-QC, the term 'CAMS' is a shortcut for the CAMS [global atmospheric composition forecasts](https://ads.atmosphere.copernicus.eu/datasets/cams-global-atmospheric-composition-forecasts?tab=overview), a global gridded near-realtime product with spatial resolution of approximately 40 km and temporal resolution of 1 to 3 hours (depending on the parameter).

As the name suggests, the product is originally released as a forecast for atmospheric pollutants, including more than 50 chemical species and 7 different types of aerosol, as well as meteorological variables. GAW-QC uses the archive of the short-term forecasts (up to 9 hours) to verify the quality of the analyzed measurements against a physics-based model.

The CAMS forecasts are based on the Integrated Forecasting System (IFS) of the European Centre for Medium-Range Weather Forecast (ECMWF), a state-of-the-art global numerical weather prediction system. They assimilate numerous satellite-based observations, which allow high forecast accuracy even in remote areas of the planet.

For CO2 we use a slightly different CAMS product, the [global greenhouse gas forecasts](https://ads.atmosphere.copernicus.eu/datasets/cams-global-greenhouse-gas-forecasts?tab=overview) or ghg forecasts, simply because CO2 is not provided in the global atmospheric composition forecasts. The ghg forecasts have a better spatial resolution (ca. 10 km) but only provide one analysis per day, meaning that we use forecasts with a horizon of up to 21 hours. Moreover, the ghg forecasts have been introduced in March 2024, therefore the training dataset that they offer is smaller.

## Debiasing
The CAMS forecasts provide 3-dimensional values of CH4, CO, and O3 that could, in principle, be used directly by GAW-QC to validate the measurements. However, the forecasts are representative for grid cells covering a large area (ca. 40 x 40 km^2) and cannot be compared directly to point measurements made at a station, which are influenced by local conditions. Moreover, the forecasts are also usually affected by a systematic bias.

Therefore, we need to 'translate' the grid point values to station values. This translation is referred here as debiasing and is performed by a Machine Learning (ML) model ([ExtraTrees regressor](https://en.wikipedia.org/wiki/Random_forest#ExtraTrees)) trained on historical data of both CAMS forecast and station measurements.

The same applies to the ghg forecasts for CO2. However, in that case we only use surface (not 3-D) values and the training dataset is smaller, because the data have been available only since March 2024. A smaller training dataset generally implies a poorer debiasing performance (note that we require a minimum of one year of training data, therefore the debiased CO2 forecasts will only be available starting from March 2025).

The following parameters are extracted from the CAMS forecasts from the year 2020 onward to train the ML model:

| Variable | Level    | Time resolution                                                                                                                                               |
|--------------|----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| CH4 / CO / O3         | 3D     | 3-hourly   |
| CO2 (ghg forecasts) | surface | 3-hourly |
| CH4 / CO / O3    | total column     | hourly     |
| Black carbon (550nm o.d.)    | total column     | hourly     |  
| PM10    | total column     | hourly     |
| Water vapour    | total column     | hourly     |
| Wind (u + v components)    | 10 m | hourly     |
| Temperature   | 2 m | hourly |
| Pressure | mean sea level | hourly |

In addition, we also use the day of the year, the time of the day, and a progressive time stamp as predictors. Three-dimensional values (on 8 pressure levels from 1000 to 600 hPa, or at the surface for CO2) are interpolated linearly to hourly resolution. The 'best' grid point for a particular station is chosen among the geographically closest ones based on correlation.

This procedure almost always improves the accuracy of the forecast for a specific station (exceptions are when the original forecast is already very good because local influences are negligible, for example at high altitude stations). However, the performance can vary greatly from station to station and from variable to variable.

When measurements only exist in the form of monthly means, the model used to debias the CAMS forecasts is a simple linear regression with only one predictor (CH4, CO, O3, or CO2).