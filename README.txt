RenkoSizer Portable — Renko Box Size Calculator
================================================

HOW TO USE:
1. Copy this entire "RenkoSizer-Portable" folder to:
   - Google Drive
   - OneDrive
   - Dropbox
   - Any USB drive
   - Or just keep it on your desktop

2. Open "index.html" in any browser (Chrome, Edge, Firefox, Safari)
   - That's it. No installation, no server, no Node.js needed.

3. Search for any instrument (NIFTY, RELIANCE, GOLD, etc.)
   - It will try to fetch live price from Yahoo Finance
   - If it can't (CORS/offline), you can enter the price manually

FEATURES:
- 80+ instruments (NSE Indices, F&O Stocks, MCX Commodities)
- All lot sizes verified from OptionPerks.com (Feb 2026 NSE data)
- 12 timeframes (15s, 30s, 1m, 3m, 5m, 10m, 15m, 30m, 1H, 2H, 4H, Daily)
- 4 calculation methods:
  * Traditional (1/N of Price — TradingView standard)
  * Professional (Prashant Shah / Definedge price-level lookup)
  * Dr Devendra (Shadow Candle Theory — % of LTP)
  * % of LTP reference (0.05%, 0.25%, 0.50%, 1%, 3%)
- Export to CSV
- Works completely offline (just enter price manually)
- Dark trading terminal theme
- Mobile responsive

NOTE ON LIVE PRICES:
- Yahoo Finance API may be blocked by browser CORS policy
  when opening as a local file. If price doesn't load, just
  type the current price manually — all calculations work the same.
- For best live-price experience, host on any simple web server
  or use a browser extension that disables CORS.
