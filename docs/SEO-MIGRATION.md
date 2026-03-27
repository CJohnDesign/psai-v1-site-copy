# SEO migration checklist (PSAI v1 → new site)

Use this when rebuilding so indexed URLs and intent stay aligned with what search engines already know.

## 1. Keep URL paths stable where possible

The v1 **XML sitemap** (`/sitemap.xml`) is built from `app/sitemap.xml/route.ts`. Prefer **identical paths** for high-value routes:

- `/`, `/tools`, `/tools/[slug]`, `/services`, `/case-studies`, `/case-studies/[slug]`
- `/learn`, `/learn/[category]`, `/learn/[category]/[slug]`
- `/mission`, `/values`, `/contact`, `/chris`
- `/privacy-policy`, `/terms`

If you rename a path, add a **301 redirect** from the old URL to the new one (do not rely on client-side navigation only).

## 2. Resolve duplicate portfolio URLs (important)

v1 exposes the same project pages under two patterns:

- **Canonical in sitemap:** `/case-studies/[slug]`
- **Legacy/alternate:** `/work/[project_title]` (same underlying data)

For the new site, pick **one** canonical pattern and 301 the other to it, or set a single canonical link on the duplicate. Avoid letting both return 200 with identical content long term.

## 3. Domains and canonical tags

v1 `site.config` lists both `https://postscarcity.ai` and `https://psai.co` as canonical-related. Decide a **single primary hostname** for:

- `rel="canonical"` on every page
- `metadataBase` / Open Graph URLs
- internal links in sitemap

Use 301s from the secondary domain to the primary if both stay live.

## 4. Metadata parity

For each URL in `seo/url-inventory.md`, preserve:

- **Title** (unique per page; v1 uses `| PostScarcity AI` suffix on many pages)
- **Meta description** (match or improve; avoid removing primary keywords without a plan)
- **Indexability** (`/sean` was **noindex** in v1 — keep sensitive pages out of the index)

## 5. Learn articles

Article bodies live in `learn-mdx/**/*.mdx`. Preserve:

- URL shape: `/learn/{category}/{slug}`
- Frontmatter titles and descriptions (used in listings and metadata)

## 6. Large indexable assets

Event/campaign pages (e.g. `/subculture`) had dedicated titles, descriptions, and OG images — keep or redirect explicitly.

## 7. Verification and analytics

v1 homepage metadata included Google Search Console **verification** and OG/Twitter fields. Re-apply verification on the new property if URLs or domains change.

## 8. `llm.txt` and AI crawlers

v1 served `/.well-known/llm.txt` with brand and service summaries. If you keep this file, update paths to match the new IA; if you remove it, expect AI overview sources to drift.
