# Audit: Open-Sora 2.0

Source: https://arxiv.org/html/2503.09642v3 (dated 2 March 2026).

**Reading status: INCOMPLETE.** Main sections 1 to 9, references and part of Appendix A were received. The text cut off before Appendices B to I.

Tags: **[P]** checked in the paper's text. **[A]** authors' claim, not reproduced. **[E]** our estimate or inference.

## Architecture
- [P] Video transformer with dual-stream then single-stream blocks (inspired by FLUX), full attention, 3D rotary position embedding.
- [P] Initial autoencoder is the HunyuanVideo VAE (4×8×8), used with patch size 2. A new Video DC-AE (4×32×32, 128 channels, patch size 1) was adapted later; its generator did not fully converge and underperforms the original.
- [P] Image conditioning by channel concatenation; text-to-video runs as text to image (FLUX) to video.

## Pretrained components and external models
| Part | Model | Role |
|---|---|---|
| Generator initialization | FLUX (11B, distilled) | Weights |
| Autoencoder | HunyuanVideo VAE | Weights |
| Text encoders | T5-XXL, CLIP-L | Weights |
| DC-AE training | LPIPS; DINOv2 latent alignment | Loss and teacher |
| Captions | LLaVA-Video (256 px); Qwen 2.5 Max (768 px, proprietary) | Data preparation |
| Filtering | Aesthetic predictor, PaddleOCR | Data preparation |
| First frame at inference | FLUX | Generation |

[E] The filter tool list, including FFmpeg for motion score, OpenCV for blur and PySceneDetect for camera jitter, comes from section pointers in the reference list; Appendix B itself was not received.

## Objective and losses
- [P] Flow matching on latents; the network predicts the velocity X0 − X1. Timesteps are logit-normal, then shifted by a factor proportional to frames × height × width.
- [P] DC-AE: no KL term. L1 + 0.5 LPIPS for 250k steps, then plus 0.05 adversarial for 200k steps.

## Data and licensing
- [P] Filtering pyramid: 70M clips (256 px text-to-video), 10M (256 px), 5M (768 px); clips of 2 to 8 s.
- Data sources and data licences: not stated in the parts read.
- The code repository is Apache-2.0 (checked earlier on GitHub); that does not license the training data or third-party weights.

## Compute and hardware
- [A] H200 (141 GB). Stages: 2,240 + 384 + 1,536 = 4,160 GPU-days; $199.6k at an assumed $2 per GPU-hour, for one full run.
- [P] The cost table lists generator stages only. DC-AE training (8 GPUs, 450k steps) and its generator adaptation are not in it.

## Evidence
- Video (text-to-video and image-to-video), 256 and 768 px, up to 128 frames.
- [A] Comparable to HunyuanVideo and Runway Gen-3 Alpha on human preference (100 prompts, 10 raters) and VBench.
- [A] Limitations: blur and slow adaptation with high-compression autoencoders, object distortion, unnatural physics.

## Under D-004
**Can study or adopt:** block design, 3D rotary embedding, flow matching with shifted timesteps, low resolution first, image-to-video resolution adaptation, channel-concatenation conditioning, decoupled guidance, a DC-AE architecture trained only with our own losses.

**Cannot adopt:** FLUX initialization, HunyuanVideo VAE, T5-XXL or CLIP weights, LPIPS, DINOv2 alignment. Pretrained filters wait on D-014. Captioning is allowed with disclosure.

[E] Its reported cost and quality do not transfer to a from-scratch model.
