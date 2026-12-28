# Audit: Scalable Diffusion Models with Transformers (DiT)

Source: ICCV 2023 open-access paper by William Peebles and Saining Xie: https://openaccess.thecvf.com/content/ICCV2023/papers/Peebles_Scalable_Diffusion_Models_with_Transformers_ICCV_2023_paper.pdf (arXiv 2212.09748).

**Reading status: INCOMPLETE.** The conference main text was read. The appendix of the arXiv version was not (that PDF was too large to fetch).

Tags: **[P]** checked in the paper's text. **[A]** authors' claim, not reproduced. **[E]** our estimate.

## Architecture
- [P] Transformer on patches of a VAE latent (32×32×4 for a 256 px image), conditioned on timestep and class by adaLN-Zero. Sizes S, B, L, XL; patch sizes 2, 4, 8.
- [P] adaLN-Zero did better than cross-attention or extra tokens. This compared class-label conditioning, not text.

## Pretrained components
- [P] An off-the-shelf pretrained Stable Diffusion VAE (8× downsampling).

## Objective and losses
- [P] DDPM noise prediction with squared error; covariance trained with the full KL term; classifier-free guidance.

## Data and licensing
- [P] ImageNet, class-conditional, 256 and 512 px; horizontal flips only. Licence not discussed.

## Compute and hardware
- [P] JAX on TPU-v3 pods; DiT-XL/2 runs about 5.7 iterations per second on 256 cores of TPU-v3 at batch 256. 7M steps at 256 px, 3M at 512 px.
- [P] XL/2 forward pass: 118.6 GFLOPs at 256 px, 524.6 at 512 px. Training compute is approximated as GFLOPs × batch × steps × 3.
- [E] 7M steps at that rate is about 14 days. By that formula it is about 6.4×10²⁰ FLOPs, about 9,100 T4-hours, excluding the VAE.

## Evidence
- **Images only.**
- [A] FID 2.27 at 256 px with guidance 1.5 (9.62 without); 3.04 at 512 px.
- [A] FID improves with forward-pass compute, more than with parameter count.

## Under D-004
**Can study or adopt:** transformer backbone, adaLN-Zero, FLOP-based comparison.

**Cannot adopt:** the pretrained VAE or any released DiT weights.

[E] The reported FID depends on a pretrained latent space and does not carry over to ours.
