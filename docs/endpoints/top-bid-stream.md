---
title: Top Bid Stream
sidebar_position: 3
---

# Top Bid Stream

The Aestus relay pushes real-time top-bid updates as auction state changes over both **TCP (WebSocket)** and **UDP**. For signed bids on Hoodi, see [proposer bid streaming](../validator/hoodi-glamsterdam.md#websocket-bid-streaming).

Both transports deliver the same **188-byte little-endian SSZ** payload, compatible with the [Titan Relay spec](https://docs.titanrelay.xyz/builders/builder-integration#websocket-topbid-stream).

## Payload Format (188 Bytes SSZ)

| Offset | Field | Size | Notes |
| --- | --- | --- | --- |
| `0` | `timestamp` | `8 B` | Unix time (`ns` on WebSocket v2 & UDP; `ms` on WebSocket v1) |
| `8` | `slot` | `8 B` | Target slot |
| `16` | `block_number` | `8 B` | Execution block number |
| `24` | `block_hash` | `32 B` | Execution block hash |
| `56` | `parent_hash` | `32 B` | Parent execution block hash |
| `88` | `builder_pubkey` | `48 B` | Builder BLS public key |
| `136` | `fee_recipient` | `20 B` | Proposer fee recipient |
| `156` | `value` | `32 B` | Bid value in wei (`uint256`) |

## TCP (WebSocket) Stream

The WebSocket stream is public and open across geo-steered and regional endpoints. **v2** (nanosecond timestamps) is recommended; **v1** (millisecond timestamps, `/relay/v1/builder/top_bid`) will be deprecated soon.

### Mainnet

| Region | Endpoint |
| --- | --- |
| Global (geo-steered) | `wss://mainnet.aestus.live/relay/v2/builder/top_bid` |
| Europe | `wss://eu.aestus.live/relay/v2/builder/top_bid` |
| North America | `wss://na.aestus.live/relay/v2/builder/top_bid` |

### Hoodi

| Region | Endpoint |
| --- | --- |
| Global (geo-steered) | `wss://hoodi.aestus.live/relay/v2/builder/top_bid` |
| Europe | `wss://eu.hoodi.aestus.live/relay/v2/builder/top_bid` |
| North America | `wss://na.hoodi.aestus.live/relay/v2/builder/top_bid` |

## UDP Stream

The relay also supports pushing the 188-byte nanosecond top-bid update over a reliable UDP session. Lost packets are retransmitted and each update is delivered whole whenever the top bid changes.

### Registration (64 Bytes SSZ)

Send one 64-byte SSZ registration message within **1 second** of opening a session. Sessions with late, malformed, or unauthorised registrations are closed.

| Offset | Field | Size | Notes |
| --- | --- | --- | --- |
| `0` | `api_key` | `16 B` | Raw UUID bytes for your builder API key |
| `16` | `builder_pubkey` | `48 B` | BLS public key registered to that key |

Each API key is permitted a small number of concurrent sessions. After registration succeeds, client messages are ignored and the relay streams 188-byte top-bid updates.

### Session Behavior & Access

The UDP stream is a latest-value feed from the current auction leader. If a session falls behind or the leader changes, the relay closes the session — open a new session and register again to resume.

UDP streaming is currently in testing on `mainnet`. Contact us on [Telegram](https://t.me/AestusRelay) or via [email](mailto:contact@aestus.live) for the endpoint, an API key, and connection details.
