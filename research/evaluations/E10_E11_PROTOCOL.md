# E10 and E11 Protocol

**Status (29 December 2026):** experimental direction and numerical thresholds **provisionally approved** by the owner. The 5% non-inferiority and 10% winner margins stay provisional until pilot evidence exists. **Not yet frozen.** Nothing has been run. R0 and R1 are not approved. D-008 is open. **(prov.)** marks a provisional value. **[E]** marks our estimate.

**Scope warning:** passing any part of this protocol shows performance on this synthetic benchmark only. It does **not** show real-world video-generation capability.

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
| Data | E1 generator, same clip indices for every arm |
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
- A pixel belongs to hue k if saturation ≥ 0.5, value ≥ 0.3 and hue within ±20 degrees (prov.).
- Components use 8-connectivity; one **qualifies** if its area is at least 50% of that object's true area.

It is checked only on synthetic renders against ground truth: on the validation split, detection at least 99% and mean centre error at most 0.5 px (prov.).

**Effect of every outcome**, per object k and predicted frame t:
| Outcome | Definition | Trajectory error e(k,t) | Persistence of that frame |
|---|---|---|---|
| Single detection | Exactly one qualifying component | min(distance to p(k,t), 16) | Can be 1 |
| Miss | No qualifying component (includes wrong colour or small fragments) | 16 | 0 |
| Duplicate | Two or more qualifying components | 16 | 0 |
| Identity swap | Another hue is detected within r of p(k,t) and hue k is not | By the rows above | Not by itself; position errors show in TE |
| Spurious object | Qualifying component of one of the six hues not in the clip (area at least 50% of the smallest object) | No direct effect | 0 |

The penalty of 16 px is provisional.

**Nothing is dropped.** Every true object in every predicted frame of every test clip enters TE, so the denominator is always 12K per clip. Report separately: miss, duplicate, swap and spurious rates; the share of hue-classified pixels outside qualifying components; and the share of saturated pixels matching none of the six hues. A run that diverges or outputs non-finite values is reported as failed, is not replaced, and fails the floor gate.

## 6. Baselines
**B0, repeat frame 4:** the prediction for every t from 5 to 16 is frame 4. Positions are p(k,4).

**CV, constant velocity:** v(k) is the component-wise median of p(k,2)−p(k,1), p(k,3)−p(k,2) and p(k,4)−p(k,3). The prediction is p(k,4) + (t − 4)·v(k), clamped to [r, 64 − r], with no bounces or collisions. It uses true positions of the observed frames. Its frames, for PSNR, are rendered with the true appearance and background, which favours it.

B0 is a required floor. CV is a reference, nearly exact without bounces, so compare with it mainly on clips with a bounce.

## 7. Metric definitions
For clip i with K objects, frames t = 5 to 16:

- **Trajectory error (px):** TE = mean over clips of [ 1/(12K) · ΣΣ e(k,t) ], with e from section 5. Secondary: TE over single detections only, always shown with its coverage; and TE/64.
- **Object persistence:** mean over clips and frames of an indicator that is 1 only if every object has exactly one qualifying component and there is no spurious object. It measures existence and identity, not position.
- **Background flicker:** let M(t) be pixels that are background in both true frames t−1 and t, after dilating objects by 2 px. F = mean over clips of [ Σ(t=6..16) Σ(x in M(t)) Σ(RGB) (Î(t) − Î(t−1))² / (3 · Σ(t) |M(t)|) ]. The true value is 0.
- **Motion amount:** Σ‖p̂(t) − p̂(t−1)‖ / Σ‖p(t) − p(t−1)‖ over pairs with single detections in both frames; 1.0 is right. Descriptive only; always report the share of pairs used.
- **High-frequency error:** on luminance Y = 0.299R + 0.587G + 0.114B, P = Σ|FFT(Y)|² over radial frequencies above 0.25 cycles per pixel. E = mean over clips and frames of |log10((P̂ + 1e-8)/(P + 1e-8))|.
- **PSNR (dB):** 10·log10(1/MSE) per clip over predicted frames, then averaged.
- **SSIM:** 11×11 Gaussian window, σ = 1.5.
- **Efficiency:** training and sampling peak memory, samples per second, seconds per clip, FLOPs, parameters.

FVD and FID are not used for decisions; their networks were trained on natural data.

## 8. Stages
| Stage | Runs | FLOPs per run |
|---|---|---|
| M0 smoke test | each arm overfits 64 clips | negligible |
| M1 learning-rate pilots | 2 each: A tokenizer, A generator, B, C | 1×10¹⁶ |
| M1 noise pilot | A, B and C, 3 seeds each | 2×10¹⁶ |
| M2 E10 | A, B, C, 3 seeds each | B_run |
| M2 E11 | V3, V4, V5, 3 seeds each | B_run |

E11: V1 = B and V2 = C (reused from E10), V3 = C without skips, V4 = B plus 3D wavelet loss, V5 = C plus 3D wavelet loss. The wavelet weight is chosen in a pilot from 0.1 and 1.0. Because V1 and V2 are reused, **E10 and E11 use the same B_run**.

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
**Caps are totals, not per candidate.** E10: 70 T4-hours for all candidates, seeds and pilots together. E11: 50 T4-hours for all its new runs. One T4-hour is one T4 for one hour (two busy T4s count as two). Training, restarts, failed runs and evaluation all count. E1, E2, E6 and E7 have their own caps.

**The 44–172 T4-hour figure** is the whole plan (E10, E11, pilots) with 50% headroom [E]. By experiment: E10 about 25–97, E11 about 19–75. So at the pessimistic speed the plan **does not fit** the caps, and B_run must be lowered.

**Setting B_run** (after E6 and the pilots, before the first M2 run):
1. r = measured effective TFLOP/s, converted to FLOPs per hour (use the slowest arm); h = hours of the E10 cap already used; o = overhead factor for evaluation and restarts, 1.25 (prov.) or the measured value if larger.
2. n11 = 9 runs, or 12 if H10 needs separate memory-matched C runs.
3. B_run = the smallest of: 1×10¹⁷; (70 − h)·r / (9·o); 50·r / (n11·o). Round down to 2 figures. One value for all arms.
4. If B_run would be below **2×10¹⁶** (the noise-pilot size), **do not start E10**. Report it as blocked for lack of compute and ask the owner to raise the cap or find hardware.

With o = 1.25 and n11 = 9 [E]: no reduction is needed if r ≥ 6.25 TFLOP/s. At 5 TFLOP/s, B_run = 8×10¹⁶ (6×10¹⁶ if n11 = 12). Below about 1.9 TFLOP/s E10 cannot start.

**During M2:**
- Never change B_run, and never cut seeds or budget for one arm only.
- Run in seed blocks: all E10 arms at seed 0, then seed 1, then seed 2; then E11 the same way.
- Before each block, check that the whole block fits in the remaining cap. If not, stop. Questions without three complete seeds are **Inconclusive**. Only the owner can raise a cap.
