## Bombcell GUI Guide

The Bombcell GUI allows you to interactively explore units and their quality metrics, manually classify units, and fine-tune classification thresholds.

---

## Python GUI

### Launching the GUI

```python
import bombcell as bc

# Option 1: Quick launch from kilosort path (auto-loads everything)
gui = bc.unit_quality_gui(ks_dir='/path/to/kilosort/output', save_path='/path/to/bombcell/output')

# Option 2: After running bombcell
quality_metrics, param, unit_type, unit_type_string = bc.run_bombcell(ks_dir, save_path, param)
gui = bc.unit_quality_gui(ks_dir, quality_metrics=quality_metrics, unit_types=unit_type,
                          param=param, save_path=save_path)

# Option 3: With pre-computed data for faster loading
gui_data = bc.precompute_gui_data(ephys_data, quality_metrics, param, save_path)
gui = bc.InteractiveUnitQualityGUI(ephys_data, quality_metrics, param=param,
                                    gui_data=gui_data, save_path=save_path)
```

> **Note:** The Python GUI requires `ipywidgets` and runs in Jupyter notebooks. Install with `pip install ipywidgets`.

---

### Manual classification system

The Python GUI includes a **manual classification system** that is separate from BombCell's automatic classifications. This allows you to:

1. **Manually classify units** as Noise, Good, MUA, or Non-somatic
2. **Compare your classifications** with BombCell's automatic results
3. **Get parameter suggestions** to improve BombCell's thresholds

#### Classifying units

Use the classification buttons in the GUI:
- **Noise** (red) - Classify current unit as noise
- **Good** (green) - Classify current unit as good single unit
- **MUA** (orange) - Classify current unit as multi-unit activity
- **Non-somatic** (blue) - Classify current unit as non-somatic

Manual classifications are **saved automatically** to:
- `manual_unit_classifications.csv` - Your manual labels only
- `manual_vs_bombcell_classifications.csv` - Comparison with BombCell

#### Auto-advance

By default, the GUI automatically advances to the next unit after you classify one. Disable with:

```python
gui = bc.unit_quality_gui(ks_dir, save_path=save_path, auto_advance=False)
```

#### Jump to unclassified

Use the "Next unclassified" button to quickly find units that haven't been manually classified yet.

---

### Navigation

| Button | Action |
| --- | --- |
| ◀ / ▶ | Previous / Next unit |
| ◀ good / good ▶ | Previous / Next good unit |
| ◀ mua / mua ▶ | Previous / Next MUA unit |
| ◀ noise / noise ▶ | Previous / Next noise unit |
| Unit slider | Jump to specific unit index |
| Go to unit # | Jump to specific unit ID |

---

### Comparing manual vs BombCell classifications

After manually classifying some units, you can analyze how well BombCell's automatic classification matches your labels and get suggestions for improving the thresholds.

#### How it works

1. **Load your manual labels** from `manual_unit_classifications.csv`
2. **Load BombCell's classifications** from `cluster_bc_unitType.tsv`
3. **Merge and compare** - For each unit you manually classified, compare your label to BombCell's
4. **Calculate concordance** - What percentage of units do you agree on?
5. **Build confusion matrix** - Which types of disagreements are most common?
6. **Analyze quality metrics** - For units where you disagree, examine what metric values they have
7. **Suggest threshold changes** - Find thresholds that would make BombCell match your labels better

#### Running the analysis

```python
import bombcell as bc

# Simple one-liner analysis
bc.compare_manual_vs_bombcell('/path/to/bombcell/output')
```

This prints:
- **Concordance statistics** - Overall agreement rate
- **Confusion matrix** - BombCell vs Manual classification breakdown
- **Per-class precision** - When BombCell says "Good", how often do you agree?
- **Per-class recall** - Of all units you labeled "Good", how many did BombCell catch?
- **Parameter suggestions** - Threshold adjustments to improve agreement

#### Example output

```
📊 Classification Concordance Analysis
==================================================
Total classified units: 50
Concordant classifications: 42
Overall concordance: 84.0%
==================================================

Confusion Matrix (rows=BombCell, columns=Manual):
manual_type_name   Good  MUA  Noise  All
Bombcell_unit_type
Good                 25    3      0   28
MUA                   2   12      1   15
Noise                 0    0      7    7
All                  27   15      8   50

🔧 Parameter Threshold Suggestions
============================================================
📊 fractionRPVs_estimatedTauR: Current=0.1, Optimal≈0.05
   Good units passing: 25/27 → 27/27
1. maxRPVviolations: 0.1 → 0.05

💡 To apply suggestions:
  1. Load your parameters: param, _, _ = bc.load_bc_results(save_path)
  2. Update param with suggested values (e.g., param['maxRPVviolations'] = 0.05)
  3. Re-run bc.run_bombcell(ks_dir, save_path, param)
```

#### How parameter suggestions work

The suggestion algorithm analyzes disagreements between your manual labels and BombCell's classifications:

1. **Identify disagreements** - Find units where your label differs from BombCell's
2. **For each quality metric**, compare values between:
   - Units you labeled as "Good"
   - Units you labeled as "Noise" or "MUA"
3. **Find optimal thresholds** that would:
   - Keep all your "Good" units classified as good
   - Exclude your "Noise"/"MUA" units
4. **Compare to current thresholds** - Only suggest changes that would improve classification
5. **Report improvement** - Show how many more units would be correctly classified

**Example:** If you labeled 27 units as "Good" but BombCell only classified 25 of them as good (because 2 had RPV > 0.1), the algorithm might suggest lowering `maxRPVviolations` from 0.1 to 0.05, which would capture all 27 of your good units.

**Metrics analyzed:**
- `nSpikes` → `minNumSpikes`
- `presenceRatio` → `minPresenceRatio`
- `fractionRPVs_estimatedTauR` → `maxRPVviolations`
- `percentageSpikesMissing_gaussian` → `maxPercSpikesMissing`
- `nPeaks` → `maxNPeaks`
- `nTroughs` → `maxNTroughs`
- `waveformDuration_peakTrough` → `maxWvDuration`
- `spatialDecaySlope` → `minSpatialDecaySlope`

#### Detailed analysis

For more control, use the individual analysis functions:

```python
from bombcell import (
    load_manual_classifications,
    analyze_classification_concordance,
    suggest_parameter_adjustments,
    analyze_manual_vs_bombcell
)

# Load manual classifications
manual_df = load_manual_classifications(save_path)

# Full analysis with all results
results = analyze_manual_vs_bombcell(save_path, quality_metrics_df, param)

# Access individual components
confusion_matrix = results['confusion_matrix']
suggestions = results['parameter_suggestions']
stats = results['concordance_stats']
```

---

### Applying parameter suggestions

After getting suggestions, update your parameters and re-run BombCell:

```python
import bombcell as bc

# Load existing parameters
param, quality_metrics, _ = bc.load_bc_results(save_path)

# Apply suggestions (example)
param['maxRPVviolations'] = 0.05
param['minAmplitude'] = 30

# Re-run bombcell with updated parameters
quality_metrics, param, unit_type, unit_type_string = bc.run_bombcell(
    ks_dir, save_path, param
)

# Compare again to see improvement
bc.compare_manual_vs_bombcell(save_path)
```

---

### Exporting classifications

Export manual classifications for external analysis:

```python
# From GUI object
gui.export_manual_classifications('/path/to/export')

# Compare statistics
stats = gui.compare_classifications()
print(f"Agreement rate: {stats['agreement_rate']:.1%}")
```

---

## MATLAB GUI

Launch the GUI with:

```matlab
bc.viz.unitQualityGUI_synced(memMapData, ephysData, qMetrics, param, probeLocation, unitType, plotRaw)
```

This opens two synced windows:

1. **Histogram window** - Distribution of all quality metrics with the current unit's position marked
2. **Unit window** - Waveforms, ACG, amplitude over time, and quality metrics for the current unit

### Keyboard shortcuts

| Key | Action |
| --- | --- |
| ← / → | Previous / Next unit |
| g | Next good unit |
| m | Next multi-unit |
| n | Next noise unit |
| a | Next non-somatic unit |
| u | Go to specific unit |
| ↑ / ↓ | Navigate through raw data time |

<img src="https://github.com/user-attachments/assets/c0a2ea76-68a7-45ff-9eea-eb7e4e0e2b6d" width="60%">

---

## GUI views (both Python and MATLAB)

### Unit location view

Plots the depth of each unit on the probe (y-axis) vs log-normalized firing rate (x-axis). Colors indicate classification: green = good, orange = MUA, red = noise. Current unit is circled in black.

<img src="https://github.com/Julie-Fabre/bombcell/blob/main/docs/images/GUI_location.png" height="20%">

### Template waveform view

Template waveform on the peak channel (blue) with detected peaks overlaid.

<img src="https://github.com/Julie-Fabre/bombcell/blob/main/docs/images/GUI_tempwv.png" width="20%">

### Raw waveform view

Mean raw waveforms on the peak channel (blue) with detected peaks overlaid.

<img src="https://github.com/Julie-Fabre/bombcell/blob/main/docs/images/GUI_rawWv.png" width="30%">

### ACG view

Auto-correlogram for the current unit. Horizontal red line = firing rate asymptote. Vertical red line = refractory period.

<img src="https://github.com/Julie-Fabre/bombcell/blob/main/docs/images/GUI_acg.png" width="30%">

### Raw data view

Raw data trace (black) with detected spikes for this unit (blue).

<img src="https://github.com/Julie-Fabre/bombcell/blob/main/docs/images/GUI_raw.png" width="40%">

### Amplitude view

Spike amplitudes over time (black). Currently displayed spikes in blue. ISI violations (< refractory period) in purple.

<img src="https://github.com/Julie-Fabre/bombcell/blob/main/docs/images/GUI_ampli.png" width="60%">

### Histogram panel

Distribution histograms for each quality metric with the current unit's value marked. Colored lines show classification thresholds.

---

## Workflow: Fine-tuning parameters with the GUI

1. **Run BombCell** with default parameters
2. **Open the GUI** and browse through units
3. **Manually classify** a representative sample of units (e.g., 50-100 units)
   - Focus on units where you disagree with BombCell's classification
4. **Run concordance analysis** to compare your labels with BombCell
5. **Apply suggested parameter changes** based on disagreements
6. **Re-run BombCell** with updated parameters
7. **Repeat** until satisfied with classification accuracy
