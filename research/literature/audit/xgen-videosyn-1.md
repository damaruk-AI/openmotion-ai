# Audit: xGen-VideoSyn-1

Source: https://arxiv.org/pdf/2408.12590 (Salesforce AI Research).

**Reading status: FULL TEXT READ** (main text and appendix; figures as extracted text only).

Tags: **[P]** checked in the paper's text. **[A]** authors' claim, not reproduced. **[E]** our estimate or inference.

## Architecture
- [P] Video VAE (244M) compressing 4×8×8 with causal 3D convolutions; long videos are encoded in overlapping segments.
- [P] Diffusion transformer (731M): 28 blocks, 16 heads, width 1152, spatial and temporal self-attention, cross-attention to text.

## Pretrained components
| Part | Model | Role |
|---|---|---|
| Video VAE start | Stable Diffusion image VAE (sd-vae-ft-mse) | Weights |
| Transformer start | PixArt-α | Weights |
| Text encoder | T5 | Weights |
| Captions | In-house video captioner built on ViT-H-14 and Phi-3; Mistral to rephrase training captions | Data preparation |
| Deduplication, aesthetics, text detection | CLIP features, aesthetic predictor, PaddleOCR | Data preparation |

[P] Scene splitting (PySceneDetect) and motion scoring (grayscale frame differences) are not learned.

## Objective and losses
- [P] Latent diffusion denoising loss with classifier-free guidance. The VAE's loss terms are not listed.

## Data and licensing
- [P] Over 13M video-text pairs, about 25K hours; captions average 84.4 words. VAE: a subset of Kinetics plus internal videos.
- Sources of the 13M clips and their licences are not given.

## Compute and hardware
- [A] VAE about 40 H100-days. Transformer: the abstract says about 642 H100-days; Section 5.1 and Table 2 say 672. The paper does not reconcile them.
- [E] Neither figure includes training the image VAE, PixArt-α or T5.

## Evidence
- Video, up to about 14 s at 720p. VBench subset against Open-Sora V1.1, and a crowd-sourced user study.
- [A] The image VAE still reconstructs better than the video VAE.

## Under D-004
**Can study or adopt:** causal 3D convolutions, segmented encoding, size bucketing, non-learned scene splitting and motion scoring.

**Cannot adopt:** SD VAE start, PixArt-α initialization, T5. CLIP, aesthetic and OCR filtering wait on D-014. Captioning is allowed with disclosure.
