# Perlara 3.0 Webflow Upload Guide

Prepared for internal debug before public launch on Friday, May 1, 2026.

## Package Contents

- `index.html`: Perlara 3.0 homepage.
- `science.html`: Science and platform page focused on CDGs, mitochondrial disorders, and inherited metabolic disease.
- `pipeline.html`: Pipeline page with the current dashboard embedded unchanged from `https://www.perlara.com/perlara-public-dashboard`.
- `archive/index.html`: Archive hub linking Perlara 1.0 and Perlara 2.0.
- `archive/perlara-2.0/index.html`: Clean Perlara 2.0 archive landing page.
- `assets/images`: New Perlara 3.0 generated imagery in PNG and web-ready JPG.
- `assets/current-site`: Captured Perlara 2.0 and Perlara 1.0 reference snapshots, plus current logo and pipeline graphic.
- `assets/css/perlara.css`: Site styling.
- `assets/js/site.js`: Small navigation/year helper.
- `webflow-upload/custom-code/pipeline-dashboard-embed.html`: Custom embed for preserving the dashboard as-is.

## Webflow Upload Steps

1. Upload image assets from `webflow-upload/assets/images` to the Webflow asset manager.
2. Upload the wordmark from `webflow-upload/assets/logos/perlara-3-wordmark.svg` if you want a file-based brand mark instead of rebuilding the CSS/text version.
3. Recreate the four public pages in Webflow:
   - Home: `/`
   - Science: `/science`
   - Pipeline: `/pipeline`
   - Archive: `/archive`
4. Recreate the Perlara 2.0 archive page at one of these paths:
   - Preferred: `archive.perlara.com/perlara-2-0`
   - Alternate: `www.perlara.com/archive/perlara-2-0`
5. Keep the existing Perlara 1.0 archive at `https://archive.perlara.com/` and link it from the new archive hub.
6. On the pipeline page, insert the dashboard custom code from `webflow-upload/custom-code/pipeline-dashboard-embed.html`. Do not edit the dashboard source during this launch pass.
7. Add redirects for retired Perlara 2.0 pages after launch:
   - `/cure-odysseys` -> `/archive/perlara-2-0`
   - `/services` -> `/archive/perlara-2-0`
   - `/families` -> `/archive/perlara-2-0`
   - `/cure-guides` -> `/archive/perlara-2-0`
   - `/perlara-public-dashboard` -> `/pipeline` only after confirming the embedded dashboard works in production.

## Launch QA Checklist

- Desktop and mobile hero text is readable over the image.
- All uploaded images resolve in Webflow preview and published staging.
- Pipeline dashboard loads in Webflow preview and published staging.
- If iframe embedding is blocked, keep the direct dashboard link visible for internal debugging.
- Archive hub links to `https://archive.perlara.com/` for Perlara 1.0 and the new Perlara 2.0 archive page.
- Footer year, contact email, privacy, terms, and FCOI links are confirmed.
- Public copy is reviewed for any claims that need legal or regulatory review.

## Notes

The Perlara 3.0 site intentionally changes the frame from broad Guided Cures services to focused rare metabolic medicine development. It still acknowledges Perlara 1.0 PerlQuests and Perlara 2.0 Cure Odysseys as the scientific and company-building foundation.
