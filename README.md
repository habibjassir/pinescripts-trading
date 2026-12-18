# pinescripts-trading

Open-source collection of TradingView Pine Script indicators created or enhanced with deterministic logic, clear documentation, and visual comparisons.

## Available Indicators

| Indicator | Pine Version | Purpose | Script | License |
| --- | --- | --- | --- | --- |
| [BBWP+ (Deterministic)](./indicators/bbwp-deterministic/README.md) | Pine Script v5 | Volatility cycle percentile with 4-state machine, BandWidth Delta anti-drop-off filter, bar-close confirmation, and native alerts | [`bbwp_deterministic.pine`](./indicators/bbwp-deterministic/bbwp_deterministic.pine) | MPL-2.0 |

## How to Use in TradingView

1. Open the target `.pine` file in this repository and copy its full source code.
2. In TradingView, open the **Pine Editor** panel.
3. Paste the source code, click **Save**, and select **Add to chart**.
4. Configure alerts or visual settings directly from the indicator settings dialog.

## License

Unless stated otherwise inside a specific script header, indicators in this repository are published open-source under the [Mozilla Public License 2.0 (MPL-2.0)](https://mozilla.org/MPL/2.0/). Derivative scripts preserve full attribution to their original authors.
