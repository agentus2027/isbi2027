# AgentUS 2027 (ISBI 2027 challenge) — website

Static landing page for the ISBI 2027 challenge *Agent-Based Multimodal Learning for
Ultrasound Analysis*. Plain HTML + CSS, a few lines of vanilla JS (countdown + active nav
link), no build step. Everything lives in `index.html`; images in `assets/`.
Registration, submissions and the leaderboard are hosted on Codabench.

## Deploy to GitHub Pages

1. Create a repo (e.g. `<org>/<org>.github.io` or `<user>/<repo>`).
2. Push the contents of this folder to the default branch.
3. Settings → Pages → Source: *Deploy from a branch* → `main` / `root`.
4. Live in about a minute at `https://<user-or-org>.github.io/<repo>/`.

```bash
git init
git add .
git commit -m "Add ISBI 2027 challenge site"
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
  Source credits are kept off the public page until the data release.
