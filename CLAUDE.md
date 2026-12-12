# CLAUDE.md

Personal website of Calogero Sanfilippo. Static site built with Hugo and the `hugo-coder` theme, deployed to GitHub Pages and served at **https://calogerosanfilippo.it** (`static/CNAME`).

## Commands

```bash
git submodule update --init --recursive   # theme is a submodule; required before first build
hugo server                               # local preview with drafts off; add -D for drafts
hugo build --gc --minify                  # production build into public/ (gitignored)
hugo new content posts/YYYY-MM-DD-<slug>.md
```

The theme compiles SCSS with `toCSS`, which uses **Dart Sass**: a `sass` binary must be on `PATH` (`brew install sass/sass/sass`). Without it the build fails with `Dart Sass not found`. CI installs it in `.github/workflows/hugo.yaml`.

There are no tests. A clean `hugo build` is the verification step: no errors, and no warnings beyond the theme's Dart Sass deprecations, which come from the submodule and cannot be fixed here.

## Layout

| Path | Purpose |
|------|---------|
| `hugo.toml` | Site config, menu, social links, sitemap cascade for thin tags |
| `content/posts/` | Release notes and announcements |
| `content/apps/`, `content/libs/`, `content/tools/` | One page per product; `_index.md` is the section landing page |
| `content/privacy/<app>.md`, `content/terms/<app>-terms.md` | App Store legal pages, linked from each app page |
| `content/app-ads.txt` | Served at `/app-ads.txt` for ad networks |
| `layouts/` | Site-level overrides of the theme (shortcodes, JSON-LD partial, `robots.txt`) |
| `assets/css/custom.css` | Site-level CSS, loaded through `customCSS` in `hugo.toml` |
| `static/doc/aral/<version>/` | Dokka-generated API docs, committed as build output |
| `layouts/home.llms.txt` | Template for `/llms.txt`, the site index for LLM agents, generated from product page front matter |
| `themes/hugo-coder/` | Git submodule — never edit; override in `layouts/` instead |

## Authorship

Calogero writes every post and page. The content is his.
- Do not write, draft, or rewrite prose unless explicitly asked.
- Mechanical fixes are fine when requested: typos, broken links, Markdown, front matter.
- Suggest any change to wording, tone, or claims in a reply. Do not apply it to the file.

## Content conventions

- Front matter is TOML (`+++`). `title` and `date` are single-quoted strings; `date` carries a timezone offset (`'2026-07-26T10:00:00+02:00'`).
- Posts: filename `YYYY-MM-DD-<slug>.md`, with `draft`, `title`, `description`, `slug` (filename without the date), `authors = ["Calogero Sanfilippo"]`, and `tags`. Optional: `images` (social preview, see below) and `toc = true` for long posts.
- Tags are lowercase and hyphenated (`kotlin-multiplatform`). Release posts include `release` plus the product name tag.
- Product pages use `summary` (not `description`).
  - Libs and tools follow the outline: logo, intro, *Why …?*, *The approach*, *Philosophy*, *Learn more*. altai and sfera are exceptions.
  - Apps follow the outline: icon, intro, *Screenshots*, one `###` section per feature, *Compatibility*, App Store badge, privacy and terms links. Discontinued apps (WorldSpinner) have no screenshots or badge.
- Product front matter feeds `/llms.txt`: `repository` (libs and tools), `mavenCoordinates` and `apiDocs` (aral), `appStoreURL` and `discontinued = true` (apps; the latter for apps removed from the App Store).
- Product front matter also feeds JSON-LD: `appStoreURL` (apps on the App Store, Italian storefront; also the badge link), `applicationCategory` (apps, a [Google-supported value](https://developers.google.com/search/docs/appearance/structured-data/software-app) matching the App Store genre) and `programmingLanguage` (libs and tools). Apps are assumed free; a paid app needs the `offers` block in `layouts/_partials/head/extensions.html` changed.
- `seoTitle` replaces `title` in the `<title>` element only (`layouts/single.html`); posts ignore it.
- Library names are lowercase in prose: aral, altai, swift-sgp4.
- `content/libs/swift-spg4.md` is misspelled but its URL is published and linked externally. Do not rename it without adding an alias.
- `markup.goldmark.renderer.unsafe = true`: raw HTML in Markdown is allowed.

## Shortcodes

- `{{< appStoreBadge "<app>" >}}` — App Store badge for `/apps/<app>`, linking to the `appStoreURL` in that page's front matter. Usable in posts too.
- `{{< figure-dynamic light-src=… dark-src=… alt=… width=… >}}` — image that swaps with `prefers-color-scheme`. Used for library logos and app icons that have a dark variant.

Images live in `static/images/` and are referenced with absolute paths (`/images/…`). Hugo does not process files in `static/`, so resize images before committing them to twice their display size: 400 px for the avatar, 700 px wide for logos (`sips --resampleWidth 700 <file>`), 500 px for app icons shown at 250 px. App icons made in Icon Composer are exported with `ictool` (inside `Icon Composer.app` in Xcode), `--rendition Default` and `Dark`.

Social previews are 1280×640 PNGs, set with `images = ['/images/<name>.png']` in front matter. They become the Open Graph and Twitter card image and, on posts, the JSON-LD `image`.

App screenshots are 500 px wide, shown at 250 px. Put them in `<div class="screenshots">` as `<img … width="250" height="…">`: the row keeps them side by side and shrinks them on phones.

## Things that must stay in sync

When adding or removing an app, library, or tool, update all of:
1. The product page under its section.
2. The section `_index.md` `description`, which names every product.
3. `content/about/index.md` if the product is mentioned there.

`/llms.txt` follows automatically from the product pages.

When publishing a new aral docs version: add `static/doc/aral/<version>/` and update `apiDocs` in the `content/libs/aral.md` front matter; the page body and `/llms.txt` both read it. Dokka's nested `older/` folders are disallowed in `layouts/robots.txt` to avoid ~1400 duplicate pages being crawled.

When adding a new content section, extend `layouts/_partials/head/extensions.html` so its pages get the right schema.org JSON-LD type.

## SEO decisions

- Tag pages used by two posts or fewer are excluded from `sitemap.xml` via the `[[cascade]]` path list in `hugo.toml`. When a tag crosses that threshold, add or remove it from the list.
- `/privacy/` and `/terms/` are excluded from `sitemap.xml` by a second `[[cascade]]` in `hugo.toml`. They exist for App Store review, not search.
- `enableGitInfo = true` derives `lastmod` from git history, so CI checks out with `fetch-depth: 0`. Shallow clones produce wrong sitemap dates.
- Old index URLs (`/app-index/`, `/libs-index/`, `/projects/…`) are preserved as `aliases`. Keep them when moving pages.

## Deployment

- `.github/workflows/hugo.yaml` builds and deploys on every push to `main`. It overrides `baseURL` with the Pages URL, so `baseURL` in `hugo.toml` only matters locally.
- The Umami analytics site ID is injected through the `HUGO_PARAMS_UMAMI_SITEID` env var from the `UMAMI_SITE_ID` secret. Leave `params.umami.siteID` empty in `hugo.toml`.
- `.github/workflows/indexnow.yaml` submits every sitemap URL to IndexNow after a successful deploy. Its key must match the file `static/8ee81a805215d0ad184c68b6ce5c0691.txt`.
- Do not delete the search engine verification files in `static/` (`BingSiteAuth.xml`, `google*.html`, the IndexNow key) or `static/CNAME`.
