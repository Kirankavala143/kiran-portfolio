# Kiran Kumar — AI & Full-stack Portfolio

A responsive charcoal-and-gold AI engineering portfolio with real project previews, an interactive engineering focus panel, an interactive SilverHub architecture explanation, project filters and details, skill explorer and accessible light/dark themes.

**Live website:** https://kiran-portfolio-fawn.vercel.app/

## Run locally
From the repository root run `python -m http.server 8000`, then open http://localhost:8000.

## Edit and rebuild
Extract `portfolio-source.zip` into the repository root to access `build-source/`.

```sh
cd build-source
npm ci
npm run build
npm run preview
```

Update `App.jsx` for components and content or the root `portfolio.css` for styling. Build emits `index.html` and `portfolio.js`; refresh the source archive and deploy these files together. React is pre-rendered and Motion interactions respect reduced motion.

SilverHub is collaborative industry work: its architecture visual is illustrative and contains no private company data or source. Job Hunt AI and DocChat project screenshots come from their public GitHub READMEs. The original professional portrait, résumé, demos and contact links are preserved.
