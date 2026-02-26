## Compatibility with Phy

Bombcell integrates with [Phy](https://phy.readthedocs.io/en/latest/) by saving quality metrics as TSV files that Phy automatically loads and displays in the Cluster view.

---

## Enabling Phy integration

### Python

```python
# These are enabled by default
param["saveAsTSV"] = True          # Save quality metrics as TSV files
param["unit_type_for_phy"] = True  # Save unit classifications for Phy
```

### MATLAB

```matlab
param.saveAsTSV = 1;
```

---

## What gets saved

When `saveAsTSV` is enabled, Bombcell saves TSV files **directly to your Kilosort directory** (where Phy expects them):

| File | Description |
| --- | --- |
| `cluster_bc_unitType.tsv` | Unit classification (GOOD, MUA, NOISE, NON-SOMA) |
| `cluster_nPeaks.tsv` | Number of waveform peaks |
| `cluster_nTroughs.tsv` | Number of waveform troughs |
| `cluster_waveformDuration_peakTrough.tsv` | Waveform duration (µs) |
| `cluster_spatialDecaySlope.tsv` | Spatial decay slope |
| `cluster_fractionRPVs_estimatedTauR.tsv` | Fraction of refractory period violations |
| `cluster_percentageSpikesMissing_gaussian.tsv` | Percentage of spikes missing |
| `cluster_presenceRatio.tsv` | Presence ratio |
| `cluster_rawAmplitude.tsv` | Raw waveform amplitude (µV) |
| `cluster_signalToNoiseRatio.tsv` | Signal-to-noise ratio |
| ... | (one file per quality metric) |

---

## Using quality metrics in Phy

Once Bombcell has run, simply open Phy as usual:

```bash
phy template-gui /path/to/kilosort/params.py
```

The quality metrics will appear as columns in the Cluster view:

![Phy cluster view with Bombcell metrics](https://github.com/Julie-Fabre/bombcell/assets/29582008/42dd14ce-1d07-4743-8a34-d7604edc5c99)

---

## Tips

**Declutter the Cluster view:**
The Cluster view can get crowded with many columns. To remove columns you don't use, check out the [phyPlugins](https://github.com/Julie-Fabre/phyPlugins) - in particular the `removeColumnsPlugin`.

**Phy rounds small values:**
Phy rounds values below 0.01 in the display. For metrics with small values (like `fractionRPVs`), you may want to mentally account for this or check the raw TSV file for precise values.

**Split/merged units:**
Quality metrics are pre-computed, so any units you split or merge in Phy will not have updated quality metrics. You would need to re-run Bombcell after manual curation to update the metrics.

---

## File location

TSV files are saved to the **Kilosort directory** (not the Bombcell output directory) because Phy only looks for TSV files in the same directory as the Kilosort output.

```
/path/to/kilosort/
├── params.py
├── spike_times.npy
├── spike_clusters.npy
├── ...
├── cluster_bc_unitType.tsv      # ← Bombcell adds these
├── cluster_nPeaks.tsv
├── cluster_fractionRPVs_estimatedTauR.tsv
└── ...
```

The main Bombcell outputs (parquet files, raw waveforms) are saved separately in the `save_path` directory you specify.
