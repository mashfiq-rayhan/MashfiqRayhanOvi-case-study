# Challenges

Technical and product challenges encountered while building the portfolio system, and how they were addressed.

## 1. Reliable Geolocation Under Multiple Runtimes

**Problem:** Visitor country/city must work on Vercel (edge headers available), other hosts, and localhost. External GeoIP APIs rate-limit, time out, or fail. Local and owner traffic must not pollute metrics.

**Approach:**
- Prefer Vercel `x-vercel-ip-country` / city / region headers when present.
- Map country codes to display names with a curated table; fall back to external APIs only for missing city.
- Cascade: Vercel → ipapi.co (timeout) → ip-api.com (timeout) → `"Unknown"`.
- Normalize all geo strings (`normalizeAnalyticsText`: trim, decode, collapse whitespace).
- Ignore localhost and a configured IP prefix on analytics POST so development and owner visits are excluded.

**Outcome:** Stable labels for the dashboard and 3D globe without a paid GeoIP vendor as a hard dependency.

---

## 2. WebGL Cost vs Visual Impact

**Problem:** A visitor globe and a rotating Fibonacci project showcase are strong differentiators but expensive. Mounting Three.js for every page load would hurt TTI and Lighthouse, especially on mobile.

**Approach:**
- Lazy-load 3D scenes with `next/dynamic` and mount only when the section is near the viewport (intersection observer / in-view flag).
- Technologies graph uses SVG + lightweight float animation with reduced motion and slower ticks on coarse pointers.
- Server Components for the rest of the page so the majority of the JS budget stays free until the user scrolls.

**Outcome:** Documented performance path (e.g. median TTI improvement) while keeping the interactive set pieces for users who reach them.

---

## 3. Analytics Accuracy Without a SaaS Product

**Problem:** Building session, bounce, and unique-visitor metrics from raw page hits is error-prone. Duplicates, bots, missing session IDs, and “Unknown” geo all distort charts.

**Approach:**
- Client generates a stable-enough `sessionId` per browser tab session; server groups by it for bounce rate (single-page sessions) and average duration.
- Distinct `session_id` for unique visitors; path/browser/OS/device stored per hit.
- Filter empty/`Unknown` values in aggregate queries for countries, cities, browsers, devices.
- 30-second in-memory cache on GET summary/logs to avoid stampeding Neon on dashboard refresh.
- Table init is idempotent (`CREATE TABLE IF NOT EXISTS` + `ADD COLUMN IF NOT EXISTS`) so cold deploys do not fail.

**Outcome:** Usable realtime dashboard and globe with full SQL ownership; known limits (session model is first-party and not cross-device).

---

## 4. Google Search Console Without Official SDK Weight

**Problem:** Pulling clicks, impressions, CTR, and top queries needs OAuth2 service-account JWT. The full `googleapis` package is heavy for a single query surface.

**Approach:**
- Implement RS256 JWT signing and token exchange in `lib/gsc.ts` using Node `crypto`.
- Cache access token until near expiry; cache full summary response for one hour (GSC data lags by days).
- Fail with clear 502 and message if env vars are missing so the rest of the site still works.

**Outcome:** Search performance panel on the dashboard with minimal dependencies and predictable failure modes.

---

## 5. Blog as Code Without Broken SEO or Manual Steps

**Problem:** Adding a post should update listing, RSS, sitemap, and OG image without a CMS or hand-edited indexes. File order vs publish date must stay independent.

**Approach:**
- Filename convention `NN. slug.mdx`; order prefix drives sort; remainder is the URL slug.
- `getAllPosts` / `getPost` dynamic-import MDX metadata and default export; reading time estimated from prose word count.
- `generateStaticParams` for all posts; RSS route and `sitemap.ts` consume the same discovery list.
- Dedicated `opengraph-image.tsx` per post using metadata title, description, and tags.

**Outcome:** One-file publish workflow; SEO surfaces stay in sync. Trade-off is engineering literacy required to author posts.

---

## 6. Docker Image Size and Cold Starts

**Problem:** Default Next.js Docker images are large; cold starts on small PaaS instances suffer.

**Approach:**
- `output: "standalone"` so the image only needs the standalone server tree.
- Multi-stage build; non-root user; health checks for orchestration platforms.
- Documented reduction (~285MB → ~92MB) and scripts for compose / manual run.

**Outcome:** Portable production artifact suitable for Railway, Fly.io, Cloud Run, and similar, alongside primary Vercel deploys.

---

## 7. Theme, Fonts, and Layout Stability

**Problem:** Dark/light themes, multiple font families, and decorative patterns risk layout shift and FOUC. 3D and glass panels must not break mobile layouts.

**Approach:**
- CSS variables for portfolio tokens; `next-themes` with class strategy and `suppressHydrationWarning` on `<html>`.
- Fonts loaded via `next/font` with defined variables; optional Play font with `display: "optional"`.
- Rigid aspect ratios and sizes for hero/about images; carousel and grids designed mobile-first.
- Showcase and technologies sections hidden or simplified on small breakpoints where interaction is poor.

**Outcome:** High accessibility Lighthouse score and consistent visual system across themes without major CLS.

---

## 8. Dependency and Version Surface

**Problem:** Next 16 / React 19 / Tailwind 4 / MDX stack is bleeding-edge; training data and docs can lag. Agent rules explicitly warn that this is not “classic” Next.js.

**Approach:**
- Pin versions in `package.json`; prefer documented App Router and RSC patterns.
- Keep integrations thin (Neon HTTP driver, minimal GSC client, no heavy CMS).
- Unit tests on pure data and utils to catch regressions independent of framework churn.

**Outcome:** A coherent modern stack with intentional limits on how much third-party “magic” is pulled in.

---

## Open / Accepted Limitations

- Analytics sessions are not cross-device or cross-browser; uniqueness is approximate.
- GeoIP external fallbacks can still return incomplete city data; “Unknown” is an accepted residual.
- Blog authoring has no WYSIWYG or draft workflow.
- GSC and GitHub features require secrets; without them, panels show empty or error states by design.
- Web Vitals are client-side only in the current design (not persisted to Neon).

These constraints were accepted to keep cost, complexity, and ownership aligned with a single-maintainer production portfolio.