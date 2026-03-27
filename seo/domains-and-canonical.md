# Domains and canonical (v1 reference)

From `lib/site.config.ts` (v1):

- **`url`:** `https://postscarcity.ai`
- **`canonicalUrl`:** `https://psai.co` (documented as primary domain in config)

Homepage metadata base (`components/layout/HomepageMetadata.ts`):

- **`metadataBase`:** `https://postscarcity.ai`

When migrating, align:

1. One chosen **canonical host** for all `og:url`, `twitter` card URLs, and JSON-LD `url` fields.
2. HTTPS everywhere; avoid mixed `www` / non-`www` duplicates without redirects.
