# 64. Make Angular Production Build

> ⏱️ Video timestamp: [10:38:29](https://www.youtube.com/watch?v=t7oFCUmBJO0&t=38309s)

## Production build

```bash
ng build            # production is the default configuration
# or
npm run build
```

- Output goes to **`dist/angular-21-tut/browser/`**: `index.html`, hashed `main-XXXX.js`, `styles-XXXX.css`, lazy chunks.
- Production build: minified, tree-shaken, **output hashing** (cache busting), no source maps.
- **Budgets** in `angular.json` warn/fail when bundles get too big (`initial` 500kB warning / 1MB error by default).
- Test the build locally with any static server, e.g. `npx serve dist/angular-21-tut/browser` (or `npx http-server`).
- Development build: `ng build --configuration development`.

```json
// angular.json (excerpt): production configuration
"production": {
  "budgets": [
    { "type": "initial", "maximumWarning": "500kB", "maximumError": "1MB" },
    { "type": "anyComponentStyle", "maximumWarning": "4kB", "maximumError": "8kB" }
  ],
  "outputHashing": "all"
}
```

## 🧑‍🏫 Senior engineer notes


- Watch the **budget warnings**; they are early signs of bundle bloat. Analyse the bundle with `ng build --stats-json` + `npx esbuild-visualizer` or `source-map-explorer`.
- Set environment-specific config (API URLs) with `fileReplacements` or a runtime config file, never by editing code before each build.

---
[⬅️ Previous](63-material-ui-with-angular.md) · [🏠 Index](README.md) · [Next ➡️](65-deploy-angular-app.md)
