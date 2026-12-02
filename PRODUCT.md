# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Mostly people who met a BubCub app first (in the App Store, on Google Play, or on social) and came to bubcub.app to see who made it and whether to trust the studio. Success is that they open an app's own page (`<app>.bubcub.app`) or its store listing. Partners, press and people with app ideas also visit, but they are secondary.

## Product Purpose

bubcub.app is the home of BubCub, a two-person independent studio that ships small mobile apps for iPhone and Android. The site lists every app, says what the studio stands for, and gives one way to get in touch. Each app has its own site for details, support and privacy; this site points to them.

## Positioning

"We raise the apps we wanted for ourselves." The founders build the apps they want to use themselves, give each one individual care, and keep them small, private and on-device. It is a studio that ships often but treats every app as its own, not an app factory.

## Operating Context

- Visitors arrive mostly on phones, from a store listing, an app's site or a social post.
- New apps are added often (about one every week or two). Each one gets a card linking to `https://<app>.bubcub.app/`, plus a line in `privacy/index.html` (README, "Adding an app"). The layout must take one app or many without redesign.
- Hosted on Cloudflare Pages from `main`; plain HTML and CSS, no build step.

## Capabilities and Constraints

- Pages: home (`index.html`) and studio privacy (`privacy/`).
- No cookies, analytics or tracking scripts; fonts are self-hosted. Keep it that way: the privacy page promises it.
- Contact is email only: `hello@bubcub.app` (general, privacy), `support@bubcub.app` (app help).
- Apps today: Heartkeel (HRV stress monitor), not yet released ("Coming soon"). More are in the pipeline.
- Open: which logo the studio uses. Ten options exist (Drive folder "BubCub logo options (1 Dec 2026)"); option 1 is in PR #4.

## Brand Commitments

- Name: BubCub (one word, capital B and C).
- Tagline: "We raise the apps we wanted for ourselves." It leads the site, replacing "Small apps that do one thing well" as the headline.
- Voice: plain, warm, honest; no hype.
- Look: "Sticker sheet", chosen by Vansh on 2 Dec 2026 from the round-5 mocks (`.impeccable/mocks/decision/r4-stickers.html`), replacing his earlier brief for a neutral look. Everything is a die-cut sticker: thick white outlines, flat bright colours (coral, sun, sky, mint, pink on navy), Bagel Fat One for display and Figtree for text, cub mascots, the app list as a sheet with empty slots for the next apps. Stickers keep their colours in dark mode; only the page under them changes.
- Principles on the site: one job done well, honest pricing, iPhone and Android at the same time. Vansh removed "private by default", the "build it in two weeks" claim, the steps section and the intro paragraph under the headline on 3 Dec 2026; don't add them back.

## Evidence on Hand

- Heartkeel icon `assets/apps/heartkeel.png` and one real screenshot `assets/apps/heartkeel-today.webp`.
- No reviews, download numbers, press or testimonials exist. Do not invent them.
- Facts that may be stated: two-person studio; no accounts needed; iPhone and Android launched together. Don't mention how long an app takes to build.

## Product Principles

1. Lead with the apps, not the studio: a visitor should reach an app within one tap.
2. Show care for each app individually; a new app is a new arrival, not a row in a catalogue.
3. Say only what is true today; an empty or "coming soon" state is fine.
4. Keep the site as private as the apps: nothing that tracks or phones home.

## Accessibility & Inclusion

WCAG 2.2 AA. Respect reduced motion and the system light/dark setting (the current site already does both).
