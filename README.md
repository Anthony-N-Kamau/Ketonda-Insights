<div align="center">

# Ketonda Insights

**Risk and investment intelligence for people making decisions with real capital behind them.**

![Status](https://img.shields.io/badge/status-in%20development-orange)
![Built with](https://img.shields.io/badge/built%20with-HTML%20%7C%20CSS%20%7C%20JavaScript-blue)
![Hosted on](https://img.shields.io/badge/hosted%20on-Cloudflare%20Pages-F38020)

</div>

> **Note:** Ketonda Insights is currently in development. Features and content may change.

---

## Table of Contents

- [About](#about)
- [Aims](#aims)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Deployment](#deployment)
- [Roadmap](#roadmap)
- [Disclaimer](#disclaimer)

---

## About

Ketonda Insights is a website that helps people think through a plan before they commit money to it. You describe a plan in plain words and get a ranked view of the risks. The site also explains the main ways to invest, with a calculator for each.

## Aims

1. **Risk assessment:** provide qualitative and quantitative risk assessment through our risk intelligence assistant.
2. **Investment insights:** provide investment knowledge and insights across:
   - Equity securities
   - Debt securities
   - Hybrid securities
   - Derivatives
   - Pooled funds
   - Asset-backed securities
   - Cash and money markets
   - Alternative investments, such as real estate, commodities, collectibles and crypto assets

## Features

- **Risk intelligence assistant:** describe a plan and get a risk score, capital at risk, a risk matrix and a ranked risk list
- **Stress testing:** see how the score changes in better or worse conditions
- **Saved scenarios, comparison and reports**
- **Investment intelligence:** a guide and live calculator for each asset class
- **Learn library:** plain-language explanations of risk types, with real examples
- **Light and dark theme**

## Tech Stack

| Area | Tool |
|---|---|
| Front end | HTML, CSS, JavaScript (no framework) |
| Hosting | Cloudflare Pages |
| Source control | GitHub |
| Analysis service | `/api/analyse` endpoint on the live site |

## Getting Started

No installation is needed.

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/<your-repo>.git

# 2. Open the folder
cd <your-repo>

# 3. Open index.html in your browser
```

> The risk analysis button needs the live `/api/analyse` service, so it only works on the deployed site. Everything else works when you open `index.html` directly.

## Project Structure

```text
.
├── index.html               # The website: design, pages and calculators
├── equity-research.js       # Equity research tools
├── equity-research.css      # Styling for the equity research tools
├── equity-news.js           # Equity news and company data
├── asset-guide-lessons.js   # Text for the Learn guides
└── README.md
```

Keep these files in the same folder, because `index.html` loads the others.

## Deployment

The site is deployed with Cloudflare Pages, connected to this GitHub repository.

1. Commit and push a change to GitHub.
2. Cloudflare Pages builds and publishes it automatically.
3. Refresh the site. If you still see the old version, do a hard refresh (`Cmd + Shift + R` on Mac, `Ctrl + F5` on Windows).

## Roadmap

- [x] Risk analysis with stress testing
- [x] Guides and calculators for eight asset classes
- [x] Learn library
- [ ] User accounts and permanent saving
- [ ] Industry and country benchmarks
- [ ] Shareable read-only reports
- [ ] Live market and economic data

## Disclaimer

Ketonda Insights provides AI-generated estimates and general education. It is **not** financial, legal or investment advice.
