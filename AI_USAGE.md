# AI Usage Documentation

This file documents how AI tools were used in Mini-Project 1, as required by the project guidelines.
Each team member keeps a log during their work (template at the bottom), and the project manager compiles it into the sections below before submission.

## 1. AI tools used

| Tool | Used by | Purpose |
|------|---------|---------|
| _e.g. Claude_ | _name_ | _e.g. project planning, code drafts, explanations_ |

## 2. Tasks delegated to AI

<!-- Which parts of the work were drafted or assisted by AI, per question/section. -->

### Q1: Neural spikes

-

### Q2: Laptop analysis

-

## 3. Examples of important AI-generated code or suggestions

<!-- 2–4 representative examples. Quote the prompt briefly and show the key code or suggestion. -->

### Example 1

**Prompt (summary):**

**AI output (key part):**

```python

```

**What we kept / changed:**

## 4. How results were verified

<!-- For each significant AI contribution: how did we know it was correct? Tests, assertions, hand-checked values, comparison with theory, plots. -->

-

## 5. Assumptions, mistakes or suggestions we challenged

<!-- REQUIRED: at least one example of an AI assumption, mistake or suggestion that we challenged, modified or independently verified. -->

### Case 1

**What the AI suggested:**

**Why we questioned it:**

**What we checked:**

**Final decision:**

---

## Working log (one entry per significant AI interaction)

Copy this block for each entry. Keep entries short; the sections above are written from them.

```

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
Date:
Member:
Section: (e.g. Q1-A, Q2-B)
Prompt (summary):
What the AI produced:
What I changed and why:
How I verified it:
Did I challenge anything? (yes/no + what)
```
