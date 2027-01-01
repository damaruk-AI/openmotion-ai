# Experiment Register

None has run. All caps are **provisional and untested**: they are spending limits, not performance estimates, and are revised after E6. One GPU-hour here means one T4 for one hour. A cap covers the whole experiment, not each candidate or seed. Code starts only after R0 approval. All experiments follow D-004.

| ID | Experiment | Output | Provisional GPU-hour cap | Depends on | Status |
|---|---|---|---|---|---|
| E0 | Data manifest and license checker | Valid manifest and external-tool register for first dataset | 0 | D-005 | Planned |
| E1 | Synthetic video generator, splits, colour reader and baselines B0 and CV | Dataset, ground truth, reader check, baseline values, generation throughput (required before any model-training pilot; speed test only after R0 approval, D-006) | 0 | D-006 | Planned |
| E6 | Throughput and memory benchmark on T4 | GPU-hours per training step by size | 2 | E1 | Planned |
| E7 | Checkpoint and resume across sessions | Identical loss curve within tolerance | 3 | E1 | Planned |
| E2 | Tokenizer comparison | Reconstruction and latent size table | 20 | E6 | Planned |
| E3 | Diffusion vs rectified flow (uniform and logit-normal timesteps) | Quality vs sampling steps | 20 | E2 | Planned |
| E4 | Factorized vs full attention | Quality and coherence per GPU-hour | 30 | E3 | Planned |
| E5 | Text encoder routes (encoder at most 25M parameters, 1B pretraining tokens) | Held-out prompt accuracy | 30 | E3 | Planned |
| E8 | Motion target; physics and identity probes | Probe scores | 20 | E4 | Planned |
| E9 | Image-first vs video-only | Quality at equal hours | 20 | E3 | Planned |
| E10 | Latent (A) vs plain pixel (B) vs hierarchical pixel (C), incl. pilots | Screening outcome for H8 | 70 total | E2, E6, E7 | Planned |
| E11 | Hierarchy, skip and wavelet-loss ablation | Screening outcomes for H9, H10 | 50 total | E10 | Planned |

Run order: E0, E1, E6, E7, E2, E10, E11, E3, E4, E5, then E8 and E9.

Caps are limits, not authorization. Together they add up to 265 T4-hours. 200 T4-hours, counted cumulatively across the project, is an owner-review checkpoint (D-006): before starting any run or block that would cross it, pause and request approval.

E10 and E11 design, metrics, decision rules and the budget-reduction rule: [E10_E11_PROTOCOL.md](../evaluations/E10_E11_PROTOCOL.md). Their results apply to the synthetic benchmark only.

## Measurements for E2, E10 and E11
Fix data, splits, seeds, resolution, frame count and sampling steps before running. Use at least 3 seeds where affordable and report the spread. Exact formulas for E10 and E11 are in the protocol.

| Measure | How it is measured |
|---|---|
| Reconstruction (A tokenizer) | PSNR and SSIM on held-out clips; LPIPS for evaluation only |
| Detail preservation (all arms) | Ratio of generated to real high-frequency spectral power (1.0 is a match); PSNR of the clean prediction at fixed noise levels, compared within pixel arms only |
| Temporal consistency | Trajectory error, object persistence and background flicker on synthetic data, reported with motion amount |
| FVD and FID | Optional, never pass or fail on synthetic data; evaluation only; our values only |
| Training FLOPs | Counted per step × steps, including tokenizer training and encoding for A |
| Peak memory | Maximum allocated, for training and for sampling |
| Throughput | Training samples per second; seconds per generated clip |
| Parameters | Total across every trained component |

## Entry template
ID, date, hypothesis, commit, config, seed, data manifest, hardware, GPU-hours, result, failures, decision.
