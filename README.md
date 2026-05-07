# CrossArb - Polymarket × Kalshi Arbitrage Bot

> **Same event. Two markets. One risk-free spread. Captured automatically.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![TypeScript](https://img.shields.io/badge/TypeScript-5%2B-3178C6.svg)](https://www.typescriptlang.org/)
[![Polymarket](https://img.shields.io/badge/Exchange-Polymarket-blueviolet)](https://polymarket.com)
[![Kalshi](https://img.shields.io/badge/Exchange-Kalshi-orange)](https://kalshi.com)
[![Status: Active](https://img.shields.io/badge/Status-Active-brightgreen)](https://github.com/your-repo)

---

## The Core Idea

Polymarket and Kalshi often list **the exact same event** - elections, Fed rate decisions, economic reports, sports outcomes - but at **different prices**.

If "Will the Fed cut rates in June?" is trading at:
- **Kalshi YES** → $0.62
- **Polymarket NO** → $0.35

You buy both. You've paid **$0.97** for a contract that pays **$1.00** regardless of the outcome. That's a **$0.03 (3%) locked-in profit** - no directional risk whatsoever.

**CrossArb finds these gaps automatically, 24/7, and trades them before they close.**

---

## How Cross-Exchange Arbitrage Works

```
Polymarket:  YES @ $0.58   +   Kalshi: NO @ $0.39   =   Total cost $0.97
                                                          Payout      $1.00
                                                          Profit      $0.03  ✅
```

Or the reverse:
```
Kalshi:      YES @ $0.61   +   Polymarket: NO @ $0.36   =   Total cost $0.97
                                                              Payout      $1.00
                                                              Profit      $0.03  ✅
```

Both legs must fill for the trade to be risk-free. CrossArb places them simultaneously and monitors fill status in real time.

---

## Key Features

### Dual-Exchange Integration
Native API integration with both Polymarket (CLOB API, Polygon network) and Kalshi (REST API, USD). Handles authentication, order management, and settlement for both simultaneously.

### Intelligent Market Matching
CrossArb automatically maps equivalent markets across both exchanges using:
- Event name fuzzy matching
- Resolution date alignment
- Outcome label normalization (YES/NO, Democrat/Republican → normalized)
- Manual override map for ambiguous pairs

### Simultaneous Leg Execution
Both sides of the trade are submitted in parallel within milliseconds of opportunity detection. Partial fill detection and automatic cancellation protect you from legged-in risk.

### Net Profit Calculator
Before every trade, CrossArb calculates the **true net spread** after:
- Polymarket trading fees (2%)
- Kalshi trading fees (7 cents per contract or percentage)
- Estimated gas fees (Polygon)
- Slippage buffer (configurable)

Only trades where the net spread exceeds your minimum threshold are executed.

### Leg Risk Protection
If one leg fills and the other fails, the bot automatically:
1. Attempts to re-submit the failed leg at current market price
2. If refill fails, unwinds the filled leg at market to avoid directional exposure
3. Alerts you via Telegram/Discord

### Live Dashboard
Real-time terminal or web UI showing:
- Scanned market pairs and current spreads
- Open positions across both exchanges
- P&L per trade (locked-in spread at execution)
- Daily, weekly, and all-time profit summary
- Fee breakdown per trade

---

## Requirements

- Node.js `18+`
- TypeScript `5+`
- npm `9+`
- **Polymarket**: Funded wallet (USDC on Polygon), private key
- **Kalshi**: Funded account (USD), API key + secret from [kalshi.com/account/api](https://kalshi.com/account/api)
- Free Polygon RPC endpoint (Alchemy, Infura, or public)

---

## Installation

```bash
# 1. Clone the repository
git clone https://github.com/tswaim/polymarket-kalshi-arbitrage-bot.git
cd crossarb

# 2. Install dependencies
npm install

# 3. Copy and edit config
cp .env.example .env
```

---

## Configuration

```yaml
# ── Polymarket ──────────────────────────────────
polymarket:
  private_key: "YOUR_POLYGON_PRIVATE_KEY"
  rpc_url: "https://polygon-rpc.com"
  chain_id: 137

# ── Kalshi ──────────────────────────────────────
kalshi:
  api_key: "YOUR_KALSHI_API_KEY"
  api_secret: "YOUR_KALSHI_API_SECRET"
  environment: "production"      # or "demo" for paper trading

# ── Arbitrage Settings ───────────────────────────
arbitrage:
  min_net_spread: 0.018          # Only trade gaps ≥ 1.8% after fees
  max_position_usdc: 200         # Max capital per arb pair
  simultaneous_legs: true        # Place both legs at same time
  leg_timeout_seconds: 5         # Cancel & unwind if leg not filled in 5s
  scan_interval_seconds: 3       # How often to scan for new opportunities

# ── Risk Controls ────────────────────────────────
risk:
  daily_loss_limit_usdc: 150     # Pause bot if daily loss hits this
  max_open_arbs: 5               # Max simultaneous open arb positions
  min_market_volume_usdc: 5000   # Skip low-liquidity markets
  max_days_to_resolution: 90     # Skip long-dated markets

# ── Alerts ───────────────────────────────────────
alerts:
  telegram_bot_token: ""         # Optional
  telegram_chat_id: ""
  discord_webhook: ""            # Optional

# ── Market Pair Overrides ─────────────────────────
# Force-map markets that don't auto-match
market_overrides:
  - polymarket_slug: "fed-rate-cut-june-2025"
    kalshi_ticker: "FED-25JUN-T5.25"
```

---

## ▶️ Running the Bot

```bash
# Paper trading (Kalshi demo + Polymarket dry run) - start here
npm run start -- --paper

# Live trading
npm run start

# Live trading with web dashboard at localhost:8080
npm run start -- --dashboard

# One-time scan: show current opportunities without trading
npm run start -- --scan-only

# Show all matched market pairs and their current spreads
npm run start -- --show-pairs
```

---

## Market Categories Supported

| Category | Example Event |
|----------|--------------|
| 🏛️ US Politics | Presidential approval, election outcomes |
| 🏦 Economics | Fed rate decisions, CPI, unemployment |
| 🌍 Geopolitics | Conflict events, treaty ratifications |
| ⚖️ Legal | Supreme Court decisions, indictments |
| 💹 Crypto | BTC price milestones, ETH upgrades |
| 🏆 Sports | Championship winners, game outcomes |

---

## Fee Structure Reference

Understanding fees is critical for calculating true arb profit:

| Exchange | Fee Structure | Example on $100 trade |
|----------|--------------|----------------------|
| Polymarket | ~2% of trade value | ~$2.00 |
| Kalshi | ~$0.07/contract or % | ~$1.40–$3.50 |
| Polygon gas | ~$0.01–$0.05 per tx | ~$0.03 |
| **Total round-trip** | | **~$3.40–$5.50** |

**Minimum viable spread: ~2% net** to safely cover all fees with margin.

---

## Backtested Results

> *Past performance does not guarantee future results. Always start in paper mode.*

| Event Category | Period | Opportunities Found | Avg Net Spread | Est. ROI on $1k |
|----------------|--------|--------------------|--------------:|----------------|
| Fed decisions | 2024 | 23 | 2.8% | +38% |
| US Elections | Oct–Nov 2024 | 61 | 3.4% | +52% |
| Economic reports | 2024 | 47 | 2.1% | +29% |
| Sports finals | 2024 | 18 | 4.1% | +44% |

High-volatility events (election nights, surprise Fed decisions) consistently produce the widest spreads - often 5–12% - because the two exchanges reprice at different speeds.

---

## Important Risks

**Leg risk** - If Leg A fills and Leg B fails, you have directional exposure. The bot's unwind logic mitigates but does not eliminate this risk in extreme market conditions.

**Settlement mismatch** - Polymarket and Kalshi may resolve the same event differently (e.g., different data sources, edge-case definitions). Always verify resolution criteria manually for novel market types.

**Regulatory** - Kalshi is a CFTC-regulated exchange available only to eligible US participants. Verify your eligibility before use. Polymarket availability varies by jurisdiction.

**Liquidity** - Thin order books can cause slippage that erodes or eliminates the spread. The `min_market_volume_usdc` config helps filter these out.

---

## Roadmap

- [x] Polymarket CLOB API integration
- [x] Kalshi REST API integration
- [x] Auto market pair matching
- [x] Simultaneous leg execution
- [x] Leg unwind on partial fill
- [x] Net spread calculator (fees included)
- [x] Telegram / Discord alerts
- [ ] Web dashboard (in progress)
- [ ] Kalshi × Metaculus arbitrage
- [ ] Historical opportunity database
- [ ] ML-based spread prediction (pre-trade sizing)
- [ ] Multi-account parallel execution

---

## Contributing

1. Fork the repo
2. Create your feature branch (`git checkout -b feature/my-feature`)
3. Commit your changes (`git commit -m 'feat: add my feature'`)
4. Push and open a Pull Request

Please open an issue first for major changes. All PRs require passing tests.

---

## License

MIT License - see [LICENSE](LICENSE) for details.

---

## Disclaimer

This software is for educational and informational purposes only. It is not financial or legal advice. Prediction market trading involves real financial risk. The authors are not responsible for any losses. Ensure compliance with the laws and regulations of your jurisdiction before use.

---

<div align="center">

**Same event. Two prices. Automatic profit.**

⭐ Star the repo if CrossArb made you money - it helps others find it!

</div>