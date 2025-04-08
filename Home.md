<img src="https://github.com/ybrugnara/gaw-qc/blob/main/src/gaw_qc/assets/logos/gaw-qc_logo.png" width="300"/>

Welcome to the wiki of the GAW-QC web app!

_**+++ NEW: It is now possible to analyze N2O series and to upload one additional series to compare! +++**_


## Introduction
GAW-QC is an interactive dashboard for the quality check (QC) of in-situ atmospheric composition measurements made at stations taking part in the [Global Atmosphere Watch](https://community.wmo.int/en/activity-areas/gaw) (GAW) network of the World Meteorological Organization (the latest station inventory can be found [here](https://gawsis.meteoswiss.ch)). Even though it is mainly targeted at station operators who want to analyze recent, not yet published measurements, it allows anybody to verify the quality of already published measurements.

The historical measurements are provided by the [World Data Centre for Greenhouse Gases](https://gaw.kishou.go.jp/) (CH4, CO, CO2, N2O) and the [World Data Centre for Reactive Gases](https://www.gaw-wdcrg.org/) (O3). These data are updated irregularly (typically once per year) and do not include the latest months. This is because the measurements need to be quality-checked by the station operators before they are submitted to the data centers.

GAW-QC makes use of two main QC algorithms to flag anomalous data:
* an outlier detection based on the [Local Outlier Factor](https://en.wikipedia.org/wiki/Local_outlier_factor) (LOF) method, which compares historical data with the analyzed period to detect anomalous sequences [[more info](https://github.com/ybrugnara/gaw-qc/wiki/Outlier-detection)]
* a comparison with adjusted numerical forecasts by the [Copernicus Atmosphere Monitoring Service](https://atmosphere.copernicus.eu) (CAMS), which detects potential systematic biases in the measurements [[more info](https://github.com/ybrugnara/gaw-qc/wiki/Debiasing-of-CAMS-forecasts)]

Moreover, GAW-QC allows the user to detect anomalous behaviors in various statistics (e.g., seasonal cycle) through visual comparisons with historical data.

GAW-QC was developed at [Empa](https://www.empa.ch), where two GAW facilities ([World Calibration Centre for Surface Ozone, Carbon Monoxide, Methane and Carbon Dioxide](https://www.empa.ch/web/s503/wcc-empa); [Quality Assurance/Scientific Activity Centre Switzerland](https://www.empa.ch/web/s503/qa-sac-switzerland)) are located.

## Access
The current URL can be found at https://www.empa.ch/gaw.

## Requirements
To use GAW-QC you only need a web browser (e.g., Firefox) with JavaScript enabled (this is the default setting in mainstream web browsers).


## What is an anomaly?
GAW-QC categorizes hourly measurements into **normal**, **anomalous**, and **very anomalous**. Even though the quantitative definition of these categories can be adjusted by the user, their meaning can be easily misinterpreted.

It is important to stress that **anomalous does not automatically mean wrong**. The algorithm considers anomalous those measurements that do not fit well within historical data. However, the expertise of the user remains fundamental to interpret the results.

There are several reasons why a measurement could be considered 'anomalous' despite its good quality. For example:
* a rare event, such as a wildfire, that is not represented in the relatively short historical data
* a change in the instrumentation or data processing that makes the historical data not representative
* low quality of the CAMS forecasts for certain stations and certain variables
* a sudden change of the long-term trend

In fact, GAW-QC can be also useful to detect real phenomena that might be worth a closer look.


## Data upload
The most important feature of GAW-QC is the possibility to **upload recent measurements** in order to spot quality issues. To do this, you first need to prepare a suitable data file, which must adhere to the following rules:
* It is a comma separated values (**.csv**) file with comma or semicolon as separator, or a spreadsheet with extension **.xls** or **.xlsx**
* It contains **hourly means** for one of the available variables and for a period of **no more than one year** (if longer, only the most recent year will be considered)
* It is structured in **two columns** (time and value in this order); **one additional column** can be added if you want to plot an additional variable for visual comparison (e.g., to plot CH4 and CO simultaneously), while the columns after the third one are silently ignored
* The values are expressed in **ppbv** (CH4, CO, O3, N2O) or **ppmv** (CO2); the additional variable can be in any unit
* The first row is a header; this row is relevant only if an additional variable is provided (the column header is used to label the plot axis), otherwise it is skipped

An example can be found [here](https://raw.githubusercontent.com/ybrugnara/gaw-qc/main/examples/Jungfraujoch_CO2_20240101-20240331.csv).

The software is able to recognize most (reasonable) time formats. However, the time format must remain exactly the same throughout the file. It is not necessary to specify the time zone as this is given in the input form. Any negative number, any character, and empty fields in the second column will be interpreted as missing values.

<p align="center">
<img src="https://github.com/ybrugnara/gaw-qc/blob/main/src/gaw_qc/assets/images/input_form.jpg" width="500">
</p>

Once the file is ready, select the station, variable, and height (all three fields are required) in the input form. If the measurements do not use UTC time, the correct time zone must also be selected. **Do not select the period** as this will be read from the uploaded file (it is not possible to analyze a specific sub-period of the data contained in the file). Then click on 'upload file'.


## Tutorial
A detailed tutorial is available [here](https://raw.githubusercontent.com/ybrugnara/gaw-qc/main/tutorial/GAW-qc_tutorial.pdf).


## Exploring historical data
The other mode offered by GAW-QC is the analysis of the data that were measured from 2015 onward and that were submitted to the GAW world data centers. This is useful to get familiar with the dashboard without having to prepare a data file, but also to review past measurements. 

A start and end date must be selected in the input form after filling in station, variable, and height. The selection is limited to one year of data, otherwise only the most recent year will be analyzed.


## Plots documentation
The following plots are provided by GAW-QC:
* [Hourly means](https://github.com/ybrugnara/gaw-qc/wiki/Hourly-means)
* [Monthly means](https://github.com/ybrugnara/gaw-qc/wiki/Monthly-means)
* [Diurnal cycle](https://github.com/ybrugnara/gaw-qc/wiki/Other-plots)
* [Seasonal cycle](https://github.com/ybrugnara/gaw-qc/wiki/Other-plots)
* [Variability cycle](https://github.com/ybrugnara/gaw-qc/wiki/Other-plots)


## Reference
Brugnara, Y., Steinbacher, M., Baffelli, S., and Emmenegger, L.: Technical note: An interactive dashboard to facilitate quality control of in-situ atmospheric composition measurements, EGUsphere [preprint], https://doi.org/10.5194/egusphere-2024-3556, 2024.

## Contact
For technical questions and to report bugs: yuri.brugnara@empa.ch (see also the [Frequently Asked Questions](https://github.com/ybrugnara/gaw-qc/wiki/FAQ))

For questions about GAW and QA/SAC Switzerland: gaw@empa.ch