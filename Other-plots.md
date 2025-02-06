<img src="https://github.com/ybrugnara/gaw-qc/raw/main/src/gaw_qc/assets/images/cycles_plot.jpg" width="1200">

The third panel of the GAW-QC dashboard provides three plots where the diurnal, seasonal, and variability cycles of the analyzed data are compared with other years and with a multi-year average. Like for any other plot in the dashboard, it is possible to zoom in on a specific sub-period by selecting it with the mouse (double click to zoom out). By hovering over a plot, all data for the respective column (time of the day or month) will appear. All three plots can be downloaded by clicking on the camera icon in the top right corner or by using the screenshot function (the latter produces a higher resolution image).


### 1. Diurnal cycle
The first plot shows the data aggregated by the time of the day. All curves are based on the same season: in the example above, the period January to March is analyzed and all curves are based on data measured in that period of the year.

The exact number of hourly values used to calculate the averages can be seen by hovering over the data. This is important because a common reason for anomalies in this plot is that a too low number of values are available.

The curves are often shifted because of the long-term trend. Therefore, the relevant feature is the shape of the curves, which should remain consistent over the years. In the example above, the maximum shown at 11:00 UTC in the analyzed data might require further investigation.

### 2. Seasonal cycle
The second plot shows monthly means for different years, and the averages over all years. In the example above, the analyzed data only cover January to March, hence only three points are shown.

Also in this plot the curves are usually shifted because of the underlying trend and the relevant feature to pay attention to is the shape of the curves. The example shows a typical seasonal cycle for CO2 in the Northern Hemisphere, with a maximum in spring and a minimum in late summer.

### 3. Variability cycle
The third plot gives a measure of how variable (or noisy) measurements are in different periods of the year. This variability is represented by the standard deviation of hourly means within a given month. In the example above, the analyzed data only cover January to March, hence only three points are shown.

Several factors can contribute to the data variability: the frequency of pollution events, the diurnal cycle, the day-to-day variability, as well as the seasonal cycle (i.e., a strong increase or decrease within the same month will increase variability as defined here).

A large difference in variability with respect to other years, especially if occurring over several months, might indicate a problem with the instrumentation (e.g., a change of sensitivity), although other explanations are possible.

### 4. Number of years to use
This slider regulates the number of years visualized (starting from the most recent one). A maximum of 7 years can be shown.

### 5. Export to CSV
It is possible to export the data visualized in a certain plot to a CSV file and save it to disk. This function is deactivated for stations that do not allow data download without a login.