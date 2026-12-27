# Research Hypotheses

All are untested; none is a result. Comparisons use equal GPU-hours and at least 3 seeds where affordable.

| ID | Hypothesis | Rejected if | Test |
|---|---|---|---|
| H1 | A small causal 3D VAE trained from scratch reconstructs a narrow domain well enough for generation at 64–128 px | It does not beat frame-wise compression at the same latent size | E2 |
| H2 | Rectified flow gives equal or better quality than v-prediction diffusion with fewer sampling steps | No advantage at matched steps and GPU-hours | E3 |
| H3 | At small scale, factorized attention gives more quality per GPU-hour than full 3D attention | Full attention matches or wins | E4 |
| H4 | A frozen text encoder pretrained on licensed text follows unseen prompts better than joint training | No gain on held-out attribute combinations, counting its pretraining cost | E5 |
| H5 | Pretraining our generator on our own images, then video, beats video-only training | No gain at equal total GPU-hours | E9 |
| H6 | An auxiliary motion target (from ground truth or non-learned optical flow) reduces motion errors | Known-trajectory error does not drop | E8 |
| H7 | Synthetic scenes with known physics and identities reveal failures that visual-quality scores miss | Scores rank models the same way | E8 |
| H8 | For 64 px video, a raw-pixel transformer predicting clean data matches or beats a latent model at equal GPU-hours | The latent model scores better, counting tokenizer training | E10 |
