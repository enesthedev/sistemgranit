<p align="center">
  <img src="public/sistem-granit.png" alt="Sistem Granit logo" width="160">
</p>

<h1 align="center">Sistem Granit</h1>

<p align="center">
  Website and content panel for sistemgranit.com, built with Payload CMS and Next.js.
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#tech-stack">Tech stack</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#scripts">Scripts</a> ·
  <a href="#project-structure">Project structure</a>
</p>

This repository holds the Sistem Granit website. The public site and the Payload admin panel run in one Next.js app, split by route group. Editors manage products, brands, projects and contact form submissions in the panel at `/panel`, which is in Turkish with English as a second language.

## Features

- **Public site** in Turkish: home page, products (`/urunler`), product detail pages, products by brand (`/urunler/kategori/[slug]`), brands (`/markalar`), projects (`/projeler`) with detail pages, about (`/hakkimizda`) and contact (`/iletisim`).
- **Admin panel** at `/panel`, with Turkish auth routes (`/panel/giris`, `/panel/sifremi-unuttum` and others). Old `/admin` links redirect to `/panel`.
- **Collections:** categories (brands), products, projects, media, contact submissions and users.
- **SEO:** `robots.ts`, `sitemap.ts` and generated Open Graph images. Canonical URLs, sitemap and JSON-LD use `NEXT_PUBLIC_SITE_URL`.
- **Media** stored in Vercel Blob and served through Payload (`/api/media/file/...`), with browser-side uploads to get past Vercel's 4.5 MB server limit.

## Tech stack

| Area | Choice |
|---|---|
| Framework | Next.js 16 (App Router), React 19 |
| CMS | Payload 3, Lexical rich-text editor |
| Database | Vercel Postgres (`@payloadcms/db-vercel-postgres`) |
| Media storage | Vercel Blob (`@payloadcms/storage-vercel-blob`) |
| Styling | Tailwind CSS v4 and shadcn/ui on the public site; the admin keeps its own SCSS |
| Tests | Vitest (integration), Playwright (e2e) |
| Package manager | bun |

## Getting started

Requirements: Node.js `^18.20.2 || >=20.9.0`, bun `>=1.0.0`, a Postgres database and a Vercel Blob token.

1. Install dependencies:

   ```bash
   bun install
   ```

2. Copy the example environment file and fill it in:

   ```bash
   cp .env.example .env
   ```

   | Variable | Purpose |
   |---|---|
   | `POSTGRES_URL` | Postgres connection string |
   | `PAYLOAD_SECRET` | Secret used by Payload |
   | `BLOB_READ_WRITE_TOKEN` | Vercel Blob token, needed for media uploads and for running the seed locally |
   | `NEXT_PUBLIC_SITE_URL` | Canonical origin for canonicals, sitemap and JSON-LD. Set it on preview deployments so they do not emit production URLs |

3. Start the dev server:

   ```bash
   bun dev
   ```

   The site runs at http://localhost:3000 and the admin panel at http://localhost:3000/panel. On first visit the panel asks you to create the first admin user.

4. Optional: load sample content.

   ```bash
   bun run seed:images   # procedural placeholder stone images into public/seed/
   bun run seed          # sample categories, products and projects (only if empty)
   bun run seed --force  # wipe content collections, then reseed
   ```

## Scripts

| Command | What it does |
|---|---|
| `bun dev` | Start the dev server |
| `bun run devsafe` | Delete `.next`, then start the dev server (use when the build cache is broken) |
| `bun run build` | Production build |
| `bun run start` | Serve the production build |
| `bun run lint` | Run ESLint |
| `bun run test` | Run integration tests, then e2e tests |
| `bun run test:int` | Vitest integration tests (`tests/int/`) |
| `bun run test:e2e` | Playwright e2e tests (`tests/e2e/`) |
| `bun run generate:types` | Regenerate `src/payload-types.ts` from the Payload config |
| `bun run generate:importmap` | Regenerate the admin import map |
| `bun run generate:favicon` | Build the favicons in `src/app/` from `public/sistem-granit.png` |
| `bun run import:products` | Import the real catalogue from brand photo folders under `public/internet sitesi için fotoğraflar/`. This wipes products, projects, categories, media and contact submissions first |
| `bun run payload` | Run the Payload CLI |

`bun scripts/normalize-brand-logo.mjs <input...> [--out <dir>]` trims a transparent brand logo and centres it on the shared 1600x480 card canvas.

After changing a collection, field or the config in `src/`, run `bun run generate:types`. After adding or removing admin components, run `bun run generate:importmap`.

## Project structure

```text
src/
  app/
    (frontend)/      public site (Tailwind + shadcn)
    (payload)/       Payload admin, REST and GraphQL routes
    actions/         server actions
    robots.ts, sitemap.ts
  collections/       Payload collections
  components/        UI, including shadcn components in components/ui/
  fields/, hooks/, lib/
  payload.config.ts  Payload configuration
scripts/             seed, import and image helper scripts
tests/               int/ (Vitest) and e2e/ (Playwright)
```
