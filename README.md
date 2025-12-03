# Unimer Group — AI Decision Platform Demo

An interactive, front‑end demo for market evaluation, financial forecasting, and expansion strategy. Built with vanilla HTML/CSS/JS for easy deployment on GitHub Pages or any static host.

## Highlights

- Netflix‑style authentication with role handling (Admin, Analyst, Executive)
- Professional blue/white theme with Unimer branding
- Dedicated pages for Market Evaluation, Financial Forecasts, and Expansion Strategy
- Client‑side AI‑like scoring, charts with axes, and Gantt‑style timeline
- Scenarios saved locally via `localStorage` (no backend required)

## Tech Stack

- HTML5, CSS3 (custom), JavaScript (vanilla)
- Canvas for charts (no external libraries)
- LocalStorage for scenario persistence
- Optional local dev server: Python `http.server`

## Project Structure

- `index.html` — Login, Dashboard, Governance, Export, and links to modules
- `market.html` — Market Evaluation module
- `finance.html` — Financial Simulator & Forecasts
- `expansion.html` — Expansion Strategy module
- `logo-1.png` — Unimer logo
- `README.md` — Documentation

## Running Locally

### Option A: Double‑click
- Open `index.html` directly in the browser

### Option B: Local server (recommended)
- Windows/macOS/Linux with Python installed:

```bash
python -m http.server 8000
```

- Open `http://localhost:8000/index.html`

## Authentication & Roles

- Normal login: email `demo@example.com` and password `demo123` → Admin
- SSO login: code `1234` + email + role (Admin/Analyst/Executive)
- Role effects:
  - Admin: full access
  - Analyst: full access
  - Executive: read‑only (inputs disabled, primary actions hidden)

## Visual Theme

- Primary blue: `#1E5BFF`
- Headers: solid blue bar; white brand and actions
- Cards: white panels with soft borders and shadows; rounded corners 12–16px

## Modules

### Market Evaluation (`market.html`)

- Inputs: market activity, currency structure, competition tier, sardine volume, demographics, health sensitivity, logistics feasibility
- AI Scoring Cards: Competitive, Demand, Regulatory, Currency Safety, Health Profile, Logistics Accessibility
- Gauge: Market Attractiveness Score (0–100)
- Ranking: Top four always include Poland, Brazil, Pakistan, Turkey with believable metric deltas
- Actions: Export, Compare Scenarios, Save Scenario

### Financial Forecasts (`finance.html`)

- Inputs: expected demand, feed costs, sardine costs, logistics, competition‑adjusted price, FX impacts
- Pipeline summary stub: market‑adjusted forecasting, scenarios, sensitivity, elasticity, abnormal events
- Outputs: revenue projections, profitability curves, cost‑per‑ton, margin stability index, recommended pricing
- Charts: canvas line charts with X/Y axes, ticks, and formatted labels (months 1–12; values in k/M when large)
- Actions: Save Scenario, Compare Scenarios, Export PDF

### Expansion Strategy (`expansion.html`)

- Inputs: market shortlist, strategic preference, budget, timeline, logistics partners
- AI Deliverables: prioritization, entry strategy, regulatory timeline, initial volume, partnerships, currency mitigation
- Timeline: Gantt‑style grid by month
- KPIs: country readiness, expected volume, time‑to‑entry, currency risk
- Actions: Save Scenario, Compare Scenarios, Export PDF

## Data & Persistence

- All data is generated client‑side for demo purposes
- Scenarios are appended to `localStorage` under `app_scenarios`
- Export (CSV/PDF) actions operate on current scenario state

## Deploying to GitHub Pages

1. Push this repository to GitHub
2. In the repository settings, enable GitHub Pages with Source = `main` and Folder = `/ (root)`
3. Access your site at the Pages URL (typically `https://<user>.github.io/<repo>/`)

Relative links are used, so all pages (`index.html`, `market.html`, `finance.html`, `expansion.html`) work on GitHub Pages without changes.

## Customization

- Change header color or accents by editing CSS variables in each file:
  - `:root { --primary: #1E5BFF; --navy: #0A1A2F; }`
- Update logo by replacing `logo-1.png` and keeping the same filename
- Adjust scoring weights and chart ranges in the module scripts to fit real models

## Notes

- This is a front‑end demo; replace the mock logic with real services or APIs as needed
- Avoid storing sensitive data in `localStorage` in production

