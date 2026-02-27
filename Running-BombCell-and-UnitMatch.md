# Running BombCell and UnitMatch

BombCell and [UnitMatch](https://github.com/EnnyvanBeest/UnitMatch) are designed to work together seamlessly. BombCell extracts quality metrics and raw waveforms that UnitMatch uses for cross-session unit tracking.

---

## Overview

The typical workflow is:

1. **Run BombCell** on each recording session to extract quality metrics and raw waveforms
2. **Run UnitMatch** using the BombCell outputs to track units across sessions

BombCell creates a `RawWaveforms/` folder in each Kilosort output directory containing the waveform data that UnitMatch requires.

---

## Python Workflow

### Step 1: Run BombCell with UnitMatch-optimized parameters

Use `get_unit_match_parameters()` instead of `get_default_parameters()` to automatically configure BombCell for UnitMatch:

```python
import bombcell as bc

# For each recording session:
kilosort_path = '/path/to/session1/kilosort'
raw_file = '/path/to/session1/raw_data.ap.bin'
meta_file = '/path/to/session1/raw_data.ap.meta'

# Get UnitMatch-optimized parameters
param = bc.get_unit_match_parameters(
    kilosort_path=kilosort_path,
    raw_file=raw_file,
    meta_file=meta_file,
    kilosort_version=4
)

# Run BombCell
quality_metrics, param, unit_type, unit_type_string = bc.run_bombcell(
    ks_dir=kilosort_path,
    save_path=kilosort_path,  # Save in Kilosort folder for UnitMatch
    param=param
)
```

#### What `get_unit_match_parameters()` changes:

| Parameter | Default | UnitMatch |
|-----------|---------|-----------|
| `nRawSpikesToExtract` | 100 | 1000 |
| `saveMultipleRaw` | False | True |
| `decompress_data` | False | True |
| `detrendForUnitMatch` | False | False |

The key difference is `saveMultipleRaw=True`, which saves individual raw waveforms in `RawWaveforms/Unit{ID}_RawSpikes.npy` files that UnitMatch reads.

### Step 2: Run UnitMatch

After running BombCell on all sessions:

```python
import UnitMatchPy as um
import numpy as np

# Define paths to all sessions
session_paths = [
    '/path/to/session1/kilosort',
    '/path/to/session2/kilosort',
    '/path/to/session3/kilosort',
]

# Load waveforms from BombCell outputs
waveforms = []
for path in session_paths:
    raw_waveforms = np.load(f'{path}/RawWaveforms/templates._bc_rawWaveforms.npy')
    waveforms.append(raw_waveforms)

# Set up UnitMatch parameters
param = um.get_default_param()
param['kilosort_dirs'] = session_paths

# Load cluster info
clus_info = um.load_cluster_info(session_paths)

# Load channel positions
channel_pos = um.load_channel_positions(session_paths)

# Extract waveform parameters
waveform_array = np.concatenate(waveforms, axis=0)
extracted_props = um.extract_parameters(waveform_array, channel_pos, clus_info, param)

# Calculate matching scores
session_switch = um.get_session_switch(clus_info)
within_session = um.get_within_session(clus_info)

total_score, candidate_pairs, scores, predictors = um.extract_metric_scores(
    extracted_props, session_switch, within_session, param
)

# Run probability model
prob_matrix = um.run_probability_model(total_score, candidate_pairs, param)

# Assign unique IDs to matched units
unique_ids = um.assign_unique_id(prob_matrix, clus_info, param)
```

### Step 3: Explore matches with the GUI

```python
# Launch UnitMatch GUI for manual curation
um.launch_gui(session_paths, prob_matrix, clus_info)
```

---

## MATLAB Workflow

### Step 1: Run BombCell

```matlab
% Set paths
ephysKilosortPath = 'path/to/kilosort';
ephysRawPath = 'path/to/raw.ap.bin';
ephysMetaPath = 'path/to/raw.ap.meta';

% Get parameters optimized for UnitMatch
param = bc.qm.qualityParamValues(ephysMetaPath, ephysRawPath, ephysKilosortPath);
param.nRawSpikesToExtract = 1000;  % Extract more spikes for UnitMatch
param.saveMultipleRaw = true;       % Save individual raw waveforms

% Load ephys data
[spikeTimes_samples, spikeTemplates, templateWaveforms, templateAmplitudes, ...
    pcFeatures, pcFeatureIdx, channelPositions] = bc.load.loadEphysData(ephysKilosortPath);

% Run BombCell
[qMetric, unitType] = bc.qm.runAllQualityMetrics(param, spikeTimes_samples, ...
    spikeTemplates, templateWaveforms, templateAmplitudes, pcFeatures, ...
    pcFeatureIdx, channelPositions, ephysKilosortPath);
```

### Step 2: Run UnitMatch

```matlab
% Set up paths for all sessions
KilosortPaths = {
    'path/to/session1/kilosort';
    'path/to/session2/kilosort';
    'path/to/session3/kilosort'
};

% Get default parameters
UMparam = DefaultParametersUnitMatch;
UMparam.KSDir = KilosortPaths;

% Run UnitMatch
[UniqueIDConversion, MatchTable] = UnitMatch(UMparam);
```

---

## Output Files

### BombCell creates (for UnitMatch):

| File | Description |
|------|-------------|
| `RawWaveforms/templates._bc_rawWaveforms.npy` | Average raw waveforms (n_units x spike_width x n_channels x 2) |
| `RawWaveforms/Unit{ID}_RawSpikes.npy` | Individual raw spikes per unit (when `saveMultipleRaw=True`) |
| `templates._bc_qMetrics.parquet` | Quality metrics for filtering units |

### UnitMatch creates:

| File | Description |
|------|-------------|
| `UnitMatch/MatchTable.csv` | Pairwise matching probabilities |
| `UnitMatch/UniqueIDConversion.mat/.npy` | Mapping of cluster IDs to unique tracked IDs |
| `probability_templates.npy` | Within-session probability matrix (for Phy plugin) |

---

## Tips

### Filtering units before UnitMatch

Use BombCell's quality metrics to filter units before running UnitMatch:

```python
# Only include good units in UnitMatch
good_mask = unit_type_string == 'GOOD'
good_cluster_ids = param['unique_templates'][good_mask]
```

### Memory considerations

- For long recordings, consider reducing `nRawSpikesToExtract` if you encounter memory issues
- Use `good_units_only=True` in UnitMatch to reduce computation time

### Phy integration

UnitMatch generates a `probability_templates.npy` file that can replace Phy's built-in similarity view. See the [UnitMatch Phy plugin](https://github.com/EnnyvanBeest/UnitMatch#phy-plugin) documentation.

---

## Troubleshooting

### "RawWaveforms folder not found"

Ensure BombCell ran with `extractRaw=True` (default) and completed successfully. Check for:
- `RawWaveforms/templates._bc_rawWaveforms.npy`
- `RawWaveforms/templates._bc_rawWaveformPeakChannels.npy`

### Mismatched unit counts

If UnitMatch reports different unit counts than expected:
1. Check that BombCell ran on all sessions
2. Verify cluster IDs match between `spike_clusters.npy` and BombCell outputs
3. Ensure you're using the same Kilosort output (not re-running Kilosort between BombCell and UnitMatch)

### Memory errors during waveform extraction

Reduce `nRawSpikesToExtract` in the parameters:

```python
param["nRawSpikesToExtract"] = 500  # Reduce from 1000
```
