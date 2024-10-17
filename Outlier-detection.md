## The Local Outlier Factor (LOF) method
LOF is a popular anomaly detection algorithm that was first proposed in 2000. The basic idea is to look at the density of points to define whether a point is an outlier. The density is translated into an anomaly score, with high values representing low densities and thus outliers.

<p align="center">
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/59/LOF.svg/537px-LOF.svg.png" alt="Illustration of LOF score from Wikipedia">
</p>

In the above figure, outliers in a two-dimensional data set are marked with larger circles with numbers next to the points representing the LOF anomaly score. The [Wikipedia page](https://en.wikipedia.org/wiki/Local_outlier_factor) from which the figure was taken is a good starting point for more technical details.

### Sub-LOF
GAW-qc uses the time series equivalent of LOF, called Sub-LOF (in particular [this implementation](https://github.com/TimeEval/TimeEval-algorithms/tree/main/lof)). Specifically, LOF is applied to a 3-dimensional data set representing all sequences of 3 measurements within the time series. Every 3-hour sequence will receive an anomaly score, which is based on the 100 nearest neighbors in the data series. In other words, the algorithm will look for the 100 most similar sequences to the analyzed one: if all these sequences are still very distant, then the anomaly score of the analyzed sequence will be high, meaning that the sequence is an outlier.

The next step is assigning an anomaly score to each data point: this is done by taking the average anomaly score of all the sequences containing the target data point.

The Sub-LOF anomaly score is calculated for both the period to analyze and for the remaining historical data. The latter serves as a reference to calculate thresholds above which data should be flagged. In the standard configuration of GAW-qc, an anomaly score above the 99.6th percentile triggers a yellow flags, while an anomaly score exceeding the double of that threshold triggers a red flag.

### Missing values
The anomaly score of a point can be calculated only if there are at least four valid measurements next to it (i.e. it must be part of at least one valid 3-hour sequence). Therefore, in case of frequent missing values, it might not be possible to determine if certain measurements are anomalous.

To partially compensate for the (rare) impossibility of calculating the anomaly score, a simple additional test was implemented that flags all values exceeding the historical highest or lowest value by half the historical range (the flag in this case will be always red).
