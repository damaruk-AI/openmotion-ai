# E10 and E11 Protocol (PROPOSED, awaiting owner approval)

Nothing has been run. R0 is not approved. Values marked **(prov.)** are provisional. **[E]** marks our estimate.

## 1. Question
On small synthetic video, how do these compare at equal cost?
- **A:** our own tokenizer plus a latent transformer.
- **B:** a plain pixel transformer (JVT-style).
- **C:** a hierarchical pixel transformer (U-JiT-inspired).

Results apply to this data and scale only.

## 2. Held identical across A, B, C
| Item | Value |
|---|---|
| Data | E1 generator; each clip is a fixed function of (split, index) |
| Clips | 64×64, 16 frames |
| Task | Given frames 1 to 4, predict frames 5 to 16 |
| Splits | train 200,000; validation 2,048; test 2,048; held-out shape-colour pairs 512 (reported separately) |
| Total trainable parameters | 33M ± 10% (prov.), counting every trained part, tokenizer included |
| Training compute per run | 1×10¹⁷ FLOPs (prov.), tokenizer training included |
| Objective for the generator | Rectified-flow path, predict clean data, squared error on velocity, logit-normal(0, 1) timesteps |
| Sampling | Euler, 50 steps, no guidance, same per-clip noise seed index |
| Optimizer | AdamW; batch 64, using gradient accumulation if memory requires |
| Tuning | Two learning-rate pilots per trained model, no other arm-specific tuning |

**Arm designs (prov.)**
- A: tokenizer compressing 4×4×4 (time, height, width), 8 channels (E2 may choose 4 or 16), at most 8M parameters, losses L1 plus 3D wavelet L1, no discriminator; generator with 1×2×2 patches: 256 tokens. Tokenizer gets 30% of the FLOPs (a pilot may set 20 or 50% before full runs).
- B: patches of 4×8×8 pixels: 256 tokens of 768 values.
- C: main level as B; outer level 2×2×1 patches with windowed attention and skips.

A without a discriminator is weaker than published tokenizers. State this with any result. Equal FLOPs means arms may take different numbers of steps; report both.

## 3. Data and measurement validity
Two to four objects with distinct solid hues and brightness stripes, radius 5 to 7 px, speed 1 to 3 px per frame, elastic collisions and wall bounces, static low-saturation textured background. Procedural only.

Positions in generated clips come from a **non-learned** colour tracker. Before any training:
- On 512 real test clips: every object detected in at least 99% of frames and mean centre error at most 0.5 px (prov.). Otherwise fix the generator or tracker.

## 4. Metrics
| Group | Metric | Definition |
|---|---|---|
| Motion (primary for H8, H10) | Trajectory error | Mean pixel distance between tracked and true centres over predicted frames; a missed object counts 16 px (prov.). Report miss rate too |
| Motion | Motion amount | Predicted over true mean displacement (1.0 is right) |
| Temporal | Object persistence | Share of predicted frames with every object found exactly once |
| Temporal | Background flicker | Mean squared frame-to-frame change where the true background is static |
| Detail (primary for H9) | High-frequency error | Mean of abs(log10(predicted / true power)) above half the Nyquist radius, per frame |
| Reconstruction | PSNR, SSIM | Predicted against true frames; for A also tokenizer reconstructions |
| Efficiency | Training FLOPs, peak memory (train and sample), samples per second, seconds per clip, parameters | Counted with a FLOP counter; memory from the framework's peak counter |

**FVD and FID:** not used for pass or fail. Their networks were trained on natural video and images, so they say little about synthetic shapes. If reported, use 2,048 clips, evaluation only, with an interval.

## 5. Stages and minimum sizes
| Stage | Runs | FLOPs per run | Purpose |
|---|---|---|---|
| M0 smoke test | each arm overfits 64 clips | negligible | pipeline and tracker work |
| M1 learning-rate pilots | 2 each for A tokenizer, A generator, B, C | 1×10¹⁶ | fix learning rates |
| M1 noise pilot | B, 3 seeds | 2×10¹⁶ | estimate seed-to-seed spread |
| M2 E10 | A, B, C, 3 seeds each | 1×10¹⁷ | main comparison |
| M2 E11 | three new variants, 3 seeds each | 1×10¹⁷ | ablation |

E11 variants: V1 = B (reuses E10), V2 = C (reuses E10), V3 = C without skips, V4 = B plus 3D wavelet loss, V5 = C plus 3D wavelet loss. The wavelet weight is chosen in a pilot from 0.1 and 1.0.

**Repeatability:** seeds 0, 1, 2 set initialization, batch order and training noise. Record commit, config, library versions, GPU model and data hash. A resumed run must match an uninterrupted one within 1% in loss 100 steps after resuming (prov.).

## 6. Absolute gates, targets and relative rules
**Floor gates (required for an arm to enter comparisons).** In all 3 seeds: lower trajectory error and higher PSNR than repeating frame 4. Reason: a model that cannot beat copying has learned no motion. The baseline is computed from data before training.

**Targets (reported, not required; all prov., no published basis):** trajectory error at most 2 px (about a third of an object radius); persistence at least 0.95; background flicker at most 0.001 on a 0 to 1 pixel scale.

**Relative margin.** For each primary metric, δ = the larger of 10% of the reference arm's value (prov., practical significance) and 2 × the seed standard deviation from the noise pilot. Freeze δ before E10.

Intervals: 95% paired bootstrap over test clips, using per-clip values averaged over seeds. All 3 seeds must also agree in direction for a Pass. If an estimate lies between δ and 2δ, add seeds 3 and 4 to both arms if compute allows.

| Hypothesis | Pass | Fail | Otherwise |
|---|---|---|---|
| H8: B not worse than A | upper bound of (B − A) trajectory error ≤ δ, and B's detail and flicker not worse than A's by more than their δ | lower bound > δ | Inconclusive |
| H9: C keeps more detail than B | lower bound of (B − C) detail error ≥ δ, and C's trajectory error not worse by more than δ | upper bound < δ | Inconclusive |
| H10: H9 holds at matched memory | H9 criteria with C's peak memory at most 1.1 × B's | as H9, or C cannot run within it | Inconclusive |

E11 wavelet loss is "adopted as a baseline setting" only if detail error improves by at least δ with trajectory error not worse by more than δ. Skip-connection effects are descriptive.

Three seeds give weak statistics: by chance alone all three agree in direction one time in four (two-sided). That is why the margin and interval are also required. Only the primary metrics decide; report everything else, including failures.

No E10 or E11 outcome closes D-008 by itself.

## 7. D-004 compliance check, per run
- [ ] All weights randomly initialized; the training job downloads no model.
- [ ] Losses use only our own code and models trained in this run; no LPIPS, pretrained features or distillation.
- [ ] Data is procedural; no media from pretrained generators (D-015 untouched); no pretrained filtering (D-014 untouched).
- [ ] Any pretrained evaluator runs in a separate process after training, is listed with its version, and never feeds back into training.

## 8. Compute limits
See COMPUTE_PLAN.md: about 41 to 162 T4-hours including 50% headroom [E]. If E6 shows the plan does not fit, lower the per-run FLOPs **equally for all arms** before any M2 run, and record it. Never cut seeds or budget for one arm only. If an arm fails the floor gates, the budget may be raised once, for all arms; if it still fails, report Inconclusive.
