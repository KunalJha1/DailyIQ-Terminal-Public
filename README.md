<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="public/dailyiq-brand-resources/daily-iq-topbar-logo.svg">
  <source media="(prefers-color-scheme: light)" srcset="public/dailyiq-brand-resources/daily-iq-topbar-logo-black.svg">
  <img src="public/dailyiq-brand-resources/daily-iq-topbar-logo-black.svg" alt="DailyIQ" width="320" />
</picture>

### A local-first desktop terminal for market research, technical analysis, and trading workflows.

Built with React, TypeScript, Python, FastAPI, SQLite, and Tauri.

![Python](https://img.shields.io/badge/Python-3.11--3.12-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Sidecar-009688?style=flat&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?style=flat&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat&logo=typescript&logoColor=white)
![Tauri](https://img.shields.io/badge/Tauri-Desktop-FFC131?style=flat&logo=tauri&logoColor=black)
![SQLite](https://img.shields.io/badge/SQLite-Local--first-003B57?style=flat&logo=sqlite&logoColor=white)

</div>

<img src="public/dailyiq-brand-resources/DailyIQ-Terminal-Dashboard.png" alt="DailyIQ desktop dashboard with a live watchlist, multi-timeframe technical table, chart, options snapshot, screener, and sector heatmap" width="100%" />

## Overview

DailyIQ is a full-stack desktop application that brings live market monitoring, charting, technical research, options analytics, portfolio workflows, and sector-level discovery into one configurable workspace. It is designed around a local data cache so the interface remains responsive and useful when market-data providers are slow or unavailable.

The project demonstrates end-to-end product engineering: a custom charting surface and component workspace, a native desktop host, a Python market-data service with background workers, and a durable local data model.

| Desktop experience | Data and analytics | Market connectivity |
| --- | --- | --- |
| Tauri shell with a React/TypeScript workspace | FastAPI sidecar, pandas/numpy/scipy, SQLite | Interactive Brokers with Yahoo Finance and optional Finnhub fallbacks |

## What I built

- A modular, multi-tab trading workspace with linked symbols, resizable panels, persistent layouts, and import/exportable workspace state.
- A custom TypeScript chart engine with multiple chart types, pan/zoom, crosshair tooling, sub-panes, and 41 registered indicators and strategies.
- A local FastAPI service that coordinates historical data, quotes, technical scores, options chains, portfolio data, and SQLite caching.
- Background workers for live watchlists, market snapshots, technical-score calculation, options collection, and valuation enrichment.
- Technical scoring across intraday and daily/weekly timeframes, surfaced in charts, watchlists, screeners, and heatmaps.
- Options analytics with locally computed Black-Scholes Greeks and implied volatility fallbacks.
- Market discovery views including a sector heatmap, screener, watchlists, and chart-driven research workflows.

## Product tour

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="public/dailyiq-brand-resources/DailyIQ-Terminal-Screener.png" alt="DailyIQ screener view" width="100%" />
      <p><strong>Screener and charting</strong><br />Filter a market universe, inspect technical verdicts, and move directly into detailed chart analysis.</p>
    </td>
    <td width="50%" valign="top">
      <img src="public/dailyiq-brand-resources/Dailyiq-Terminal-Options-Pane.png" alt="DailyIQ options analysis view" width="100%" />
      <p><strong>Options research</strong><br />Review expiration snapshots, support and resistance, implied move, risk metrics, and options-chain context.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="public/dailyiq-brand-resources/DailyIQ-Terminal-Heatmap.png" alt="DailyIQ sector heatmap view" width="100%" />
      <p><strong>Sector heatmap</strong><br />Explore a market-cap-weighted market view, grouped by sector and enriched with price and technical context.</p>
    </td>
    <td width="50%" valign="top">
      <img src="public/dailyiq-brand-resources/DailyIQ-Terminal-Fundamentals.png" alt="DailyIQ fundamentals view" width="100%" />
      <p><strong>Fundamental context</strong><br />Pair price action and technical signals with company-level financial and valuation research.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="public/dailyiq-brand-resources/DailyIQ-Terminal-Financials.png" alt="DailyIQ company financials view" width="100%" />
      <p><strong>Company financials</strong><br />Review financial statements, earnings context, valuation signals, and data sourced from regulatory filings.</p>
    </td>
    <td width="50%" valign="top">
      <img src="public/dailyiq-brand-resources/DailyIQ-Terminal-Add-Indicator-Pane.png" alt="DailyIQ add indicator pane" width="100%" />
      <p><strong>Custom technical workspace</strong><br />Add and configure studies directly in the charting workflow, including dedicated indicator panes.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="public/dailyiq-brand-resources/DailyIQ-Terminal-Momentum-Screneer.png" alt="DailyIQ momentum screener view" width="100%" />
      <p><strong>Momentum discovery</strong><br />Rank and investigate momentum candidates with technical, liquidity, and short-interest context.</p>
    </td>
    <td width="50%" valign="top">
      <img src="public/dailyiq-brand-resources/DailyIQ-Terminal-Sector-Rotation.png" alt="DailyIQ sector rotation view" width="100%" />
      <p><strong>Sector rotation</strong><br />Track relative strength, money-flow proxies, and leadership across sectors, industries, and stocks.</p>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <img src="public/dailyiq-brand-resources/DailyIQ-Terminal-Poltics-and-Insiders.png" alt="DailyIQ politics and insider trading view" width="100%" />
      <p><strong>Politics and insiders</strong><br />Bring SEC insider transactions together with congressional and executive-branch disclosure research.</p>
    </td>
  </tr>
</table>

## Architecture

```mermaid
flowchart TB
    subgraph DESKTOP[DailyIQ desktop application]
        UI[React + TypeScript UI<br/>Dashboard · Charts · Screeners · Heatmap · Research]
        HOST[Tauri host<br/>Process supervision · native APIs · OAuth callback]
        API[FastAPI sidecar<br/>Local REST API · orchestration · WebSocket data]
        MARKET[Market-data worker<br/>Watchlists · live quotes · historical bars · options]
        RESEARCH[Research workers<br/>Technicals · financials · politics · valuations · sector rotation]
        DB[(SQLite application store<br/>OHLCV · snapshots · scores · options · filings · workspace)]

        UI <--> HOST
        UI <-->|localhost HTTP| API
        HOST -->|starts and monitors| API
        HOST -->|starts and monitors| MARKET
        HOST -->|starts and monitors| RESEARCH
        API <--> DB
        MARKET <--> DB
        RESEARCH <--> DB
        API <--> MARKET
        API <--> RESEARCH
    end

    IBKR[Interactive Brokers<br/>TWS / Gateway]
    DAILYIQ[DailyIQ API<br/>REST data + live-price WebSocket]
    YAHOO[Yahoo Finance]
    FINNHUB[Finnhub]
    SEC[SEC EDGAR<br/>Company facts · filings · Forms 4/5]
    FINRA[FINRA<br/>Biweekly short interest]
    GOV[House · Senate · White House<br/>Disclosure sources]

    MARKET <--> IBKR
    MARKET <--> DAILYIQ
    MARKET <--> YAHOO
    MARKET <--> FINNHUB
    RESEARCH <--> DAILYIQ
    RESEARCH <--> SEC
    RESEARCH <--> FINRA
    RESEARCH <--> GOV
```

The Tauri host owns process lifecycle and desktop-only features, while the React application talks to the FastAPI sidecar over localhost. The sidecar coordinates the market and research workers, which normalize provider data into SQLite for the UI to query. This separates the interface from long-running collection, analysis, and regulatory-data ingestion work while preserving a fast local experience.

## Technical highlights

### Local-first market data

Interactive Brokers is the primary data path. Cached market snapshots allow the app to keep rendering during provider interruptions, while Yahoo Finance and optionally Finnhub can provide fallback coverage. Active-symbol tracking keeps refresh work focused on the watchlists and views a user is actually using.

### Charting, indicators, and simulation

The charting engine is built in TypeScript rather than embedded from a hosted chart product. It supports candles, line, area, bar, Heikin-Ashi, and volume-weighted views, plus overlays and detachable indicator panes. The same indicator ecosystem powers multi-timeframe scoring and a simulation engine for bar-by-bar strategy replay.

### Options analytics

Options chains are collected from supported providers and stored as local snapshots. When provider Greeks are incomplete, the backend calculates delta, gamma, theta, vega, rho, and implied volatility locally using vectorized Black-Scholes workflows and numerical fallbacks.

### Research workflows

Watchlists, screeners, heatmaps, portfolio views, and fundamentals views share symbol context so a researcher can go from broad market discovery to a focused instrument view without leaving the workspace.

## Technology stack

| Area | Tools |
| --- | --- |
| Desktop application | Tauri 1, Rust |
| Frontend | React 18, TypeScript 5, Vite, React Router |
| Backend | Python 3.11–3.12, FastAPI, Uvicorn |
| Analytics | pandas, numpy, scipy |
| Persistence | SQLite with local application storage |
| Market data | Interactive Brokers, Yahoo Finance, optional Finnhub |

## File tree

```text
.
├── src/                         React application
│   ├── chart/                   Custom chart engine, indicators, strategies, and overlays
│   ├── components/              Reusable workspace and market-data components
│   ├── pages/                   Dashboard, charting, options, screeners, financials, and research views
│   └── lib/                     Client-side data hooks, state, and desktop integrations
├── src-tauri/
│   ├── src/main.rs              Native host, process supervisor, TWS detection, and OAuth callback
│   └── tauri.conf.json          Desktop packaging and runtime configuration
├── backend/
│   ├── main.py                  FastAPI application and local API surface
│   ├── worker_watchlist.py      Live quotes, market snapshots, and provider fallback handling
│   ├── worker_financials.py     SEC financials, FINRA short interest, and enrichment scheduler
│   ├── worker_politics.py       Insider and public-disclosure collection scheduler
│   ├── technicals.py            Indicator calculation and multi-timeframe scoring
│   ├── historical.py            Historical OHLCV retrieval and local caching
│   ├── options_*.py             Options-chain collection and analytics
│   ├── pull_*.py                SEC, FINRA, congressional, and executive disclosure ingestors
│   ├── schema.py                SQLite schema and migrations
│   └── tests/                   Backend regression and integration tests
├── data/                        Static ticker metadata and development settings
├── public/dailyiq-brand-resources/
│                               README screenshots, branding, and symbol logos
├── scripts/                     Development and backend setup helpers
└── README.md
```

## Notes

DailyIQ is a research and analytics workspace, not investment advice. Market data can be delayed, incomplete, or unavailable depending on provider configuration and market session.
