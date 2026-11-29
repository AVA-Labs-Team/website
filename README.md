# BubCub website

The studio's public site: plain HTML and CSS, no build step. Served by GitHub Pages.

- `index.html`: studio home page, with a card per app
- `privacy/`: studio and website privacy, linking to each app's policy
- `<app>/`: one folder per app: `index.html` (app page with support FAQ), `privacy/` (the store listing's privacy URL), `icon.png`. Each folder will also be served as `<app>.bubcub.app`.
- `assets/`: shared styles, logo and self-hosted fonts (Bricolage Grotesque, Figtree; SIL OFL)

## Adding an app
1. Copy `beatwise/` to `<app>/`, named after the app's store name in lowercase (this becomes the subdomain), replace the icon and rewrite the text from the app's notes and in-app privacy screen. Keep links relative.
2. Add a card for it in the `#apps` grid of `index.html` and a line under "App policies" in `privacy/index.html`.
3. In the store listings use `https://<app>.bubcub.app/privacy/` as the privacy URL and `https://<app>.bubcub.app/#support` as the support URL.

Preview locally: `python3 -m http.server` and open http://localhost:8000.

## Connecting bubcub.app
1. In the repo's Settings → Pages, set Custom domain to `bubcub.app` (this commits a `CNAME` file).
2. At the DNS provider, add A records for `bubcub.app` to 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153, and a CNAME `www` → `ava-labs-team.github.io` (or the org's new name if it was renamed).
3. Once the certificate is issued, tick "Enforce HTTPS". `.app` domains only work over HTTPS.
