# Compute Plan

Figures checked December 2026. Quotas and prices change; verify before relying on them.

## Published reference points
| Work | Reported compute (authors' figures) | What it does not include |
|---|---|---|
| Open-Sora 2.0 (11B video) | 4,160 H200 GPU-days (99,840 GPU-hours), $199.6k at $2/GPU-hour, one full run | Flux initialization, initial HunyuanVideo VAE, T5-XXL/CLIP, DC-AE training and adaptation, captioning, failed runs |
| xGen-VideoSyn-1 | 40 H100-days (VAE) + 642 to 672 H100-days (DiT; the paper gives both), about 16,400 to 17,100 GPU-hours | Pretraining of the Stable Diffusion image VAE it adapts, the PixArt-α initialization and T5; data captioning; development runs |
| MicroDiT (images only, 1.16B) | $1,890; 8×H100 for 2.6 days (about 500 GPU-hours) | Pretraining of its SDXL VAE and CLIP text encoder; precomputing latents and embeddings; generators of its 15M synthetic images; video; development runs |

Scale check (arithmetic only, not a feasible plan): 99,840 GPU-hours at 60 T4-hours a week is about 32 years. A T4 is also far slower than an H200, and 16-bit weights for 11B parameters alone need about 22 GB, more than one 16 GB T4.

**Hypothesis (untested until E6):** free tiers support R1 and parts of R2 at most, and a broad foundation model needs institutional or sponsored compute.

## Pixel-space video reference points
| Work | Reported by authors | Not reported |
|---|---|---|
| JVT-XL (679M) | 1.082 TFLOPs per forward; batch 256 on 8×80 GB GPUs, about 1M updates; inference peak 2.65 GiB for one clip | Training time, training memory |
| U-JiT-B / XL (98M / 587M), 128 px | 265 GFLOPs / 1.3 TFLOPs per forward; batch 128, 600 epochs | Training time, memory, throughput |

**Rough estimates, not reproductions** (assumptions: training costs 3× the forward FLOPs; 19.5 TFLOP/s per T4; data loading, loss networks and failures excluded):
- JVT-XL full run: about 8.3×10²⁰ FLOPs, about 12,000 T4-hours.
- U-JiT-B: about 2,700 T4-hours; XL: about 13,000. These also assume about 390,000 Kinetics-600 training clips, a figure from memory, not taken from the U-JiT paper.
- A 265 GFLOP model costs about 11 T4-hours per million training samples.
- The 3× factor is the same approximation DiT uses for training compute.
- Image references on the same basis: MicroDiT (3.45×10²⁰ FLOPs, reported) about 4,900 T4-hours; DiT-XL/2 at 256 px for 7M steps about 9,100; JiT-B/16 for 600 epochs about 800, assuming 1.28M ImageNet images (from memory).
- **Memory:** training 679M parameters needs about 13.6 GB for weights, gradients, AdamW state and an EMA copy at 32-bit, before activations. An XL model is unlikely to fit one T4.

The published scales are far beyond the provisional caps. R1 comparisons must use much smaller models, and published rankings may not hold at that size.

## E10 and E11 budget (estimate, untested)
Our plan uses about 33M parameters and 256 tokens. Planning figure: about 6 GFLOPs per forward (recalled from the DiT paper's small model; its appendix was not read), so 1×10¹⁷ FLOPs is about 87,000 generator steps at batch 64 with no tokenizer. These are planning estimates; counted FLOPs and wall-clock time will be reported separately.

| Item | FLOPs | T4-hours at 19.5 TFLOP/s | T4-hours at 5 TFLOP/s |
|---|---|---|---|
| Learning-rate pilots (8 runs) | 8×10¹⁶ | 1.1 | 4.4 |
| Tokenizer-share pilot (up to 2, optional) | 2×10¹⁶ | 0.3 | 1.1 |
| Noise pilot (9 runs) | 1.8×10¹⁷ | 2.6 | 10 |
| E10 full runs (9) | 9×10¹⁷ | 12.8 | 50 |
| E11 wavelet pilot (2 runs) | 2×10¹⁶ | 0.3 | 1.1 |
| E11 new runs (9) | 9×10¹⁷ | 12.8 | 50 |
| Total | 2.1×10¹⁸ | 30 | 117 |
| Total with 50% headroom | | 45 | 175 |

19.5 TFLOP/s is probably optimistic for a small model; 5 is a pessimistic guess. Neither is measured. At 30 quota hours a week on one T4 this is about 1.5 to 5.8 weeks.

**Caps versus estimate:** the caps are 70 T4-hours for E10 (including pilots) and 50 for E11 (including its pilot), each a total across all candidates, 120 together. The estimate with headroom splits into E10 25–98 and E11 20–77, so the slow case exceeds both caps. The protocol (section 12) then lowers the per-run FLOPs equally for all arms before the full runs: none needed at about 6.4 TFLOP/s or faster (8.5 with 12 E11 runs); 7.7×10¹⁶ at 5 TFLOP/s; no start below about 2.3 TFLOP/s.

**Limits:** single 16 GB GPUs, sessions of about 12 hours (secondary source), a floating weekly quota, no multi-node training. Hence: checkpointing is mandatory and nothing larger than this scale is claimed. Data is either generated on the fly or rendered once and cached; E1 measures generation throughput to decide, before any model-training pilot; a small speed test may be run only after R0 approval (D-006).

**200 T4-hour checkpoint (D-006):** cumulative across the whole project. Pause before crossing it and request owner approval. It is not a budget and authorizes no spending.

## Text-encoder budget (provisional, untested)
Rule of thumb (not verified here): training FLOPs ≈ 6 × parameters × tokens. Throughput assumption: 19.5 TFLOP/s on a T4 (30% of peak, as in the D2L figure below). Data loading and failed runs are excluded.

| Encoder | Pretraining tokens | Provisional T4-hours |
|---|---|---|
| 10M parameters | 1 billion | about 0.9 |
| 25M parameters | 1 billion | about 2.1 |
| 25M parameters | 10 billion | about 21 |
| BERT-base size | as BERT | about 400 (D2L estimate) |

D2L source: https://d2l.ai/slides/pytorch/chapter_appendix-tools-for-deep-learning/hosted-notebooks.html

Consequence: E5 is limited to encoders of at most 25M parameters and 1 billion pretraining tokens. Three seeds of pretraining take about 6.4 hours, leaving about 23.6 of the provisional 30 for nine generator runs (about 2.6 each). Whether such an encoder or such runs are enough is unknown. A BERT-base-size encoder is not budgeted.

## Sources to pursue, in order
1. **Kaggle:** about 30 session-hours a week on 2×T4 (16 GB each), 12-hour sessions; quota floats.
2. **Home institution:** find a faculty supervisor; ask about department or HPC GPUs.
3. **IndiaAI Compute Portal** (https://compute.indiaai.gov.in): students and researchers can apply; secondary sources report about ₹65/GPU-hour, subsidy up to 40%, and faculty verification for smaller unsubsidised requests. Confirm on the portal. At ₹65, 1,000 GPU-hours is ₹65,000 before subsidy.
4. **Google TPU Research Cloud:** free TPU quota for accepted researchers who share results; VMs and storage are billed. Needs a TPU-compatible code path.
5. **Cloud research/student credits and sponsors:** apply once E6 gives measured numbers.
6. **Community GPUs:** best for data processing, evaluation and independent small runs. Synchronous training over home internet is a research problem, not an assumption.

## Rules
- Every experiment has a GPU-hour cap before it starts. All caps and estimates are provisional until measured in E6.
- Debug on CPU or tiny inputs first.
- Cache latents and text embeddings.
- A grant request states: question, measured throughput, hours needed, data rights, release plan.
