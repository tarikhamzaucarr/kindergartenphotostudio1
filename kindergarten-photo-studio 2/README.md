# Kindergarten Photo Studio

Production-ready, Vercel-compatible landing page built with Next.js App Router and TypeScript.

## Tech Stack

- Next.js 15
- React 19
- TypeScript
- CSS (no UI framework dependency)

## Project Structure

```text
app/
  globals.css
  layout.tsx
  page.tsx
components/
  Container.tsx
  Header.tsx
  HeroSection.tsx
  FeatureGrid.tsx
  CampaignSection.tsx
  PackagesSection.tsx
  AnimationSection.tsx
  GallerySection.tsx
  ProductSection.tsx
  ContactSection.tsx
  ImageWithFallback.tsx
  SectionHeader.tsx
data/
  site.ts
public/
  placeholders/
    image-placeholder.svg
```

## Local Development

```bash
npm install
npm run dev
```

## Deploy to Vercel

1. Push this project to GitHub.
2. Import the repository in Vercel.
3. Vercel will detect Next.js automatically.
4. Deploy.

## Content Management

All editable business content is centralized in `data/site.ts`.

You can update:
- company name
- phone, email, address
- package prices
- gallery/product image paths
- campaign pricing and dates
- SEO keywords

## Images

Expected custom assets should be added under `public/images/`:

```text
public/images/
  logo.jpg
  paket_dijital.jpg
  paket_album.jpg
  paket_standart.jpg
  paket_full.jpg
  galeri_01.jpg
  galeri_02.jpg
  galeri_03.jpg
  galeri_04.jpg
  galeri_05.jpg
  galeri_06.jpg
  urun_akordiyon.jpg
  urun_vesikalik.jpg
  urun_kanvas.jpg
  urun_cerceve.jpg
  urun_magnet.jpg
  urun_dijital.jpg
```

If any image is missing, the UI falls back to a built-in placeholder instead of breaking.

## Notes

- Metadata is configured in `app/layout.tsx`.
- The page uses semantic sections and accessible link structures.
- The design is responsive and optimized for a polished landing-page flow instead of the original stacked brochure format.
