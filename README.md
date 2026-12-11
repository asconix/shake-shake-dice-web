# Shake Shake Dice website

The website of the iPhone app **Shake Shake Dice 3D**: marketing page, support page and privacy
policy. Plain HTML and CSS, published by GitHub Pages at
<https://asconix.github.io/shake-shake-dice-web/>. No build step, no scripts, no trackers.

Every push to `main` runs the **Deploy website** workflow (`.github/workflows/pages.yml`), which
publishes the repo **without** its internal files (`README.md`, `CLAUDE.md`, `.claude/`, `.github/`,
`.nojekyll`): those stay out of the website.

## Pages
| File | What |
|---|---|
| `index.html` | marketing page (App Store "Marketing URL") |
| `support.html` | support and contact (App Store "Support URL") |
| `privacy.html` | privacy policy (App Store "Privacy Policy URL") |
| `style.css` | shared styles |
| `icon.png`, `apple-touch-icon.png`, `screen1-3.jpg` | app icon and screenshots |
| `marketing.html` | older marketing page, kept for now (see the backlog in the app repo) |
| `.github/workflows/pages.yml` | the deploy workflow (not published) |

The three page URLs are registered in App Store Connect and in the App Review notes: do not rename
or move `index.html`, `support.html` or `privacy.html`.

## Preview
```sh
python3 -m http.server     # then open http://localhost:8000
```
Check at phone width (390 px) and desktop width. After a push, wait for the "Deploy website"
workflow (Actions tab) before checking the live pages.

## Rules for changes
- Plain HTML/CSS only: no scripts, external trackers, CDNs or web fonts.
- The privacy policy must stay true to the app: no data is collected, the motion sensor is used
  only on the device, purchases are handled by Apple.
- Describe game modes generically; third-party game names are not used on the site.

## Documentation
This repo is the published site of the app repo
[`asconix/shake-shake-dice`](https://github.com/asconix/shake-shake-dice), which holds the design
documents: `docs/website.md`, `docs/runbooks/update-website.md` and the decisions behind the site
(`docs/adr/0012-website-github-pages.md`, `0010` on game names, `0013` on data collection). They
are deliberately not kept here, because everything in this repo is published.

The app repo has a second copy of the site in `website/`. Until one copy is declared canonical,
change this repo and mirror the same edit there (see `CLAUDE.md`).

Copyright 2026 Christoph Pilka (Asconix).
