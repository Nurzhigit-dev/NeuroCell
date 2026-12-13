# Held-out electrode validation plan

Fixed before loading any S9–S14 data. Baseline repository commit: `7eb7380`.

- Figure 3 uses S1–S14. Compare it against S1–S3, and report S9–S14 separately. Average across subjects with equal weight. Reuse the existing 1 s CCA window, filter, target counts, target draws, and seed.
- The electrode control uses S9–S14 and the eight-target draws from Figure 3. Recompute S1–S3 with the same sets for comparison.
- Keep the original eight sets and their published S1–S3 rank order: 9 channels (rows 0–8), O1 + Oz + O2 (6, 7, 8), O1 + Oz (6, 7), Oz + O2 (7, 8), Oz (7), O1 + O2 (6, 8), O1 (6), O2 (8). Add POz (3) and Oz + POz (7, 3). Rows are zero-based within the nine-channel montage.
- For “clearly above,” require both paired subject-level 95% t intervals for the eight-target accuracy gaps (9 minus 2 channels, 9 minus 1 channel) to lie above zero.
- For “ranks the sets the same way,” require the original eight sets to retain their published order by mean accuracy. Also report whether Oz alone beats O1 + O2, whether all original Oz-containing sets beat all original sets without Oz, and whether the predeclared Oz + POz hypothesis holds. The two new sets had no published ranks.
- Skip subjects confirmed missing, record the cohort actually used, and distinguish missing files from download failures. Run the figure notebooks twice from fresh kernels and compare the eight-target values at full precision.
