---
title: Data API
sidebar_position: 4
---

# Data API

Public HTTP `GET` endpoints for querying delivered payloads, received builder bids, validator registrations, and merged blocks on `mainnet` and `hoodi`.

All Data API endpoints — across V1 and V2 combined — share a global **[10 requests/second per IP](./rate-limits#data-api-endpoints)** rate limit.

## V1 Endpoints

| Endpoint | Description |
| --- | --- |
| `/relay/v1/data/bidtraces/proposer_payload_delivered` | Delivered block bidtraces |
| `/relay/v1/data/bidtraces/builder_blocks_received` | Builder bid submissions |
| `/relay/v1/data/validator_registration` | Latest validator registration |
| `/relay/v1/data/merged_blocks` | Merged block summary for a slot |
| `/relay/v1/data/merged_txs` | Merged transaction status |

## V2 Endpoints

| Endpoint | Description |
| --- | --- |
| `/relay/v2/data/bidtraces/proposer_payload_delivered` | Delivered block bidtraces with `region` |
| `/relay/v2/data/bidtraces/builder_blocks_received` | Per-region bid submissions with `region` and `live_ts` |

## Delivered Payloads (`proposer_payload_delivered`)

Returns bidtraces for blocks delivered to proposers through Aestus.

- **V1:** `GET /relay/v1/data/bidtraces/proposer_payload_delivered`
- **V2:** `GET /relay/v2/data/bidtraces/proposer_payload_delivered`

### Query Parameters

All parameters are optional:

| Param | Type | Notes |
| --- | --- | --- |
| `slot` | `u64` | Exact slot (cannot combine with `cursor`) |
| `cursor` | `u64` | Pagination slot cursor (cannot combine with `slot`) |
| `limit` | `u64` | Max rows returned (default `200`, max `200`) |
| `block_hash` | `bytes32` | Execution `block_hash` |
| `block_number` | `u64` | Execution `block_number` |
| `proposer_pubkey` | `pubkey` | Validator BLS pubkey (`48 B` hex) |
| `builder_pubkey` | `pubkey` | Builder BLS pubkey (`48 B` hex) |
| `order_by` | `string` | `value` or `-value` (default: slot desc) |

### V1 & V2

V1 deduplicates delivered payloads by `block_hash` and omits `region`. V2 returns the same fields plus `region`:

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

- **`region`** (`string | null`): Relay region that delivered the payload.

## Builder Bids Received (`builder_blocks_received`)

Returns builder block submissions received by the relay (retained for **90 days**).

- **V1:** `GET /relay/v1/data/bidtraces/builder_blocks_received`
- **V2:** `GET /relay/v2/data/bidtraces/builder_blocks_received`

### Query Parameters

At least one of `slot`, `block_hash`, `block_number`, or `builder_pubkey` is required:

| Param | Type | Notes |
| --- | --- | --- |
| `slot` | `u64` | Target slot (returns full slot unless `limit` is set) |
| `block_hash` | `bytes32` | Execution `block_hash` |
| `block_number` | `u64` | Execution `block_number` |
| `builder_pubkey` | `pubkey` | Builder BLS pubkey (`48 B` hex) |
| `limit` | `u64` | Max rows (default/max `500` when `slot` is omitted) |

### V1 & V2

V1 deduplicates submissions by `block_hash`. V2 returns per-region submission rows and adds `region` and `live_ts`:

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

- **`region`** (`string | null`): Regional instance that received the submission.
- **`live_ts`** (`u64 | null`): Unix timestamp in nanoseconds — 64-bit JSON integer.
  - **Optimistic submissions:** `live_ts` is stamped synchronously after sorting.
  - **Non-optimistic (simulated) submissions:** `live_ts` records when simulation succeeded and the bid entered the auction.

## Validator Registration (`validator_registration`)

Returns the latest signed validator registration for `pubkey`:

```
GET /relay/v1/data/validator_registration?pubkey={bls_pubkey}
```

Returns `400` / `404` if the validator has not registered with Aestus.

## Merged Blocks and Transactions (`merged_blocks`, `merged_txs`)

### Merged Blocks (`merged_blocks`)

```
GET /relay/v1/data/merged_blocks?slot={slot}
```

Returns block-merging outcomes recorded for `slot`:

```json
[
  {
    "slot": "15768200",
    "block_number": "26528152",
    "original_block_hash": "0x5ad8f5634e868f8f405bad5616710e3ab46392252377ed9784a4ab2d1998edff",
    "block_hash": "0x21df2987bbd9b01289b421d07489f04626f242608bb05d8f1df800b96edf0d54",
    "original_value": "37856054439214455",
    "proposer_value": "37866217224985407",
    "total_merged_value": "57447029043808",
    "base_builder_revenue": "10162785770952",
    "relay_revenue": "26958671730952",
    "original_tx_count": "376",
    "merged_tx_count": "386",
    "original_blob_count": "12",
    "merged_blob_count": "12",
    "original_gas_used": 41676260,
    "merged_gas_used": 42518274,
    "builder_inclusions": {
      "0x4838b106fce9647bdf1e7877bf73ce8b0bad5f97": {
        "contribution": "57447029043808",
        "revenue": "10162785770952",
        "txs": [
          "0x585f70380c825e876a86e70599e0b29055036659fe70cc22007d2223941ba192",
          "0x3c2d1705cea305eb4a785c22b654e1b6628c317988a53a769262997a4981afd2"
        ],
        "builder_id": "titan",
        "builder_pubkey": "0xa4ff9200f6e2848926987dd96059635d55656524a4fec681d537d05500cf96295eac30ae219a621d8a09e6d079f9245e"
      }
    }
  }
]
```

| Field | Description |
| --- | --- |
| `original_block_hash` / `block_hash` | Base block hash and final merged block hash |
| `original_value` | Base bid value in wei before merging |
| `proposer_value` | Total wei paid to proposer (`original_value` + merge share) |
| `total_merged_value` | Gross wei added by merged orders |
| `base_builder_revenue` | Base builder's wei share of merge uplift |
| `relay_revenue` | Relay's wei share of merge uplift |
| `original_*` / `merged_*` | Tx count, blob count, and gas used before/after merging |
| `builder_inclusions` | Per-donor map (keyed by fee recipient) with `contribution`, net `revenue`, merged `txs`, `builder_id`, and `builder_pubkey` |

### Merged Transactions (`merged_txs`)

```
GET /relay/v1/data/merged_txs?slot={slot}&tx_hash={tx_hash}
```

Returns whether `tx_hash` was included in a delivered merged block for `slot` (`404` if no merge record exists for `(slot, tx_hash)`).

**Included (`merged: true`):**

```json
{
  "slot": "15768154",
  "tx_hash": "0x4a2a9fd2c6cca2a79bfa31d9be6cc31eef9c976a08103b78ddd0121896e30600",
  "block_hash": "0xf6701b459ad1116fd27795a0f0596cedab3495f0b0f20e8c3876cfbd4e7c7df0",
  "merged": true
}
```

**Skipped (`merged: false`):**

```json
{
  "slot": "15768154",
  "tx_hash": "0x91c0b8e73a115e04d7f84e2968b12a7e5c30f1a8d2c4b6e08f91a23c4d5e6f70",
  "base_block_hash": "0x5ad8f5634e868f8f405bad5616710e3ab46392252377ed9784a4ab2d1998edff",
  "merged": false,
  "reason": "duplicate"
}
```

| Field | Description |
| --- | --- |
| `merged` | `true` if included in the delivered block, `false` otherwise |
| `block_hash` | Final merged block hash (when `merged: true`) |
| `base_block_hash` | Base block hash evaluated against (when `merged: false`) |
| `reason` | Exclusion reason when `merged: false` (`zero_payment`, `out_of_space`, `replaced`, `invalid`, `duplicate`) |
