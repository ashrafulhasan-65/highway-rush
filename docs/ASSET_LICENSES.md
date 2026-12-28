# Asset and license notes

## Recorded engine-loop sound

- Asset: `loop_0.wav` from “racing car engine sound loops”
- Author: domasx2
- Source page: https://lpc.opengameart.org/content/racing-car-engine-sound-loops
- Direct URL used by the game: https://lpc.opengameart.org/sites/default/files/loop_0.wav
- License shown on the source page: CC0
- The source page says the loops were remade from a public-domain car-start recording and adjusted for looping/pitch.

The sample is fetched at runtime, not stored as a local file in this ZIP. If the URL is unavailable, the game's procedural audio continues as a fallback.

## Existing game assets

The 31 embedded GLB assets and embedded fonts were preserved from the supplied `HighwayRush_Standalone.html`; they were not replaced or newly downloaded for this build. The GLB metadata includes a generator string (`highway-rush optimizer`), but this does not establish the original creator or usage license. Before commercial distribution, verify the provenance and commercial-use terms for these models and fonts.

## Three.js

The bundled runtime reports revision `160`. Check and retain the applicable upstream license notice when redistributing: https://github.com/mrdoob/three.js/blob/r160/LICENSE
