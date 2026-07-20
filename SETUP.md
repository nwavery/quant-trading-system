# Publishing this site

This folder is a ready-to-publish GitHub Pages site.

- `index.html` is the polished page GitHub Pages serves.
- `README.md` renders on the repo home page.
- `.nojekyll` tells Pages to serve the HTML as-is (no Jekyll processing).

## 1. Identity (already filled in)

The byline in `index.html` and `README.md` links your GitHub (`nwavette`) and LinkedIn. Email is intentionally left off to avoid scrapers; if you ever want it shown, add `mailto:nwavette@gmail.com` as another byline link.

## 2. Create the repo and push

From this directory:

    git init -b main
    git add -A
    git commit -m "Quant trading system writeup"

Create an EMPTY public repo named `quant-trading-system` on github.com (New repository, do not add a README or license), then:

    git remote add origin https://github.com/nwavette/quant-trading-system.git
    git push -u origin main

## 3. Turn on Pages

Repo Settings > Pages > Source: "Deploy from a branch" > Branch: `main` and `/ (root)` > Save.

After about a minute the site is live at:

    https://nwavette.github.io/quant-trading-system/

## 4. Optional

- **License.** For a writeup, CC BY-NC-ND is a common choice (attribution, no commercial reuse, no derivatives). For plain "all rights reserved," no file is needed.
- **Custom domain.** Settings > Pages > Custom domain, then add the CNAME DNS record your registrar shows.
- **Pin it.** On your GitHub profile, pin this repo so it shows first.
