# ACCESS NYC Mobility Equity Explorer

**🏆 Audience Choice Award — The Knowledge House Hackathon, June 2026**

A two-sided civic-tech platform exposing NYC subway accessibility inequity — 
built solo in 4 days using Claude AI as my primary development partner.

## The finding

Two of every three NYC subway stations turn wheelchair users away. 
Manhattan is 42% accessible. Brooklyn is 25%. Drill down to specific 
neighborhoods and the gap nearly doubles — 26.8 points between the 
best-served corridor (Lexington Av) and the worst-served (West End, Brooklyn).

## Try the demos

- **[Equity Dashboard](https://ideaignitor.github.io/access-nyc-mobility-equity/dashboard.html)** — What NYC DOT and MTA accessibility officers would see. Live MTA + NYC 311 data pulls, borough rankings, neighborhood corridors, and a prioritized investment queue.
- **[AccessNY Rider App](https://ideaignitor.github.io/access-nyc-mobility-equity/accessny_app.html)** — What disabled New Yorkers would carry in their pocket. Fully clickable prototype — try the Trips → Report → Map flow to see the loop close.

Both open directly in your browser — no download, no sign-in required.

## What's in this repo

- **`NYC_Mobility_Equity_Explorer.pdf`** — 14-slide pitch deck (3-minute version)
- **`dashboard.html`** — Interactive equity dashboard (live version) — click "Pull live MTA data" or "Pull live 311 data" inside the app to see real fetches from data.ny.gov and data.cityofnewyork.us
- **`accessny_app.html`** — Fully clickable rider app prototype (AccessNY) with real-time elevator status, 24-hour community ratings, one-tap 311 hazard reporting workflow, and backup ride options
- **`charts.html`** — Source file for the three data visualizations (borough ranking, equity gap, neighborhood corridors)
- **`dashboard_for_slide.png`** — Static dashboard image used in the pitch deck
- **`graph_equity_gap.png`, `graph_neighborhood_lines.png`** — Chart images from the deck
- **`PITCH_SCRIPT_3MIN.md`** — 3-minute pitch script with talking points per slide
- **`VIDEO_STORYBOARD.md`** — 30-second promotional video storyboard

## Data sources (all public)

- MTA NYC Transit Subway Station Accessibility (data.ny.gov)
- MTA Elevator & Escalator Availability (data.ny.gov)
- NYC 311 Sidewalk/Curb/Highway Condition (data.cityofnewyork.us)

## Built with

- Claude AI (primary development partner)
- HTML, CSS, JavaScript (frontend prototypes)
- Python + pandas (data analysis, scoring engine)
- Leaflet, Chart.js (dashboard visualization)
- pptxgenjs (deck generation)

## About

Built by [Kay Richardson](https://kayrichardson.co) — solo founder of 
Next of Kin Plan (NOKP) and O'Riio. Established speaker, author, and 
former licensed occupational therapy practitioner.

If you're at NYC DOT, MTA, NYC Council, or a partner org that should 
see this platform — please reach out.
