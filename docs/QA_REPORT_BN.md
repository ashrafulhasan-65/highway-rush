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
