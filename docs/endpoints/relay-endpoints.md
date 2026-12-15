---
title: Relay Endpoints
sidebar_position: 1
---

# Relay Endpoints

The Aestus relay runs multi-region deployments for both `mainnet` and `hoodi`. Traffic is geo-steered to the nearest relay instance to minimise latency for proposers and builders.

## Mainnet

| Endpoint | Description |
|----------|-------------|
| `https://aestus.live` | Primary endpoint (geo-steered) |
| `https://eu.aestus.live` | Europe (OVH London, UK) |
| `https://na.aestus.live` | North America (OVH Beauharnois, Canada) |

**Relay URL:**
```
https://0xa15b52576bcbf1072f4a011c0f99f9fb6c66f3e1ff321f11f461d15e31b1cb359caa092c71bbded0bae5b5ea401aab7e@aestus.live
```

**Filtering (OFAC) URL:**
```
https://0xa15b52576bcbf1072f4a011c0f99f9fb6c66f3e1ff321f11f461d15e31b1cb359caa092c71bbded0bae5b5ea401aab7e@filter.aestus.live
```

### Geo-steering

`aestus.live` uses DNS-based geo-steering to route traffic to the nearest region:

Each region runs independent auction instances.

### Builder direct endpoints

We also provide dedicated paths that bypass load balancing. These require an API key. Contact us if you are interested in helping to test these features.

## Hoodi (Testnet)

[Hoodi and Glamsterdam configuration](../validator/hoodi-glamsterdam.md)

| Endpoint | Description |
|----------|-------------|
| `https://hoodi.aestus.live` | Primary endpoint (geo-steered) |
| `https://eu.hoodi.aestus.live` | Europe (OVH London, UK) |
| `https://na.hoodi.aestus.live` | North America (OVH Beauharnois, Canada) |

**Relay URL:**
```
https://0xb521be5a203f0d67e53c3acafbe68e25cf0e44a970b3f9fe10a608f2d1e56a153b253e5d4622bd5073b93482ef5d50fb@hoodi.aestus.live
```

**Filtering (OFAC):**
```
https://0xb521be5a203f0d67e53c3acafbe68e25cf0e44a970b3f9fe10a608f2d1e56a153b253e5d4622bd5073b93482ef5d50fb@filter.hoodi.aestus.live
```

## Top Bid Stream

Real-time top-bid updates are available over both **TCP (WebSocket)** and **UDP**:

| Network | WebSocket (TCP) |
| --- | --- |
| Mainnet | `wss://mainnet.aestus.live/relay/v2/builder/top_bid` |
| Hoodi | `wss://hoodi.aestus.live/relay/v2/builder/top_bid` |

A reliable **UDP** top-bid stream carrying the same 188-byte nanosecond SSZ update is also available for testing on `mainnet` (contact us on [Telegram](https://t.me/AestusRelay) or via [email](mailto:contact@aestus.live)). See [Top Bid Stream](./top-bid-stream) for both transports and wire formats.

## Data API

Public v1 and v2 Data API endpoints are available on all regional and geo-steered hosts for querying delivered payloads, received builder bids, validator registrations, and merged blocks. See [Data API](./data-api) for paths, schemas, and rate limits.
