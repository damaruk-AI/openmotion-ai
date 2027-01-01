# D-006 Decision Brief: synthetic-domain-first?

**Status: D-006 is ACCEPTED (31 December 2026): the owner approved Option B.** The official policy is in [DECISION_LOG.md](../../DECISION_LOG.md); this brief is the supporting analysis. Nothing was generated, downloaded or run.

Tags: **[S]** source read as search excerpts or a web page only, not in full. **[E]** our estimate. **[H]** judgment or hypothesis.

## Decision
**Approved with restrictions** (option B). Synthetic data is the only domain that gives exact ground truth at a cost we can afford, but it is a test bed, not a route to realism that anyone has shown for a from-scratch model [H].

## 1. The three initial domains
| | Procedural 2D synthetic | Physics-based 3D simulation | Licensed real-world video |
|---|---|---|---|
| Example | Our E1 generator | Kubric-style (PyBullet + Blender) | Consented own recordings, CC0 or CC BY clips |
| Ground truth | Exact positions and identities | Positions, masks, depth, flow | None |
| Appearance realism | Very low | Moderate | Real |
| Diversity | Only what we program | Limited by assets | High if the corpus is large |
| Generation or collection cost | Low (CPU) | High (rendering) | Licensing review and curation |
| Rights risk | Lowest | Depends on every asset | Highest, including privacy |
| Measurement | Non-learned, precise | Precise | Mostly pretrained evaluators |

## 2. What synthetic data can realistically teach
| Capability | Expectation | Limit |
|---|---|---|
| Motion | Good within the training distribution | Extrapolation to new speeds or sizes is weak |
| Object persistence | Testable exactly; harder with occlusion | E1 has no occlusion |
| Temporal consistency | Flicker and identity drift measurable | Static background makes it easy |
| Interactions | Collisions between simple bodies | Few object and event types |
| Physical behaviour | Predicts trained regimes | **Not** general physical laws |
| Scene understanding | Shape, colour, position of few objects | No semantics of real scenes |

Evidence:
- Kang et al. trained video diffusion models on simple 2D physics: near-perfect results in distribution, failures out of distribution that scaling did not fix, and behaviour that copies the nearest training cases [S1].
- PISA found that a few thousand simulated clips improve object-dropping physics in a **pretrained** model, while randomly initialized models did not reach comparable results in that setup [S2].
- Mixing rendered video with real data improved physical fidelity, with rendering artifacts to manage, again on an existing model [S3].

**Gap:** the search found no demonstration that synthetic pretraining improves real-video generation for a model trained from scratch. Absence from one search is not proof that none exists.

## 3. What it cannot adequately teach
Real textures, materials and lighting; visual diversity; people, faces and animals; natural camera motion, blur and noise; hand-drawn and anime styles; open-ended language; cluttered scenes. A tokenizer trained on flat shapes should be assumed unfit for real video until measured [H].

## 4. Proposed initial domain
| Step | Content | When |
|---|---|---|
| S0 | The frozen E1 generator: 64×64, 16 frames, 2 to 4 coloured shapes, collisions, static noise background | R1 |
| S1 | Adds occlusion, textured objects, moving camera, captions written from generator state | After R1, a new protocol |
| S2 | Simple 3D rendering with allow-listed assets | Only if S1 gates pass and compute is secured |

S0 does not change the E10/E11 protocol. Captions from generator state need no pretrained captioner.

## 5. When to move to licensed real video (gates provisional until evidence supports them)
Consider a **first narrow real domain** when all hold, and then only with separate owner approval:
1. R1 acceptance criteria are met.
2. At least one model meets the protocol targets on the in-distribution synthetic test: trajectory error ≤ 2 px and persistence ≥ 0.95.
3. On the held-out appearance split, its trajectory error is at most 1.5 times its in-distribution value [H]. The motion hold-outs are reported, not gated, because extrapolation is expected to fail [S1].
4. A licensed real set exists with a complete manifest (tier A or B), with D-005, D-014 and D-015 resolved.
5. A measured cost plan for 128 px shows it fits secured compute.

**Owner-review checkpoint:** 200 T4-hours is a cumulative, project-level checkpoint. Work pauses before crossing it and the owner is asked for approval. It authorizes no spending and no real data. If gate 2 or 3 is unmet at that review, the owner chooses between a small real-video study, redesign and continuing. Experiment caps in the register add up to 265 T4-hours, so the checkpoint can be reached before all of them are used.

After the move, success is measured again on real held-out clips against the repeat-frame baseline. Synthetic scores do not carry over.

## 6. Data, storage and compute
| Item | Estimate |
|---|---|
| E1 training set, 200,000 clips of 64×64×16 | 39 GB if stored raw; 0 if generated on the fly |
| E1 validation, test and held-out (5,632 clips) | 1.1 GB raw |
| Generation speed | **Unmeasured.** Assumed 10 to 50 ms per clip [H] |
| On-the-fly cost per run of about 5.6M clip-samples | 16 to 78 CPU-hours; 4 to 19 hours on 4 cores [E] |
| Rendering the set once instead | 0.6 to 2.8 CPU-hours [E] |
| 3D rendering, 100,000 clips at an assumed 16 to 160 s each | 440 to 4,400 machine-hours [H] |
| Real video, 100,000 clips of 128×128×16 | 79 GB decoded; compressed size depends on source |
| R1 training (E10, E11, pilots) | 45 to 175 T4-hours [E] |
| One 128 px run with the same number of steps | about 4×10¹⁷ FLOPs, 6 to 22 T4-hours [E] |

**Required:** generating on the fly could be slower than the GPU. E1 must measure generation throughput before any model-training pilot; a small speed test may be run only after R0 approval. If it is the bottleneck, render once and cache. That keeps the protocol's fixed clips but changes the compute plan's assumption of on-the-fly data.

## 7. Licensing and provenance
Not legal advice.
- **Our generator:** record code commit, version and seed for every split. Choose the licences under D-007.
- **Engines:** Blender states that work made with it is the creator's own [S4]. Kubric's code licence is to be verified.
- **Assets need their own check:** ShapeNet permits only non-commercial research and education [S5], so it should be excluded. Google Scanned Objects is reported as CC BY 4.0 and Poly Haven as CC0, per a third-party tool's notes [S6]; verify at the source.
- **Asset origin:** asset libraries may contain AI-generated items. While D-015 is open, exclude anything whose origin cannot be established.
- **Free stock sites are not free for training:** Pexels' help pages say its terms bar machine-learning collection without permission [S7]; Pixabay says its content may not be used to train models [S8].
- **Real video:** per-item licence and attribution, consent for identifiable people, removal route, and the manifest in DATA_POLICY.md. Without D-014, screening is manual.

## 8. D-015 stays separate
"Synthetic" here means procedural or rendered data made **without** pretrained generative models. Approving D-006 does not permit pretrained-AI-generated video, images, textures or assets. D-015 remains Open and its hold applies.

## 9. Benefits, risks and alternatives
| Benefits | Risks |
|---|---|
| Exact measurement and reproducibility | Success may not transfer to real video |
| Fits free compute | Design choices may suit flat shapes only |
| Cleanest rights position | Time spent on a toy domain |
| Controlled hold-out tests | Tokenizer comparison (D-008) may reverse on real textures |

Alternatives: a mixed start (synthetic plus a small real set from the beginning), which tests transfer early but needs rights work and splits compute; or real video first.

## 10. The three options considered (B was approved)
**A. Approve synthetic-domain-first.** Synthetic only until the section 5 gates. Simplest. Weakness: nothing limits drift or tests realism early.

**B. Approve with restrictions (APPROVED).**
1. S0 is the initial R1 training domain.
2. Non-commercial-only assets permanently excluded from training datasets, independently of D-015; no AI-generated media while D-015 is open.
3. No real-world capability claims based solely on synthetic results.
4. Use the provisional section 5 gates and escape clause.
5. A small real-video check for **evaluation only** is proposed for after R1: a few hundred of our own consented clips, to measure tokenizer reconstruction, with no training on them. **It is not approved**; it needs separate owner approval before recording or running.

**C. Reject; start with licensed real video.** A narrow domain, such as consented recordings of objects moving on a table. Gains realism evidence; loses exact ground truth, needs a larger tokenizer and more compute, and waits on D-005 and D-014. E1, E10 and E11 would have to be redesigned.

**What would change the recommendation:** evidence that from-scratch synthetic pretraining does not help later real training at all, or an institution providing enough compute and a rights-clean video corpus.

## Sources
- S1: https://arxiv.org/abs/2411.02385
- S2: https://arxiv.org/pdf/2503.09595
- S3: https://arxiv.org/abs/2503.20822
- S4: https://www.blender.org/support/faq/
- S5: https://www.shapenet.org/terms
- S6: https://docs.rs/crate/assetforge/latest/source/AGENT_GUIDE.md (third party)
- S7: https://help.pexels.com/hc/pt-br/articles/900005880463
- S8: https://pixabay.com/ko/blog/posts/intellectual-property-explained-441/
- Kubric: https://research.google/pubs/kubric-a-scalable-dataset-generator/
