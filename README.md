# Srinivasan Senthilkumar — Portfolio
A responsive, accessible GitHub Pages portfolio showcasing software projects and an interactive EduGuard demonstration.

## Live website
**https://srinivasansenthilkumar.github.io/**

## Features
- Responsive layout for desktop, tablet and mobile
- Project descriptions and source links
- Dedicated EduGuard demo at [`/eduguard/`](https://srinivasansenthilkumar.github.io/eduguard/)
- Keyboard skip link, visible focus, reduced-motion support and SEO metadata
- No build tooling, dependencies, trackers or API keys

## Project structure
```text
index.html            # Main portfolio
eduguard/index.html   # Standalone existing EduGuard demo
README.md             # Setup and usage
```

## Run locally
Clone the repository and open `index.html` in a browser. For URL-path consistency, run a local static server:
```bash
python -m http.server 8000
```
Visit `http://localhost:8000/`.

## Deploy
The site is designed for GitHub Pages from the `main` branch and repository root. In repository **Settings → Pages**, choose **Deploy from a branch**, `main`, `/(root)`, then save. Once publishing completes, the URL above will show the site.

## Updating
Edit `index.html` to change project descriptions, links, skills or styling. Keep `eduguard/index.html` if you want to preserve the demo. Check project links after any repository renames.

## Notes
EduGuard is an interactive *demonstration prototype*, not a live school-management service. Any sample records are illustrative. Project descriptions summarize development work; they do not imply production deployments.

© 2026 Srinivasan Senthilkumar
