# Experiment Register

None has run. All caps are **provisional and untested**: they are spending limits, not performance estimates, and are revised after E6. One GPU-hour here means one T4 for one hour. Code starts only after R0 approval. All experiments follow D-004.

| ID | Experiment | Output | Provisional GPU-hour cap | Depends on | Status |
|---|---|---|---|---|---|
| E0 | Data manifest and license checker | Valid manifest and external-tool register for first dataset | 0 | D-005 | Planned |
| E1 | Synthetic video generator (shapes, collisions, text labels, held-out combinations) | Dataset + ground truth | 0 | D-006 | Planned |
| E6 | Throughput and memory benchmark on T4 | GPU-hours per training step by size | 2 | E1 | Planned |
| E7 | Checkpoint and resume across sessions | Identical loss curve within tolerance | 3 | E1 | Planned |
| E2 | Tokenizer comparison | Reconstruction and latent size table | 20 | E6 | Planned |
| E3 | Diffusion vs rectified flow (uniform and logit-normal timesteps) | Quality vs sampling steps | 20 | E2 | Planned |
| E4 | Factorized vs full attention | Quality and coherence per GPU-hour | 30 | E3 | Planned |
| E5 | Text encoder routes (encoder at most 25M parameters, 1B pretraining tokens) | Held-out prompt accuracy | 30 | E3 | Planned |
| E8 | Motion target; physics and identity probes | Probe scores | 20 | E4 | Planned |
| E9 | Image-first vs video-only | Quality at equal hours | 20 | E3 | Planned |
| E10 | Latent (A) vs plain pixel (B) vs hierarchical pixel (C) | Quality at equal training FLOPs, counting tokenizer training | Set after E6 | E2, E6 | Planned |
| E11 | B vs C ablation: skips, patch hierarchy; MSE vs MSE plus non-learned frequency loss | Detail, motion and cost per variant, at matched FLOPs, parameters and peak memory | Set after E6 | E6 | Planned |

Run order: E0, E1, E6, E7, E2, E11, E10, E3, E4, E5, then E8 and E9.

## Measurements for E2, E10 and E11
Fix data, splits, seeds, resolution, frame count and sampling steps before running. Use at least 3 seeds where affordable and report the spread.

| Measure | How it is measured |
|---|---|
| Reconstruction (A tokenizer) | PSNR and SSIM on held-out clips; LPIPS for evaluation only |
| Detail preservation (all arms) | Ratio of generated to real high-frequency spectral power (1.0 is a match); PSNR of the clean prediction at fixed noise levels, compared within pixel arms only |
| Temporal consistency | Trajectory error on synthetic data; flicker and warping error, reported with motion amount |
| FVD and FID | Fixed sample count and feature networks, evaluation only; FVD for clips, FID for single frames; our values only, not against published ones |
| Training FLOPs | Counted per step × steps, including the tokenizer for A |
| Peak memory | Maximum allocated, for training and for sampling |
| Throughput | Training samples per second; seconds per generated clip |
| Parameters | Total across every trained component |

## Entry template
ID, date, hypothesis, commit, config, seed, data manifest, hardware, GPU-hours, result, failures, decision.
