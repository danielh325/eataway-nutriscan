# EatAway NutriScan — AI Menu Nutrition Scanner

Take a photo of a restaurant menu and get an estimated **calories, protein, carbs, fat and sodium for every dish**. You can then adjust portions, log meals, and find nearby food spots on a map.

## Features
- **Menu → nutrition:** upload a menu photo (JPEG/PNG/WebP/HEIC). A vision LLM pulls out every dish and estimates its macros as ranges, with a confidence badge.
- **In-browser dish verification:** a CLIP model (`Xenova/clip-vit-base-patch32`) runs **entirely in the browser** through WebGPU, falling back to WASM. It matches dish photos to dish names by cosine similarity, so this step uses no paid API calls.
- **Portion slider and ingredient toggles** recompute the nutrition numbers live.
- **Daily log** of what you ate.
- **Explore map** of vendors and food spots, with links to order delivery.
- **Admin panel** for vendor submissions and moderating photos.

## How it works
```
React (Vite + TS) ──► Supabase Edge Functions (Deno) ──► Gemini 2.5 Flash (vision)
      │                    analyze-menu-v2, refine-menu,
      │                    scrape-vendor-menu, discover-vendor-menu, ...
      └─► CLIP in-browser (transformers.js, WebGPU) for photo ↔ dish matching
```
- Edge Functions check the user's JWT, cap uploads at about 6 MB, and accept only a whitelist of image MIME types.
- The prompt uses **few-shot calibration anchors** (for example Pad Thai, Nasi Lemak, Caesar salad) so estimates stay consistent across cuisines.
- 13 serverless functions cover menu analysis, menu scraping, Google Places photos and dish-image generation.

## Tech stack
TypeScript · React 18 · Vite · Tailwind CSS · shadcn/ui · TanStack Query · Supabase (Postgres, Auth, Edge Functions) · Google Gemini · Hugging Face transformers.js (CLIP) · Vitest

## Run locally
```bash
npm install
# create .env with VITE_SUPABASE_URL and VITE_SUPABASE_PUBLISHABLE_KEY
npm run dev
```

## Limitations
- Nutrition values are LLM estimates given as ranges. They are not lab-measured.
- CLIP verification needs a WebGPU- or WASM-capable browser, and the first load downloads the model (about 150 MB, cached afterwards).
