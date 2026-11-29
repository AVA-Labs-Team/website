# BubCub website

The studio's public site: plain HTML and CSS, no build step. Served by GitHub Pages.

- `index.html`: home page
- `privacy/`: privacy policy (the stores need a public URL; Beatwise links to `/privacy/#beatwise`)
- `assets/`: styles, logo, app icons and self-hosted fonts (Bricolage Grotesque, Figtree; SIL OFL)

Preview locally: `python3 -m http.server` and open http://localhost:8000.

## Connecting bubcub.app
1. In the repo's Settings → Pages, set Custom domain to `bubcub.app` (this commits a `CNAME` file).
2. At the DNS provider, add A records for `bubcub.app` to 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153, and a CNAME `www` → `ava-labs-team.github.io` (or the org's new name if it was renamed).
3. Once the certificate is issued, tick "Enforce HTTPS". `.app` domains only work over HTTPS.
