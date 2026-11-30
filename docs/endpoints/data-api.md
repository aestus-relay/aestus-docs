---
title: Data API
sidebar_position: 5
---

# Data API

The Aestus relay exposes public HTTP `GET` endpoints for querying delivered payloads, received builder bids, validator registrations, and merged block metadata on both `mainnet` and `hoodi`.

All regions read from the same underlying archival database within an environment. You can query either the geo-steered host (`https://aestus.live`, `https://hoodi.aestus.live`) or a specific regional host (`https://eu.aestus.live`, `https://na.aestus.live`, `https://eu.hoodi.aestus.live`, `https://na.hoodi.aestus.live`).

## Public Endpoints

| Endpoint | Version | Rate Limit | Description |
| --- | --- | --- | --- |
| `/relay/v1/data/bidtraces/proposer_payload_delivered` | v1 | Unthrottled | Delivered block bidtraces (deduplicated by `block_hash`) |
| `/relay/v2/data/bidtraces/proposer_payload_delivered` | v2 | Unthrottled | Delivered block bidtraces with `region` |
| `/relay/v1/data/bidtraces/builder_blocks_received` | v1 | `10 req/s` per IP (shared with v2) | Builder bid submissions (deduplicated by `block_hash`) |
| `/relay/v2/data/bidtraces/builder_blocks_received` | v2 | `10 req/s` per IP (shared with v1) | Per-region builder bid submissions with `region` and `live_ts` |
| `/relay/v1/data/validator_registration` | v1 | Unthrottled | Latest signed validator registration for `pubkey` |
| `/relay/v1/data/merged_blocks` | v1 | `10 req/s` per IP | Block-merging summary and revenue split for `slot` |
| `/relay/v1/data/merged_txs` | v1 | Unthrottled | Inclusion status of `tx_hash` in a merged block for `slot` |

`validator_registration`, `merged_blocks`, and `merged_txs` are v1-only; `/relay/v2/data/*` paths exist only for `proposer_payload_delivered` and `builder_blocks_received`.

## Delivered Payloads (`proposer_payload_delivered`)

Returns bidtraces for blocks delivered to proposers through Aestus.

- **v1:** `GET /relay/v1/data/bidtraces/proposer_payload_delivered`
- **v2:** `GET /relay/v2/data/bidtraces/proposer_payload_delivered`

### Query Parameters

All parameters are optional:

| Parameter | Type | Description |
| --- | --- | --- |
| `slot` | `u64` | Exact slot number. Cannot be combined with `cursor`. |
| `cursor` | `u64` | Return payloads up to slot `cursor` for pagination. Cannot be combined with `slot`. |
| `limit` | `u64` | Maximum rows returned (default `200`, max `200`). |
| `block_hash` | `0x` hex (32 bytes) | Filter by execution payload `block_hash`. |
| `block_number` | `u64` | Filter by execution `block_number`. |
| `proposer_pubkey` | `0x` hex (48 bytes) | Filter by validator BLS public key. |
| `builder_pubkey` | `0x` hex (48 bytes) | Filter by builder BLS public key. |
| `order_by` | `string` | `value` (ascending) or `-value` (descending). Omit to sort by slot descending. |

### v2 Differences and Polling Guidance

v2 returns the same fields as v1 plus `region`:

```json
[
  {
    "slot": "13950120",
    "parent_hash": "0x7b9e6d8c3a5019f029f4be0d878462c9159f7d6e9e8655c6e0e7fd9f548c219a",
    "block_hash": "0x24d1e9bc4086f5f2e2b6b3a7f8a327b4b2a9d0ec0e7f3a18d71c6ef12c9b8a01",
    "builder_pubkey": "0xa32a8f26fb9f98b0989a2c4f6bc6a59c41f741c77019f47228f1a8dc2a8a5f2d6d09c41be07a13b97b87c079e88d3a10",
    "proposer_pubkey": "0x8e4c1d91a385f9937e58d21b6fb1b5b49b6c7b40a6ef79f1d0c83a61578091e27c10d2a96ef7c270f15d9d88b19c5304",
    "proposer_fee_recipient": "0x388c818ca8b9251b393131c08a736a67ccb19297",
    "gas_limit": "36000000",
    "gas_used": "21483920",
    "value": "48291047291048291",
    "block_number": "23894102",
    "num_tx": "184",
    "region": "LON"
  }
]
```

- **`region` (`string | null`):** Relay region that delivered the payload (`"LON"` for Europe / London, `"BHS"` for North America / Beauharnois). Historical rows may contain older edge region codes or `null` for blocks recorded before region tracking.
- **Polling interval (`>= 12s` on v2):** Responses on `/relay/v2/data/bidtraces/proposer_payload_delivered` are cached with a 12-second time-to-idle (`TTI`) keyed by query parameters. Polling the exact same unfiltered query (for example `?limit=10`) more frequently than once every 12 seconds resets the idle timer and continues serving the cached response. Poll once per slot (`>= 12s`) or query specific `slot` / `cursor` values.

## Builder Bids Received (`builder_blocks_received`)

Returns builder block submissions received by the relay. Bid submission records are retained for **90 days**.

- **v1:** `GET /relay/v1/data/bidtraces/builder_blocks_received`
- **v2:** `GET /relay/v2/data/bidtraces/builder_blocks_received`

### Query Parameters

At least one of `slot`, `block_hash`, `block_number`, or `builder_pubkey` is required:

| Parameter | Type | Description |
| --- | --- | --- |
| `slot` | `u64` | Slot number. Returns the full bid set for that slot unless `limit` is specified. |
| `block_hash` | `0x` hex (32 bytes) | Filter by execution payload `block_hash`. |
| `block_number` | `u64` | Execution `block_number`. Returns the full bid set for that block unless `limit` is specified. |
| `builder_pubkey` | `0x` hex (48 bytes) | Filter by builder BLS public key. |
| `limit` | `u64` | Maximum rows returned. Capped at `500` when `slot` is omitted; defaults to `500` when both `slot` and `block_number` are omitted. |

### v2 Differences (`region`, `live_ts`, and Per-Region Rows)

v1 deduplicates submissions by `block_hash`. v2 returns **one entry per regional auction instance** without deduplicating `block_hash`, and adds `region` and `live_ts`:

```json
[
  {
    "slot": "13950120",
    "parent_hash": "0x7b9e6d8c3a5019f029f4be0d878462c9159f7d6e9e8655c6e0e7fd9f548c219a",
    "block_hash": "0x24d1e9bc4086f5f2e2b6b3a7f8a327b4b2a9d0ec0e7f3a18d71c6ef12c9b8a01",
    "builder_pubkey": "0xa32a8f26fb9f98b0989a2c4f6bc6a59c41f741c77019f47228f1a8dc2a8a5f2d6d09c41be07a13b97b87c079e88d3a10",
    "proposer_pubkey": "0x8e4c1d91a385f9937e58d21b6fb1b5b49b6c7b40a6ef79f1d0c83a61578091e27c10d2a96ef7c270f15d9d88b19c5304",
    "proposer_fee_recipient": "0x388c818ca8b9251b393131c08a736a67ccb19297",
    "gas_limit": "36000000",
    "gas_used": "21483920",
    "value": "48291047291048291",
    "block_number": "23894102",
    "num_tx": "184",
    "timestamp": "1764495611",
    "timestamp_ms": "1764495611842",
    "region": "LON",
    "live_ts": 1764495611842321059
  }
]
```

- **Per-region rows:** When a builder submits the same block to both `LON` (`eu`) and `BHS` (`na`), v2 returns separate rows for each region with that region's arrival `timestamp_ms` and `live_ts`. Group by `(block_hash, region)` rather than assuming `block_hash` is unique.
- **`region` (`string | null`):** Regional instance that received the submission (`"LON"`, `"BHS"`, historical edge codes, or `null` for legacy rows).
- **`live_ts` (`u64 | null`):** Unix timestamp in **nanoseconds** — serialized as an **unquoted 64-bit JSON integer** (unlike `timestamp` in seconds and `timestamp_ms` in milliseconds, which are quoted strings for Flashbots v1 compatibility) — recording when the bid became live in the auction:
  - Note for JavaScript / IEEE-754 parsers: 19-digit nanosecond integers exceed `Number.MAX_SAFE_INTEGER` (`9007199254740991`), so parse `live_ts` with 64-bit integer / `BigInt` support if you need sub-microsecond precision.
  - For **optimistic** submissions, `live_ts` is stamped synchronously once submission decoding, validation, and sorting complete.
  - For **non-optimistic** (simulated) submissions, `live_ts` records when simulation succeeded and the bid entered the auction. Because simulated `live_ts` updates are written asynchronously (retrying for up to 6 seconds if simulation finishes before the initial submission batch is flushed to Postgres), `live_ts` may be `null` briefly right after slot end, or permanently `null` if the bid failed/dropped simulation or predates `live_ts` tracking.
- **Shared rate limit:** `/relay/v1/data/bidtraces/builder_blocks_received` and `/relay/v2/data/bidtraces/builder_blocks_received` share one `10 req/s` per-IP bucket per region.

## Validator Registration (`validator_registration`)

Returns the latest signed registration record for a validator BLS public key:

```
GET /relay/v1/data/validator_registration?pubkey={bls_pubkey}
```

Returns `400` / `404` if the validator has not registered with Aestus.

## Merged Blocks and Transactions (`merged_blocks`, `merged_txs`)

Query block-merging outcomes recorded by the relay:

- **Merged blocks (`10 req/s` per IP):**
  ```
  GET /relay/v1/data/merged_blocks?slot={slot}
  ```
  Returns merged block metadata for `slot`, including `original_block_hash`, `block_hash`, `original_value`, `proposer_value`, `total_merged_value`, `base_builder_revenue`, `relay_revenue`, transaction/blob/gas counts, and `builder_inclusions`.
- **Merged transactions:**
  ```
  GET /relay/v1/data/merged_txs?slot={slot}&tx_hash={tx_hash}
  ```
  Returns whether `tx_hash` was merged in `slot` (`merged: true | false`), along with `block_hash`, `base_block_hash`, or rejection `reason` when recorded. Returns `404` when no merge record exists for `(slot, tx_hash)`.
