# Architecture Comparison

No architecture is decided. Assessments below are **judgments to test**, not measured results.

## Video representation
| Option | For | Against | Reference |
|---|---|---|---|
| Causal 3D VAE | Mainstream; handles images and video | Training one well is a project of its own | xGen, Wan |
| High-compression AE | Far fewer tokens | Open-Sora 2.0 reports blur and slower generator adaptation | Open-Sora 2.0 |
| Discrete tokenizer | Suits autoregressive models | Quantization training adds complexity | MAGVIT-v2 |
| Joint tokenizer/denoiser design | Better use of high compression | Couples two hard problems | LTX-Video |
| Low-res pixel space | No autoencoder needed; good debugging baseline | Does not scale | — |

Under D-004, tokenizer training cannot use pretrained perceptual losses such as LPIPS. Use pixel or frequency-domain losses, and train any discriminator from scratch. Sharp reconstruction may be harder to reach.

## Generative core
| Option | For | Against | Reference |
|---|---|---|---|
| DiT, factorized space/time attention | Cheaper per step | May weaken motion coherence | Latte |
| DiT, full 3D attention | Direct long-range mixing | Cost grows quadratically with tokens | Open-Sora 2.0 |
| Space-time U-Net | Generates whole clip in one pass | Published design builds on a pretrained image model | Lumiere |
| Autoregressive over tokens | One model family with language | Slow sampling; needs a strong tokenizer | MAGVIT-v2 |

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

## Current candidate (baseline to beat, not a decision)
Small causal 3D VAE + small DiT (factorized and full attention both tested) + rectified flow + cross-attention to our own small text encoder.

## Main tension
Strong published results usually reuse pretrained parts. Open-Sora 2.0 initialized its generator from Flux, started from the HunyuanVideo VAE and used T5-XXL and CLIP. Our rules exclude all of these, so **their reported quality and cost do not transfer to us.**
