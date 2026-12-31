# Evaluation Protocol

## Rules
- Fix prompts, seeds and test split before training; never train on the test split.
- No cherry-picking: publish samples from the first N prompts and seeds.
- Report GPU-hours, parameters, sampling steps and resolution with every score.
- Compare only at equal settings. Report failures and negative results.
- E10 and E11 follow [E10_E11_PROTOCOL.md](E10_E11_PROTOCOL.md), which takes precedence for them.
- Results on synthetic benchmarks are not evidence of real-world video-generation capability. No real-world capability claim may rest on them alone (D-006).
- Any evaluation on real video, including Physics-IQ, needs separate owner approval first (D-006).

## Measures
| Area | Measure | Caveat |
|---|---|---|
| Reconstruction | PSNR, SSIM, LPIPS | LPIPS uses a pretrained network: evaluation only |
| Distribution | FVD | Unreliable with few samples; state sample count |
| Temporal | Flicker and warping error; VBench dimensions | A static video can score as consistent: always report motion amount too |
| Motion and physics | Trajectory and collision error on synthetic data; VBench-2.0, Physics-IQ later | Physics-IQ tests continuation from real footage |
| Identity | Subject-feature similarity across frames | Face models only on consented data |
| Prompt following | Attribute accuracy on held-out combinations; shuffled-prompt control | |
| Human | Blinded pairwise comparison, at least 3 raters | Report rater count |

## External pretrained evaluators (D-004)
Allowed for evaluation only. Each report names every evaluator and its version. Their outputs are never used as training losses, rewards or distillation targets.

## Baselines
Repeat the last given frame (or the first frame when none is given), constant-velocity extrapolation where positions are known, nearest training clip (also detects memorization), previous best internal model.

## Gates
A change is adopted if it improves the target measure across seeds without a clear loss in motion amount or prompt following.

## Safety and rights
Check samples for near-copies of training data before publishing.
