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
| `04_targets.ipynb` | Accuracy vs. target count for S1–S14, cohort comparison, and the held-out electrode control |
| `05_tradeoff.ipynb` | Expected time per action vs. number of AI top picks; reads accuracies from `results/P_table.csv` |


Outputs are in `figures/` and `results/`. See the [validation report](results/validation_report.md) for the paper decision and the [validation plan](results/validation_plan.md) for the fixed electrode sets.

## Data

[Tsinghua SSVEP benchmark](https://bci.med.tsinghua.edu.cn/download.html): 35 subjects, 40 targets (8–15.8 Hz), 250 Hz.
Wang et al., "A benchmark dataset for SSVEP-based brain–computer interfaces", IEEE TNSRE, 2017.
Place the extracted `S1.mat` through `S14.mat`, `Freq_Phase.mat`, and `64-channels.loc` in the git-ignored `data/` directory. The subject files are also available from the [Zenodo benchmark mirror](https://zenodo.org/records/14865172).

## Results at eight targets

Mean classification accuracy with a 1 s window.

| Electrodes | S1–S3 | S9–S14 | S1–S14 |
|---|---:|---:|---:|
| 9 channels (parieto-occipital) | 82.03% | 74.42% | 76.38% |
| 2 channels (O1 + O2) | 52.17% | 43.53% | 48.47% |
| 1 channel (Oz) | 62.49% | 41.35% | 51.98% |

- Nine channels led in every cohort at eight targets. Oz alone fell below O1 + O2 on the held-out subjects. Oz + POz reached 58.22% and POz alone reached 53.74% on those subjects.
- The pooled O1 + O2 accuracy was 48.47%. With this full-menu fallback below the model's 50% threshold, Figure 4 reports no finite expected time or best recommendation count for any guesser.

![Accuracy vs targets](figures/fig03_accuracy_vs_targets.png)

[Compare the curves across cohorts](figures/fig03_cohort_comparison.png) · [Electrode control results](results/electrode_control.csv)

![Trade-off model](figures/fig04_tradeoff.png)

## Limitations

- The offline analysis includes 14 of the 35 benchmark subjects. S1–S8 had prior BCI experience.
- The AI is **simulated**, not a real model. The time figures are model estimates, not measured times.
- The benchmark used screen flicker at 8–15.8 Hz, while my planned LED tags will flicker at 26–45 Hz.
- The expected-time trade-off model is only usable when P(8) > 50%. Any channel set with P(8) <= 50% is marked as unusable at 8 targets. No finite expected time or speedup is reported for that set.


## Next steps

1. Build the full offline study, then a real low-cost EEG headband.
2. Replace the simulated AI with a real recommender.

## How to run

1. Install: `numpy`, `scipy`, `pandas`, `matplotlib`, `jupyter`, `scikit-learn`.
2. Put the dataset in `data/`.
3. Run notebooks `01` to `05` in order (Restart & Run All). To regenerate Figures 3 and 4 together from the repository root, run:

   ```bash
   jupyter nbconvert --to notebook --execute --ExecutePreprocessor.timeout=600 \
     --output-dir=.ipynb_checkpoints 04_targets.ipynb 05_tradeoff.ipynb
   ```

## Files

- [`files/NeuroCell_summary_Dec2026.pdf`](files/NeuroCell_summary_Dec2026.pdf): one-page summary
- [`files/glossary.md`](files/glossary.md): short glossary (EEG, SSVEP, CCA, ITR, ...)

## Author

Nurzhigit Berikbay, Astana IT University · berikbainurzhigit@gmail.com


