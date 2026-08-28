# Mashfiq Rayhan Ovi — Portfolio

**Live:** [https://mashfiq-rayhan-ovi.vercel.app/](https://mashfiq-rayhan-ovi.vercel.app/)

Production-grade portfolio and full-stack product built with **Next.js 16**, **React 19**, and **Tailwind CSS 4**. It is more than a project grid: self-hosted analytics, a zero-dependency MDX blog, live GitHub and Search Console data, and viewport-gated WebGL experiences.

![OVI portfolio preview](./screenshots/thumbnail.png)

[![Next.js](https://img.shields.io/badge/Next.js-16.2.4-black?style=flat&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2.4-blue?style=flat&logo=react)](https://react.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-4.0-38bdf8?style=flat&logo=tailwind-css)](https://tailwindcss.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue?style=flat&logo=typescript)](https://www.typescriptlang.org/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=flat&logo=docker)](https://www.docker.com/)

---

## What It Is

- **Self-hosted analytics** — Neon Postgres tracks path, browser, OS, device, geo, sessions, and bounce rate; no third-party analytics SaaS as the source of truth.
- **3D visitor globe** — `react-three-fiber` globe of visitor countries, sized by share, mounted only when in view.
- **Fibonacci project showcase** — projects and practices on a rotating 3D ellipsoid with camera-facing highlight.
- **Google Search Console** — clicks, impressions, CTR, top queries via a hand-rolled RS256 service-account client.
- **MDX blog** — drop a `.mdx` file; listing, sitemap, RSS, and OG images update automatically.
- **Live GitHub stats** — repos, stars, followers from the GitHub API.

## Product Screens

![OVI portfolio home](./screenshots/web1.png)
![OVI project showcase](./screenshots/web2.png)
![OVI project detail](./screenshots/web3.png)
![OVI analytics dashboard](./screenshots/web6.png)
![OVI analytics view](./screenshots/web7.png)

_The screenshots cover the main portfolio, project, and analytics surfaces._

### More Screens

![OVI project experience](./screenshots/web4.png)
![OVI project detail experience](./screenshots/web5.png)

| Dashboard overview                                                                        | Dashboard detail                                                                        |
| ----------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| <img src="./screenshots/web6_dashboard_01.png" alt="OVI dashboard overview" width="100%"> | <img src="./screenshots/web6_dashboard_02.png" alt="OVI dashboard detail" width="100%"> |

| Analytics overview                                                                        | Analytics detail                                                                        |
| ----------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| <img src="./screenshots/web7_analytics_00.png" alt="OVI analytics overview" width="100%"> | <img src="./screenshots/web7_analytics_01.png" alt="OVI analytics detail" width="100%"> |

## System Architecture

![OVI system architecture](./architecture/system-architecture.svg)

_The diagram shows the server-rendered application, client islands, API routes, data integrations, and viewport-gated WebGL features._

## Highlights

| Outcome       | Detail                                                     |
| ------------- | ---------------------------------------------------------- |
| Performance   | Lighthouse Performance 62 → 89; median TTI ~3.2s → ~1.1s   |
| Cost          | ~$29/month analytics SaaS avoided                          |
| Image size    | Docker ~285MB → ~92MB (standalone multi-stage)             |
| API           | Analytics responses ~180ms → ~65ms with 30s cache          |
| SEO           | ~42% organic growth over 8 months; JSON-LD + sitemap + RSS |
| Accessibility | ~96% Lighthouse Accessibility                              |

---

## Stack

| Area      | Technology                                                 |
| --------- | ---------------------------------------------------------- |
| Framework | Next.js 16 (App Router), React 19                          |
| Language  | TypeScript                                                 |
| Styling   | Tailwind CSS 4, CSS variables, Base UI / shadcn primitives |
| 3D        | Three.js, @react-three/fiber, @react-three/drei            |
| Charts    | Recharts                                                   |
| Content   | @next/mdx, remark-gfm, rehype-slug                         |
| Data      | Neon serverless Postgres                                   |
| Deploy    | Vercel (primary), Docker standalone                        |

---

## Project Structure

```
src/
├── app/           # Routes, API handlers, metadata, sitemap, robots
├── components/    # Sections, analytics, projects, layout, UI
├── content/blog/  # MDX posts (NN. slug.mdx)
├── lib/           # data.ts, blog.ts, db.ts, gsc.ts, hooks, utils
└── public/        # Images, icons, technology logos
```

Content and portfolio schema live in `src/lib/data.ts` and `src/content/blog/`. UI reads from those sources so most updates do not require JSX changes.

---

## Local Development

```bash
npm install
npm run dev          # http://localhost:3001
npm run type-check
npm run lint
npm run test
npm run build
```

### Environment Variables

| Variable               | Required           | Purpose                           |
| ---------------------- | ------------------ | --------------------------------- |
| `NEXT_PUBLIC_SITE_URL` | No                 | Site URL (defaults for local)     |
| `NEON_DATABASE_URL`    | No                 | Analytics; no-op if unset         |
| `GITHUB_TOKEN`         | No                 | Higher rate limits for GitHub API |
| `GITHUB_USERNAME`      | For GitHub stats   | Username to query                 |
| `GSC_CLIENT_EMAIL`     | For Search Console | Service account email             |
| `GSC_PRIVATE_KEY`      | For Search Console | Private key (`\n`-escaped)        |

---

## Adding a Blog Post

Create `src/content/blog/NN. my-slug.mdx`:

```mdx
export const metadata = {
  title: "Post Title",
  project: "Project Name",
  description: "One-sentence SEO description.",
  date: "2026-07-07",
  tags: ["Next.js", "AI"],
  cover: "/uiux/projects/project-example.png",
};

## Heading

Content here.
```

Listing, sitemap, RSS, and Open Graph image pick it up on the next build. No other files need editing.

---

## Docker

```bash
npm run docker:build
npm run docker:run
# or
docker-compose up --build
```

Standalone output and multi-stage build keep the image small. Suitable for Railway, Fly.io, Cloud Run, Render, and similar platforms in addition to Vercel.

---

## Documentation

| Doc                                                    | Description                                      |
| ------------------------------------------------------ | ------------------------------------------------ |
| [architecture.md](./architecture.md)                   | Layers, data flow, analytics, SEO, stack         |
| [engineering-decisions.md](./engineering-decisions.md) | Why these technologies and patterns              |
| [challenges.md](./challenges.md)                       | Hard problems and solutions                      |
| [results.md](./results.md)                             | Measured performance, cost, and traffic outcomes |

---

## License

MIT © [Mashfiq Rayhan Ovi](https://github.com/mashfiq-rayhan)
