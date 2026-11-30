<!-- PORTFOLIO:META:START
{
  "order": 2,
  "title": "rents.app",
  "subtitle": "Geospatial Rental & PG Discovery Platform",
  "timeframe": "November 2026",
  "span": "1x1",
  "previewType": "image",
  "liveUrl": "https://rents-app-main.vercel.app/",
  "skills": ["Full-Stack TypeScript", "Geospatial SQL (PostGIS)", "Interactive Mapping", "Auth & RBAC", "Serverless PostgreSQL"],
  "techStack": ["Next.js 15", "React 19", "PostgreSQL + PostGIS", "Prisma 7 (Neon)", "Mapbox GL JS", "Tailwind CSS v4"],
  "problem": "Renters searching for PGs, flats, and shared accommodations face fragmented listings without accurate map-bounds filtering or direct owner-vs-broker transparency.",
  "outcome": "Engineered a full-stack geospatial rental platform with Next.js App Router, PostGIS spatial indexing (GIST), and Mapbox GL JS. Supports radius and bounding-box property queries, role-based lender/renter workflows, and a multi-step listing wizard.",
  "impactMetric": "PostGIS GIST radius & bbox spatial queries",
  "roleFit": "Full-Stack Engineer",
  "architectureFlow": ["Mapbox GL Client", "Next.js App Router API", "Prisma + Neon Adapter", "PostgreSQL + PostGIS"],
  "benchmarks": [
    { "label": "Spatial Queries", "value": "ST_DWithin & ST_Intersects (SRID 4326)" },
    { "label": "Spatial Index", "value": "GIST on geography(Point, 4326)" },
    { "label": "Auth & RBAC", "value": "NextAuth v5 JWT (USER / OWNER / BROKER)" }
  ],
  "schemaSnippet": "model Listing {\n  id           String       @id @default(cuid())\n  title        String\n  description  String\n  rent         Int\n  propertyType PropertyType\n  address      String\n  amenities    String[]     @default([])\n  images       String[]\n  userId       String\n  user         User         @relation(fields: [userId], references: [id])\n}"
}
PORTFOLIO:META:END -->
# rents.app

> A full-stack geospatial rental platform for discovering and listing PGs, flats, and shared accommodations on an interactive map.

**Live Demo:** [rents-app-main.vercel.app](https://rents-app-main.vercel.app/)

![Next.js 15](https://img.shields.io/badge/Next.js-15.4-black?logo=next.js)
![React 19](https://img.shields.io/badge/React-19.1-149ECA?logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript)
![PostgreSQL PostGIS](https://img.shields.io/badge/PostgreSQL-PostGIS-336791?logo=postgresql)
![Prisma 7](https://img.shields.io/badge/Prisma-7.4-2D3748?logo=prisma)
![Mapbox GL JS](https://img.shields.io/badge/Mapbox_GL_JS-3.14-000000?logo=mapbox)

## About the Project

**rents.app** is a full-stack rental discovery and property listing web application built with the Next.js App Router, PostgreSQL with PostGIS, Prisma, and Mapbox GL JS. It serves both **renters** looking for Paying Guest (PG) accommodations, flats, and shared spaces, and **lenders** (property owners and brokers) who want to publish and manage geo-located listings.

Users can explore properties on a multi-style interactive map, filter by budget, property type (`PG`, `FLAT`, `SHARED`), and lister role (`OWNER` or `BROKER`), inspect listing details with deep-linked URLs, and switch between Renter (`USER`) and Lender (`OWNER`) roles directly from their profile.

![rents.app homepage UI prototype](rents.app_prototype.png)

## The Problem & Why I Built It

Finding rental housing—especially PGs and shared rooms—often involves sifting through stale, text-only classifieds with vague neighborhood descriptions and unclear broker involvement.

To solve this, **rents.app** treats location as a first-class database primitive rather than a plain text field:
- Property coordinates are stored as `geography(Point, 4326)` in PostgreSQL with a **GIST spatial index**, enabling fast radius (`ST_DWithin`) and map-viewport bounding-box (`ST_Intersects` + `ST_MakeEnvelope`) queries.
- Mapbox Search Box is configured with neutral proximity (`0,0`) so nationwide city searches are not overridden by the user's IP location.
- Role-based access control (`USER`, `OWNER`, `BROKER`) separates browsing from publishing while letting individual owners toggle between Renter and Lender modes safely.

## Key Features

- **Interactive Mapbox Discovery:** Multi-layer Mapbox GL JS map (`Dark`, `Streets`, `Satellite`, `Outdoors`) with custom GeoJSON teardrop markers, selected-listing glow states, and persistent style/view preferences.
- **Geospatial Search APIs:**
  - Radius search (`/api/listings/search`) ordered by `ST_Distance` using PostGIS `ST_DWithin`.
  - Viewport bounding-box search (`/api/listings/bbox`) using `ST_Intersects` and `ST_MakeEnvelope`.
- **Multi-Criteria Filtering & Deep Linking:** Filter by property type (`PG`, `FLAT`, `SHARED`), monthly rent range, and lister type (`OWNER`, `BROKER`), with URL-synchronized listing selection (`/search?listingId=...`) supporting browser back/forward navigation.
- **4-Step Property Listing Wizard (`/list-property`):** Guided workflow for Basic Info, interactive Mapbox `LocationPicker`, photo uploads (`/api/upload` supporting JPEG, PNG, WEBP, AVIF, GIF) & amenities selection, and Review & Publish.
- **Authentication & Role Management:** Credentials-based authentication via NextAuth v5 (`bcryptjs` password hashing + JWT sessions), profile editing, password updates, and guarded Renter ↔ Lender role switching (`/api/user/switch-role` prevents switching to Renter while active listings exist).
- **Lender Dashboard (`/profile`):** View, inspect, and delete owned listings (`/api/listings/mine`, `DELETE /api/listings/[id]`).

## Tech Stack

- **Frontend:** Next.js 15.4 (App Router), React 19, TypeScript 5, Tailwind CSS v4, Headless UI, Radix UI Slider, React Hook Form
- **Maps & Geocoding:** Mapbox GL JS (`mapbox-gl`), Mapbox Search JS (`@mapbox/search-js-react`)
- **Backend & Validation:** Next.js Route Handlers, Zod v4, NextAuth v5 (`next-auth` beta) with JWT strategy
- **Database & ORM:** PostgreSQL with PostGIS extension, Neon Serverless driver (`@neondatabase/serverless`), Prisma 7 (`@prisma/adapter-neon`, custom generated client in `src/generated/prisma`)
- **Tooling & Deployment:** ESLint 9, `tsx` + `@faker-js/faker` for seeding, multi-stage `Dockerfile` (`output: "standalone"`)

## Architecture

```mermaid
flowchart LR
    Client["Next.js Client (Mapbox GL + Search UI)"] -->|REST / Query Params| API["Next.js App Router API"]
    API -->|JWT Session Check| Auth["NextAuth v5 + bcryptjs"]
    API -->|Zod Validation| Val["Zod Schemas"]
    API -->|Prisma Client + Raw Spatial SQL| DB["PrismaNeon Adapter"]
    DB -->|SSL / Serverless| PG["PostgreSQL + PostGIS (GIST Index)"]
    Client -->|Local Image Upload| Upload["/api/upload -> public/uploads"]
```

- **Hybrid Prisma + PostGIS Spatial Layer:** Standard CRUD and user management use typed Prisma Client queries (`src/lib/db.ts`), while spatial inserts and geospatial reads (`ST_DWithin`, `ST_Intersects`, `ST_Distance`, `ST_X`/`ST_Y`) execute parameterized SQL via `$queryRawUnsafe` against the `geography(Point, 4326)` column defined in `prisma/migrations/0001_init/migration.sql`.
- **Stateless JWT Auth with DB Role Verification:** NextAuth v5 issues JWT sessions containing `id` and `role`, while sensitive write routes (such as `POST /api/listings` and `POST /api/user/switch-role`) re-verify the user's current role directly against PostgreSQL.
- **Standalone Container Build:** `next.config.ts` sets `output: "standalone"`, paired with a 3-stage `Dockerfile` (`deps` → `builder` → `runner`) running as a non-root `nextjs` user.

### Project Structure

```text
├── prisma/
│   ├── migrations/0001_init/   # PostGIS extension, tables, and GIST spatial index
│   ├── schema.prisma           # User & Listing models, Role & PropertyType enums
│   └── seed.sql                # SQL seed data
├── scripts/
│   └── seed-faker.ts           # Faker script to generate 1,000 geo-located listings
├── src/
│   ├── app/
│   │   ├── api/                # Auth, listings (search, bbox, mine, [id]), upload, user
│   │   ├── list-property/      # 4-step property creation wizard
│   │   ├── login/ & signup/    # Authentication pages
│   │   ├── profile/            # Profile settings, role switch, and my listings
│   │   ├── search/             # Split-screen map + sidebar + listing detail view
│   │   └── page.tsx            # Full-screen Mapbox hero landing page
│   ├── components/             # Mapbox map, location picker, search modal/sidebar, cards
│   ├── hooks/                  # Geolocation hook (use-user-location)
│   ├── lib/                    # Prisma Neon singleton, NextAuth config, Mapbox & Zod helpers
│   └── types/                  # Shared TypeScript interfaces and NextAuth module augmentation
├── Dockerfile                  # Production standalone container build
├── next.config.ts              # Standalone output configuration
└── prisma.config.ts            # Prisma 7 datasource & migrations config
```

## Getting Started (Run Locally)

### Prerequisites

- **Node.js 22** (specified in `.nvmrc` and `Dockerfile`) and **npm**
- **PostgreSQL** with the **PostGIS** extension enabled (e.g., [Neon](https://neon.tech/) or local Postgres + PostGIS)
- **Mapbox Access Token** for map rendering and address search

### Environment Variables

Copy `.env.example` to `.env` and populate the required values:

| Variable | Required | Description |
| :--- | :--- | :--- |
| `DATABASE_URL` | Yes | PostgreSQL connection string (Neon SSL URI) used by Prisma and `@prisma/adapter-neon` |
| `NEXT_PUBLIC_MAPBOX_TOKEN` | Yes | Public Mapbox token for `mapbox-gl` and `@mapbox/search-js-react` |
| `NEXT_PUBLIC_MAPBOX_STYLE` | No | Optional custom Mapbox style URL overriding the default map styles |
| `AUTH_SECRET` | Yes | Secret key used by NextAuth v5 to sign JWT sessions |
| `AUTH_URL` | Yes | Canonical app URL for NextAuth callbacks (e.g., `http://localhost:3000`) |

### Installation & Run

1. **Clone the repository and install dependencies:**
   ```bash
   git clone https://github.com/paarthjaiswal/rents.app-main.git
   cd rents.app-main
   npm install
   ```

2. **Configure environment variables:**
   ```bash
   cp .env.example .env
   ```
   Fill in `DATABASE_URL`, `NEXT_PUBLIC_MAPBOX_TOKEN`, `AUTH_SECRET`, and `AUTH_URL` in `.env`.

3. **Generate Prisma Client and apply database migrations:**
   ```bash
   npx prisma generate
   npx prisma migrate deploy
   ```

4. **(Optional) Seed sample listings:**
   Ensure an owner user exists (see `OWNER_ID` in `scripts/seed-faker.ts`), then run:
   ```bash
   npx tsx scripts/seed-faker.ts
   ```

5. **Start the development server:**
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser.

6. **Production build (or Docker):**
   ```bash
   npm run build
   npm run start
   ```
   Or build and run via Docker:
   ```bash
   docker build -t rents-app .
   docker run -p 3000:3000 --env-file .env rents-app
   ```
