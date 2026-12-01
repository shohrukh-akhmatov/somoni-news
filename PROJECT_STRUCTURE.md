# somoni-news

**Repo:** `shohrukh-akhmatov/somoni-news` · **Local folder:** `somoni-news` · **Primary language:** JSON + plain HTML/JS · **Status:** active

> Static data host for the Somoni apps: the RU/TG news feed (`index.json`, `articles/`, `images/`)
> and the migrant-payment calculator dataset (`calculator-data.json`), served by GitHub Pages.
> No build step, no framework, no server code: what is committed is what is served.

## At a glance

| | |
|---|---|
| Type | static site (news feed + calculator dataset host + news preview page) |
| Stack | hand-written JSON; one HTML file with inline CSS/JS; no bundler, no CSS file |
| Min platform | any browser; apps read the JSON with a plain HTTPS GET |
| Build system | none — no `package.json`, no Jekyll config, no workflow, no tests, no CI |
| Entry point | `index.json` (news) · `calculator-data.json` (calculator) · `index.html` (preview) |
| Docs here | `README.md` (both formats, publishing, notifications), this file |
| Size | 24 files, ~438 KB; last commit 2026-12-01 (`5b7e628`) |

## 1. What it does

- Serves the News tab: cards from `index.json` plus one post per card under `articles/`, in Russian
  and Tajik, with pinned cards and `link` cards (the Telegram channel).
- Serves the Migrant Payment Calculator tab of the iOS and Android apps: per-year federal
  constants, 89 RF subjects with 2026/2027 coefficients, legal notices and reference state fees.
- Hosts post pictures in `images/` (JPEG/PNG/WebP — no SVG, no HEIC).
- `index.html` previews the **news only**; the calculator dataset has no browser preview (section 8).

## 2. Repository layout

```
.
├── index.html                 news preview (inline CSS + JS); no calculator UI
├── index.json                 15 feed cards: version, updated_at, articles[]
├── articles/                  14 posts, one <id>.json each (welcome, 4 migrants-*, 9 news-*)
├── calculator-data.json       calculator dataset, 3,154 lines (~78 KB)
├── images/                    4 pictures: welcome.png + 3 generated news-*.webp
├── .nojekyll                  empty marker: publish files as-is, skip Jekyll
├── README.md                  news format, calculator format, publishing, notifications
└── PROJECT_STRUCTURE.md       this file
```

## 3. Architecture

```mermaid
flowchart LR
    A["admin or hand edit"] --> B["push to main"]
    B --> C["Pages: repo root"]
    C --> D["index.json + articles/"]
    C --> E["calculator-data.json"]
    D --> F["news tab polls ~1/min"]
    E --> G["calculator tab reads on open"]
```

- News: an unchanged `index.json` answers `304`; nothing is fetched while the tab is closed
  (`README.md`, "When the app checks"). A Supabase job outside this repo reads the live feed every
  30 min (09:08–22:08 Dushanbe) and pushes once per new `id`; `"notify": false` and posts older than
  3 days stay silent.
- Calculator: apps fetch `calculator-data.json` and cache it; `defaultYear` and `selectableYears`
  decide which years the in-app picker offers.

## 4. News data format

`index.json`: `version`, `updated_at`, `articles[]` — each entry has `id`, `published_at` (UTC
`YYYY-MM-DDTHH:MM:SSZ`), `title`/`summary`/`tag` as `{ "ru", "tg" }`, plus optional `image`,
`pinned`, `link`, `notify`. `articles/<id>.json`: `id` (= file name), `published_at`, `title`,
optional `image`/`source_url`, `blocks[]` of `heading` / `paragraph` / `image` / `quote`; text
accepts inline Markdown, and apps skip unknown block types.

## 5. Calculator dataset

Top level: `version: 1`, `defaultYear: 2027`, `selectableYears` `[2026, 2027]`
(`calculator-data.json:4`), `updatedAt` `2026-11-28T17:30:00Z`, `lastUpdated` `2026-11-28`, then:

- `federal` (`calculator-data.json:10`) — per year `2026`/`2027`: `deflator` (2.842 / 3.006),
  `baseRates { ooo, ip, personal }` (1200/1200/1700 in 2027), legacy `baseOrg`/`basePerson`,
  `dependentRate` (0 → 0.5 = +50 % per child), `pmRf` (18,939 / 20,227).
- `legal` (`calculator-data.json:36`) — optional `banner`, `deadlineMemoTitle`,
  `deadlineMemoBullets[]`, `disclaimer`, each localized `{ ru, tg }`; `banner` is `null` today.
- `fees` (`calculator-data.json:65`) — 14 state fees (`id`, `group`, `name { ru, tg }`, `price`,
  `law`, optional `freeInAmina`).
- `regions` (85, `calculator-data.json:209`) + `newRegions` (4, `calculator-data.json:3024`; codes
  90, 93, 94, 95, all `specialPatentRegime: true`): `code`, `name { ru, tg }`, `aliases`, `popular`,
  `k2026`, `k2027`, `k2027Status`, `pm2026`, `pm2027`, `pm2027Confirmed`, `kPm2027`, `amina`, and a
  `years` map (example at `calculator-data.json:3006`) with `k`, optional `kCompany`/`kPersonal`,
  `status`, `pm`, `pmConfirmed`, `kPm`.

22 regions are `approved`, 2 `draft`, 65 `pending`; `kPersonal` is set only for Moscow (`77`) and
Moscow Oblast (`50`), both `3.0528`; `kCompany` is accepted by the schema but unused.

## 6. Build, preview, deploy

Nothing to install or build; preview over HTTP (`file://` cannot `fetch()`):

```
cd "D:\My Projects\somoni-news"
python -m http.server 8000
```

Open http://localhost:8000/ (`#welcome` opens a post); the local admin also serves this folder at
http://127.0.0.1:8770/site/index.html. Deploy = `git push` on `main` — no `CNAME`, no custom domain,
no build step; Pages and both clients follow within 1–2 minutes.

## 7. Feature map — "where do I find X?"

| Feature / responsibility | Where | Notes |
|---|---|---|
| Feed the apps read | `index.json` | 15 cards; apps sort by `pinned`, then date |
| Calculator dataset | `calculator-data.json` | read by both apps; schema in section 5 |
| Legal notices + memo | `calculator-data.json:36` | RU/TG, editable without app releases |
| Regions + per-year overrides | `calculator-data.json:209` | `years` map holds `kCompany`/`kPersonal` |
| News preview rendering | `index.html:71` | heading/paragraph/quote/image blocks |
| Pinned-first / link cards | `index.html:85` | https `link` wins over `#<id>` |
| Both file formats | `README.md` | "File format", then the two schema sections |

## 8. Ownership, validation, gotchas
- **Shared ownership**: `calculator-data.json` is byte-identical to the Android app's bundled
  `calculator-data.json` asset (SHA-256 `7621A7C7…84DA`). Edit here, then copy it into that asset;
  drift means two different quotes for the same region.
- **Validation lives in the admin, not here**: `calculator_json_problem` checks dates, `deflator`
  0.1–50, base rates 100–100000, `dependentRate` 0–5, `pmRf` 1000–500000, `selectableYears`
  2020–2100, unique codes, `approved`/`draft` needing a coefficient, `k` 0.1–50, `sourceUrl` https.
- `k2026` may be `null` only for `newRegions` or when `specialPatentRegime: true`; the admin rejects
  any other empty one. The 65 `pending` regions have `k2027: null` and fall back to 2026.
- `legal.banner` is `null` (no banner); set `{ ru, tg }` to show one. Keep `updatedAt` a full UTC
  timestamp and `lastUpdated` `YYYY-MM-DD`.
- `index.html` never mentions the calculator, so a bad coefficient shows up only in an app or in the
  admin's own preview card — there is no web view to check the maths.
- `.nojekyll` is an empty marker that disables Jekyll; keep it. Pictures must be repo-relative and
  not SVG/HEIC; link cards need `https://` and no article file.
- Sibling `somoni-android` reads the feed (`NewsApi`) and the calculator (`MigrantCalculatorApi`);
  `exchangerate` (iOS) has no feed code in this tree.

## 9. Related projects

- `newsadmin` — local-only editor for both the news files and the calculator dataset.
- `somoni-android` — Android reader; bundles the byte-identical calculator asset.
- `exchangerate` — iOS Somoni/rate app; the README's push target, no feed code yet.
- `shohrukh-akhmatov.github.io` — umbrella site; it does not link to this feed or dataset.
