# Momentum Breakout Signal (MBS)

A non-repainting breakout marker for TradingView, written in Pine Script v6.
It fires only when price closes beyond a prior range, volume expands, and
(optionally) the bar is wide enough to matter. Nothing is drawn from the future.

![MBS on a BTCUSDT 5-minute chart](preview-btc-5m.png)

*Running on BTCUSDT perpetual, 5-minute. Red line = prior range high, green line =
prior range low, triangles = confirmed signals, panel = live volume ratio and
distance to the breakout level.*

---

## What it does

Four independent filters, all of them evaluated on a closed bar:

| Layer | Rule | Why |
|---|---|---|
| Structure | Close beyond the highest high / lowest low of the previous `N` bars | The level excludes the current bar (`[1]` offset), so the bar cannot define the level it is testing |
| Volume | Volume > moving average of volume × multiplier | Breakouts without participation usually fail |
| Bar range *(optional)* | Bar range ≥ ATR × multiplier | Filters out narrow, low-conviction bars |
| Confirmation | `barstate.isconfirmed` (switchable) | Signals are stamped after the close, not intrabar |

### On repainting

This is the part most breakout indicators get wrong. Three things are handled
explicitly:

1. `ta.highest(high, len)[1]` — the lookback window ends on the previous bar.
   A bar can never raise the level it is being compared against.
2. `barstate.isconfirmed` — the marker is only placed once the bar closes.
3. No `request.security()` calls and no higher-timeframe lookahead, so there is
   no data leakage from other timeframes.

The practical result: what you see on the historical chart is what you would
have seen live at that bar's close.

## How to use it

1. Open a TradingView chart, open **Pine Editor** at the bottom.
2. Paste the contents of `momentum-breakout-signal.pine`.
3. **Save**, then **Add to chart**.
4. Set an alert with condition `MBS — Bullish breakout` or `MBS — Bearish
   breakdown` (both are `alertcondition` entries, so they appear in the alert
   dialog without any extra code).

## Inputs

| Input | Default | Meaning |
|---|---|---|
| Breakout lookback (bars) | 20 | Length of the prior range |
| Confirm on bar close | on | Turn off to see intrabar signals (they can vanish — that is the repaint you are turning off) |
| Enable volume filter | on | Toggle the participation requirement |
| Volume MA length / multiple | 20 / 1.5× | Volume must exceed this |
| Enable minimum bar-range filter | off | Optional ATR-based width gate |
| ATR length / multiple | 14 / 0.5× | Range must be at least this |
| Display toggles | on | Levels, markers, bar highlight, status panel |
| Bullish / bearish colour | teal / red | Marker and line colours |

## Notes and limits

- The script is an **indicator**, not a strategy: it does not backtest, size
  positions, or manage risk. It marks conditions; the trade decision is yours.
- Defaults are tuned for liquid intraday markets. On illiquid symbols the
  volume filter will suppress most signals — lower the multiple or turn it off.
- On lower timeframes expect more signals and more false breaks. Widening the
  lookback is the usual first adjustment.
- The status panel shows the current volume ratio and the percentage distance to
  the nearest breakout level, which is what the two `alertcondition`s use.

## Disclaimer

Educational study only. Signals describe a probability, not a certainty:
historical patterns are a reference, not a forecast. Nothing here is financial
advice. Trading involves substantial risk of loss.

---

# 动量突破信号（MBS）· 中文说明

TradingView 上的**不重绘**突破标记指标，Pine Script v6 编写。只有同时满足
「价格收盘突破前 N 根区间 + 成交量放大 +（可选）K 线振幅足够」三个条件才落标记，
且标记在 K 线收盘后才确定，历史图上的信号就是实盘当时能看到的信号。

### 四层逻辑

| 层 | 条件 | 作用 |
|---|---|---|
| 结构 | 收盘价突破**前** N 根的最高价 / 最低价 | 用 `[1]` 把当前 K 线排除在区间之外，K 线无法定义自己要突破的位 |
| 量能 | 成交量 > 均量 × 倍数 | 没有量能参与的突破多数会失败 |
| 振幅（可选） | 当根振幅 ≥ ATR × 倍数 | 过滤掉窄幅、无决心的 K 线 |
| 确认 | `barstate.isconfirmed`（可关） | 收盘后才落笔，不盘中闪烁 |

### 为什么它不重绘

三条都做到才算不重绘：区间用 `[1]` 偏移（当前 K 线不参与计算）、标记用
`barstate.isconfirmed` 限定在收盘时落笔、全程没有 `request.security()` 跨周期取数。
所以你在历史图上看到的箭头，就是那根 K 线收盘时真实会出现的箭头。

### 安装

打开图表 → 底部 **Pine 编辑器** → 粘贴 `momentum-breakout-signal.pine` 全文 →
**保存** → **添加到图表**。要设提醒就用条件里的 `MBS — Bullish breakout` 或
`MBS — Bearish breakdown`，两个 `alertcondition` 已内置，不用自己写。

### 参数

默认 20 根区间、量能 1.5 倍均量、振幅过滤默认关闭。流动性差的品种上量能过滤会
压掉大部分信号，把倍数调低或直接关掉；小周期信号多、假突破也多，一般先加长回看根数。

### 说明

这是**指标不是策略**：不做回测、不管仓位、不设止损，只标记条件，决策在人。
默认参数偏向流动性好的日内品种。仅为技术形态的概率性描述，历史统计不代表未来
走势，不构成投资建议；交易有实质性亏损风险。

---

## Licence / 授权

The source is published for evaluation and reference. Commercial use,
redistribution, or resale requires a licence — please get in touch.

源码公开发布，供评估与参考；商用、再分发或转售需获得授权，请与作者联系。

---

作者：blacksnowsz · Pine Script / TradingView 指标定制与开发
