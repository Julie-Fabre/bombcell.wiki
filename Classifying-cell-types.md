# Classifying Cell Types

BombCell can classify neurons based on their electrophysiological properties. Classification is available for striatum and cortex, based on established criteria from the literature.

---

## Supported Brain Regions

| Region | Cell Types | Reference |
|--------|------------|-----------|
| **Striatum** | MSN, FSI, TAN, UIN | [Peters et al., Nature 2021](https://www.nature.com/articles/s41586-020-03166-8) |
| **Cortex** | Narrow-spiking, Wide-spiking | [Peters et al., Cell Reports 2022](https://www.cell.com/cell-reports/fulltext/S2211-1247(22)01337-7) |

---

## Classification Criteria

### Striatum

| Cell Type | Criteria |
|-----------|----------|
| **MSN** (Medium Spiny Neuron) | Waveform duration > 400 μs AND post-spike suppression < 40 ms |
| **FSI** (Fast-Spiking Interneuron) | Waveform duration ≤ 400 μs AND proportion long ISI ≤ 0.1 |
| **TAN** (Tonically Active Neuron) | Waveform duration > 400 μs AND post-spike suppression ≥ 40 ms |
| **UIN** (Unidentified Interneuron) | Waveform duration ≤ 400 μs AND proportion long ISI > 0.1 |

### Cortex

| Cell Type | Criteria |
|-----------|----------|
| **Narrow-spiking** | Waveform duration ≤ 400 μs |
| **Wide-spiking** | Waveform duration > 400 μs |

---

## Python Usage

### Step 1: Run Quality Metrics and Ephys Properties

```python
import bombcell as bc
from bombcell.ephys_properties import run_all_ephys_properties

kilosort_path = '/path/to/kilosort/output'
save_path = '/path/to/save/results'

# Run quality metrics
param = bc.get_default_parameters(kilosort_path, raw_file, meta_file)
quality_metrics, param, unit_type, unit_type_string = bc.run_bombcell(
    ks_dir=kilosort_path,
    save_path=save_path,
    param=param
)

# Run ephys properties
ephys_properties, ephys_param = run_all_ephys_properties(
    kilosort_path,
    param=param,
    save_path=save_path
)
```

### Step 2: Classify Cells

```python
from bombcell.classification import (
    classify_striatum_cells,
    classify_cortex_cells,
    classify_and_plot_brain_region
)

# Option 1: Classify and generate plots automatically
cell_types = classify_and_plot_brain_region(
    ephys_properties,
    ephys_param,
    brain_region='striatum'  # or 'cortex'
)

# Option 2: Classify without plotting
cell_types = classify_striatum_cells(ephys_properties, ephys_param)
# or
cell_types = classify_cortex_cells(ephys_properties, ephys_param)
```

### Step 3: Visualize Classification

```python
from bombcell.classification import plot_striatum_classification, plot_cortex_classification

# Striatum: 3D plot (waveform duration x post-spike suppression x prop long ISI)
plot_striatum_classification(ephys_properties, cell_types)

# Cortex: 2D plot (waveform duration x firing rate)
plot_cortex_classification(ephys_properties, cell_types)
```

---

## MATLAB Usage

```matlab
% Run quality metrics first
[qMetric, unitType] = bc.qm.runAllQualityMetrics(param, spikeTimes_samples, ...
    spikeTemplates, templateWaveforms, templateAmplitudes, pcFeatures, ...
    pcFeatureIdx, channelPositions, savePath);

% Run ephys properties and classify
% For striatum:
[ephysProperties, unitClassif] = bc.ep.ephysPropertiesPipeline(ephysKilosortPath, savePath, false, 'striatum');

% For cortex:
[ephysProperties, unitClassif] = bc.ep.ephysPropertiesPipeline(ephysKilosortPath, savePath, false, 'cortex');
```

---

## Classification Parameters

You can customize the classification thresholds:

```python
# Default thresholds (can be modified in ephys_param)
ephys_param = {
    # Striatum thresholds
    'templateDuration_CP_threshold': 400,    # μs - separates narrow/wide waveforms
    'postSpikeSup_CP_threshold': 40,         # ms - separates MSN/TAN
    'propISI_CP_threshold': 0.1,             # proportion - separates FSI/UIN

    # Cortex thresholds
    'templateDuration_Ctx_threshold': 400,   # μs - separates narrow/wide-spiking
}
```

---

## Output

The classification functions return a list of cell type labels:

```python
# Example output
cell_types = ['MSN', 'FSI', 'MSN', 'TAN', 'Unknown', 'MSN', ...]

# Count each type
from collections import Counter
counts = Counter(cell_types)
print(counts)
# Counter({'MSN': 45, 'FSI': 12, 'TAN': 8, 'UIN': 3, 'Unknown': 2})
```

Units are classified as `'Unknown'` if:
- Required ephys properties could not be computed (e.g., too few spikes)
- Property values are NaN

---

## Tips

### Filter to Good Units First

For cleaner classification, consider filtering to good units before classification:

```python
import numpy as np

# Get good unit indices
good_mask = unit_type_string == 'GOOD'
good_indices = np.where(good_mask)[0]

# Filter ephys properties to good units only
good_ephys_props = [ephys_properties[i] for i in good_indices]

# Classify
cell_types = classify_striatum_cells(good_ephys_props, ephys_param)
```

### Combine with Quality Metrics

You can add cell type labels to your quality metrics output:

```python
import pandas as pd

# Add cell types to quality metrics DataFrame
quality_metrics['cell_type'] = cell_types

# Save combined results
quality_metrics.to_parquet(save_path + '/combined_metrics.parquet')
```

---

## Visualization Examples

### Striatum Classification Plot

The 3D plot shows:
- X-axis: Waveform duration (μs)
- Y-axis: Post-spike suppression (ms)
- Z-axis: Proportion of long ISIs

Each point represents a unit, colored by cell type (MSN=blue, FSI=red, TAN=green, UIN=orange).

### Cortex Classification Plot

The 2D plot shows:
- X-axis: Waveform duration (μs)
- Y-axis: Firing rate (Hz)

The 400 μs threshold line separates narrow-spiking (left) from wide-spiking (right) units.
