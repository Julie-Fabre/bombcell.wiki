# Guide to BombCell's Ephys Properties

Beyond quality metrics, BombCell can compute electrophysiological properties for each unit. These properties are useful for characterizing neurons and classifying cell types.

---

## Overview

BombCell computes properties in four categories:

| Category | Properties |
|----------|------------|
| **Spike-timing** | Fano factor, mean/max/min firing rate |
| **ISI-based** | Proportion long ISI (>2s), ISI skewness, CV, CV2 |
| **ACG-based** | Post-spike suppression, tau rise, tau decay |
| **Waveform-based** | Peak-to-trough duration, half-width, peak/trough ratio, number of peaks/troughs |

---

## Running Ephys Properties

### Python

```python
import bombcell as bc
from bombcell.ephys_properties import run_all_ephys_properties, get_ephys_parameters
from bombcell.classification import classify_striatum_cells, classify_cortex_cells

# Path to your Kilosort output
kilosort_path = '/path/to/kilosort/output'
save_path = '/path/to/save/results'

# Option 1: Run with quality metrics parameters (recommended)
param = bc.get_default_parameters(kilosort_path)
ephys_properties, ephys_param = run_all_ephys_properties(
    kilosort_path,
    param=param,
    save_path=save_path
)

# Option 2: Run standalone with ephys-specific parameters
ephys_param = get_ephys_parameters(kilosort_path)
ephys_properties, ephys_param = run_all_ephys_properties(
    kilosort_path,
    param=None,  # Will use ephys_param defaults
    save_path=save_path
)
```

### MATLAB

```matlab
% Run after quality metrics
ephysKilosortPath = 'path/to/kilosort';
savePath = 'path/to/save';

% Get ephys parameters
paramEP = bc.ep.ephysPropValues();

% Run all ephys properties
[ephysProperties, unitClassif] = bc.ep.ephysPropertiesPipeline(ephysKilosortPath, savePath, false, 'striatum');
```

---

## Computed Properties

### Spike-timing Properties

| Property | Description | Units |
|----------|-------------|-------|
| `firing_rate_mean` | Mean firing rate across recording | Hz |
| `firing_rate_std` | Standard deviation of firing rate | Hz |
| `fano_factor` | Variance/mean of spike counts (measure of variability) | - |
| `max_firing_rate` | 95th percentile of binned firing rate | Hz |
| `min_firing_rate` | 5th percentile of binned firing rate | Hz |

### ISI-based Properties

| Property | Description | Units |
|----------|-------------|-------|
| `prop_long_isi` / `propLongISI` | Proportion of inter-spike intervals > 2 seconds | - |
| `isi_cv` / `cv` | Coefficient of variation of ISIs (std/mean) | - |
| `isi_cv2` / `cv2` | Local coefficient of variation (more robust to rate changes) | - |
| `isi_skewness` | Skewness of ISI distribution | - |

### ACG-based Properties

| Property | Description | Units |
|----------|-------------|-------|
| `postSpikeSuppression` | Ratio of minimum ACG to baseline (0-10ms vs 50ms+) | - |
| `postSpikeSuppression_ms` | Time until ACG recovers to baseline | ms |
| `acg_tau_rise` | Time constant of ACG rise | ms |
| `acg_tau_decay` | Time constant of ACG decay | ms |

### Waveform-based Properties

| Property | Description | Units |
|----------|-------------|-------|
| `waveform_duration_peak_trough` / `waveformDuration_peakTrough_us` | Peak-to-trough duration | μs |
| `waveform_half_width` | Half-width at half-maximum | ms |
| `peak_to_trough_ratio` | Ratio of peak amplitude to trough amplitude | - |
| `n_peaks` | Number of peaks in waveform | - |
| `n_troughs` | Number of troughs in waveform | - |

---

## Parameters

Key parameters for ephys property computation:

```python
ephys_param = {
    # ACG parameters
    'ACGbinSize': 0.001,      # 1ms bins
    'ACGduration': 1.0,       # 1 second total duration

    # Long ISI threshold
    'longISI': 2.0,           # ISIs > 2s are considered "long"

    # Waveform parameters
    'minThreshDetectPeaksTroughs': 0.2,  # Peak detection threshold

    # Analysis parameters
    'min_spikes_for_stats': 100,  # Minimum spikes for analysis
    'fr_bin_size': 1.0,           # Bin size for firing rate (seconds)

    # Memory management
    'max_spikes_acg': 8000,       # Max spikes for ACG computation
}
```

---

## Output Files

Ephys properties are saved in:

| File | Description |
|------|-------------|
| `templates._bc_ephysProperties.parquet` | All computed properties per unit |
| `_bc_ephysParameters.parquet` | Parameters used for computation |

### Loading Saved Results

```python
from bombcell.ephys_properties import load_ephys_properties

ephys_properties, param = load_ephys_properties(save_path)

# ephys_properties is a DataFrame with one row per unit
print(ephys_properties.columns)
```

---

## Cell Type Classification

After computing ephys properties, you can classify cells by brain region. See [Classifying cell types](Classifying-cell-types) for details.

### Quick Example

```python
from bombcell.classification import classify_striatum_cells, classify_cortex_cells, classify_and_plot_brain_region

# Option 1: Classify and plot in one call
cell_types = classify_and_plot_brain_region(ephys_properties, ephys_param, 'striatum')

# Option 2: Classify only
cell_types = classify_striatum_cells(ephys_properties, ephys_param)
# or
cell_types = classify_cortex_cells(ephys_properties, ephys_param)
```

---

## Typical Workflow

```python
import bombcell as bc
from bombcell.ephys_properties import run_all_ephys_properties
from bombcell.classification import classify_and_plot_brain_region

# 1. Run quality metrics first
param = bc.get_default_parameters(kilosort_path, raw_file, meta_file)
quality_metrics, param, unit_type, unit_type_string = bc.run_bombcell(
    ks_dir=kilosort_path,
    save_path=save_path,
    param=param
)

# 2. Filter to good units only (optional but recommended)
good_mask = unit_type_string == 'GOOD'
good_unit_ids = param['unique_templates'][good_mask]

# 3. Run ephys properties
ephys_properties, ephys_param = run_all_ephys_properties(
    kilosort_path,
    param=param,
    save_path=save_path
)

# 4. Classify cell types (if you know the brain region)
cell_types = classify_and_plot_brain_region(
    ephys_properties,
    ephys_param,
    brain_region='striatum'  # or 'cortex'
)

# 5. Print summary
print(f"Classified {len(cell_types)} units")
for ct in set(cell_types):
    n = cell_types.count(ct)
    print(f"  {ct}: {n} ({100*n/len(cell_types):.1f}%)")
```

---

## References

The cell classification criteria are based on:

- **Striatum**: [Peters et al., Nature 2021](https://www.nature.com/articles/s41586-020-03166-8) - Classifies MSN, FSI, TAN, and UIN
- **Cortex**: [Peters et al., Cell Reports 2022](https://www.cell.com/cell-reports/fulltext/S2211-1247(22)01337-7) - Classifies narrow-spiking vs wide-spiking
