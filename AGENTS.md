# AGENTS.md

## Cursor Cloud specific instructions

This repository is a **static website** (the "Tekmob Oy" portfolio site) — plain HTML/CSS/vanilla JS with no framework. Key facts for working here:

- **No build, no package manager, no dependencies.** There is no `package.json`, lockfile, bundler, or transpiler. Files (`index.html`, `styles.css`, `script.js`) are served as-is.
- **No tests and no lint config.** There is no test framework or ESLint/Prettier/Stylelint setup. There is nothing project-defined to run for test/build/lint.
- **Run it (development) by serving the directory statically** from the repo root, e.g. `python3 -m http.server 8000` (Python is preinstalled), then open `http://localhost:8000`. A static server is preferred over `file://` so relative paths (resume PDF, favicon) and the Google Fonts CDN links resolve correctly.
- **Deployment:** GitHub Pages (see `CNAME` → `www.tekmob.fi` and `.nojekyll`). Pushing to the default branch publishes the site; there is no CI build step.
- Google Fonts load from a CDN at runtime; the site still works offline with fallback fonts.
- Core interactive behavior lives in `script.js`: tab switching (Home/About/Contact) and the home "scroll-gate" that transitions between the hero pane and the consulting-services pane on wheel/touch/arrow-key input.
