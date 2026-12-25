# Compounding Ladder

A single-file position-sizing calculator for **XAUUSD (gold)** and **USDT/BTC**. It builds a compounding ladder of up to 60 levels so you can see the risk, profit target, and lot size at every step, and track which level you are currently trading.

## Run it

No build step or dependencies — open `index.html` in any modern browser.

## Features

- **Symbol presets** — XAUUSD and USDT/BTC with editable ticket/pip values.
- **Two lot-size methods**
  - **Risk ÷ Ticket:** `lot size = (balance × risk %) ÷ ticket value per 1.0 lot`
  - **Target ÷ Pips:** `lot size = profit target ÷ (pips × pip value per 1.0 lot)`
- **Configurable ladder** — starting balance, risk/growth % per level, ticket value or pips target, and 2–60 levels.
- **Level tracker** — mark a level as a win (↑) or loss (↓), or click any row in the ladder to jump to it.
- **Full ladder table** — starting balance, risk %, risk ($), profit goal, ticket/pips divisor, lot size, and ending balance per level.
- **Auto-save** — settings and current level are kept in the browser via `localStorage`.
- **Dark single-file UI** — plain HTML/CSS/JS with Google Fonts.

## How a level is calculated

- **Profit target** = starting balance × risk/growth %
- **Ending balance** = starting balance + profit target
- The next level starts from the previous level's ending balance.
- **Risk ($)** = profit target on level 1; on later levels it equals the previous level's profit target.
- **Lot size** uses whichever method is selected above.

## Notes

- For planning and educational use only — not financial advice.
- Contract specifications vary by broker. Confirm ticket value, pip value, and lot size for your symbol before trading.

## Files

- `index.html` — the complete calculator (HTML, CSS, and JavaScript in one file).
