<img src="https://github.com/ybrugnara/gaw-qc/raw/main/src/gaw_qc/assets/images/monthly_plot.jpg" width="1200">

The monthly plot shows the monthly means of the analyzed data in the context of the historical data. Like for any other plot in the dashboard, it is possible to zoom in on a specific sub-period by selecting it with the mouse (double click to zoom out). By hovering over a data point, the time stamp and the value will appear. By clicking on an element of the legend it is possible to toggle the respective time series. The plot can be downloaded by clicking on the camera icon in the top right corner or by using the screenshot function (the latter produces a higher resolution image).

Note that depending on the selected variable and the quality of the data some of the elements shown might not be present.

### 1. Measurements
Monthly means of the uploaded/selected data plus the most recent years (by default the previous 7 years, if available). Months with fewer than 300 valid hourly values are not used.

### 2. CAMS
Data from the 'best' grid point of the Copernicus Atmosphere Monitoring Service global atmospheric composition forecasts, before debiasing. See [here](https://github.com/ybrugnara/gaw-qc/wiki/Debiasing-CAMS-forecasts) for more info.

### 3. CAMS+
Debiased CAMS forecasts after applying a Machine Learning model. See [here](https://github.com/ybrugnara/gaw-qc/wiki/Debiasing-CAMS-forecasts) for more info.

In the example above they are in very good agreement with the measurements, except for one month (June 2023), when extreme transport of CO from North America occurred.

### 4. SARIMA
Purely statistical forecast based on the historical data that are shown. Modifying the number of years with the slider (7) will change the forecast. See [here](https://github.com/ybrugnara/gaw-qc/wiki/SARIMA) for more info.

In the example above the SARIMA forecast is generally too low because of the extreme transport of CO from North America that affected most of 2023.

### 5. Confidence range of SARIMA
Being a statistical model, SARIMA also provides a confidence range. The plotted orange band (or bars if only one month is analyzed) represents the 99% confidence range (i.e. according to the model there is 1% probability that the measurements will fall outside the range). Measurements that fall outside this range have by definition a 1% probability of occurring and are flagged as anomalous (red circles).

### 6. Type of trend
The SARIMA model requires an assumption on the long-term trend that must be provided by the user. By default a linear trend is assumed, which applies in most cases. No trend might be a better choice for CO (as in the example above) and O3, while a quadratic trend might be a better choice for CH4 (depending on the period chosen).

### 7. Number of years to use
This slider regulates the number of years visualized before the analyzed period, as well as the number of years used to fit the SARIMA model. For stations with short historical data, it will have no effect when selecting a too large number.

### 8. Toggle CAMS
This switch activates or deactivates the CAMS-based time series.

### 9. Export to CSV
It is possible to export the data for the analyzed period (including the flags) to a CSV file and save it to disk. The selected type of trend and number of years will also be written to the file. This function is deactivated for stations that do not allow data download without a login.
