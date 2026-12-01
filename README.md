# Mini-Project 1: From Data Generation to Scientific Analysis

Neuroscience Data Analysis with Python, 2026.

**Team:** Yonatan (project manager), Junia, Yahli
**Due:** 03 December 2026

## Contents

| File | Description |
|------|-------------|
| `Q1_neural_spikes.ipynb` | Q1: simulation and analysis of regular, irregular and bursting spike trains |
| `Q2_laptop_analysis.ipynb` | Q2: exploratory data analysis of the laptop price dataset |
| `AI_USAGE.md` | Documentation of AI assistance and how its output was verified |
| `requirements.txt` | Python packages needed to run the notebooks |
| `figures/` | All figures produced by the notebooks (saved automatically when the notebooks run) |
| `laptop-price-dataset.csv` | Input dataset for Q2, included so the notebook runs as-is |

## How to run

Requires Python 3.10 or newer. The submitted outputs were produced with Python 3.13, numpy 2.5.4, pandas 2.3.3, matplotlib 3.11.2, seaborn 0.13.2 and scipy 1.18.1.

```bash
git clone https://github.com/yonipick-subair/MiniProject_1.git
cd MiniProject_1
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

Then open each notebook and choose **Kernel → Restart & Run All**.

To run both notebooks from the command line without opening Jupyter:

```bash
jupyter nbconvert --to notebook --execute --inplace Q1_neural_spikes.ipynb
jupyter nbconvert --to notebook --execute --inplace Q2_laptop_analysis.ipynb
```

## Reproducibility

- All randomness in Q1 goes through `numpy.random.default_rng(seed)` with a fixed seed set at the top of the notebook, so every run gives identical results.
- Notebooks use relative paths only. Figures are written to `figures/`, and the dataset is read from the repository root.
- Both notebooks were run end to end in a fresh virtual environment created from `requirements.txt` before submission.

## Summary of findings

**Q1 – Neural spike patterns.** We simulated a regular, an irregular (Poisson) and a bursting neuron, all with the same expected firing rate of 10 Hz. Their mean rates overlap across realizations, so **rate alone cannot tell them apart**. The shape and variability of the inter-spike intervals can: the coefficient of variation of the ISIs is ≈ 0.02 for the regular neuron, ≈ 1 for the Poisson neuron and ≈ 2.7 for the bursting neuron (each matching its theoretical value), whose ISI histogram is bimodal (5 ms inside bursts, long gaps between them). Four validation checks confirmed that the code implements the intended models, and a simple CV rule classified 600 new realizations without error, as expected given how far apart the models' CVs are by design.

**Q2 – Laptop prices.** After cleaning the operating-system labels and extracting a storage-type variable, we found that prices are strongly right-skewed (median €989, mean €1,135). RAM is strongly associated with price (Spearman ρ = 0.76), also within each of the four large laptop types; storage type and laptop type mark clear price segments (laptop type alone explains about 40% of the variance of log price). Most of the 28 price outliers are real premium laptops (one, a €3,100 ultrabook with modest specifications, is questionable), and removing them hardly changes the conclusions. Because the data are observational and the specifications are linked to one another, the analysis shows associations, not causes: RAM and SSDs are markers of a laptop's tier rather than measured price components.

## Contributions

| Member | Sections | What this involved |
|---|---|---|
| Yahli | Q2 sections A and B | The full data audit (13 documented problems, each with a decision and a reason; a 14th was added during the final review), the operating-system mapping, and the `Storage type` and `Storage (GB)` variables, all validated with `assert` checks and known-answer tests. Every later section of Q2 is built on her clean table. |
| Junia | Q2 section D | The outlier analysis: the IQR rule, the log-scale sensitivity check, the outlier figure, the with/without comparison of the mean, median, correlations and regression slope, and the search for unusual values in other columns. He ran and checked every step and documented it in `AI_USAGE.md`. |
| Yonatan (project manager) | Planning; Q1 sections A–D and interpretation; Q2 sections C and E; README and AI_USAGE | Work plan and repository, review and integration of all sections, and the final checks before submission. |

**Circumstances.** Junia served in IDF reserve duty during most of the project period, and Yahli had to stop working on the project because of a family emergency. Both completed their sections before they became unavailable. As planned in our work plan's backup arrangement, Yonatan took over the remaining sections (Q1 section B and Q2 sections C and E). After an independent review before submission, Yonatan revised the wording of section D's conclusions and replaced one detection rule (D.5 b); the analysis design and the rest of the section are Junia's. Each notebook lists the owner of every section in its first cell.
