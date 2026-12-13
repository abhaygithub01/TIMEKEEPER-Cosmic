# TIMEKEEPER PWA

A cosmic-styled installable web app. It starts a 10,000-hour countdown on first visit, tracks time elapsed since local midnight, and persists the timer in localStorage. Pause/resume, reset and custom duration are supported.

## Publish free with GitHub Pages
1. Create a public GitHub repository.
2. Upload the *contents* of this PWA folder to the repository root (index.html must be at root).
3. Open Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)` → Save.
4. Wait for GitHub Pages to publish, then open the displayed HTTPS URL in Chrome.
5. Chrome menu ⋮ → Add to Home screen / Install app.

PWA installation and offline caching require HTTPS or localhost. The countdown is based on an absolute deadline and survives browser closure. Browser background throttling does not affect its calculation.
