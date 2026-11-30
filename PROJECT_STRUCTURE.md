# somoni-news

**Repo:** `shohrukh-akhmatov/somoni-news` · **Local folder:** `somoni-news` · **Primary language:** JSON + plain HTML/JS · **Status:** active

> Static news feed for the Somoni apps, published by GitHub Pages. Posts are hand-written
> JSON in Russian and Tajik; `index.html` previews the same feed in a browser. No build step,
> no framework, no server code: what is committed is what is served.

## At a glance

| | |
|---|---|
| Type | static site (data host + preview page) |
| Stack | hand-written JSON; one HTML file with inline CSS/JS; no bundler, no CSS file |
| Min platform | any browser; apps read the JSON with a plain HTTPS GET |
| Build system | none — no `package.json`, no Jekyll config, no workflow, no tests, no CI |
| Entry point | `index.json` (feed the apps read) · `index.html` (human preview) |
| Docs here | `README.md` (format, publishing, notifications), this file |
| Size | 10 files, ~154 KB, last commit 2026-10-21 (`462b91f`) |

## 1. What it does

- Serves the News tab of the Somoni apps: cards from `index.json` plus one full post per
  card, in Russian (`ru`) and Tajik (`tg`); the reader switches with the Рус / Тоҷ control.
- Special cards: `pinned: true` keeps a card on top; `link` opens an external https page
  (a Telegram channel, say) instead of an article.
- Hosts post pictures in `images/` (JPEG/PNG/WebP — no SVG, no HEIC).
- `index.html` renders the list and article bodies for review; `?lang=tg` starts in Tajik.

## 2. Repository layout

```
.
├── index.html                 RU/TG preview (inline CSS + JS)
├── index.json                 the feed: version, updated_at, articles[]
├── articles/                  5 posts, one <id>.json each (welcome + 4 migrants-*)
├── images/welcome.png         post pictures referenced from the JSON
├── .nojekyll                  empty marker: publish files as-is, skip Jekyll
├── README.md                  format spec, publishing and notification rules
└── PROJECT_STRUCTURE.md       this file
```

Everything sits at the repo root, which is the site root: `/somoni-news/index.json`, etc.

## 3. Architecture

No server code: publishing is a git push, Pages serves the tree, clients poll it.

```mermaid
flowchart LR
    A["admin or hand edit"] --> B["push to main"]
    B --> C["Pages: repo root"]
    C --> D["index.json"]
    C --> E["articles/*.json"]
    D --> F["app polls ~1/min, If-Modified-Since"]
    E --> G["app opens post on tap"]
```

- An unchanged `index.json` answers `304`, so idle polling is cheap; nothing is fetched while
  the News tab is closed (`README.md`, "When the app checks").
- A Supabase job outside this repo reads the live `index.json` every 30 minutes
  (09:08–22:08 Dushanbe) and sends one push per new `id`, in the reader's language.
  `"notify": false` and posts dated more than 3 days back go out silently.
- Nothing here sends notifications; no keys or tokens live in this repo. There are no
  dependencies to install, and nothing is vendored.

## 4. Data model

`index.json`: `version`, `updated_at`, `articles[]`; each entry has `id`, `published_at`
(UTC `YYYY-MM-DDTHH:MM:SSZ`), `title`/`summary`/`tag` as `{ "ru", "tg" }`, plus optional
`image`, `pinned`, `link`, `notify`.

`articles/<id>.json`: `id` (must equal the file name), `published_at`, `title`, optional
`image` and `source_url`, and `blocks[]` of `heading` / `paragraph` / `image` / `quote`.
Paragraphs and quotes accept inline Markdown (`**bold**`, `*italic*`, https links). Apps
skip unknown block types, so new ones are backward compatible. Live content: 6 cards
(5 articles + the pinned link card `telegram-migrant-toj`, no article file) and one image.

## 5. Build, preview, deploy

Nothing to install or build. Preview over a real HTTP origin (`file://` cannot `fetch()`,
section 7):

```
cd "D:\My Projects\somoni-news"
python -m http.server 8000
```

Open http://localhost:8000/ (`#welcome` opens a post); the local admin also serves this
folder at http://127.0.0.1:8770/site/index.html.

Deploy = `git push` on `main`. No CNAME, no custom domain, no build step to wait for: the
site and both clients show the change within 1–2 minutes.

## 6. Feature map — "where do I find X?"

| Feature / responsibility | Where | Notes |
|---|---|---|
| The feed the apps read | `index.json` | apps sort by `pinned`, then `published_at` |
| One full post | `articles/welcome.json` | same shape for every post |
| Article body rendering | `index.html:71` | maps heading/paragraph/quote/image blocks |
| Inline Markdown in text | `index.html:55` | bold, italic, https links only |
| Language switch (preview) | `index.html:45` | `?lang=tg` or the RU/TJ buttons |
| Pinned-first ordering | `index.html:85` | same rule the apps use |
| Link cards | `index.html:88` | https `link` wins over `#<id>` |
| Article routing | `index.html:67` | hash `#<id>`, regex-validated |
| Format spec / field list | `README.md` | "File format", "`index.json`", "`articles/<id>.json`" |

Common tasks:

- **Add a post by hand** — copy an article file, change `id`/`published_at`/text, add a
  matching entry at the top of `articles[]`, put pictures in `images/`, push.
- **Add a pinned or link card** — `index.json` only (`pinned`, `link`, `title`); no article file.
- **Fix a published post** — edit the JSON and push; no notification is re-sent.
- **Add a language** — out of scope: `UI` at `index.html:47` and both apps assume `ru`/`tg`.

## 7. Gotchas

- `.nojekyll` is an empty marker that disables Jekyll processing; keep it, or Pages may build
  the site instead of serving it verbatim.
- `id` is both the card key and the file name (`^[a-z0-9][a-z0-9_-]{0,119}$`). This site does
  not check that the two match; the admin panel does.
- A link card's `link` must start with `https://`. A missing article file for such a card is
  intended, not a broken post.
- Pictures must live under `images/` and be referenced repo-relative, without a leading slash,
  and not as SVG/HEIC — the apps cannot render those formats.
- The app keeps only the newest 30 feed entries and drops post bodies at the end of the day,
  so old posts are archive-only on the phone.
- Sibling `somoni-android` also fetches a migrant-calculator dataset (`calculator-data` JSON) from
  this site; that file does not exist here yet (see `MigrantCalculatorRoadmap.md` in that repo).
- The iOS rate app (`exchangerate`) has no reference to this feed today; only the Android
  Somoni app reads it. Pages branch/folder and HTTPS settings are GitHub UI state, not repo
  state; nothing in the clone records them (the repo's Settings page does).

## 8. Related projects

- `newsadmin` — local-only editor that commits into a clone of this repo and pushes it.
- `somoni-android` — Android reader; its `NewsApi` points at this site's root.
- `exchangerate` — iOS Somoni/rate app; the README's intended push target, no feed code yet.
- `shohrukh-akhmatov.github.io` — umbrella site; it does not link to this feed.
