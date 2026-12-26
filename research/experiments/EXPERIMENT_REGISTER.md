# Experiment Register

None has run. Caps are spending limits, not performance estimates. Code starts only after R0 approval. All experiments follow D-004.

| ID | Experiment | Output | GPU-hour cap | Depends on | Status |
|---|---|---|---|---|---|
| E0 | Data manifest and license checker | Valid manifest and external-tool register for first dataset | 0 | D-005 | Planned |
| E1 | Synthetic video generator (shapes, collisions, text labels, held-out combinations) | Dataset + ground truth | 0 | D-006 | Planned |
| E6 | Throughput and memory benchmark on T4 | GPU-hours per training step by size | 2 | E1 | Planned |
| E7 | Checkpoint and resume across sessions | Identical loss curve within tolerance | 3 | E1 | Planned |
| E2 | Tokenizer comparison | Reconstruction and latent size table | 20 | E6 | Planned |
| E3 | Diffusion vs rectified flow | Quality vs sampling steps | 20 | E2 | Planned |
| E4 | Factorized vs full attention | Quality and coherence per GPU-hour | 30 | E3 | Planned |
| E5 | Text encoder routes | Held-out prompt accuracy | 30 | E3 | Planned |
| E8 | Motion target; physics and identity probes | Probe scores | 20 | E4 | Planned |
| E9 | Image-first vs video-only | Quality at equal hours | 20 | E3 | Planned |

Run order: E0, E1, E6, E7, E2, E3, E4, E5, then E8 and E9.

## Entry template
ID, date, hypothesis, commit, config, seed, data manifest, hardware, GPU-hours, result, failures, decision.
