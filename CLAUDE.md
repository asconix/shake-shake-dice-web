# Shake Shake Dice website

Static site for the Shake Shake Dice app: `index.html` (marketing), `support.html`, `privacy.html`, `style.css`, icons and screenshots. No build step. Live at `https://asconix.github.io/shake-shake-dice-web/`.

**Deployed by GitHub Actions** (`.github/workflows/pages.yml`, Pages source "GitHub Actions" since 2026-12-11; ADR-0015 in the app repo): on every push to `main` the repo is staged into `_site/` without `README.md`, `CLAUDE.md`, `.claude/`, `.github/`, `.nojekyll`, `.DS_Store`, so these are not public. The workflow fails if an internal file is staged or `index.html`/`support.html`/`privacy.html` is missing. A new repo-internal file must be added to the workflow's exclude list.

**The project knowledge base lives in the app repo: `../shake-shake-dice/docs/`** (start with `docs/README.md`). Relevant here: `docs/website.md`, `docs/runbooks/update-website.md`, `docs/adr/0012-website-github-pages.md`, `docs/adr/0010-third-party-game-names.md`, `docs/adr/0013-no-data-collection.md`, and `docs/backlog.md` for open items. Read the app repo's `CLAUDE.md` for app-wide rules.

## Rules
- URLs are registered in App Store Connect (Support, Marketing, Privacy Policy) and in the App Review notes: don't rename or move `index.html`, `support.html`, `privacy.html`.
- Plain HTML/CSS only: no scripts, no external trackers, CDNs or web fonts. Keep a11y basics (alt text, `lang`, viewport); check at 390 px and desktop width.
- Never use the trademark names Yahtzee, Qwixx, Monopoly, Risk; describe modes generically ("five-dice scoring", "colored-dice mode", "property-trading mode", "conquest mode").
- Privacy page must stay true to the app: no data collected, motion sensor used only on device, free-roll count in UserDefaults, purchases handled by Apple. Any change to data handling needs an ADR in the app repo first.
- `.nojekyll` is kept for the time Pages served the branch; it is not published and not needed by the Actions deploy.
- After App Store release: replace the two `href="#"` "Coming soon on the App Store" badges in `index.html` with the real App Store link.
- Preview with `python3 -m http.server`. After pushing, wait for the "Deploy website" workflow, then verify the three URLs and that `/CLAUDE.md` returns 404.

## Two copies of the site (open decision)
The app repo has `website/`; this repo is what is published. Content is in sync (owner edits were mirrored into `website/` on 2026-11-20); the only expected difference is this repo's stale `marketing.html`, whose nav still links Support to `index.html` (backlog: delete it?). Check with `diff -rq ../shake-shake-dice/website . -x .git -x .github -x CLAUDE.md -x README.md -x .DS_Store`. Footers are inconsistent: `index.html` says "© 2026 Christoph Pilka", `support.html`/`privacy.html` "© 2026 Asconix" (owner to decide). Still do **not** run `cp -R website/. ../shake-shake-dice-web/` — make changes here and mirror the same edit into `../shake-shake-dice/website/` until one copy is declared canonical (backlog item, ADR-0012).

## Conventions
- Commit when a unit of work is done (owner wants automatic commits); short imperative subject. Don't commit `.DS_Store` or `*.zip.bak`.
- When site behaviour or content facts change, update `../shake-shake-dice/docs/website.md` (and `docs/backlog.md`) in the app repo too.
