# connectION — mixed cabinet sizes SANDBOX (prototype)

Not the live app. Built from connectION v1.3.8 (`main` @ 7dfdc41, catalog 2026.12.05-1). Nothing here is deployed.

## Open it
- **PC/Mac:** unzip, then double-click `index.html` (Chrome, Edge, Safari or Firefox). It runs from disk using the embedded sandbox catalog.
- Turn on **Mixed cabinet sizes** in Setup, enter the full cabinet count (NX 8.5×6 → 10×6; Samsung 5.75×4 with -F → 8×4),
  tap cabinets or C/R headers to select whole columns or rows, **Change selected…**, pick the substitute, then **DONE**.
  **✎ Edit cabinets** goes back to the editor; DONE again regenerates.
- Example links (append to index.html):
  - `#cab=NX1.5&ctrl=VX1000PRO&c=10&r=6&mx=1&mc=9~NX1.5-240x540,10~NX1.5-240x540`
  - `#cab=IE015A&ctrl=SBB-SNOWJMU&c=8&r=4&mx=1&mc=6~IE015A-F,7~IE015A-F,8~IE015A-F`

## What changed vs the live app
New: `js/mixed-layout.js` (grid model, compatibility, dispatcher), `js/mixed-absen.js` (Absen/NovaStar only),
`js/mixed-samsung.js` (Samsung only), `js/mixed-ui.js` (editor, dialog, Done/Edit), `js/catalog-embedded.js`,
`sandbox-tools/make_sandbox_catalog.py`, `tests/mixed/*`.
Edited (additive, inert when the switch is off): `index.html`, `css/app.css`, `js/app.js`, `js/render.js`, `js/export.js`,
`js/app-samsung.js` (inspector shows the tapped cabinet), `js/samsung.js` (extra exports only), `js/config.js`
(bundled catalog, no service worker, separate storage keys), `data/catalog.json` (sandbox catalog).
`js/calc.js` is untouched.

## Tests
- `node tests/mixed/check-switch-off.js` — switch off / on-without-changes = original app output (engine, SVGs, controller ranking).
- `node tests/mixed/browser-mixed.js` — headless Chrome, desktop + phone; writes `preview/*.png` and `preview/test-results.txt`.
- Stock `tests/*.test.js`: 107/107 pass with the sandbox code + live catalog. With the sandbox catalog, 6 tests that require
  the catalog to be byte-identical to the live one fail by design (mixGroup tags + 18 sandbox cabinets).
