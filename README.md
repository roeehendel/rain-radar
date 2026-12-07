# Rain radar (Israel, 5-minute IMS radar)

Roee asked (2026-12-07) for a home-screen icon on his Android phone that opens only the Israel 5-minute rain radar, full screen, like the "מכ"ם גשם 5 דקתי" on weather2day.co.il. weather2day's own install opens its main page, and its map-only embed shows a different radar, so this is our own page.

The top comment in index.html explains the data source and each decision.

## Hosting

A static site on GitHub Pages from the main branch root, no build step: https://roeehendel.github.io/rain-radar/

To install on the phone: open the URL in Chrome, three-dot menu, Install app. The icon opens the map full screen with no address bar.
