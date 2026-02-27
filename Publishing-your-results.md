# Publishing Your Results

BombCell provides tools to generate publication-ready methods text and supplementary figures. This ensures reproducibility and makes it easy to report exactly what quality control criteria you used.

---

## Generating a Methods Section

BombCell can automatically generate a methods paragraph with appropriate citations based on the exact parameters you used.

### Python

```python
from bombcell.methods_text import generate_methods_text, print_methods_text, save_methods_text
from bombcell.loading_utils import load_saved_metrics

# Load your saved BombCell results
save_path = '/path/to/bombcell/output'
param, quality_metrics = load_saved_metrics(save_path)

# Option 1: Print to console
print_methods_text(param, quality_metrics, citation_style="inline")

# Option 2: Get as strings for further processing
methods_text, references, bibtex_entries = generate_methods_text(
    param,
    quality_metrics,
    citation_style="inline"  # or "numbered" for [1], [2] style
)
print(methods_text)

# Option 3: Save to file (creates .txt and .bib files)
save_methods_text(param, '/path/to/methods_section.txt', quality_metrics)
```

### Example Output

The generated methods text adapts to your specific parameters. For example:

> Automated spike sorting quality control was performed using BombCell (Fabre et al., 2023). Each unit was sequentially evaluated and classified as noise, non-somatic, multi-unit activity (MUA), and good single units, based on the quality metrics described below.
>
> Noise and non-somatic quality metrics were derived from each unit's template waveform on its peak channel...
>
> The fraction of refractory period violations was estimated using the method of Hill et al. (2011), with a refractory period of 2.0 ms and a censored period of 0.1 ms; units exceeding 10% violations were classified as MUA...

The output includes:
- **Methods paragraph** with inline citations
- **References list** formatted for your bibliography
- **BibTeX entries** for easy citation management

### Citation Styles

```python
# Author-year style: (Fabre et al., 2023)
generate_methods_text(param, citation_style="inline")

# Numbered style: [1], [2], [3]
generate_methods_text(param, citation_style="numbered")
```

---

## Generating Supplementary Figures

BombCell can generate publication-quality figures summarizing your quality metrics.

### Summary Plots

```python
import bombcell as bc
from bombcell.plot_functions import plot_summary_data

# Run BombCell with plotting enabled
param = bc.get_default_parameters(kilosort_path, raw_file, meta_file)
param["plotGlobal"] = True
param["savePlots"] = True
param["plotsSaveDir"] = "/path/to/figures"

quality_metrics, param, unit_type, unit_type_string = bc.run_bombcell(
    ks_dir=kilosort_path,
    save_path=save_path,
    param=param
)

# Or generate plots from saved results
from bombcell.loading_utils import load_saved_metrics, load_ephys_data

param, quality_metrics = load_saved_metrics(save_path)
_, _, template_waveforms, _, _, _, _ = load_ephys_data(kilosort_path)

# Get figures as objects for further customization
figures = plot_summary_data(
    quality_metrics,
    template_waveforms,
    unit_type,
    unit_type_string,
    param,
    return_figures=True
)

# Access individual figures
fig_waveforms = figures['waveforms_overlay']
fig_upset_list = figures['upset_plots']
fig_histograms = figures['histograms']

# Customize and save at higher resolution
fig_histograms.savefig('/path/to/figure_S1.pdf', dpi=600, bbox_inches='tight')
```

### Generated Figures

| Figure | Description | Use in Paper |
|--------|-------------|--------------|
| `waveforms_overlay.png` | Overlaid waveforms by unit type | Supplementary figure showing waveform characteristics |
| `upset_plot_noise.png` | Upset plot for noise classification | Shows which metrics flagged units as noise |
| `upset_plot_mua.png` | Upset plot for MUA classification | Shows which metrics flagged units as MUA |
| `upset_plot_non_soma.png` | Upset plot for non-somatic classification | Shows which metrics flagged non-somatic units |
| `quality_metrics_histograms.png` | Histograms of all quality metrics | Overview of quality metric distributions |

### Individual Metric Plots

```python
from bombcell.plot_functions import generate_histogram, generate_waveform_overlay
import matplotlib.pyplot as plt

# Create a custom figure with specific metrics
fig, axes = plt.subplots(2, 3, figsize=(12, 8))

# Plot specific metrics
metrics_to_plot = ['fractionRPVs', 'percentageSpikesMissing', 'rawAmplitude',
                   'signalToNoiseRatio', 'presenceRatio', 'nSpikes']

for ax, metric in zip(axes.flat, metrics_to_plot):
    generate_histogram(metric, quality_metrics, param, ax=ax)

plt.tight_layout()
plt.savefig('/path/to/custom_figure.pdf', dpi=600)
```

---

## Reporting Unit Counts

Include unit classification counts in your results:

```python
import numpy as np

# Count units by type
unit_counts = {}
for label in np.unique(unit_type_string):
    unit_counts[label] = np.sum(unit_type_string == label)

print(f"Total units: {len(unit_type_string)}")
for label, count in unit_counts.items():
    print(f"  {label}: {count} ({100*count/len(unit_type_string):.1f}%)")
```

Example output:
```
Total units: 847
  GOOD: 312 (36.8%)
  MUA: 198 (23.4%)
  NOISE: 287 (33.9%)
  NON-SOMA: 50 (5.9%)
```

---

## Recommended Reporting Checklist

When publishing with BombCell, include:

- [ ] BombCell version used
- [ ] Key parameter values (thresholds for each metric)
- [ ] Unit counts per category
- [ ] Citation to BombCell

### Minimal Methods Text

If the auto-generated text is too detailed, here's a minimal version:

> Spike sorting quality control was performed using BombCell (Fabre et al., 2023). Units were classified as good single units, multi-unit activity (MUA), non-somatic, or noise based on waveform features (number of peaks/troughs, duration, spatial decay), refractory period violations, amplitude, signal-to-noise ratio, and presence ratio. Of N total units, X were classified as good single units and included in subsequent analyses.

### Citation

```bibtex
@misc{fabre2023bombcell,
  author = {Fabre, Julie M. J. and van Beest, Enny H. and Peters, Andrew J. and Carandini, Matteo and Harris, Kenneth D.},
  title = {Bombcell: automated curation and cell classification of spike-sorted electrophysiology data},
  year = {2023},
  publisher = {Zenodo},
  doi = {10.5281/zenodo.8172821},
  url = {https://doi.org/10.5281/zenodo.8172821}
}
```

---

## Reproducing Your Analysis

To ensure others can reproduce your quality control:

1. **Save your parameters**
   ```python
   # Parameters are automatically saved with results
   # Find them in: _bc_parameters._bc_qMetrics.parquet
   ```

2. **Share your parameter file** as supplementary material or in a code repository

3. **Document any custom thresholds** you used

4. **Include the BombCell version**
   ```python
   import bombcell
   print(bombcell.__version__)
   ```
