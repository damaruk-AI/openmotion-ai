# Audit: Back to Basics: Let Denoising Generative Models Denoise (JiT)

Source: https://arxiv.org/html/2511.13720v2 by Tianhong Li and Kaiming He.

**Reading status: FULL TEXT READ** (version 2; figures as extracted text only).

Tags: **[P]** checked in the paper's text. **[A]** authors' claim, not reproduced. **[E]** our estimate.

## Architecture
- [P] Plain vision transformer on large raw-pixel patches (16 px at 256, 32 px at 512). The network outputs the clean image.
- [P] adaLN-Zero plus in-context class tokens, a linear bottleneck patch embedding, SwiGLU, RMSNorm, RoPE and query-key normalization.

## Pretrained components
- [P] None: no tokenizer, pretraining, perceptual loss, adversarial loss or representation alignment.

## Objective and losses
- [P] Predict clean data, take the squared error on the velocity; logit-normal time sampling; 50-step Heun sampling.
- [P] An appendix explores an extra classification loss; the main results do not use it.

## Data and licensing
- [P] ImageNet, class-conditional. Licence not discussed.

## Compute and hardware
- [A] B/16: 131M parameters, 25 GFLOPs; L/16: 459M, 88; H/16: 953M, 182; G/16: about 2B, 383. Batch 1,024; up to 600 epochs.
- [P] Acknowledges Google TPU Research Cloud and MIT GPU resources; training time is not given.
- [E] B/16 for 600 epochs is about 800 T4-hours, using 3× forward FLOPs and 1.28M images (from memory).

## Evidence
- **Images only.** The paper has no video experiments.
- [A] ImageNet 256 FID after 600 epochs: 3.66 (B), 2.36 (L), 1.86 (H), 1.82 (G).
- [A] At 768 values per patch, only clean-data prediction worked well. At 48 values per patch (ImageNet 64×64), all prediction targets performed similarly.

## Under D-004
**Can study or adopt:** clean-data prediction, bottleneck patch embedding, plain transformer on pixels.

**Cannot adopt:** released JiT weights.

[E] Transfer to video is untested here; see JVT and U-JiT, and hypothesis H8.
