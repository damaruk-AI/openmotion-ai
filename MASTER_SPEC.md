# Master Specification (v0.1, draft for R0 approval)

## 1. Scope
In scope: text-to-video first; later image/reference-to-video, control and audio.
Out of scope for now: audio, long-form video, real-person likeness generation, serving or product work.

## 2. Ownership boundary (proposed, see D-004)
| Use of an external pretrained network | Rule |
|---|---|
| As weights inside our model (tokenizer, text encoder, generator, decoder) | Not allowed |
| As a training-time loss or distillation target (e.g. LPIPS, DINOv2) | Not allowed by default |
| As a data-processing tool (captioning, filtering, scoring) | Allowed, disclosed per dataset |
| For evaluation only | Allowed, disclosed per report |

Initializing from an image model is also excluded under principle 1.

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
