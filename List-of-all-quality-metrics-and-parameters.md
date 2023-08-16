Here is a list of all the quality metrics, and associated parameters, that bombcell can compute : 

| Brief description                             | Quality metric field  | Calculated           | Associated parameter | Associated classification parameter | Not meeting classification parameter labels unit as |
| --------------------------------------------- | --------------------- | -------------------- | -------------------- |----------------------------- |-- |
| Number of waveform peaks                      | `nPeaks`            | Always               | N/A                  | `param.maxNPeaks`| Noise |
| Number of waveform troughs                    | `nTroughs`          | Always               | N/A                  | `param.maxNTroughs`| Noise |
| Waveform peak-to-trough duration      | `waveformDuration_peakTrough` | Always        | N/A  | `param.maxWvDuration` and `param.minWvDuration`| Noise |
| Waveform spatial decay slope                  | `spatialDecaySlope`   | Always               | N/A             | `param.minSpatialDecaySlope` | Noise |
| Waveform baseline flatness                | `waveformBaselineFlatness`| Always               | `param.waveformBaselineWindowStart`, `param.waveformBaselineWindowStop` and `param.minThreshDetectPeaksTroughs` | `param.maxWvBaselineFraction` | Noise |
| Main waveform peak precedes trough            | `isSomatic`           | Always               | N/A                  | `param.somatic` | Non-somatic |
| Main waveform peak is larger than trough      | `isSomatic`           | Always               | N/A                  | `param.somatic` | Non-somatic |
| Number of spikes                              | `nSpikes`     | Always               | N/A                  | `param.minNumSpikes` | MUA (Multi-unit) |
| Percentage of spikes below detection threshold| `percentageSpikesMissing_gaussian`   | Always               | N/A          | `param.maxPercSpikesMissing`|  MUA (Multi-unit) |
| Fraction of refractory period violations      | `fractionRPVs_estimatedTauR` | Always               | `param.tauR_valuesMin`,   `param.tauR_valuesStep` , `param.tauR_valuesMax`  and `param.tauC`               | `param.maxRPVviolations` |  MUA (Multi-unit) |
| Drift estimate                                | `maxDriftEstimate`           | Always               | N/A                  | `param.maxDrift` |  MUA (Multi-unit) |
| Presence ratio                                | `presenceRatio`           | Always            | `param.presenceRatioBinSize`               | `param.minPresenceRatio` |  MUA (Multi-unit) |
| Mean raw waveform amplitude                   | `rawAmplitude`            | if `param.extractRaw` is true | `param.nRawSpikesToExtract` and `param.spikeWidth` | `param.max` |  MUA (Multi-unit) |
| Signal-to-noise ratio                         | `signalToNoiseRatio`           | `param.waveformBaselineNoiseWindow`              | if `param.computeDrift` is true| `param.minSNR` |  MUA (Multi-unit) |
| Isolation distance                            | `isoD`            | if `param.computeDistanceMetrics` is true| `param.nChannelsIsoDist` | `param.isoDmin` |  MUA (Multi-unit) |
| L-ratio                                       | `Lratio`           | if `param.computeDistanceMetrics` is true| `param.nChannelsIsoDist` | `param.lratioMax` |  MUA (Multi-unit) |
| Silhouette score                              | `silhouetteScore`           | if `param.computeDistanceMetrics` is true | `param.nChannelsIsoDist` | `param.ssMin` |  MUA (Multi-unit) |