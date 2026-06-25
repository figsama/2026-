# AGENTS.md

## Cursor Cloud specific instructions

This repository is a **static, client-side web project** (interactive Chinese-passport visa-policy maps). There is no package manager, build step, lint config, test suite, or backend.

### Structure
- `签证地图总览.html` — main entry point; integrates 7 visa maps with tab switching and PNG/PDF export.
- `visamap/*.html` — individual standalone map pages.
- `*.md` / `示意图.jpg` — data and documentation assets.

### Running
- Serve the repo root over HTTP and open `签证地图总览.html` in a browser. Example: `python3 -m http.server 8000`, then visit `http://localhost:8000/签证地图总览.html`.
- Opening the file directly via `file://` also works, but a local HTTP server is preferred for accurate behavior.

### Non-obvious caveats
- The maps load **amCharts 3** (`amcharts.com/lib/3/...`) and Google Fonts from external CDNs at runtime. **Internet access is required** for maps/fonts to render; offline the page loads but the map area stays blank.
- There are no dependencies to install, no lint/test/build commands. "Running" = serving static files and viewing in a browser.
