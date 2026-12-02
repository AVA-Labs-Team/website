# BubCub website

The studio's public site (bubcub.app): plain HTML and CSS, no build step.

- `index.html`: studio home page, with a card per app linking to the app's own site
- `privacy/`: studio and website privacy, linking to each app's policy
- `assets/`: shared styles (the "Sticker sheet" look, chosen 2 Dec 2026), logo (`logo.svg`; `favicon.svg` is the simpler cut for small sizes; `brand/` has the lockups and the GitHub org avatar), self-hosted fonts (Bagel Fat One, Figtree; SIL OFL), `stickers/` with the cub mascots, and `apps/` with each app's icon and one screenshot

Each app's own site (`<app>.bubcub.app`: app page, support, privacy policy) lives in that app's repo under `site/`, so it changes in the same PR as the app. See the "Website" section of the app's CLAUDE.md.

## Adding an app
1. In the app repo, copy `site/` from hrv-stress-monitor (Heartkeel) and the "Website" section of its CLAUDE.md, then rewrite the text, icon and screenshots.
2. Here: add the icon to `assets/apps/` (square PNG, 256 px). In `index.html`, copy the Heartkeel `<a class="slot">` to the top of the `#apps` grid (newest first), change the icon `href`, name, line and link to `https://<app>.bubcub.app/`, bump "No. N goes here" and remove one blank slot. Point the "Please welcome" card and the No. badges in the hero at the newest app. Add a line under "App policies" in `privacy/index.html`.
3. In the store listings use `https://<app>.bubcub.app/privacy/` as the privacy URL and `https://<app>.bubcub.app/#support` as the support URL.

Preview locally: `python3 -m http.server` and open http://localhost:8000.

## Hosting
Cloudflare Pages, in Aniket's Cloudflare account (where bubcub.app is registered). Project `bubcub` deploys `main` of this repo to https://bubcub.app (and www); pull requests get preview URLs on `*.bubcub.pages.dev`. DNS: proxied CNAMEs `bubcub.app` and `www` → `bubcub.pages.dev`. The domain's mail is Zoho (MX, SPF, DKIM records): leave those alone and don't turn on Cloudflare Email Routing.

Each app's site is its own Pages project from that app's repo (output folder `site`, production branch `main`, no build) with the custom domain `<app>.bubcub.app` and a proxied CNAME `<app>` → `<project>.pages.dev`.
