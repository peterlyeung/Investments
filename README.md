# Investment Portfolio Management with Claude

A research summary of open-source projects for personal finance and investment analysis, with a focus on tools that integrate with Claude AI.

---

## Claude-Powered Investment Tools

### No API Key Required (Claude Code Plugins/Skills)

These run as Claude Code plugins or skills within your existing Claude subscription — no separate Anthropic API key needed.

| Project | Stars | What It Does |
|---------|-------|-------------|
| [claude-trading-skills](https://github.com/tradermonty/claude-trading-skills) | 1.2k | 50+ pre-built skills for market analysis, screening, and portfolio management. Integrates with Alpaca for live portfolio data. **Best starting point.** |
| [claude-equity-research](https://github.com/quant-sentiment-ai/claude-equity-research) | 479 | Generates institutional-style buy/sell/hold reports with fundamentals and technical indicators. Installable as a Claude Code plugin. |
| [financial-services-plugins](https://github.com/anthropics/financial-services-plugins) | — | Official Anthropic suite. DCF models, portfolio rebalancing, equity research, tax-loss harvesting. Integrates with Morningstar, FactSet, S&P Global, PitchBook. |
| [ai-sub-invest](https://github.com/ancs21/ai-sub-invest) | 11 | Simulates 21 analyst personas (Buffett, Munger, Graham, etc.) and aggregates signals into a consensus recommendation. |
| [InvestSkill](https://github.com/yennanliu/InvestSkill) | 30 | 18 AI-powered analysis frameworks for US stock market evaluation via Claude Code slash commands. |

### Requires Anthropic API Key

| Project | Stars | What It Does |
|---------|-------|-------------|
| [claude-investor](https://github.com/martinxu9/claude-investor) | 30 | Standalone app that pulls financial data and news, runs sentiment analysis, and generates stock rankings. Requires `ANTHROPIC_API_KEY` env var. |

---

## General Portfolio Management Tools (No AI)

For tracking, visualization, and quantitative analysis without Claude.

| Project | Stars | Stack | Best For |
|---------|-------|-------|---------|
| [Ghostfolio](https://github.com/ghostfolio/ghostfolio) | 8.3k | Angular + NestJS + PostgreSQL | Full-featured web app, multi-asset tracking, performance charts |
| [Wealthfolio](https://github.com/afadil/wealthfolio) | 7.4k | React + Rust/Tauri + SQLite | Privacy-first desktop app, all data stored locally |
| [Riskfolio-Lib](https://github.com/dcajasn/Riskfolio-Lib) | 4.1k | Python + CVXPY | Portfolio optimization (Sharpe, CVaR, Black-Litterman) |
| [Rotki](https://github.com/rotki/rotki) | 3.8k | Python + Vue | Stocks + crypto + DeFi, encrypted local storage |
| [Okama](https://github.com/mbk-dev/okama) | 231 | Python | Multi-market analysis with built-in free historical data |
| [Portfolio-Analysis](https://github.com/engineerinvestor/Portfolio-Analysis) | 38 | Python + Streamlit | Fama-French factor models, Monte Carlo, tear sheet reports |
| [Investment Funnel](https://github.com/VanekPetr/investment-funnel) | 69 | Python + Dash | Strategy backtesting with ML-based feature selection |
| [Python Portfolio Tracker](https://github.com/julian-west/python_portfolio_tracker) | 31 | Python + yfinance | Lightweight tracking from CSV, multi-brokerage support |

---

## Recommendations

| Goal | Recommended Project |
|------|-------------------|
| Get started with Claude-powered analysis | `claude-trading-skills` |
| Generate equity research reports | `claude-equity-research` |
| Multi-analyst consensus (Buffett, etc.) | `ai-sub-invest` |
| Full web portfolio dashboard | Ghostfolio |
| Privacy-first desktop app | Wealthfolio |
| Quant/Python portfolio optimization | Riskfolio-Lib |
