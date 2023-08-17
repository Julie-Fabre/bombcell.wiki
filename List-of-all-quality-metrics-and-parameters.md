Here is a list of all the quality metrics, and associated parameters, that bombcell can compute : 

| Brief description                             | Quality metric field  | Calculated           | Associated parameter | Associated classification parameter | Not meeting classification parameter labels unit as |
| --------------------------------------------- | --------------------- | -------------------- | -------------------- |----------------------------- |-- |
| Number of waveform peaks                      | `nPeaks`            | Always               | N/A                  | `param.` `maxNPeaks`| Noise |
| Number of waveform troughs                    | `nTroughs`          | Always               | N/A                  | `param.` `maxNTroughs`| Noise |
| Waveform peak-to-trough duration      | `waveformDuration` `_peakTrough` | Always        | N/A | Yes (see below) | N/A| Noise |
| Waveform spatial decay slope                  | `spatialDecaySlope`   | Always               | Yes (see below) | `param.` `minSpatialDecaySlope` | Noise |
| Waveform baseline flatness                | `waveformBaselineFlatness`| Always               | Yes (see below)  | `param.` `maxWvBaselineFraction` | Noise |
| Main waveform peak precedes trough            | `isSomatic`           | Always               | N/A                  | `param.` `somatic` | Non-somatic |
| Main waveform peak is larger than trough      | `isSomatic`           | Always               | N/A                  | `param.` `somatic` | Non-somatic |
| Number of spikes                              | `nSpikes`     | Always               | N/A                  | `param.` `minNumSpikes` | MUA (Multi-unit) |
| Percentage of spikes below detection threshold| `percentageSpikesMissing` `_gaussian`   | Always               | N/A          | `param.` `maxPercSpikesMissing`|  MUA (Multi-unit) |
| Fraction of refractory period violations      | `fractionRPVs` `_estimatedTauR` | Always               | Yes (see below) | `param.` `maxRPVviolations` |  MUA (Multi-unit) |
| Drift estimate                                | `maxDriftEstimate`           | Always               | N/A                  | `param.` `maxDrift` |  MUA (Multi-unit) |
| Presence ratio                                | `presenceRatio`           | Always            | Yes (see below) | `param.` `minPresenceRatio` |  MUA (Multi-unit) |
| Mean raw waveform amplitude                   | `rawAmplitude`            | if `param.extractRaw`  |Yes (see below)|  `param.` `minAmplitude` |  MUA (Multi-unit) |
| Signal-to-noise ratio                         | `signalToNoiseRatio`           | if `param.computeDrift`|Yes (see below)|  `param.` `minSNR` |  MUA (Multi-unit) |
| Isolation distance                            | `isoD`            | if `param.` `computeDistanceMetrics` | Yes (see below) | `param.` `isoDmin` |  MUA (Multi-unit) |
| L-ratio                                       | `Lratio`           | if `param.` `computeDistanceMetrics`| Yes (see below) | `param.` `lratioMax` |  MUA (Multi-unit) |
| Silhouette score                              | `silhouetteScore`           | if `param.` `computeDistanceMetrics` | Yes (see below) | `param` `.ssMin` |  MUA (Multi-unit) |