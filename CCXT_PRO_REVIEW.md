# CCXT Pro Documentation Review

Source: https://github.com/ccxt/ccxt/wiki/ccxt.pro

## 1. Overview

CCXT Pro is a free, open-source extension of the core CCXT (CryptoCurrency eXchange Trading) library that adds **WebSocket streaming** capabilities for real-time cryptocurrency market data and trading. It supports 70+ exchanges including major platforms like Binance, Coinbase, Kraken, OKX, Bybit, KuCoin, and Gate.io.

The key value proposition is providing a **unified API** for WebSocket streaming across many exchanges, so developers can write exchange-agnostic real-time trading code — the same way core CCXT unifies REST APIs.

## 2. Architecture

### Language Support

CCXT Pro supports three languages using language-specific extension patterns:

| Language   | Extension Pattern     | Async Model     |
|------------|-----------------------|-----------------|
| JavaScript | Prototype-level mixins| Promises/async-await |
| Python     | Multiple inheritance  | asyncio         |
| PHP        | Traits                | ReactPHP        |

All implementations are maintained through CCXT's **transpiler**, ensuring consistent behavior across languages.

### Relationship to Core CCXT

CCXT Pro builds on top of core CCXT, meaning:
- All REST methods from CCXT remain available
- WebSocket `watch*` methods mirror their REST `fetch*` counterparts
- Exchange initialization and configuration follow the same patterns
- Market loading and symbol resolution are shared

## 3. API Methods

### Public Methods (Market Data Streaming)

These methods do not require authentication:

| Watch Method                  | REST Equivalent     | Description                        |
|-------------------------------|--------------------|------------------------------------|
| `watchOrderBook`              | `fetchOrderBook`   | Real-time order book updates       |
| `watchOrderBookForSymbols`    | —                  | Order books for multiple symbols   |
| `watchTicker`                 | `fetchTicker`      | Live ticker/price data             |
| `watchTickers`                | `fetchTickers`     | Multiple tickers simultaneously    |
| `watchTrades`                 | `fetchTrades`      | Trade execution stream             |
| `watchTradesForSymbols`       | —                  | Trades for multiple symbols        |
| `watchOHLCV`                  | `fetchOHLCV`       | Candlestick/OHLCV data            |
| `watchOHLCVForSymbols`        | —                  | OHLCV for multiple symbols         |
| `watchBidsAsks`               | —                  | Bid/ask price updates              |
| `watchStatus`                 | `fetchStatus`      | Exchange status monitoring         |
| `watchLiquidations`           | —                  | Liquidation event tracking         |

### Private Methods (Account & Trading)

These require API key authentication:

| Watch Method            | Description                              |
|-------------------------|------------------------------------------|
| `watchBalance`          | Real-time account balance updates        |
| `watchOrders`           | Order status change notifications        |
| `watchMyTrades`         | Personal trade execution stream          |
| `watchPositions`        | Open position tracking                   |
| `watchDepositsWithdrawals` | Deposit/withdrawal event notifications |

### WebSocket Trading Methods

| Method                | Description                    |
|-----------------------|--------------------------------|
| `createOrderWs`       | Place orders via WebSocket     |
| `editOrderWs`         | Modify existing orders         |
| `cancelOrderWs`       | Cancel a single order          |
| `cancelOrdersWs`      | Batch order cancellation       |
| `cancelAllOrdersWs`   | Cancel all open orders         |

### Stream Control

| Method     | Description                              |
|------------|------------------------------------------|
| `unWatch`  | Stop active WebSocket subscriptions      |

## 4. Key Technical Concepts

### Connection Management

- WebSocket connections are established **automatically** on the first `watch*()` call
- Connections **persist** across multiple calls
- The library handles **subscriptions, authentication, reconnection logic, and rate limiting** transparently
- Automatic **reconnection with exponential backoff** on connection failures

### Incremental Data & Caching

Updates are delivered as **deltas** that merge into locally cached snapshots:

- Caches maintain fixed-size windows (default **1000 entries**)
- When cache is full, oldest entries are purged (sliding window)
- Cache limits must be set **before** `watch*` calls and cannot change at runtime

Configuration example:
```
exchange.options['tradesLimit'] = 1000
exchange.options['keepAlive'] = 30000
```

### Operating Modes

**Real-time Mode**: Returns immediately when an update arrives from the exchange. Best for latency-sensitive strategies.

**Throttling Mode**: Updates are collected in the background; users poll cached data at their own frequency. Better for resource management when handling multiple feeds.

### The `newUpdates` Flag

Setting `newUpdates: true` returns only changes since the last call, rather than the full cached snapshot. This is useful for filtering out already-processed data.

### Subscribe vs. Publish

- **Subscribe (Sub)**: One-way receiving — used for market data streams and some private feeds
- **Publish (Pub)**: Bidirectional communication enabling order placement/management via WebSocket. Not universally supported; REST APIs supplement where needed.

## 5. Installation

### JavaScript
```bash
# npm
npm install ccxt

# From source
git clone https://github.com/ccxt/ccxt.git
cd ccxt && npm install
```

### Python
```bash
pip install ccxt
```

### PHP
```bash
composer require ccxt/ccxt
```

> **Note**: CCXT Pro is now bundled as part of the main CCXT package. Earlier versions required a separate `ccxt.pro` package with a paid license, but this is no longer the case — it is free and included in the standard distribution.

## 6. Performance Considerations

### OHLCV Data

The documentation advises that OHLCV candles are **second-order data** derived from trades. Building OHLCV locally from a trade stream (`build_ohlcvc`) can often outperform waiting for exchange-calculated candles over WebSocket.

### Multi-Symbol Streaming

For watching multiple symbols, the `*ForSymbols` variants (`watchOrderBookForSymbols`, `watchTradesForSymbols`, `watchOHLCVForSymbols`) are more efficient than making separate calls per symbol.

## 7. Error Handling

- CCXT Pro inherits the standard CCXT exception hierarchy
- Standard error mappings from the core library apply
- Connection failures trigger automatic reconnection with exponential backoff
- All methods require async/await patterns in their respective languages

## 8. Exchange Support

Over **70 exchanges** are supported, categorized as:

- **CEX** (Centralized Exchanges): Binance, Coinbase, Kraken, OKX, Bybit, KuCoin, Gate.io, Crypto.com, Bitfinex, Gemini, etc.
- **DEX** (Decentralized Exchanges): Hyperliquid, and others

Certified exchanges meet enhanced reliability standards with verified WebSocket implementations.

## 9. Strengths

1. **Unified interface** — Write once, run against any supported exchange
2. **Free and open-source** — No longer requires a paid license
3. **Transparent connection management** — Handles reconnection, auth, and rate limiting automatically
4. **Incremental caching** — Efficient memory usage with sliding-window data structures
5. **Multi-language support** — Consistent API across JavaScript, Python, and PHP
6. **Comprehensive exchange coverage** — 70+ exchanges with both public and private streaming

## 10. Limitations & Considerations

1. **Not all exchanges support all methods** — WebSocket trading (`createOrderWs`, etc.) availability varies by exchange
2. **Pub interface not universal** — Some exchanges only support subscribe (read-only) WebSocket connections
3. **Cache limits are immutable at runtime** — Must be configured before initiating streams
4. **Async-only** — Requires async programming patterns (asyncio, Promises, ReactPHP), which adds complexity
5. **Documentation gaps** — The wiki documentation lacks comprehensive code examples for each method across all three languages; developers may need to rely on the examples directory in the repository

## 11. Summary

CCXT Pro is a mature, well-architected WebSocket extension for cryptocurrency exchange integration. Its unified API design, automatic connection management, and broad exchange support make it a strong choice for building real-time trading systems, market data aggregators, and portfolio trackers. The transition to being free and open-source (previously a paid add-on) significantly lowers the barrier to adoption.
