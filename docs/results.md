# Results

Measured outcomes from building and operating the portfolio as a full-stack product rather than a static site. Figures are taken from the project’s production documentation and engineering claims.

## Shipped Experience

![OVI portfolio home](../screenshots/web1.png)
![OVI analytics dashboard](../screenshots/web6.png)

[Watch the portfolio walkthrough on YouTube](https://www.youtube.com/watch?v=_XFKeOlZO1E&t=75s)

_These visuals document the shipped portfolio, analytics dashboard, and interactive flow behind the measured results._

## Performance

| Metric                     | Before / Baseline | After | Notes                                                              |
| -------------------------- | ----------------- | ----- | ------------------------------------------------------------------ |
| Lighthouse Performance     | 62                | 89    | Server Components + viewport-gated WebGL                           |
| Median Time-to-Interactive | ~3.2s             | ~1.1s | Same optimizations                                                 |
| API response (analytics)   | ~180ms            | ~65ms | 30s in-memory TTL cache; ~87% fewer Neon round-trips under refresh |
| Docker image size          | ~285MB            | ~92MB | Multi-stage + standalone output (~68% smaller)                     |

Additional practices that support these numbers:

- Zero layout shift via fixed aspect ratios and stable containers.
- `next/image` for format conversion and lazy loading.
- Critical CSS via Tailwind 4.
- 3D scenes only mount when scrolled into view.

## Cost

| Item           | Result                                                                                  |
| -------------- | --------------------------------------------------------------------------------------- |
| Analytics SaaS | ~$29/month avoided by self-hosted Neon pipeline                                         |
| Content ops    | ~22 hours/month saved vs traditional CMS workflow (~47 min/post → drop one `.mdx` file) |

Neon remains the only required data dependency for analytics; the rest of the site runs without it.

## Traffic & SEO

| Metric                   | Result                                |
| ------------------------ | ------------------------------------- |
| Organic traffic          | ~42% growth over 8 months             |
| Visitors                 | ~3,200 / month (self-hosted tracking) |
| Bounce rate              | ~38%                                  |
| Lighthouse Accessibility | ~96%                                  |

Drivers:

- JSON-LD (`Person`, `WebSite`, `Blog`, `BlogPosting`, `SoftwareSourceCode`, `ItemList`, `BreadcrumbList`).
- Auto-generated sitemap and RSS for every post and project route.
- Per-page metadata, canonical URLs, Open Graph, and Twitter cards.
- Generated OG images for blog posts and projects.

## Product Surface (Beyond a Static Portfolio)

What shipped as a working system:

1. **Self-hosted analytics** — path, browser, OS, device, geo, sessions, bounce; queryable in SQL; visualized on dashboard and 3D globe.
2. **3D visitor globe** — countries sized by traffic share; lazy-mounted.
3. **Fibonacci-sphere project showcase** — interactive 3D layout of work and practice projects.
4. **Google Search Console panel** — clicks, impressions, CTR, top queries via hand-rolled JWT client.
5. **Live GitHub stats** — repos, stars, followers from the GitHub API.
6. **Zero-dependency MDX blog** — listing, slug routes, RSS, sitemap, and OG images from a folder of files.

## Engineering Quality Indicators

- Type-safe TypeScript across app, lib, and components.
- Vitest coverage on portfolio schema and text utilities (required fields, unique slugs, URL validity, class merging, geo normalization).
- Security headers on all routes; Docker non-root and health checks.
- Graceful degradation when `NEON_DATABASE_URL`, `GITHUB_TOKEN`, or GSC credentials are absent.
- Production deploy on Vercel with Docker path documented for Railway, Fly.io, Cloud Run, and similar.

## Summary

The portfolio demonstrates that a personal site can double as a small production product: measurable gains in load performance and image size, material cost savings on analytics, organic growth from structured SEO, and interactive systems (globe, showcase, dashboards) that only cost resources when users engage with them.
