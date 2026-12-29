# Research Hypotheses

All are untested; none is a result. Comparisons use equal GPU-hours, or equal training FLOPs where stated, and at least 3 seeds where affordable. H8 to H10 are screened with three seeds, on synthetic data only.

| ID | Hypothesis | Rejected if | Test |
|---|---|---|---|
| H1 | A small causal 3D VAE trained from scratch reconstructs a narrow domain well enough for generation at 64–128 px | It does not beat frame-wise compression at the same latent size | E2 |
| H2 | Rectified flow with logit-normal timestep sampling gives equal or better quality than v-prediction diffusion with fewer sampling steps | No advantage at matched steps and GPU-hours | E3 |
| H3 | At small scale, factorized attention gives more quality per GPU-hour than full 3D attention | Full attention matches or wins | E4 |
| H4 | A frozen text encoder pretrained on licensed text follows unseen prompts better than joint training | No gain on held-out attribute combinations, counting its pretraining cost | E5 |
| H5 | Pretraining our generator on our own images, then video, beats video-only training | No gain at equal total GPU-hours | E9 |
| H6 | An auxiliary motion target (from ground truth or non-learned optical flow) reduces motion errors | Known-trajectory error does not drop | E8 |
| H7 | Synthetic scenes with known physics and identities reveal failures that visual-quality scores miss | Scores rank models the same way | E8 |
| H8 | For 64 px synthetic video, a plain pixel transformer (B) is not worse than a latent model (A) at equal parameters and training FLOPs | Protocol screening Fail for H8 (trajectory error) | E10 |
| H9 | Without any pretrained loss, a hierarchical pixel model (C) preserves more fine detail than a plain one (B) at equal training FLOPs | Protocol screening Fail for H9 (high-frequency error) | E11 |
| H10 | C's advantage over B persists at matched parameters and peak memory, not only at matched FLOPs | Protocol screening Fail for H10 | E11 |
