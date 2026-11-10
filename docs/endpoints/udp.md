---
title: UDP Top Bid
sidebar_position: 4
---

# UDP Top Bid Stream

The relay can push the current top bid over a reliable UDP session. Each update is the same 188-byte SSZ object as the [v2 WebSocket stream](./websockets), with a nanosecond timestamp. Use `getHeader` when you need a full block bid.

The session retransmits lost packets and delivers each message whole. Open a session, register once, and then read updates. The relay sends a new update each time the top bid changes.

## Registration

Send one SSZ message within 1 second of the session opening. The relay closes the session if this message is late, malformed, or not tied to your API key.

| Field | Size | Description |
| --- | --- | --- |
| `api_key` | 16 bytes | Raw UUID bytes for your builder API key |
| `builder_pubkey` | 48 bytes | BLS public key registered to that key |

The relay allows a small number of sessions per API key. After a successful registration it ignores further messages from you and only sends top-bid updates.

## Top bid update

Each update is 188 bytes, little-endian, with the same field order as the v2 WebSocket payload.

| Offset | Field | Size |
| --- | --- | --- |
| 0 | `timestamp` | 8 bytes, Unix time in nanoseconds |
| 8 | `slot` | 8 bytes |
| 16 | `block_number` | 8 bytes |
| 24 | `block_hash` | 32 bytes |
| 56 | `parent_hash` | 32 bytes |
| 88 | `builder_pubkey` | 48 bytes |
| 136 | `fee_recipient` | 20 bytes |
| 156 | `value` | 32 bytes, wei |

## Session behavior

This is a latest-value feed from the current auction leader. A session that falls behind is closed. Open a new session and register again to receive the current top bid. Do the same if the leader changes and the session closes.

## Testing

This stream is in testing on mainnet. Contact us for the endpoint, an API key, and connection details on [Telegram](https://t.me/AestusRelay) or via [email](mailto:contact@aestus.live).
