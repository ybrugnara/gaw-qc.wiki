### Why not all GAW stations can be selected?
Only stations that have submitted data to the world data centers after 2020 were included in the database. Stations that have submitted their data recently might not be immediately added to the database (you can speed up the process by sending a request to gaw@empa.ch)

### Why hourly data cannot be analyzed at some stations?
A small minority of stations only provide monthly means. For those stations, plots based on hourly data will not be shown.

### Why only five gases can be analyzed?
QA/SAC Switzerland is the GAW facility responsible for CH4, CO, CO2, N2O, and O3. At least in the first phase we decided to concentrate our (limited) resources on those gases. Depending on the success of the app other gases might be added in the future.

### Why are data before 2015 not available?
We chose to limit the size of the database to improve computational efficiency and also because older data are less and less representative of modern instrumentation, therefore they are less suitable as training data set.

### Why are CAMS-based data not available before 2020?
CAMS forecasts are based on state-of-the-art global circulation models that are regularly upgraded. The upgrades have in general a negative impact on the performance of our debiasing model, because we train it on data that might have different biases than the recent ones. The choice of 2020 was mainly motivated by the [increase of the vertical resolution](https://confluence.ecmwf.int/display/CKB/CAMS%3A+Global+atmospheric+composition+forecast+data+documentation#heading-EvolutionoftheCAMSglobalforecastingsystem) that took place in July 2019.  

### Why are the export buttons deactivated for some stations?
Data download for some stations is only allowed after logging in on the WDCGG website. For those stations an anonymous data export through the GAW-QC app is not possible.

### Will my data be accessible to QA/SAC Switzerland or other users?
No, uploaded data are only stored on the server cache and immediately deleted at the end of the user session.

### Why there are so many flagged data even in data series that are already in the World Data Centre archive?
It is important to keep in mind that statistical outliers / anomalies are not necessarily erroneous data. In most cases, they are not. Atmospheric time series are naturally full of outliers due to their chaotic nature, and human activities add to that.