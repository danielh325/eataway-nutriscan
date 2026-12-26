<div align="center">

# EatAway NutriScan

**Photograph a restaurant menu and get calories and macros for every dish**

[Eunchan Hwang](https://eunchan.dev)

<a href="https://danielh325.github.io/eataway/"><img alt="Live site: danielh325.github.io/eataway" src="https://img.shields.io/badge/Live%20site-danielh325.github.io%2Feataway-0B4F8A?style=flat-square"></a>

<img src="docs/preview.png" alt="EatAway home page with the menu photo upload" width="100%">

</div>

**In short:** most restaurants do not publish nutrition facts. EatAway reads a photo of the menu and estimates **calories, protein, carbs, fat and sodium for every dish**. You can then adjust portions, log meals, and find food spots nearby.

**Built with** TypeScript · React · Vite · Tailwind CSS · Supabase · Gemini · transformers.js · Lovable

## Highlights

- **Menu to nutrition:** a vision model finds every dish and estimates its macros as ranges, with a confidence badge.
- **Dish photo matching in the browser:** a CLIP model runs on the user's device through WebGPU, so this step uses no paid API calls.
- **Live adjustments:** a portion slider and ingredient toggles recompute the numbers.
- **Daily log** of meals, and an **Explore map** of food spots with delivery links.
- **Admin panel** for vendor submissions and photo moderation.

## How it works

```
React (Vite + TS) ──► Supabase Edge Functions (Deno) ──► Gemini 2.5 Flash (vision)
      │                    analyze-menu-v2, refine-menu,
      │                    scrape-vendor-menu, discover-vendor-menu, ...
      └─► CLIP in the browser (transformers.js, WebGPU) for photo ↔ dish matching
```

- 13 Edge Functions cover menu analysis, menu scraping, Google Places photos and dish-image generation.
- They check the user's sign-in, cap uploads at about 6 MB, and accept only JPEG, PNG, WebP and HEIC.
- The prompt includes known dishes (for example Pad Thai, Nasi Lemak and Caesar salad) to keep estimates consistent across cuisines.
- CLIP (`Xenova/clip-vit-base-patch32`) matches photos to dish names by similarity, and falls back to WASM without WebGPU.

## Getting started

Create a `.env` file with `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY`, then:

```bash
git clone https://github.com/danielh325/eataway-nutriscan.git
cd eataway-nutriscan
npm install
npm run dev
npm test
```

## Project structure

```
src/pages/            app screens
src/components/       interface components
src/lib/, src/hooks/  shared logic
supabase/functions/   the 13 Edge Functions
```

## Limitations

- Nutrition values are AI estimates, not lab measurements.
- Scanning a menu needs a Google sign-in.
- The first photo match downloads the CLIP model (about 150 MB, then cached).

---

<div align="center">

Questions or bugs? [Open an issue](https://github.com/danielh325/eataway-nutriscan/issues). If this helped you, a star helps others find it.

**[Eunchan Hwang](https://eunchan.dev)** · BME + CS at Duke<br>
[GitHub](https://github.com/danielh325) · [LinkedIn](https://www.linkedin.com/in/eunchan-hwang) · [Google Scholar](https://scholar.google.com/citations?user=YrZVmdQAAAAJ) · [Email](mailto:eunchan.hwang@duke.edu)

</div>
