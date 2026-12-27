# Architecture Comparison

No architecture is decided. Every For/Against entry is a **hypothesis to test** unless a source is named; OPENMOTION has measured none of them.

## Video representation
| Option | For | Against | Reference |
|---|---|---|---|
| Causal 3D VAE | Mainstream; handles images and video | Training one well is a project of its own; xGen adapted a pretrained image VAE, which D-004 excludes | xGen, Wan |
| High-compression AE | Far fewer tokens | Open-Sora 2.0 reports blur and slower generator adaptation | Open-Sora 2.0 |
| Discrete tokenizer | Suits token-based generators | Quantization training adds complexity | MAGVIT-v2 |
| Joint tokenizer/denoiser design | Better use of high compression | Couples two hard problems | LTX-Video |
| Raw pixels, large patches (JiT-style) | No tokenizer, pretraining or extra loss | Shown on images only; video and cost at higher resolution untested | JiT |

Under D-004, tokenizer training cannot use pretrained perceptual losses such as LPIPS. Use pixel or frequency-domain losses, and train any discriminator from scratch. Sharp reconstruction may be harder to reach.

## Generative core
| Option | For | Against | Reference |
|---|---|---|---|
| DiT, factorized space/time attention | Cheaper per step | May weaken motion coherence | Latte |
| DiT, full 3D attention | Direct long-range mixing | Cost grows quadratically with tokens | Open-Sora 2.0 |
| Space-time U-Net | Generates whole clip in one pass | Published design builds on a pretrained image model | Lumiere |
| Transformer over discrete tokens (masked or autoregressive) | Masked decoding needs few steps (12 to 24 for video) | Needs a strong tokenizer; autoregressive decoding is slow (1,280 steps) | MAGVIT-v2 |

## Objective
| Option | Note |
|---|---|
| Diffusion (noise or v prediction) | Well understood baseline |
| Rectified flow / flow matching | Simple velocity target; used by Open-Sora 2.0; SD3 study favours re-weighted timestep sampling for images |

## Text conditioning (all from scratch)
| Option | Note |
|---|---|
| Text-only pretraining, then freeze | Cacheable embeddings; needs licensed text and extra compute |
| Joint training with the generator | GLIDE did this for images; limited to the language seen in captions |
| Contrastive video/image-text | Needs large paired data |

## Candidates for R1 (not a decision)
**A. Latent:** our own small causal 3D VAE + small DiT (factorized and full attention) + rectified flow.

**B. Raw pixels:** JiT-style transformer that predicts clean video patches, with no tokenizer. JiT (https://arxiv.org/abs/2511.13720) shows this for class-conditional **images** only; applying it to video is hypothesis H8.

Example token counts at 64×64, by arithmetic: B with 8×8×4 patches on 16 frames gives 256 tokens of 768 values; A with 4×8×8 compression on 17 frames and 1×2×2 patches gives 80 tokens.

E10 compares A and B at equal GPU-hours. Text conditioning for either uses our own small text encoder (R2).

## Main tension
Strong published results usually reuse pretrained parts. Open-Sora 2.0 initialized its generator from Flux, started from the HunyuanVideo VAE and used T5-XXL and CLIP. Our rules exclude all of these, so **their reported quality and cost do not transfer to us.**
