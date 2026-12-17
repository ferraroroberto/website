# Project Instructions

## What this project is

Multi-workshop landing site for Roberto Ferraro's professional-development workshops, deployed on **Netlify** (`robertoferraro.net`), embedded into Squarespace via dynamic-height iframe. **Data-driven:** one `workshop.html` template renders any workshop from per-slug config + data files. No framework, no jQuery — vanilla HTML/CSS/JS only (`package.json` exists but the site is static; all paths relative).

> Full layout + "add a new workshop" guide: `docs/WORKSHOP_STRUCTURE.md`.

## Stack & layout

- `index.html` — workshop index landing page.
- `workshop.html` — **single template** for every workshop, selected by `?w=<slug>`.
- `virtual-communication.html`, `personal-branding.html`, `digital-leadership.html` — **redirect shims** → `workshop.html?w=<slug>` (keep legacy URLs working).
- `js/config/`
  - `workshop-base.js` — shared factory: `createWorkshopConfig()` + `buildLumaUrl()`.
  - `<slug>-config.js` — per-workshop overrides (event URL, title, dates, pricing, video, SEO meta); each calls `createWorkshopConfig()`.
  - `workshops-index-config.js` — index page config.
- `js/data/`
  - `_export.js` — `exposeData(name, value)` helper (sets `window[name]`; browser-only, no CommonJS/`module.exports` path).
  - `<slug>-testimonials.js`, `<slug>-benefits.js` — per-workshop content; `illustrations.js` is shared.
- `js/` — `main.js` (populates the template), `workshop-index.js`, `iframe-resize.js` (`sendHeight()` postMessage for Squarespace embedding), `linkedin-fix.js` (opens CTAs in the system browser from LinkedIn/WebView, via `link-opener.js` and `link-instruction.js`, loaded before it).

## Internal architecture

[`docs/architecture.mmd`](docs/architecture.mmd) — hand-authored Mermaid diagram of this repo's internal structure (entry pages, `js/config/`, `js/data/`, `js/`, `css/`, external deps: Luma/Netlify/Squarespace). Update in the same PR as any structural change (new slug, renamed data/config file, new external dependency) — anti-staleness contract, same as `.fleet.toml`'s `description`. Not auto-generated; no test coverage.

## Conventions

- **Data-driven, no HTML edits for content.** Edit `js/config/<slug>-config.js` and `js/data/<slug>-*.js` — `workshop.html` stays untouched.
- Every per-workshop config **calls `createWorkshopConfig()`**; don't hand-roll a config object.
- Data files export via **`exposeData(name, value)`** (`js/data/_export.js`) — `window[name]` only, no CommonJS path; don't add a `require()`-based consumer without first extending `_export.js`.
- **Progressive enhancement:** HTML ships `href="#"` / placeholder fallbacks; JS populates real content and CTA hrefs (`buildLumaUrl()`). Must degrade gracefully if JS fails.
- **All paths relative** (Netlify + iframe embedding). Mobile-first; workshop pages: black/white, yellow accent `#FFCC00`, Poppins headers. Index page: per-workshop accent gradients (blue/red/green) — `css/workshop-index.css`.
- **Adding a workshop:** follow `docs/WORKSHOP_STRUCTURE.md` (new config + data files + redirect shim, then link from the index).
- **A structure ratchet gates the repo.** `scripts/verify-before-ship.ps1` runs the vendored `scripts/structure_ratchet.py` (byte-for-byte from project-scaffolding; re-vendor with `/propagate-vendored structure_ratchet`, never edit) and fails when a file passes 1,000 lines, a function 100 lines or a flat directory 40 modules and is new or above its entry in `.ratchets/structure.json` (the baseline is empty), or when the root folders do not match `shape = "static-site"` in `.fleet.toml`. No root folder is declared beyond the shape (`extra_roots` is empty): config and data live under `js/`, images under `assets/`, guides under `docs/`. Burn the baseline down with `--update-baseline`; only `--allow-additions` adds. Exit 3 (could not measure) is NOT CONFIRMED and fails. Layout: [`docs/layout.md`](docs/layout.md).
- **Six more ratchets gate the repo, each baselined at zero.** `scripts/verify-before-ship.ps1` runs each vendored script (byte-for-byte from project-scaffolding; re-vendor with `/propagate-vendored <name>`, never edit) and fails on anything its `.ratchets/<name>.json` does not record: `static_ratchet.py` (an exact JavaScript clone, found by `jscpd` through `npx`, so Node is a prerequisite), `docs_ratchet.py` (`README.md` past 40 KiB, or an issue reference or a dated or changelog heading in `README.md` or `docs/`), `comment_ratchet.py` (a `#NNN` issue reference in a `.js`, `.css` or `.ps1` comment), `dead_code_ratchet.py` (an unreferenced Python definition) `conventions_ratchet.py` (rules `no-window` and `no-drive-path`; `logging-not-print` scans `app/` and `src/`, which this repo lacks, and `secret-compare` and `git-wrapper` need a helper it does not have) and `runtime_write_ratchet.py` (a Python write target resolving under a code folder such as `scripts/`; with no test suite there is nothing for its `--snapshot`/`--probe` bracket to surround). The site ships no Python of its own, so the three Python stages guard the first helper that lands in `scripts/`. Exit 3 from any of them is NOT CONFIRMED and fails.

## Running locally

Static site:

```bash
python -m http.server 8000   # then http://localhost:8000/
# or: npx serve .
```

Preview a workshop via `http://localhost:8000/workshop.html?w=virtual-communication`.

## Git
*Restated deliberately: agents reaching this repo through `AGENTS.md` alone never see the machine config.*

Conventional commit prefixes (`feat:` `fix:` `refactor:` `docs:` `chore:`). Never add `Co-Authored-By: Claude` or any AI-attribution trailer. Don't commit or push unless asked.

## Naming

Before naming anything, read the fleet glossary (`docs/fleet-glossary.md`) and this repo's `GLOSSARY.md`. The glossary ratchet (`scripts/glossary_ratchet.py`) in the gate fails a new use of a word either lists under _Avoid_.
