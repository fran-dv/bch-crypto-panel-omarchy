# BCH Crypto Panel

A Bitcoin Cash price pill for the [Omarchy](https://omarchy.org) bar. Click it for a panel with a live chart, market stats and search for any other coin. Prices come from the free [CoinGecko](https://www.coingecko.com/en/api) API, with no API key.

![The bar pill and the panel it opens, with the BCH price, chart and market stats](preview.png)

## Install

```bash
omarchy plugin add https://github.com/fran-dv/bch-crypto-panel-omarchy.git
```

Move it anywhere on the bar, for example right after the weather pill:

```bash
omarchy bar move bch-crypto-panel --after omarchy.weather
```

### Update

```bash
omarchy plugin update bch-crypto-panel
omarchy restart shell   # the running shell keeps the old version until it restarts
```

Release notes are in [CHANGELOG.md](CHANGELOG.md).

### Remove

```bash
omarchy plugin remove bch-crypto-panel
rm -f ~/.cache/bch-crypto-panel.json   # optional: the cached last price
```

If you added the optional keybinding below, delete that line from `~/.config/hypr/bindings.lua` too.

## Features

- **Bar pill**: coin glyph, USD price, and a green or red arrow for the 24h direction, like `₿ 266.51▲`. Hover for the coin name and 24h change. On a left or right bar it shrinks to the glyph over the arrow.

  ![The pill on the bar, next to the clock and weather](assets/pill.png)

- **Chart**: 1D / 7D / 30D / 1Y area chart with a hover crosshair and a price and time tooltip, colored by the move over the selected range.
- **Market stats**: 24h high and low, market cap with rank, and 24h volume.
- **Coin search**: look up any coin CoinGecko lists. It's a temporary view, and closing the panel always returns to BCH.
- **Theme aware**: up and down colors come from your Omarchy theme's `green` and `red`, and everything else follows the shell palette.

## Usage

| Action               | Result                                    |
| -------------------- | ----------------------------------------- |
| Left-click pill      | Toggle panel                              |
| Middle-click pill    | Refresh now                               |
| Hover pill           | Coin name, price and 24h change           |
| `/` or `s`           | Focus search (↑/↓ + Enter to pick a coin) |
| `1`–`4` or `h` / `l` | Switch chart range                        |
| `r`                  | Refresh                                   |
| `Esc`                | Back to BCH, then close                   |
| `Tab`                | Move to the next bar panel                |

### Optional keybinding

Add to `~/.config/hypr/bindings.lua`:

```lua
o.bind("SUPER + ALT + C", "Crypto prices", "omarchy-shell shell toggle bch-crypto-panel")
```

## Requirements

`curl` and a Nerd Font for the `₿` glyph. Both ship with Omarchy.

## Network and data

- Prices come from `api.coingecko.com` over HTTPS. Requests carry only a coin id, a chart range, or the search text you type. Responses over 1 MiB are discarded, and coin names from the API are shown as plain text.
- The price refreshes in the background about once a minute. Results are cached and shared across monitors, so opening the panel repeatedly adds no extra requests.
- If CoinGecko rate-limits or fails, the plugin waits 60s, then 120s, then 240s before retrying. The last data stays on screen and the footer shows the countdown.
- The last price is saved to `~/.cache/bch-crypto-panel.json` so the pill has a value right after login.

## License

[MIT](LICENSE)
