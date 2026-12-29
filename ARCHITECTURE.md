# Architecture Comparison

No architecture is decided. Every For/Against entry is a **hypothesis to test** unless a source is named; OPENMOTION has measured none of them.

## Video representation
| Option | For | Against | Reference |
|---|---|---|---|
| Causal 3D VAE | Mainstream; handles images and video | Training one well is a project of its own; xGen adapted a pretrained image VAE, which D-004 excludes | xGen, Wan |
| High-compression AE | Far fewer tokens | Open-Sora 2.0 reports blur and slower generator adaptation | Open-Sora 2.0 |
| Discrete tokenizer | Suits token-based generators | Quantization training adds complexity | MAGVIT-v2 |
| Joint tokenizer/denoiser design | Better use of high compression | Couples two hard problems | LTX-Video |
| Raw pixels (plain or hierarchical) | No tokenizer stage | Published video results are not reproduced by us; the best one uses a pretrained perceptual loss | JiT, JVT, U-JiT |

Under D-004, tokenizer training cannot use pretrained perceptual losses such as LPIPS. Use pixel or frequency-domain losses, and train any discriminator from scratch. Sharp reconstruction may be harder to reach.

## Generative core
| Option | For | Against | Reference |
|---|---|---|---|
| DiT, factorized space/time attention | Cheaper per step | May weaken motion coherence (untested: Latte has no full-attention baseline) | Latte |
| DiT, full 3D attention | Direct long-range mixing | Cost grows quadratically with tokens | Open-Sora 2.0 |
| Space-time U-Net | Generates whole clip in one pass | Published design builds on a pretrained image model | Lumiere |
| Transformer over discrete tokens (masked or autoregressive) | Masked decoding needs few steps (12 to 24 for video) | Needs a strong tokenizer; autoregressive decoding is slow (1,280 steps) | MAGVIT-v2 |

## Objective
| Option | Note |
|---|---|
| Diffusion (noise or v prediction) | Well understood baseline |
| Rectified flow / flow matching | Simple velocity target; used by Open-Sora 2.0; SD3 study favours logit-normal timestep sampling for images; with uniform sampling rectified flow ranked below the ε/linear diffusion baseline there |

## Text conditioning (all from scratch)
| Option | Note |
|---|---|
| Text-only pretraining, then freeze | Cacheable embeddings; needs licensed text and extra compute |
| Joint training with the generator | GLIDE did this for images; limited to the language seen in captions |
| Contrastive video/image-text | Needs large paired data |

## Candidates for R1 research (none selected)
This is research only: R0 is not approved and no code exists.

| | A: own tokenizer + latent generator | B: plain pixel transformer (JVT-style) | C: hierarchical pixel transformer (U-JiT-inspired) |
|---|---|---|---|
| Stages | Tokenizer, then generator | One | One |
| Structure | Causal video tokenizer + DiT | DiT on large raw patches | U-shaped: fine patches outside, large patches in the middle |
| Video evidence (published) | MAGVIT-v2, Latte, U-JiT latent baselines | JVT | U-JiT |
| Changes needed for D-004 | No pretrained weights, perceptual losses or pretrained-flow losses | None for class or unconditional training | Remove the LPIPS loss |
| Main unknown | Tokenizer quality without pretrained losses | Detail preservation | Quality without LPIPS |

### Candidate A: separately trained tokenizer
Published tokenizer recipes use losses that D-004 excludes:
- **MAGVIT-v2** (https://arxiv.org/abs/2310.05737): perceptual and GAN losses.
- **Cosmos Tokenizer** (https://research.nvidia.com/labs/cosmos-lab/cosmos-tokenizer/): VGG-19 perceptual and Gram losses, an optical-flow loss citing a learned flow model (Teed and Deng), then an adversarial stage. Its released weights are pretrained and cannot be used. The page reports reconstruction, not generation.

Its design ideas (causal, wavelet input, factorized space/time layers) can be studied. Its reported reconstruction quality cannot be assumed for our losses.

### Candidate B: JVT (https://arxiv.org/abs/2611.18549)
- Plain DiT-style transformer: no autoencoder, cascade, detailer or U-Net skips. Predicts clean video with a velocity MSE loss, as in JiT.
- 16×256×256 clips, 16×16 spatial patches, temporal factor 4, 1,024 visual tokens.
- Patch embedding: 2D per frame, then 1D over time, with a 32-channel bottleneck.
- Optional register tokens with register guidance (helped on UCF-101, little elsewhere); standard AdaLN.
- JVT-XL: 28 layers, width 1,152, 16 heads, 678.8M parameters, 1.082 TFLOPs per forward pass.
- Reported FVD (2,048 samples), JVT vs Latte: UCF-101 class-conditional 136.5 vs 477.97; FaceForensics 32.86 vs 34.00; SkyTimelapse 46.58 vs 59.82; Taichi-HD 119.1 vs 159.60.
- **Caveats:** baseline numbers come from other papers with different setups. Latte with joint image training does better than JVT on the last three (27.08, 42.67, 97.1).
- The camera-control extension takes depth targets from a frozen pretrained model (Pi3X). D-004 excludes that part.

### Candidate C: U-JiT (https://arxiv.org/abs/2611.04764)
**Progressive patch-size design**
- Three levels: two encoder/decoder levels around one main level.
- Finest patches are single pixels (1×1×1) or 2×2×1. The main level uses JiT's large patch: 8×8×4 at 128 px, 32×32×8 at 256 px. Exact middle-level sizes are not recorded here (the extracted table was unreadable).
- Learned spatial then temporal down/upsampling, one skip connection per level, attention in 8×8×4 windows, and compressed attention at the pixel level.

**Reported results (Kinetics-600; lower is better)**

| Task | U-JiT | JiT | Best latent baseline | U-JiT / JiT parameters |
|---|---|---|---|---|
| 5 frames to 12, 128 px, XL: FVD / FID | 0.61 / 3.15 | 0.71 / 5.29 | 0.62 / 11.05 (Wan2.1) | 587M / 644M |
| 1 frame to 15, 256 px, f32t8: FVD / FID | 2.55 / 7.20 | 5.86 / 30.27 | 2.66 / 9.97 (Wan2.2) | 478M / 700M |
| Class to 65 frames, 256 px: FVD / FID | 3.00 / 12.65 | 6.88 / 32.60 | 3.31 (Wan2.1) / 17.44 (Cosmos) | 478M / 707M |

- **Uses LPIPS (weight 0.25); JiT and latent baselines do not.** The comparison mixes an architecture change with a loss change.
- Removing LPIPS (U-JiT-L, f32t8, 400 epochs, 5,000 samples): FVD 5.35 to 6.33, FID 19.20 to 35.47.
- JiT figures above use the improved sampling. With basic sampling JiT scores 0.86 FVD on the first task, which explains the larger gains quoted in the paper's introduction than in its abstract.

### Evidence and provenance
| Work | Evidence type | Generator from scratch? | Pretrained parts in the work or its comparisons |
|---|---|---|---|
| JiT | **Images only** (ImageNet) | Yes | None in the core method |
| U-JiT | Video | Yes | LPIPS loss; latent baselines use pretrained Wan, LTX and Cosmos tokenizers |
| JVT | Video | Yes | Latte baseline uses the Stable Diffusion 1.4 VAE; camera task uses Pi3X |
| MAGVIT-v2 | Video prediction and class-conditional; images | Yes | Perceptual loss |
| Cosmos Tokenizer | **Video reconstruction only** | Tokenizer only | VGG-19 and flow losses |

FVD and FID use pretrained networks for evaluation only. Numbers from different papers, datasets or sample counts are not comparable.

### R1 scale
At 64×64 and 16 frames (arithmetic): B with 4×8×8 patches (time, height, width) gives 256 tokens of 768 values. A with a 4×4×4 tokenizer and 1×2×2 patches also gives 256 tokens. C shares B's main level and has 16,384 tokens at a 2×2×1 (height, width, time) outer level, so windowed attention is needed.

JiT found that the prediction target mattered greatly at 768 values per patch (ImageNet 256×256) but little at 48 (64×64). Patch size and prediction target should therefore be tested together at our scale.

E10 compares A, B and C at equal parameters and training FLOPs; E11 isolates the hierarchy and the loss. See research/evaluations/E10_E11_PROTOCOL.md. Text conditioning is a later, separate step with our own encoder.

## Main tension
Strong published results usually reuse pretrained parts. Open-Sora 2.0 initialized its generator from Flux, started from the HunyuanVideo VAE and used T5-XXL and CLIP. Our rules exclude all of these, so **their reported quality and cost do not transfer to us.**
