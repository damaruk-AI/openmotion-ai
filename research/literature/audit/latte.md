# Audit: Latte

Source: https://arxiv.org/pdf/2401.03048v3 (v3, 1 May 2025).

**Reading status: FULL TEXT READ** (main text and appendix; figures as extracted text only).

Tags: **[P]** checked in the paper's text. **[A]** authors' claim, not reproduced. **[E]** our estimate or inference.

## Architecture
- [P] Latent diffusion transformer. Four space/time variants: (1) alternating spatial and temporal blocks, (2) all spatial then all temporal, (3) factorized attention inside a block, (4) parallel heads.
- [P] Variant 1 did best on FaceForensics. Variant 4 used about a quarter of the FLOPs and did worst. XL has 673.68M parameters.
- [P] No full 3D attention baseline, so the paper does not show how factorized attention compares with full attention.

## Pretrained components
- [P] VAE borrowed from Stable Diffusion 1.4.
- [P] Text-to-video initializes its spatial blocks from PixArt-α.
- The text encoder is not named in the paper.
- [A] On FaceForensics, random initialization ended far better than ImageNet-pretrained DiT initialization.

## Objective and losses
- [P] Noise-prediction squared error plus the variational bound term for learned covariance.

## Data and licensing
- [P] FaceForensics, SkyTimelapse, UCF101 (training and test splits both used), Taichi-HD; 16 frames at 256 px. Text-to-video uses Vimeo25M.
- Licences and consent are not discussed. [E] FaceForensics is face footage, so consent matters for any reuse.

## Compute and hardware
- [P] 8 NVIDIA A100 80 GB GPUs. Forward FLOPs reported: 5,573 G (variant 1), 1,545 G (variant 4).
- Training time and total steps are not stated in the text.

## Evidence
- Video, 16 frames. FVD over 2,048 clips; baselines taken from other papers.
- [A] FVD without / with joint image training: FaceForensics 34.00 / 27.08; SkyTimelapse 59.82 / 42.67; UCF101 477.97 / 202.23; Taichi-HD 159.60 / 97.09.

## Under D-004
**Can study or adopt:** alternating space/time blocks, per-frame patch embedding, adaptive layer norm, image-video joint training.

**Cannot adopt:** Stable Diffusion VAE, PixArt-α or DiT initialization, released weights.

[E] Joint image-video training is relevant to H5 and E9.
