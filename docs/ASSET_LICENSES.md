# Asset Provenance and License Notes

Last reviewed: 2026-12-30

This document distinguishes the creator's declaration from items independently verified in the repository. It is a project disclosure, not a legal opinion or a guarantee of copyright protection in every jurisdiction.

## 1. 3D assets used in HIGHWAY RUSH

The project creator has clarified that Tripo 3D was used to generate trial models, but those Tripo-generated models were not selected for or incorporated into the game because the creator was dissatisfied with them.

**The creator states that the 3D models actually used in HIGHWAY RUSH were created in Blender by the creator.** Accordingly, Tripo-generated trial outputs are not claimed as game assets and are not included in the project's asset-ownership claim.

The repository embeds 31 GLB assets in `index.html`. The creator's declaration is that these used models are Blender-created. The repository does not currently include a per-model source inventory, original .blend files, screenshots, or edit history independently proving the creation process for each embedded GLB. The declaration should therefore be supported by retaining those records privately.

## 2. Blender-created models

Original meshes, geometry, textures, UV work, rigging, animation and other original expressive modelling created by the project creator in Blender may qualify as human-authored works under applicable copyright law.

Blender is the software used to create the work; it does not acquire ownership of the creator's original work merely because it was made in Blender.

If any model contains downloaded textures, reference images, third-party meshes, materials or other external content, those components must be identified and their licenses checked separately. A Blender project file does not automatically clear rights in imported materials.

## 3. Tripo 3D — unused trial outputs

The creator reports using Tripo 3D to generate models for consideration, but states that those outputs were rejected and not used in the released game.

No Tripo-generated model is represented here as an embedded or shipped HIGHWAY RUSH asset. Tripo's terms may govern the unused trial outputs themselves, but those terms are not relied upon to claim ownership of the Blender-created models used in the game.

Official Tripo terms, relevant only to the unused trial outputs: https://www.tripo3d.ai/terms

## 4. Recorded game audio

- Asset: `loop_0.wav` (racing-car engine loop)
- Credited author on source page: domasx2
- Source page: https://lpc.opengameart.org/content/racing-car-engine-sound-loops
- Source page identifies the loop as CC0.
- Runtime URL: https://lpc.opengameart.org/sites/default/files/loop_0.wav

The game loads this audio from the external URL at runtime; procedural audio is the fallback. Retain a copy or capture of the source-page license statement in the release evidence folder if available.

## 5. Three.js

The game uses Three.js revision 160. The upstream MIT license is reproduced in `THIRD_PARTY_NOTICES.md`. The Three.js license applies to Three.js, not to the creator's original game code or Blender-created models.

Upstream license: https://github.com/mrdoob/three.js/blob/r160/LICENSE

## 6. Embedded fonts — unresolved provenance

The current HTML contains embedded font data and CSS family names including Barlow, Barlow Condensed and Orbitron. The precise source files, versions, download records and applicable font license texts have not yet been verified from the repository.

Do not describe the font files as creator-owned. Before commercial distribution, identify each embedded font file and retain the applicable license and attribution/notice, if required.

## 7. Recommended private evidence register

For each of the 31 embedded GLBs, retain:

| Field | Evidence to retain |
|---|---|
| Asset identifier | GLB filename/key or stable index from the embedded asset map |
| Creation route | Blender original modelling / Blender modification |
| Original project | Corresponding `.blend` file, if available |
| Human creation evidence | Screenshots, viewport captures, edit history, notes or intermediate exports |
| Final file | Exported GLB and a cryptographic hash |
| Imported components | Textures, images, meshes, materials or other external components and their licenses |

Do not publish private project files, personal data or account information in a public repository. Keep source project files and evidence in a secure private archive.

## 8. Current conclusion

The creator has clarified that Tripo-generated trial models were not used in HIGHWAY RUSH and that the 3D models actually used were created in Blender. The previous description of the shipped models as a Tripo + Blender mixed workflow is withdrawn.

The defensible public statement is that the creator reports creating the game's used 3D models in Blender. Per-model source evidence and the provenance of embedded fonts remain to be documented.

No blanket claim is made that every component in the game is creator-owned; identified third-party components remain subject to their respective licenses.
