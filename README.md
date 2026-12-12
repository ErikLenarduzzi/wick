# Traders Arena

A free, gamified live crypto charting app that runs entirely in your browser.

- Drawing tools: trend lines, horizontal lines, boxes and Fibonacci retracements, saved per coin
- Live candlesticks for Binance USDT pairs (1m to 1W), watchlist with 24h change, symbol search. If Binance is blocked where you are, it switches to Coinbase on its own
- MA 20, MA 50, EMA 21, Bollinger bands, volume, RSI
- Automatic break of structure, change of character and fair value gap detection, with alerts
- Paper trading with a $10,000 balance, leverage up to 1000x and a liquidation line
- Every trade is a pixel-art battle: longs fight the Bear, shorts fight the Bull, and your leverage picks your weapon
- XP, levels, ranks, daily quests, badges, power-ups, an Armory and Boost mode boss rounds
- Dark mode by default, with an Arcade colour toggle

Everything is paper money. Nothing here places real orders or gives financial advice.

## Files

- `index.html`: the app with live prices from the Binance public market data feed
- Progress is saved in your browser. Use Profile, then Move your progress, to copy a save code or download a save file and load it on another device
- `demo.html`: the same app on simulated prices, for offline use

## Run it

Open `index.html` in a browser, or visit the GitHub Pages link for this repository.
Progress (XP, paper balance) is saved in your browser's local storage.

## Install as an app

Traders Arena is an installable web app (PWA). On Android or desktop Chrome/Edge, use the **Install app** button at the bottom of the page or in Profile. On iPhone/iPad, open the site in Safari, tap Share, then **Add to Home Screen**. The app opens full screen and still starts offline (live prices need internet).

Files: `manifest.webmanifest`, `sw.js` (caches only this site's own files, never market data) and `icons/`. The site is ready to be wrapped for Google Play with PWABuilder (pwabuilder.com).
