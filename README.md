# Low-Latency Trading Infrastructure

This project is an experimental, event-driven trading system for Binance market data. It separates data ingestion, bar aggregation, strategy execution, order execution, and observability so each stage can run independently.

The main runtime flow is:

1. `live_feeder.py` receives Binance aggregate-trade events over a WebSocket.
2. The feeder writes raw ticks to a Redis Stream.
3. The Go aggregator consumes ticks and emits OHLCV bars at multiple timeframes.
4. Python strategy workers consume ticks and/or bars, calculate signals, and publish them to Redis.
5. An execution gateway consumes strategy signals and sends orders to an exchange.
6. Prometheus and Grafana provide operational metrics.

The repository also contains offline data pipelines, replay/backtest scripts, strategy simulations, and plotting utilities.

## System Diagram

Solid nodes are present in the repository. Dashed nodes are incomplete or only partially wired into the current runtime.

```mermaid
flowchart LR
    Binance["Binance market-data WebSocket"]

    subgraph Ingestion["Market-data ingestion"]
        Feeder["live_feeder.py<br/>async WebSocket client"]
        ComposeFeeder["Docker Compose feeder service<br/>Dockerfile.feeder is currently missing"]
    end

    subgraph Redis["Redis event bus"]
        Ticks[("market:ticks<br/>raw tick stream")]
        Bars[("stream:bars_1m ... bars_1d<br/>OHLCV bar streams")]
        Signals[("signals:strategy:symbol<br/>strategy signal streams")]
        Executions[("executions<br/>execution results")]
        Checkpoint[("aggregator:checkpoint<br/>partial-bar recovery state")]
    end

    subgraph Processing["Stream processing"]
        Aggregator["Go bar aggregator<br/>1m, 3m, 5m, 15m, 30m,<br/>1h, 4h, 12h, 1d"]
        StrategyBase["StrategyWorkerBase<br/>Redis consumers + pub/sub"]
        EMA["EMA strategy"]
        Hedge["Hedge scalp strategy"]
        Breakdown["Breakdown detector"]
        Volume["Volume downtrend"]
    end

    subgraph Execution["Execution and observability"]
        MockRouter["order_router.py<br/>mock execution + metrics"]
        BinanceExec["BinanceExecutor<br/>signed Binance order API"]
        Prometheus["Prometheus<br/>metrics scrape"]
        Grafana["Grafana dashboard"]
    end

    subgraph Offline["Offline analysis"]
        Pipelines["pipelines/<br/>historical aggTrades + klines"]
        Backtests["backtest/ + strategy_tests/<br/>replay and simulation"]
        Visualizer["visualizer/<br/>trade plots"]
        CSV[("trade logs / CSV files")]
    end

    Binance --> Feeder
    Feeder --> Ticks
    ComposeFeeder -. "declared but not runnable" .-> Ticks

    Ticks --> Aggregator
    Aggregator --> Bars
    Aggregator <--> Checkpoint

    Ticks --> StrategyBase
    Bars --> StrategyBase
    StrategyBase --> EMA
    StrategyBase --> Hedge
    StrategyBase --> Breakdown
    StrategyBase --> Volume
    EMA --> Signals
    Hedge --> Signals
    Breakdown --> Signals
    Volume --> Signals

    Signals --> MockRouter
    Signals -. "not enabled by Compose" .-> BinanceExec
    MockRouter --> Executions
    BinanceExec -. "incomplete signing integration" .-> Binance
    MockRouter --> Prometheus
    Prometheus --> Grafana

    Pipelines --> Backtests
    Backtests --> CSV
    CSV --> Visualizer
    Backtests --> Ticks
    Backtests --> Bars

    classDef incomplete stroke-dasharray: 5 5,stroke-width:2px
    class ComposeFeeder,BinanceExec incomplete
```

The diagram intentionally distinguishes the event bus from the strategy logic:

- **Redis Streams** preserve ordered market events and allow strategy workers to use consumer groups.
- **The Go aggregator** is the low-latency, in-memory bar builder. It checkpoints partial bars to Redis for recovery.
- **Python strategy workers** implement the trading rules. They consume realtime ticks and/or completed bars, and publish signals.
- **Execution** is currently represented by a mock router. The Binance executor exists but is not enabled in `docker-compose.yml` and still needs integration work.
- **Offline tooling** uses historical aggregate-trade and kline data to replay or simulate strategies without the live event bus.

## Repository Layout

| Area | Purpose |
| --- | --- |
| `live_feeder.py` | Async Binance WebSocket feed that writes tick events to Redis |
| `aggregator/` | Go OHLCV bar aggregator and Redis checkpoint/recovery logic |
| `redis_utils/` | Async Redis client, stream consumer, and pub/sub helpers |
| `strategies/` | Strategy worker entrypoint, base class, and strategy implementations |
| `strategy_mixins/` | Reusable grid, indicator, tick/bar, and risk-management behavior |
| `execution_gateway/` | Mock and Binance order execution implementations |
| `pipelines/` | Historical market-data dataset and synchronization helpers |
| `backtest/`, `strategy_tests/` | Replay, simulation, and strategy validation scripts |
| `monitoring/` | Prometheus configuration and metrics-related code |
| `visualizer/` | Plotting and trade-result visualization |
| `regime_engine/` | Market-regime detection and indicator services |

## Runtime Notes

- `docker-compose.yml` declares strategy workers, the Go aggregator, Grafana, and a feeder service.
- The feeder service currently references `Dockerfile.feeder`, which is not present in this repository.
- The execution service is commented out in Compose. The mock `order_router.py` is the currently runnable execution path.
- Redis is expected to be available on the external Docker network `low-latency-architecture_default`.

## Development and Testing

The project contains multiple independent entrypoints rather than a single application binary. Use the component that matches the workflow:

- Run `live_feeder.py` for live Binance tick ingestion.
- Run the Go aggregator from `aggregator/` for OHLCV generation.
- Run `python -m strategies.run_worker` for a strategy worker.
- Use `backtest/` or `strategy_tests/` for offline evaluation.
- Use `docker-compose.yml` for the containerized strategy/aggregator topology once the missing feeder image is supplied.
