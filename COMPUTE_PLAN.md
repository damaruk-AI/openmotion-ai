# Compute Plan

Figures checked December 2026. Quotas and prices change; verify before relying on them.

## Published reference points
| Work | Reported compute | What it does not include |
|---|---|---|
| Open-Sora 2.0 (11B video) | 4,160 H200 GPU-days (99,840 GPU-hours), $199.6k at $2/GPU-hour, one full run | Flux initialization, initial HunyuanVideo VAE, T5-XXL/CLIP, failed runs |
| xGen-VideoSyn-1 | 40 H100-days (VAE) + 642 H100-days (DiT), about 16,400 GPU-hours | Data captioning, development runs |
| MicroDiT (images only, 1.16B) | $1,890; 8×H100 for 2.6 days (about 500 GPU-hours) | Video; development runs |

Scale check: at 60 T4-hours a week, 99,840 GPU-hours would take about 32 years even if a T4 were as fast as an H200, which it is far from.

**Conclusion:** free tiers support R1 and parts of R2 at most. A broad foundation model needs institutional or sponsored compute.

## Sources to pursue, in order
1. **Kaggle:** about 30 session-hours a week on 2×T4 (16 GB each), 12-hour sessions; quota floats.
2. **Home institution:** find a faculty supervisor; ask about department or HPC GPUs.
3. **IndiaAI Compute Portal** (https://compute.indiaai.gov.in): students and researchers can apply; secondary sources report about ₹65/GPU-hour, subsidy up to 40%, and faculty verification for smaller unsubsidised requests. Confirm on the portal. At ₹65, 1,000 GPU-hours is ₹65,000 before subsidy.
4. **Google TPU Research Cloud:** free TPU quota for accepted researchers who share results; VMs and storage are billed. Needs a TPU-compatible code path.
5. **Cloud research/student credits and sponsors:** apply once E6 gives measured numbers.
6. **Community GPUs:** best for data processing, evaluation and independent small runs. Synchronous training over home internet is a research problem, not an assumption.

## Rules
- Every experiment has a GPU-hour cap before it starts.
- Debug on CPU or tiny inputs first.
- Cache latents and text embeddings.
- A grant request states: question, measured throughput, hours needed, data rights, release plan.
