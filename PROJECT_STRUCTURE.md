# Shoh Labs — account site (`shohrukh-akhmatov.github.io`)

**Repo:** `shohrukh-akhmatov/shohrukh-akhmatov.github.io` · **Local folder:** `shohrukh-akhmatov.github.io` · **Primary language:** HTML + vanilla JS · **Status:** active

> The account-level GitHub Pages site: a marketing page for the two Shoh Labs apps, a support
> center, and the AdMob `app-ads.txt` that must live at the domain root. It owns no legal text
> itself — it links to the per-app legal sites (`ratetjapp`, `expira-legal`).

## At a glance

| | |
|---|---|
| Type | static marketing + support site (GitHub Pages user site) |
| Stack | two hand-written HTML pages, inline CSS, ~40 lines of vanilla JS each; no framework |
| Min platform | any modern browser; EN/RU toggle, no build |
| Published at | https://shohrukh-akhmatov.github.io/ |
| Build system | none — no `package.json`, no Jekyll config, no workflow, no tests |
| Entry point | `index.html` (landing) · `support/index.html` (support center) |
| Also served | `app-ads.txt` at the domain root (AdMob crawler) |
| Docs here | this file only — the repo has no `README.md` |
| Size | 12 files, ~837 KB, last commit 2026-09-10 (`07db102`) |

## 1. What it does

- Markets two apps — **Somoni** (RUB → TJS transfer rates) and **Expiron** (expiry tracker) —
  each with a download button and Privacy/Terms links to the right legal site.
- Hosts the bilingual (EN/RU) support center at `/support/`: per-app contact links, the same
  legal links, and the official channel list (Telegram, YouTube, X, Instagram, Threads, TikTok).
- Serves `app-ads.txt` (172 lines, first line `google.com, pub-8452373701298776, DIRECT, …`) at
  the domain root, which AdMob requires for the store listings that point here.
- The landing page has no legal documents of its own; it is a router, not a source of truth.

## 2. HTML inventory

| File | What it is |
|---|---|
| `index.html` | Shoh Labs landing: hero, two app cards (`index.html:121`), channels, support block, footer |
| `support/index.html` | Support center: contact email, channel chips, per-app support + legal links |
| `app-ads.txt` | Not HTML: AdMob seller list, must stay at the repo root |
| `assets/somoni-icon.png` | Icon used in the header/footer and by the Somoni card |
| `assets/expiron-icon.png` | Icon used by the Expiron card |
| `assets/*.svg` | Store badges (App Store ×5 locales, Google Play, RuStore) — **not referenced by any page here** |

## 3. Which app links where

| App | Download | Privacy | Terms |
|---|---|---|---|
| Somoni | https://shohrukh-akhmatov.github.io/ratetjapp/download/ | https://shohrukh-akhmatov.github.io/ratetjapp/en/privacy-en.html | https://shohrukh-akhmatov.github.io/ratetjapp/en/terms-en.html |
| Expiron | https://shohrukh-akhmatov.github.io/expira-legal/link.html | https://shohrukh-akhmatov.github.io/expira-legal/en/privacy.html | https://shohrukh-akhmatov.github.io/expira-legal/en/eula.html |

`support/index.html:140` holds the same four URLs in a `LEGAL` map and swaps them for the RU
variants when the visitor switches language (`ratetjapp/ru/…`, `expira-legal/ru/…`). The landing
page does the same with its own map at `index.html:220`, so both pages translate the legal target.

## 4. Layout & deployment

```
.
├── index.html              landing page (EN/RU via data-en / data-ru attributes)
├── app-ads.txt             AdMob seller list — root only, never move or rename
├── assets/                 two app icons + 7 store badge SVGs
├── support/index.html      support center, links back with "/" and "../assets/"
└── PROJECT_STRUCTURE.md    this file
```

- This repo is the **user site** for the account, so Pages serves it at
  `https://shohrukh-akhmatov.github.io/` from the repository root — there is no project path.
- No `CNAME` (no custom domain), no Jekyll config, no `.nojekyll`: Pages' default Jekyll pass
  serves the HTML unchanged. Nothing is generated, bundled or minified.
- Deploy = `git push` on `main`. Absolute links inside the pages (`/support/`, `/app-ads.txt`)
  assume the domain root, which is why this repo cannot be moved under a project path.
- Review locally with any static server, e.g. `python -m http.server 8000` in this folder, then
  open http://localhost:8000/ — opening the files from disk works too, since the JS only
  rewrites text and hrefs.

## 5. Editing by hand

- **Change app text** — every string is duplicated in `data-en`/`data-ru` attributes on the same
  element; edit both, or the toggle shows a stale translation.
- **Change a legal URL** — touch four places: the static EN href (`index.html:125`) plus the
  `LEGAL` map at `index.html:220`, and the static href (`support/index.html:102`) plus the map at
  `support/index.html:140`. The RU variants live only in the two maps.
- **Add an app** — copy an `<article class="app-card">` block in `index.html:121` and one in
  `support/index.html:97`, add an icon to `assets/`, and add its legal pair to both maps.
- **Language default** — `?lang=ru` wins, then `localStorage`, then the browser language via
  `/^ru(-|$)/`. The two pages use different storage keys — see section 7.
- **Footer year** — rendered by JS (`new Date().getFullYear()`), so the hard-coded `2026` is only
  a fallback.

## 6. Feature map — "where do I find X?"

| Feature / responsibility | Where | Notes |
|---|---|---|
| Hero + call to action | `index.html:108` | "Explore apps" anchors to `#apps` |
| App cards (Somoni, Expiron) | `index.html:118` | one `<article>` per app |
| Somoni download / legal links | `index.html:124` | points at `ratetjapp` |
| Expiron download / legal links | `index.html:133` | points at `expira-legal` |
| Channel grid | `index.html:141` | six cards, URLs inline |
| Support CTA | `index.html:190` | `/support/` + mailto |
| Footer links | `index.html:211` | `/support/`, `/app-ads.txt` |
| EN/RU toggling (landing) | `index.html:215` | rewrites `[data-en][data-ru]` and legal hrefs |
| Support contact + apps | `support/index.html:76` | hero, email, chips, app cards |
| Legal link map (landing) | `index.html:220` | EN + RU hrefs in one object |
| Legal link map (support) | `support/index.html:140` | same four pairs, separate copy |
| AdMob seller list | `app-ads.txt:1` | publisher line first, then resellers |

## 7. Gotchas

- **The seven badge SVGs in `assets/` are dead weight here.** No page in this repo references
  them; the live badges are loaded from `ratetjapp/assets/` and `expira-legal/assets/`. Either
  start using them or delete them, but do not assume editing one changes the app download pages.
- **`app-ads.txt` must stay at the root and keep its exact name.** AdMob fetches
  `https://shohrukh-akhmatov.github.io/app-ads.txt`; moving it into `support/` or renaming it
  silently breaks ad verification for both apps.
- **Legal URLs are duplicated in four places** (section 5). If `expira-legal` ever renames
  `link.html`, this site keeps sending users to a 404 from two files and two maps.
- **The language choice does not carry between the pages**: the landing page stores
  `shohlabs-site-lang`, the support center stores `shohlabs-support-lang`. Switching to RU at
  `/` and then opening `/support/` shows EN again (only `?lang=ru` bridges the two).
- Links inside `support/` start with `/` (site-absolute) while assets use `../assets/`
  (document-relative); mixing them is fine only because this repo is served from the domain root.
- A second copy of this landing page exists in the sibling `expiron` repo (`github-pages-root/`);
  the URLs in the apps point at this repo, so edits there do not go live.
- The Somoni **News** feed (`somoni-news`) is not linked from either page — nothing here tells a
  visitor that the apps have a news tab.

## 8. Related projects

- `ratetjapp` — Somoni download, privacy policy and terms; the real legal destination for app 1.
- `expira-legal` — Expiron download hub, privacy policy and EULA; legal destination for app 2.
- `somoni-news` — the in-app news feed; intentionally not marketed here.
- `exchangerate`, `somoni-android`, `expiron`, `expirionios` — the apps that ship these links.
