<!-- PORTFOLIO:META:START
{
  "order": 2,
  "title": "rents.app",
  "subtitle": "Geospatial Rental & PG Discovery Platform",
  "timeframe": "November 2026",
  "span": "1x1",
  "previewType": "iframe",
  "liveUrl": "https://rents-app-main.vercel.app/",
  "skills": ["Full-Stack TypeScript", "Geospatial SQL (PostGIS)", "Interactive Mapping", "Auth & RBAC", "Serverless PostgreSQL"],
  "techStack": ["Next.js 15", "React 19", "PostgreSQL + PostGIS", "Prisma 7 (Neon)", "Mapbox GL JS", "Tailwind CSS v4"],
  "description": [
    { "label": "Problem", "text": "Renters searching for PGs, flats, and shared rooms face fragmented listings without accurate map-bounds filtering or direct owner-vs-broker transparency." },
    { "label": "Outcome", "text": "Engineered a full-stack Next.js App Router platform using PostGIS GIST spatial indexing and Mapbox GL JS for radius/bbox search, RBAC role switching, and a 4-step listing wizard." }
  ],
  "impactMetric": "PostGIS GIST radius & bbox spatial queries",
  "roleFit": "Full-Stack Engineer",
  "architectureFlow": ["Mapbox GL Client", "Next.js App Router API", "Prisma + Neon Adapter", "PostgreSQL + PostGIS"],
  "benchmarks": [
    { "label": "Spatial Queries", "value": "ST_DWithin & ST_Intersects (SRID 4326)" },
    { "label": "Spatial Index", "value": "GIST on geography(Point, 4326)" },
    { "label": "Auth & RBAC", "value": "NextAuth v5 JWT (USER / OWNER / BROKER)" }
  ],
  "schemaSnippet": "model Listing {\n  id           String       @id @default(cuid())\n  title        String\n  rent         Int\n  propertyType PropertyType\n  address      String\n  amenities    String[]     @default([])\n  images       String[]\n  userId       String\n}"
}
PORTFOLIO:META:END -->
# rents.app

> Full-stack geospatial rental platform for discovering and listing PGs, flats, and shared accommodations on an interactive map.

**Live Demo:** [rents-app-main.vercel.app](https://rents-app-main.vercel.app/)

## Overview

**rents.app** connects renters with property owners and brokers through interactive map-based discovery, multi-criteria filtering, and a guided property publishing workflow.

- **Geospatial-First Storage:** Stores coordinates as `geography(Point, 4326)` with a PostgreSQL GIST index rather than plain text addresses.
- **Unbiased Location Search:** Configures Mapbox Search Box with `proximity: "0,0"` so nationwide queries are not skewed by IP geolocation.
- **Transparent Role Separation:** Distinguishes `USER` (Renter), `OWNER` (Lender), and `BROKER` accounts with guarded Renter/Lender switching.

## Key Features

- **Interactive Mapbox Discovery:** Multi-style Mapbox GL JS map (`Dark`, `Streets`, `Satellite`, `Outdoors`) with custom GeoJSON teardrop markers and persistent view state.
- **Radius & Viewport Spatial Search:** `/api/listings/search` (`ST_DWithin` sorted by `ST_Distance`) and `/api/listings/bbox` (`ST_Intersects` with `ST_MakeEnvelope`).
- **Filtering & Deep Linking:** Filter by `PG`/`FLAT`/`SHARED`, monthly rent bounds, and `OWNER`/`BROKER` role with URL-synced `/search?listingId=...` history state.
- **4-Step Listing Wizard (`/list-property`):** Guided form with Mapbox `LocationPicker`, multi-image upload (`/api/upload` to `public/uploads`), and amenity selection.
- **Auth & Lender Dashboard (`/profile`):** NextAuth v5 credentials + JWT sessions, password updates, guarded role switching (`/api/user/switch-role`), and listing deletion.

## Tech Stack & Architecture

- **Frontend:** Next.js 15.4 (App Router), React 19, TypeScript 5, Tailwind CSS v4, Headless UI, Radix UI Slider, React Hook Form
- **Maps & Search:** Mapbox GL JS (`mapbox-gl`), Mapbox Search JS (`@mapbox/search-js-react`)
- **Backend & Auth:** Next.js Route Handlers, Zod v4, NextAuth v5 (`bcryptjs` + JWT)
- **Database & Infra:** PostgreSQL + PostGIS, Neon Serverless (`@prisma/adapter-neon`), Prisma 7, standalone `Dockerfile` (`node:22-alpine`)

```mermaid
flowchart LR
    Client["Next.js Client + Mapbox GL"] -->|Search / CRUD| API["App Router API + Zod"]
    API -->|JWT + DB Role Check| Auth["NextAuth v5"]
    API -->|Prisma + Raw Spatial SQL| DB["PrismaNeon Adapter"]
    DB -->|SSL| PG["PostgreSQL + PostGIS (GIST)"]
```

- **Hybrid ORM + Spatial SQL:** Standard user queries use typed Prisma Client calls (`src/lib/db.ts`), while spatial writes and queries run parameterized PostGIS SQL via `$queryRawUnsafe`.
- **Database-Verified RBAC:** Write endpoints (`POST /api/listings`, `/api/user/switch-role`) re-verify the user's `role` and active listing count directly against PostgreSQL.
- **Container-Ready Output:** Configured with `output: "standalone"` in `next.config.ts` and a 3-stage non-root `Dockerfile`.

## Run Locally

- **Prerequisites:** Node.js 22, npm, PostgreSQL with PostGIS (e.g., Neon), Mapbox access token

| Variable | Purpose |
| :--- | :--- |
| `DATABASE_URL` | PostgreSQL/Neon connection string with PostGIS enabled |
| `NEXT_PUBLIC_MAPBOX_TOKEN` | Public Mapbox token for map rendering and address search |
| `NEXT_PUBLIC_MAPBOX_STYLE` | Optional custom Mapbox style URL override |
| `AUTH_SECRET` | Signing secret for NextAuth v5 JWT sessions |
| `AUTH_URL` | Canonical app URL for auth callbacks (`http://localhost:3000`) |

```bash
git clone https://github.com/paarthjaiswal/rents.app-main.git
cd rents.app-main
npm install
cp .env.example .env
npx prisma generate
npx prisma migrate deploy
npm run dev
```
