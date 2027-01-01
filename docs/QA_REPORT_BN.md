# QA রিপোর্ট — 2026-10-29

## সম্পন্ন যাচাই

- দুইটি JavaScript script-এর syntax check: pass (`node --check`)।
- HTML থেকে সব ৩১টি embedded asset map parse করা হয়েছে; সব base64 data decode হয়েছে এবং GLB header যাচাই pass করেছে।
- Fixed build-এর embedded asset script, CSS/style block ও HTML title মূল ফাইলের সঙ্গে byte-for-byte/content-equal রয়েছে।
- Chromium/WebGL smoke test: game menu render হয়েছে; `Play` চাপলে game `playing` state-এ গেছে এবং speed/HUD update হয়েছে। Page-level JavaScript exception পাওয়া যায়নি।
- Roadside ground split এবং fixed-step update logic build-এ আছে।

## এখনও যাচাই করা হয়নি

- আপনার আসল Android ফোনে long-run frame rate, temperature, memory use ও gameplay feel।
- এই environment-এ external audio host-এর DNS resolve হয়নি, ফলে recorded engine WAV শোনা বা sound mix নিশ্চিত করা যায়নি। Procedural audio fallback আছে।
- প্রতিটি embedded model-এর provenance/license এবং player car visual-এর real-device comparison।

এটি একটি browser smoke test; সম্পূর্ণ device QA বা performance certification নয়।


## CrazyGames update — 2027-01-01 (v1.1.1)

### Source-level checks
- Automatic fullscreen request removed from the Play/Restart flow; CrazyGames is expected to provide its own fullscreen control.
- `navigator.maxTouchPoints` removed from mobile-control detection. The current fallback uses the primary pointer media query (`pointer: coarse`); CrazyGames SDK `user.systemInfo.device.type` is the recommended platform-aware detection source if SDK integration is added.
- Project entry file remains a single static HTML file (~3.06 MB), below CrazyGames' 50 MB initial-download limit for builds without the SDK.

### Not yet verified — do not treat as passed
- Physical Android phone/tablet gameplay, touch controls, safe-area behavior, orientation and long-run performance.
- Desktop mouse/keyboard gameplay and touch-screen laptop classification.
- CrazyGames Developer Portal Preview and its QA checks.
- Embedded Barlow / Barlow Condensed / Orbitron font binaries: exact source/version/license files have not yet been tied to the embedded data. Keep the existing license status unresolved until verified.
- Runtime external audio URL loading time and fallback behavior on CrazyGames.

**Status:** code changes prepared on a separate branch; not a completed platform QA certification or submission.
