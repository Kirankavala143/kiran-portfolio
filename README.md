# Kiran Kumar Kavala — OBSIDIAN / IMMERSIVE

Original cinematic portfolio redesign on the existing static Vercel / GitHub Pages deployment.
The React app is pre-rendered for search engines and works with content available without WebGL.

## Build locally

1. Unzip `portfolio-source.zip` in the repository root (it creates `build-source/`).
2. Run `cd build-source && npm ci && npm run build`.
3. Run `npm run preview`, then open http://localhost:8000. The output is `index.html`, `portfolio.js`, and the lazy `scene.js`; CSS and images live at the repository root. Commit rebuilt static files and archive if modifying the source.

## Architecture
- React + Motion: UI controls, project filters, project screenshot dialogs, accessible navigation, interactive skill categories, magnetic links.
- Three.js: original procedural observatory, textured moon shader, architectural silhouettes, fog, particles and pointer/scroll camera movements. Rendering pauses offscreen or on hidden tabs; DPR and frame rate are capped, reduced-motion and mobile devices get a CSS-only static fallback.
- GSAP ScrollTrigger: editorial character reveals, image and milestone transitions, hero parallax; Lenis manages wheel smoothing on motion-enabled devices. Scroll triggers, ticker, observers, renderer and scene geometries/materials are cleaned up on unmount.
- Real project screenshots from the public Job Hunt AI and DocChat repositories. SilverHub's silver study/architecture illustration is not a screenshot and no confidential company data is included.

The résumé, original portrait, contact links, project sources and live demonstrations are preserved. The deployed site URL is https://kiran-portfolio-fawn.vercel.app/.
