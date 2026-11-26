# Wearable Exam Stress Analysis

An end-to-end exploratory data analysis (EDA), signal quality-control (QC), physiological biomarker extraction, and correlation study on the **Wearable Exam Stress Dataset** (Empatica E4 wrist-worn recordings from 10 university students across 3 examinations).

---

## Project Overview

This repository implements a reproducible, quality-first analytical pipeline to:
1. Audit and synchronize multimodal Empatica E4 wearable recordings across **30 examination sessions** (10 participants $\times$ 3 exams: **Midterm 1**, **Midterm 2**, and **Final**).
2. Extract domain-standard autonomic stress and arousal biomarkers—including **Heart Rate Variability (HRV)** and **decomposed Electrodermal Activity (EDA)**—across 550 five-minute examination windows.
3. Quantify **within-session inter-biomarker correlations** while explicitly controlling for repeated measures, wrist motion confounding, PPG beat dropout, and thermal sensor equilibration.
4. Evaluate exploratory associations between physiological features, temporal trajectories, and examination grades (`grade_percentage`) under strict leave-one-participant-out (LOO) and multiple-testing (Holm / Benjamini–Hochberg) audits.

> **Scientific Scope Note:** This dataset contains no direct psychological stress labels (e.g., STAI, NASA-TLX, or cortisol). Physiological features measure **autonomic arousal**, not confirmed psychological stress, and examination grades are treated strictly as an indirect academic outcome.

---

## Repository Structure

The pipeline follows a **6-layer non-destructive data architecture** so raw files are never modified and heavy high-frequency streams (`64 Hz` BVP, `32 Hz` ACC) are processed cleanly via Parquet persistence:

```text
wearable_exam_stress_analysis/
├── raw/
│   └── dataset/
│       └── Data - Copy/                 # Layer 0: Immutable raw Empatica E4 CSVs (S1–S10) & StudentGrades.txt
├── metadata/                            # Layer 1: Validated session catalog, grades, and tag event tables
│   ├── session_catalog_final.parquet
│   ├── grades.parquet
│   ├── tags.parquet
│   └── tag_summary.parquet
├── processed/                           # Layers 2–5: Aligned exam slices, QC tables, and 5-min features
│   ├── exam_windows/<S#>/<Exam>/*.parquet
│   ├── physiological_feature_table.parquet
│   └── baseline_quality_control.parquet
├── notebooks/
│   └── Untitled_2.ipynb                 # End-to-end analysis notebook (QC, biomarkers, correlations, plots)
├── reports/                             # Final presentation deck & full technical report
└── README.md
```

---

## Dataset Summary

Each participant–examination session contains 7 sensor/event files plus `info.txt`:

| Modality | File | Sampling Rate | Channels / Units | Pipeline Role |
| :--- | :--- | :--- | :--- | :--- |
| **Electrodermal Activity** | `EDA.csv` | $4\text{ Hz}$ | 1 ch ($\mu\text{S}$) | Decomposed into Tonic SCL and Phasic SCR peaks |
| **Skin Temperature** | `TEMP.csv` | $4\text{ Hz}$ | 1 ch ($^\circ\text{C}$) | Thermal trajectories & equilibration QC |
| **Heart Rate** | `HR.csv` | $1\text{ Hz}$ | 1 ch (BPM) | Cardiovascular arousal (starts $+10.0\text{ s}$ after other streams) |
| **Inter-Beat Interval** | `IBI.csv` | Event-based | `rel_sec`, `ibi_sec` | HRV (`RMSSD`, `SDNN`) filtered to $0.30\text{--}2.00\text{ s}$ |
| **Blood Volume Pulse** | `BVP.csv` | $64\text{ Hz}$ | 1 ch (raw PPG) | AC-coupled waveform ($\text{mean} \approx 0$); excluded as level metric |
| **Accelerometer** | `ACC.csv` | $32\text{ Hz}$ | `X, Y, Z` ($1/64g$, $\pm 2g$) | Vector magnitude std (`acc_acc_magnitude_std`) for motion control |
| **Event Tags** | `tags.csv` | Event-based | UTC Unix timestamps | Sparse button presses (18 total); retained as independent layer |

---

## Methodology Pipeline

1. **Schema & Timing Synchronization:** Parses Empatica E4 header rows (row 0 = UTC Unix start timestamp; row 1 = sampling rate) and aligns each sensor using its native UTC timestamp to account for the exact $+10.0\text{ s}$ `HR.csv` start offset.
2. **Deterministic Exam-Window Reconstruction:** Reconstructs official exam windows (`09:00 AM America/Chicago`; $90\text{ min}$ Midterms, $180\text{ min}$ Final) and intersects them with actual wearable coverage ($\text{Exam} \cap \text{Recording}$) without imputing missing intervals.
3. **Signal Quality Control (QC):**
   * Chunked scanning across all 150 regular CSVs for NaNs, zeros, flatlines, and $\pm 2g$ accelerometer clipping.
   * Pre-exam baseline stability audit across six 5-minute windows spanning $[-35\text{ min}, -5\text{ min}]$ before Midterms (`eda_pass` & `temp_pass`).
   * Raw 4 Hz `TEMP.csv` change-point audit isolating early thermal equilibration jumps.
4. **Biomarker Extraction (550 Five-Minute Windows):**
   * **HRV:** `RMSSD` and `SDNN` (requiring $\ge 30$ physiologically valid beats per 5-minute window).
   * **Decomposed EDA:** 10-second centered rolling median for Tonic SCL (`eda_tonic_mean`) and `scipy.signal.find_peaks` (prominence $\ge 0.01\ \mu\text{S}$, distance $\ge 1.0\text{ s}$) for Phasic SCR peak rate (`eda_scr_peaks_per_min`).
5. **Statistical & Sensitivity Audits:**
   * Within-session Spearman rank correlation matrices summarized by median $\rho$ across sessions + Wilcoxon signed-rank tests against $\rho = 0$.
   * Repeated-measures Friedman and paired Wilcoxon tests across exam phases (`Early`, `Middle`, `Late`).
   * Leave-one-participant-out (LOO) checks and Holm / Benjamini–Hochberg multiple-testing corrections for feature–grade associations.

---

## Key Findings

### 1. Critical Data-Quality Discoveries
* **Final-Exam Coverage Gap:** Midterm 1 and Midterm 2 achieved $100\%$ exam coverage with $63.8\text{ min}$ and $42.1\text{ min}$ median pre-exam baselines, whereas all 10 Final recordings started $\sim 89\text{ min}$ late ($50.6\%$ coverage, $0.0\text{ min}$ pre-exam baseline).
* **Final-Exam Thermal Warm-Up Artifact:** All 10 Final `TEMP.csv` traces began at ambient room temperature ($\sim 21\text{--}22^\circ\text{C}$) and jumped abruptly by $+6.2^\circ\text{C}$ to $+11.7^\circ\text{C}$ (median $+10.01^\circ\text{C}$) between minutes $11.8$ and $25.8$. Trimming the first 30 minutes shifted the Final temperature slope vs. grade correlation from $\rho = 0.297$ ($p = 0.405$) to $\rho = 0.588$ ($p = 0.074$).
* **Pre-Exam Baseline Eligibility:** Under combined EDA/TEMP stability criteria, $4/10$ participants were baseline-eligible in Midterm 1, $7/10$ in Midterm 2, and $4/10$ in both Midterms (`S1`, `S2`, `S9`, `S10`).

### 2. Within-Session Inter-Biomarker Correlations

| Biomarker Pair | Valid Sessions ($n$) | Median $\rho$ | % Positive | Wilcoxon $p$ | Takeaway |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **HRV RMSSD $\leftrightarrow$ HRV SDNN** | 17 | $+0.76$ | $100.0\%$ | $0.0003$ | Strong within-modality coherence |
| **EDA Tonic $\leftrightarrow$ EDA Phasic** | 30 | $+0.62$ | $96.7\%$ | $<0.0001$ | Strong sympathetic EDA coherence |
| **EDA Phasic $\leftrightarrow$ ACC std** | 30 | $+0.30$ | $96.7\%$ | $<0.0001$ | Wrist movement confounds SCR peaks |
| **HR (mean) $\leftrightarrow$ HRV SDNN** | 17 | $-0.29$ | $17.6\%$ | $0.0150$ | Expected inverse autonomic coupling |
| **Skin Temp $\leftrightarrow$ ACC std** | 30 | $-0.27$ | $30.0\%$ | $0.0002$ | Early settling / warm-up transition |
| **HR (mean) $\leftrightarrow$ EDA Phasic** | 30 | $-0.22$ | $26.7\%$ | $0.0364$ | Opposing exam-wide temporal trends |

* **PPG Sparsity:** Only **17 of 30 sessions** retained enough valid 5-minute IBI windows ($\ge 30$ beats) for HRV correlation analysis due to wrist-motion dropout.

### 3. Exploratory Feature–Grade Associations
* **Final Movement Variability (`acc_acc_magnitude_std`, mean):** $\rho = 0.818$ ($p_{\text{raw}} = 0.0038$, LOO range $0.750\text{--}0.917$, within-Final Holm $p = 0.0305$, global 24-test Holm $p = 0.0916$).
* **Midterm 2 Temperature Trend:** $\rho = 0.665$ across all $n = 10$ ($p_{\text{raw}} = 0.0360$, Holm across 3 exams $p = 0.1081$); $\rho = 0.986$ in the $n = 6$ QC-unflagged subset ($p_{\text{raw}} = 0.0003$, Holm $p = 0.0019$).

---

## Getting Started

### Prerequisites
* Python 3.10+
* JupyterLab or Jupyter Notebook

### Installation

```bash
git clone <your-repo-url>
cd wearable_exam_stress_analysis
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install pandas numpy scipy statsmodels matplotlib seaborn pyarrow jupyter
```

### Running the Pipeline
1. Place the extracted **Wearable Exam Stress Dataset** (folders `S1`–`S10` and `StudentGrades.txt`) inside `raw/dataset/Data - Copy/` (or update `DATASET_ROOT` in the notebook).
2. Open and run `notebooks/Untitled_2.ipynb` sequentially from top to bottom.
3. Intermediate Parquet tables will be written automatically to `metadata/` and `processed/`.

---

## Limitations & Recommendations
* **Limitations:** Small sample size ($N = 10$ participants), absence of direct psychological stress labels, $50\%$ missingness in Final recordings, PPG beat dropout in `IBI.csv`, and wrist-motion confounding of phasic EDA.
* **Recommendations:** Normalize biomarkers within participant against QC-screened baselines, exclude or flag the first $25\text{--}30\text{ min}$ of sessions starting below $25^\circ\text{C}$, include `acc_acc_magnitude_std` as a covariate when modeling EDA/HRV, and validate on larger labeled cohorts.

---

## Data Attribution
Dataset: *A Wearable Exam Stress Dataset for Predicting Cognitive Performance in Real-World Settings* (PhysioNet). Please cite the original dataset authors when using or extending this repository.
