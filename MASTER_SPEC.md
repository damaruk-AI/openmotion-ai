# Master Specification (v0.1, draft for R0 approval)

## 1. Scope
In scope: text-to-video first; later image/reference-to-video, control and audio.
Out of scope for now: audio, long-form video, real-person likeness generation, serving or product work.

## 2. Ownership boundary (D-004, accepted)
| Use of an external pretrained model | Rule |
|---|---|
| Weights in any OPENMOTION model component, including initialization | Not allowed |
| Inside a training loss (e.g. LPIPS or other pretrained features) | Not allowed |
| Teacher for distillation (e.g. DINOv2 alignment) | Not allowed |
| Caption generation | Allowed, disclosed |
| Evaluation | Allowed, disclosed |
| Any other use (e.g. filtering, scoring, safety screening) | Not allowed unless approved (D-014) |

Separation: only caption text passes from a captioner into training, never its features or embeddings. Evaluator outputs are never used as gradients, rewards or training targets. External weights are never stored in or released with our checkpoints.

## 3. Components (names provisional)
| Component | Role | Input → output | First stage |
|---|---|---|---|
| OM-Vision | Video tokenizer (encoder) | frames → latents | R1 |
| OM-Language | Text encoder | text → embeddings | R2 |
| OM-Flow | Spatiotemporal generative core | noise + condition → latents | R1 |
| OM-Time | Motion, temporal and identity consistency (losses, conditioning or modules; form undecided) | part of OM-Flow | R2 |
| OM-Control | Reference and control conditioning | image/signal → condition | R3 |
| OM-Render | Video decoding and rendering (tokenizer decoder) | latents → frames | R1 |
| OM-Audio | Audio generation and sync | video/text → audio | R5 |

OM-Vision and OM-Render are trained together as one autoencoder.

## 4. Staged targets (targets, not predictions)
| Stage | Resolution / length | Conditioning | Data domain |
|---|---|---|---|
| R1 | 64 px, 16 frames | none or class label | synthetic shapes |
| R2 | 128 px, about 2 s | short text | one narrow licensed domain |
| R3 | 256 px, 2–5 s | text, first frame | several domains |
| R4 | higher, set after R3 | text, reference | broad |

## 5. Requirements
- Every run records: code commit, config, seed, data manifest version, hardware, GPU-hours.
- Training must checkpoint and resume (free sessions end after hours).
- Every training item has a license record (DATA_POLICY.md).
- Results are reported under EVALUATION_PROTOCOL.md, including failures.
- Operable from a phone: cloud notebooks or cloud coding sessions, no local GPU assumed.
