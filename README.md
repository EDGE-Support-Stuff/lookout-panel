# Lookout website designer panel

The built `lookout-panel.js` for the EDGE Lookout website designer: the "Design your site" panel
that runs on the Lookout template sites (Halo, and later Double Down Next and Asphalt) and hands
the customer's choices to the Website Request form on the Master Template site.

Served by GitHub Pages at a fixed address the template sites load:

    https://edge-support-stuff.github.io/lookout-panel/lookout-panel.js

## Why this repo is public

This file is already public. Every visitor to a Lookout template site downloads it (before this
repo it was uploaded to Squarespace as `/s/lookout-panel-XXXX.js`). It holds no keys, passwords or
customer data. GitHub Pages on this org's free plan needs a public repo, so only the built file
lives here. The source, tests and internal notes stay in the private working folder.

## Releasing a new build

1. Build: `esbuild panel.js --minify --outfile=dist/lookout-panel.js` in the working folder.
2. Copy it over `lookout-panel.js` here, commit, push to `main`.
3. Pages updates in about a minute; browsers may keep the old copy for up to 10 minutes.

No Squarespace change is needed for a release. The template sites keep the same script line.
