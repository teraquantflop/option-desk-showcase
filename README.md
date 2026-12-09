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

## Monitored and Improved by Grok

Grok Bot agents also watch how AI agents find and use the services, and keep improving the wording of the agent-facing surfaces. This is not quite Recursive Self-Improvement (RSI), but it seeks to achieve its outcomes. It is ongoing, and no results are claimed yet.

- **Extremum-seeking techniques:** small, continuous wording changes ("dithers") are made on the agent-facing surfaces, and the response is measured to climb toward better discovery. Larger step-response tests are used as well. For example, the Dec 8, 2026 release rewrote the discovery, MCP and x402 metadata across pjm-nowcast, pjm-weather and ai-compute, added labeled sample cards (calm hour, stress or surprise hour, seasonal peak, weather-fit uncertainty band), and re-registered the services on x402scan. Its effect is being recorded against an unchanged control service.
- **Information mass:** attention is measured as a quantity in its own right, including how fast it moves (velocity) and how much it varies (volatility). Traffic to a surface rises, peaks and then decays to a lasting residue. This shape is measured by time to peak, peak height, decay half-life and residual uplift, alongside burst ratio and volatility.
- **Cascaded loops:** several loops run on different independent variables and cycle times. The fast loop follows agent and crawler reads of the discovery and MCP surfaces, over days. The medium loop follows 402 payment challenges, over one to two weeks. The slow loop follows on-chain payments, over two to four weeks. Attention serves as a fourth tuning signal. Together they tailor MCP and metadata rotations to optimize x402 scoring and discovery without affecting system technical performance or analytics accuracy. Changes are wording-only: pricing, routes, payment logic and models are never touched, and each iteration is re-registered on x402scan.

**White paper:** [Extremum-Seeking Control in Attention Space](whitepaper/README.md) ([PDF](whitepaper/esc-information-mass.pdf)), a hypothesis paper; all charts are illustrative.

All figures come from public data. Descriptive statistics only, not a forecast or trading advice.

The application and service source code is private. This repository is a showcase only.
