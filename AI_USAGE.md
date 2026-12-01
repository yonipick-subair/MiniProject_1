# AI Usage Documentation

This file documents how AI tools were used in Mini-Project 1, as required by the project guidelines.
Team members kept short logs during their work (bottom of this file); the sections below summarize them.

## 1. AI tools used

| Tool | Used by | Purpose |
|------|---------|---------|
| Claude (Anthropic) | Yonatan | Project planning (work plan, Gantt chart, task split), repository setup, drafting code and text for Q1 (sections A–D and interpretation) and Q2 (sections C and E), explanations of every step, review of teammates' notebooks |
| Claude (Anthropic) | Junia | Step-by-step guidance through Q2 section D (outlier analysis); Junia ran every cell himself and checked the outputs |
| Not documented | Yahli | Yahli could not be reached before submission because of a family emergency, so her use of AI in Q2 sections A–B is not documented here. Her sections were reviewed and run by Yonatan. |

## 2. Tasks delegated to AI

### Q1: Neural spikes

- **Section A:** design of the three spike-train generators (regular, Poisson, bursting) and the documentation of parameters and assumptions. The team chose the main modeling decisions: the same mean rate (10 Hz) for all neurons, small jitter for the regular neuron, and random (not fixed) burst timing.
- **Section B:** raster plot, cumulative spike count, ISI histograms and the summary-statistics table.
- **Section C:** four validation checks (temporal, statistical, edge cases, parameter sensitivity).
- **Section D:** repeated realizations, variability analysis and a CV-based rule for telling the three firing patterns apart.
- **Final section:** draft of the model description and scientific interpretation.

### Q2: Laptop analysis

- **Section C:** choice of three research questions with three different types of analysis, the code for each figure, and draft interpretations.
- **Section D:** outlier detection with the IQR rule, a log-scale sensitivity check, and a with/without comparison.
- **Section E:** draft of the analytical report (observed / supported / cannot conclude / limitations).
- **Sections A–B:** written by Yahli; her use of AI could not be documented (see section 1). After she became unavailable, Yonatan used Claude to translate her Hebrew explanations into English, without changing her code or results. The translation could not be reviewed by Yahli herself; the independent review (section 4) later corrected a few factual statements in it (e.g. "each row is one laptop model" → "one laptop listing").

## 3. Examples of important AI-generated code or suggestions

### Example 1: building spike trains from inter-spike intervals (Q1-A)

**Prompt (summary):** generate spike times for regular, Poisson and bursting neurons over 5 s, with valid and ordered spike times and reproducible randomness.

**Final code (key part, as submitted; the structure was proposed by the AI):**

```python
def _spike_times_from_isis(draw_isis, duration):
    if duration <= 0:
        return np.array([])
    blocks, t = [], 0.0
    while t < duration:
        isis = np.asarray(draw_isis(), dtype=float)
        if np.any(isis <= 0):
            raise ValueError("All ISIs must be strictly positive.")
        times = t + np.cumsum(isis)
        blocks.append(times)
        t = times[-1]
    spikes = np.concatenate(blocks)
    return spikes[spikes < duration]
```

**What we kept / changed:** we kept the idea of defining every neuron through its ISIs. Because spike times are a cumulative sum of positive intervals, they are ordered by construction, which directly answers the requirement to guarantee valid, chronologically ordered spike times. We set the parameters ourselves (10 Hz for all three neurons).

### Example 2: testing the intended model, not just running code (Q1-C)

**Prompt (summary):** design checks showing that the simulation implements the model we intended.

**Final code (key part, as submitted; the first AI version only checked `CV > 1.5` for the bursting neuron):**

```python
assert abs(check2.loc["irregular", "CV"] - 1) < 0.05                    # CV of an exponential = 1
assert abs(check2.loc["bursting", "CV"] - cv_bursting_theory) < 0.1     # 2.70, derived from the burst parameters
ks = stats.kstest(isi_p, "expon", args=(0, 1 / PARAMS["irregular"]["rate"]))
assert ks.pvalue > 0.01, "Poisson ISIs do not look exponential"
```

**What we kept / changed:** every check is an `assert`. The expected values are derived from the model (CV = 1 for a Poisson process, 2.70 for our bursting neuron, computed from its parameters), and the tolerances from the expected sampling error of each estimate over a 1000 s recording. An earlier version only required the bursting CV to be above 1.5; we replaced it with the theoretical value after the independent review described in section 4. A second review led us to correct the expected sampling error of the regular neuron's rate: timing jitter accumulates, so its count varies by about 2 spikes over 1000 s, not 1. We ran all checks and confirmed that the outputs matched the expected values.

### Example 3: comparing results with and without outliers (Q2-D)

**Final code (key part, as submitted):**

```python
comparison = pd.DataFrame({
    "all laptops": summary(df),
    "without price outliers": summary(df[~df["price_outlier"]]),
})
```

**What we kept / changed:** instead of deleting outliers, the comparison shows how much each statistic depends on them (mean −4.7%, median −1.2%, Spearman ρ −0.01). This supported the decision to keep all outliers and report robust statistics.

## 4. How results were verified

- **Every notebook was run from start to finish** (Run all in Colab, and again in a fresh virtual environment created from `requirements.txt`) with no errors before submission.
- **Q1 against theory:** in a 1000 s recording, all three neurons fire at ≈ 10 Hz and the CVs match theory (0.02 / 1.00 / 2.7); a KS test does not reject the exponential ISI distribution of the Poisson neuron. The CV rule from section D was tested on 600 realizations generated with seeds that were not used to choose its thresholds.
- **Q2 transformations:** the OS mapping and the `Storage type` column were checked with `assert` statements, known-answer examples and crosstabs against the original column (section B).
- **Reproducibility:** with fixed seeds, the same outputs appeared on different computers (e.g. the section D summary table in Colab matched the local run digit for digit).
- **Numbers in the text:** every number quoted in the interpretation and report cells was checked against the printed output of the notebook; several draft numbers that did not match the output were corrected before submission.
- **Understanding:** team members went through the code cell by cell and prepared to explain each section.
- **Independent reviews before submission:** three times, we asked a separate AI agent (Claude), which had not seen how the work was produced, to grade the repository strictly against the assignment PDF, re-run both notebooks and check every quoted number against the outputs. Each review found overstated or wrong statements in AI-drafted text, which we corrected (see section 5, Case 4). All numbers in the final text were confirmed by the last review.

## 5. Assumptions, mistakes or suggestions we challenged

### Case 1: a check that silently found nothing (Q2-D)

**What the AI suggested:** to find laptops with an unusual *combination* of values, flag laptops with ≥ 32 GB of RAM whose price is below the median price of all laptops.

**Why we questioned it:** the check returned an empty table, although the RAM-vs-price figure clearly showed a 32 GB laptop at a price typical of much cheaper machines.

**What happened next:** the criterion was first changed to "less than half the median price of laptops with ≥ 32 GB RAM", which flagged that laptop. The independent review (section 4) pointed out that this rule had been tuned after seeing the point it was meant to catch.

**Final decision:** we replaced it with a general rule that is not tuned to any laptop: fit log(price) against log2(RAM) and flag residuals larger than 3 robust standard deviations. It flags two HP business laptops, and the 32 GB Asus at €1,279 turns out to be unusual (2.7 robust SDs below the prediction) but not beyond the threshold. The text reports this honestly instead of presenting the Asus as a detected outlier. A check that returns nothing is not proof that nothing is there, and a rule adjusted to catch a known point proves nothing either.

### Case 2: verifying our own expectation, not an AI suggestion (Q2-D, Junia)

**Expectation:** before seeing the results, Junia expected that removing the outliers would change the median more than the mean.

**What we checked:** the with/without comparison table.

**Result:** the opposite (mean −4.7%, median −1.2%). This is why the analysis reports the median and Spearman ρ as the robust statistics.

### Case 3: avoiding a circular evaluation (Q1-D)

**What was at stake:** the CV thresholds for classifying the neurons were read off the figure of 100 realizations. Evaluating the rule on the same realizations would make its accuracy look better than it is.

**What we checked:** the rule was evaluated on 600 new realizations with unseen seeds (9000–9199): 100% correct. We also noted in the text that the upper threshold (1.5) is the tighter one, because the most variable Poisson realizations reach CV ≈ 1.4.

### Case 4: AI-drafted text that claimed more than the data showed (independent review)

**What the AI wrote:** several statements in the drafted interpretations were stronger than the evidence: that the price outliers included MSI laptops (none did), that all 28 price outliers were "consistent with their specifications" (an ultrabook with a Core M processor and integrated graphics costs €3,100), that the bursting CV "matched theory" when the theoretical value had never been computed, and that the median price "roughly doubles" at each RAM step (the ratios are ×2.2, ×1.7 and ×1.7).

**What we checked:** three independent reviews, each by a fresh agent, re-computed each claim from the data. The second one also found a leftover theoretical value ("> 1.5") that had not been updated, an unsupported claim that laptop type is "statistically" linked to price (no test had been run), and a data-quality problem the audit had missed (business laptops labeled "Netbook"). The third found remaining inconsistencies (a prose decision rule that did not match the tested threshold, assertions run on rounded values, a missing limitation about non-independent rows) and asked for a temporal check that is not true by construction, which we added (a KS test of the quiet intervals between bursts).

**Final decision:** every statement was corrected or softened, and missing evidence was added to the notebooks (theoretical CV of the bursting neuron, pairwise tests between storage types, median storage per group, theoretical SD of the Poisson rate, Fano factors, a Kruskal–Wallis test and η² for laptop type, and figures in the final report). AI-written interpretation has to be checked against the output as carefully as AI-written code.

---

## Working log (one entry per significant AI interaction)

### Log entry: Junia, Q2-D

```
Date: 01.12.2026
Member: Junia
Section: Q2-D (unusual observations)
Prompt (summary): asked Claude to guide me step by step through outlier detection on the laptop prices.
What the AI produced: code for the IQR rule, a log-scale sensitivity check, a figure, a with/without comparison table, and checks for unusual values in other columns.
What I changed and why: removed a leftover template comment after pasting; ran every cell myself and compared each output to the expected values.
How I verified it: all outputs matched (28 outliers, 1 on the log scale, comparison table); the notebook ran end to end with Run all.
Did I challenge anything? Yes – before seeing the results I expected the median to change more than the mean when removing outliers. The comparison table showed the opposite (mean −4.7%, median −1.2%), so we report the median and Spearman ρ as the robust statistics.
```

### Log entry: Yonatan, Q1 and Q2-C/E

```
Dates: 15.11–01.12.2026
Member: Yonatan
Sections: project plan and setup, Q1 A–D and interpretation, Q2 C and E
Prompt (summary): asked Claude to plan the project, set up the repository, and build each section step by step with explanations.
What the AI produced: work plan and Gantt chart, repository template, model code, checks, figures and draft text.
What I changed and why: chose the shared 10 Hz rate and random burst timing in Q1; decided to take over Q1-B and Q2-C/E when teammates were unavailable; reviewed and merged teammates' work.
How I verified it: ran every section in Colab and compared outputs with the expected values; ran the jitter_frac experiment (0.02 → 0.3) to see the effect of the parameter myself.
Did I challenge anything? See section 5. Before submission I also ran an independent AI review of the whole repository and fixed what it found (section 5, Case 4).
```

### Log entry: Yahli, Q2-A and Q2-B

```
Not available: Yahli could not be reached before submission because of a family emergency.
Her notebook sections were reviewed by Yonatan: they run end to end in a clean environment, and every transformation is validated with assert statements in the notebook itself.
```
