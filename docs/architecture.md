# Architecture

## Overview

OVI is a production-grade portfolio and full-stack product built on **Next.js 16 (App Router)** and **React 19**. It is not a static résumé site: it ships a self-hosted analytics pipeline, a zero-dependency MDX blog, live GitHub and Google Search Console integrations, and viewport-gated WebGL scenes.

The system is organized into clear layers so content, presentation, and data access stay decoupled.

![OVI system architecture](../architecture/system-architecture.svg)

```
src/
├── app/                  # Routing & server entrypoints
│   ├── api/              # Route handlers (analytics, geoip, github, GSC)
│   ├── blog/             # MDX listing, [slug], RSS, OG images
│   ├── projects/         # Showcase + case-study pages
│   ├── analytics/        # Public visitor analytics + 3D globe
│   └── dashboard/        # GitHub + Search Console dashboard
├── components/           # Presentation
│   ├── sections/         # Page-level blocks (hero, works, skills, …)
│   ├── analytics/        # Charts, globe, dashboards
│   ├── projects/         # Carousel, 3D showcase, filters
│   ├── layout/           # Navbar, footer, theme, transitions
│   └── ui/               # Atomic primitives (shadcn / Base UI)
├── content/blog/         # Self-contained .mdx posts
├── lib/                  # Domain logic & data access
│   ├── data.ts           # Central portfolio schema
│   ├── blog.ts           # MDX discovery, order, reading time
│   ├── db.ts             # Neon Postgres analytics
│   ├── gsc.ts            # Hand-rolled GSC JWT client
│   └── utils.ts          # Shared helpers
└── public/               # Static assets (icons, project images, tech logos)
```

## Request & Render Model

- **App Router + Server Components** by default. Client components are used only where interactivity or browser APIs are required (trackers, charts, 3D, theme toggle, carousels).
- **Static generation** for blog posts and project detail pages via `generateStaticParams`.
- **Dynamic routes** for analytics and dashboard APIs; response caching is applied in-process where appropriate.
- **Standalone output** (`output: "standalone"`) for lean Docker images.

## Content Pipeline

### Blog (Content-as-Code)

1. Drop a numbered `.mdx` file into `src/content/blog/` (e.g. `29. my-post.mdx`).
2. `src/lib/blog.ts` discovers files, parses order prefix → slug, estimates reading time, and dynamic-imports metadata + default component.
3. Listing, sitemap, RSS (`/blog/rss.xml`), and per-post Open Graph images all consume the same discovery layer. No CMS or extra publish step.

### Projects & Skills

- Canonical data lives in `src/lib/data.ts` (`projects`, `practices`, `skills`, `education`, `achievements`, `testimonials`, `contactInfo`).
- UI components and route metadata read from this schema; updates do not require JSX changes in most cases.

## Analytics Subsystem

```
Browser
  │  useAnalyticsTracker (path, UA, sessionId)
  │  → GET /api/geoip  (Vercel headers → ipapi.co → ip-api.com)
  └→ POST /api/analytics
        │
        ▼
   Neon serverless Postgres (visitors table)
        │
        ▼
   GET /api/analytics  (+ ?view=logs)
        │  30s in-memory TTL cache
        ▼
   useServerAnalytics → charts, visitor globe, dashboard
```

- **IP filtering**: private/local and a configured owner prefix are ignored on write.
- **Geo**: prefers Vercel edge headers; falls back to external GeoIP with timeouts; normalizes country/city text.
- **Sessions**: client-generated `sessionId`; server aggregates bounce rate and average duration from per-session page counts and timestamps.
- **Web Vitals**: client-side `web-vitals` library + performance entries; displayed on the analytics page (not persisted to Neon in the current design).

## External Integrations

| Integration                       | Path                  | Notes                                                  |
| --------------------------------- | --------------------- | ------------------------------------------------------ |
| GitHub API                        | `/api/github`         | Profile + repos; optional `GITHUB_TOKEN`               |
| Google Search Console             | `/api/search-console` | RS256 service-account JWT in `lib/gsc.ts`; 1h cache    |
| Neon Postgres                     | `lib/db.ts`           | Optional; analytics no-ops without `NEON_DATABASE_URL` |
| Vercel Analytics / Speed Insights | Root layout           | Complementary to self-hosted pipeline                  |

## 3D / WebGL

- **Visitor globe** (`react-three-fiber` + drei): country markers sized by traffic share.
- **Project showcase**: Fibonacci-sphere layout of project/practice cards; camera-facing card highlighted each frame.
- Both are **viewport-gated**: mounted via dynamic import + intersection observer so visitors who never scroll to them do not pay for a WebGL context.

## SEO & Metadata

- Root and per-route `metadata` (canonical, Open Graph, Twitter).
- JSON-LD for `Person`, `WebSite`, `Blog`, `BlogPosting`, `SoftwareSourceCode`, `ItemList`, `BreadcrumbList`.
- Dynamic `sitemap.ts` and `robots.ts`.
- Auto OG images for blog posts and projects via `opengraph-image.tsx`.

## Security & Ops

- Security headers: `X-Frame-Options`, `X-Content-Type-Options`, `X-XSS-Protection`, `Referrer-Policy`, `Permissions-Policy`.
- Docker multi-stage build, non-root user, health checks, standalone Next output.
- Env-driven features: analytics and GSC degrade gracefully when secrets are absent.

## Technology Stack

| Layer     | Choice                                          |
| --------- | ----------------------------------------------- |
| Framework | Next.js 16.2, React 19                          |
| Styling   | Tailwind CSS 4, CSS variables, shadcn/Base UI   |
| 3D        | Three.js, @react-three/fiber, @react-three/drei |
| Charts    | Recharts                                        |
| Motion    | Framer Motion                                   |
| Content   | @next/mdx, remark-gfm, rehype-slug              |
| Data      | Neon serverless Postgres                        |
| Fonts     | Space Grotesk, IBM Plex Mono, Play              |
| Deploy    | Vercel (primary), Docker-ready for others       |

## Data Flow Summary

```
Content (data.ts, content/blog/*.mdx)
        │
        ▼
App Router (pages + generateMetadata / generateStaticParams)
        │
        ├── Server Components → HTML + JSON-LD
        └── Client islands → trackers, charts, WebGL, forms

API routes ←→ Neon / GitHub / GSC / GeoIP
```

This architecture prioritizes server-first rendering, content as code, optional paid dependencies, and progressive enhancement of interactive surfaces.
