# Hoek–Brown Rock Mass Strength Calculator: Validation Against Published Studies

A Python/Jupyter calculator that takes laboratory strength tests (and optional rock mass logs) and produces Hoek–Brown rock mass parameters, equivalent Mohr–Coulomb cohesion and friction angle, deformation modulus, and ready-to-paste property sets for **FLAC3D** and **RS2**. This repository tests how well the calculator reproduces the published results of four rock mechanics papers (five datasets), and records where it does not.

> **Scope.** "Validation" here means agreement with published numbers and with the field or laboratory tests those papers report. It is not a substitute for site-specific engineering judgement. Every case lists its assumptions and limits below.

---

## Contents

1. [What was validated](#what-was-validated)
2. [Headline results](#headline-results)
3. [Accuracy metric](#accuracy-metric)
4. [Repository structure](#repository-structure)
5. [How to reproduce a case](#how-to-reproduce-a-case)
6. [Case notes and findings](#case-notes-and-findings)
7. [Limitations](#limitations)
8. [References](#references)

---

## What was validated

| Folder | Source paper | Material / setting | What the calculator is tested against |
|---|---|---|---|
| `kannagawa/` | Cai et al. (2004) | Hard-rock caverns: conglomerate, sandstone, mudstone | Rock mass cohesion *c*, friction angle φ and modulus *E* from the GSI system, plus in situ block-shear and plate-load tests |
| `kazunogawa/` | Cai et al. (2004) | Hard-rock cavern: two rock mass types | Same as above |
| `shao2021/` | Shao et al. (2021) | Weathered, closely jointed sandstone slope (Taiwan) | Factors of safety from finite element limit analysis (OptumG2) |
| `gonzalez_fernandez2023/` | González-Fernández et al. (2023) | Blanco Mera granite, 4 core diameters, 0.2–15 MPa confinement | Hoek–Brown *m* and σci (Table 5), friction coefficients, shear-band angles |
| `dong2024/` | Dong et al. (2024) | Anisotropic shale, 5 bedding angles, 0–40 MPa confinement | Mohr–Coulomb *c*, φ and intercept (Tables 3–4), and a bedding-plane (ubiquitous-joint) idealisation |

---

## Headline results

All values are accuracy = 100 − MAPE (see [Accuracy metric](#accuracy-metric)). Full tables are in each case folder's `*_accuracy_metrics.csv`.

| Case | Check | Accuracy |
|---|---|---|
| Kannagawa (4 zones) | Mean of *c*, φ, *E*: model vs paper | 86.8 % |
| | Mean of *c*, φ, *E*: model vs field tests (paper's own vs tests: 86.8 %) | 86.5 % |
| | Strength envelope (0.5–5 MPa), model vs paper | 97.6 % |
| Kazunogawa (2 zones) | Mean of *c*, φ, *E*: model vs paper | 87.0 % |
| | Mean of *c*, φ, *E*: model vs field tests (paper's own vs tests: 70.6 %) | **54.1 %** |
| | Strength envelope (0.5–5 MPa), model vs paper | 95.7 % |
| Shao 2021 (slope) | Parameter sensitivities (FS ratios), model vs paper | 95.6 % |
| | Absolute factor of safety | **not matched** (about 0.45× the paper's) |
| González-Fernández 2023 | *m* with σci fixed to the paper's USEL value | 96.1 % |
| | *m* when σci and mᵢ are both fitted freely | 79.5 % |
| | σ₁ predicted vs Table 2 means (notebook fit / paper curves) | 95.5 % / 94.6 % |
| | Peak / residual friction coefficient, recomputed vs paper | 94.0 % / 96.6 % |
| Dong 2024 | Paper's Tables 3–4 recomputed from Table 2 (extraction check) | 99.97 % |
| | σci vs paper intercept *B* | 92.9 % |
| | *c* / φ, least-squares fit vs Table 4 | 88.4 % / 93.6 % |
| | σ₁ predicted for all 75 samples (notebook Hoek–Brown) | 93.7 % |
| | Matrix + single weak-plane model, 30°/45°/60° bedding | **63.5 %** |

**In one paragraph:** the calculator reproduces published envelopes, friction coefficients and Hoek–Brown fits well when its inputs are well constrained. It is weakest where (a) cohesion is overpredicted against in situ tests (Kazunogawa), (b) σci and mᵢ are fitted together from few low-confinement points, (c) one equivalent Mohr–Coulomb pair is used for a slope where stresses are far below the fitting range, and (d) a single bedding plane is used to represent anisotropic shale.

---

## Accuracy metric

For *n* paired values, with `model` from this calculator and `ref` the published or measured value:

```
MAPE      = (1/n) * Σ |model − ref| / |ref| × 100
Accuracy  = 100 − MAPE            (can be negative when the mean error exceeds 100 %)
RMSE      = sqrt( (1/n) Σ (model − ref)² )
Bias      = (1/n) Σ (model − ref)  (positive = over-prediction)
```

Additional measures used where relevant: R² on the fitted points, and an **envelope error**, the MAPE of τ = c + σₙ tan φ over a stated stress range, which accounts for the trade-off between *c* and φ. "Overall accuracy" for the cavern cases is the simple mean of the *c*, φ and *E* accuracies.

Two kinds of agreement are always reported separately:

- **Model vs paper:** did the calculator reproduce the paper's method?
- **Model vs tests:** does the result predict measured behaviour? The paper's own agreement with the tests is given as a benchmark.

---

## Repository structure

```
.
├── README.md
│
├── kannagawa/                       Cai et al. (2004), Kannagawa site (zones CG1, CG2, FS1, M1)
│   ├── RockMass_HoekBrown_Kannagawa_executed.ipynb
│   ├── kannagawa_lab_inputs.csv                 mean UCS per zone (Table 6)
│   ├── Kannagawa_comparison_values.csv          model vs paper vs test, per zone and parameter
│   └── Kannagawa_accuracy_metrics.csv
│
├── kazunogawa/                      Cai et al. (2004), Kazunogawa site (zones CH, CM)
│   ├── RockMass_HoekBrown_Kazunogawa_executed.ipynb
│   ├── kazunogawa_lab_inputs.csv                (Table 7)
│   ├── Kazunogawa_comparison_values.csv
│   └── Kazunogawa_accuracy_metrics.csv
│
├── shao2021/                        Shao et al. (2021), slope stability
│   ├── RockMass_HoekBrown_Shao2021_executed.ipynb
│   ├── shao_lab_inputs.csv                      σci = 30 MPa, unit weight 25 kN/m³
│   ├── Shao_FS_comparison.csv                   factor of safety, model vs paper (base + sensitivity cases)
│   ├── Shao_critical_search.csv                 independent critical-circle search
│   └── Shao_accuracy_metrics.csv
│
├── gonzalez_fernandez2023/          González-Fernández et al. (2023), granite triaxial, 4 diameters
│   ├── RockMass_HoekBrown_GonzalezFernandez2023_executed.ipynb
│   ├── gonzalez_lab_inputs.csv                  Table 2 means, repeated by number of tests
│   ├── table2_peak_residual_beta.csv            Table 2 peak, residual and shear-band angle
│   ├── GonzalezFernandez_HB_fit_comparison.csv  σci and m, notebook vs paper (Table 5)
│   ├── GonzalezFernandez_friction_comparison.csv
│   └── GonzalezFernandez_accuracy_metrics.csv
│
├── dong2024/                        Dong et al. (2024), anisotropic shale
│   ├── RockMass_HoekBrown_Dong2024_executed.ipynb
│   ├── dong_lab_inputs.csv                      75 individual strengths in notebook format
│   ├── table2_individual.csv                    Table 2, all samples
│   ├── Dong_extraction_check.csv                paper's derived tables recomputed from Table 2
│   ├── Dong_notebook_vs_paper.csv
│   ├── Dong_bedding_plane_model.csv             matrix + weak-plane predictions, 25 cells
│   └── Dong_accuracy_metrics.csv
│
└── results&exports/                 Calculator outputs generated by each executed notebook
    ├── dong2024/                    (same set of files in every case folder)
    ├── gonzalez_fernandez2023/
    ├── kannagawa/
    ├── kazunogawa/
    └── shao2021/
        ├── FLAC3D_properties_*      property sets for FLAC3D
        ├── RS2_material_blocks_*    material blocks for RS2
        ├── RockMass_Parameters_*.xlsx   full parameter workbook
        ├── boxplots_20261215_*      parameter distributions across percentile cases
        └── envelope_<domain>_Undisturbed_*   strength envelopes per domain
```

> The base calculator notebook (`RockMass_HoekBrown_Calculator.ipynb`) is the source of every `*_executed.ipynb`. Each executed notebook is a copy of it with two additions: a case-specific block at the end of the configuration cell, and a validation section appended at the end.

---

## How to reproduce a case

**Requirements:** Python 3.10 or newer and

```bash
pip install numpy pandas scipy matplotlib seaborn openpyxl jupyterlab
```

**Run a case**

1. Open the case folder, for example `kannagawa/`.
2. Open the executed notebook in JupyterLab. Keep the `*_lab_inputs.csv` file **in the same folder**; the notebook reads it by relative path.
3. Run all cells. The block marked `CFG.update({...})` at the end of the configuration cell holds that case's inputs.
4. The validation section (Section 10) recomputes the comparison tables, metrics and graphs, and writes the `*_comparison*.csv` and `*_accuracy_metrics.csv` files.

**Using the calculator on your own data**

Edit only the configuration cell (`CFG`). The input conventions used here:

| Need | How it was set in the validation runs |
|---|---|
| Lab strength data | `lab_tests`: CSV with a domain column, confining pressure, σ₁ (or UCS) |
| Intact rock (no GSI scaling) | `gsi_override` = 100 and `disturbance_D` = 0 |
| Published mᵢ or GSI | `mi_override`, `gsi_override` (per domain; P50 / P25 / P10 cases) |
| Project type and depth | `project_type` (`tunnel` or `slope`), `tunnel_depth_H` or `slope_height_H` |
| Confinement range for equivalent Mohr–Coulomb | `sigma3max_override_MPa` |
| Bedding planes | supplied by the user through the anisotropy settings; the calculator does not derive them |

---

## Case notes and findings

### Kannagawa and Kazunogawa (Cai et al., 2004)
- Inputs: mean UCS, mᵢ and GSI per zone from Tables 6 and 7; cavern depth 500 m; D = 0; σ3max = 5 MPa. P25 and P10 cases use the tabulated GSI standard deviation under a normal assumption.
- The paper's modulus equation reproduces its own table. The calculator's default modulus (Hoek–Diederichs) depends on an assumed intact modulus, which Table 6 does not give, so it is not directly comparable.
- The paper's *c* and φ correspond to a σ3max of about 3–5 MPa depending on the zone, rather than a single value; the exact range the authors used is not stated.
- Kazunogawa cohesion is overpredicted against field tests (paper also overpredicts, by less). The envelope score is higher than the cohesion score because higher *c* is partly offset by lower φ.

### Shao et al. (2021)
- The paper reports factors of safety from a **gravity multiplier** (finite element limit analysis), not the usual strength-reduction factor. A Spencer limit-equilibrium solver with hydrostatic pore pressure was added to compare. It agrees with Bishop's method within about 1 % on true circles.
- Parameter sensitivities (σci, D, GSI) are reproduced closely; absolute values are lower than the paper's by a roughly constant factor.
- Using the calculator's single equivalent Mohr–Coulomb *c*, φ in the slope analysis overpredicts the factor of safety by roughly 2–6×, because the slope's stresses are far below the fitting range.
- Geometry, water tables and slip surfaces were digitised from the paper's figures (about ±0.5–1 m); sensitivity values were read from bar charts (about ±0.05). Stages 5–15 are not shown in the paper and are not validated.

### González-Fernández et al. (2023)
- Each core diameter is its own domain. The calculator has **no sample-size correction**, so the paper's size-dependent σci (USEL / IUSEL) is not reproduced; a single fit for all sizes misses the ascending–descending trend.
- With σci free, mᵢ is poorly constrained (the 30 mm fit hit the upper bound of 50).
- Table 5 σci values equal the USEL strengths from Eq. 1 with Table 3 parameters (checked to 99.98 %).

### Dong et al. (2024)
- All 75 individual strengths were extracted from Table 2; every derived table in the paper (3, 4, 7, 9) was recomputed from them as an extraction check.
- The paper removed one confinement cell for 45° and 90° to raise R². With all points the R² values are 0.816 and 0.763 (not 1.000 and 0.954), and the fitted *c* and φ change substantially.
- The calculator's ductile-point filter (σ₁/σ₃ < 3.4) removed three points at 60°; refitting without it gave essentially the same cohesion.
- A single plane of weakness (properties derived from the 60° samples) predicts the weakest orientation near θ = 39°, not the observed 60°, and fails at 30° and 45°. The shale's matrix is itself anisotropic.
- The paper's Table 6 contains E₅₀/Eθ although the text calls the ratio Eθ/E₅₀.

---

## Limitations

- **Individual test data** are not published for the Cai, González-Fernández and Shao papers, so fits use table means (repeated by number of tests where known). Within-cell scatter is not represented, so fit R² values are higher than the papers'.
- **Small samples:** 2–5 domains per case. Accuracy percentages describe agreement on these datasets, not a statistical guarantee.
- **Digitised inputs** (Shao geometry and sensitivity values) carry reading error.
- **No size effect** and **no anisotropy model** in the base calculator; both appear as errors in the González-Fernández and Dong cases.
- Accuracy based on MAPE is sensitive to small reference values and can be negative.

---

## References

- Cai, M., Kaiser, P.K., Uno, H., Tasaka, Y., Minami, M. (2004). Estimation of rock mass deformation modulus and strength of jointed hard rock masses using the GSI system. *Int. J. Rock Mech. Min. Sci.* 41, 3–19.
- Shao, K.-S., Li, A.-J., Chen, C.-N., Chung, C.-H., Lee, C.-F., Kuo, C.-P. (2021). Investigations of a weathered and closely jointed rock slope failure using back analyses. *Sustainability* 13, 13452.
- González-Fernández, M.A., Estévez-Ventosa, X., Alejano, L.R., Masoumi, H. (2023). Size-dependent behaviour of hard rock under triaxial loading. *Rock Mech. Rock Eng.* 56, 6009–6025.
- Dong, Q., Kang, J., Sun, J., Li, J., Zhang, Z. (2024). Experimental study on anisotropic mechanical characteristics of shale under triaxial loading. *Appl. Sci.* 14, 3849.
- Hoek, E., Brown, E.T. (2019). The Hoek–Brown failure criterion and GSI – 2018 edition. *J. Rock Mech. Geotech. Eng.* 11, 445–463.
- Hoek, E., Carranza-Torres, C., Corkum, B. (2002). Hoek–Brown failure criterion – 2002 edition. *Proc. NARMS-TAC*, Toronto.
- Hoek, E., Diederichs, M.S. (2006). Empirical estimation of rock mass modulus. *Int. J. Rock Mech. Min. Sci.* 43, 203–215.

---

## Author

**Sayan Mondal**, B.Tech Mining Engineering, IIEST Shibpur
