# Audit: LTX-Video

Source: https://arxiv.org/pdf/2501.00103.

**Reading status: FULL TEXT READ** (figures as extracted text only).

Tags: **[P]** checked in the paper's text. **[A]** authors' claim, not reproduced. **[E]** our estimate or inference.

## Architecture
- [P] Video transformer based on PixArt-α: 28 blocks, width 2048, 1.9B parameters, full spatiotemporal self-attention plus cross-attention to text, 3D rotary embedding, query-key normalization.
- [P] Causal video VAE compressing 32×32×8 into 128 channels. Its decoder also performs the last denoising step.
- [P] Image conditioning by giving conditioning tokens their own timestep.

## Pretrained components
- [P] T5-XXL text encoder.
- [P] LPIPS loss in VAE training.
- [P] An in-house captioner and an aesthetic model trained by the authors on hand-tagged pairs (pairs sampled with a multi-label network).
- [P] FLUX.1 made the input images for the image-to-video study.

## Objective and losses
- [P] Transformer: rectified flow, velocity prediction, log-normal timesteps shifted by token count.
- [P] VAE: pixel squared error, L1 on 3D wavelet coefficients, LPIPS, and a "reconstruction GAN" whose discriminator sees the input and reconstruction together.

## Data and licensing
- [P] "Publicly available data, supplemented with licensed material"; filtered for aesthetics and motion; re-captioned.
- Sources, sizes and licence terms are not given.

## Compute and hardware
- Training hardware and time are not reported.
- [A] Inference: 121 frames at 768×512 in about 2 s on an H100 with 20 steps.

## Evidence
- Video (text-to-video and image-to-video), human preference study with 20 raters and 1,000 prompts per task. No FVD.

## Under D-004
**Can study or adopt:** wavelet loss (not learned), a discriminator trained from scratch, causal VAE design, denoising decoder, per-token timestep conditioning.

**Cannot adopt:** T5-XXL, LPIPS, released weights. Aesthetic filtering with pretrained networks waits on D-014.

[E] The wavelet loss is a candidate replacement for perceptual loss in E2 and E11. Whether it is enough is untested.
