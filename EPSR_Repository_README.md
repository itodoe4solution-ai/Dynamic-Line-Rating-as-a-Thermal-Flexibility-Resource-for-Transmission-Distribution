# Dynamic line rating as a thermal flexibility resource for transmission–distribution coordination under EV and PV forecast uncertainty

**Authors:** Emmanuel Samson Itodo and Jiashen Teh  
**Associated manuscript:** substantially revised research manuscript for *Electric Power Systems Research* (EPSR); no publication DOI assigned in the supplied materials.  
**Package status:** public-release candidate, 13 December 2026. Author approval and data-rights review are required before publication.

## Overview

This repository supports the controlled comparison of static thermal rating (STR) and dynamic line rating (DLR) under matched EV/PV forecast uncertainty. It couples IEEE-118 (slack bus 69, PCC bus 78) with heterogeneous IEEE-33 feeder populations using a common 795-kcmil Drake ACSR thermal benchmark. The primary controller uses a shared-decision, uncertainty-envelope linear program with hourly receding-horizon scheduling; independent nonlinear AC and distribution-voltage assessments follow. Primary DLR is retrospective, not an authenticated issued-weather forecast. The supplementary weather-risk pilot is a separate conditional sensitivity.

### Main findings

| High-stress horizon | Matched cases | DLR-only solver success | Jointly solver-successful |
|---|---:|---:|---:|
| 2 h | 130 | 20 (15.4%) | 110 |
| 4 h | 130 | 22 (16.9%) | 108 |
| 8 h | 130 | 23 (17.7%) | 107 |

At 4 h, the window-level binary sign-flip p-value is 0.25. Among 108 jointly successful pairs across 11 eligible windows, mean and maximum normalized loading differences are −0.21697 and −0.19036, respectively; EV-service improvement is not statistically supported. These are rating-relative results, not equivalent changes in absolute MVA or certified AC security. The 17 matched ACPF timestamps have mean state-wise maximum apparent power of 178.318 MVA (STR) and 185.161 MVA (DLR). Four alternative STR designs and other supplementary diagnostics are documented separately.

## Repository layout

```text
.
├── config.yaml                 # frozen data and conductor assumptions
├── requirements.txt           # original dependency ranges
├── requirements-dev.txt       # test dependency
├── .env.example               # placeholders only
├── 00_documentation/          # source inventory and original workflow notes
├── 01_raw/                    # source retrieval instructions; no raw downloads
├── 03_processed/              # derived EV/PV/weather/regional demand profiles
├── 04_master/                 # classified 2019 master chronology
├── 05_quality_control/        # aggregate QC and feeder validation
├── 06_scenarios/              # 13 frozen operating windows
├── 07_forecasts/              # EV/PV forecast comparisons and envelopes
├── 08_dlr/                    # STR and DLR products
├── 09_simulation_inputs/      # feeder files, T–D inputs, Phase 4–6 results
├── 10_reproducibility/        # original manifest, evidence map and release notes
├── 11_supplementary_evidence/ # recovered audit decisions and supplementary evidence
├── 12_revised_paper_materials/# exported revised figures and tables
├── epsr_pipeline/             # reusable model and data functions
├── notebooks/                 # three original research notebooks
├── scripts/                   # original workflow and read-only release verifier
├── tests/                     # original core tests
└── REPOSITORY_MANIFEST_SHA256.csv
```

## Quick start: inspect the frozen results without running simulations

Extract the ZIP and open a terminal in the repository root. Python 3.11 is recommended by the original repository. The following standard-library-only check verifies the release file hashes, primary evidence lineage, paired counts and selected-state absolute transfer. It does not install packages or run the controller.

Use `09_simulation_inputs/results/` to inspect the stored results and `12_revised_paper_materials/` for the revised paper tables/figures. See [the evidence map](10_reproducibility/EVIDENCE_MAP.md) and [supplementary evidence](11_supplementary_evidence/README.md).

## Environment and optional execution

Windows / Anaconda (PowerShell or Anaconda Prompt):

```powershell
conda create -n epsr-repro python=3.11 -y
conda activate epsr-repro
python -m pip install -r requirements-dev.txt
python -m pytest tests -q
python scripts/00_restore_repository_inputs.py
```

The original dependencies are version ranges, not a fully pinned historical environment. The restore script expands the supplied gzip corridor-rating input; the resulting CSV is intentionally ignored by Git. To explore the notebook, start `jupyter notebook` and open `notebooks/EPSR_Q1_Final_Master_Research_Notebook.ipynb`; keep all execution switches off for inspection. The earlier notebooks are retained as historical interfaces.

### Reproduction from the frozen inputs (optional)

The original workflow writes outputs to the repository. **Run only in a disposable copy**, not the frozen release folder. The following command sequence is the original Phase 4–6 route; it can be computationally expensive and depends on compatible dependencies. The new packaging step did not rerun these simulations.

```powershell
python scripts/00_restore_repository_inputs.py
python scripts/26_run_phase4c_receding.py
python scripts/27_run_phase4d_ablation.py
python scripts/28_run_phase4e_statistics.py
python scripts/30_run_phase5a_acpf.py
python scripts/31_run_phase5b_acopf.py
python scripts/32_run_phase5c_n1.py
python scripts/33_run_phase5d_ieee39.py
python scripts/34_run_phase5e_consolidation.py
python scripts/35_run_phase5f_voltage_control.py
python scripts/37_run_phase6a_final_audit.py
python scripts/38_run_phase6b_consolidation.py
python scripts/39_run_phase6c_figures.py
python scripts/40_run_phase6d_tables.py
python scripts/41_run_phase6e_publication_package.py
```

To recompute only the archived primary inference, use `28_run_phase4e_statistics.py` in a disposable copy. It uses stored Phase 4 inputs and rewrites Phase 4E outputs. A full source-data rebuild additionally requires external data access and original template provenance; do not equate a newly downloaded chronology with the frozen historical cohort.

## Data sources and privacy

- [Caltech ACN-Data](https://ev.caltech.edu/dataset.html): empirical connection/departure/energy; the 9,197-session controller cohort has reconstructed interval power.
- [NSRDB](https://developer.nlr.gov/docs/solar/nsrdb/): Pasadena meteorological and irradiance products (GOES CONUS PSM v4).
- [NOAA/NCEI ISD](https://www.ncei.noaa.gov/products/land-based-station/integrated-surface-database): independent weather cross-check.
- [EIA-930](https://www.eia.gov/opendata/): CISO regional electricity-demand chronology, not measured feeder demand.
- pvlib/PVWatts-style PV model; MATPOWER-compatible IEEE benchmark cases; IEEE 738-style thermal method.

See `00_documentation/data_sources.csv`, `05_quality_control/source_manifest.csv`, `config.yaml` and `01_raw/README.md`. The master chronology has 35,040 15-minute intervals in 2019; the EV-supported chronology ends on 1 November 2019 at 02:45 UTC. No raw provider downloads, live API credentials, or unpublished reviewer correspondence are included. Four session-level QC tables are withheld in this public-release candidate; aggregate QC remains available. The authors should confirm the right to redistribute **all derived data** and supplementary audit records before public release. For an authorized raw-data rebuild, copy `.env.example` to `.env` and enter your own provider credentials. Never commit `.env`.

## Reproducibility boundaries

- The primary 390 high-stress paired comparisons (130 per horizon) are distinct from nominal comparisons, draw-count experiments, 13-window seed-0 STR sensitivities and selected nonlinear assessments.
- Primary result files and audit decisions are supplied; the full native supplementary case-level archives for EV profiles, draw counts, conditional weather-risk and other targeted studies were not recovered in this package. The recovered audit decisions are not substitutes for those original runs.
- Numerical conductor checks do not certify field ampacity or full IEEE 738 compliance; selected AC and N−1 screens do not certify network-wide security.
- The current release is not a fresh independent reproduction of the historical controller campaigns. Original data and scripts are retained; packaging checks are described in `10_reproducibility/RELEASE_NOTES.md`.

## Citation and availability

Please cite Emmanuel Samson Itodo and Jiashen Teh, *Dynamic line rating as a thermal flexibility resource for transmission–distribution coordination under EV and PV forecast uncertainty*, revised manuscript. Use the final journal citation and DOI once published. `CITATION.cff` provides metadata for repository citation, not a published-article record.

The manuscript identifies the intended repository as:
https://github.com/itodoe4solution-ai/Dynamic-Line-Rating-as-a-Thermal-Flexibility-Resource-for-Transmission-Distribution

No upload or publication is performed by this package. After approval, publish a versioned release and, if appropriate, archive it with a persistent DOI. Confirm that the repository URL in the manuscript resolves to that release.

## License

No blanket license is imposed. Confirm co-author/institutional permission and choose a license for original code before publication. Third-party data, software and standards retain their applicable terms; a code license does not automatically cover them.
