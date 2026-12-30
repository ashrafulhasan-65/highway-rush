# Asset Provenance and License Notes

Last reviewed: 2026-12-30

This document separates the creator's statements from items independently verified in the repository and from matters that still require evidence. It is not a legal opinion or a guarantee that every asset is copyrightable in every jurisdiction.

## 1. Creator declaration — 3D assets

The project creator has declared that the 3D assets used in HIGHWAY RUSH were produced through a mixed workflow involving Tripo 3D and Blender, and that the creator manually edited or modified models in Blender.

The creator has also declared that a Tripo paid plan was used. Under Tripo's Terms of User Agreement, content generated or created while an active paid subscription is in force, or through paid entitlements, is treated as "Paid Content". Rights the user lawfully holds in Paid Content remain with the user, subject to applicable law, third-party rights and the Terms. A later subscription does not retroactively convert earlier Free Outputs into Paid Content.

**Important evidence limitation:** the repository currently embeds 31 GLB assets in `index.html`, but the available repository documentation does not map each GLB to its Tripo generation record, Blender source project, generation date, subscription status, or editing history. The mixed workflow and paid-plan status above are creator declarations; they have not yet been independently verified for each of the 31 files.

Do not interpret this document as claiming that all 31 GLBs were generated during an active paid subscription. Each asset should be classified individually before making an exclusive-ownership or commercial-rights representation.

## 2. Tripo 3D terms relevant to this project

The Tripo Terms of User Agreement available on 2026-12-30 state, in summary:

- "Paid Content" includes content uploaded, generated or created during an active paid subscription, or through purchased/used paid entitlements.
- Subject to applicable law, third-party rights and the Agreement, the user may use, modify, adapt, distribute, license and commercially exploit Paid Content.
- Paid Content retains its status after a subscription expires, is cancelled or downgraded.
- Free Outputs remain subject to the waiver/public-license arrangement that applied when they were created; a later paid subscription does not automatically change their status.
- If Paid Content is voluntarily made public on Tripo, other Tripo users receive a personal, non-commercial license while it remains public; previously downloaded copies may continue to be used under the applicable terms.
- Tripo does not guarantee that generated outputs are unique or copyrightable in every jurisdiction. The user remains responsible for checking input rights and possible third-party infringement.

Official references:
- Terms of User Agreement: https://www.tripo3d.ai/terms (Sections 3.1, 3.2, 5.2 and 5.3; last updated 2026-11-13 when reviewed)
- Commercial-use guide: https://www.tripo3d.ai/help/privacy-policy/how-to-use-tripo-models-commercially

The Terms in force on the actual generation date and the user's account/plan records are the key evidence. This note records the terms reviewed on the date above and does not replace archived copies of the terms.

## 3. Blender-created and manually edited work

Original meshes, geometry, textures, UV work, rigging, animation, and other expressive modelling created by the project creator in Blender may qualify as the creator's human-authored work, subject to the facts and applicable law.

Where a Tripo-generated model was subsequently edited in Blender, the creator may have rights in their original human-authored modifications and selection/arrangement. That does not automatically make the underlying AI-generated portion exclusively copyrightable or erase any third-party rights in the input material.

Blender is software used to create the work; using Blender does not itself transfer ownership of the creator's original work to Blender.

## 4. Recorded game audio

- Asset: `loop_0.wav` (racing-car engine loop)
- Credited author on source page: domasx2
- Source page: https://lpc.opengameart.org/content/racing-car-engine-sound-loops
- Source page identifies the loop as CC0.
- Runtime URL: https://lpc.opengameart.org/sites/default/files/loop_0.wav

The game loads this audio from the external URL at runtime; procedural audio is the fallback. Retain a copy or capture of the source-page license statement in the release evidence folder if available.

## 5. Three.js

The game uses Three.js revision 160. The upstream MIT license is reproduced in `THIRD_PARTY_NOTICES.md`. The Three.js license applies to Three.js, not to the creator's original game code or models.

Upstream license: https://github.com/mrdoob/three.js/blob/r160/LICENSE

## 6. Embedded fonts — unresolved provenance

The current HTML contains embedded font data and CSS family names including Barlow, Barlow Condensed and Orbitron. The precise source files, versions, download records and applicable font license texts have not yet been verified from the repository.

Do not describe the font files as creator-owned. Before commercial distribution, identify each embedded font file and retain the applicable license and attribution/notice, if required.

## 7. Required asset evidence register

Create a private evidence record for each of the 31 embedded GLBs. Recommended fields:

| Field | Evidence to retain |
|---|---|
| Asset identifier | GLB filename/key or stable index from the embedded asset map |
| Creation route | Tripo-generated / Blender-original / Tripo then Blender |
| Tripo generation date | Asset history or export record |
| Tripo plan status | Invoice, subscription history or account billing record showing active paid entitlement |
| Tripo visibility | Private/public status when relevant |
| Input provenance | Original prompt, reference image or source material and proof of rights |
| Blender contribution | Original .blend file, screenshots, edit history, or notes describing the human modifications |
| Final file | Exported GLB and a cryptographic hash |
| Third-party dependencies | Any textures, fonts, images, models or other material incorporated |

Do not publish receipts, account identifiers, private prompts, personal data or private project files in a public repository. Keep those in a secure private evidence archive.

## 8. Current conclusion

The creator's declaration of a paid Tripo + Blender workflow supports a more specific provenance account than the previous "unknown creator" wording. However, the available repository files do not yet prove the generation plan and editing history for every embedded GLB. The defensible public statement is therefore that the creator reports using Tripo 3D and Blender with manual editing, while asset-by-asset provenance evidence is being organized.

No blanket claim is made that every AI-generated portion is exclusively copyrightable in Bangladesh, the United States, the United Kingdom or the UAE.
