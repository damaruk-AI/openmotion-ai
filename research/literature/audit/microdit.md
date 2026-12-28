# Audit: Stretching Each Dollar (MicroDiT)

Source: https://arxiv.org/pdf/2407.15811 (version 1, 22 July 2024).

**Reading status: FULL TEXT READ** (main text and appendices; figures as extracted text only).

Tags: **[P]** checked in the paper's text. **[A]** authors' claim, not reproduced. **[E]** our estimate.

## Architecture
- [P] DiT-XL/2 with an 8-expert mixture-of-experts layer in alternate blocks, layer-wise width scaling and cross-attention to captions. 1.16B parameters.
- [P] A 6-block patch mixer (about 13% of backbone parameters) processes all patches before 75% of them are masked. A short unmasked finetune follows.

## Pretrained components
- [P] Stable Diffusion XL 4-channel VAE; DFN-5B CLIP ViT-H/14 text encoder.
- [P] LLaVA captions for Segment Anything images; Phi-3 to merge TextCaps captions; a CLIP filter for the small ablation dataset; GPT-4o as an evaluator.
- [P] Only the diffusion transformer and patch mixer are trained from scratch.

## Objective and losses
- [P] EDM denoising loss (squared error) in latent space, log-normal noise levels, computed on unmasked patches only.

## Data and licensing
- [P] Real, about 22M: CC12M (10.9M), Segment Anything (11.1M), TextCaps (28K).
- [P] Synthetic, about 15M: JourneyDB (4.2M, Midjourney images), DiffusionDB (10.7M after filtering, first phase only).
- The paper calls the data publicly available or openly accessible. It does not analyse licences. [E] Public access is not permission to train or release.

## Compute and hardware
- [A] One 8×H100 node, 2.6 days, $1,890 at $30 per node-hour; 3.45×10²⁰ FLOPs in total.
- [P] Excludes precomputing image latents and text embeddings.
- [E] At 19.5 TFLOP/s per T4, 3.45×10²⁰ FLOPs is about 4,900 T4-hours.

## Evidence
- **Images only** (text-to-image, 256 and 512 px).
- [A] FID 12.66 on COCO (30K samples); GenEval 0.46.
- [A] Synthetic data: real-only and real-plus-synthetic scored almost the same on FID (12.72 vs 12.66) and GenEval (0.46 both). The benefit shows in CLIP score (26.67 vs 28.14) and in preferences judged by GPT-4o, not by people.
- [A] A 16-channel VAE did worse than a 4-channel one at this budget.
- [A] Weak text rendering, counting, position and colour attribution.

## Under D-004
**Can study or adopt:** deferred patch masking, patch mixer, mixture-of-experts, layer-wise scaling, masked pretraining then unmasked finetune, FLOP-based budgeting.

**Cannot adopt:** SDXL VAE, CLIP text encoder. Synthetic training images wait on D-015; pretrained filtering on D-014.

[E] Its cost is not a from-scratch cost: the autoencoder and text encoder came free.
