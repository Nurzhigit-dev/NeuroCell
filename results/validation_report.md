# NeuroCell paper decision

**No-go for the conference paper.** Nine channels clearly led at eight targets on S1–S14. The electrode ranking from S1–S3 changed on S9–S14, which fails the scientific gate in the [validation plan](validation_plan.md). Continue with the January technical note. The failed gate does not justify the 4–6-page submission, the $70 fee ($50 for IEEE members), or in-person presentation on February 24–26.

## Figure 3 and the electrode control

All 14 subject files were available from the benchmark mirror. The files and montage matched the published mirror checksums. The analysis used the existing 1 s window (samples 160–409, zero-based), a 6–90 Hz bandpass, and five reference harmonics. Target counts were 2, 3, 4, 5, 6, 7, 8, 12, 20, and 40. Each trial used 20 seeded random draws per count and the single possible 40-target subset. All electrode sets shared the same draws.

| Set | S1–S3 | S9–S14 | S1–S14 |
|---|---:|---:|---:|
| 9 channels | 82.03% | 74.42% | 76.38% |
| 2 channels (O1 + O2) | 52.17% | 43.53% | 48.47% |
| 1 channel (Oz) | 62.49% | 41.35% | 51.98% |

At eight targets the pooled nine-channel advantage was 27.91 percentage points over O1 + O2 (paired 95% CI 17.45–38.36) and 24.40 over Oz (12.46–36.35). Compared with S1–S3, the pooled eight-target accuracies fell by 5.65, 3.70, and 10.51 points for the nine-, two-, and one-channel sets, respectively. The [cohort comparison](../figures/fig03_cohort_comparison.png) shows the curves across all evaluated target counts.

Among the original control sets, O1 + O2 rose above Oz and O1 + Oz on held-out subjects. Oz alone reached 41.35%, below 43.53% for O1 + O2. The new Oz + POz set reached 58.22%, ahead of O1 + O2 by 14.69 points and second overall. POz alone reached 53.74%, third overall. The [electrode control table](electrode_control.csv) includes each held-out subject and the S1–S3 means.

## Figure 4 and reproducibility

The pooled O1 + O2 accuracy of 48.47% puts the full eight-target fallback below the model's 50% threshold. Each guesser has some probability of needing that fallback, so none has a finite expected time or an optimal count of recommendations in this model. The nine-channel eight-target baseline is 1.90 s per action. Figure 4 shows that baseline and labels the unusable fallback. The original S1–S3 input still gives the original finite optima.

| Paper criterion | Result |
|---|---|
| Figure 3 separates nine channels from both reduced sets and the control preserves the ranking | **Fail.** The Figure 3 separation passed. The original control ranking changed. |
| Figures 3 and 4 regenerate in one run without manual edits | **Pass.** Executed all five notebooks in order and regenerated Figures 3 and 4 in another clean output directory. Each notebook ran in a fresh in-process IPython kernel. |
| Rerunning gives the same three numbers | **Pass.** The figure PNGs and result CSVs were byte-identical across runs. |
| The author can explain every CCA line | **Author check pending.** The decoder and its numerical equivalence were checked. |

## CCA walkthrough

1. `refs` converts sample indices to seconds. Each harmonic multiplies the target frequency by its harmonic number, then converts the phase to radians. Its sine and cosine columns let CCA match oscillations at that frequency with any phase. Stacking the columns gives 250 samples by ten reference signals for each candidate.
2. `centered_basis` subtracts each column's mean, then takes the reduced QR factorization. The Q columns are orthonormal and describe the centered data's column space. The triangular R factor can be discarded because only the space enters the correlation calculation.
3. `reference_bases` builds one Q matrix per candidate and stacks all 40 matrices. The references can be reused for every trial.
4. `cca_scores` builds the trial's EEG Q matrix and computes `Q_EEG.T @ Q_reference` for all candidates. These products measure how closely the two spaces align. The SVD gives their canonical correlations. The largest singular value is the strongest correlation attainable by a linear combination of EEG channels and a linear combination of reference columns.
5. `count_correct` looks up the scores for the candidates in each random subset. `argmax` picks the strongest candidate and the prediction is checked against the true target stored in the subset's first column.

The batched implementation agreed with the original scalar CCA routine on 3,600 scores from nine real trials across S1, S9, and S14. It also reproduced the original S1–S3 curve at every sampled target count and the published means for all eight original electrode configurations.
