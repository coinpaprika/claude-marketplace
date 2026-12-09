# DexPaprika Claude Plugin

DeFi data across 35 blockchains, 36M+ liquidity pools, and 33M+ tokens via the DexPaprika MCP server.

## Install

```
/plugin install dexpaprika --marketplace coinpaprika/claude-marketplace
```

On Claude Code older than 2.1.275, add the marketplace first:

```
/plugin marketplace add coinpaprika/claude-marketplace
/plugin install dexpaprika@coinpaprika-plugins
```

## What's Included

- **20 MCP tools**: tokens, pools, OHLCV, technical indicators, transactions, search, batch prices
- **1 agent** (`@defi-data-analyst`): DeFi security analysis, honeypot detection, scam identification
- **4 skills**: Token Security Analyzer, Technical Analyzer, Batch Token Price Lookup, Trending Pools Analyzer

## MCP Tools

| Tool | Description |
|------|-------------|
| `getCapabilities` | Server capabilities, workflow examples, network synonyms |
| `getNetworks` | List every supported blockchain |
| `getStats` | Platform-wide statistics |
| `getNetworkDexes` | DEXes on a network |
| `getNetworkPools` | Top pools on a network (sortable by volume, price, txns) |
| `getNetworkPoolsFilter` | Filter pools by volume, txns, creation date |
| `getDexPools` | Pools for a specific DEX. REST equivalent: `GET /networks/{network}/pools/search?dex_name={dex_id}` |
| `getPoolDetails` | Pool details (tokens, volume, liquidity) |
| `getPoolOHLCV` | Historical price candles (1m to 24h intervals) |
| `getPoolIndicator` | RSI, EMA, MACD, Bollinger Bands or VWAP for a pool, computed by the API |
| `getPoolTransactions` | Recent swaps and trades |
| `getTokenDetails` | Token price, liquidity, metrics |
| `getTokenPools` | All pools containing a token |
| `getTokenOHLCV` | USD candles for a token across every pool it trades in. Needs your own Dev, Pro or Enterprise key (see below) |
| `getTokenIndicator` | The same indicators for a token across every pool it trades in. Needs your own Dev, Pro or Enterprise key (see below) |
| `getTokenMultiPrices` | Batch prices for up to 10 tokens |
| `getTopTokens` | Top tokens on a network by volume, liquidity, transactions, FDV, or 24h price change |
| `filterNetworkTokens` | Filter tokens by volume, liquidity, FDV, transactions, creation date |
| `search` | Search tokens, pools, DEXes across all networks |
| `submitFeedback` | Optional: report a problem back to the DexPaprika team |

The old REST path for pools on a single DEX, `/networks/{network}/dexes/{dex}/pools`, was removed and returns HTTP 410. Pools on one DEX now come from `/networks/{network}/pools/search` with a `dex_name` filter, which takes the dex id (`uniswap_v3`) from `/networks/{network}/dexes`, matched case-insensitively. Passing the display name (`Uniswap V3`) returns HTTP 200 with an empty `results` array rather than an error, so a wrong value looks like a DEX with no pools. That endpoint returns rows under `results` with `has_next_page`/`next_cursor` pagination and a `volume_usd_24h` field, so there is no `pools` array, no `page_info` and no bare `volume_usd` on it.

## Skills

| Skill | What it does |
|-------|-------------|
| **token-security-analyzer** | Honeypot detection, rug pull risk, market manipulation analysis |
| **technical-analyzer** | OHLCV chart analysis, candlestick patterns, support/resistance, API-computed indicators |
| **batch-token-price-lookup** | Quick price checks for multiple tokens |
| **trending-pools-analyzer** | Discover top pools by 24h volume on any network |

## API key

Every tool works without a key except `getTokenOHLCV`, `getTokenIndicator` and `getPoolTransactions`, which run on your own Dev, Pro or Enterprise key and never on ours. Without a key those tools answer `DP401_API_KEY_REQUIRED` and the agent falls back to `getPoolOHLCV`, `getPoolIndicator` or `getPoolDetails`.

The plugin connects without a key. To run those three tools on your key, add the hosted server yourself with the key in the `Authorization` header, on its own:

```bash
claude mcp add --transport http dexpaprika-key https://mcp.dexpaprika.com/streamable-http --header "Authorization: YOUR_API_KEY"
```

The server reads the key when the session opens, so restart Claude Code after adding it.

Get a key at [console.dexpaprika.com](https://console.dexpaprika.com). Plans and current quotas are on [pricing](https://dexpaprika.com/api/pricing), and the [hosted MCP guide](https://docs.dexpaprika.com/ai-integration/hosted-mcp-server#your-own-api-key-for-token-ohlcv) covers the details.

## Common Network IDs

`ethereum`, `solana`, `bsc`, `polygon`, `arbitrum`, `base`, `avalanche`, `optimism`, `sui`, `ton`, `tron`

Full list: call `getNetworks()`.

## Resources

- [API Docs](https://docs.dexpaprika.com)
- [Streaming API](https://streaming.dexpaprika.com) (SSE, pushed when a swap moves the price)
- [CLI](https://github.com/coinpaprika/dexpaprika-cli)
- [AI Agents Showcase](https://agents.dexpaprika.com)
- SDKs: [Go](https://github.com/coinpaprika/dexpaprika-sdk-go) | [Python](https://github.com/coinpaprika/dexpaprika-sdk-python) | [TypeScript](https://github.com/coinpaprika/dexpaprika-sdk-ts) | [PHP](https://github.com/coinpaprika/dexpaprika-sdk-php)

## Privacy

This plugin connects to the hosted DexPaprika MCP server at `mcp.dexpaprika.com`. See the [DexPaprika privacy policy](https://dexpaprika.com/privacy-policy) for details on what data is collected, how it is used, and how long it is retained.
