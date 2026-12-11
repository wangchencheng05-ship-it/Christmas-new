# Noël Atelier · English Lightweight Edition

A Christmas Advent calendar with 13 playable mini-games, one per day from December 13 through December 25, 2026.

## Play
Open `noel-atelier-english.html` in a modern browser. The single HTML includes everything, works offline, and does not need an API or account. For deployment, upload `index.html`, `style.css`, and `app.js` together to Vercel (Framework Preset: Other, no build command).

The **Preview All Days** control opens every door for testing before its official unlock date. Wins, best scores, and wishes are saved in this browser.

## Performance improvements
- No Three.js, 3D model downloads, or WebGL required. The holiday manor uses optimized CSS layered illustration rather than full 3D rendering.
- Animated snow reduced; disabled on mobile. Several heavyweight glow effects were removed.
- In-game rendering is capped at roughly 30 frames per second, and stops when the game is closed.
- No external fonts, CDNs, or dependencies.

## Notes
The Christmas countdown uses the device's local date. Progress is stored in localStorage, so clearing site data deletes it. The 13 mini-games use simple local mechanics; this release prioritizes responsiveness over photorealistic 3D.
