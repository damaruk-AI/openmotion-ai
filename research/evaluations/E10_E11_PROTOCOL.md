# E10 and E11 Protocol

**Status (30 December 2026):** **structure frozen** at the owner's direction (section 0). Values listed there remain adjustable. Nothing has been run or implemented. R0 and R1 are not approved. D-008 is open. **(prov.)** marks a provisional value. **[E]** marks our estimate.

**Scope warning:** passing any part of this protocol shows performance on this synthetic benchmark only. It does **not** show real-world video-generation capability.

## 0. What is frozen and what is not
**Frozen:** the question and the three arms; data generator and splits; prediction task; generator objective and screening seeds; metric definitions and failure handling; baselines; form of the outcome rules; accounting rules; run order and stopping rule. A change needs owner approval and a dated note in this file.

**Adjustable, all fixed before the first M2 run:**
| Value | Current | Fixed after |
|---|---|---|
| Winner margin | 10% (prov.) | noise pilot, with owner approval |
| Non-inferiority margin | 5% (prov.) | noise pilot, with owner approval |
| Per-run FLOPs, B_run | 1×10¹⁷ (prov.) | E6 and the pilots (section 12) |
| Learning rates, tokenizer FLOP share, wavelet weight | pilot choices | their pilots |
| Tokenizer channels | 8 (prov.) | E2 |
| Reader thresholds, 16 px cap, targets, overhead factor, tolerances | as written (prov.) | reader check and pilots |

## 1. Question
On small synthetic video, how do these compare at equal training cost?
- **A:** our own tokenizer plus a latent transformer.
- **B:** a plain pixel transformer (JVT-style).
- **C:** a hierarchical pixel transformer (U-JiT-inspired).

## 2. Held identical
| Item | Value |
|---|---|
| Clips | 64×64 RGB, 16 frames, values in [0, 1] |
| Task | Observe frames 1 to 4, predict frames 5 to 16 |
| Data | E1 generator; same shuffled clip-index sequence per seed for every arm |
| Data augmentation | None, for every arm |
| Total trainable parameters | 33M ± 10% (prov.) |
| Training compute per run (B_run) | 1×10¹⁷ FLOPs planned (prov.); may be lowered before E10, section 12 |
| Generator objective | Rectified-flow path, predict clean data, squared error on velocity, logit-normal(0, 1) timesteps |
| Sampling | Euler, 50 steps, no guidance, fixed noise seed per clip index; outputs clipped to [0, 1] |
| Optimizer | AdamW; batch 64, gradient accumulation if memory requires; final EMA weights, no checkpoint selection |
| Tuning | Two learning-rate pilots per trained model |
| Screening seeds | 0, 1, 2 |

**Arm designs (prov.)**
- A: see section 3.
- B: 4×8×8 pixel patches (time, height, width), 256 tokens of 768 values.
- C: main level as B; outer level 2×2×1 (height, width, time) with windowed attention and skips.

## 3. Candidate A: design, leakage rules and full accounting

**Design (prov.):** tokenizer (encoder E, decoder D) compressing 4×4×4 (time, height, width), 8 channels (E2 may choose 4 or 16), at most 8M parameters, L1 plus 3D wavelet L1, no discriminator. Generator G with 1×2×2 latent patches: 256 tokens.

### 3.1 Four-frame chunking
Chunks are frames 1–4, 5–8, 9–12 and 13–16, and z_j = E(chunk j).
- No convolution, attention, padding or normalization in E or D may cross a chunk boundary. Each chunk is processed as a separate sample.
- No batch normalization, which would mix chunks of one clip during training. Use per-sample normalization.
- Latent scaling uses one fixed mean and standard deviation computed from the training split, then frozen. No per-clip statistics.
- No arm may normalize inputs using statistics of the whole 16-frame clip.

The generator is conditioned on the clean z_1 only. In training, z_2 to z_4 are noised targets and the loss covers only them. In sampling, those positions start from pure noise, and the sampling function receives frames 1 to 4 only.

Cost of this constraint: A cannot compress across chunk boundaries and may show seams between chunks. Together with having no discriminator, this makes A weaker than published tokenizers. State it with any result.

### 3.2 Leakage tests (must pass before M0; not yet run, no code exists)
1. Replace frames 5 to 16 with random noise: z_1 must be unchanged.
2. The gradient of z_1 with respect to frames 5 to 16 must be exactly zero.
3. Repeat tests 1 and 2 with the model in training mode.
4. For A, B and C: alter the true future frames, keep frames 1 to 4 and the noise seed: the generated output must be unchanged.

Use deterministic mode, or a tolerance of 1e-6 where the hardware is not exactly repeatable.

### 3.3 Accounting
| Stage | What is counted | Where it counts |
|---|---|---|
| Tokenizer training | E and D forward and backward, all losses, train split only | Inside B_run; 30% share (a pilot may set 20 or 50%) |
| Latent statistics | Encoding pass used for mean and standard deviation | Inside B_run |
| Encoding for generator training | All four chunks of each clip used | Inside B_run |
| Decoding during training | None planned; any that occurs | Inside B_run |
| Generator training | G forward and backward | Inside B_run |
| Inference, per clip | E on chunk 1, 50 passes of G, D on chunks 2 to 4 | Reported, not equalized |
| Reconstruction for reporting | E and D on validation and test clips | Evaluation cost, reported |
| Tokenizer development in E2 | Extra tuning that B and C do not get | E2 cap; disclosed with results |

For B and C, inference is 50 generator passes, and the tokenizer rows are zero.

**Caching:** latents may be cached, so each training clip is encoded once and that one pass is counted. If they are not cached, every encode is counted. Decide before E10. Work repeated after an interruption is logged as overhead for every arm; it uses up the GPU-hour cap but does not change the planned number of steps.

**Cache storage and I/O, reported separately from FLOPs:** cache size on disk per seed (each seed's tokenizer needs its own cache), write time, bytes read and data-wait time per step. At 16-bit, 200,000 clips take about 3.3 GB at 8 channels, 1.6 GB at 4 and 6.6 GB at 16 [E]. Check free disk in E6. For B and C, report on-the-fly generation time per step. Wall-clock time counts against the GPU-hour cap, so I/O stalls use it up.

**Equivalent data (check before M0; not yet run):**
1. No flips, crops, colour or temporal augmentation for any arm.
2. For the same seed and clip index, the hash of the pixel tensor is identical across arms.
3. For 256 sampled indices, the cached latent matches a fresh encode within 1e-3 relative error (prov.).
4. The cache is keyed by data version, tokenizer checkpoint hash and clip index.
5. Arms take different numbers of steps, so report clips seen and unique clips for each.

**Generator steps**, fixed before each run: floor((B_run − F_tokenizer − F_statistics − F_encoding) / F_generator_step).

**Parameters:** E, D and G all count; report the breakdown.

**Report separately:** (1) planning estimate (3× forward FLOPs [E]); (2) FLOPs from a counter on real steps, checked against a hand count of attention; (3) wall-clock time, GPU model and effective TFLOP/s. B_run is enforced on (2).

## 4. Data generation
- Each clip is a fixed function of (dataset version, split, index), from a seeded PCG64 generator.
- 2 to 4 objects (uniform); circle, square or triangle; bounding radius r uniform in {5, 6, 7} px.
- Each object has a different hue from {0, 60, 120, 180, 240, 300} degrees, full saturation, with 2 px brightness stripes (value 0.9 and 0.54).
- Initial speed uniform in [1, 2.5] px per frame, uniform direction, non-overlapping start.
- Equal-mass elastic collisions between bounding circles, wall reflection, 10 physics substeps per frame, no rotation.
- Static, smoothed grey-noise background, values 0.2 to 0.6. Render with 4× supersampling.

| Split | Clips | Rule |
|---|---|---|
| Train | 200,000 | In-distribution |
| Validation | 2,048 | In-distribution; pilots and reader check |
| Test | 2,048 | In-distribution; primary results |
| Held-out: fast | 512 | At least one object starts at 2.75 to 3.5 px per frame |
| Held-out: multi-collision | 512 | Two or more object-object collisions |
| Held-out: appearance | 512 | Shape and hue pairs never trained on |

In-distribution clips are rejected if any object exceeds 2.5 px per frame in any frame, has two or more object-object collisions, or uses a held-out shape-hue pair. Held-out results are reported only. Report test results split by whether a bounce occurs in frames 5 to 16.

## 5. Colour reader and failure handling
True positions p(k,t) and identities (hues) come from the generator. Generated pixels have no ground truth, so a **non-learned colour reader** extracts positions:
- A pixel is classed as hue k if saturation ≥ 0.5, value ≥ 0.3 and hue within ±20 degrees of k (prov.). Saturated pixels matching none of the six hues form an "other" class.
- A **detection** is an 8-connected component of any class whose area is at least 50% of the smallest true object area in that clip.
- A detection **qualifies** for object k if it has hue k and at least 50% of object k's true area.

It is checked only on synthetic renders against ground truth: on the validation split, recall at least 99%, precision at least 99% and mean centre error at most 0.5 px (prov.).

**Effect of every outcome**, per object k and predicted frame t:
| Outcome | Definition | Trajectory error e(k,t) | Persistence of that frame | Precision |
|---|---|---|---|---|
| Single detection | Exactly one qualifying detection | distance to p(k,t), capped at 16 px | Can be 1 | True positive |
| Miss | No qualifying detection | 16 px | 0 | Lowers recall |
| Duplicate | Two or more qualifying detections | 16 px | 0 | Extras are false positives |
| Identity swap | Another hue is detected within r of p(k,t) and hue k is not | By the rows above | By the rows above | Counted by the rows above |
| Spurious detection | Any detection that is not the one true positive of an object: wrong or absent hue, "other" class, or a non-qualifying piece | No direct effect | 0 | False positive |

**16 px is a fixed capped penalty, not the largest geometric error possible** (the frame diagonal is about 90.5 px). Its value is provisional.

**Nothing is dropped.** Every true object in every predicted frame of every test clip enters TE, so the denominator is always 12K per clip. Report separately: miss, duplicate, swap and spurious rates, and the share of saturated pixels outside any detection. A run that diverges or outputs non-finite values is reported as failed, is not replaced, and fails the floor gate.

## 6. Baselines
**B0, repeat frame 4:** the prediction for every t from 5 to 16 is frame 4. Positions are p(k,4).

**CV, constant velocity:** v(k) is the component-wise median of p(k,2)−p(k,1), p(k,3)−p(k,2) and p(k,4)−p(k,3). The prediction is p(k,4) + (t − 4)·v(k), clamped to [r, 64 − r], with no bounces or collisions. It uses true positions of the observed frames. Its frames, for PSNR, are rendered with the true appearance and background, which favours it.

B0 is a required floor. CV is a reference, nearly exact without bounces, so compare with it mainly on clips with a bounce.

## 7. Metric definitions
For clip i with K objects, frames t = 5 to 16:

- **Trajectory error (px):** TE = mean over clips of [ 1/(12K) · ΣΣ e(k,t) ], with e from section 5. Secondary: TE over single detections only, always shown with its coverage; and TE/64.
- **Object persistence:** mean over clips and frames of an indicator that is 1 only if every object has exactly one qualifying detection and the frame has no false positive. It measures existence and identity, not position.
- **Detection precision and recall:** per frame, TP = number of objects with at least one qualifying detection and FP = number of detections − TP. Precision = ΣTP / Σ(TP + FP), taken as 0 if there are no detections at all; recall = ΣTP / ΣK. Sums run over all clips and predicted frames.
- **Background flicker:** let M(t) be pixels that are background in both true frames t−1 and t, after dilating objects by 2 px. F = mean over clips of [ Σ(t=6..16) Σ(x in M(t)) Σ(RGB) (Î(t) − Î(t−1))² / (3 · Σ(t) |M(t)|) ]. The true value is 0.
- **Motion amount:** Σ‖p̂(t) − p̂(t−1)‖ / Σ‖p(t) − p(t−1)‖ over pairs with single detections in both frames; 1.0 is right. Descriptive only; always report the share of pairs used.
- **High-frequency error:** on luminance Y = 0.299R + 0.587G + 0.114B, P = Σ|FFT(Y)|² over radial frequencies above 0.25 cycles per pixel. E = mean over clips and frames of |log10((P̂ + 1e-8)/(P + 1e-8))|.
- **PSNR (dB):** 10·log10(1/MSE) per clip over predicted frames, then averaged.
- **SSIM:** 11×11 Gaussian window, σ = 1.5.
- **Efficiency:** training and sampling peak memory, samples per second, seconds per clip, FLOPs, parameters.

FVD and FID are not used for decisions; their networks were trained on natural data.

## 8. Stages
| Stage | Runs | FLOPs per run | Charged to |
|---|---|---|---|
| M0 smoke test | each arm overfits 64 clips | negligible | E10 |
| M1 learning-rate pilots | 8 (2 each: A tokenizer, A generator, B, C) | 1×10¹⁶ | E10 |
| M1 tokenizer-share pilot (optional) | up to 2 | 1×10¹⁶ | E10 |
| M1 noise pilot | 9 (A, B, C, 3 seeds each) | 2×10¹⁶ | E10 |
| M1 wavelet-weight pilot | 2 (V4 at weight 0.1 and 1.0) | 1×10¹⁶ | E11 |
| M2 E10 | 9 (A, B, C, 3 seeds each) | B_run | E10 |
| M2 E11 | 9 (V3, V4, V5, 3 seeds each), or 12 with memory-matched C | B_run | E11 |

Pilot sizes are fixed and do not shrink with B_run.

E11: V1 = B and V2 = C (reused from E10), V3 = C without skips, V4 = B plus 3D wavelet loss, V5 = C plus 3D wavelet loss. Because V1 and V2 are reused, **E10 and E11 use the same B_run**.

**Repeatability:** record commit, config, library versions, GPU and data hash. A resumed run must be within 1% in loss of an uninterrupted one 100 steps after resuming (prov.).

## 9. Interpretation
**Three seeds are exploratory screening, not statistical proof.** Do not claim statistical significance. A standard deviation from 3 values is very rough: under normality its 95% range spans about 0.52 to 6.3 times the observed value. A bootstrap interval over test clips may be reported; it excludes training-seed variation and does not decide outcomes.

**Floor gate (required):** in all 3 seeds, lower TE and higher PSNR than B0. Arms that fail are left out of comparisons.

**Two margins** ("ref" is the mean of the comparison arm; s is the larger of the two arms' pilot seed standard deviations):
- **Winner margin** δW = max(10% of ref, 2s) (prov.).
- **Non-inferiority margin** δNI = 5% of ref (prov.). It is a practical judgement and is not widened to fit noise. If 2s exceeds δNI, say before M2 that the screen probably cannot resolve it.

Both are finalized after the pilot, with owner approval, and frozen before M2.

| Question | Pass | Fail | Otherwise |
|---|---|---|---|
| H8: B not worse than A (TE) | every B seed ≤ mean A + δNI, and B's mean detail error and flicker not worse than A's by more than their δNI | every B seed > mean A + δNI | Inconclusive |
| H9: C keeps more detail than B (E) | every C seed below every B seed, mean B − mean C ≥ δW, and C's mean TE ≤ B's + δNI | max B − min C < δW | Inconclusive |
| H10: H9 at matched memory | H9 rule with C's training peak memory ≤ 1.1 × B's | H9 Fail rule, or C cannot run within the limit | Inconclusive |

E11's wavelet loss becomes a baseline setting only if it meets the H9 pattern. Skip effects are descriptive. Extra seeds are a separate follow-up, reported as such. No outcome closes D-008.

## 10. Provisional targets (not gates)
TE ≤ 2 px; persistence ≥ 0.95; flicker ≤ 0.001. Keep until checked in the pilot; they have no published basis.

## 11. D-004 check, per run
- [ ] Random initialization; the training job downloads no model.
- [ ] Only our own losses and models trained in this run; no LPIPS, pretrained features or distillation.
- [ ] Procedural data only; no pretrained generators or filters (D-014 and D-015 untouched).
- [ ] Any pretrained evaluator runs separately after training, is listed with its version and never feeds back.

## 12. Budget caps and stopping rule
**Caps are totals, not per candidate.** E10: 70 T4-hours for all candidates, seeds and pilots together. E11: 50 T4-hours including its pilot. One T4-hour is one T4 for one hour (two busy T4s count as two). Training, restarts, failed runs and evaluation all count. E1, E2, E6 and E7 have their own caps.

**Planning estimate [E], with 50% headroom:** E10 about 25–98 T4-hours, E11 about 20–77, together 45–175. The slow case does not fit the caps.

**Terms:** r = measured effective rate of the slowest arm, from counted FLOPs and wall-clock time; o = overhead factor for evaluation and restarts, 1.25 (prov.) or the measured value if larger; h10, h11 = cap hours already used by each experiment's pilots; n11 = 9 or 12.

**Rule:**
1. After E6, if r is below **2.3 TFLOP/s**, do not start, including pilots. Report it as blocked for lack of compute.
2. After the pilots and before any M2 run, B_run = the smallest of: 1×10¹⁷; (70 − h10)·r / (9·o); (50 − h11)·r / (n11·o), with hours converted to seconds. Round down to 2 figures. One value for all arms.
3. If B_run would be below **2×10¹⁶**, do not start M2. Report it and ask the owner to raise a cap or find hardware.

**Planning thresholds [E]** (o = 1.25 on pilots and full runs; pilot FLOPs 2.8×10¹⁷ for E10 including the optional pilot, 2×10¹⁶ for E11):
| Rate needed for | E10 (cap 70) | E11, 9 runs (cap 50) | E11, 12 runs |
|---|---|---|---|
| Minimum B_run of 2×10¹⁶ | 2.28 | 1.39 | 1.81 |
| Full B_run of 1×10¹⁷ | 5.85 | 6.39 | 8.47 |

So E10 sets the start threshold (about 2.3 TFLOP/s) and E11 sets the full-budget threshold. At 5 TFLOP/s, B_run would be 7.7×10¹⁶ (5.8×10¹⁶ with 12 E11 runs).

**During M2:**
- Never change B_run, and never cut seeds or budget for one arm only.
- Run in seed blocks: all E10 arms at seed 0, then seed 1, then seed 2; then E11 the same way.
- Before each block, check that the whole block fits in the remaining cap. If not, stop. Questions without three complete seeds are **Inconclusive**. Only the owner can raise a cap.
