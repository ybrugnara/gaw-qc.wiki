<img src="https://github.com/ybrugnara/gaw-qc/raw/main/src/gaw_qc/assets/images/hourly_plot.jpg" width="1200">

The hourly plot shows the time series to analyze in its original time resolution. Like for any other plot in the dashboard, it is possible to zoom in on a specific sub-period by selecting it with the mouse (double click to zoom out). By hovering over a flag, the time stamp and the flagged value will appear. By clicking on an element of the legend it is possible to toggle the respective time series. The plot can be downloaded by clicking on the camera icon in the top right corner or by using the screenshot function (the latter produces a higher resolution image).

Note that depending on the selected variable and the quality of the data some of the elements shown might not be present.

### 1. Measurements
The measurements uploaded by the user, or selected in the input form. A filter is applied to the selected measurements so that hourly means based on too few measurements are discarded (when this information is available).

### 2. CAMS
Data from the 'best' grid point of the Copernicus Atmosphere Monitoring Service global atmospheric composition forecasts or greenhouse gases forecasts (for CO2). As shown in the example, these data are often biased but show often (not always!) a good correlation with the measurements. See [here](https://github.com/ybrugnara/gaw-qc/wiki/Debiasing-CAMS-forecasts) for more info. Note that CAMS data are not available for N2O.

### 3. CAMS+
Debiased CAMS forecasts after applying a Machine Learning model. See [here](https://github.com/ybrugnara/gaw-qc/wiki/Debiasing-CAMS-forecasts) for more info.

### 4. Yellow Flags
Data points where the [LOF anomaly score](https://github.com/ybrugnara/gaw-qc/wiki/Outlier-detection) exceeds the threshold that defines anomalous values. This threshold depends on historical data and is initially set at the 99.6th percentile. It can be increased or decreased by 0.3 percentiles through the strictness slider (10).

### 5. Red Flags
Data points where the [LOF anomaly score](https://github.com/ybrugnara/gaw-qc/wiki/Outlier-detection) exceeds the threshold that defines very anomalous values. This threshold is twice the threshold for yellow flags (4).

### 6. Anomalous periods
Yellow-shaded areas represent periods where measurements (1) are significantly different from CAMS+ (3). They are based on a 50-hour running median filter applied to the series of differences. The output of the filter is equivalent to an anomaly score: a threshold is calculated from the historical data and defines when the difference is significantly different from zero (the whole 50-hour window is then flagged). In case of missing values, at least 50% of the data is required within the 50-hour window to calculate the score. Initially the threshold is set at twice the 99th percentile of the historical data and can be increased or decreased by one percentile through the strictness slider (10).

All points in the shaded areas are considered yellow flags. Points with a double yellow flag automatically receive a red flag.

### 7. Pie chart
The pie summarizes the fraction of 'normal' (i.e. not flagged; in green), anomalous (yellow flags), and very anomalous (red flags) data.

### 8. Histogram
Here the distributions of the measurements (1), CAMS (2), and CAMS+ (3) can be compared. Usually CAMS+ have a smaller range than the measurements (that is, it cannot reproduce extremes well). CAMS has almost always a larger bias from the measurements than CAMS+.

### 9. Toggle CAMS
This switch activates or deactivates the CAMS-based time series and all the derived flags.

### 10. Strictness level
This slider changes the thresholds that define whether a value is flagged or not. The least strict level (Level 3) sets the maximum historical values of the LOF anomaly scores as threshold for outliers (in other words, only anomalies that never occurred in the training data set are flagged).

Which level to use depends on the station and on the user's needs. Level 3 might be a reasonable choice if there appears to be too many flags or if one wants to prioritize the largest anomalies; Level 1, on the other hand, should be chosen if a very detailed quality control is desired (in particular if detailed metadata from the station are also available). Obviously the latter comes with a potentially larger number of false alarms.

### 11. Export to CSV
It is possible to export all the data (including the flags) to a CSV file and save it to disk. The selected strictness level will also be written to the file. This function is deactivated for stations that do not allow data download without a login.

### 12. Bin size
This slider changes the size of the bins of the histogram. Variables with a large range (such as CO) can be better analyzed with a larger bin size than variables with a small range (such as CO2). By default the bin size is 1 ppb or 1 ppm. 