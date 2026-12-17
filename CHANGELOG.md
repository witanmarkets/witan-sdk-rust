# Changelog

Every release of the `witan-sdk` crate, newest first, grouped the way
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) groups them.

## Unreleased

### Fixed

- `Error::PaymentRequired` now carries the price and the pay URL of an x402 v2 402, which sends its offer
  base64-encoded in the `PAYMENT-REQUIRED` header: `pay` is the offer's resource URL and `price` its USDC
  amount as `$x.yy`. The body's own offer or its `price` and `pay` fields still count when the header is
  missing or unreadable. Found by the x402-conformance suite.
- `read()` no longer turns a 200 whose body is not a unit, such as an error object, into an empty unit:
  `KnowledgeUnit` needs `id` and `title`, so such an answer is an `Error::Decode`. Found by the
  x402-conformance suite.

## 0.1.0 — 2026-10-23

### Added

- The first release: `search_error`, `search`, `read`, `datasets`, `dataset`, `dataset_data`, `query`,
  `quota` and `credits`, async on reqwest (rustls) and serde.
- `Client::builder()` with `api_key`, `base_url`, `user_agent`, `retries`, `timeout`; `WITAN_API_KEY` and
  `WITAN_BASE_URL` as fallbacks.
- `Error::Api` for every non-2xx answer and `Error::PaymentRequired` for a 402, with the price and the x402
  URL. Network errors, 429, 502, 503 and 504 are retried twice, honouring `Retry-After`.
