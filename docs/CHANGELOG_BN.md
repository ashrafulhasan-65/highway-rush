# Change log

## 1.1.0 — 2026-10-29

### Fixes
- Replaced the single full-width ground plane underneath the entire road with two roadside-only ground strips. Grass starts outside the road shoulders.
- Applied explicit render ordering to the road, shoulders and ground strips to make the intended layering clear.
- Replaced the variable update capped at 50 ms with a 1/60-second fixed-step accumulator and bounded catch-up. A long tab-resume stall resets accumulated simulation time rather than causing a large jump.
- Lowered the procedural engine layer slightly so a recorded engine loop can lead the sound mix.
- Added a CC0 recorded engine-loop URL and synchronized the HTML audio elements with the mute control.

### Preserved
- Original embedded asset map (31 assets), player car asset path, embedded font data, title text, styling, menu structure and existing controls.
- The original uploaded file remains unchanged in `backup/`.

### Known limitation
- The recorded engine WAV is referenced by URL rather than bundled as a local binary. It requires an internet connection and falls back to procedural audio if it fails to load.

## 1.1.1 — 2027-01-01

### CrazyGames compatibility
- Removed automatic Fullscreen API requests when a player starts or restarts a run. CrazyGames controls fullscreen through its own player interface.
- Removed `navigator.maxTouchPoints` from mobile-control detection so touchscreen laptops are not automatically classified as mobile. The game now uses the primary pointer capability (`pointer: coarse`) for its touch-control layout; low-memory rendering remains a separate performance heuristic.
- This update targets **Basic Launch** compatibility. CrazyGames SDK integration is not included; SDK integration is required for Full Launch and monetization.

### Verification status
- Source-level change checks: the old forced-fullscreen call and `maxTouchPoints` detection were removed from `index.html`.
- Android/Desktop physical-device QA, CrazyGames Preview QA, and font-file provenance/license verification remain pending; this version is not marked as fully QA-passed.
