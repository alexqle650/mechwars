# AGENTS.md

## What this is
Mech Wars: Crate Clash, a browser mech game shipped as one self-contained `index.html` (inline CSS/JS, WebGL2). It is a copy of `index.html` from the GitHub repo `alexqle650/mechwar` (branch `main`), hosted on Netlify as a static site.

## Layout
- `index.html`: the entire game. Edit here; there is no source tree or build output.
- `netlify.toml`: empty build command, publish directory `.`.
- `README.md`: controls, features, multiplayer notes, hosting notes.

## Rules / non-obvious decisions
- Keep it static: no framework, bundler, `package.json`, Netlify Functions or environment variables. Adding a `package.json` would make Netlify run an install step on every deploy.
- External runtime requests are only Google Fonts and PeerJS (jsDelivr, unpkg fallback) for peer-to-peer multiplayer via the public PeerJS cloud. No API keys are needed; never add secrets to `index.html` since everything in it is public.
- Saves live in the player's browser `localStorage`; there is no backend.
- To update the game, replace `index.html` with the latest version from the upstream repo.
