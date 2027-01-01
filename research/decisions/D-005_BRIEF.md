# D-005 Decision Brief: openly usable training data and weight release

**Status: D-005 is PROPOSED.** This brief recommends; only the owner decides. 1 January 2027. No data was collected.

**Not legal advice.** Have qualified counsel review before any real data is used or any weights are released. **[S]** means read as search excerpts only; **[H]** means our judgment.

## Recommendation
**Option P2:** train released weights only on our own data, CC0 or public domain, CC BY, and data covered by a written grant for training and open-weight release.

## Legal background (all [S])
- CC licences apply only where copyright permission is needed. Creative Commons' guidance for those who want to comply conservatively: attribution may be a link to the dataset source; NonCommercial must hold at every stage including sharing the model; NoDerivatives works should not be used; ShareAlike would require sharing the model under the same licence [S1].
- CC BY 4.0 is irrevocable, and it does not license publicity or privacy rights [S2].
- India: on 24 July 2026 the Delhi High Court refused an interim injunction in ANI v OpenAI, holding at first view that storing news text to train a language model was fair dealing. The finding is provisional and under appeal; it is not about video [S3].
- A DPIIT working paper (December 2025) proposes a mandatory blanket licence with royalties for AI training. It is a proposal, not law [S4].

So no policy here should depend on a copyright exception [H].

## Policy options
| | P1 Narrow | **P2 Verified permissive** | P3 Add ShareAlike | P4 Rely on exceptions |
|---|---|---|---|---|
| Training data | Own, CC0/public domain, bespoke consent | P1 + CC BY | P2 + CC BY-SA | Anything lawfully accessed |
| Data available | Smallest | Moderate | Larger | Largest |
| Release freedom | Highest | High, with attribution | Weights may have to carry SA | Unclear |
| Legal risk [H] | Lowest | Low | Medium | High |
| Fits open distribution | Yes | Yes | Constrains D-007 | Doubtful |

A separate research-only track trained on non-commercial data is not an option: D-006 now excludes such material from all training datasets.

## 1. Which data may train public weights (under P2)
| Category | Eligible? | Conditions |
|---|---|---|
| A: our procedural or synthetic data | Yes | No ineligible assets; no pretrained generator while D-015 is open |
| CC0 / public domain | Yes | Status verified per item |
| CC BY | Yes | Per-item attribution and licence kept |
| Consented or commissioned | Yes | Written grant, below |
| Negotiated dataset licence | Yes | Names training and open-weight release, including commercial use |
| Research-only / non-commercial | **No** | Permanent (D-006) |
| NoDerivatives | No | |
| ShareAlike | No for now | Revisit with counsel |
| Unclear, missing, incompatible, or terms forbid training | No | Includes Pexels and Pixabay as checked for D-006 |

**A written consent or commission grant must cover:** training; releasing weights openly for any use including commercial; duration and what withdrawal means; likeness, voice and privacy; ownership warranty and third-party content (music, logos, artworks, bystanders); whether the raw data may be redistributed; adults only; contact for removal. A template needs legal review.

**Judgment to accept or reject:** CC0 and CC BY do not name AI training. P2 treats their broad grant to copy and adapt as enough [H]. A strict reading of "explicitly permits" gives P1.

## 2. Evidence to keep, per item
Source URL; creator; licence identifier and version; licence URL; **archived copy and hash of the licence text and the page showing it**; retrieval date; reviewer and date; attribution text; agreement ID for consent; people present; whether any part is AI-generated or unknown; file hash; tier; removal status. Per checkpoint: data manifest hash and parent checkpoint. Keep while any model trained on the item is distributed. Agreements stay private.

## 3. Mixed datasets
- Every item must be eligible on its own. One ineligible item makes the checkpoint unreleasable; a small share does not dilute it.
- A dataset is a versioned, hashed manifest. Attribution is generated from it.
- A checkpoint inherits the lineage of the one it started from.
- A dataset's top-level licence does not clear the items inside it.

## 4. Changed licences and lost provenance
1. A later change of licence does not withdraw a CC BY grant already given [S2]. The archived evidence shows what was granted.
2. If the licensor turns out not to hold the rights, there was no valid grant. If provenance cannot be verified, treat the item as tier X.
3. On a doubt: quarantine the item and stop using it in new training.
4. List affected checkpoints from the manifests. The owner decides: keep with a notice, retrain without the item, or withdraw the release.
5. Withdrawn consent: stop new use at once and follow the agreement. Removing an item's influence from trained weights is not reliably possible [H], so the agreement must say what happens to released models.

## 5. Interaction with other decisions
| Decision | Effect |
|---|---|
| D-004 | Unchanged. A captioning tool's terms must allow training on its outputs |
| D-006 | R1 uses tier A only, so D-005 does not change the R1 experiments. Real data needs separate approval |
| D-007 | D-005 sets what is eligible; D-007 picks licences. Without SA or NC inputs, a permissive weight licence stays possible |
| D-014 | No pretrained rights or safety screening until approved; manual review limits real-data size |
| D-015 | Separate. AI-generated media excluded while open, even if its licence is permissive |

## 6. Release and downstream conditions
**Before any release:** data card (sources, tiers, licences, attributions, filters, tools); model card (intended use, limits, no claims beyond evidence); manifest audit with no tier C or X; memorization and near-copy check; removal contact; counsel review if any real data was used.

**Downstream (for D-007 to decide):** pass on the attribution notice; no warranty; optional acceptable-use statement. Binding use restrictions would make the release less open [H]. If a consent agreement needs such restrictions, either reflect them in the model licence or exclude that data.

**Releasing data** is a separate act from releasing weights: CC BY material keeps its own licence, and consented footage is redistributed only if the agreement allows it.

## Evidence gaps
- No legal review.
- Whether trained weights are adaptations of training works is unsettled.
- The ANI appeal is pending.
- Not checked: India's data protection law and rules, EU AI Act duties, the laws where contributors live, and open-model licence texts.
- Sources were read as excerpts, not in full.
- No real video source meeting P2 at useful scale has been identified.
- Memorization risk for our models is unmeasured.

## Sources
- S1: https://creativecommons.org/using-cc-licensed-works-for-ai-training-2/
- S2: https://creativecommons.org/licenses/by/4.0/legalcode
- S3: https://www.brb-legal.com/insights/ai-training-copyright-india-ani-v-openai.html
- S4: https://www.pib.gov.in/PressReleseDetailm.aspx?PRID=2200741
