# Decision Log

Status: **Accepted** (owner's stated rule), **Proposed** (needs owner approval), **Open**.

| ID | Decision | Status | Reason / note |
|---|---|---|---|
| D-001 | Train our own learned components from random initialization | Accepted | Core principle |
| D-002 | No pretrained video-generation weights | Accepted | Core principle |
| D-003 | No implementation before R0 approval | Accepted | Owner instruction |
| D-004 | External pretrained models: excluded from model weights, training losses and distillation; allowed for captioning and evaluation, with disclosure | Accepted (2026-12-26) | Owner approved Option B; policy below |
| D-005 | Released weights trained only on tier A and B data | Proposed | Keeps release rights clear; shrinks available data |
| D-006 | First domain is synthetic, then one narrow licensed domain | Proposed | Cheap, measurable, rights-clean |
| D-007 | Licenses for code (suggest Apache-2.0), weights and data | Open | Depends on D-005 |
| D-008 | Tokenizer type and compression | Open | E2 |
| D-009 | Attention design | Open | E4 |
| D-010 | Objective (leading candidate: rectified flow) | Open | E3 |
| D-011 | Text-encoder training route | Open | E5 |
| D-012 | Framework path (PyTorch GPU first; TPU later?) | Open | Depends on compute offers |
| D-013 | Check that the name OPENMOTION is free to use | Open | Not yet checked |
| D-014 | May pretrained models be used for data filtering, scoring or safety screening? | Open | Not covered by D-004, so not allowed for now |

## D-004: official policy
1. No pretrained weights in any OPENMOTION model component.
2. No pretrained models in OPENMOTION training losses or teacher-based distillation.
3. External pretrained models may be used for caption generation and evaluation.
4. All external pretrained tools are disclosed, documented and kept separate from our learned weights.
