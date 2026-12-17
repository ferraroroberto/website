# Layout

Where code and content go. `scripts/structure_ratchet.py` checks the root folders against `shape = "static-site"` in `.fleet.toml`, and caps file size (1,000 lines), function length (100 lines) and flat directories (40 modules) beyond `.ratchets/structure.json`.

```
website/
├── index.html, workshop.html   # the pages: the index and the one workshop template (?w=<slug>)
├── <slug>.html                 # redirect shim to workshop.html?w=<slug>, so legacy URLs keep working
├── css/                        # styles.css (workshop pages), workshop-index.css (index page)
├── js/                         # browser scripts: main.js fills the template, workshop-index.js the index, iframe-resize.js and linkedin-fix.js (with link-opener.js and link-instruction.js, loaded before it) are shared helpers
│   ├── config/                 # workshop-base.js factory plus one <slug>-config.js per workshop, and workshops-index-config.js
│   └── data/                   # _export.js helper, one <slug>-testimonials.js and <slug>-benefits.js per workshop, shared illustrations.js
├── assets/                     # image files: illustrations/ and images/ (testimonial portraits and the group photo)
├── docs/                       # architecture.mmd, WORKSHOP_STRUCTURE.md (the add-a-workshop guide) and this file
└── scripts/                    # verify-before-ship.ps1 (the gate) and the vendored ratchet scripts
```

## Where new code goes

- A new workshop: `js/config/<slug>-config.js`, `js/data/<slug>-testimonials.js`, `js/data/<slug>-benefits.js` and a redirect shim, per `WORKSHOP_STRUCTURE.md`.
- A new shared browser helper: `js/`. A new image: `assets/`. A new stylesheet: `css/`.
- A new root folder: the `static-site` shape lists the allowed ones; do not add another.
