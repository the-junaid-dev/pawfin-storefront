# Pawfin — Pet Storefront UI

A responsive, fictional online pet-shop concept by **Mohammad Junaid**, designed, developed and tested with AI assistance. Built as a portfolio project, not commissioned client work or a live business.

## Highlights

- Mobile-first storefront and category navigation
- Product search, filtering, sorting and variant selection
- Local cart with quantities, sample coupons and pickup/delivery estimates
- Interactive aquarium setup guide
- WhatsApp-style inquiry preview and copy-to-clipboard (no live messaging)
- Responsive WebP/AVIF imagery, reduced-motion support and semantic HTML

## Run locally

The project is static HTML, CSS and JavaScript; no installation, backend, keys or build process is needed.

```bash
python -m http.server 8000
```

Open http://localhost:8000. Try the sample promo code `PAWFIN10` in the cart.

## Project structure

- `index.html` — landing page
- `shop/` and category folders — storefront routes
- `about-us/`, `contact-us/` — fictional business pages
- `assets/` — JavaScript, CSS, original vector wordmark and illustrative visuals
- `robots.txt` — no-index demo protection

## About the demo

All inventory, prices, offers, testimonials and store information are illustrative. No orders, payments or real messages are processed. Product and platform brand names are used only to identify illustrative examples; no affiliation or endorsement is implied. The original shop identity and contact details have been removed.

Visuals were supplied with the AI-assisted concept and are illustrative. Third-party trademarks and images remain subject to their respective rights; confirm usage rights before commercial deployment. No open-source license is asserted over third-party assets.

## Verification

Run `node tests/smoke.cjs` to check the cart, sample promo, pickup calculation and local inquiry preview.
