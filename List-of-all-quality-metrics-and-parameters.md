### List of all the quality metrics, and associated parameters
-Noise parameters: 

| Brief description                             | Quality metric field  | Calculated           | Associated parameter | Associated classification parameter | 
| --------------------------------------------- | --------------------- | -------------------- | -------------------- |----------------------------- |
| Number of waveform peaks                      | `nPeaks`            | Always               | N/A                  | `param.maxNPeaks`| 
| Number of waveform troughs                    | `nTroughs`          | Always               | N/A                  | `param.maxNTroughs`|
| Waveform peak-to-trough duration      | `waveformDuration` `_peakTrough` | Always        | N/A | Yes (see below) | N/A|
| Waveform spatial decay slope                  | `spatialDecaySlope`   | Always               | Yes (see below) | `param.` `minSpatialDecaySlope` | 
| Waveform baseline flatness                | `waveformBaselineFlatness`| Always               | Yes (see below)  | `param.` `maxWvBaselineFraction` |

- Non-somatic parameters:

| Brief description                             | Quality metric field  | Calculated           | Associated parameter | Associated classification parameter |
| --------------------------------------------- | --------------------- | -------------------- | -------------------- |----------------------------- |
| Main waveform peak precedes trough            | `isSomatic`           | Always               | N/A                  | `param.somatic` | 
| Main waveform peak is larger than trough      | `isSomatic`           | Always               | N/A                  | `param.somatic` | 

- Multi-unit parameters:

| Brief description                             | Quality metric field  | Calculated           | Associated parameter | Associated classification parameter |
| --------------------------------------------- | --------------------- | -------------------- | -------------------- |----------------------------- |
| Number of spikes                              | `nSpikes`     | Always               | N/A                  | `param.minNumSpikes` |
| Percentage of spikes below detection threshold| `percentageSpikesMissing` `_gaussian`   | Always               | N/A          | `param.` `maxPercSpikesMissing`|
| Fraction of refractory period violations      | `fractionRPVs` `_estimatedTauR` | Always               | Yes (see below) | `param.` `maxRPVviolations` | 
| Drift estimate                                | `maxDriftEstimate`           | Always               | N/A                  | `param.maxDrift` |
| Presence ratio                                | `presenceRatio`           | Always            | Yes (see below) | `param.` `minPresenceRatio` |
| Mean raw waveform amplitude                   | `rawAmplitude`            | if `param.extractRaw`  |Yes (see below)|  `param.minAmplitude` |
| Signal-to-noise ratio                         | `signalToNoiseRatio`           | if `param.computeDrift`|Yes (see below)|  `param.minSNR` | 
| Isolation distance                            | `isoD`            | if `param.` `computeDistanceMetrics` | Yes (see below) | `param.isoDmin` |
| L-ratio                                       | `Lratio`           | if `param.` `computeDistanceMetrics`| Yes (see below) | `param.lratioMax` |
| Silhouette score                              | `silhouetteScore`           | if `param.` `computeDistanceMetrics` | Yes (see below) | `param.ssMin` |  

### List of all the parameters associated with quality metrics

- General parameters: 

| Brief description                             | Parameter             | Associated quality metrics | Options |
| --------------------------------------------- | --------------------- | -------------------------- | -------------------- | 
| Plot | `plotDetails` | N/A | |
| Plot | `plotGlobal` | N/A | |
| Plot | `verbose` | N/A | |
| Plot | `reextractRaw` | N/A | |
| Plot | `saveAsParquet` | N/A | |
| Plot | `saveMatFileForGUI` | N/A | |

- Ephys data parameters:

| Brief description                             | Parameter             | Associated quality metrics | Options |
| --------------------------------------------- | --------------------- | -------------------------- | -------------------- | 
| Plot | `ephys_sample_rate` | N/A | |
| Plot | `nChannels` | N/A | |
| Plot | `nSyncChannels` | N/A | |
| Plot | `ephysMetaFile` | N/A | |
| Plot | `rawFile` | N/A | |

- Quality metric parameters: 

| Brief description                             | Parameter             | Associated quality metrics | Options |
| --------------------------------------------- | --------------------- | -------------------------- | -------------------- | 
| Plot | `nRawSpikesToExtract` | N/A | |
| Plot | `saveMultipleRaw` | N/A | |
| Plot | `decompressData` | N/A | |
| Plot | `spikeWidth` | N/A | |
| Plot | `extractRaw` | N/A | |
| Plot | `waveformBaselineNoiseWindow` | N/A | |
| Plot | `tauR_valuesMin` | N/A | |
| Plot | `tauR_valuesStep` | N/A | |
| Plot | `tauR_valuesMax` | N/A | |
| Plot | `tauC` | N/A | |
| Plot | `computeTimeChunks` | N/A | |
| Plot | `deltaTimeChunk` | N/A | |
| Plot | `driftBinSize` | N/A | |
| Plot | `computeDrift` | N/A | |
| Plot | `waveformBaselineWindowStart` | N/A | |
| Plot | `waveformBaselineWindowStop` | N/A | |
| Plot | `minThreshDetectPeaksTroughs` | N/A | |
| Plot | `computeDistanceMetrics` | N/A | |
| Plot | `nChannelsIsoDist` | N/A | |

- Classification parameters: 

| Brief description                             | Parameter             | Associated quality metrics | Options |
| --------------------------------------------- | --------------------- | -------------------------- | -------------------- | 
| Plot | `minAmplitude` | N/A | |
| Plot | `maxRPVviolations` | N/A | |
| Plot | `maxPercSpikesMissing` | N/A | |
| Plot | `minNumSpikes` | N/A | |
| Plot | `maxDrift` | N/A | |
| Plot | `minSNR` | N/A | |
| Plot | `maxNPeaks` | N/A | |
| Plot | `maxNTroughs` | N/A | |
| Plot | `somatic` | N/A | |
| Plot | `minWvDuration` | N/A | |
| Plot | `maxWvDuration` | N/A | |
| Plot | `minSpatialDecaySlope` | N/A | |
| Plot | `maxWvBaselineFraction` | N/A | |
| Plot | `isoDmin` | N/A | |
| Plot | `lratioMax` | N/A | |
| Plot | `ssMin` | N/A | |
