# E14 - one-pass ablation of HWDS-2: results

Generated 2026-12-05T09:20:34 by `code/e14_onepass.py --part report`. Every number below is in `E14_numbers.json`.


## Main test set (T-main, synthetic corruption of real spectra)

| Set | Method | SNR (dB) | Recall % | Precision % | False peaks |
|---|---|---|---|---|---|
| tmain_seed0 | Stage 1 | 3.88 | 80.5 | 59.5 | 3.19 |
| tmain_seed0 | GAT+BM1D | 8.31 | 77.1 | 90.0 | 3.00 |
| tmain_seed0 | U-Net (raw) | 13.52 | 87.5 | 91.2 | 1.05 |
| tmain_seed0 | U-Net (raw, large) | 13.56 | 86.3 | 91.6 | 0.92 |
| tmain_seed0 | U-Net (Stage 1) | 13.30 | 86.5 | 90.8 | 0.91 |
| tmain_seed0 | Diffusion (raw) | 12.84 | 83.5 | 94.1 | 0.79 |
| tmain_seed0 | HWDS (v1) | 11.96 | 80.0 | 93.4 | 1.25 |
| tmain_seed0 | HWDS-2, one-pass R only | 13.90 | 87.3 | 92.8 | 0.85 |
| tmain_seed0 | HWDS-2 (full) | 14.41 | 86.9 | 94.5 | 0.50 |
| tmain_seed1 | Stage 1 | 3.88 | 80.5 | 59.5 | 3.19 |
| tmain_seed1 | GAT+BM1D | 8.31 | 77.1 | 90.0 | 3.00 |
| tmain_seed1 | U-Net (raw) | 13.31 | 88.1 | 89.0 | 1.28 |
| tmain_seed1 | U-Net (raw, large) | 13.28 | 86.4 | 90.5 | 1.00 |
| tmain_seed1 | U-Net (Stage 1) | 12.95 | 86.1 | 88.1 | 1.10 |
| tmain_seed1 | Diffusion (raw) | 12.97 | 84.6 | 93.0 | 1.03 |
| tmain_seed1 | HWDS (v1) | 11.64 | 80.9 | 89.6 | 1.69 |
| tmain_seed1 | HWDS-2, one-pass R only | 13.84 | 88.3 | 90.8 | 1.08 |
| tmain_seed1 | HWDS-2 (full) | 14.31 | 87.3 | 91.9 | 0.68 |
| tmain_seed2 | Stage 1 | 3.88 | 80.5 | 59.5 | 3.19 |
| tmain_seed2 | GAT+BM1D | 8.31 | 77.1 | 90.0 | 3.00 |
| tmain_seed2 | U-Net (raw) | 13.25 | 88.2 | 90.0 | 1.38 |
| tmain_seed2 | U-Net (raw, large) | 13.64 | 86.3 | 90.0 | 1.04 |
| tmain_seed2 | U-Net (Stage 1) | 13.10 | 87.0 | 88.8 | 1.16 |
| tmain_seed2 | Diffusion (raw) | 12.85 | 83.9 | 93.4 | 0.99 |
| tmain_seed2 | HWDS (v1) | 11.59 | 80.4 | 92.8 | 1.53 |
| tmain_seed2 | HWDS-2, one-pass R only | 14.05 | 87.5 | 91.2 | 0.92 |
| tmain_seed2 | HWDS-2 (full) | 14.54 | 87.7 | 92.2 | 0.71 |
| tmain_r20260711_seed0 | Stage 1 | 3.86 | 80.7 | 58.3 | 3.35 |
| tmain_r20260711_seed0 | GAT+BM1D | 8.35 | 79.0 | 87.9 | 3.06 |
| tmain_r20260711_seed0 | U-Net (raw) | 13.55 | 88.2 | 91.2 | 1.04 |
| tmain_r20260711_seed0 | U-Net (raw, large) | 13.56 | 87.9 | 92.6 | 0.71 |
| tmain_r20260711_seed0 | U-Net (Stage 1) | 13.11 | 87.2 | 91.3 | 1.09 |
| tmain_r20260711_seed0 | Diffusion (raw) | 12.89 | 83.5 | 92.2 | 0.67 |
| tmain_r20260711_seed0 | HWDS (v1) | 11.97 | 79.3 | 92.7 | 0.95 |
| tmain_r20260711_seed0 | HWDS-2, one-pass R only | 13.95 | 87.6 | 93.0 | 0.68 |
| tmain_r20260711_seed0 | HWDS-2 (full) | 14.46 | 87.0 | 93.6 | 0.47 |
| tmain_r20260712_seed0 | Stage 1 | 3.97 | 81.8 | 62.9 | 2.94 |
| tmain_r20260712_seed0 | GAT+BM1D | 8.43 | 77.2 | 90.1 | 2.58 |
| tmain_r20260712_seed0 | U-Net (raw) | 13.58 | 89.0 | 91.9 | 1.20 |
| tmain_r20260712_seed0 | U-Net (raw, large) | 13.70 | 88.1 | 92.7 | 0.83 |
| tmain_r20260712_seed0 | U-Net (Stage 1) | 13.78 | 88.9 | 91.9 | 1.39 |
| tmain_r20260712_seed0 | Diffusion (raw) | 12.99 | 84.5 | 93.1 | 0.79 |
| tmain_r20260712_seed0 | HWDS (v1) | 12.22 | 81.9 | 93.4 | 1.15 |
| tmain_r20260712_seed0 | HWDS-2, one-pass R only | 14.23 | 89.0 | 92.0 | 0.78 |
| tmain_r20260712_seed0 | HWDS-2 (full) | 14.75 | 88.3 | 93.6 | 0.53 |

**Full HWDS-2 minus one-pass R (paired over spectra):**

| Set | dSNR (dB) | 95% CI | p | dRecall | dPrecision | dFalse peaks | full better on |
|---|---|---|---|---|---|---|---|
| tmain_seed0 | +0.509 | [+0.424, +0.594] | 9.2e-23 | -0.4 | +1.7 | -0.35 | 158/200 |
| tmain_seed1 | +0.472 | [+0.393, +0.556] | 1.2e-23 | -1.0 | +1.1 | -0.41 | 167/200 |
| tmain_seed2 | +0.491 | [+0.414, +0.572] | 1.2e-23 | +0.2 | +1.0 | -0.20 | 162/200 |
| tmain_r20260711_seed0 | +0.505 | [+0.423, +0.591] | 1.7e-22 | -0.7 | +0.6 | -0.21 | 159/200 |
| tmain_r20260712_seed0 | +0.517 | [+0.436, +0.600] | 3e-23 | -0.8 | +1.6 | -0.24 | 160/200 |

**One-pass R minus the best baseline (by SNR) on each set:**

| Set | best baseline | R - baseline dSNR (dB) | p | R rank among all rows |
|---|---|---|---|---|
| tmain_seed0 | U-Net (raw, large) (13.56) | +0.344 | 1.9e-05 | 2 of 9 |
| tmain_seed1 | U-Net (raw) (13.31) | +0.528 | 5.8e-09 | 2 of 9 |
| tmain_seed2 | U-Net (raw, large) (13.64) | +0.412 | 3.3e-05 | 2 of 9 |
| tmain_r20260711_seed0 | U-Net (raw, large) (13.56) | +0.391 | 2.8e-06 | 2 of 9 |
| tmain_r20260712_seed0 | U-Net (Stage 1) (13.78) | +0.451 | 0.00017 | 2 of 9 |

## Strict fingerprint-disjoint sets (secondary)

| Set | Method | SNR (dB) | Recall % | Precision % | False peaks |
|---|---|---|---|---|---|
| strictU_seed0 | Stage 1 | 3.49 | 73.3 | 65.3 | 2.23 |
| strictU_seed0 | GAT+BM1D | 8.27 | 62.2 | 94.2 | 0.85 |
| strictU_seed0 | U-Net (raw) | 9.11 | 78.8 | 89.4 | 0.78 |
| strictU_seed0 | U-Net (raw, large) | 9.20 | 77.2 | 87.4 | 0.75 |
| strictU_seed0 | U-Net (Stage 1) | 8.43 | 73.6 | 87.4 | 0.72 |
| strictU_seed0 | Diffusion (raw) | 9.52 | 70.0 | 90.4 | 0.70 |
| strictU_seed0 | HWDS (v1) | 8.61 | 62.3 | 92.1 | 0.55 |
| strictU_seed0 | HWDS-2, one-pass R only | 9.14 | 71.2 | 91.1 | 0.65 |
| strictU_seed0 | HWDS-2 (full) | 9.17 | 70.3 | 93.4 | 0.38 |
| strictU_seed1 | Stage 1 | 3.49 | 73.3 | 65.3 | 2.23 |
| strictU_seed1 | GAT+BM1D | 8.27 | 62.2 | 94.2 | 0.85 |
| strictU_seed1 | U-Net (raw) | 9.05 | 74.0 | 87.5 | 0.82 |
| strictU_seed1 | U-Net (raw, large) | 8.89 | 71.6 | 89.7 | 0.85 |
| strictU_seed1 | U-Net (Stage 1) | 8.19 | 71.0 | 84.5 | 0.78 |
| strictU_seed1 | Diffusion (raw) | 9.48 | 70.5 | 91.5 | 0.47 |
| strictU_seed1 | HWDS (v1) | 8.34 | 63.7 | 87.4 | 0.68 |
| strictU_seed1 | HWDS-2, one-pass R only | 9.03 | 72.8 | 85.2 | 0.75 |
| strictU_seed1 | HWDS-2 (full) | 9.09 | 72.9 | 85.7 | 0.53 |
| strictU_seed2 | Stage 1 | 3.49 | 73.3 | 65.3 | 2.23 |
| strictU_seed2 | GAT+BM1D | 8.27 | 62.2 | 94.2 | 0.85 |
| strictU_seed2 | U-Net (raw) | 9.56 | 74.0 | 87.6 | 0.90 |
| strictU_seed2 | U-Net (raw, large) | 9.52 | 79.0 | 87.9 | 0.75 |
| strictU_seed2 | U-Net (Stage 1) | 8.40 | 70.4 | 89.1 | 0.70 |
| strictU_seed2 | Diffusion (raw) | 9.74 | 70.3 | 92.3 | 0.42 |
| strictU_seed2 | HWDS (v1) | 8.32 | 60.7 | 93.7 | 0.50 |
| strictU_seed2 | HWDS-2, one-pass R only | 9.47 | 77.0 | 86.9 | 0.82 |
| strictU_seed2 | HWDS-2 (full) | 9.53 | 75.5 | 87.6 | 0.62 |
| strictPu_seed0 | Stage 1 | 5.02 | 65.5 | 66.3 | 4.22 |
| strictPu_seed0 | GAT+BM1D | 8.94 | 57.9 | 85.5 | 2.75 |
| strictPu_seed0 | U-Net (raw) | 9.67 | 70.6 | 83.2 | 1.88 |
| strictPu_seed0 | U-Net (raw, large) | 9.48 | 74.3 | 84.8 | 2.08 |
| strictPu_seed0 | U-Net (Stage 1) | 8.09 | 71.9 | 80.0 | 2.70 |
| strictPu_seed0 | Diffusion (raw) | 9.68 | 67.8 | 85.6 | 1.68 |
| strictPu_seed0 | HWDS (v1) | 8.38 | 63.1 | 85.5 | 2.30 |
| strictPu_seed0 | HWDS-2, one-pass R only | 9.39 | 77.7 | 82.8 | 2.12 |
| strictPu_seed0 | HWDS-2 (full) | 9.38 | 72.3 | 88.8 | 1.15 |
| strictPu_seed1 | Stage 1 | 5.02 | 65.5 | 66.3 | 4.22 |
| strictPu_seed1 | GAT+BM1D | 8.94 | 57.9 | 85.5 | 2.75 |
| strictPu_seed1 | U-Net (raw) | 9.27 | 73.4 | 80.7 | 2.35 |
| strictPu_seed1 | U-Net (raw, large) | 9.55 | 72.0 | 86.9 | 1.68 |
| strictPu_seed1 | U-Net (Stage 1) | 8.17 | 69.0 | 76.9 | 3.50 |
| strictPu_seed1 | Diffusion (raw) | 9.59 | 65.2 | 88.7 | 1.18 |
| strictPu_seed1 | HWDS (v1) | 8.19 | 65.6 | 79.5 | 2.60 |
| strictPu_seed1 | HWDS-2, one-pass R only | 9.41 | 72.9 | 81.3 | 2.40 |
| strictPu_seed1 | HWDS-2 (full) | 9.39 | 66.6 | 87.9 | 1.38 |
| strictPu_seed2 | Stage 1 | 5.02 | 65.5 | 66.3 | 4.22 |
| strictPu_seed2 | GAT+BM1D | 8.94 | 57.9 | 85.5 | 2.75 |
| strictPu_seed2 | U-Net (raw) | 8.99 | 71.1 | 86.2 | 1.80 |
| strictPu_seed2 | U-Net (raw, large) | 9.25 | 67.6 | 89.9 | 1.15 |
| strictPu_seed2 | U-Net (Stage 1) | 7.91 | 68.6 | 85.3 | 2.35 |
| strictPu_seed2 | Diffusion (raw) | 9.55 | 65.3 | 88.4 | 1.25 |
| strictPu_seed2 | HWDS (v1) | 8.21 | 61.7 | 83.4 | 2.80 |
| strictPu_seed2 | HWDS-2, one-pass R only | 9.42 | 73.7 | 84.7 | 1.77 |
| strictPu_seed2 | HWDS-2 (full) | 9.39 | 68.3 | 89.4 | 1.12 |
| strictMOX_seed0 | Stage 1 | 6.99 | 90.0 | 65.2 | 1.98 |
| strictMOX_seed0 | GAT+BM1D | 12.65 | 80.2 | 88.6 | 0.65 |
| strictMOX_seed0 | U-Net (raw) | 9.19 | 89.2 | 60.0 | 2.95 |
| strictMOX_seed0 | U-Net (raw, large) | 10.16 | 90.6 | 62.8 | 2.80 |
| strictMOX_seed0 | U-Net (Stage 1) | 8.54 | 83.8 | 57.3 | 2.98 |
| strictMOX_seed0 | Diffusion (raw) | 11.17 | 87.6 | 82.8 | 0.95 |
| strictMOX_seed0 | HWDS (v1) | 10.10 | 84.1 | 80.5 | 1.18 |
| strictMOX_seed0 | HWDS-2, one-pass R only | 8.71 | 91.9 | 55.8 | 3.80 |
| strictMOX_seed0 | HWDS-2 (full) | 8.32 | 86.4 | 72.8 | 1.73 |
| strictMOX_seed1 | Stage 1 | 6.99 | 90.0 | 65.2 | 1.98 |
| strictMOX_seed1 | GAT+BM1D | 12.65 | 80.2 | 88.6 | 0.65 |
| strictMOX_seed1 | U-Net (raw) | 9.11 | 91.3 | 58.2 | 3.08 |
| strictMOX_seed1 | U-Net (raw, large) | 9.27 | 88.2 | 64.3 | 2.40 |
| strictMOX_seed1 | U-Net (Stage 1) | 8.14 | 89.7 | 52.7 | 4.28 |
| strictMOX_seed1 | Diffusion (raw) | 10.92 | 83.8 | 86.5 | 0.70 |
| strictMOX_seed1 | HWDS (v1) | 9.69 | 86.3 | 75.7 | 1.48 |
| strictMOX_seed1 | HWDS-2, one-pass R only | 9.95 | 87.8 | 60.3 | 2.58 |
| strictMOX_seed1 | HWDS-2 (full) | 9.58 | 78.4 | 78.4 | 1.02 |
| strictMOX_seed2 | Stage 1 | 6.99 | 90.0 | 65.2 | 1.98 |
| strictMOX_seed2 | GAT+BM1D | 12.65 | 80.2 | 88.6 | 0.65 |
| strictMOX_seed2 | U-Net (raw) | 9.06 | 88.0 | 63.1 | 2.65 |
| strictMOX_seed2 | U-Net (raw, large) | 8.65 | 87.9 | 54.4 | 3.33 |
| strictMOX_seed2 | U-Net (Stage 1) | 7.86 | 85.8 | 53.7 | 3.65 |
| strictMOX_seed2 | Diffusion (raw) | 10.97 | 87.0 | 82.4 | 1.00 |
| strictMOX_seed2 | HWDS (v1) | 10.23 | 87.4 | 77.9 | 1.38 |
| strictMOX_seed2 | HWDS-2, one-pass R only | 9.35 | 89.9 | 59.5 | 2.80 |
| strictMOX_seed2 | HWDS-2 (full) | 9.05 | 82.2 | 76.7 | 1.18 |

**Full HWDS-2 minus one-pass R (paired over spectra):**

| Set | dSNR (dB) | 95% CI | p | dRecall | dPrecision | dFalse peaks | full better on |
|---|---|---|---|---|---|---|---|
| strictU_seed0 | +0.028 | [-0.047, +0.106] | 0.65 | -0.8 | +2.3 | -0.28 | 21/40 |
| strictU_seed1 | +0.056 | [-0.048, +0.158] | 0.26 | +0.1 | +0.5 | -0.23 | 23/40 |
| strictU_seed2 | +0.063 | [-0.045, +0.179] | 0.54 | -1.5 | +0.7 | -0.20 | 21/40 |
| strictPu_seed0 | -0.018 | [-0.099, +0.063] | 0.75 | -5.4 | +6.0 | -0.97 | 18/40 |
| strictPu_seed1 | -0.021 | [-0.133, +0.091] | 0.69 | -6.4 | +6.6 | -1.02 | 18/40 |
| strictPu_seed2 | -0.025 | [-0.135, +0.094] | 0.28 | -5.4 | +4.6 | -0.65 | 15/40 |
| strictMOX_seed0 | -0.383 | [-0.455, -0.311] | 1e-10 | -5.5 | +17.1 | -2.08 | 3/40 |
| strictMOX_seed1 | -0.367 | [-0.470, -0.257] | 3.5e-07 | -9.4 | +18.1 | -1.55 | 7/40 |
| strictMOX_seed2 | -0.298 | [-0.363, -0.231] | 3.2e-09 | -7.8 | +17.1 | -1.62 | 4/40 |

**One-pass R minus the best baseline (by SNR) on each set:**

| Set | best baseline | R - baseline dSNR (dB) | p | R rank among all rows |
|---|---|---|---|---|
| strictU_seed0 | Diffusion (raw) (9.52) | -0.377 | 0.057 | 4 of 9 |
| strictU_seed1 | Diffusion (raw) (9.48) | -0.443 | 0.048 | 4 of 9 |
| strictU_seed2 | Diffusion (raw) (9.74) | -0.279 | 0.44 | 5 of 9 |
| strictPu_seed0 | Diffusion (raw) (9.68) | -0.290 | 0.024 | 4 of 9 |
| strictPu_seed1 | Diffusion (raw) (9.59) | -0.181 | 0.21 | 3 of 9 |
| strictPu_seed2 | Diffusion (raw) (9.55) | -0.132 | 0.22 | 2 of 9 |
| strictMOX_seed0 | GAT+BM1D (12.65) | -3.943 | 5.5e-12 | 6 of 9 |
| strictMOX_seed1 | GAT+BM1D (12.65) | -2.699 | 3.6e-12 | 3 of 9 |
| strictMOX_seed2 | GAT+BM1D (12.65) | -3.298 | 1.8e-12 | 4 of 9 |

## Low-count test on recorded spectra (binomial thinning, E7), model seed 0

| Set | Method | SNR (dB) | Recall % | Precision % | False peaks |
|---|---|---|---|---|---|
| tmain_A_seed0 | Stage 1 | 4.04 | 76.1 | 62.9 | 2.85 |
| tmain_A_seed0 | GAT+BM1D | 8.63 | 71.8 | 90.3 | 2.48 |
| tmain_A_seed0 | U-Net (raw) | 13.51 | 83.6 | 92.0 | 0.64 |
| tmain_A_seed0 | U-Net (raw, large) | 13.60 | 83.0 | 93.9 | 0.49 |
| tmain_A_seed0 | U-Net (Stage 1) | 13.18 | 82.2 | 91.5 | 0.80 |
| tmain_A_seed0 | Diffusion (raw) | 13.04 | 80.3 | 94.3 | 0.47 |
| tmain_A_seed0 | HWDS (v1) | 11.81 | 75.3 | 93.6 | 0.88 |
| tmain_A_seed0 | HWDS-2, one-pass R only | 13.89 | 83.1 | 94.9 | 0.52 |
| tmain_A_seed0 | HWDS-2 (full) | 14.23 | 82.4 | 96.0 | 0.34 |
| tmain_B_seed0 | Stage 1 | 8.62 | 81.4 | 79.1 | 1.32 |
| tmain_B_seed0 | GAT+BM1D | 12.86 | 79.2 | 95.7 | 0.76 |
| tmain_B_seed0 | U-Net (raw) | 16.70 | 89.2 | 93.6 | 0.35 |
| tmain_B_seed0 | U-Net (raw, large) | 16.93 | 87.6 | 95.6 | 0.32 |
| tmain_B_seed0 | U-Net (Stage 1) | 14.18 | 87.9 | 87.8 | 1.27 |
| tmain_B_seed0 | Diffusion (raw) | 16.66 | 88.6 | 93.1 | 0.51 |
| tmain_B_seed0 | HWDS (v1) | 13.07 | 87.4 | 87.8 | 2.23 |
| tmain_B_seed0 | HWDS-2, one-pass R only | 16.12 | 87.2 | 93.1 | 0.44 |
| tmain_B_seed0 | HWDS-2 (full) | 16.36 | 85.9 | 94.5 | 0.25 |
| strictU_A_seed0 | Stage 1 | 3.46 | 73.3 | 64.8 | 2.50 |
| strictU_A_seed0 | GAT+BM1D | 8.55 | 62.4 | 93.8 | 0.50 |
| strictU_A_seed0 | U-Net (raw) | 10.05 | 83.2 | 88.9 | 0.72 |
| strictU_A_seed0 | U-Net (raw, large) | 9.95 | 83.9 | 88.8 | 0.65 |
| strictU_A_seed0 | U-Net (Stage 1) | 9.02 | 73.9 | 86.8 | 0.80 |
| strictU_A_seed0 | Diffusion (raw) | 10.43 | 79.3 | 91.9 | 0.47 |
| strictU_A_seed0 | HWDS (v1) | 8.91 | 64.3 | 90.3 | 0.68 |
| strictU_A_seed0 | HWDS-2, one-pass R only | 10.00 | 78.7 | 89.6 | 0.60 |
| strictU_A_seed0 | HWDS-2 (full) | 10.07 | 79.3 | 91.0 | 0.47 |
| strictU_B_seed0 | Stage 1 | 9.83 | 86.1 | 75.2 | 1.82 |
| strictU_B_seed0 | GAT+BM1D | 12.36 | 69.4 | 98.3 | 0.10 |
| strictU_B_seed0 | U-Net (raw) | 12.02 | 94.0 | 90.4 | 0.72 |
| strictU_B_seed0 | U-Net (raw, large) | 11.45 | 93.0 | 85.0 | 1.02 |
| strictU_B_seed0 | U-Net (Stage 1) | 11.11 | 89.0 | 82.6 | 1.07 |
| strictU_B_seed0 | Diffusion (raw) | 13.23 | 88.0 | 92.2 | 0.50 |
| strictU_B_seed0 | HWDS (v1) | 10.48 | 90.9 | 87.8 | 0.70 |
| strictU_B_seed0 | HWDS-2, one-pass R only | 11.86 | 85.6 | 87.9 | 0.88 |
| strictU_B_seed0 | HWDS-2 (full) | 11.90 | 88.4 | 90.0 | 0.68 |
| strictPu_A_seed0 | Stage 1 | 4.83 | 69.2 | 70.6 | 4.12 |
| strictPu_A_seed0 | GAT+BM1D | 8.86 | 60.8 | 90.6 | 1.70 |
| strictPu_A_seed0 | U-Net (raw) | 9.36 | 74.3 | 89.2 | 1.02 |
| strictPu_A_seed0 | U-Net (raw, large) | 9.19 | 71.5 | 85.7 | 1.45 |
| strictPu_A_seed0 | U-Net (Stage 1) | 7.81 | 70.2 | 81.1 | 1.77 |
| strictPu_A_seed0 | Diffusion (raw) | 9.39 | 69.1 | 89.4 | 1.05 |
| strictPu_A_seed0 | HWDS (v1) | 7.90 | 62.2 | 88.4 | 1.38 |
| strictPu_A_seed0 | HWDS-2, one-pass R only | 9.15 | 74.1 | 86.8 | 1.27 |
| strictPu_A_seed0 | HWDS-2 (full) | 9.08 | 68.6 | 90.9 | 0.70 |
| strictPu_B_seed0 | Stage 1 | 10.29 | 88.9 | 76.2 | 4.25 |
| strictPu_B_seed0 | GAT+BM1D | 12.04 | 66.2 | 93.0 | 0.78 |
| strictPu_B_seed0 | U-Net (raw) | 11.19 | 83.9 | 90.7 | 1.05 |
| strictPu_B_seed0 | U-Net (raw, large) | 11.09 | 86.2 | 89.6 | 1.18 |
| strictPu_B_seed0 | U-Net (Stage 1) | 10.49 | 79.9 | 87.6 | 1.30 |
| strictPu_B_seed0 | Diffusion (raw) | 11.96 | 81.3 | 93.2 | 0.65 |
| strictPu_B_seed0 | HWDS (v1) | 11.13 | 82.5 | 88.4 | 1.23 |
| strictPu_B_seed0 | HWDS-2, one-pass R only | 11.12 | 84.1 | 88.3 | 1.25 |
| strictPu_B_seed0 | HWDS-2 (full) | 10.93 | 79.1 | 91.5 | 0.80 |
| strictMOX_A_seed0 | Stage 1 | 7.07 | 84.7 | 65.3 | 1.80 |
| strictMOX_A_seed0 | GAT+BM1D | 12.74 | 79.4 | 87.4 | 0.68 |
| strictMOX_A_seed0 | U-Net (raw) | 9.13 | 91.8 | 58.5 | 3.25 |
| strictMOX_A_seed0 | U-Net (raw, large) | 10.26 | 87.3 | 67.1 | 2.35 |
| strictMOX_A_seed0 | U-Net (Stage 1) | 8.53 | 85.7 | 61.1 | 2.80 |
| strictMOX_A_seed0 | Diffusion (raw) | 10.97 | 85.1 | 82.9 | 0.90 |
| strictMOX_A_seed0 | HWDS (v1) | 10.01 | 79.8 | 82.3 | 1.00 |
| strictMOX_A_seed0 | HWDS-2, one-pass R only | 8.64 | 92.7 | 59.9 | 3.35 |
| strictMOX_A_seed0 | HWDS-2 (full) | 8.21 | 83.2 | 74.6 | 1.40 |
| strictMOX_B_seed0 | Stage 1 | 12.40 | 95.4 | 60.6 | 2.95 |
| strictMOX_B_seed0 | GAT+BM1D | 16.43 | 82.0 | 90.6 | 0.55 |
| strictMOX_B_seed0 | U-Net (raw) | 10.31 | 90.5 | 64.1 | 2.52 |
| strictMOX_B_seed0 | U-Net (raw, large) | 11.43 | 91.2 | 75.0 | 1.62 |
| strictMOX_B_seed0 | U-Net (Stage 1) | 10.45 | 90.9 | 64.1 | 2.67 |
| strictMOX_B_seed0 | Diffusion (raw) | 13.76 | 84.2 | 87.6 | 0.60 |
| strictMOX_B_seed0 | HWDS (v1) | 12.48 | 90.1 | 71.0 | 2.17 |
| strictMOX_B_seed0 | HWDS-2, one-pass R only | 9.75 | 95.0 | 56.3 | 3.67 |
| strictMOX_B_seed0 | HWDS-2 (full) | 9.11 | 85.5 | 73.3 | 1.52 |

**Full HWDS-2 minus one-pass R (paired over spectra):**

| Set | dSNR (dB) | 95% CI | p | dRecall | dPrecision | dFalse peaks | full better on |
|---|---|---|---|---|---|---|---|
| tmain_A_seed0 | +0.343 | [+0.287, +0.400] | 3.1e-22 | -0.7 | +1.1 | -0.18 | 162/200 |
| tmain_B_seed0 | +0.239 | [+0.175, +0.305] | 8.6e-10 | -1.3 | +1.4 | -0.19 | 132/200 |
| strictU_A_seed0 | +0.070 | [-0.011, +0.160] | 0.33 | +0.7 | +1.3 | -0.12 | 23/40 |
| strictU_B_seed0 | +0.038 | [-0.061, +0.141] | 0.67 | +2.9 | +2.0 | -0.20 | 21/40 |
| strictPu_A_seed0 | -0.072 | [-0.138, -0.002] | 0.022 | -5.5 | +4.1 | -0.57 | 14/40 |
| strictPu_B_seed0 | -0.185 | [-0.277, -0.081] | 0.00015 | -4.9 | +3.2 | -0.45 | 9/40 |
| strictMOX_A_seed0 | -0.435 | [-0.494, -0.373] | 3.6e-12 | -9.5 | +14.7 | -1.95 | 1/40 |
| strictMOX_B_seed0 | -0.645 | [-0.713, -0.573] | 1.8e-12 | -9.5 | +17.0 | -2.15 | 0/40 |

**One-pass R minus the best baseline (by SNR) on each set:**

| Set | best baseline | R - baseline dSNR (dB) | p | R rank among all rows |
|---|---|---|---|---|
| tmain_A_seed0 | U-Net (raw, large) (13.60) | +0.288 | 0.00041 | 2 of 9 |
| tmain_B_seed0 | U-Net (raw, large) (16.93) | -0.809 | 1.7e-11 | 5 of 9 |
| strictU_A_seed0 | Diffusion (raw) (10.43) | -0.436 | 0.057 | 4 of 9 |
| strictU_B_seed0 | Diffusion (raw) (13.23) | -1.363 | 1.2e-07 | 5 of 9 |
| strictPu_A_seed0 | Diffusion (raw) (9.39) | -0.237 | 0.089 | 4 of 9 |
| strictPu_B_seed0 | GAT+BM1D (12.04) | -0.921 | 0.0061 | 5 of 9 |
| strictMOX_A_seed0 | GAT+BM1D (12.74) | -4.090 | 9.1e-12 | 6 of 9 |
| strictMOX_B_seed0 | GAT+BM1D (16.43) | -6.679 | 1.8e-12 | 8 of 9 |

## Low-count test, model seeds 1 and 2 (secondary)

| Set | Method | SNR (dB) | Recall % | Precision % | False peaks |
|---|---|---|---|---|---|
| tmain_A_seed1 | Stage 1 | 4.04 | 76.1 | 62.9 | 2.85 |
| tmain_A_seed1 | GAT+BM1D | 8.63 | 71.8 | 90.3 | 2.48 |
| tmain_A_seed1 | U-Net (raw) | 13.44 | 83.8 | 91.8 | 0.61 |
| tmain_A_seed1 | U-Net (raw, large) | 13.37 | 83.1 | 91.5 | 0.64 |
| tmain_A_seed1 | Diffusion (raw) | 12.94 | 81.3 | 93.5 | 0.65 |
| tmain_A_seed1 | HWDS-2, one-pass R only | 13.73 | 84.2 | 91.5 | 0.67 |
| tmain_A_seed1 | HWDS-2 (full) | 14.03 | 83.8 | 93.4 | 0.43 |
| tmain_B_seed1 | Stage 1 | 8.62 | 81.4 | 79.1 | 1.32 |
| tmain_B_seed1 | GAT+BM1D | 12.86 | 79.2 | 95.7 | 0.76 |
| tmain_B_seed1 | U-Net (raw) | 16.97 | 87.5 | 97.1 | 0.26 |
| tmain_B_seed1 | U-Net (raw, large) | 16.44 | 84.9 | 94.1 | 0.34 |
| tmain_B_seed1 | Diffusion (raw) | 16.63 | 90.4 | 94.7 | 0.49 |
| tmain_B_seed1 | HWDS-2, one-pass R only | 15.79 | 88.6 | 93.3 | 0.47 |
| tmain_B_seed1 | HWDS-2 (full) | 15.89 | 88.1 | 92.6 | 0.33 |
| tmain_A_seed2 | Stage 1 | 4.04 | 76.1 | 62.9 | 2.85 |
| tmain_A_seed2 | GAT+BM1D | 8.63 | 71.8 | 90.3 | 2.48 |
| tmain_A_seed2 | U-Net (raw) | 13.37 | 84.9 | 92.7 | 0.73 |
| tmain_A_seed2 | U-Net (raw, large) | 13.73 | 83.7 | 94.1 | 0.59 |
| tmain_A_seed2 | Diffusion (raw) | 12.94 | 80.5 | 94.4 | 0.55 |
| tmain_A_seed2 | HWDS-2, one-pass R only | 13.86 | 83.9 | 91.8 | 0.53 |
| tmain_A_seed2 | HWDS-2 (full) | 14.13 | 83.1 | 93.0 | 0.34 |
| tmain_B_seed2 | Stage 1 | 8.62 | 81.4 | 79.1 | 1.32 |
| tmain_B_seed2 | GAT+BM1D | 12.86 | 79.2 | 95.7 | 0.76 |
| tmain_B_seed2 | U-Net (raw) | 16.78 | 90.5 | 94.4 | 0.41 |
| tmain_B_seed2 | U-Net (raw, large) | 16.99 | 89.1 | 94.9 | 0.47 |
| tmain_B_seed2 | Diffusion (raw) | 16.50 | 90.0 | 94.1 | 0.56 |
| tmain_B_seed2 | HWDS-2, one-pass R only | 16.20 | 87.1 | 92.0 | 0.60 |
| tmain_B_seed2 | HWDS-2 (full) | 16.33 | 87.1 | 93.1 | 0.45 |

**Full HWDS-2 minus one-pass R (paired over spectra):**

| Set | dSNR (dB) | 95% CI | p | dRecall | dPrecision | dFalse peaks | full better on |
|---|---|---|---|---|---|---|---|
| tmain_A_seed1 | +0.302 | [+0.249, +0.357] | 1.1e-19 | -0.4 | +1.9 | -0.23 | 154/200 |
| tmain_B_seed1 | +0.102 | [+0.032, +0.173] | 0.029 | -0.5 | -0.7 | -0.14 | 109/200 |
| tmain_A_seed2 | +0.272 | [+0.216, +0.330] | 1.9e-15 | -0.8 | +1.2 | -0.18 | 148/200 |
| tmain_B_seed2 | +0.136 | [+0.072, +0.201] | 0.00015 | -0.1 | +1.1 | -0.16 | 117/200 |

**One-pass R minus the best baseline (by SNR) on each set:**

| Set | best baseline | R - baseline dSNR (dB) | p | R rank among all rows |
|---|---|---|---|---|
| tmain_A_seed1 | U-Net (raw) (13.44) | +0.297 | 0.00028 | 2 of 7 |
| tmain_B_seed1 | U-Net (raw) (16.97) | -1.183 | 4.8e-25 | 5 of 7 |
| tmain_A_seed2 | U-Net (raw, large) (13.73) | +0.128 | 0.094 | 2 of 7 |
| tmain_B_seed2 | U-Net (raw, large) (16.99) | -0.793 | 2.3e-15 | 5 of 7 |

## Validation (selection domain; context only)

| Set | full SNR | R SNR | full - R | p |
|---|---|---|---|---|
| val_seed0 | 21.654 | 21.300 | +0.354 | 4.4e-14 |
| fval_seed0 | 16.746 | 16.176 | +0.570 | 7.7e-16 |
| val_seed1 | 21.411 | 21.101 | +0.310 | 7.1e-13 |
| fval_seed1 | 16.444 | 15.975 | +0.469 | 2.2e-14 |
| val_seed2 | 21.416 | 21.135 | +0.282 | 5.9e-10 |
| fval_seed2 | 16.283 | 15.866 | +0.417 | 5.6e-14 |

## Runtime (one session, NVIDIA GeForce RTX 5060 Ti)

| Method | batch 1 (ms/spectrum) | batch 32 (ms/spectrum) | NFE | incl. Stage 1 |
|---|---|---|---|---|
| STAGE1 | 0.14 | 0.16 | 0 |  |
| UNET_RAW | 2.90 | 0.12 | 1 | False |
| UNET_RAW_L | 2.83 | 0.15 | 1 | False |
| HWDS2 | 64.01 | 17.27 | 201 | True |
| HWDS2_R | 2.88 | 0.26 | 1 | True |
| HWDS2_R_net_only | 2.63 | 0.11 | 1 | False |

Parameters: R 446,209, D 330,105, total 776,314.

