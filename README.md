<h1 align="center">GEDAI EEG denoising (raw)</h1>

<p align="center">
  Unsupervised EEG denoising of continuous data by leadfield filtering (the GEDAI method). Non-commercial use only.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.959"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.959-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-PolyForm_Noncommercial_1.0.0-lightgrey.svg" alt="License"></a>
</p>

> **Licence / patent notice.** This app wraps
> [GEDAI](https://github.com/neurotuning/gedai), which is licensed under the
> **PolyForm Noncommercial License 1.0.0** and whose core algorithm is
> **patent pending**. The app as a whole may be used for **non-commercial
> purposes only** (research, education, evaluation). Commercial or proprietary
> use requires a separate licence (including a patent grant) from the GEDAI
> authors (tomas.ros@unige.ch). See `license.txt`.

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Unsupervised EEG denoising of continuous data by leadfield filtering (the GEDAI method). Non-commercial use only.**

Reads a continuous MNE raw `.fif` file (`mne.io.read_raw_fif`) and runs GEDAI (`gedai==0.4.2`, installed at run time) on its EEG channels: segment covariances are contrasted with a template leadfield covariance and the non-brain components are projected out, with a threshold chosen automatically by SENSAI, in broadband (`Gedai`), multiband (`MultibandGedai`) or adaptive (`AdaptiveMultibandGedai`) mode. For EEG channels without standard 10-05 names, the reference covariance is built from the channel positions, using an fsaverage template forward solution (`mne.make_forward_solution`). With the default `output`, non-EEG channels pass through unchanged. The removed signal is saved as a second dataset, an MNE HTML QC report and PNG figures are produced, and `product.json` carries the fit summary. The EEG channels need standard 10-05 names, stored positions or a `montage`; the output is average-referenced.

| | |
|---|---|
| **Inputs** | `neuro/meeg/mne/raw` |
| **Outputs** | `neuro/meeg/mne/raw` ×2 · `generic/image/png` · `report/html` |
| **Container** | `brainlifemeeg/mne-fsaverage:1.12.1` |
| **Resources** | 8 CPUs · 24 GB memory · 4 h walltime |
| **Requires** | run-time `pip install gedai==0.4.2` (network access to PyPI) |
| **Run it** | [doi.org/10.25663/brainlife.app.959](https://doi.org/10.25663/brainlife.app.959) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `mne` | `neuro/meeg/mne/raw` | yes | Continuous raw .fif with EEG channels. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meeg/mne/raw` (tag `gedai`) | Denoised data (`raw.fif`). |
| `out_noise` | `neuro/meeg/mne/raw` (tags `gedai`, `noise`) | The signal GEDAI removed, EEG channels only (`raw.fif`). |
| `out_figs` | `generic/image/png` | QC figures: GEDAI fit, SENSAI subspace similarity, PSD overlay, ENOVA topomap, segment overlay. |
| `out_report` | `report/html` | HTML QC report (`report.html`). |

<details>
<summary><b>Parameters</b> (16)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `mode` | enum | `broadband` | GEDAI variant. Options: `broadband`, `multiband`, `adaptive`. |
| `l_freq` | number | none (no pre-filter) | High-pass (Hz) applied before fitting. Empty/null skips it. |
| `noise_multiplier` | number or string | `3.0` | SENSAI noise weighting; higher keeps more brain signal. A number > 0, or a preset: `auto`, `default`, `standard` (3.0); `auto+`, `aggressive`, `more` (1.5); `auto-`, `conservative`, `less` (6.0). |
| `sensai_method` | enum | `optimize` | SENSAI threshold search strategy. Options: `optimize`, `gridsearch`. |
| `duration` | number | `2` | broadband / multiband: segment length (s) for covariance estimation. |
| `overlap` | number | `0.5` | Fractional segment overlap, in [0, 1). |
| `reject_by_annotation` | boolean | `false` | Exclude 'bad'-annotated spans from the fit (GEDAI recommends keeping them). |
| `broadband_pass` | boolean | `true` | multiband / adaptive: run an initial broadband GEDAI pre-pass. |
| `cycles_per_wavelet` | number | `10` | adaptive only: wavelet cycles per band. |
| `wavelet_low_cutoff` | number or string | `auto` | multiband / adaptive: wavelet bands below this (Hz) are zeroed. `auto` uses the data high-pass. An empty/null value is passed to GEDAI as `None`. |
| `add_reference_channel` | string | none | Name of a flat reference channel to add before fitting (preserves rank for non-average references). Kept in the output. |
| `montage` | string | none | Name of an MNE built-in montage to attach before fitting (e.g. `standard_1005`, `GSN-HydroCel-257`). Needed when channel names are non-standard and no positions are stored. |
| `montage_handling` | enum | `auto` | How GEDAI's reference covariance is built. Options: `auto`, `leadfield`, `forward`, `channel_positions`, `drop_unmatched`. |
| `interpolate_bads` | boolean | `false` | Interpolate channels marked bad before fitting. |
| `output` | enum | `recombine` | What to write as the denoised output. Options: `recombine`, `eeg_only`. |
| `n_jobs` | number | `8` | Parallel jobs; match the allocated CPUs (8). |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

1. Open the App at [doi.org/10.25663/brainlife.app.959](https://doi.org/10.25663/brainlife.app.959).
2. Select the continuous raw dataset (`neuro/meeg/mne/raw`) as the input `mne`; it must contain EEG channels.
3. Choose the parameters (the defaults denoise in `broadband` mode) and press **Execute**.
4. The denoised data (`out_dir/raw.fif`) and the removed signal (`out_noise/raw.fif`) are saved to your project as `neuro/meeg/mne/raw` datasets. The QC figures (`out_figs`), `out_report/report.html` and `product.json` are written by the task alongside them.

### Locally

Requires Singularity/Apptainer, network access to pull the `brainlifemeeg/mne-fsaverage:1.12.1` image and to install `gedai==0.4.2` from PyPI at run time (`main` does this itself).

1. Clone the App with its `brainlife_utils` submodule:
   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/gedai.git
   cd gedai
   ```
2. Create a `config.json` with the input and any parameters you want to change (every key except `mne` is optional; defaults are listed below):
   ```json
   {
     "mne": "/path/to/sub-01_task-example_raw.fif",
     "mode": "broadband",
     "l_freq": 0.5,
     "noise_multiplier": 3.0,
     "output": "recombine"
   }
   ```
3. Run the App:
   ```bash
   ./main
   ```

## Configuration Parameters

The input `mne` (path to the continuous raw `.fif`) is set by brainlife.io from the selected input; every key below is optional.

| key | type | default | description |
|---|---|---|---|
| `mode` | enum: `broadband`, `multiband`, `adaptive` | `broadband` | GEDAI variant. `broadband` = single fast pass. `multiband` = per wavelet band. `adaptive` = `AdaptiveMultibandGedai`, the authors' recommended offline pipeline -- highest quality but **substantially slower** (can be tens of minutes on long / high-sampling-rate recordings). |
| `l_freq` | number | none (no pre-filter) | High-pass (Hz) applied before fitting. Improves covariance estimation. Empty/`null` skips the pre-filter. |
| `noise_multiplier` | number or string | `3.0` | SENSAI noise weighting. Higher = keep more brain signal. A number > 0, or a preset: `auto`, `default`, `standard` (3.0); `auto+`, `aggressive`, `more` (1.5); `auto-`, `conservative`, `less` (6.0). |
| `sensai_method` | enum: `optimize`, `gridsearch` | `optimize` | Threshold search strategy. |
| `duration` | number | `2` | Segment length (s) for covariance estimation (`broadband` / `multiband`). |
| `overlap` | number | `0.5` | Segment overlap fraction, in `[0, 1)`. |
| `reject_by_annotation` | boolean | `false` | Exclude `bad`-annotated spans from the fit (GEDAI recommends keeping them). |
| `broadband_pass` | boolean | `true` | `multiband` / `adaptive`: initial broadband pre-pass. |
| `cycles_per_wavelet` | number | `10` | `adaptive` only: wavelet cycles per band. |
| `wavelet_low_cutoff` | number or string | `auto` | `multiband` / `adaptive`: wavelet bands below this (Hz) are zeroed. `auto` uses the data high-pass. An empty/`null` value is passed to GEDAI as `None`. |
| `add_reference_channel` | string | none | Add this flat reference channel before fitting (preserves rank for non-average references). Kept in the output. |
| `montage` | string | none | MNE built-in montage to attach before fitting (e.g. `standard_1005`, `GSN-HydroCel-257`). Use when channel names are non-standard and no positions are stored. |
| `montage_handling` | enum: `auto`, `leadfield`, `forward`, `channel_positions`, `drop_unmatched` | `auto` | How GEDAI's reference covariance is built when some channel names are not in the bundled 10-05 leadfield (if every name matches, the bundled leadfield is always used). `auto`: if every channel has a position → an **fsaverage template forward solution** (+~35 s); else the 10-05-matched subset (leadfield) or the positioned subset (forward). `forward` forces the fsaverage forward on the positioned channels. `channel_positions` uses a fast distance covariance (**lower fidelity, tends to over-clean**). `leadfield` / `drop_unmatched` keep only 10-05-matched channels. |
| `interpolate_bads` | boolean | `false` | Interpolate bad channels before fitting. |
| `output` | enum: `recombine`, `eeg_only` | `recombine` | `recombine`: full input copy with EEG replaced by the denoised signal. `eeg_only`: only the denoised EEG channels. |
| `n_jobs` | number | `8` | Parallel jobs. |

## Local Testing

To run `main.py` directly, outside the container:

```bash
# edit config.json to point "mne" at a real EEG .fif, then:
pip install 'gedai==0.4.2'
# non-standard montages also need fsaverage: python -c "import mne; mne.datasets.fetch_fsaverage()"
python main.py
```

## Technical Details

GEDAI ("Generalized Eigenvalue De-Artifacting Instrument") is an **unsupervised**
EEG denoising method based on **leadfield filtering**. It contrasts the data
covariance of short segments with a physics-based reference covariance derived
from a template head model / leadfield (bundled with GEDAI, a ~343-electrode
10-05 montage). A generalized eigendecomposition keeps the components aligned
with the brain subspace and projects out the rest. The rejection threshold is
selected automatically by GEDAI's **SENSAI** criterion -- no manual component
review, no training data, no per-subject MRI or forward model.

This app runs GEDAI on the **EEG channels** of a continuous MNE `.fif` recording.
Non-EEG channels (MEG, EOG, ECG, stim, ...) are passed through untouched.

For best results the EEG channels should either carry **standard 10-05 names**
(`Fp1`, `Fz`, `Cz`, ...) or have **digitised positions**, and the data should be
**high-pass filtered** (the app can do this -- see `l_freq`).

The removed signal is saved in `out_noise/raw.fif` (EEG channels only). The QC
report (`out_report/report.html`) contains the SENSAI fit, subspace similarity,
PSD before/after, ENOVA topomap and a time-domain segment.

GEDAI applies an **average reference** internally, so the denoised EEG output
is average-referenced. The removed-noise output is the difference between the
GEDAI input and the denoised EEG, where the GEDAI input is the EEG after any
high-pass pre-filtering (`l_freq`), bad-channel interpolation (`interpolate_bads`) and average referencing, so the two outputs
add back up to that GEDAI input rather than to the raw input EEG. Chain a
`rereference` app if you need another scheme.

## Limitations

- **EEG only.** MEG denoising is not supported (the bundled leadfield is an EEG
  leadfield). MEG channels are passed through unchanged.
- Needs standard 10-05 channel names **or** channel positions **or** a `montage`.
  EEG channels with neither a standard name nor a position are dropped from the
  fit and are not denoised.
- `mode: adaptive` is unavailable for epoched data -- use the `gedai-epo` app.
- `mode: adaptive` can be slow (broadband pre-pass + one SENSAI optimisation per
  wavelet band). Prefer `broadband` for a first pass / large batches.
- The denoised EEG output is average-referenced.
- `mode: broadband` does not produce the SENSAI subspace-similarity figure
  (a GEDAI limitation: those metrics are only populated for the multiband /
  adaptive models).

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- GEDAI EEG denoising (raw). brainlife.io App. [doi:10.25663/brainlife.app.959](https://doi.org/10.25663/brainlife.app.959)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Ros T, Ferat V, Huang Y, Colangelo C, Kia SM, Wolfers T, Vulliemoz S, Michela A. Return of the GEDAI: Unsupervised EEG Denoising based on Leadfield Filtering. *bioRxiv* (2025). [doi:10.1101/2025.10.04.680449](https://doi.org/10.1101/2025.10.04.680449)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Maximilien Chaumon (https://github.com/dnacombo)
- GEDAI algorithm: T. Ros, V. Ferat et al. (https://github.com/neurotuning/gedai)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. This App wraps GEDAI and, as a whole, is licensed for **non-commercial use only** under the PolyForm Noncommercial License 1.0.0 (the GEDAI core algorithm is patent pending); it is not covered by the license used by the other Apps. See [license.txt](license.txt) for the full terms and the required GEDAI notice.
