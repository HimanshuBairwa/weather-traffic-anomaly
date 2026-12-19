# Weather-Aware Traffic Anomaly Detection & Formal Reliability Audit

https://github.com/user-attachments/assets/56e94808-5c9f-4b7d-b211-04d644230c7b

This repository hosts both the **multimodal weather-aware traffic anomaly detection pipeline** (`Weather_Anomaly_Traffic_..ipynb`) and the accompanying **archival IEEE T-ITS manuscript**, **25-page compiled PDF**, **clean-room verified Overleaf bundle**, **16 vector/high-DPI figures**, **structured CSV tables**, and **6 controlled simulation outputs**.

![Audited Multimodal Traffic Anomaly Detection Architecture](figures/Fig1_Pipeline_Architecture.png)

## Publication Bundle (`paper/`)

| Artifact | Description |
| :--- | :--- |
| [`paper/MANUSCRIPT_IEEE_TITS.pdf`](paper/MANUSCRIPT_IEEE_TITS.pdf) | **25 uniform US Letter portrait pages** (`8.50 x 11.00 in`, `rot=0`), IEEEtran `[journal]` two-column format (`0` errors, `0` warnings, `0` overfull boxes) |
| [`paper/Overleaf_IEEE_TITS_Upload.zip`](paper/Overleaf_IEEE_TITS_Upload.zip) | **19-file ready-to-upload Overleaf bundle** (`main.tex`, `references.bib`, `README_OVERLEAF.txt`, and all 16 `figures/Fig*.pdf`), verified via clean-room 3-pass `pdflatex` |
| [`paper/MANUSCRIPT_IEEE_TITS.tex`](paper/MANUSCRIPT_IEEE_TITS.tex) | Self-contained LaTeX source (inline 75-entry bibliography, 2 definitions, 6 theorems, 3 corollaries, 2 algorithms, 25 tables, 16 figures) |
| [`paper/references.bib`](paper/references.bib) | Synced BibTeX archive matching all **75/75** citation keys |
| [`paper/README_OVERLEAF.txt`](paper/README_OVERLEAF.txt) | Compiler settings (`pdfLaTeX`, main file `main.tex`) |

## Reported vs. Audited Quantitative Summary

Every notebook claim was audited verbatim against executed code, saved stdout telemetry, extracted output imagery, and controlled experiments (`experiments/deep_experiments_results.json`):

| Component | Earlier Headline | Audited Finding |
| :--- | :--- | :--- |
| **Weather Encoder (v2)** | F1 `~0.882` | `0.8828` accuracy on `top_k[0]` (`N = 256`), but BDD100K UUID regex passed `1,681/1,681` unfiltered images (Fisher `OR = 2,474.5`), double-inverse reweighting skewed gradients (~`2.60x`), and empty clear/moderate buckets triggered hardcoded fallbacks (`p50_c=0.20, p50_m=0.25`, uniform `x1.044` scale on all `254` WSDOT clips) |
| **Temporal Transformer AE** | AUC `~0.964` (highway) | `0.9643` (`U = 324/336`, exact DP `p = 4.22e-8`) was achieved on **CUHK Avenue** (`N = 37` clips, not highway) and later overwritten on disk by `CosineAnnealingLR` (`0.7946`, `-0.170` AUC) |
| **Cross-Domain Avenue** | AUC `~0.807` | `0.8065` (`U = 271/336`) matched a random-weight, stride-asymmetric run via identical discrete rank count; earlier flat-dir caching caused `76.2%` train/test duplication (`AUC_max = 0.619`) |
| **Highway Risk Stack** | Macro-F1 `+0.065` | `+0.0427` (`65.6%`) stemmed from balanced stacking (with CatBoost falling back to LightGBM) and `p/n_tr = 1.039` (`1.227` inside `MLPClassifier` internal split); `CRIT FDR = 87.0%`, `MAE_ord = 0.724 > constant LOW 0.697` |
| **Explainability & Uncertainty** | Weather SHAP `48.2%`; `30` MC passes | In-sample `R^2_tr = 0.996` (`0.374%/dim`, below uniform `0.474%/dim`), vs. `82D` CV `R^2_CV = 0.461` led by optical flow (`1.565%/dim`); executed MC loop ran `5 x 10 = 50` `BatchNorm1d`-`.train()` passes while JSON logged `30` |

## Key Contributions

- **Formal Execution-State Model:** Models mutable notebook pipelines as directed hypergraphs with six machine-checkable CI invariants (`I1–I6`) and an executable six-gate verification protocol.
- **Theoretical Proofs & Simulations:** Six theorems and three corollaries covering LayerNorm-constrained linear skip bypasses, optical-blur sign inversion and von Mises `0/2π` seam bias, double-descent interpolation variance, the Macro-F1 vs. ordinal-cost paradox, partial cache-collision AUC ceilings, Kish design-effect inflation, and paired ROC/accuracy sample-size floors (`N*`).
- **Complete Visual & Tabular Suite:** 16 Okabe–Ito publication figures (`figures/Fig1..Fig16.{pdf,png}`) and 9 structured CSV data exports (`tables/table1..table9.csv`).

## Repository Structure

```text
weather-traffic-anomaly/
├── README.md                          # Project overview, audited results, and quickstart
├── requirements.txt                   # Core Python dependencies
├── Weather_Anomaly_Traffic_..ipynb    # Pipeline notebook
├── paper/                             # Final 25-page IEEE T-ITS PDF, LaTeX, BibTeX, and Overleaf ZIP
├── figures/                           # All 16 publication figures (.pdf + .png)
├── tables/                            # Structured CSV exports (tables 1–9)
└── experiments/
    └── deep_experiments_results.json  # Controlled experiment outputs (Theorems 1–6)
```

## Quickstart

1. **Clone the repository:**
   ```bash
   git clone https://github.com/HimanshuBairwa/weather-traffic-anomaly.git
   cd weather-traffic-anomaly
   ```

2. **Download the Datasets:**
   **[Download Dataset Here](https://drive.google.com/drive/folders/18OUhpzdWs8-Cp22xGHZvHixKP74cNtcv?usp=sharing)**
   Place downloaded files inside a `data/` directory for local execution.

3. **Install Dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the Notebook or Compile the Paper:**
   - Open `Weather_Anomaly_Traffic_..ipynb` in JupyterLab or Google Colab (GPU recommended). Store any Kaggle API credentials in environment variables or Colab Secrets rather than hardcoding `kaggle.json` inline.
   - To compile the manuscript on Overleaf, upload [`paper/Overleaf_IEEE_TITS_Upload.zip`](paper/Overleaf_IEEE_TITS_Upload.zip) directly via *New Project → Upload Project* with **Compiler = `pdfLaTeX`** and **Main document = `main.tex`**.
