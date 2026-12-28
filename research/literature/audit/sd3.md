# Audit: Scaling Rectified Flow Transformers (SD3)

Source: https://arxiv.org/html/2403.03206v1 (Stability AI).

**Reading status: INCOMPLETE.** Sections 1 to 4 and the start of Section 5.1 (Tables 1 and 2) were received. The page was cut off there: the rest of Section 5, the data, training and scaling material and all appendices are unread.

Tags: **[P]** checked in the paper's text. **[A]** authors' claim, not reproduced. **[E]** our estimate or inference.

## Architecture
- [P] Multimodal DiT: text and image tokens have separate weights and share one attention operation. 2×2 latent patches; width 64 × depth; heads = depth; optional query-key normalization.

## Pretrained components
- [P] A pretrained latent autoencoder and frozen CLIP-L, CLIP-G and T5-XXL text encoders.

## Objective and losses
- [P] Rectified flow, velocity target, z_t = (1 − t)x0 + tε. Alternatives tested: EDM, cosine and LDM-linear schedules; logit-normal, heavy-tailed mode and CosMap timestep sampling.
- [A] Global rank (lower is better): logit-normal(0, 1) 1.54; ε/linear diffusion 2.88; uniform rectified flow 5.67.

## Data, licensing, compute, hardware
- Not received. Make no claims from this audit about them.

## Evidence
- Images only (text-to-image).

## Under D-004
**Can study or adopt:** the two-stream block, rectified flow, logit-normal timestep sampling.

**Cannot adopt:** the pretrained autoencoder and text encoders, released weights.

[E] The sampling result suggests E3 should not compare only uniform rectified flow against diffusion.
