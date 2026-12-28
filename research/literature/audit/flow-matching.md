# Audit: Flow Matching for Generative Modeling

Source: https://arxiv.org/pdf/2210.02747 (version 2). Lipman, Chen, Ben-Hamu, Nickel, Le.

**Reading status: FULL TEXT READ** (main text and appendices; figures as extracted text only; proofs read, not independently checked).

Tags: **[P]** checked in the paper's text. **[A]** authors' claim, not reproduced. **[E]** our estimate or inference.

## Architecture
- [P] The method is model-agnostic. Image experiments use a U-Net, not a transformer.

## Pretrained components
- [P] None in training. FID and Inception scores use standard evaluation code.

## Objective and losses
- [P] Conditional flow matching: squared error between the network's vector field and a per-sample target field along a chosen Gaussian path. It has the same gradients as matching the intractable marginal field.
- [P] The optimal-transport path gives the straight-line target x1 − (1 − σmin)x0 with uniform time sampling.

## Data and licensing
- [P] CIFAR-10; ImageNet at 32, 64 and 128 px; a 64 to 256 px upsampling test. Licences not discussed.

## Compute and hardware
- [P] 2 to 32 GPUs depending on resolution; 157k to 500k iterations; batch 256 to 2,048. GPU model and training time are not stated.

## Evidence
- **Images only.**
- [A] With the optimal-transport path: FID 6.35 (CIFAR-10), 5.02 (ImageNet 32), 14.45 (ImageNet 64), 20.9 (ImageNet 128); fewer function evaluations than the diffusion baselines.

## Under D-004
**Can adopt:** the whole method; it needs no external model.

[E] Evidence that it beats diffusion for small from-scratch video is not in this paper. E3 still needs to test it.
