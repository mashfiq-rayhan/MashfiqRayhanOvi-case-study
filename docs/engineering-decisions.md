# Engineering Decisions

This document records the main technical choices behind the portfolio and the reasons they were made.

## Framework & Runtime

### Next.js 16 App Router + React 19

**Decision:** Adopt the App Router with Server Components as the default, React 19 concurrent features, and TypeScript throughout.

**Rationale:**
- Server Components reduce client JS for marketing and content pages (hero, about, blog list, project details).
- `generateStaticParams` and static generation keep blog and project pages fast and cacheable.
- Metadata API, `sitemap.ts`, `robots.ts`, and file-based OG images fit SEO without a separate meta layer.
- React 19 and Next 16 align with current production practices; the codebase already targets these versions.

### Standalone Output

**Decision:** `output: "standalone"` in `next.config.ts`.

**Rationale:** Multi-stage Docker builds copy only the standalone server and required assets, cutting image size (documented ~285MB → ~92MB) and improving cold starts on Fly.io, Railway, Cloud Run, and similar hosts.

---

## Content & Data

### Content-as-Code Blog (MDX folder + custom discovery)

**Decision:** No CMS. Blog posts are `.mdx` files with an order prefix (`01. slug.mdx`). `lib/blog.ts` discovers files, derives slug/order, estimates reading time, and dynamic-imports metadata and component.

**Rationale:**
- Adding a post is one file drop; listing, sitemap, RSS, and OG images update automatically.
- Zero runtime dependency on a CMS or database for content.
- Full control over frontmatter shape and rendering via `mdx-components.tsx`.
- Trade-off: no visual editor; acceptable for an engineer-owned site with infrequent posts.

### Central Schema in `data.ts`

**Decision:** Projects, practices, skills, education, achievements, testimonials, and contact info live in one typed module.

**Rationale:**
- Single source of truth for UI, metadata keywords, JSON-LD, and tests.
- Content updates without hunting through JSX.
- Vitest suite asserts required fields, unique slugs, and URL validity.

---

## Analytics: Self-Hosted Neon vs SaaS

**Decision:** Custom visitor pipeline on Neon serverless Postgres instead of GA4 / Plausible / Fathom as the primary source of truth.

**Rationale:**
- Avoids ~$29/month SaaS cost while retaining path, browser, OS, device, geo, sessions, and bounce metrics.
- Full SQL access for ad-hoc queries and the 3D globe.
- `@neondatabase/serverless` fits Vercel/serverless (HTTP driver, no long-lived pool).
- Graceful no-op when `NEON_DATABASE_URL` is missing so local and preview deploys still run.

**Supporting decisions:**
- **30s in-memory TTL** on analytics GET responses to cut Neon round-trips under dashboard refresh.
- **Client session IDs** + server aggregation for bounce rate and avg duration.
- **IP ignore list** (localhost + owner prefix) to avoid self-polluting metrics.
- **GeoIP cascade:** Vercel headers → ipapi.co → ip-api.com with timeouts and text normalization.

Vercel Analytics and Speed Insights remain in the root layout as a lightweight complement, not a replacement.

---

## Google Search Console Without `googleapis`

**Decision:** Hand-rolled RS256 JWT + token exchange in `lib/gsc.ts` instead of the official Google client SDK.

**Rationale:**
- Smaller dependency surface and fewer transitive packages.
- Explicit control over cache (1 hour) and error handling.
- Sufficient for the narrow surface: search analytics query API only.
- Service account via `GSC_CLIENT_EMAIL` / `GSC_PRIVATE_KEY`; fails cleanly if unset.

---

## 3D & Performance

### Viewport-Gated WebGL

**Decision:** Globe and Fibonacci project showcase mount only when near the viewport (`next/dynamic` + intersection observer / section in-view).

**Rationale:** WebGL cost is paid only by users who scroll to those sections. Combined with Server Components elsewhere, this contributed to the measured improvement in TTI and Lighthouse performance.

### Fibonacci Sphere for Project Showcase

**Decision:** Golden-angle distribution on an ellipsoid; highlight the card nearest the camera each frame.

**Rationale:** Even spatial distribution without manual layout; visually distinctive “mission control” feel consistent with the rest of the UI language.

### Coarse Pointer & Reduced Motion

**Decision:** Slower float tick on coarse pointers; respect `prefers-reduced-motion` in the technologies graph and elsewhere.

**Rationale:** Battery and accessibility on mobile; avoid unnecessary animation for users who opt out.

---

## Styling & UI System

### Tailwind CSS 4 + CSS Variables + shadcn/Base UI

**Decision:** Tailwind 4 engine, design tokens via CSS variables (`--portfolio-*`), primitives from Base UI / shadcn patterns.

**Rationale:**
- Smaller, faster CSS pipeline with v4.
- Theme switching (dark/light) via `next-themes` and class strategy without fighting component libraries.
- Consistent atomic components (`Button`, `Card`, `Input`, etc.) while keeping the visual language custom (mono, primary purple, glass panels).

### Dual Theme + Font Toggle

**Decision:** Default dark theme; system preference supported; optional Play / mono-oriented font toggle.

**Rationale:** Developer-centric aesthetic (IBM Plex Mono + Space Grotesk) with a personal accent (Play). Font toggle is a progressive enhancement, not a core path.

---

## SEO

**Decision:** Per-route metadata, JSON-LD graphs, dynamic sitemap/RSS, and generated OG images for posts and projects.

**Rationale:** Organic growth (documented ~42% over eight months) depends on discoverability. Structured data and auto-updating feeds keep maintenance cost near zero as content grows.

---

## Security & Deployment

### Headers & Docker Hardening

**Decision:** Strict security headers on all routes; multi-stage Docker; non-root user; health checks.

**Rationale:** Portfolio still processes visitor IPs and optional secrets. Defense in depth is cheap at this scale and matches production expectations for any public full-stack app.

### Env-Optional Features

**Decision:** Analytics, GitHub rate limits, and GSC degrade without secrets rather than failing the whole app.

**Rationale:** Previews, open-source clones, and local dev work without private keys; production enables the full surface via env vars only.

---

## Testing

**Decision:** Vitest for pure units on `data.ts` and `utils.ts` (schema integrity, `cn`, `normalizeAnalyticsText`).

**Rationale:** High signal for content and text normalization bugs with minimal setup. UI and E2E are left to manual/Lighthouse checks at this stage.

---

## Summary of Trade-offs

| Choice              | Benefit                         | Cost / Trade-off                    |
|---------------------|---------------------------------|-------------------------------------|
| Self-hosted analytics | Cost control, ownership       | Build & maintain pipeline           |
| MDX folder blog     | Zero CMS ops                    | No non-dev authoring UI             |
| Hand-rolled GSC     | Small deps                      | No SDK convenience APIs             |
| Viewport-gated 3D   | Performance                     | Extra mount/unmount logic           |
| Standalone + Docker | Portable, small image           | Slightly more deploy config         |
| Server-first App Router | SEO, less JS               | Client islands still required for interactivity |

These decisions favor ownership, measurable performance, and low ongoing cost over convenience SaaS and heavy client frameworks.