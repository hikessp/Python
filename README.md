# Investment Tools

***Ignore anything below about Tudor***

## CoveredCallsITM.py — ITM Covered Call Simulator

Evaluates in-the-money covered call setups: sell a call against stock you own (or are buying) to collect premium, trading capped upside for downside cushion and yield.

- **Live Option Chain** — load real expirations and ITM strikes for a ticker, with a full **strike comparison table** (Net Debit, Max Profit, Downside Protection %, Return %, Annualized %) so you can see the whole trade-off curve instead of checking strikes one at a time.
- **Position Parameters** — Stock Price, Strike, Premium, Expiration (click-to-pick calendar), Shares per Contract, feeding **Calculate** for the full breakdown, including an **ex-dividend risk warning** when a stock's estimated next ex-div date falls inside the option's life (early-assignment risk).
- **Simulations** — log a setup and later **Refresh**; before expiration it shows days remaining and ITM/OTM status, and once expiration passes it checks the actual closing price and settles the trade as Assigned or Expired Unassigned. **Show Realized Stats** reports your actual assignment rate and average realized return from closed trades.
- **Scanner** — maintain a separate watchlist and scan it for the single best ITM strike per ticker (nearest expiration past a minimum DTE, highest annualized return subject to a minimum downside-protection floor), flagging ex-dividend risk inline.

## sim_log.py

Small shared module both apps use for their trade logs — plain JSON file storage (`append_sim`, `load_sims`, `update_sim`, `delete_sim`). No database, no server.

## Setup

```
pip install -r requirements.txt
```

Requires Python 3 with `tkinter` (bundled on Windows/macOS installers; on Linux you may need a separate `python3-tk` package).

## Usage

```

python CoveredCallsITM.py
```

Each app is self-contained and can be run independently.

## Data files

Both apps persist state as JSON files next to the scripts, created automatically on first use:

| File | Used by | Contents |
|---|---|---|
| `tudor_sims.json` | Tudor5to1.py | Logged trade simulations |
| `watchlist.json` | Tudor5to1.py | Scanner watchlist |
| `covered_call_sims.json` | CoveredCallsITM.py | Logged covered-call simulations |
| `covered_call_watchlist.json` | CoveredCallsITM.py | Scanner watchlist |

These hold personal trading data, not source code — consider adding them (and `__pycache__/`) to `.gitignore` if you don't want your positions/watchlists in version control.

## Disclaimer

Educational/personal tools, not financial advice. Market data comes from `yfinance` (unofficial, delayed, not guaranteed) — always verify against your broker's live quotes before placing a real trade. Nothing here predicts price movement; the calculators only check whether a stated risk/reward setup meets a rule, using historical data as a proxy for a target you still have to judge yourself.
