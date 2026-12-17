# Rain radar (Israel, 5-minute IMS radar)

Roee asked (2026-12-07) for a home-screen icon on his Android phone that opens only the Israel 5-minute rain radar, full screen, like the "מכ"ם גשם 5 דקתי" on weather2day.co.il. weather2day's own install opens its main page, and its map-only embed shows a different radar, so this is our own page.

The top comment in index.html explains the data source and each decision. Every library is served from `vendor/` (where each came from and how to update it: vendor/README.md). Only the map tiles and the IMS radar images load from other sites.

## Hosting

A static site, no build step, served at https://rain.roeehendel.com/ (tailnet only, like Roee's other apps) by the `rain_radar` add-on in roeehendel/ha-config, which pulls this repo's main branch every 5 minutes. Roee asked (2026-12-10): "Why is it githubio and not my domain?"

To install on the phone: open the URL in Chrome, three-dot menu, Install app. The icon opens the map full screen with no address bar.
