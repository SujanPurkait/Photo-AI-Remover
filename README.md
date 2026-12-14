# Photo AI Remover — ClearCut AI

A free, browser-based AI background remover website with an admin panel and
ad slots. Upload a photo, remove its background right in the browser, compare
before/after, and download a transparent PNG.

## Features

- **Background removal in the browser** — drag & drop, click to upload, or
  paste an image; no server upload needed for the built-in remover
- **Before/after slider** to compare the result with the original
- **Transparent PNG download**
- **AI Strength & Edge Softness controls** to tune the cut-out
- **Background presets** — White, Green, Studio, Yellow, Black
- **Sample images** to try instantly
- **Free daily limit** (5/day by default, configurable in the admin panel)
- **Pricing section** — Free / Pro / Business plans (display only; see setup)
- **Ad slots** — leaderboard, billboard, in-article and footer placements,
  ready for Google AdSense
- **Admin panel** (`admin.html`) — dashboard stats, user management,
  Ads Manager (slot on/off, ad code, AdSense Publisher ID, verification meta,
  Auto Ads, ads.txt generator), plan editing, and site settings
- **SEO-ready pages** — Privacy, Terms, About, Contact, `robots.txt`,
  `sitemap.xml`, Open Graph / Twitter cards and JSON-LD
- **No build step, no dependencies** — plain HTML/CSS/JS, mobile responsive

## Run locally

```bash
# any static server works, e.g.
python3 -m http.server 8000
# then open http://localhost:8000
```

Or simply open `index.html` in a browser. The admin panel is at `admin.html`.

## Honest limits

- The built-in remover uses browser canvas/chroma techniques. It works well
  on plain backgrounds, but on complex photos (fine hair, busy backgrounds)
  it will not match services like remove.bg. For production quality, connect
  a paid background-removal API (remove.bg, ClipDrop, Photoroom, …) — the
  admin panel has a place to store the provider and API key.
- The admin panel is a front-end demo: data is kept in `localStorage`.
  Real user accounts, payments and usage limits need a backend.
- Payments are not wired up — add Razorpay/Stripe keys and a backend to
  charge for Pro/Business plans.

## Before going live

1. Replace every `YOUR-DOMAIN.example` placeholder (canonical URL, sitemap,
   robots.txt, support email) with your real domain and email.
2. Put your real AdSense Publisher ID in `ads.txt` and in the admin panel.
   AdSense generally requires your own domain with HTTPS.
3. Add your background-removal API key in the admin settings if you use one.
   **Never commit real API keys, passwords or publisher IDs to this repo.**
4. Review the Privacy/Terms pages and adjust them to your service.

## License

[MIT](LICENSE)
