# NeuroCell

A research on how many options should AI pick in SSVEP brain-computer interface for robotic arm control, and how much AI can compensate the cheap hardware.

> **Status: work in progress (Dec 2026).** 

## Research question

When an AI narrows down the user's likely choices, what is the optimal number of AI top picks? To what extent can AI compensate for the accuracy loss of simpler hardware, that is, fewer EEG channels?

## What's done so far


| Notebook | What it does |
|---|---|
| `01_fourier.ipynb` | FFT demonstration using synthetic signals; sampling and frequency resolution |
| `02_first_look.ipynb` | First look at real EEG data and frequency spectra |
| `03_cca.ipynb` | CCA decoder (sine/cosine references, 5 harmonics); accuracy vs. window length |
| `04_targets.ipynb` | Accuracy vs. number of targets; 9-, 2- and 1-channel sets; electrode control |
| `05_tradeoff.ipynb` | Expected time per action vs. number of AI top picks; reads accuracies from `results/P_table.csv` |


Outputs are in `figures/` and `results/` (`P_table.csv`, `electrode_control.csv`).

## Data

[Tsinghua SSVEP benchmark](https://bci.med.tsinghua.edu.cn/download.html): 35 subjects, 40 targets (8–15.8 Hz), 250 Hz.
Wang et al., "A benchmark dataset for SSVEP-based brain–computer interfaces", IEEE TNSRE, 2017.
The data is **not included** in this repo (`data/` is git-ignored). Download it and put it in `data/`.

## Preliminary results (S1–S3, 1 s window, 8 targets, mean accuracy)

| Electrodes | Accuracy |
|---|---|
| 9 channels (parieto-occipital area) | 82.03% |
| 1 channel (Oz) | 62.49% |
| 2 channels (O1 + O2) | 52.17% |

- On average, every electrode set containing Oz beat every set without it. Placement mattered more than channel count here, though per subject it is not uniform (S1 has O1+O2 slightly above Oz).
- In the simulated-AI model, a good AI (right action is its top pick 70% of the time) cuts the expected time per action from 23.04 s to 3.72 s (6.2×) against the O1+O2 baseline. That baseline is barely above the model's 50% usability limit, so the speedup is inflated. Against a stronger baseline it is smaller.

![Accuracy vs targets](figures/fig03_accuracy_vs_targets.png)
![Trade-off model](figures/fig04_tradeoff.png)

## Limitations

- Only 3 subjects, and S1–S8 are experienced BCI users.
- The AI is **simulated**, not a real model. The time figures are model estimates, not measured times.
- The benchmark used screen flicker at 8–15.8 Hz, while my planned LED tags will flicker at 26–45 Hz.
- The expected-time trade-off model is only usable when P(8) > 50%. Any channel set with P(8) <= 50% is marked as unusable at 8 targets. No finite expected time or speedup is reported for that set.


## Next steps

1. Validate on S9–S14 with the electrode sets fixed in advance (a held-out test of the placement finding).
2. Build the full offline study, then a real low-cost EEG headband.
3. Replace the simulated AI with a real recommender.

## How to run

1. Install: `numpy`, `scipy`, `pandas`, `matplotlib`, `jupyter`, `scikit-learn`.
2. Put the dataset in `data/`.
3. Run notebooks `01` to `05` in order (Restart & Run All).

## Files

- [`files/NeuroCell_summary_Dec2026.pdf`](files/NeuroCell_summary_Dec2026.pdf): one-page summary
- [`files/glossary.md`](files/glossary.md): short glossary (EEG, SSVEP, CCA, ITR, ...)

## Author

Nurzhigit Berikbay, Astana IT University · berikbainurzhigit@gmail.com


