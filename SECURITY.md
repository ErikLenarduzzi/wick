# Security

Traders Arena is a static page with no server, no accounts and no real money. It only reads public market data from Binance (or Coinbase as a backup) and keeps your progress in your own browser's local storage.

## What protects it

- A Content Security Policy in each page only lets the app talk to the Binance public data feed and Google Fonts. Any injected script could not send your data anywhere else or load code from other sites.
- All text from symbols, files and saved data is escaped before it is shown on the page.
- Live prices and saved progress are checked before use, so broken or tampered data is skipped instead of breaking the app.
- There are no API keys, passwords or secrets in this repository. Never add any.

## Reporting a problem

If you find a security issue, please open a private report from the **Security** tab of this repository ("Report a vulnerability") instead of a public issue.
