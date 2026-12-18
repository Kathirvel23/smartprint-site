# Smart Print & Smart Print Studio — website

Static marketing site for **Smart Print** and **Smart Print Studio** (Wingforce IT
Solutions) — PDF to ATM card size (85.60 × 53.98 mm) direct printing for Windows.

Live: https://cashoo.in/smartprint/ (also mirrored at https://kathirvel23.github.io/smartprint-site/)

## Two editions

| | Smart Print | Smart Print Studio |
| --- | --- | --- |
| Price | ₹499 / year | ₹999 / year |
| For | one counter doing card printing | full print shop |
| Release asset | `SmartPrintSetup.exe` | `SmartPrintStudioSetup.exe` |
| Licence | `standard` key — refused by Studio | `studio` key — refused by Smart Print |

Both installers include a 7-day free trial and install side by side.

## Contents

- `index.html`, `styles.css` — the site (no build step)
- `assets/` — logo, card mockups, printer artwork, app screenshots
  (`ui-crop.webp` = Smart Print, `ui-studio.webp` = Smart Print Studio)
- Installers are **not** in the repo (>100 MB GitHub file limit). They are
  published as release assets named `SmartPrintSetup.exe` and
  `SmartPrintStudioSetup.exe`, downloaded from
  `releases/latest/download/SmartPrintSetup.exe` and
  `releases/latest/download/SmartPrintStudioSetup.exe`.

## Deploy

Push to `main`; GitHub Pages serves the repository root and the
`deploy-ftp.yml` workflow mirrors the site to `cashoo.in/smartprint/`.
