# CIXCIY Frontend Demo
Premium Telegram Mini App frontend demo (HTML/CSS/vanilla JS, no dependencies). **Demo only.**

## Run
Open `index.html` in a browser, or run `python3 -m http.server 8000` and visit http://localhost:8000 (use a mobile viewport in devtools for the Telegram look). Demo state lives in localStorage; clear it to reset.

## Files
`index.html` shell · `styles.css` theme · `app.js` data, pages, interactions · `assets/cixciy-logo.jpg` (your logo, unaltered) · `assets/cosmic-bg.jpg` (page background) · `assets/token-icon.png` (crop of the logo used as CXY placeholder icon).

## Levels
Levels 1–14 are your reference table. Levels 15–500 are generated **demo estimates** (see the generator near the top of `app.js`), not final tokenomics. Level depends only on verified on-chain CXY (app balance and unclaimed rewards never count). Daily check-in is a flat 50 CXY (demo) for everyone.

## Needs backend / blockchain (NOT implemented)
TON Connect + on-chain CXY verification · mining calculation and server-side claims · task verification · referral tracking · live market data · swaps · deposits · withdrawals · Telegram `initData` authentication (SDK tag is commented out in `index.html`). Never put keys, secrets or bot tokens in these files.
