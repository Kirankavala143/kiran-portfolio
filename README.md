# Kiran Kumar Kavala — Developer Portfolio

A responsive, pre-rendered React portfolio, enhanced by Motion for React, featuring my internship at WinR Technologies and full-stack and AI application projects.

**Live portfolio:** https://kiran-portfolio-fawn.vercel.app/

## Featured projects

- **SilverHub** — collaborative e-commerce application at WinR Technologies. The portfolio shows a conceptual architecture diagram, not confidential company screenshots.
- [Job Hunt AI](https://github.com/Kirankavala143/job-hunt-agent) — resume-powered job discovery and matching.
- [DocChat](https://github.com/Kirankavala143/docchat-rag) — RAG-based document Q&A with source citations.

The Job Hunt AI and DocChat preview images are actual public screenshots from their GitHub READMEs. Job Hunt AI's screenshot was cropped to remove browser chrome. No simulated product screens are used.

## Run the deployed site locally

The root is pre-rendered HTML, bundled React/Motion JavaScript and CSS, so the existing static Vercel and GitHub Pages hosting paths require no build configuration changes.

```bash
git clone https://github.com/Kirankavala143/kiran-portfolio.git
cd kiran-portfolio
python -m http.server 8000
```

Open http://localhost:8000/.

## Edit and rebuild the source

Extract `portfolio-source.zip` into the repository root. It contains the source under `build-source/`, including the locked dependencies, React components, browser entry, static render entry and build script.

```bash
cd build-source
npm ci
npm run build
npm run preview
```

Edit `build-source/App.jsx` for components and data, or `portfolio.css` for the site design. The build emits `index.html` and `portfolio.js` in the repository root. Commit the updated production assets and a refreshed source archive together.

Motion effects respect system reduced-motion settings. The site includes keyboard-accessible navigation, persistent light/dark theme, interactive profile views, project filters, screenshot lightboxes, expandable technical details, a skills explorer and copy-email control.

## Contact

- [Email](mailto:kavalakiran98@gmail.com)
- [LinkedIn](https://www.linkedin.com/in/kiran-kavala/)
- [GitHub](https://github.com/Kirankavala143)
