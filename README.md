<div align="center">

# EatAway NutriScan

**Photograph a restaurant menu and get calories and macros for every dish**

<img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white">
<img alt="React" src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=white">
<img alt="Vite" src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white">
<img alt="Supabase" src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white">
<img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white">

[Live site](https://danielh325.github.io/eataway/) · [Portfolio](https://danielh325.github.io/eunchan/)

<img src="docs/preview.png" alt="EatAway home page with the menu photo upload" width="100%">

</div>

## Overview

Most restaurants do not publish nutrition facts. EatAway reads a photo of the menu and estimates **calories, protein, carbs, fat and sodium for every dish**. You can then adjust portions, log meals, and find food spots nearby.

## Highlights

- **Menu to nutrition:** a vision LLM finds every dish and estimates its macros as ranges, with a confidence badge.
- **Dish photo matching in the browser:** a CLIP model runs on the user's device through WebGPU, so this step uses no paid API calls.
- **Live adjustments:** a portion slider and ingredient toggles recompute the numbers.
- **Daily log** of meals, and an **Explore map** of food spots with delivery links.
- **Admin panel** for vendor submissions and photo moderation.

## How it works

```
React (Vite + TS) ──► Supabase Edge Functions (Deno) ──► Gemini 2.5 Flash (vision)
      │                    analyze-menu-v2, refine-menu,
      │                    scrape-vendor-menu, discover-vendor-menu, ...
      └─► CLIP in-browser (transformers.js, WebGPU) for photo ↔ dish matching
```

- 13 Edge Functions cover menu analysis, menu scraping, Google Places photos and dish-image generation.
- They check the user's JWT, cap uploads at about 6 MB, and accept only listed image types (JPEG, PNG, WebP, HEIC).
- The prompt uses **few-shot calibration anchors** (for example Pad Thai, Nasi Lemak and Caesar salad) to keep estimates consistent across cuisines.
- CLIP (`Xenova/clip-vit-base-patch32`) matches photos to dish names by cosine similarity, and falls back to WASM without WebGPU.

## Tech stack

TypeScript · React 18 · Vite · Tailwind CSS · shadcn/ui · TanStack Query · Supabase (Postgres, Auth, Edge Functions) · Google Gemini · Hugging Face transformers.js · Vitest

## Getting started

```bash
git clone https://github.com/danielh325/eataway-nutriscan.git
cd eataway-nutriscan
npm install
npm run dev
npm test
```

Create a `.env` file with `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` first.

## Project structure

```
src/pages/            app screens
src/components/       interface components
src/lib/, src/hooks/  shared logic
supabase/functions/   the 13 Edge Functions
```

## Limitations

- Nutrition values are LLM estimates, not lab measurements.
- The first photo match downloads the CLIP model (about 150 MB, then cached).

---

<div align="center">

**Eunchan (Daniel) Hwang** · BME + CS at Duke

[Portfolio](https://danielh325.github.io/eunchan/) · [GitHub](https://github.com/danielh325) · [LinkedIn](https://www.linkedin.com/in/eunchan-hwang) · [Google Scholar](https://scholar.google.com/citations?user=YrZVmdQAAAAJ) · [Email](mailto:eunchan.hwang@duke.edu)

</div>
