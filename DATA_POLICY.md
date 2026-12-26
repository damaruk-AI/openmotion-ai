# Data Rights Policy

Not legal advice. Have a qualified person review before any public weight release.

## Rule
No item enters training without a recorded source, license and permission basis. Unknown means excluded.

## Tiers
| Tier | Examples | Use |
|---|---|---|
| A | Data we generate or record with consent; verified CC0 / public domain | Training and release |
| B | Verified CC BY (per item, with attribution) | Training and release |
| C | Research-only or non-commercial | Isolated experiments only; never in released weights |
| X | Unknown license, terms-of-service violations, pirated film/anime, outputs of services whose terms forbid training | Never |

## Checked so far
- **Panda-70M:** Snap licenses it for non-commercial research only → tier C.
  https://github.com/snap-research/Panda-70M/blob/main/LICENSE
- **OpenVid-1M:** labelled CC BY 4.0 but described as research/non-commercial, and upstream terms still apply → tier C.
  https://huggingface.co/datasets/nkp37/OpenVid-1M

A dataset's top-level license does not clear the videos inside it.

## Candidates to verify (not yet checked)
Procedural and Blender-rendered scenes made by us; Blender open movies; Wikimedia Commons video; NASA media; consented recordings from contributors.

## Manifest fields
item_id, source_url, creator, license, license_url, date_retrieved, tier, attribution_text, contains_people, consent_basis, caption_source, caption_tool_id, sha256, removal_status.

## External pretrained tools (D-004)
For data preparation, only caption generation is allowed. Filtering, scoring and safety screening with pretrained models await D-014.

Keep a tool register with: tool_id, name, version, weights_source, license, whether its terms allow training on its outputs, purpose, dataset_version, date_used. A tool whose terms do not allow this use is not used.

## People and safety
- No identity training on real people without documented consent.
- No data involving sexual content or exploitation; no sexual data involving minors under any circumstance.
- Offer a removal route. Review India's DPDP Act 2023 and laws where data subjects live.

## Releases
Each model release ships a data card listing sources, licenses, filters, tools used for captioning and known gaps.
