# Target Architecture and Implementation Status

This document describes the low-latency exchange architecture the project is working toward, and how far the current code is from it. Each component is marked **Implemented**, **Partial**, or **Missing**, with file references.

Last reviewed: 2026-12-14, against the source on `master` (`0ffcc60`). Status describes code that exists, not planned work. The step-by-step plan stays in the [backlog](exchange-engine-backlog.md).

> `workflow_diagram.mermaid` at the repository root describes an older plan (a C++ market-data simulator feeding a separate Java trading platform over REST/WebSocket). It does not describe this target.

## Target architecture

The system has two sides. The **trading exchange** owns the books and matches orders. **Market participants** receive market data and send orders. They connect through two channels: market data goes out over UDP multicast, and orders go in over TCP. Inside each process, components run on their own threads and hand messages to each other through lock-free queues, so the matching path does not take locks or wait on I/O.

```mermaid
flowchart LR
    subgraph EX["Trading Exchange"]
        direction TB
        subgraph OGS["Order Gateway Server"]
            OGS_IO["TCP sessions (1..N)"] --> OGS_CODEC["Order Gateway Protocol<br/>Decoder & Encoder"]
            OGS_CODEC --> SEQ["FIFO Sequencer"]
        end
        subgraph ME["Matching Engine"]
            LOB_EX["Limit Order Book<br/>(bids / asks by price level)"]
        end
        subgraph MDP["Market Data Publisher"]
            MDP_ENC["Market Data Protocol Encoder"]
        end
        SEQ <-->|"lock-free queues<br/>(requests / responses)"| ME
        ME -->|"lock-free queue<br/>(market updates)"| MDP_ENC
    end

    subgraph MP["Market Participant"]
        direction TB
        subgraph MDC["Market Data Consumer"]
            MDC_DEC["Market Data Protocol Decoder"]
        end
        subgraph TE["Trading Engine"]
            ALGO["Trading Algorithm"]
            LOB_MP["Limit Order Book (local copy)"]
        end
        subgraph OGC["Order Gateway Client"]
            OGC_CODEC["Order Gateway Protocol<br/>Encoder & Decoder"]
        end
        MDC_DEC -->|"lock-free queue"| TE
        TE <-->|"lock-free queues"| OGC_CODEC
    end

    MDP_ENC -->|"UDP multicast"| MDC_DEC
    OGC_CODEC <-->|"TCP"| OGS_IO
```

### Data flows

1. **Order entry.** The trading engine sends a new or cancel request through a lock-free queue to the order gateway client. The client encodes it and sends it over TCP.
2. **Sequencing.** The order gateway server decodes requests from many TCP sessions. The FIFO sequencer puts them into one total order by receive time and passes them to the matching engine through a lock-free queue.
3. **Matching.** The matching engine applies each request to the symbol's limit order book. It produces client responses (accepted, filled, canceled, rejected) and market updates (add, modify, cancel, trade).
4. **Responses.** Client responses go back through a lock-free queue to the gateway server, which encodes them and sends them on the session that owns the order.
5. **Market data.** Market updates go through a lock-free queue to the market data publisher. It encodes them with sequence numbers and sends them over UDP multicast, as an incremental stream plus periodic snapshots so late joiners and gap recovery work.
6. **Participant book.** The market data consumer decodes the stream, checks sequence numbers, and passes updates through a lock-free queue to the trading engine. The trading engine keeps its own copy of the book, and the trading algorithm uses it to decide on new orders, which starts again at step 1.

## Component status

### Trading exchange

| Component | Status | Where | Notes |
| --- | --- | --- | --- |
| Limit order book | **Implemented** | [`OrderBook.h`](../include/orderbook/OrderBook.h), [`OrderBook.cpp`](../src/orderbook/OrderBook.cpp), [`order_book_test.cpp`](../test/order_book_test.cpp) | Price-time priority with `std::map<price, std::deque<Order>>` per side. Handles limit and market orders, cancel, best bid/ask, and depth by level. Gaps: prices are `double`, not integer ticks. Duplicate-ID checks and cancel scan every level (O(n)) because there is no order-ID index. No order modify/replace. Uses node-based containers that allocate on the hot path. |
| Matching engine | **Partial** | [`OrderBookManager.h`](../include/orderbook/OrderBookManager.h), [`OrderBookManager.cpp`](../src/orderbook/OrderBookManager.cpp), [`order_book_manager_test.cpp`](../test/order_book_manager_test.cpp) | Routes orders to per-symbol books, validates them, rejects duplicate IDs, and tracks order state (`NEW`, `PARTIALLY_FILLED`, `FILLED`). Gaps: it is a mutex-guarded library call, not a matching thread that drains a request queue. It produces no client responses or market updates. `OrderRequest`/`OrderResult` exist in `OrderBook.h` but nothing uses them. Cancel is not exposed. The exchange does not assign order IDs. There is no client ID. `main` never submits orders, so the books stay empty at runtime. |
| Lock-free queue (matching engine → market data publisher) | **Missing** | — | The only messaging is [`event_bus`](../include/events/event_bus.h): a mutex-protected map of topics to callbacks, with string payloads and synchronous delivery. It carries simulated price strings and is not connected to the order books. |
| Market data publisher | **Partial**, with a different design | [`server.h`](../include/transport/server.h), [`server.cpp`](../src/transport/server.cpp), [`MarketDataStore.h`](../include/transport/MarketDataStore.h) | Market data goes out over HTTP (`GET /api/market/prices/{symbol}`, `GET /api/market/orderbook/{symbol}`) and as WebSocket JSON price pushes with per-symbol subscriptions, using Boost.Beast. The prices come from [`PriceGenerator`](../src/pricing/MarketPrice.cpp) (random walk) through [`MarketSimulator`](../src/simulation/MarketSimulator.cpp), not from matching. Missing: book and trade updates driven by matching, sequence numbers, and snapshot/incremental streams. |
| Market data protocol encoder | **Missing** | — | The only encoding is JSON built by hand with `ostringstream` in `server.cpp`. There is no binary message layout. |
| UDP multicast | **Missing** | — | No UDP sockets anywhere. |
| Order gateway server (TCP) | **Missing** | — | The only TCP listener is the HTTP/WebSocket server on port 8080. It accepts only `GET` and returns `405` for everything else. It has no order sessions. |
| Order gateway protocol decoder & encoder | **Missing** | — | No order message format, whether binary, FIX-like or JSON. |
| FIFO sequencer | **Missing** | — | Requests are ordered only by whoever takes the `OrderBookManager` mutex first. No sequence numbers, receive timestamps, or single-writer queue. |
| Bi-directional lock-free queues (gateway ↔ matching engine) | **Missing** | — | No SPSC/MPSC queue type in the codebase. Synchronization uses `std::mutex` throughout. |

### Market participant

There is no participant-side code. The only clients are test fixtures: a Boost.Beast WebSocket client in [`server_test.cpp`](../test/server_test.cpp) and an HTTP smoke test in [`scripts/smoke-test.py`](../scripts/smoke-test.py).

| Component | Status | Notes |
| --- | --- | --- |
| Market data consumer (UDP + decoder) | **Missing** | Needs to join multicast, decode messages, detect gaps, and recover from snapshots. |
| Lock-free queue (consumer → trading engine) | **Missing** | Same queue type as on the exchange side. |
| Trading engine | **Missing** | No process or library for this. `MarketSimulator` generates prices for the exchange and is not a strategy. |
| Trading algorithm | **Missing** | Examples: a market maker that quotes around the mid, or a liquidity taker that follows trades. |
| Participant limit order book | **Missing** | `orderbook::OrderBook` matches orders. A participant book is built from market data updates (add, modify, cancel, trade) and needs a different interface, though it can share the price-level layout. |
| Order gateway client (TCP + encoder/decoder) | **Missing** | Depends on the order gateway protocol, which is not defined yet. |
| Bi-directional lock-free queues (trading engine ↔ order gateway client) | **Missing** | — |

### Present in the code but not in the target diagram

- **Price simulation** ([`PriceGenerator`](../include/pricing/PriceGenerator.h), [`MarketSimulator`](../include/simulation/MarketSimulator.h)): synthetic prices that do not come from the book. In the target architecture, prices come from matching. Simulated flow should come from participant trading algorithms or a workload driver.
- **HTTP/WebSocket API** ([`server.cpp`](../src/transport/server.cpp)): useful for inspection and demos. It can stay as a side channel next to the UDP/TCP paths, but it is not the low-latency path.
- **`MarketDataStore`**: latest-price cache for the HTTP API.
- **Build, tests, CI**: CMake presets, GoogleTest suites, sanitizer and coverage jobs ([CI/CD](ci-cd.md)).

## Runtime threading today vs. target

| | Today ([`main.cpp`](../apps/market_data_service/main.cpp)) | Target |
| --- | --- | --- |
| Threads | Main loop (simulate prices every 1 s and broadcast), server accept thread, one Asio `io_context` thread for WebSockets | One thread per component (gateway I/O, sequencer/matching, publisher), optionally pinned to cores |
| Hand-off | Direct calls plus `std::mutex` | Lock-free SPSC queues between components |
| Order input | None at runtime (C++ API and tests only) | TCP order gateway |
| Market data output | HTTP/WebSocket JSON | UDP multicast with a binary protocol |

## Gaps, in suggested build order

Each step can be tested on its own and builds on the one before.

1. **Exchange domain basics.** Integer price ticks, exchange-assigned order IDs, a client ID, cancel through the manager, and an order-ID index in the book. Covers backlog EX-010, EX-011 and EX-013.
2. **Internal message types.** Fixed-size structs for client requests, client responses and market updates, replacing string events. Covers EX-012 and EX-040.
3. **Lock-free SPSC queue.** A bounded ring buffer with tests, including a ThreadSanitizer run.
4. **Matching engine thread.** Drains the request queue, applies requests to `OrderBookManager`/`OrderBook`, and writes to the response and market-update queues. Remove the manager mutex from the hot path.
5. **Order gateway server and FIFO sequencer.** TCP sessions, a binary order protocol (decoder/encoder), and sequencing by receive time. HTTP `POST /api/orders` (EX-020) can stay as a convenience front-end on the same request queue.
6. **Market data publisher.** Binary encoder, sequence numbers, UDP multicast incremental stream, and a snapshot stream. Feeds from matching, not from `PriceGenerator`. Covers EX-030 and EX-031.
7. **Participant side.** Market data consumer, participant book, order gateway client, and a simple trading algorithm. This also replaces `MarketSimulator` as the source of market activity.
8. **Determinism and measurement.** Journal the sequenced request stream for replay (EX-070, EX-072). Measure latency for each hop (EX-071).

### Decisions this architecture brings forward

The backlog currently puts a binary or FIX-like gateway and multi-threaded matching under **Later Work**, and has HTTP order entry as the next milestone. Following this diagram moves these decisions earlier:

- Is HTTP order entry (EX-020) the first step toward the TCP gateway, or is it skipped?
- What is the order and market-data wire format: a custom fixed-layout binary format, SBE-style, or FIX-like?
- Is multicast tested on loopback only, or across machines? Windows and Linux handle multicast loopback and interface binding differently.
- One matching thread for all symbols, or one owner thread per symbol?
- Are participants separate processes, or a library linked into a test harness first?
