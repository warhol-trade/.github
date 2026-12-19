<p align="center"><a href="https://warhol.trade"><img src="https://raw.githubusercontent.com/warhol-trade/warhol/main/docs/img/banner.png" alt="Warhol: give your AI a wallet"></a></p>

<p align="center">
  <a href="https://warhol.trade"><img alt="Live at warhol.trade" src="https://raw.githubusercontent.com/warhol-trade/warhol/main/docs/img/badges/live.svg"></a>
  <a href="https://warhol.trade/mcp"><img alt="MCP connector" src="https://raw.githubusercontent.com/warhol-trade/warhol/main/docs/img/badges/mcp.svg"></a>
  <a href="https://warhol.trade/app"><img alt="Open the wallet" src="https://raw.githubusercontent.com/warhol-trade/warhol/main/docs/img/badges/wallet.svg"></a>
  <a href="https://github.com/warhol-trade/warhol#add-it-in-30-seconds"><img alt="Works in Claude" src="https://raw.githubusercontent.com/warhol-trade/warhol/main/docs/img/badges/claude.svg"></a>
  <a href="https://github.com/warhol-trade/warhol#add-it-in-30-seconds"><img alt="Works in ChatGPT" src="https://raw.githubusercontent.com/warhol-trade/warhol/main/docs/img/badges/chatgpt.svg"></a>
  <a href="https://github.com/warhol-trade/warhol#chains"><img alt="BNB Chain mainnet" src="https://raw.githubusercontent.com/warhol-trade/warhol/main/docs/img/badges/bnb.svg"></a>
  <a href="https://github.com/warhol-trade/warhol#chains"><img alt="Solana mainnet" src="https://raw.githubusercontent.com/warhol-trade/warhol/main/docs/img/badges/solana.svg"></a>
  <a href="https://github.com/warhol-trade/warhol#data-sources"><img alt="Data by CoinGecko" src="https://raw.githubusercontent.com/warhol-trade/warhol/main/docs/img/badges/coingecko.svg"></a>
</p>

<h3 align="center">One MCP for all of crypto. A wallet inside Claude and ChatGPT.</h3>
<p align="center">Your AI researches any coin on any chain and acts on BNB Chain, Solana and six more chains, across 60+ apps:<br>perps, swaps, prediction markets, lending, staking, launches and automations.<br><b>It prepares every move. You hold Confirm on a card, right in the chat.</b></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/warhol-trade/warhol/main/apps/web/public/showcase/hertzflow-dark.webp">
    <img src="https://raw.githubusercontent.com/warhol-trade/warhol/main/apps/web/public/showcase/hertzflow-light.webp" width="88%" alt="Claude opening a 3x BTC long on HertzFlow, BNB Chain, through Warhol">
  </picture>
</p>

<p align="center"><a href="https://metrics.warhol.trade"><picture><source media="(prefers-color-scheme: dark)" srcset="https://metrics.warhol.trade/kpis-dark.svg"><img src="https://metrics.warhol.trade/kpis-light.svg" alt="Warhol live: users, trades, volume, AI tool calls"></picture></a></p>

### Try it

| Where | How |
|---|---|
| **Claude** | Settings → Connectors → Add custom connector → `https://warhol.trade/mcp` |
| **Claude Code** | `claude mcp add --transport http warhol https://warhol.trade/mcp` |
| **ChatGPT** | Settings → Apps → Developer mode → Create app → `https://warhol.trade/mcp` |
| **Your wallet** | [warhol.trade/app](https://warhol.trade/app): sign in with Google, X, email, a Solana wallet or an EVM wallet |

### What it does

| | |
|---|---|
| **Research** | Trending coins and pools on any chain, token data, charts with indicators, crypto news, 313 BNB Chain projects, the best yields for what you hold. Every number has a source and a time |
| **Perps** | Aster and HertzFlow on BNB Chain, Phoenix on Solana, with leverage, take profit and stop loss |
| **Prediction markets** | predict.fun, 42, Myriad and Probable on BNB Chain; World on Solana. World vs Phoenix shows where the crowd and the perp market disagree, then one card places both |
| **Trade and earn** | PancakeSwap, Relay and Jupiter swaps and bridges, limit orders, DCA, tokenized stocks; Venus, Lista, Aave and Kamino lending; BNB and SOL staking |
| **Launch** | Four.meme, Flap and pump.fun, with a logo your AI draws |
| **Automations** | Perp DCA, entries and exits on a price or a move, trailing stops, scheduled launches, recurring bets. Approve once; every round stays inside your limits |
| **Money in and out** | One EVM address for BNB Chain, Base, Ethereum, Arbitrum, Optimism, Polygon and Robinhood Chain, and one Solana address; send to any address, shown in full on the card |

### The AI prepares. You sign.

Every move becomes a card with the amount, the chain, fees and your limits. Warhol checks it first: per-trade and daily limits, app switches, a leverage cap, a price check against CoinGecko, price impact and liquidity. Only the card can confirm, with a one-time token the model never sees. Keys sit in a separate signer that signs only a confirmed move of that user, inside their limits.

### Repositories

| Repository | What it is |
|---|---|
| [**warhol**](https://github.com/warhol-trade/warhol) | The MCP server, the signer, the intent engine, in-chat cards, the Warhol Router contract, and the [warhol.trade](https://warhol.trade) site and dashboard. Start with the [README](https://github.com/warhol-trade/warhol#readme); agents can read [AGENTS.md](https://github.com/warhol-trade/warhol/blob/main/AGENTS.md). Live mainnet runs are in [docs/TESTS.md](https://github.com/warhol-trade/warhol/blob/main/docs/TESTS.md) |
