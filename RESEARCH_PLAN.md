# Research Plan

Method for each topic: read → state alternatives → write a hypothesis → cheapest test → record decision.

| # | Topic | Question | Alternatives | Cheapest test |
|---|---|---|---|---|
| 1 | Tokenization | Which compression ratio and latent type can we train ourselves? | causal 3D VAE, discrete tokenizer, high-compression AE, image VAE + temporal layers | E2 |
| 2 | Text encoder | How to train one from scratch? | text-only pretraining then freeze, joint training, contrastive video/image-text | E5 |
| 3 | Backbone | How to mix space and time? | full 3D attention, factorized attention, space-time U-Net, autoregressive | E4 |
| 4 | Latent diffusion | Is latent space worth the autoencoder cost at our scale? | latent vs raw pixels, plain or hierarchical (published video results, not reproduced) | E10, E11 |
| 5 | Rectified flow | Better quality per GPU-hour than diffusion? | DDPM / v-prediction, rectified flow / flow matching | E3 |
| 6 | Temporal consistency | What causes flicker and drift for us? | full-clip generation, keyframes + interpolation, temporal losses | E4 |
| 7 | Motion | Does an explicit motion signal help? | none, motion-score conditioning, joint appearance-motion target. Motion scores and motion targets alike must come from synthetic ground truth or non-learned methods; pretrained optical-flow models are prohibited for both (D-004) | E8 |
| 8 | Identity | How to keep a subject stable? | first-frame conditioning, reference tokens from our own encoder, frequency-split features | after R2 |
| 9 | Physics | What can be measured at small scale? | synthetic scenes with known dynamics, Physics-IQ later | E1, E8 |
| 10 | Efficiency | How far can free and low-cost compute go? | mixed precision, latent caching, patch masking, DDP/FSDP | E6, E7 |

All alternatives must satisfy D-004: no pretrained weights in the model, losses or distillation.

## Order
1. Rights and data (blocks everything).
2. Throughput and resume (sets the budget).
3. Tokenizer.
4. Objective and backbone.
5. Text encoder.
6. Motion, identity, physics.

## Distributed training notes
PyTorch documents DDP, FSDP2 and Tensor Parallel. DDP is the starting point for one multi-GPU machine; FSDP2 matters when the model no longer fits per GPU. Source: https://docs.pytorch.org/tutorials/distributed.html
