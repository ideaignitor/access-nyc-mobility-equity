# ACCESS NYC Mobility Equity Explorer

**🏆 Audience Choice Award — The Knowledge House Hackathon, June 2026**

A two-sided civic-tech platform exposing NYC subway accessibility inequity — 
built solo in 4 days using Claude AI as my primary development partner.

## The finding

Two of every three NYC subway stations turn wheelchair users away. 
Manhattan is 42% accessible. Brooklyn is 25%. Drill down to specific 
neighborhoods and the gap nearly doubles — 26.8 points between the 
best-served corridor (Lexington Av) and the worst-served (West End, Brooklyn).

## What's in this repo

- **`NYC_Mobility_Equity_Explorer.pdf`** — 14-slide pitch deck (3-minute version)
- **`dashboard_for_slide.png`** — Interactive equity dashboard for city agencies. 
  Live MTA + NYC 311 data. Borough rankings, neighborhood corridors, 
  and a prioritized investment queue.
- **`accessny_app.html`** — Fully clickable rider app prototype (AccessNY). 
  Real-time elevator status, 24-hour community ratings, one-tap 311 
  hazard reporting, backup ride options.
- **`charts.html`** — Source file for the three data visualizations 
  (borough ranking, equity gap, neighborhood corridors).
- **`PITCH_SCRIPT_3MIN.md`** — 3-minute pitch script with talking points per slide.
- **`VIDEO_STORYBOARD.md`** — 30-second promotional video storyboard.

## Try the demos

- **The equity dashboard:** Open `dashboard.html` in any browser. 
  Click "Pull live MTA data" or "Pull live 311 data" to see live data 
  fetches from data.ny.gov and data.cityofnewyork.us.
- **The rider app:** Open `accessny_app.html` in any browser. 
  Fully clickable — try the Trips → Report → Map flow to see the loop close.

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
Next of Kin Plan (NOKP) and O'Riio. Solo builder, established speaker, 
former licensed occupational therapy practitioner.

If you're at NYC DOT, MTA, NYC Council, or a partner org that should 
see this platform — please reach out.
