## Hi there 👋

Welcome — I added a minimal "Unblocked Games" starter and instructions below. This repository now includes guidance and a tiny starter you can use to host HTML5 games or link to external games. Make sure you only host games you have rights to.

---

# Unblocked Games — Minimal Starter

What this is
- A tiny static site that lists HTML5 games or links to external games.
- Each game can be hosted under `/games/<slug>/index.html` or point to an external URL.

How to use
1. Put each HTML5 game into `games/<slug>/index.html`. Ensure the game's assets are relative to that folder.
2. Update `index.html` cards (or `games.json`) to point to your game paths or external URLs.
3. Optionally add thumbnails and metadata.

Starter files
- `index.html` — main gallery and search UI
- `styles.css` — minimal styles for the gallery
- `games/` — put your HTML5 games in subfolders here (e.g. `games/sample-game-1/index.html`)

Deploy
- GitHub Pages: push to `main` and enable Pages (or use `/docs`).
- Netlify / Vercel: connect the repo and deploy (both support static sites).

Notes & cautions
- Do not host copyrighted games unless you have rights.
- Avoid trying to evade network restrictions. If a network blocks content, discuss with the network admin rather than bypassing protections.
- Some external game sites disallow embedding via iframe (X-Frame-Options). Self-hosting HTML5 games avoids this.

Next steps
- I can add the sample `index.html` and `styles.css` files to this repo, or convert the starter into a small Next.js app with search, tags, and an admin UI. Tell me which you prefer and I will add the files next.