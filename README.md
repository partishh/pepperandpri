# pepperandpri

> A photographic archive organized by color composition rather than subject or date.

**Live Gallery:** https://pepperandpri.vercel.app

---

## Overview

**pepperandpri** reimagines a photography portfolio as a color-indexed visual exhibition. Instead of grouping photographs chronologically or by shoot, images are analyzed for their dominant perceptual color palettes, clustered into evolving palette families, and presented on interactive WebGL carousels with a cinema-style exhibition lightbox.

## Key Features

- **Palettewise Scroll-Snap Gallery (`/palettewise`):** Full-viewport editorial browsing where each row represents a distinct color family, powered by a custom WebGL `<FlexCarousel />` built on OGL with configurable curve/lens presets (`liquid`, `ribbon`, `vortex`, `arch`).
- **Two-Step Zoom & Liquid Exhibition Lightbox:** First click centers and zooms a photograph in the WebGL carousel; second click opens `PhotoModal` with a dynamic ambient aura sampled from the photo's dominant tone and one-click copyable hex swatches.
- **Full Catalogue (`/catalogue`):** Responsive editorial grid indexing every photograph in the archive alongside its tonal distribution.
- **Color Clustering Backend (`server/`):** Express 5 service using `sharp` for k-means dominant color extraction, perceptual palette distance scoring, dynamic group evolution, and Google Drive API v3 synchronization.

## Tech Stack

- **Frontend:** React 19, Vite, React Router v7, Tailwind CSS v4 (`@tailwindcss/vite`), OGL (WebGL)
- **Backend:** Node.js, Express 5, `sharp`, Google Drive API v3
- **Typography:** Cormorant Garamond + Inter

## Project Structure

```text
pepperandpri/
├── src/
│   ├── components/         # FlexCarousel, PaletteRow, PaletteStrip, PhotoModal, PhotoTile, Nav
│   ├── config/             # carouselConfig.js (WebGL preset & lens settings)
│   ├── hooks/              # useSpotlight, useHorizontalSwipe, useAnimations
│   ├── pages/              # Landing, Catalogue, Palettewise
│   └── services/           # api.js, googleDrive.js
├── server/
│   ├── core/               # colorSpace, paletteExtractor, paletteDistance, groupEvolution, paletteNaming
│   ├── routes/             # photoRoutes, paletteRoutes
│   ├── services/           # driveSyncService, paletteService
│   ├── app.js              # Express app (/api/health, /api/photos, /api/palettes)
│   └── server.js
├── test/                   # Node test suite (backendAlgorithm.test.js, googleDrive.test.js)
└── vercel.json
```

## Quick Start

```bash
npm install

# Run frontend (Vite)
npm run dev

# Run backend API server (optional for Drive sync & palette extraction)
npm run server:dev

# Run tests & build
npm test
npm run build
```

### Environment Variables

Copy `.env.example` to `.env` and configure:

```env
VITE_GOOGLE_DRIVE_FOLDER_ID=your_google_drive_folder_id
VITE_GOOGLE_API_KEY=your_google_api_key
PORT=5001
SIMILARITY_THRESHOLD=0.052
```
