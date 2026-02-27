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

<img width="1280" height="1225" alt="image" src="https://github.com/user-attachments/assets/ef9649c9-0d6e-49e3-b8fe-8a155e9ee86b" />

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
