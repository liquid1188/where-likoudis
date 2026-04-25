# Where Likoud-is

A weekly letter from Baltimore. Restaurants, slow travel, and deals worth your time.

## Live

Deployed via GitHub Pages at: https://liquid1188.github.io/where-likoudis/

## Stack

Single-file static site. No build step. No framework.

- HTML + CSS + a few lines of vanilla JS
- Fonts: Fraunces (display + body), Inter (UI), JetBrains Mono (metadata)
- IntersectionObserver for reveal-on-scroll
- Fully responsive at 920px breakpoint

## Local preview

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Sections

1. Baltimore — neighborhood guides, restaurant reports, outdoors
2. Travel — features, weekend trips, city picks
3. Eat & drink — recipes, bars, cocktails
4. Deals — flights, hotels, dining (curated weekly)

## Notes

- Hero and card images are CSS-rendered SVG placeholders. Swap in real photography before launch.
- Newsletter stats in the footer are illustrative — wire to actual subscriber count when ready.
- Affiliate disclosures live in the footer; FTC compliance required before publishing any affiliate links.

— Andrew Likoudis
