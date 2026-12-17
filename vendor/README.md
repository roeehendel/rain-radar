# Vendored libraries

Every script, stylesheet and font the page uses is served from this folder, not from a CDN at run time.
Why (2026-12-17, Roee: "The rain radar page is down?"): the page loaded 6 libraries from unpkg.com, one of
them failed to run on a first load, and the whole map stayed blank at "loading". Only data stays remote:
OpenFreeMap tiles and the IMS radar images.

Files are byte-for-byte copies of the published packages (no edits), in folders named `<package>-<version>`:

| Folder | Source |
|---|---|
| leaflet-1.9.4 | https://unpkg.com/leaflet@1.9.4/dist/ (leaflet.js, leaflet.css, images/) |
| leaflet.locatecontrol-0.91.0 | https://unpkg.com/leaflet.locatecontrol@0.91.0/dist/ (L.Control.Locate.min.js, .min.css) |
| leaflet-control-geocoder-42.0.0 | https://unpkg.com/leaflet-control-geocoder@42.0.0/dist/ (Control.Geocoder.js, .css) |
| leaflet-easybutton-2.4.0 | https://unpkg.com/leaflet-easybutton@2.4.0/src/ (easy-button.js, .css) |
| maplibre-gl-5.24.1 | https://unpkg.com/maplibre-gl@5.24.1/dist/ (maplibre-gl.js, .css) |
| maplibre-gl-leaflet-0.1.4 | https://unpkg.com/@maplibre/maplibre-gl-leaflet@0.1.4/leaflet-maplibre-gl.js |
| mapbox-gl-rtl-text-0.3.0 | https://unpkg.com/@mapbox/mapbox-gl-rtl-text@0.3.0/dist/mapbox-gl-rtl-text.js |
| material-symbols-home-v391 | Google Fonts, Material Symbols Outlined (opsz 24, wght 400, FILL 0, GRAD 0) subset to the `home` icon, font v391. The CSS is Google's, with the font URL pointed at the local home.woff2. |

The `//# sourceMappingURL` lines point at map files that are not copied: they matter only in DevTools.

## Updating one

1. Download the new version's files from the same unpkg path with the new version number into a new
   `<package>-<new version>` folder, and trash the old folder.
2. Change the matching `<link>` or `<script>` path in index.html (and the RTL plugin path in its script).
3. For the icon font: fetch the Google Fonts css2 URL above with a Chrome User-Agent, download the woff2 it
   names to `home.woff2`, and rename the folder to the new font version (the `v=` in the woff2 URL).
4. Load the page and check the map, radar, slider and the three buttons.
