# QGraft mockups

Mockups of the QGraft market: the operator portal (nodes, GPU and CPU rentals with the DevKit template,
lineages, training, tests, checks and money) and the QGraft app (chat sessions and wallet).

- `site/` - the plain-HTML build, as on GitHub Pages. Open `site/index.html`, or serve the folder:
  `cd site && python3 -m http.server 8000`, then http://localhost:8000. `site/market/` is the portal,
  `site/app/` the app; `dc-lite.js` is the small runtime that makes the chips and tabs work.
- `design-source/` - the Claude Design canvas pages (`*.dc.html` + `canvas.json`) the site is built from.

Data on the market pages comes from qgraft-sim's v8 run. Banners mark what is placeholder (QRig machines
and prices, training progress). The DevKit job results on the GPU rentals page are real runs.

By 0racl-lab.
