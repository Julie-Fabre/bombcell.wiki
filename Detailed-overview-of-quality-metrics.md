## Table of contents

[**Quality metrics to weed out noise units**](https://github.com/Julie-Fabre/bombcell/wiki/Detailed-overview-of-quality-metrics#quality-metrics-to-weed-out-noise-units):

- [Number of waveform peaks](https://github.com/Julie-Fabre/bombcell/wiki/Detailed-overview-of-quality-metrics#number-of-waveform-peaks)
- [Number of waveform troughs](https://github.com/Julie-Fabre/bombcell/wiki/Detailed-overview-of-quality-metrics#number-of-waveform-troughs)
- [Waveform peak-to-trough duration](https://github.com/Julie-Fabre/bombcell/wiki/Detailed-overview-of-quality-metrics#waveform-peak-to-trough-duration)
- [Waveform spatial decay](https://github.com/Julie-Fabre/bombcell/wiki/Detailed-overview-of-quality-metrics#waveform-spatial-decay)
- [Waveform baseline 'flatness'](https://github.com/Julie-Fabre/bombcell/wiki/Detailed-overview-of-quality-metrics#waveform-baseline-flatness)
- ['Repolarization peak'-to-trough ratio](https://github.com/Julie-Fabre/bombcell/wiki/Detailed-overview-of-quality-metrics#waveform-repolarization-peak-to-trough-ratio)

[**Quality metrics to classify non-somatic units**](https://github.com/Julie-Fabre/bombcell/wiki/Detailed-overview-of-quality-metrics#quality-metrics-to-classify-non-somatic-units):

- [Trough-to-'repolarization peak' ratio](https://github.com/Julie-Fabre/bombcell/wiki/Detailed-overview-of-quality-metrics#trough-to-repolarization-peak-ratio)
- [First peak width](https://github.com/Julie-Fabre/bombcell/wiki/Detailed-overview-of-quality-metrics#first-peak-width)
- [Main trough width](https://github.com/Julie-Fabre/bombcell/wiki/Detailed-overview-of-quality-metrics#main-trough-width)
- ['First peak'-to-'repolarization peak' ratio](https://github.com/Julie-Fabre/bombcell/wiki/Detailed-overview-of-quality-metrics#first-peak-to-repolarization-peak-ratio)
- ['Main peak'-to-trough ratio](https://github.com/Julie-Fabre/bombcell/wiki/Detailed-overview-of-quality-metrics#main-peak-to-trough-ratio)

[**Quality metrics to weed out multi-units**](https://github.com/Julie-Fabre/bombcell/wiki/Detailed-overview-of-quality-metrics#quality-metrics-to-weed-out-multi-units):

- [Number of spikes](https://github.com/Julie-Fabre/bombcell/wiki/Detailed-overview-of-quality-metrics#number-of-spikes)
- [Percentage of spikes below detection threshold](https://github.com/Julie-Fabre/bombcell/wiki/Detailed-overview-of-quality-metrics#percentage-of-spikes-below-detection-threshold)
- [Refractory period violations](https://github.com/Julie-Fabre/bombcell/wiki/Detailed-overview-of-quality-metrics#refractory-period-violations)
- [Drift estimate](https://github.com/Julie-Fabre/bombcell/wiki/Detailed-overview-of-quality-metrics#drift-estimate)
- [Presence ratio](https://github.com/Julie-Fabre/bombcell/wiki/Detailed-overview-of-quality-metrics#presence-ratio)
- [Mean raw waveform amplitude](https://github.com/Julie-Fabre/bombcell/wiki/Detailed-overview-of-quality-metrics#mean-raw-waveform-amplitude)
- [Signal-to-noise ratio](https://github.com/Julie-Fabre/bombcell/wiki/Detailed-overview-of-quality-metrics#signal-to-noise-ratio)
- [Distance metrics: isolation distance, L-ratio and silhouette score](https://github.com/Julie-Fabre/bombcell/wiki/Detailed-overview-of-quality-metrics#distance-metrics-isolation-distance-l-ratio-and-silhouette-score)

## Detailed overview of the quality metrics

> **Variable naming:** Throughout this page, quality metrics are shown as `quality_metrics["metricName"]` (Python) / `qMetric.metricName` (MATLAB). Parameters are shown as `param["paramName"]` (Python) / `param.paramName` (MATLAB).

### Quality metrics to weed out noise units

Spikes from real neurons have stereotypical waveform shapes: typically 1-2 peaks, 1 trough, characteristic durations, and spatial decay across channels. We use the following waveform-based metrics to identify artefactual units.

#### Number of waveform peaks

<p>
<p align="center">
 <img src="https://github.com/Julie-Fabre/bombcell/assets/29582008/72a46006-f8ae-4cf1-8a63-6caafa69c333" width="50%" title="nPeaks" alt="nPeaks" align="right">
</p>
We detect waveform peaks using the template waveform on the peak channel (channel with maximum absolute amplitude). Peaks with prominence exceeding `param.minThreshDetectPeaksTroughs` × maximum absolute value are detected using `scipy.signal.find_peaks` (Python) or MATLAB's `findpeaks`. If no peak is found, the maximum value is used.
</p>

Units with more peaks (`quality_metrics["nPeaks"]` / `qMetric.nPeaks`) than `param.maxNPeaks` are classified as noise. 

Note: for units that are recorded in brain regions with atypical numbers of peaks and troughs (like the complex spikes of Purkinje cells in the cerebellum), adjust the default parameters. 

#### Number of waveform troughs

<p>
<p align="center">
 <img src="https://github.com/Julie-Fabre/bombcell/assets/29582008/f9ce7c65-d657-41ba-94fc-6c1b1746c216" width="50%" title="nTroughs" alt="nTroughs"  align="right">
</p>
We detect waveform troughs using the template waveform on the peak channel. Troughs with prominence exceeding `param.minThreshDetectPeaksTroughs` × maximum absolute value are detected (by finding peaks on the inverted waveform). If no trough is found, the minimum value is used.
</p>

Units with more troughs (`quality_metrics["nTroughs"]` / `qMetric.nTroughs`) than `param.maxNTroughs` are classified as noise. 

Note: for units that are recorded in brain regions with atypical numbers of peaks and troughs (like the complex spikes of Purkinje cells in the cerebellum), adjust the default parameters. 

#### Waveform peak-to-trough duration

<p>
<p align="center">
 <img src="https://github.com/Julie-Fabre/bombcell/assets/29582008/417d4063-8f8c-41a5-aa64-7ccf754a4e43" width="50%" title="waveformDuration" alt="waveformDuration"  align="right">
</p>
To calculate a waveform's peak-to-trough duration (in µs), we measure the time between the largest trough and the largest peak:
- If the trough is larger than any peak: from trough to the biggest peak *after* the trough
- If a peak is larger than the trough: from peak to the biggest trough *after* the peak

Duration = time samples × (1e6 / `param.ephys_sample_rate`)

Units with duration (`quality_metrics["waveformDuration_peakTrough"]` / `qMetric.waveformDuration_peakTrough`) less than `param.minWvDuration` or more than `param.maxWvDuration` (in µs) are classified as noise. 

#### Waveform spatial decay

 <img src="https://github.com/Julie-Fabre/bombcell/assets/29582008/17b0237f-e00b-4521-8d97-858f70344513" width="15%" title="spDecay" alt="spDecay" align="left">
On high-density probes like Neuropixels, recording sites are tightly spaced (15-20 µm). Each neuron is recorded on multiple sites at different distances. Sites closest to the neuron record the highest amplitude spikes, with amplitude decreasing with distance. This spatial decay pattern is often absent in artefactual units.

We compute spatial decay by measuring the waveform's absolute maximum on the peak channel and channels up to 75-100 µm away, then fitting:
- **Exponential fit** (preferred, default): `param.spDecayLinFit = False`
- **Linear fit**: `param.spDecayLinFit = True`

**Classification thresholds:**
- Linear fit: units with slope (`quality_metrics["spatialDecaySlope"]` / `qMetric.spatialDecaySlope`) < `param.minSpatialDecaySlope` → noise
- Exponential fit: units with slope < `param.minSpatialDecaySlopeExp` or > `param.maxSpatialDecaySlopeExp` → noise 

 <img src="https://github.com/Julie-Fabre/bombcell/assets/29582008/860a6c00-3fa4-40a9-a292-cc9ca0d46afb" width="100%" title="spDecay_ex" alt="spDecay_ex">

#### Waveform baseline 'flatness'

<p>
<p align="center">
 <img src="https://github.com/Julie-Fabre/bombcell/assets/29582008/f9b585e8-ffb8-4428-ad1e-871b18188beb" width="50%" title="nPeaks" alt="nPeaks" align="right">
</p>

Empirically, we noticed that artefactual units often had a 'non-flat' baseline (see below). To quantify this, we compute how large the biggest value in the window `param.waveformBaselineWindowStart:param.waveformBaselineWindowStop` is relative to the waveforms largest value. 
</p>

Units with a maximum waveform baseline value (`qMetric.waveformBaselineFlatness`) exceeding a fraction of the waveforms maximum absolute value by `param.maxWvBaselineFraction` are classified as noise. 

#### Waveform 'repolarization peak'-to-trough ratio

Units with a 'repolarization peak'-to-trough ratio greater than `param.maxScndPeakToTroughRatio`  is classified as noise.

### Quality metrics to classify non-somatic units

Somatic waveforms typically have a large trough (the action potential) followed by a smaller repolarization peak. Non-somatic (e.g., axonal) waveforms have different characteristics ([Deligkaris, Bullmann & Frey, 2016](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5021702/)). Bombcell uses several waveform shape metrics to identify non-somatic units.

**Waveform anatomy:** To understand these metrics, here are two example waveforms with labels:

![image](https://github.com/user-attachments/assets/927cc948-dc4e-479a-8f09-35caf091b9a5)

**Classification logic:** A unit is classified as non-somatic if:
- All of criteria 1-4 are met, **OR**
- Criterion 5 is met

#### Trough-to-'repolarization peak' ratio

The ratio of the main trough amplitude to the second peak (repolarization peak) amplitude.

**Criterion 1:** `quality_metrics["troughToPeak2Ratio"]` / `qMetric.troughToPeak2Ratio` < `param.minTroughToPeak2Ratio_nonSomatic`

Non-somatic waveforms typically have a smaller trough relative to the repolarization peak.

#### First peak width

The width of the first peak (before the main trough), measured in samples.

**Criterion 2:** `quality_metrics["mainPeak_before_width"]` / `qMetric.mainPeak_before_width` < `param.minWidthFirstPeak_nonSomatic`

Non-somatic waveforms tend to have narrower initial peaks.

#### Main trough width

The width of the main trough, measured in samples.

**Criterion 3:** `quality_metrics["mainTrough_width"]` / `qMetric.mainTrough_width` < `param.minWidthMainTrough_nonSomatic`

Non-somatic waveforms tend to have narrower troughs.

#### 'First peak'-to-'repolarization peak' ratio

The ratio of the first peak amplitude to the second peak (repolarization peak) amplitude.

**Criterion 4:** `quality_metrics["peak1ToPeak2Ratio"]` / `qMetric.peak1ToPeak2Ratio` > `param.maxPeak1ToPeak2Ratio_nonSomatic`

Non-somatic waveforms often have a larger first peak relative to the repolarization peak.

#### 'Main peak'-to-trough ratio

The ratio of the main peak amplitude to the main trough amplitude.

**Criterion 5 (standalone):** `quality_metrics["mainPeakToTroughRatio"]` / `qMetric.mainPeakToTroughRatio` > `param.maxMainPeakToTroughRatio_nonSomatic`

Units meeting this criterion alone are classified as non-somatic, as somatic waveforms typically have a trough larger than any peak. 


### Quality metrics to weed out multi-units

After classifying noise units, the remaining units are classified as good single units if the criteria below are met. They are classifying as multi-units otherwise.

#### Number of spikes

Below a certain number of spikes, metrics like ACGs become unreliable. The default minimum of 300 aligns with Kilosort's cluster splitting threshold.

Units with fewer than `param.minNumSpikes` spikes (`quality_metrics["nSpikes"]` / `qMetric.nSpikes`) are classified as multi-unit activity.

#### Percentage of spikes below detection threshold

The percentage of spikes missing (false negatives) is estimated by fitting a Gaussian to the amplitude distribution with a cutoff parameter. This assumes spike amplitudes follow a Gaussian distribution, which may not hold for bursty cells (e.g., Medium Spiny Neurons in striatum).

**Time chunk analysis:** If `param.computeTimeChunks` is True, the recording is split into chunks of `param.deltaTimeChunk` seconds. The percentage missing and RPV fraction are computed per-chunk. Only chunks passing both thresholds are kept for subsequent metrics. The selected time range is stored in `quality_metrics["useTheseTimesStart"]` / `qMetric.useTheseTimesStart` and `quality_metrics["useTheseTimesStop"]` / `qMetric.useTheseTimesStop`. This is useful for recordings with significant drift.

**Additional metrics (computed but not used for classification):**
- `quality_metrics["percentageSpikesMissing_symmetric"]` / `qMetric.percentageSpikesMissing_symmetric`: estimates missing spikes assuming symmetric amplitude distribution

If the estimated percentage missing (`quality_metrics["percentageSpikesMissing_gaussian"]` / `qMetric.percentageSpikesMissing_gaussian`) exceeds `param.maxPercSpikesMissing`, the unit is classified as multi-unit activity. 

Below: example of unit with many spikes below the detection threshold in the first two time chunks of the recording.

<img style="float: right;" src="https://github.com/Julie-Fabre/bombcell/blob/main/docs/images/percSpikesMissingDrift.png" width=60% height=60%>

#### Refractory period violations

We have two possible methods to compute rate of refractory period violations:
- If `param.hillOrLlobetMethod` is true, the Hill et al. method is used. In brief, the rate of refractory period violations (false positives) is estimated using  r = 2*(tauR - tauC) * N^2 * (1-Fp) * Fp / T , solving for Fp, with tauR the refractory period, tauC the censored period, T the total experiment duration, r the number of refractory period violations, Fp the rate of contamination. method from [Hill et al., J. Neuro, 2011](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3123734/). tauC is defined in `param.tauC` and tauR is defined in `param.tauR_valuesMin`, in seconds. 
- If `param.hillOrLlobetMethod` is false, the Llobet et al. method is used. Hill et al's solution is partially incorrect because they used an expression from Meunier et al (2003) that assumed contaminating spikes came from a single neuron with a refractory period. The correct expression, derived in Llobet et al (bioRxiv 2022), accounts for contamination from true Poisson processes like electrical noise or multiple nearby neurons. In practice, below a rate of 30, both methods are highly correlated and agree. 
You can see in the plot below how the two are correlated in one dataset (each dot is one unit).

![image](https://github.com/user-attachments/assets/fffefbea-04fb-4527-9dc3-2e0e1fbf8db4)

Optionally, if `param.computeTimeChunks` is true, the recording is split in time chunks of size `param.deltaTimeChunk`, and the rate of refractory period violations (and the percentage of spikes missing - see above) estimated separately on these time chunks. Then, only the time chunks with a rate of refractory period violation and percentage of spikes missing (see above) below the threshold are kept, and the rest of the quality metrics are computed on these epochs. These time points are stored in `qMetric.useTheseTimesStart` and `qMetric.useTheseTimesStop`. This can be of use in cases where there is a lot of drift during the recording. All subsequent metrics are computed only on these time chunks. 

Additionally, if `param.tauR_valuesMax` is larger than `param.tauR_valuesMin`, the rate refractory violations is calculated for several possible tauR values, ranging from `param.tauR_valuesMin` to `param.tauR_valuesMax` in steps of `param.tauR_valuesStep`. This matrix (units by tauR value) of rate of refractory period values is saved seperatly from the other quality metrics, in a `templates._bc_fractionRefractoryPeriodViolationsPerTauR.parquet` file. The tauR value used to calculate the rate of refractory periods to classify a unit is defined as the tauR value which gives the smallest estimate. 

If the estimated fraction of refractory period violations (`quality_metrics["fractionRPVs_estimatedTauR"]` / `qMetric.fractionRPVs_estimatedTauR`) exceeds `param.maxRPVviolations`, the unit is classified as multi-unit activity.

Below: examples of a unit with a small rate of refractory period violations (left) and one with a large rate (right).

<img style="float: right;" src="https://github.com/Julie-Fabre/bombcell/blob/main/docs/images/rpv.png" width=60% height=60%>

#### Drift estimate

If `param.computeDrift` is True (disabled by default), we estimate drift based on [Siegle et al., 2021](https://doi.org/10.1038/s41586-020-03171-x):

> The peak channel is calculated from the top principal components of every spike. Peak channel values are binned in time intervals (`param.driftBinSize` seconds), and the median is calculated per bin. Maximum drift is the difference between maximum and minimum median peak channels across bins.

**Output metrics:**
- `quality_metrics["maxDriftEstimate"]` / `qMetric.maxDriftEstimate`: maximum drift in µm
- `quality_metrics["cumDriftEstimate"]` / `qMetric.cumDriftEstimate`: cumulative drift (computed but not used for classification)

Units with maximum drift larger than `param.maxDrift` are classified as multi-unit activity.

**Time chunk analysis:** See "Percentage of spikes below detection threshold" above for how `param.computeTimeChunks` can help identify stable recording periods when drift is present. 

#### Presence ratio

The presence ratio is the fraction of time bins (of size `param.presenceRatioBinSize` seconds) that contain spikes from this unit. A bin is considered "present" if it has at least 5% of the 90th percentile spike count across bins.

Units with presence ratio (`quality_metrics["presenceRatio"]` / `qMetric.presenceRatio`) smaller than `param.minPresenceRatio` are classified as multi-unit activity. 

#### Mean raw waveform amplitude

> **Note:** Amplitude is a **proxy metric** that correlates with unit isolation quality, but does not directly measure it. Units with higher amplitude are typically closer to the probe and better isolated from neighboring units. However, the "correct" amplitude threshold varies significantly across brain regions, recording conditions, and experimental setups. **We strongly recommend adjusting `minAmplitude` based on your specific data** rather than relying on default values.

Units with low amplitude are further from the probe and more likely to contain multi-unit activity. If `param.extractRaw` is True (Python) or `param.extractRaw = 1` (MATLAB), bombcell extracts `param.nRawSpikesToExtract` spikes from the raw binary file. Bombcell uses the recording's `.meta` (SpikeGLX) or `.oebin` (OpenEphys) file to convert to amplitude values in µV.

If a unit's raw mean waveform amplitude (`quality_metrics["rawAmplitude"]` / `qMetric.rawAmplitude`) is below `param.minAmplitude`, it is classified as multi-unit activity.

Below: examples of a unit with high amplitude (blue) and one with low amplitude (red).

<img style="float: right;" src="https://github.com/Julie-Fabre/bombcell/blob/main/docs/images/amplitude.png" width=30% height=30%>

#### Signal-to-noise ratio

> **Note:** Like amplitude, SNR is a **proxy metric** that correlates with unit isolation but does not directly measure it. The relationship between SNR and isolation quality can vary across brain regions and recording conditions. **We recommend tuning `minSNR` for your specific dataset** by examining the GUI and distribution histograms.

If raw waveform extraction is enabled, bombcell calculates signal-to-noise ratio by taking each unit's maximum waveform value (on its peak channel) and dividing by the standard deviation of the waveform baseline. The baseline window is defined by `param.waveformBaselineNoiseWindow` (in samples).

Units with a signal-to-noise ratio (`quality_metrics["signalToNoiseRatio"]` / `qMetric.signalToNoiseRatio`) below `param.minSNR` are classified as multi-unit activity. 

#### Distance metrics: isolation distance, L-ratio and silhouette score

If `param.computeDistanceMetrics` is True (Python) or `param.computeDistanceMetrics = 1` (MATLAB), bombcell computes distance metrics in principal component space. This is the most time-consuming part of the pipeline. See [Harris et al., Neuron, 2001](https://www.sciencedirect.com/science/article/pii/S0896627301004470?via%3Dihub) for isolation distance, [Schmitzer-Torbert and Redish, 2004](https://journals.physiology.org/doi/full/10.1152/jn.00687.2003) for L-ratio, and [Rousseeuw, 1987](https://www.sciencedirect.com/science/article/pii/0377042787901257) for silhouette score.

> **Note:** These metrics are **disabled by default** for two reasons:
> 1. They are computationally expensive
> 2. They are sensitive to probe drift, which is common in acute Neuropixels recordings
>
> Empirically, amplitude and SNR serve as reasonable proxies for unit isolation—neurons closer to the probe tend to be better isolated. However, as noted above, these are indirect measures and thresholds should be tuned per-dataset.

If a unit has:
- Isolation distance (`quality_metrics["isolationDistance"]` / `qMetric.isolationDistance`) below `param.isoDmin`
- L-ratio (`quality_metrics["Lratio"]` / `qMetric.Lratio`) above `param.lratioMax`
- Silhouette score below `param.ssMin` (not currently implemented)

...it is classified as multi-unit activity.

Below: examples of a unit with high isolation distance (left) and one with low isolation distance (right).

<img style="float: right;" src="https://github.com/Julie-Fabre/bombcell/blob/main/docs/images/isolationDistance.png" width=60% height=60%>