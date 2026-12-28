# Termux দিয়ে GitHub-এ আপলোড ও লাইভ করার নিয়ম

## ১. GitHub-এ repository তৈরি

GitHub-এ গিয়ে **New repository** চাপুন। নাম দিন `highway-rush` (অথবা পছন্দের নাম)। Public রাখলে GitHub Pages বিনামূল্যে ব্যবহার করা যাবে। Repository তৈরি করার সময় README, license বা `.gitignore` যোগ করবেন না—খালি repository তৈরি করুন।

## ২. ZIP ফোনে রাখুন

`HighwayRush_GitHub_Pages.zip` ফাইলটি ফোনের `Download` ফোল্ডারে রাখুন। Termux খুলে চালান:

```bash
pkg update -y && pkg install git unzip -y
termux-setup-storage
cd ~/storage/downloads
unzip -o HighwayRush_GitHub_Pages.zip -d highway-rush
cd highway-rush
```

## ৩. GitHub-এ push করুন

নিচের দুই জায়গায় নিজের তথ্য বসান:

- `YOUR-USERNAME` = GitHub username
- `YOUR-REPOSITORY` = repository-এর নাম

তারপর চালান:

```bash
git init
git branch -M main
git add .
git commit -m "Publish Highway Rush game"
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

GitHub চাইলে username দিন। Password চাইলে GitHub Personal Access Token দিন—সাধারণ account password কাজ করবে না। Token কাউকে দেবেন না এবং কোনো ফাইলে লিখে রাখবেন না।

যদি `remote origin already exists` দেখায়, তাহলে `git remote add origin ...`-এর বদলে চালান:

```bash
git remote set-url origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
```

## ৪. GitHub Pages চালু

1. GitHub repository খুলুন।
2. **Settings → Pages**-এ যান।
3. **Build and deployment** অংশে **Deploy from a branch** নির্বাচন করুন।
4. Branch: `main`; Folder: `/(root)` নির্বাচন করে **Save** চাপুন।
5. কিছুক্ষণ পর Pages-এর URL দেখাবে। সাধারণত URL হবে `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`।

গুরুত্বপূর্ণ: `index.html` অবশ্যই repository-এর একদম root-এ থাকতে হবে। ZIP extract করার পর `highway-rush` ফোল্ডারের ভেতরের ফাইলগুলোই push করবেন; বাইরের parent folder নয়।

## ৫. যাচাই

লাইভ URL Chrome-এ খুলে `Play` চাপুন। প্রথমবার অডিও চালু করতে browser-এর অনুমতি লাগতে পারে। Android-এ landscape/portrait, steering, brake, drift, pause এবং crash/restart পরীক্ষা করুন।

এটি static browser game; npm install, build command, paid hosting বা আলাদা backend দরকার নেই। GitHub Pages public repository-এর জন্য বিনামূল্যে।
