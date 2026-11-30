# Vayu — India's carbon exchange for everyone

Buy, hold and retire carbon credits as easily as stocks. Vayu is a simple broker app for households, MSMEs and the plants under India's Carbon Credit Trading Scheme (CCTS).

**BUILD 2036 · Frontier 02: Climate & Clean Energy** · Team Vayu · Dikshant Shekhawat (UICET, Panjab University)

**Live prototype:** https://dikshant1-cmd.github.io/vayu-carbon-exchange/ · **Demo video:** https://youtu.be/-dk7vH3XdUY

![Vayu home screen](screenshots/vayu_dashboard.png)

## The problem

Carbon is becoming an everyday asset, but buying it is opaque, low-trust and closed to most people:

- Credits are sold through consultants and brokers at hidden mark-ups.
- Buyers can't judge quality. A 2024 review in *Nature Communications* found fewer than 16% of the credits studied delivered real emission cuts.
- Households, farmers and MSMEs have no direct way to trade, while about 490 plants in 7 sectors now have targets under CCTS.

## What the prototype does

| Screen | What you can do |
|---|---|
| **Watchlist** | 10 carbon instruments (CCTS certificates, durable removals, nature projects, Indore bio-CNG credits, baskets) with live prices, search and categories |
| **Dashboard** | Index cards, holdings value chart, holdings with trend lines, top movers, most traded |
| **Instrument page** | Price chart (1D / 1W / 1M / 1Y), today's and 1-year range, credit details (registry, vintage, storage), market depth |
| **Order window** | Market and limit orders in tonnes, full charges, flat ₹20 fee, "retire after purchase" |
| **Orders · Holdings · Retired · Funds** | Open and executed orders, P&L with one-tap retire, certificate numbers, UPI top-up and statement |
| **Command bar** | Type `buy 5 ccc-36`, `sell 2 biocng-ind`, `retire 1 dac-gj` or `offset delhi goa 2` and a ready order opens |

Light and dark themes, loading skeletons, works on phones. **All prices, balances and orders are simulated.**

| Instrument page | Holdings | Retired |
|---|---|---|
| ![Instrument](screenshots/vayu_chart.png) | ![Holdings](screenshots/vayu_holdings.png) | ![Retired](screenshots/vayu_retired.png) |

## Architecture (production plan)

Agents think, plain code acts.

1. **Experience** — web, Android and iOS apps, command bar, Partner SDK ("offset this" button for payment and travel apps)
2. **AI agent layer** — Claude Agent SDK with MCP tools: Orchestrator, Market analyst, Integrity analyst, Footprint agent, Risk guard, Compliance autopilot
3. **Decision services** — price forecasting with 80% bands, mandate and limits engine, versioned emission factors (CEA, IPCC, ICAO)
4. **Execution core** — Rust order manager, CCTS exchange gateway, registry APIs, double-entry ledger
5. **Data & India rails** — event bus, tick store, hash-chained audit log, UPI Autopay, Account Aggregator, DigiLocker

Agents only propose. The deterministic engine executes, and nothing trades without the user's approval or a mandate they signed.

## Run it

It's one HTML file with no build step and no dependencies. Open `index.html` in any browser, or use the live link above.

## Files

- `index.html` — the prototype
- `screenshots/` — screen captures
- `docs/Vayu_Build2036_Prototype_Deck.pptx` — BUILD 2036 submission deck

## Roadmap

2027 Indore pilot → 2028 CCTS broker access on India's power exchanges → 2030 national launch and Partner SDK → 2036 carbon in every Indian portfolio.
