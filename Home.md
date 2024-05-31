Welcome to the wiki of the GAW-qc dashboard!

# Introduction
GAW-qc is an interactive dashboard for the quality check (QC) of in-situ atmospheric composition measurements made at stations taking part in the [Global Atmosphere Watch](https://community.wmo.int/en/activity-areas/gaw) (GAW) network of the World Meteorological Organization. Even though it is mainly targeted at station operators who want to analyze recent, not yet published measurements, it allows anybody to verify the quality of already published measurements.

The historical measurements are provided by the [World Data Centre for Greenhouse Gases](https://gaw.kishou.go.jp/) (CH4, CO, CO2) and the [World Data Centre for Reactive Gases](https://www.gaw-wdcrg.org/) (O3). These data are updated irregularly (typically once per year) and do not include the latest months. This is because the measurements need to be quality-checked by the station operators before they are submitted to the data centers.

GAW-qc makes use of two main QC algorithms to flag anomalous data:
* an outlier detection based on the [Local Outlier Factor](https://en.wikipedia.org/wiki/Local_outlier_factor) (LOF) method, which compares historical data with the analyzed period to detect anomalous sequences
* a comparison with de-biased numerical forecasts by the [Copernicus Atmosphere Monitoring Service](https://ads.atmosphere.copernicus.eu/cdsapp#!/dataset/cams-global-atmospheric-composition-forecasts?tab=overview) (CAMS), which detects potential systematic biases in the measurements (currently not available for CO2)

Moreover, it allows the user to detect anomalous behaviors in various statistics (e.g., seasonal cycle), through visual comparisons with historical data.

GAW-qc was developed at [Empa](https://www.empa.ch), where two GAW facilities ([World Calibration Centre for Surface Ozone, Carbon Monoxide, Methane and Carbon Dioxide](https://www.empa.ch/web/s503/wcc-empa); [Quality Assurance/Scientific Activity Centre Switzerland](https://www.empa.ch/web/s503/qa-sac-switzerland)) are located.
