# Literature Review

## Reading depth (be honest about this)
- **[F]** full text read
- **[INCOMPLETE]** only the parts named; the record is not fully verified
- **[A]** abstract page only, **[S]** search excerpts only (records outside the priority ten)
- **[Q]** queued, not read

"NR" = not reviewed yet; it does not mean the paper omits it. Notes marked *verify* are unconfirmed. Every result below is the authors' claim: OPENMOTION has reproduced none of them. Retrieved December 2026.

Detailed audit records are in [audit/](audit/).

## Priority ten: 6 read in full, 4 incomplete
| Paper | Status |
|---|---|
| MAGVIT-v2 | [F] |
| Open-Sora 2.0 | INCOMPLETE |
| MicroDiT | [F] |
| Rectified flow transformers (SD3) | INCOMPLETE |
| DiT | INCOMPLETE |
| Latte | [F] |
| Wan | INCOMPLETE |
| LTX-Video | [F] |
| xGen-VideoSyn-1 | [F] |
| Flow Matching | [F] |

## Records

### Latte: Latent Diffusion Transformer for Video Generation [F]
- Authors: Xin Ma, Yaohui Wang, Xinyuan Chen, Gengyun Jia, Ziwei Liu, Yuan-Fang Li, Cunjian Chen, Yu Qiao
- Date: 2024-01-05 (v3 2025-05-01). Link: https://arxiv.org/abs/2401.03048
- Architecture: latent diffusion transformer; four space/time variants; alternating spatial and temporal blocks did best; no full 3D attention baseline
- Objective: diffusion. Data: FaceForensics, SkyTimelapse, UCF101, Taichi-HD; Vimeo25M for text-to-video
- Compute: 8 A100 80 GB; forward FLOPs reported; training time NR
- Pretrained components: Stable Diffusion 1.4 VAE; PixArt-α initialization for text-to-video
- Results/limits: authors report strong FVD, much better with joint image-video training
- Compatibility: design usable; pretrained parts excluded. Audit: audit/latte.md

### Lumiere: A Space-Time Diffusion Model for Video Generation [A]
- Authors: Omer Bar-Tal, Hila Chefer, Omer Tov, Charles Herrmann, Roni Paiss, Shiran Zada, Ariel Ephrat, Junhwa Hur, Guanghui Liu, Amit Raj, Yuanzhen Li, Michael Rubinstein, Tomer Michaeli, Oliver Wang, Deqing Sun, Tali Dekel, Inbar Mosseri
- Date: 2024-01-23. Link: https://arxiv.org/abs/2401.12945
- Architecture: space-time U-Net generating the full clip in one pass
- Objective: diffusion. Data: NR. Compute: NR
- Results/limits: authors report state-of-the-art text-to-video; low-resolution base output; limits NR
- Lesson: keyframes-then-interpolate can hurt global consistency; downsample in time too
- Compatibility: relies on a pretrained text-to-image model; idea only

### xGen-VideoSyn-1 [F]
- Authors: Can Qin, Congying Xia, Krithika Ramakrishnan, Michael Ryoo, Lifu Tu, Yihao Feng, Manli Shu, Honglu Zhou, Anas Awadalla, Jun Wang, Senthil Purushwalkam, Le Xue, Yingbo Zhou, Huan Wang, Silvio Savarese, Juan Carlos Niebles, Zeyuan Chen, Ran Xu, Caiming Xiong
- Date: 2024-08-22. Links: https://arxiv.org/abs/2408.12590, https://arxiv.org/pdf/2408.12590
- Architecture: 4×8×8 video VAE and a 731M spatial/temporal DiT with cross-attention
- **Pretrained components:** Stable Diffusion image VAE start; PixArt-α transformer initialization; T5 text encoder; captioner and filters built on pretrained networks
- Objective: latent diffusion. Data: over 13M video-text pairs; sources and licences NR
- Compute: about 40 H100-days (VAE); 642 (abstract) or 672 (Section 5.1 and Table 2) for the DiT
- Results/limits: over 14 s of 720p; competitive per authors
- Compatibility: not usable as published under D-004. Audit: audit/xgen-videosyn-1.md

### Open-Sora 2.0: Training a Commercial-Level Video Generation Model in $200k [INCOMPLETE: main text; appendices B to I not received]
- Authors: Open-Sora Team (Xiangyu Peng et al.)
- Date: 2025-03-12 (v3 2026-03-02). Link: https://arxiv.org/abs/2503.09642. Code: https://github.com/hpcaitech/Open-Sora (Apache-2.0)
- Architecture: 11B hybrid dual/single-stream DiT, 3D RoPE, Video DC-AE (4×32×32) variant; T5-XXL and CLIP-L
- Objective: flow matching
- Data: staged pyramid of 70M, 10M and 5M samples; VLM captions; quality filters
- Compute: 4,160 H200 GPU-days, $199.6k at $2/hour
- Results/limits: authors report parity with leading models on human preference and VBench; 5 s at up to 768 px; artifacts, physics errors, high-compression adaptation issues
- Lesson: low resolution first; filter data hard; image-to-video adapts to higher resolution cheaply
- Compatibility: low as is (Flux initialization, HunyuanVideo VAE start, pretrained text encoders, LPIPS and DINOv2 in autoencoder training). Audit: audit/open-sora-2.0.md

### Wan: Open and Advanced Large-Scale Video Generative Models [INCOMPLETE: abstract, secondary summaries]
- Authors: Team Wan, Alibaba. Date: 2025-03-26. Link: https://arxiv.org/abs/2503.20314
- Architecture: DiT with own spatio-temporal VAE; 1.3B and 14B
- Objective: NR. Data: billions of images and videos. Compute: NR
- Results/limits: authors report leading benchmark and human results; limits NR
- Lesson: VAE design and data scale are central
- Compatibility: study only; text encoder is likely pretrained (*verify*)

### Scaling Rectified Flow Transformers for High-Resolution Image Synthesis [INCOMPLETE: Sections 1 to 4 and the first tables of Section 5]
- Authors: Patrick Esser et al. Date: 2024-03-05. Link: https://arxiv.org/abs/2403.03206
- Architecture: transformer with separate text and image weight streams
- Objective: rectified flow with re-weighted noise scales
- Pretrained components: latent autoencoder; CLIP-L, CLIP-G and T5-XXL text encoders
- Data: NR. Compute: NR
- Results/limits: logit-normal rectified flow ranked first; plain uniform rectified flow ranked below the ε/linear diffusion baseline; images only
- Lesson: timestep sampling matters (E3). Compatibility: method usable, pretrained parts excluded. Audit: audit/sd3.md

### Flow Straight and Fast (Rectified Flow) [S]
- Authors: Xingchao Liu, Chengyue Gong, Qiang Liu. Date: 2022-09-07. Link: https://arxiv.org/abs/2209.03003
- Architecture: framework, model-agnostic. Objective: least-squares fit of straight-path ODE
- Data/compute: NR. Results: fewer-step sampling on image tasks. Limits: NR
- Lesson and compatibility: baseline objective; fully usable

### Stretching Each Dollar (MicroDiT) [F]
- Authors: Vikash Sehwag, Xianghao Kong, Jingtao Li, Michael Spranger, Lingjuan Lyu
- Date: 2024-07-22. Link: https://arxiv.org/abs/2407.15811. Code: https://github.com/SonyResearch/micro_diffusion
- Architecture: 1.16B sparse DiT with deferred patch masking; only this transformer is trained from scratch
- **Pretrained components:** Stable Diffusion XL 4-channel VAE; DFN-5B CLIP text encoder
- **Generated training data:** 15M of the 37M images are synthetic (JourneyDB, DiffusionDB), produced by other generative models
- Objective: diffusion. Data: 22M real and 15M synthetic images
- Compute: $1,890, 2.6 days on 8×H100; excludes training the VAE, text encoder and image generators
- Results/limits: FID 12.7 on COCO; images only; synthetic data left FID and GenEval about unchanged and improved CLIP score and GPT-4o-judged preference
- Lesson: masking and progressive resolution cut cost
- Compatibility: not usable as published under D-004; synthetic data is the open question D-015. Audit: audit/microdit.md

### Language Model Beats Diffusion (MAGVIT-v2) [F]
- Authors: Lijun Yu et al. Date: 2023-10-09. Link: https://arxiv.org/abs/2310.05737
- Architecture: causal 3D CNN image/video tokenizer with lookup-free quantization; main results use a masked language model (non-autoregressive); an autoregressive variant is in the appendix
- Training: reconstruction, GAN, **perceptual**, commitment and entropy losses; 3D weights inflated from a 2D tokenizer trained on ImageNet in the same setup
- Data: ImageNet, Kinetics-600, UCF-101. Compute: NR
- Results/limits: authors report beating diffusion on these benchmarks; 12 to 24 decoding steps for the masked video model, 1,280 for the autoregressive variant; no text-to-video results
- Lesson: tokenizer quality can decide the outcome
- Compatibility: quantizer and causal design reusable; the perceptual loss must be replaced under D-004

### LTX-Video: Realtime Video Latent Diffusion [F]
- Authors: Yoav HaCohen et al. Date: 2024-12-30. Link: https://arxiv.org/abs/2501.00103
- Architecture: 1.9B transformer; causal video VAE (32×32×8, 128 channels) whose decoder does the last denoising step
- Objective: rectified flow; VAE uses squared error, wavelet, LPIPS and reconstruction-GAN losses
- Pretrained components: T5-XXL; LPIPS. Data: public plus licensed, details NR. Training compute: NR
- Results/limits: authors report faster-than-real-time generation and human-preference wins
- Compatibility: T5 and LPIPS excluded; wavelet loss usable. Audit: audit/ltx-video.md

### Do generative video models understand physical principles? (Physics-IQ) [S]
- Authors: Saman Motamed, Laura Culp, Kevin Swersky, Priyank Jaini, Robert Geirhos
- Date: 2025-01-14. Link: https://arxiv.org/abs/2501.09038
- Type: benchmark (396 videos, 66 scenarios); architecture, objective, compute not applicable
- Results/limits: visual realism did not imply physical understanding in tested models
- Lesson: measure physics separately. Compatibility: evaluation only; check data license

### VBench-2.0 [S]
- Authors: Dian Zheng, Ziqi Huang et al. Date: 2025-03. Link: https://arxiv.org/abs/2503.21755
- Type: benchmark: human fidelity, controllability, creativity, physics, commonsense
- Data/compute: NR. Limits: automatic judges can be wrong
- Lesson and compatibility: evaluation only

### Identity-Preserving T2V by Frequency Decomposition (ConsisID) [S]
- Authors: Shenghai Yuan, Jinfa Huang, Xianyi He, Yunyuan Ge, Yujun Shi, Liuhan Chen, Jiebo Luo, Li Yuan
- Date: 2024-11-26. Link: https://arxiv.org/abs/2411.17440
- Architecture: identity signals split by frequency, injected into a DiT
- Objective: diffusion (*verify*). Data: NR. Compute: NR
- Results/limits: authors report better identity preservation; human faces only
- Lesson: low and high frequency identity cues differ. Compatibility: built on pretrained video model; may also use pretrained face encoders (*verify*); idea only under D-004

### VideoJAM [S]
- Authors: Hila Chefer et al. Date: 2025-02. Link: https://arxiv.org/abs/2502.02492
- Architecture: two added linear layers; predicts appearance and motion jointly
- Objective: joint prediction. Data: NR. Compute: NR
- Results/limits: authors report better motion coherence on pretrained models; from-scratch effect untested
- Lesson: candidate for H6. Compatibility: under D-004, usable only with motion targets from ground truth or non-learned optical flow; the paper likely uses a pretrained flow model (*verify*)

### DiT: Scalable Diffusion Models with Transformers [INCOMPLETE: conference main text; appendix not read]
- Authors: William Peebles, Saining Xie. Date: 2022-12-19. Link: https://arxiv.org/abs/2212.09748
- Architecture: transformer on latent image patches, replacing the U-Net. Objective: diffusion
- Data: ImageNet, class-conditional. Compute: NR
- Results/limits: authors report FID 2.27 at 256×256; images only
- Lesson: baseline backbone. Compatibility: design usable; its pretrained Stable Diffusion VAE is excluded. Audit: audit/dit.md

### Flow Matching for Generative Modeling [F]
- Authors: Yaron Lipman, Ricky T. Q. Chen, Heli Ben-Hamu, Maximilian Nickel, Matt Le. Date: 2022-10-06. Link: https://arxiv.org/abs/2210.02747
- Architecture: model-agnostic; U-Net in the experiments. Objective: conditional flow matching
- Data: CIFAR-10, ImageNet 32 to 128. Compute: 2 to 32 GPUs, type NR
- Results/limits: authors report better likelihood and FID than diffusion baselines; images only
- Compatibility: fully usable. Audit: audit/flow-matching.md

### JiT: Back to Basics: Let Denoising Generative Models Denoise [F]
- Authors: Tianhong Li, Kaiming He. Date: 2025-11-17. Link: https://arxiv.org/abs/2511.13720
- Architecture: plain vision transformer on large raw-pixel patches, predicting clean data
- Pretrained components: none reported; no tokenizer, pretraining or extra loss
- Data: ImageNet at 256 and 512 (1024 also tested), class-conditional. Compute: parameters and forward FLOPs reported; training time NR
- Results/limits: authors report competitive **image** results; **image-based only** (the paper has no video experiments)
- Lesson: candidate for R1 (H8). Compatibility: core method fits D-004. Audit: audit/jit.md

### U-JiT: Pixel-space video generation with U-JiT [F]
- Authors: Théophane Vallaeys, Jakob Verbeek, Matthieu Cord. Date: 2026-11-04. Link: https://arxiv.org/abs/2611.04764
- Architecture: U-shaped transformer with patch size varying by depth, JiT blocks in the middle
- Objective: flow matching with clean-data prediction and velocity loss, plus LPIPS
- Data: Kinetics-600, 8 FPS, 128 and 256 px. Compute: parameters and FLOPs per forward pass reported; total training time NR
- **Pretrained components:** LPIPS training loss (U-JiT). Latent comparisons use pretrained Wan2.1, Wan2.2, LTX and Cosmos tokenizers
- Results/limits: see ARCHITECTURE.md; removing LPIPS worsens results; not reproduced; table of patch sizes partly unreadable in text extraction
- Lesson: progressive patch sizes are a candidate (H9). Compatibility: architecture usable; LPIPS must be removed under D-004

### JVT: Just Video Transformer [F]
- Authors: Jianjun Zhou, Hua Geng, Haoyu Guo. Date: 2026-11-16. Link: https://arxiv.org/abs/2611.18549
- Architecture: plain large-patch DiT-style transformer on raw video
- Objective: rectified flow with clean-data prediction, MSE only
- Data: UCF-101, FaceForensics, SkyTimelapse, Taichi-HD (16 frames, 256 px); RealEstate10K for camera control
- Compute: global batch 256 on 8 NVIDIA 80 GB GPUs, about 1 million updates; training time NR
- **Pretrained components:** none for class or unconditional training ("from scratch"); camera task uses Pi3X depth targets
- Results/limits: see ARCHITECTURE.md; FVD on 2,048 samples; baselines taken from other papers; no text-to-video
- Lesson: simplest pixel-space video baseline. Compatibility: core method fits D-004

### Cosmos Tokenizer [INCOMPLETE: project page read, paper not read]
- Authors: Fitsum Reda, Jinwei Gu, Xian Liu, Songwei Ge, Ting-Chun Wang, Haoxiang Wang, Ming-Yu Liu (NVIDIA). Date: 2025 (cited as arXiv 2501.03575)
- Link: https://research.nvidia.com/labs/cosmos-lab/cosmos-tokenizer/
- Architecture: causal encoder-decoder on a 3D Haar wavelet input; continuous (autoencoder) and discrete (FSQ) variants
- Objective: L1 and VGG-19 perceptual loss; then optical-flow and Gram losses; adversarial fine-tuning
- Data: images and long videos (amount NR). Compute: NR
- Results/limits: authors report better reconstruction than other tokenizers; reconstruction only
- Compatibility: released weights and published losses are excluded by D-004; design ideas only. Code and model licences not checked

## Queued [Q] (links not opened this session)
- VBench, Huang et al., 2023: https://arxiv.org/abs/2311.17982
- T5, Raffel et al., 2019: https://arxiv.org/abs/1910.10683
- GLIDE (joint text encoder), Nichol et al., 2021: https://arxiv.org/abs/2112.10741
- CogVideoX and HunyuanVideo technical reports (links to be added)

## Related reading [S]
- Scaling Down Text Encoders of Text-to-Image Diffusion Models: https://arxiv.org/abs/2503.19897 (argues very large encoders are partly redundant; uses distillation from T5-XXL, so not usable as is)
