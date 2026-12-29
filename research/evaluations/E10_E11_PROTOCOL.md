# E10 and E11 Protocol

**Status:** direction approved by the owner; corrections applied 29 December 2026; thresholds **awaiting provisional approval**. Nothing has been run. R0 is not approved. **(prov.)** marks a provisional value. **[E]** marks our estimate.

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
| Total training compute per run | 1×10¹⁷ FLOPs (prov.) |
| Generator objective | Rectified-flow path, predict clean data, squared error on velocity, logit-normal(0, 1) timesteps |
| Sampling | Euler, 50 steps, no guidance, fixed noise seed per clip index |
| Optimizer | AdamW; batch 64, gradient accumulation if memory requires; final EMA weights, no checkpoint selection |
| Tuning | Two learning-rate pilots per trained model |
| Screening seeds | 0, 1, 2 |

**Arm designs (prov.)**
- A: tokenizer compressing 4×4×4 (time, height, width), 8 channels (E2 may choose 4 or 16), at most 8M parameters, L1 plus 3D wavelet L1, no discriminator. It processes each 4-frame chunk **independently**, so the conditioning latent cannot see future frames. Generator: 1×2×2 patches, 256 tokens.
- B: 4×8×8 pixel patches, 256 tokens of 768 values.
- C: main level as B; outer level 2×2×1 (height, width, time) with windowed attention and skips.

Independent chunks and no discriminator make A weaker than published tokenizers. State this with any result.

## 3. Fair compute and parameter accounting
**Parameters:** every trained part counts, including tokenizer encoder and decoder. Report the breakdown.

**Training FLOPs per run**, all inside the 1×10¹⁷ limit:

F_total = F_tokenizer_training + F_encoding_training_clips + F_generator_training

- F_tokenizer_training covers its encode, reconstruct and backward passes. Its share is 30% (a pilot may set 20 or 50% before full runs).
- F_encoding is the encoder cost for every clip the generator trains on.
- Generator steps are fixed before the run: floor((limit − F_tokenizer_training) / (F_generator_step + F_encoding_per_step)). For B and C the tokenizer terms are zero.
- Any decoding done during training counts too.
- Arms may take different numbers of steps. Report them.

**Inference** is reported per clip, not equalized: encoding the observed frames, 50 sampling steps, decoding.

**Report separately:** (1) planning estimate (3× forward FLOPs [E]); (2) FLOPs from a counter on real steps, checked against a hand count of attention; (3) measured wall-clock time, GPU model and effective TFLOP/s. The limit is enforced on (2).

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
| Validation | 2,048 | In-distribution; pilots and tracker check |
| Test | 2,048 | In-distribution; primary results |
| Held-out: fast | 512 | At least one object starts at 2.75 to 3.5 px per frame |
| Held-out: multi-collision | 512 | Two or more object-object collisions |
| Held-out: appearance | 512 | Shape and hue pairs never trained on |

In-distribution clips are rejected if any object exceeds 2.5 px per frame in any frame, has two or more object-object collisions, or uses a held-out shape-hue pair. Held-out results are reported only, with no pass or fail. Report test results split by whether a bounce occurs in frames 5 to 16.

## 5. Reference values and the reading instrument
True positions p(k,t) and identities (hues) come from the generator.

Generated pixels carry no ground truth, so a **non-learned colour reader** extracts positions from them:
- Pixel belongs to hue k if saturation ≥ 0.5, value ≥ 0.3 and hue within ±20 degrees (prov.).
- Components use 8-connectivity; one qualifies if its area is at least 50% of that object's true area.
- Detected position p̂ is the centroid of the largest qualifying component.

It is checked only on synthetic renders against generator ground truth: on the validation split, detection at least 99% and mean centre error at most 0.5 px (prov.). No real clips are used.

**Failures, reported separately**
| Type | Definition (per object and frame) |
|---|---|
| Detection miss | No qualifying component of hue k |
| Duplicate | Two or more qualifying components of hue k |
| Identity swap | Another hue's detected centre is within r of p(k,t) and hue k's is not |
| Spurious object | A qualifying component of a hue not in the clip (area at least 50% of the smallest object) |

## 6. Baselines
**B0, repeat frame 4:** the prediction for every t from 5 to 16 is frame 4. Positions are p(k,4).

**CV, constant velocity:** v(k) is the component-wise median of the three displacements p(k,2)−p(k,1), p(k,3)−p(k,2), p(k,4)−p(k,3). The prediction is p(k,4) + (t − 4)·v(k), clamped to [r, 64 − r], with no bounces or collisions. It uses true positions of the four observed frames. Its frames, for PSNR, are rendered with the true appearance and background, which favours it.

B0 is a required floor. CV is a reference: it is nearly exact without bounces, so compare against it mainly on clips with a bounce.

## 7. Metric definitions
For clip i with K objects, frames t = 5 to 16:

- **Trajectory error (px):** TE = mean over clips of [ 1/(12K) · ΣΣ e(k,t) ], with e = min(‖p̂ − p‖, 16), and e = 16 on a detection miss (prov.). Also report TE over detected objects only, and TE/64.
- **Object persistence:** mean over clips and frames of an indicator that is 1 only if every object has exactly one qualifying component and there is no spurious object.
- **Background flicker:** let M(t) be pixels that are background in both true frames t−1 and t, after dilating objects by 2 px. F = mean over clips of [ Σ(t=6..16) Σ(x in M(t)) Σ(RGB) (Î(t) − Î(t−1))² / (3 · Σ(t) |M(t)|) ]. Only generated frame pairs are used. The true value is 0.
- **Motion amount:** Σ‖p̂(t) − p̂(t−1)‖ / Σ‖p(t) − p(t−1)‖ over pairs detected in both frames; 1.0 is right.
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
| M2 E10 | A, B, C, 3 seeds each | 1×10¹⁷ |
| M2 E11 | V3, V4, V5, 3 seeds each | 1×10¹⁷ |

E11: V1 = B and V2 = C (reused from E10), V3 = C without skips, V4 = B plus 3D wavelet loss, V5 = C plus 3D wavelet loss. The wavelet weight is chosen in a pilot from 0.1 and 1.0.

**Repeatability:** record commit, config, library versions, GPU and data hash. A resumed run must be within 1% in loss of an uninterrupted one 100 steps after resuming (prov.).

## 9. Interpretation
**Three seeds are exploratory screening, not statistical proof.** Do not claim statistical significance. Pass, Fail and Inconclusive are screening outcomes that guide what to test next. A standard deviation from 3 values is very rough: under normality its 95% range spans about 0.52 to 6.3 times the observed value.

A bootstrap interval over test clips may be reported. It reflects test-sample variation only, not training-seed variation, and does not decide outcomes.

**Floor gate (required):** in all 3 seeds, lower TE and higher PSNR than B0. Arms that fail are left out of comparisons.

**Two separate margins** ("ref" is the mean of the comparison arm; s is the larger of the two arms' pilot seed standard deviations):
- **Winner margin** δW = max(10% of ref, 2s) (prov.).
- **Non-inferiority margin** δNI = 5% of ref (prov.): the largest loss we would accept. It is a practical judgement and is **not widened** to fit noise. If 2s exceeds δNI, the pilot shows the screen probably cannot resolve it; say so in advance.

Both margins are finalized after the pilot, with owner approval, and frozen before M2.

| Question | Pass | Fail | Otherwise |
|---|---|---|---|
| H8: B not worse than A (TE) | every B seed ≤ mean A + δNI, and B's mean detail error and flicker not worse than A's by more than their δNI | every B seed > mean A + δNI | Inconclusive |
| H9: C keeps more detail than B (E) | every C seed below every B seed, mean B − mean C ≥ δW, and C's mean TE ≤ B's + δNI | max B − min C < δW | Inconclusive |
| H10: H9 at matched memory | H9 rule with C's training peak memory ≤ 1.1 × B's | H9 Fail rule, or C cannot run within the limit | Inconclusive |

E11's wavelet loss becomes a baseline setting only if it meets the H9 pattern (complete separation and δW on detail error, TE within δNI). Skip effects are descriptive. Extra seeds, if run, are a separate follow-up and are reported as such.

No outcome closes D-008.

## 10. Provisional targets (not gates)
Keep until checked in the pilot: TE ≤ 2 px; persistence ≥ 0.95; flicker ≤ 0.001 (root-mean-square change of about 8 of 255 levels). They have no published basis.

## 11. D-004 check, per run
- [ ] Random initialization; the training job downloads no model.
- [ ] Only our own losses and models trained in this run; no LPIPS, pretrained features or distillation.
- [ ] Procedural data only; no pretrained generators or filters (D-014 and D-015 untouched).
- [ ] Any pretrained evaluator runs separately after training, is listed with its version and never feeds back.

## 12. Compute limits
See COMPUTE_PLAN.md: about 44 to 172 T4-hours including 50% headroom [E]. If E6 shows the plan does not fit, lower the per-run limit equally for all arms before M2 and record it. Never cut seeds or budget for one arm only.
