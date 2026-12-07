<p align="center"><a href="https://warhol.trade"><img src="https://raw.githubusercontent.com/warhol-trade/warhol/main/docs/img/banner.png" alt="Warhol: give your AI a wallet"></a></p>

<p align="center">
  <a href="https://warhol.trade"><img alt="Live at warhol.trade" src="https://img.shields.io/badge/Live-warhol.trade-FFC800?style=flat-square&labelColor=111111"></a>
  <a href="https://warhol.trade/mcp"><img alt="MCP connector" src="https://img.shields.io/badge/MCP-warhol.trade%2Fmcp-111111?style=flat-square&logo=anthropic&logoColor=white"></a>
  <a href="https://warhol.trade/app"><img alt="Open the wallet" src="https://img.shields.io/badge/Wallet-Open%20app-E2683C?style=flat-square"></a>
  <a href="https://github.com/warhol-trade/warhol#status"><img alt="Status: beta" src="https://img.shields.io/badge/Status-Beta-FFC800?style=flat-square&labelColor=111111"></a>
  <a href="https://github.com/warhol-trade/warhol#how-solana-is-used"><img alt="Solana mainnet" src="https://img.shields.io/badge/Solana-mainnet-9945FF?style=flat-square&logo=solana&logoColor=white"></a>
  <a href="https://github.com/warhol-trade/warhol#how-coingecko-is-used"><img alt="Data by CoinGecko" src="https://img.shields.io/badge/Data-CoinGecko-8DC63F?style=flat-square&logo=coingecko&logoColor=white"></a>
</p>

<h3 align="center">A Solana wallet for Claude and ChatGPT.</h3>
<p align="center">Your AI researches any coin on any chain and trades on Solana: Phoenix perps, World prediction markets, Jupiter, Kamino, pump.fun.<br><b>It prepares every move. You hold Confirm on a card, right in the chat.</b></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/warhol-trade/warhol/main/public/showcase/gap-dark.webp">
    <img src="https://raw.githubusercontent.com/warhol-trade/warhol/main/public/showcase/gap-light.webp" width="88%" alt="Claude asking Warhol where World's prediction market and Phoenix's perps disagree on BTC">
  </picture>
</p>

### Try it

| Where | How |
|---|---|
| **Claude** | Settings → Connectors → Add custom connector → `https://warhol.trade/mcp` |
| **Claude Code** | `claude mcp add --transport http warhol https://warhol.trade/mcp` |
| **ChatGPT** | Settings → Apps → Developer mode → Create app → `https://warhol.trade/mcp` |
| **Your wallet** | [warhol.trade/app](https://warhol.trade/app): sign in with Google, X, email or a Solana wallet |

### What it does

| | |
|---|---|
| **Research** | CoinGecko trending coins and pools on any chain, token data, charts with SMA, EMA, Bollinger, VWAP, RSI and MACD. Every number has a source and a time |
| **Perps** | 115+ Phoenix markets (crypto, memecoins, stocks, gold) with leverage, take profit and stop loss |
| **Prediction markets** | World: BTC, ETH, SOL, XRP and HYPE up or down every 5, 15 and 60 minutes, plus sports, politics and more. From $1, sell any time |
| **World vs Phoenix** | World's odds next to what Phoenix's perp market implies for the same coin and window, with the gap and the cheap side. Then a World bet and a Phoenix perp on one card, one Confirm |
| **Trade and earn** | Jupiter swaps, limit and stop orders, DCA; liquid staking; Kamino lending; pump.fun launches |
| **Automations** | Perp DCA, entries on a price or a % move, stop loss, take profit and trailing stops, scheduled launches, recurring bets. Approve once; every round stays inside your limits |
| **Money in and out** | Solana directly or six EVM chains through Relay; send to any Solana address, shown in full on the card |

### The AI prepares. You sign.

Every move becomes a card with the amount, fees and your limits. Warhol checks it first: per-trade and daily limits, app switches, a leverage cap, a price check against CoinGecko, price impact, and for World bets enough time before the close and a sane price. Only the card can confirm, with a one-time token the model never sees. Quotes last two minutes and are checked again when you confirm.

<p align="center"><a href="https://github.com/warhol-trade/warhol#architecture"><img src="https://raw.githubusercontent.com/warhol-trade/warhol/main/docs/img/arch.png" alt="How Warhol works" width="760"></a></p>

### Repositories

| Repository | What it is |
|---|---|
| [**warhol**](https://github.com/warhol-trade/warhol) | The MCP server, wallet and intent engine, in-chat cards, and the [warhol.trade](https://warhol.trade) site and dashboard. Start with the [README](https://github.com/warhol-trade/warhol#readme); agents can read [AGENTS.md](https://github.com/warhol-trade/warhol/blob/main/AGENTS.md). Live mainnet runs are in [docs/TESTS.md](https://github.com/warhol-trade/warhol/blob/main/docs/TESTS.md) |

<sub>Built on Solana mainnet from 3 to 8 December 2026 for the Solana Perps &amp; Prediction Markets and the CoinGecko × Superteam Long Tail hackathons. Beta: keep small amounts.</sub>
