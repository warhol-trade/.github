<p align="center"><a href="https://warhol.trade"><img src="https://raw.githubusercontent.com/warhol-trade/warhol/main/docs/img/banner.png" alt="Warhol: give your AI a wallet"></a></p>

<p align="center">
  <a href="https://warhol.trade"><img alt="Live at warhol.trade" src="https://img.shields.io/badge/Live-warhol.trade-FFC800?style=flat-square&labelColor=111111"></a>
  <a href="https://warhol.trade/mcp"><img alt="MCP connector" src="https://img.shields.io/badge/MCP-warhol.trade%2Fmcp-111111?style=flat-square&logo=anthropic&logoColor=white"></a>
  <a href="https://warhol.trade/app"><img alt="Open the wallet" src="https://img.shields.io/badge/Wallet-Open%20app-E2683C?style=flat-square"></a>
  <a href="https://github.com/warhol-trade/warhol#how-solana-is-used"><img alt="Solana mainnet" src="https://img.shields.io/badge/Solana-mainnet-9945FF?style=flat-square&logo=solana&logoColor=white"></a>
  <a href="https://github.com/warhol-trade/warhol#how-coingecko-is-used"><img alt="Data by CoinGecko" src="https://img.shields.io/badge/Data-CoinGecko-8DC63F?style=flat-square&logo=coingecko&logoColor=white"></a>
</p>

## Warhol

**A Solana wallet for Claude and ChatGPT.** Add one connector and your AI can research any coin on any chain, chart it with indicators, and trade or earn on Solana. It prepares every move; you confirm it on a card in the chat.

> **The AI prepares. You sign.**
> Limits, price checks against CoinGecko, and saved-address-only withdrawals sit between the model and your money.

<p align="center"><img src="https://raw.githubusercontent.com/warhol-trade/warhol/main/docs/img/product.png" alt="Warhol cards inside the chat: a Phoenix trade, a SOL chart with indicators, a funding card"></p>

### Try it

- **Claude:** Settings → Connectors → Add custom connector → `https://warhol.trade/mcp`
- **Claude Code:** `claude mcp add --transport http warhol https://warhol.trade/mcp`
- **Your wallet:** [warhol.trade/app](https://warhol.trade/app), sign in with Google, X, email or a Solana wallet

### What's inside

| | |
|---|---|
| **Research** | CoinGecko trending coins and pools, token data, candlestick charts with SMA, EMA, Bollinger, VWAP, RSI and MACD |
| **Trade** | Phoenix perps (115+ markets: crypto, memes, stocks, gold), Jupiter swaps for any Solana token, pump.fun launches |
| **Earn** | Kamino lending, liquid staking as JitoSOL, JupSOL, mSOL, bSOL or INF |
| **Money in** | Solana directly, or ETH and USDC from Base, Ethereum, Arbitrum, Optimism, Polygon and BNB Chain through Relay |
| **You approve everything** | Per-trade and daily limits, app switches, a pause key, 120 s quotes, and a confirm button the model can't press |

<p align="center"><a href="https://github.com/warhol-trade/warhol#architecture"><img src="https://raw.githubusercontent.com/warhol-trade/warhol/main/docs/img/arch.png" alt="How Warhol works" width="760"></a></p>

### Repositories

| Repository | What it is |
|---|---|
| [**warhol**](https://github.com/warhol-trade/warhol) | The MCP server, wallet and intent engine, in-chat cards, and the [warhol.trade](https://warhol.trade) site and dashboard. |

<sub>Built on Solana for the Perps &amp; Prediction Markets and Long Tail hackathons, December 2026.</sub>
