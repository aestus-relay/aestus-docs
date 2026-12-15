---
title: Hoodi and Glamsterdam
sidebar_position: 1
---

# Hoodi and Glamsterdam

## Commit-Boost

[Commit-Boost ePBS configuration](https://commit-boost.github.io/commit-boost-client/get_started/epbs/) · `cb-config.toml`

```toml
chain = "Hoodi"

[pbs]
port = 18550

[pbs.delegate_key]
pubkey = "0x<your-delegate-public-key>"
keystore = "/etc/commit-boost/delegate/keystore.json"
password = "/etc/commit-boost/delegate/password.txt"

[[relays]]
id = "aestus"
url = "https://0xb521be5a203f0d67e53c3acafbe68e25cf0e44a970b3f9fe10a608f2d1e56a153b253e5d4622bd5073b93482ef5d50fb@hoodi.aestus.live"
```

Validator settings · Local Commit-Boost

```yaml
url: "http://127.0.0.1:18550"
auth_data: "0x<your-delegate-public-key>"
```

## MEV-Boost

[MEV-Boost Gloas configuration](https://www.mev-boost.org/gloas) · `config.yaml`

```yaml
relays:
  - url: "https://0xb521be5a203f0d67e53c3acafbe68e25cf0e44a970b3f9fe10a608f2d1e56a153b253e5d4622bd5073b93482ef5d50fb@hoodi.aestus.live"
    auth_data: "0x686f6f64692e6165737475732e6c697665"
```

```sh
mev-boost -hoodi -config config.yaml
```

Validator settings · Local MEV-Boost

```yaml
url: "http://127.0.0.1:18550"
auth_data: "0x686f6f64692e6165737475732e6c697665"
```

## Lighthouse

[Direct builder configuration](https://lighthouse-book.sigmaprime.io/gloas_builder_config.html) · `<datadir>/validators/builder_definitions.yml`

```yaml
builders:
  - enabled: true
    url: "https://hoodi.aestus.live"
    auth_data: "0x686f6f64692e6165737475732e6c697665"
    max_execution_payment: 1000000000  # Example trust limit in gwei (1 ETH)
    builder_pubkeys:
      - "0xb521be5a203f0d67e53c3acafbe68e25cf0e44a970b3f9fe10a608f2d1e56a153b253e5d4622bd5073b93482ef5d50fb"
```

## WebSocket bid streaming

[Commit-Boost](https://commit-boost.github.io/commit-boost-client/get_started/epbs/#bid-streaming) · Add to the Aestus `[[relays]]` entry

```toml
get_header = "stream"
```

[Lighthouse](https://sigmaprime.io/blog/glamsterdam-hoodi/) · Beacon node flag for direct connections

```sh
--builder-bid-streaming
```

Proposer endpoint

```text
wss://hoodi.aestus.live/eth/v1/builder/execution_payload_bid_stream/{slot}/{parent_hash}/{parent_root}/{proposer_pubkey}
```

WebSocket upgrade headers

```text
Date-Milliseconds: <unix-time-ms>
X-Timeout-Ms: <timeout-ms>
X-Request-Auth: <base64(SSZ(SignedBuilderRequestAuth))>
```
