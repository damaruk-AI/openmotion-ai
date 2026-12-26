# Literature Review

## Reading depth (be honest about this)
- **[F]** substantial parts of the full text read
- **[A]** abstract page only
- **[S]** search excerpts only
- **[Q]** queued, not read

"NR" = not reviewed yet; it does not mean the paper omits it. Notes marked *verify* come from background knowledge and need checking against the paper. Retrieved December 2026.

## Priority ten
1. Open-Sora 2.0  2. MicroDiT  3. Rectified flow transformers (SD3)  4. DiT [Q]  5. Latte
6. Wan  7. LTX-Video  8. MAGVIT-v2  9. xGen-VideoSyn-1  10. Flow Matching [Q]

## Records

### Latte: Latent Diffusion Transformer for Video Generation [A]
- Authors: Xin Ma, Yaohui Wang, Xinyuan Chen, Gengyun Jia, Ziwei Liu, Yuan-Fang Li, Cunjian Chen, Yu Qiao
- Date: 2024-01-05 (v3 2025-05-01). Link: https://arxiv.org/abs/2401.03048
- Architecture: latent diffusion transformer; four space/time decomposition variants
- Objective: diffusion
- Data: FaceForensics, SkyTimelapse, UCF101, Taichi-HD; also a text-to-video extension
- Compute: NR
- Results/limits: authors report state of the art on the four datasets and competitive text-to-video; limits NR
- Lesson: compare attention factorizations directly (E4)
- Compatibility: design usable; released setup likely uses a pretrained image VAE (*verify*)

### Lumiere: A Space-Time Diffusion Model for Video Generation [A]
- Authors: Omer Bar-Tal, Hila Chefer, Omer Tov, Charles Herrmann, Roni Paiss, Shiran Zada, Ariel Ephrat, Junhwa Hur, Guanghui Liu, Amit Raj, Yuanzhen Li, Michael Rubinstein, Tomer Michaeli, Oliver Wang, Deqing Sun, Tali Dekel, Inbar Mosseri
- Date: 2024-01-23. Link: https://arxiv.org/abs/2401.12945
- Architecture: space-time U-Net generating the full clip in one pass
- Objective: diffusion. Data: NR. Compute: NR
- Results/limits: authors report state-of-the-art text-to-video; low-resolution base output; limits NR
- Lesson: keyframes-then-interpolate can hurt global consistency; downsample in time too
- Compatibility: relies on a pretrained text-to-image model; idea only

### xGen-VideoSyn-1 [A]
- Authors: Can Qin, Congying Xia, Krithika Ramakrishnan, Michael Ryoo, Lifu Tu, Yihao Feng, Manli Shu, Honglu Zhou, Anas Awadalla, Jun Wang, Senthil Purushwalkam, Le Xue, Yingbo Zhou, Huan Wang, Silvio Savarese, Juan Carlos Niebles, Zeyuan Chen, Ran Xu, Caiming Xiong
- Date: 2024-08-22. Link: https://arxiv.org/abs/2408.12590
- Architecture: video VAE + DiT with spatial and temporal attention
- Objective: latent diffusion
- Data: over 13M video-text pairs with clipping, filtering and dense captioning
- Compute: about 40 H100-days (VAE), 642 (DiT)
- Results/limits: over 14 s of 720p; competitive per authors; limits NR
- Lesson: data pipeline and VAE are major costs
- Compatibility: own VAE; text encoder likely pretrained (*verify*)

### Open-Sora 2.0: Training a Commercial-Level Video Generation Model in $200k [F]
- Authors: Open-Sora Team (Xiangyu Peng et al.)
- Date: 2025-03-12 (v3 2026-03-02). Link: https://arxiv.org/abs/2503.09642. Code: https://github.com/hpcaitech/Open-Sora (Apache-2.0)
- Architecture: 11B hybrid dual/single-stream DiT, 3D RoPE, Video DC-AE (4×32×32) variant; T5-XXL and CLIP-L
- Objective: flow matching
- Data: staged pyramid of 70M, 10M and 5M samples; VLM captions; quality filters
- Compute: 4,160 H200 GPU-days, $199.6k at $2/hour
- Results/limits: authors report parity with leading models on human preference and VBench; 5 s at up to 768 px; artifacts, physics errors, high-compression adaptation issues
- Lesson: low resolution first; filter data hard; image-to-video adapts to higher resolution cheaply
- Compatibility: low as is (Flux initialization, HunyuanVideo VAE start, pretrained text encoders, DINOv2 distillation)

### Wan: Open and Advanced Large-Scale Video Generative Models [S]
- Authors: Team Wan, Alibaba. Date: 2025-03-26. Link: https://arxiv.org/abs/2503.20314
- Architecture: DiT with own spatio-temporal VAE; 1.3B and 14B
- Objective: NR. Data: billions of images and videos. Compute: NR
- Results/limits: authors report leading benchmark and human results; limits NR
- Lesson: VAE design and data scale are central
- Compatibility: study only; text encoder is likely pretrained (*verify*)

### Scaling Rectified Flow Transformers for High-Resolution Image Synthesis [S]
- Authors: Patrick Esser et al. Date: 2024-03-05. Link: https://arxiv.org/abs/2403.03206
- Architecture: transformer with separate text and image weight streams
- Objective: rectified flow with re-weighted noise scales
- Data: NR. Compute: NR
- Results/limits: authors report better results than diffusion formulations for text-to-image; images, not video
- Lesson: timestep sampling matters (E3). Compatibility: method usable

### Flow Straight and Fast (Rectified Flow) [S]
- Authors: Xingchao Liu, Chengyue Gong, Qiang Liu. Date: 2022-09-07. Link: https://arxiv.org/abs/2209.03003
- Architecture: framework, model-agnostic. Objective: least-squares fit of straight-path ODE
- Data/compute: NR. Results: fewer-step sampling on image tasks. Limits: NR
- Lesson and compatibility: baseline objective; fully usable

### Stretching Each Dollar (MicroDiT) [S]
- Authors: Vikash Sehwag, Xianghao Kong, Jingtao Li, Michael Spranger, Lingjuan Lyu
- Date: 2024-07-22. Link: https://arxiv.org/abs/2407.15811. Code: https://github.com/SonyResearch/micro_diffusion
- Architecture: 1.16B sparse DiT with deferred patch masking
- Objective: diffusion. Data: 37M real and synthetic images
- Compute: $1,890, 2.6 days on 8×H100
- Results/limits: FID 12.7 on COCO; images only
- Lesson: masking and progressive resolution cut cost
- Compatibility: transformer trained from scratch; frozen VAE/text encoder likely pretrained (*verify*)

### Language Model Beats Diffusion (MAGVIT-v2) [S]
- Authors: Lijun Yu et al. Date: 2023-10-09. Link: https://arxiv.org/abs/2310.05737
- Architecture: discrete image/video tokenizer with lookup-free quantization
- Objective: masked language modelling over tokens. Data: ImageNet and Kinetics benchmarks. Compute: NR
- Results/limits: authors report beating diffusion on those benchmarks; limits NR
- Lesson: tokenizer quality can decide the outcome. Compatibility: method usable

### LTX-Video: Realtime Video Latent Diffusion [S]
- Authors: Yoav HaCohen et al. Date: 2024-12-30. Link: https://arxiv.org/abs/2501.00103
- Architecture: high-compression video VAE with DiT; decoder does the final denoising step
- Objective: latent diffusion. Data: NR. Compute: NR
- Results/limits: authors report faster-than-real-time generation; limits NR
- Lesson: design tokenizer and generator together. Compatibility: study only until text encoder verified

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

## Queued [Q] (links not opened this session)
- DiT, Peebles & Xie, 2022: https://arxiv.org/abs/2212.09748
- Flow Matching, Lipman et al., 2022: https://arxiv.org/abs/2210.02747
- VBench, Huang et al., 2023: https://arxiv.org/abs/2311.17982
- T5, Raffel et al., 2019: https://arxiv.org/abs/1910.10683
- GLIDE (joint text encoder), Nichol et al., 2021: https://arxiv.org/abs/2112.10741
- CogVideoX and HunyuanVideo technical reports (links to be added)

## Related reading [S]
- Scaling Down Text Encoders of Text-to-Image Diffusion Models: https://arxiv.org/abs/2503.19897 (argues very large encoders are partly redundant; uses distillation from T5-XXL, so not usable as is)
