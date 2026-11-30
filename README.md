# Yu-Han Chen — Academic Homepage

Static personal academic website and preprint project pages hosted via GitHub Pages (`https://tianmingkanae.github.io/`).

## Structure
- `index.html` — Academic profile, news, and preprints list
- `ble-cs-gap-varpro/index.html` — Project page for *Gap-Constrained Two-Way Variable Projection for Bluetooth Channel Sounding Ranging under Wi-Fi Erasures and Multipath*
- `ris-varactor-imd3/index.html` — Project page for *Modeling and Suppressing Third-Order Intermodulation in Passive Varactor-Loaded Reconfigurable Intelligent Surfaces* (code: github.com/TianMingKanae/ris-varactor-imd3)
- `assets/style.css` — Shared editorial stylesheet
- `assets/figs/` — Paper architecture and experimental figures (240 DPI PNG)
- `assets/papers/ble-cs-gap-varpro-2026.pdf` — 8-page paper preprint PDF
- `assets/papers/varactor-ris-imd3-2026.pdf` — submitted manuscript (IEEE TCOM)

## Publishing to GitHub Pages
1. Create an empty public repository named **`TianMingKanae.github.io`** under your GitHub account (`TianMingKanae`).
2. Push this local repository:
   ```bash
   git remote add origin https://github.com/TianMingKanae/TianMingKanae.github.io.git
   git push -u origin main
   ```
3. In GitHub repository **Settings → Pages**, ensure **Source** is set to **Deploy from a branch** (`main` / `/ (root)`). Your site will be live at `https://tianmingkanae.github.io/` within ~1–2 minutes.
