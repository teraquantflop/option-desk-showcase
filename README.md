# Option Desk

Option Desk is a mobile and web app for US wholesale power markets, built with Grok. It turns free public grid data (EIA-930 demand and interchange, NOAA/NWS weather) into plain-language views of load, weather and tail risk for the PJM market.

The app sits on top of a small fleet of pay-per-call data services that use the x402 protocol, so AI agents can pay per call in USDC for the same data the app shows.

## Screens

| Demand history | Tail odds | Load TV |
|---|---|---|
| ![Demand history](screenshots/demand-history.png) | ![Tail odds](screenshots/tail-odds.png) | ![Load TV](screenshots/load-tv.png) |

- **Demand history:** the East-West demand gap across PJM subregions, with a trailing 90-day P10–P90 band for each hour block, so you can see at a glance when the grid is unusually lopsided.
- **Tail odds:** how often load surprises reach 3 and 6 standard deviations, compared with what a normal distribution would predict. It runs in shadow mode, checked against what actually happened, and clearly says when the feed is stale instead of showing old numbers.
- **Load TV:** a video briefing on grid conditions, in two forms. In the app, the Grok API generates a clip on demand from the latest data, for the most timely view possible. A longer narrated episode is also published periodically on YouTube. The presenters are generated with Grok Imagine, with load, surprise and weather overlays from public data.

## Built with Grok

- **Grok Build** cloud agents wrote, tested and reviewed most of the code across the app and services.
- **Grok Imagine** generates the Load TV presenters.
- **Grok Bot** agents run the daily operations: data checks, the Load TV render and upload, fleet health scans and market research.

All figures come from public data. Descriptive statistics only, not a forecast or trading advice.

The application and service source code is private. This repository is a showcase only.
