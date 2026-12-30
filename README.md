# Kiran Kumar Kavala — OBSIDIAN / IMMERSIVE

Original cinematic portfolio redesign on the existing static Vercel / GitHub Pages deployment.
The React app is pre-rendered for search engines and works with content available without WebGL.

## Build locally

1. Unzip `portfolio-source.zip` in the repository root (it creates `build-source/`).
2. Run `cd build-source && npm ci && npm run build`.
3. Run `npm run preview`, then open http://localhost:8000. The output is `index.html`, `portfolio.js`, and the lazy `scene.js`; CSS and images live at the repository root. Commit rebuilt static files and archive if modifying the source.

## Architecture
- React + Motion: UI controls, project filters, project screenshot dialogs, accessible navigation, interactive skill categories, magnetic links.
- Three.js: detailed, realistically lit lunar sphere using NASA colour and elevation maps, subtle orbit guides and pointer-controlled rotation. Rendering pauses offscreen or on hidden tabs; DPR and frame rate are capped, reduced-motion and mobile devices get a rendered image fallback.
- GSAP ScrollTrigger: editorial character reveals, image and milestone transitions, scroll-triggered section motion; Lenis manages wheel smoothing on motion-enabled devices. Scroll triggers, ticker, observers, renderer and scene geometries/materials are cleaned up on unmount.
- Real project screenshots from the public Job Hunt AI and DocChat repositories. SilverHub's interactive architecture illustration is not a screenshot and no confidential company data is included.

The résumé, original portrait, contact links, project sources and live demonstrations are preserved. The deployed site URL is https://kiran-portfolio-fawn.vercel.app/.

## Lunar artwork
The interactive 3D Moon uses actual LRO colour and elevation data from [NASA Scientific Visualization Studio CGI Moon Kit](https://science.nasa.gov/svs/cgi-moon-kit/) (visualization #4720, Ernie Wright). The two local JPEG files are used by the Three.js scene; the WebP fallback is a rendered view generated with build-source/render_moon.py. Credit: NASA SVS / LRO. The interface, golden orbit guides and lighting are an original artistic treatment.

## Typography
Self-hosted Source Serif 4 and Source Sans 3 (Adobe, SIL Open Font License 1.1). See the corresponding license text files in the repository root. No third-party font requests at runtime.

## Analytics and credentials
The chocolate dashboard images are original repository previews from [Chocolate Sales Analysis](https://github.com/Kirankavala143/Chocolate-Sales-Analysis-PowerBI). Food delivery previews are rendered pages 7 and 4 of the original [SQL report](https://github.com/Kirankavala143/sql-online-food-delivery-analysis/blob/main/SQL_Online_Food_Delivery_Analysis_Report.pdf). Both galleries remain linked to the source repositories. The six credential listings from the original October 2026 portfolio are restored, with existing additional course listings; no credential image or verification URL is fabricated.
