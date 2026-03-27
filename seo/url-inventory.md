# URL inventory — PSAI v1

Base URL for sitemap entries: **`https://postscarcity.ai`**

## Sitemap-backed routes (v1)

Static routes with approximate SEO weight from v1 sitemap (`priority` / `changefreq`):

| Path | Priority | Changefreq | Notes |
|------|----------|------------|--------|
| `/` | 1.0 | weekly | Default meta: see `copy/site-metadata.md` |
| `/tools` | 0.9 | weekly | Listing copy in `copy/tools.md` |
| `/services` | 0.9 | monthly | Anchor IDs: `#deploy` … `#support` |
| `/case-studies` | 0.9 | weekly | Tabs: Web / Video |
| `/learn` | 0.8 | weekly | Hub: `copy/learn-hub.md` |
| `/mission` | 0.7 | monthly | |
| `/values` | 0.7 | monthly | Eightfold Path values |
| `/contact` | 0.7 | monthly | |
| `/chris` | 0.6 | monthly | Founder page |
| `/learn/fundamentals` | 0.8 | weekly | Redirects to first article in v1 |
| `/learn/key-concepts` | 0.8 | weekly | Redirect pattern |
| `/learn/tools` | 0.8 | weekly | Redirect pattern |
| `/learn/practical-guides` | 0.8 | weekly | Redirect pattern |
| `/learn/best-practices` | 0.8 | weekly | Redirect pattern |
| `/privacy-policy` | 0.5 | yearly | |
| `/terms` | 0.5 | yearly | |

Dynamic sitemap entries:

- **`/learn/{category}/{slug}`** — one per MDX file under `learn-mdx/`
- **`/case-studies/{slug}`** — one per project in work/case study data (see `copy/case-studies.md`)

## Routes in v1 app but not listed in sitemap

| Path | SEO notes |
|------|-----------|
| `/work` | Same listing intent as case studies; **duplicate** of `/case-studies` |
| `/work/[project_title]` | **Duplicate** of `/case-studies/[slug]` — pick one canonical |
| `/design-system` | Internal UI preview; consider `noindex` in production |
| `/subculture` | Event landing; full metadata in v1 `subculture/layout.tsx` |
| `/sean` | **`noindex, nofollow`** in v1 — confidential proposal |

## Tool detail pages

`/tools/[slug]` for each tool slug: `ascii`, `forge`, `close`, `cover`, `recon`, `brief`, `relay`, `stock`, `quest`, `prism`, `audio`, `atlas`, `hipaa`, `pitch` (see `copy/tools.md`).
