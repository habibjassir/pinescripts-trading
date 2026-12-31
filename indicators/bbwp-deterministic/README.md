# BBWP+ — Bollinger Band Width Percentile (Deterministic)

Source: [`bbwp_deterministic.pine`](./bbwp_deterministic.pine) • Pine Script v6 • License: MPL-2.0

## Overview

`BBWP+` builds on `The_Caretaker`'s open-source **Bollinger Band Width Percentile (BBWP)** indicator and **John A. Bollinger**'s *BandWidth* and *BandWidth Delta* concepts.

Standard BBWP ranks current Bollinger Band Width against its historical lookback window on a `0–100%` scale. However, reading raw percentile turns visually can still be ambiguous—especially when older high-volatility bars roll off the lookback window or when a symbol has limited history. `BBWP+` adds a deterministic 4-state volatility machine, a *BandWidth Delta* anti-drop-off filter, bar-close confirmation, and native TradingView alerts while keeping the original BBWP line and spectrum visuals intact.

## What's New vs. Original BBWP

- **Warm-Up, Short-History & Buffer Fix (`ta.percentrank`):** Replaces the manual percentile loop with Pine Script's built-in `ta.percentrank()`. In the original loop, `na` values during the initial `Length + Lookback` bars evaluated as `<=` current BBW and artificially inflated early percentiles. By default (`Require Full Lookback Window = false`), `BBWP+` expands the lookback across available valid non-`na` bars (`1..Lookback`) so **Monthly (`1M`), Weekly (`1W`), and newly listed charts plot immediately with zero `na` bias** (requiring 252+ monthly bars would leave most assets blank). Enabling `Require Full Lookback Window` waits for a complete sample before plotting. Supports lookbacks up to `5000` bars with `max_bars_back = 5000`.
- **BandWidth Delta Anti-Drop-Off Filter:** Rolling percentiles can rise solely because an extreme volatility bar aged out of the lookback window—even when current volatility is flat or shrinking. Enabling the *BandWidth Delta* filter requires raw BandWidth to actually expand (`bbw > bbw[1]`) to confirm an expansion trigger, and contract (`bbw < bbw[1]`) to confirm cooling from an extreme high.
- **Deterministic 4-State Machine:** Tracks explicit volatility regimes (`STATE_NEUTRAL`, `STATE_COMPRESSED`, `STATE_EXPANDING`, `STATE_EXHAUSTED`) to prevent repeated triggers while volatility climbs out of low readings and to cleanly re-arm if an expansion fails and falls back into compression.
- **Bar-Close Confirmation:** Optional `barstate.isconfirmed` gating on state transitions, extreme columns, and alerts so live behavior matches historical bars without intrabar repainting.
- **Input Bounds & Internal MA Calculation:** Allows setting `Extreme Low` down to `0%` (pure lookback minimum), caps `Extreme High` at `100%`, and keeps `MA 1` computed internally so toggling off the `MA 1` plot does not disable state transitions.
- **Native Alerts:** Adds 5 `alertcondition()` hooks for automation and watchlists.

## Real Chart Examples (TradingView — BTC/USD 4H)

Real TradingView captures illustrating armed compression, mid-zone filtering, non-directional expansion triggers, and exhaustion cooling in live market structure.

### 1. Armed Compression → Expansion Confirmed (Both Directions)

Two armed compression zones (subtle blue background) trigger green `▲` **Expansion Confirmed** markers at `0%`. The first compression (Dec 26–27) fires inside extreme low (`1.98%` blue column) and precedes a sharp **downward** drop from ~\$50,200 to ~\$47,800; when the curve briefly dips back below `MA 1` while still compressed, it cleanly re-arms and fires a second trigger as the move unfolds. The second compression (Dec 29–30) precedes a sharp **upward** breakout above \$50,800. Notice how mid-zone `MA 1` crossovers on the left (Dec 20–26) produce no markers.

![Compression to Expansion (Both Directions)](./assets/real-compression-expansion.jpg)

### 2. Mid-Zone `MA 1` Crossovers Filtered Out

Across roughly three weeks of choppy price action (days 6–26), `BBWP` crosses `MA 1` repeatedly between ~`18%` and ~`85%` with **zero** false triangle signals. Markers appear only after volatility genuinely compresses below the arm level on day 27.

![Mid-Zone MA 1 Crossovers Filtered Out](./assets/real-midzone-filtering.jpg)

### 3. Extreme High & Exhaustion Cooling

On day 17, an armed compression triggers a green `▲` expansion ahead of a large move. When `BBWP+` reaches `Extreme High` (`>= 98%`, red vertical columns) on days 20–21 and again during the selloff on Dec 3–5, red `▼` **Exhaustion Cooling** markers print at `100%` as peak volatility begins to roll over below `MA 1` while raw BandWidth contracts.

![Extreme High and Exhaustion Cooling](./assets/real-extreme-high-cooling.jpg)

## Technical Diagrams (Simulated Data)

> Note: Both charts below use **simulated data** generated to illustrate the exact mathematical behavior of `bbwp_deterministic.pine` under controlled conditions.

### 1. Warm-Up Bias Elimination & Short-History Support (`ta.percentrank`)

On newly listed symbols or high timeframes such as Monthly (`1M`), the original manual loop treats missing `na` bars inside the lookback window as `<=` the current reading, inflating early percentiles. By default, `BBWP+` ranks only across available valid non-`na` bars (expanding lookback `1..Lookback`), eliminating `na` bias while remaining usable on charts with fewer than `Length + Lookback` bars. Both curves match identically once the full lookback window completes. Enable `Require Full Lookback Window` to output `na` until the full window exists.

![Warm-Up Comparison: Original Loop vs. BBWP+](./assets/warmup-comparison.svg)

### 2. Deterministic 4-State Machine & BandWidth Delta Filter

When a past volatility spike rolls off the lookback window, BBWP can tick upward above `MA 1` while raw Bollinger Band Width stays flat or declines. With the *BandWidth Delta* filter enabled, `BBWP+` suppresses that mirage and waits for real expansion (`bbw > bbw[1]`).

![Deterministic States and BandWidth Delta Filter](./assets/states-and-delta-filter.svg)

## Note on Dispersion Calculation

Standard deviation remains computed via `ta.stdev()` across all selectable basis types to stay aligned with standard Bollinger Bands and avoid inflating dispersion around non-SMA moving averages during strong trends. Raw BandWidth is scaled to classic 2-sigma width (`4.0 * stdev / math.abs(basis)`) with a zero-division guard; percentile ranks are mathematically invariant to constant multipliers.

## How to Interpret

- **Subtle Blue Background (`STATE_COMPRESSED` — Armed Compression):** `BBWP` dropped at or below the *Compression Arm Level* (`10%` default) for at least `Min Bars in Compression` and remains armed while `BBWP <= 50%` and within `Max Bars Armed After Leaving Zone` (`20` bars default). Volatility is coiled and monitored for expansion.
- **Green Upward Triangle (`▲` at `0%` — Expansion Confirmed):** Does **not** fire on every `MA 1` crossover. All **4 conditions** must hold on a confirmed bar close:
  1. Indicator is in **Armed Compression** (blue background).
  2. `BBWP` turns upward and closes above `MA 1` (`bbwp > bbwp[1]` and `bbwp > MA 1`).
  3. Raw BandWidth is genuinely expanding (`bbwDelta > 0` when the *BandWidth Delta* filter is enabled).
  4. **One trigger per cycle:** once triggered, state transitions to `STATE_EXPANDING` and will not fire again while rising; to trigger again, volatility must fall back below `MA 1` and compress back below the arm level (re-arming).
- **Red Downward Triangle (`▼` at `100%` — Exhaustion Cooling):** Fires only after `BBWP` reaches *Extreme High* (`>= 98%` default) and rolls over below `MA 1` (`bbwp < bbwp[1]` and `bbwp < MA 1`) while raw BandWidth is contracting (`bbwDelta < 0` when the *BandWidth Delta* filter is enabled).
- **Extreme Low / High Columns:** Preserved from the original BBWP to highlight extreme compression (blue column) and expansion (red column) levels.

> **Important:** Neither triangle is a buy/sell directional signal. Like John Bollinger's *BandWidth*, `BBWP+` measures **volatility cycles—not price direction**. A green `▲` triangle warns that volatility is waking up (the move can break up or down), and a red `▼` triangle warns that peak volatility is cooling into a pause or consolidation. Always pair it with price structure, band breakouts, volume, or an independent directional indicator.

## Key Inputs

| Input | Group | Default | Range | Purpose |
| --- | --- | --- | --- | --- |
| `Require Full Lookback Window` | `BBWP Properties` | `false` | bool | When `false`, uses an unbiased expanding `ta.percentrank()` lookback so Monthly/Weekly and short-history charts plot immediately. When `true`, waits until the full `Lookback` window exists |
| `Show State Signals` | `Deterministic Signals` | `true` | bool | Toggles the armed compression background and expansion/cooling markers |
| `Confirm Signals on Bar Close` | `Deterministic Signals` | `true` | bool | Restricts state updates, markers, and extreme alert columns to confirmed bar closes |
| `BandWidth Delta Filter (Anti-Drop-Off)` | `Deterministic Signals` | `true` | bool | Requires raw BandWidth expansion/contraction to validate state transitions |
| `Compression Arm Level` | `Deterministic Signals` | `10` | `0–50` | Percentile threshold that arms the compression state |
| `Min Bars in Compression` | `Deterministic Signals` | `1` | `1–50` | Consecutive confirmed bars required at or below the arm level |
| `Max Bars Armed After Leaving Zone` | `Deterministic Signals` | `20` | `1–252` | Disarms a stale compression if no expansion triggers within this window |
| `Highlight Armed Compression Zone` | `Deterministic Signals` | `true` | bool | Toggles the subtle blue background tint while armed |

## Included Alerts

1. **Compression Armed** — `BBWP+` entered the armed compression state.
2. **Expansion Confirmed** — Volatility expansion confirmed from compression.
3. **Exhaustion Cooling** — Volatility cooling confirmed from an extreme high.
4. **Extreme Low** — Confirmed `BBWP` reached or fell below *Extreme Low*.
5. **Extreme High** — Confirmed `BBWP` reached or exceeded *Extreme High*.

## Credits & License

- Original **Bollinger Band Width Percentile (BBWP)** indicator by `The_Caretaker` (Mozilla Public License 2.0).
- Modified with deterministic 4-state machine, *BandWidth Delta* anti-drop-off filter, warm-up fix, and native alerts by `habibjassir`.
- Foundational **Bollinger Bands®**, **BandWidth**, and **BandWidth Delta** concepts by **John A. Bollinger**.
- Released open-source under the [Mozilla Public License 2.0 (MPL-2.0)](https://mozilla.org/MPL/2.0/).
