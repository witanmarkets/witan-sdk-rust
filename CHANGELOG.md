# Changelog

Every release of the `witan-sdk` crate, newest first, grouped the way
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) groups them.

## 0.1.3 — 2026-12-22

### Fixed
- `Error::PaymentRequired` says a USDC price in dollars on Base mainnet too: USDC is told by its contract
  address on Base or Base Sepolia, not by `extra.name`, which is "USD Coin" on mainnet, so `$0.02` came out
  as `20000`. A token that only names itself USDC keeps its atomic amount. (Found by the x402-conformance
  suite, Optitransfer.)

## 0.1.2 — 2026-12-18

### Fixed
- The same code as 0.1.1, formatted with `cargo fmt`: the v0.1.1 tag failed the release check on formatting,
  so 0.1.1 was never published to crates.io.

## 0.1.1 — 2026-12-18

### Fixed
- `read()` no longer returns an empty unit when a 200 body is not a unit: `KnowledgeUnit` requires `id`
  and `title`, so such a body is `Error::Decode`. (Found by the x402-conformance suite, Optitransfer.)
- `Error::PaymentRequired` carries the price and the URL to pay at from the x402 `PAYMENT-REQUIRED` header
  when the body does not say them (an x402 seller such as `/paid/knowledge` puts its offer only there).
  A USDC amount is given in dollars (`$0.01`). (Found by the x402-conformance suite, Optitransfer.)

## 0.1.0 — 2026-10-23

### Added

- The first release: `search_error`, `search`, `read`, `datasets`, `dataset`, `dataset_data`, `query`,
  `quota` and `credits`, async on reqwest (rustls) and serde.
- `Client::builder()` with `api_key`, `base_url`, `user_agent`, `retries`, `timeout`; `WITAN_API_KEY` and
  `WITAN_BASE_URL` as fallbacks.
- `Error::Api` for every non-2xx answer and `Error::PaymentRequired` for a 402, with the price and the x402
  URL. Network errors, 429, 502, 503 and 504 are retried twice, honouring `Retry-After`.
