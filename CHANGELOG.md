# Changelog

All notable changes to this plugin are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.2] - 2026-12-09

### Security

- API responses are capped at 1 MiB. `curl` stops the transfer at the cap, and
  an aborted or oversized response is discarded before it is parsed.
- Coin names and symbols from the API and the cache file are rendered as plain
  text, limited in length, and stripped of control, bidi and zero-width
  characters, so remote text can no longer be interpreted as markup.
- Requests are restricted to HTTPS.

## [1.1.1] - 2026-12-09

### Fixed

- The pill now fits left and right bars: it shows the coin glyph over the 24h
  arrow instead of overflowing the bar. The price stays in the tooltip and the
  panel.
- Theme colors are read through `Commons.Color`, so they no longer depend on
  how Qt 6.12 resolves the bare `Color` name.

### Changed

- The default bar section is declared as `centerEnd`, which is where Omarchy
  already placed the pill.

## [1.1.0] - 2026-09-23

### Changed

- The bar pill shows the price with the same precision as the panel (for
  example `266.51` instead of `267`).

### Fixed

- The chart loading bar is clipped to the chart bounds.

## [1.0.1] - 2026-09-21

### Changed

- Search results are cached per query for 10 minutes.
- The on-disk price cache stores its timestamp, so a fresh quote skips the
  startup request. Cache files written by 1.0.0 still load.

### Fixed

- CoinGecko requests are throttled and shared across every bar instance, so
  opening the panel repeatedly or using several monitors no longer multiplies
  requests.
- Rate limits, server errors and network failures back off for 60s, 120s, then
  240s on every request path, with a retry countdown in the footer.

## [1.0.0] - 2026-09-21

### Added

- Bar pill with the Bitcoin Cash price and 24h direction.
- Popup panel with a 1D / 7D / 30D / 1Y chart, market stats and coin search.

[1.1.2]: https://github.com/fran-dv/bch-crypto-panel-omarchy/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/fran-dv/bch-crypto-panel-omarchy/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/fran-dv/bch-crypto-panel-omarchy/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/fran-dv/bch-crypto-panel-omarchy/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/fran-dv/bch-crypto-panel-omarchy/releases/tag/v1.0.0
