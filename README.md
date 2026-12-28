# HIGHWAY RUSH: Traffic Survival

A mobile-friendly, 3D browser traffic-survival game built as a static website.

## Play

After publishing with GitHub Pages, open the repository's Pages URL in a modern browser. No app install, npm, build step, or server is required.

## Publish with GitHub Pages

1. Create a new **public** GitHub repository (for example, `highway-rush`).
2. Upload the contents of this folder to the repository root. `index.html` must be at the root, not inside another nested folder.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then Save.
6. Wait for the Pages deployment to finish. The live URL will be shown on the Pages settings screen and will usually look like `https://YOUR-USERNAME.github.io/REPOSITORY/`.

## Upload from Android using Termux

Install the Termux packages once:

```bash
pkg update -y && pkg install git unzip -y
termux-setup-storage
```

Move `HighwayRush_GitHub_Pages.zip` into your phone's `Download` folder. Then run:

```bash
cd ~/storage/downloads
unzip -o HighwayRush_GitHub_Pages.zip -d highway-rush
cd highway-rush
git init
git branch -M main
git add .
git commit -m "Publish Highway Rush game"
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

Replace `YOUR-USERNAME` and `YOUR-REPOSITORY` with the actual GitHub username and repository name. If Git asks for a password, use a GitHub Personal Access Token with repository contents write permission; GitHub account passwords are not accepted for Git HTTPS pushes. Do not share the token with anyone or put it in the repository.

If `origin` already exists, use `git remote set-url origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git` instead of `git remote add origin ...`.

## Controls

- Steer: on-screen left/right controls; keyboard arrows or A/D
- Brake: on-screen brake; keyboard S/down arrow
- Drift/handbrake: on-screen drift; keyboard Shift/X
- Pause: Space or the on-screen pause control

## Notes

- The main game and its embedded 3D assets are contained in `index.html`.
- The recorded engine loop is loaded from an external CC0 source; procedural audio remains as a fallback if it cannot load.
- The original 3D asset and font provenance is not fully established. Review `docs/ASSET_LICENSES.md` before commercial redistribution.
- `docs/QA_REPORT_BN.md` describes the checks completed in the supplied release. Real-device Android performance and audio still need testing.
- Screenshots in `screenshots/` are supplied previews, not required runtime assets.
