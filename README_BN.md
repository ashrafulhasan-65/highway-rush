# HIGHWAY RUSH: Traffic Survival — Release Build 1.1.0

এটি একটি browser-ready static game package। কোনো build step বা npm install দরকার নেই।

## কীভাবে চালাবেন

1. ZIP ফাইলটি extract করুন।
2. `index.html` ফাইলটি Chrome, Edge বা অন্য WebGL-সমর্থিত আধুনিক browser-এ খুলুন।
3. প্রথমবার `Play` চাপার পর browser audio চালু করতে পারবে।

গেমের ৩১টি embedded GLB asset, বর্তমান গাড়ির visual asset, Orbitron font, title styling, menu এবং controls HTML-এর মধ্যেই রাখা হয়েছে। মডেলগুলো আলাদা করে মোবাইল দিয়ে সংগ্রহ বা সরানো লাগবে না।

## এই বিল্ডে কী বদলেছে

- Roadside green ground-কে রাস্তা ও paved shoulder-এর বাইরের দুইটি আলাদা strip করা হয়েছে। ফলে green plane আর রাস্তার মাঝখানের নিচে বিস্তৃত নেই।
- Scene update-কে 1/60-second fixed timestep accumulator-এ নেওয়া হয়েছে; বড় frame stall হলে accumulated time সীমিত রাখা হয়। এতে road segment, roadside scenery, traffic এবং wheels-এর movement আরও স্থির হওয়ার উদ্দেশ্যে পরিবর্তন করা হয়েছে।
- CC0 উৎসের recorded engine loop যুক্ত করা হয়েছে। এটি internet থেকে load হয়; procedural Web Audio engine, brake/skid ও collision effects fallback হিসেবে থাকে।
- Sound button এখন recorded HTML audio-ও mute/unmute করে।

## নির্মাতার নিজস্ব কাজ ও কপিরাইট নোট

নির্মাতার বক্তব্য অনুযায়ী, গেমটির নিজস্ব Frontend—HTML, CSS ও JavaScript কোড, UI layout, menu, HUD, button, controls, visual styling এবং interaction logic—নির্মাতা নিজেই তৈরি করেছেন। গেমে ব্যবহৃত 3D model-গুলোও Blender-এ নির্মাতার নিজের তৈরি বলে জানানো হয়েছে। এই দাবি কেবল মৌলিক নিজস্ব কাজের ক্ষেত্রে প্রযোজ্য; Three.js, font, audio বা অন্য third-party উপাদান এতে অন্তর্ভুক্ত নয়।

বিস্তারিত: `COPYRIGHT_NOTICE.md` এবং `docs/IP_OWNERSHIP.md`।

## গুরুত্বপূর্ণ সীমাবদ্ধতা

- Recorded engine loop-এর URL: `https://lpc.opengameart.org/sites/default/files/loop_0.wav`। এই audio asset এই package-এ binary হিসেবে embed করা যায়নি, কারণ build environment থেকে source host-এ সরাসরি download সম্ভব হয়নি। তাই ওই loop বাজতে internet access প্রয়োজন। URL লোড না হলে গেমের procedural sound fallback থাকবে।
- এই sandbox-এ Chromium/WebGL smoke test-এ menu render হয়েছে এবং Play চাপলে state `playing`-এ গেছে; page-level JavaScript error পাওয়া যায়নি। তবে audio host DNS/network restriction-এর কারণে recorded loop playback যাচাই করা যায়নি। বাস্তব Android ফোনে একবার পরীক্ষা করা প্রয়োজন।
- নির্মাতার স্পষ্টীকরণ অনুযায়ী, Tripo 3D দিয়ে তৈরি পরীক্ষামূলক মডেলগুলো পছন্দ না হওয়ায় গেমে ব্যবহার করা হয়নি। গেমে ব্যবহৃত 3D মডেলগুলো নির্মাতা Blender-এ নিজে তৈরি করেছেন বলে জানিয়েছেন। প্রতিটি GLB-এর Blender source evidence এবং font license নথিভুক্ত করা বাকি। বিস্তারিত: `docs/ASSET_LICENSES.md` ও `docs/IP_OWNERSHIP.md`।

## ফাইল গঠন

- `index.html` — সরাসরি চালানোর সম্পূর্ণ game build
- `backup/HighwayRush_Standalone_ORIGINAL.html` — পরিবর্তনের আগের মূল ফাইল; rollback-এর জন্য
- `assets/audio/README.md` — recorded engine audio source ও runtime behavior
- `docs/CHANGELOG_BN.md` — এই সংস্করণের পরিবর্তন
- `docs/ASSET_LICENSES.md` — asset provenance ও license notes
- `docs/IP_OWNERSHIP.md` — IP ownership record
- `COPYRIGHT_NOTICE.md` — copyright notice
- `THIRD_PARTY_NOTICES.md` — third-party license notices
- `docs/QA_REPORT_BN.md` — যা যাচাই হয়েছে ও যা হয়নি
- `project.json` — ছোট project manifest

মূল original ফাইল আলাদাভাবে পরিবর্তন করা হয়নি।
