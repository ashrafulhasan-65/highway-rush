# HIGHWAY RUSH: Traffic Survival

<p align="center">
  <strong>DODGE THE TRAFFIC. OWN THE ROAD.</strong><br>
  A 3D browser-based traffic-survival driving game.
</p>

<p align="center">
  <a href="screenshots/screenshot-06.jpg">
    <img src="screenshots/screenshot-06.jpg" alt="HIGHWAY RUSH title artwork and in-game driving preview" width="820">
  </a>
</p>

Drive through changing environments, avoid traffic, and see how far you can survive. HIGHWAY RUSH is designed to run in a modern browser on mobile devices and desktop computers—no app installation or build process is required.

## Play Online

**Live Demo:** https://ashrafulhasan-65.github.io/highway-rush/

The game is published with GitHub Pages. Open the link in a modern browser.

## Screenshots

The images below are the actual game screens. Select any image to open it at full size.

<table>
  <tr>
    <td align="center" width="50%">
      <strong>Main menu</strong><br>
      <a href="screenshots/screenshot-05.jpg"><img src="screenshots/screenshot-05.jpg" alt="HIGHWAY RUSH main menu" width="220"></a>
    </td>
    <td align="center" width="50%">
      <strong>Green Valley</strong><br>
      <a href="screenshots/screenshot-03.jpg"><img src="screenshots/screenshot-03.jpg" alt="Driving through Green Valley" width="220"></a>
    </td>
  </tr>
  <tr>
    <td align="center">
      <strong>Red Rock Desert</strong><br>
      <a href="screenshots/screenshot-02.jpg"><img src="screenshots/screenshot-02.jpg" alt="Driving through Red Rock Desert" width="220"></a>
    </td>
    <td align="center">
      <strong>Metro City</strong><br>
      <a href="screenshots/screenshot-01.jpg"><img src="screenshots/screenshot-01.jpg" alt="Driving through Metro City traffic" width="220"></a>
    </td>
  </tr>
  <tr>
    <td align="center">
      <strong>Race start</strong><br>
      <a href="screenshots/screenshot-04.jpg"><img src="screenshots/screenshot-04.jpg" alt="Race start countdown in Green Valley" width="220"></a>
    </td>
    <td align="center">
      <strong>Crash and score screen</strong><br>
      <a href="screenshots/screenshot-07.jpg"><img src="screenshots/screenshot-07.jpg" alt="Game over screen with score and distance" width="220"></a>
    </td>
  </tr>
</table>

## Environments

- **Metro City** — urban streets and traffic.
- **Red Rock Desert** — an open desert highway.
- **Green Valley** — a green roadside landscape.

## Controls

| Action | Mobile | Keyboard |
|---|---|---|
| Steer | On-screen left / right buttons | `←` / `→` or `A` / `D` |
| Brake | Hold **BRAKE** | `↓` or `S` |
| Drift / handbrake | Hold **DRIFT** | `Shift` or `X` |
| Pause | Pause button | `Space` |

## Technology

- Static HTML game; no npm install or build step.
- Three.js r160.
- 3D models and the primary game experience are embedded in `index.html`.
- A procedural Web Audio fallback provides engine, brake, skid, and collision sounds.

## Creator-authored work and third-party components

The creator states that the original frontend implementation—including the HTML, CSS, JavaScript, interface layout, menus, HUD, controls, styling and interaction logic—was created by the project creator. The creator also states that the 3D models used in the game were created in Blender. These creator-authorship claims cover only original contributions, not third-party libraries, fonts, audio or other externally sourced components.

See the [copyright notice](COPYRIGHT_NOTICE.md) and [intellectual property record](docs/IP_OWNERSHIP.md) for scope and evidence limitations.

## Asset and release notes

- A recorded engine loop is loaded at runtime from an external CC0 source and therefore needs an internet connection. Procedural audio remains as a fallback.
- The creator reports that the 3D models used in the game were created in Blender. Tripo-generated trial models were rejected and were not incorporated; per-model Blender source evidence and font licenses are still being documented.
- The supplied release includes a [QA report](docs/QA_REPORT_BN.md) and [change log](docs/CHANGELOG_BN.md). Browser smoke testing is documented; full real-device Android performance testing is still outstanding.
- The original standalone HTML is retained in `backup/` for reference.

## Project documentation

- [বাংলা release notes and usage guide](README_BN.md)
- [Termux deployment guide](DEPLOY_TERMUX_BN.md)
- [QA report](docs/QA_REPORT_BN.md)
- [Change log](docs/CHANGELOG_BN.md)
- [Asset provenance and licence notes](docs/ASSET_LICENSES.md)
- [Intellectual property record](docs/IP_OWNERSHIP.md)
- [Copyright notice](COPYRIGHT_NOTICE.md)
- [Third-party notices](THIRD_PARTY_NOTICES.md)
