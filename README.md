# Lookout website designer panel

The built `lookout-panel.js` for the EDGE Lookout website designer: the "Design your site" panel
that runs on the Lookout template sites (Halo, Double Down and Asphalt) and hands
the customer's choices to the Website Request form on each template.

Served by GitHub Pages at a fixed address the template sites load:

    https://edge-support-stuff.github.io/lookout-panel/lookout-panel.js

## Why this repo is public

This file was already public. It was previously hosted at
`https://edge-lookout.squarespace.com/s/lookout-panel-hc8j.js` (a public Squarespace file link),
and every visitor to a Lookout template site downloads it. It holds no keys, passwords or customer
data. GitHub Pages on this org's plan needs a public repo, so only the built file lives here. The
source, tests and notes are in the private repo `EDGE-Support-Stuff/lookout-configurator`.

## Releasing a new build

1. Build: `node build.mjs dist/lookout-panel.js` in the source repo.
2. Copy it over `lookout-panel.js` here, commit, push to `main`.
3. Pages updates in about a minute; browsers may keep the old copy for up to 10 minutes.

No Squarespace change is needed for a release. The template sites keep the same script line.

## Banner videos: videos/

Free clips from Pexels (Pexels license: free to use, no credit needed), offered in the designer for a template whose
banner is a video (Asphalt). Each is cut to a loop of 12 seconds or less with no sound:

- `pexels-<id>.mp4`: 1080p, the file the site builder uploads to the banner.
- `pexels-<id>-720.mp4`: a small copy the designer plays as the preview.
- `pexels-<id>.jpg` and `thumbs/pexels-<id>.jpg`: a still and the picker tile.

The clip pages are `https://www.pexels.com/video/<id>/`.

## Third-party file: heic-to.js

`heic-to.js` is the unmodified browser build (`dist/iife/heic-to.js`) of
[heic-to](https://github.com/hoppergee/heic-to) 1.6.7, which wraps libheif 1.23.7. It is licensed under
the GNU LGPL 3.0; see `heic-to.LICENSE`. The panel loads it only when a customer picks an iPhone HEIC
photo, to turn it into a JPEG in their browser. Copy a new version from the source repo's `vendor/`
folder only when heic-to is updated.
