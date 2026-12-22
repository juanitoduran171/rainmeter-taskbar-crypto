# Taskbar Crypto for Rainmeter

**English** | [Español](README.es.md)

Live crypto prices in the empty space of your Windows 11 taskbar. Three compact [Rainmeter](https://www.rainmeter.net/) skins that use Binance's public market data. No account or API key needed.

[![Buy me a coffee with PayPal](https://img.shields.io/badge/Buy%20me%20a%20coffee-PayPal-0070BA?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/juanitoduranp)

## Skins

| Skin | Preview |
|---|---|
| **Candle**: a bar grows from the center, right and green when the coin is up over 24h, left and red when it is down | <img src="images/candle.png" width="396" alt="Candle skin"> |
| **MiniChart**: a 24h chart under the price | <img src="images/mini-chart.png" width="348" alt="MiniChart skin"> |
| **BackgroundChart**: a 24h chart behind the text, the narrowest of the three | <img src="images/background-chart.png" width="315" alt="BackgroundChart skin"> |

*Previews are simulated with sample data.*

## Install

1. Install [Rainmeter](https://www.rainmeter.net/).
2. Download this repository (**Code > Download ZIP**) and extract it.
3. Copy the `TaskbarCrypto` folder to `Documents\Rainmeter\Skins`.
4. In Rainmeter, click **Refresh all** and load one of the skins.
5. Drag it onto an empty part of the taskbar.

If it won't go over the taskbar, right-click the skin, open **Settings**, turn off **Keep on screen** and set **Position** to **Stay topmost**. Switch between styles by right-clicking the skin and choosing **Variants**.

## Customize

Right-click the skin, choose **Edit skin** and change the values under `[Variables]`:

| Variable | What it does |
|---|---|
| `Symbol1`, `Label1`, `Decimals1` | Binance pair (such as `SOLUSDT`), name shown and price decimals. Same for `2` and `3` |
| `Scale` | Overall size. `1` fills the default taskbar height |
| `Pitch`, `ColW` | Distance between coins and column width |
| `UpCol`, `DownCol` | Colors for up and down |
| `CandleMax` | *Candle*: 24h change (%) that fills the bar |
| `FillAlpha`, `LineAlpha` | *Charts*: opacity of the fill and of the line (`LineAlpha` is only in BackgroundChart) |

Save the file and refresh the skin to see the changes.

## Good to know

- Prices refresh about every 4 seconds. Charts use 2-hour closes from the last 24h, and their tip follows the live price.
- Each chart is scaled to its own low and high, so compare shapes, not heights.
- `Offline` means Binance can't be reached. Its API is blocked in some countries.
- For information only, not financial advice. Not affiliated with Binance or Rainmeter.

## Credits and license

Based on [Minimal Crypto Tracker](https://github.com/JacobA2000/Rainmeter-MinimalCryptoTracker) by Jacob Allen. Changes: new compact taskbar layout, 24h-based colors, animated candle and 24h charts.

Licensed under [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/), the same license as the original. The skins are free, and donations are optional and unlock nothing.
