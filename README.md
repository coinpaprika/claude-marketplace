# CoinPaprika Claude Marketplace

Official Claude Code plugins for **CoinPaprika** and **DexPaprika**: crypto market data and DeFi analytics, no API key needed to start.

- **CoinPaprika**: 12,000+ cryptocurrencies, 350+ exchanges, 30 MCP tools
- **DexPaprika**: 35 blockchains, 36M+ pools, 20 MCP tools

Both APIs have a free tier that works without an API key. Paid plans raise the quotas; see the rate limits below.

## Quick Start

### Option 1: Auto-Install (Recommended)
```bash
git clone https://github.com/coinpaprika/claude-marketplace.git
cd claude-marketplace
# Open in Claude Code, plugins install automatically via .claude/settings.json
```

### Option 2: Plugin Marketplace
```bash
# In Claude Code
/plugin marketplace add coinpaprika/claude-marketplace
/plugin install coinpaprika@coinpaprika-plugins
/plugin install dexpaprika@coinpaprika-plugins
```

## What You Get

### CoinPaprika Plugin

**30 MCP tools** for centralized exchange market data:
- Prices, tickers, market caps for 12,000+ cryptocurrencies
- OHLCV candlestick data (historical, latest, today)
- Exchange directory across 350+ exchanges, including per-coin exchange listings and trading pairs
- Contract address lookups across chains
- Tags, categories, search, price converter
- ID mappings, changelog

**1 agent** (`@crypto-analyst`): Market analysis, price trends, risk assessment

**1 skill** (`crypto-market-search`): Search, discover, and analyze coins

**Free tier**: 20,000 calls/month, no API key needed. Pro tier via `api-pro.coinpaprika.com`.

### DexPaprika Plugin

**20 MCP tools** for decentralized exchange data:
- Token prices and details across 35 blockchains
- Liquidity pool discovery, filtering, and details
- OHLCV charts for any pool, and USD candles for a token across all its pools (with your Dev or Pro key)
- RSI, EMA, MACD, Bollinger Bands and VWAP computed by the API, for pools and, with your Dev or Pro key, tokens
- Pool transactions and trading activity
- Batch price lookups (up to 10 tokens)
- Cross-chain search for tokens, pools, and DEXes

**1 agent** (`@defi-data-analyst`): DeFi security analysis, honeypot detection, scam identification

**4 skills**: Token Security Analyzer, Technical Analyzer, Batch Token Price Lookup, Trending Pools Analyzer

**No API key needed to start**: every tool works without one except `getTokenOHLCV`, `getTokenIndicator` and `getPoolTransactions`, which run on your own Dev, Pro or Enterprise key. To use your key, add the hosted server with it yourself (see the plugin README); the plugin connects without one. Keys are at [console.dexpaprika.com](https://console.dexpaprika.com), plans and current quotas on [pricing](https://dexpaprika.com/api/pricing).

## Updating

Installed plugins are version-pinned snapshots. Claude Code copies plugin files at install time and only re-copies them when the plugin's version string changes. Pulling this repo or pushing new commits does nothing for users who already installed a plugin.

**For contributors**: every change to plugin content (manifests, READMEs, agents, skills) must ship with a version bump in two places, or installed users never receive it:

1. `plugins/<plugin>/.claude-plugin/plugin.json` (`version`)
2. `.claude-plugin/marketplace.json` (the matching plugin entry's `version`)

**For users**: marketplace clones are not auto-fetched either, so refresh in two steps:

```bash
# In Claude Code
/plugin marketplace update coinpaprika-plugins
/plugin update coinpaprika@coinpaprika-plugins
/plugin update dexpaprika@coinpaprika-plugins
```

Then restart Claude Code to apply.

## Quick Test

```
# CoinPaprika
Using CoinPaprika, show me Bitcoin price and market cap

# DexPaprika
Using DexPaprika, show top 10 pools on Base by 24h volume

# Security analysis (auto-activates)
Is this token safe? 0x1234567890abcdef on Ethereum
```

## Repository Structure

```
claude-marketplace/
├── .claude/
│   └── settings.json                       # Auto-install config
├── .claude-plugin/
│   └── marketplace.json                    # Marketplace definition (2 plugins)
├── plugins/
│   ├── coinpaprika-claude-plugin/
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json                 # Plugin manifest (30 MCP tools)
│   │   ├── agents/
│   │   │   └── crypto-analyst.md           # Market analyst agent
│   │   ├── skills/
│   │   │   └── crypto-market-search/
│   │   │       └── SKILL.md                # Coin search & analysis skill
│   │   └── README.md
│   └── dexpaprika-claude-plugin/
│       ├── .claude-plugin/
│       │   └── plugin.json                 # Plugin manifest (20 MCP tools)
│       ├── agents/
│       │   └── defi-data-analyst.md        # DeFi security agent
│       ├── skills/
│       │   ├── token-security-analyzer/
│       │   │   └── SKILL.md                # Honeypot/rug pull detection
│       │   ├── technical-analyzer/
│       │   │   └── SKILL.md                # OHLCV chart analysis
│       │   ├── batch-token-price-lookup/
│       │   │   └── SKILL.md                # Multi-token price checks
│       │   └── trending-pools-analyzer/
│       │       └── SKILL.md                # Top pools by volume
│       └── README.md
├── CHANGELOG.md
├── LICENSE
└── README.md
```

## Verification

```bash
# Check MCP servers are connected
claude mcp list
# Should show: coinpaprika (SSE) and dexpaprika (streamable HTTP)

# Test CoinPaprika
Using CoinPaprika, what's the price of Ethereum?

# Test DexPaprika
Using DexPaprika, show me trending pools on Solana
```

## API Rate Limits

| API | Free tier | Key needed to start |
|-----|-----------|---------------------|
| CoinPaprika | 20,000 calls/month | No |
| DexPaprika | Keyless, and a free key raises the quota ([current figures](https://dexpaprika.com/api/pricing)) | No |

Per-minute limits differ per API: CoinPaprika allows 10 requests/second per IP, DexPaprika 15 requests/minute keyless and 30 with a free key, 120 on Dev and 500 on Pro. On DexPaprika, free-tier data is delayed up to 60 seconds; real-time comes with the paid plans.

## Resources

- [CoinPaprika Docs](https://docs.coinpaprika.com) | [DexPaprika Docs](https://docs.dexpaprika.com)
- [CoinPaprika API](https://api.coinpaprika.com) | [DexPaprika API](https://api.dexpaprika.com)
- [AI Agents Showcase](https://agents.dexpaprika.com)
- [LLM-readable docs](https://docs.coinpaprika.com/llms-full.txt)
- [Streaming API](https://streaming.dexpaprika.com) (SSE, pushed when a swap moves the price)
- [CoinPaprika CLI](https://github.com/coinpaprika/coinpaprika-cli) | [DexPaprika CLI](https://github.com/coinpaprika/dexpaprika-cli)

**SDKs**: [Go](https://github.com/coinpaprika/coinpaprika-api-go-client) | [Python](https://github.com/coinpaprika/coinpaprika-api-python-client) | [Node.js](https://github.com/coinpaprika/coinpaprika-api-nodejs-client) | [PHP](https://github.com/coinpaprika/coinpaprika-api-php-client) | [Swift](https://github.com/coinpaprika/coinpaprika-api-swift-client) | [Kotlin](https://github.com/coinpaprika/coinpaprika-api-kotlin-client)

## More from CoinPaprika and DexPaprika

- The MCP servers these plugins use: [dexpaprika-mcp](https://github.com/coinpaprika/dexpaprika-mcp), [coinpaprika-mcp](https://github.com/coinpaprika/coinpaprika-mcp)
- DexPaprika SDKs: [Python](https://github.com/coinpaprika/dexpaprika-sdk-python), [TypeScript](https://github.com/coinpaprika/dexpaprika-sdk-ts), [Go](https://github.com/coinpaprika/dexpaprika-sdk-go), [PHP](https://github.com/coinpaprika/dexpaprika-sdk-php), [Rust](https://github.com/coinpaprika/dexpaprika-sdk-rust)
- [Skills](https://github.com/coinpaprika/skills) for both APIs, for agents other than Claude Code

If this project saves you time, a star on GitHub helps other developers find it.

## Support

- [GitHub Issues](https://github.com/coinpaprika/claude-marketplace/issues)
- support@coinpaprika.com

## License

MIT, see [LICENSE](LICENSE)
