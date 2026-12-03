# M2-US Agent Challenge (ISBI 2027) — website

Static landing page for the ISBI 2027 challenge *Agent-Based Multimodal Learning for
Ultrasound Analysis*. Plain HTML + CSS, a few lines of vanilla JS (countdown + active nav
link), no build step. Everything lives in `index.html`; images in `assets/`.
Registration, submissions and the leaderboard are hosted on Codabench.

## Deploy to GitHub Pages

1. Create a repo (e.g. `<org>/<org>.github.io` or `<user>/m2us-challenge`).
2. Push the contents of this folder to the default branch.
3. Settings → Pages → Source: *Deploy from a branch* → `main` / `root`.
4. Live in about a minute at `https://<user-or-org>.github.io/<repo>/`.

```bash
git init
git add .
git commit -m "Add M2-US ISBI 2027 challenge site"
git branch -M main
git remote add origin git@github.com:<user>/<repo>.git
git push -u origin main
```

`.nojekyll` is present so GitHub serves the files as-is instead of running Jekyll.

## Preview locally

```bash
python -m http.server 8931
# http://127.0.0.1:8931/
```

## Updating content

- Facts come from `../CONTENT.md`. Items still pending there are shown as **TBA**
  (yellow tag, class `tba`); search `index.html` for `tba` to find them.
- When registration / baseline / forum open, replace the `<span class="btn off" ...>`
  placeholders with real `<a class="btn" href="...">` links.

## Assets

- `logo.svg` / `logo.png` (512×512) — ultrasound fan + agent node; reused by the Codabench bundle.
- `us_*.jpg` — training-split images from CC BY 4.0 sources, resized to ≤512 px wide.
  Attribution is shown under each image on the page:
  - `us_fetal_head.jpg` — HC18, Zenodo 1327317
  - `us_breast.jpg` — BUS-BRA, Zenodo 8231412
  - `us_fetal_plane_a.jpg`, `us_fetal_plane_b.jpg` — FETAL_PLANES_DB, doi:10.5281/zenodo.3904279
  - `us_psfhs.jpg` — PSFHS, doi:10.5281/zenodo.7851338
  - `us_carotid.jpg` — Common Carotid Artery Ultrasound Images, doi:10.17632/d4xt63mgjm.1
