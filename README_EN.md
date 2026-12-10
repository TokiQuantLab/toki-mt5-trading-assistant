<p align="center">
  <img src="./assets/logo.png" alt="TokiQuantLab" width="68">
</p>

<h1 align="center">TokiQuantLab EA</h1>

<p align="center"><a href="./README.md" lang="zh-CN">简体中文</a> · <strong>English</strong></p>

<p align="center"><strong>An MT5 workspace for charting, order entry, and position management</strong></p>

<p align="center">
  <a href="#installation-and-quick-start">Quick Start</a> ·
  <a href="#chart-workspace">Chart Workspace</a> ·
  <a href="#trading">Trading</a> ·
  <a href="#strategies">Strategies</a> ·
  <a href="#positions">Positions</a> ·
  <a href="#risk-controls">Risk Controls</a> ·
  <a href="#settings">Settings</a> ·
  <a href="#contact">Contact</a>
</p>

TokiQuantLab EA is a **MetaTrader 5 (MT5) trading assistant and Expert Advisor** by TokiQuantLab. It adds TradingView-style charts, batch limit orders, and position risk controls to the MT5 chart. Draw a price zone to preview pending orders and their estimated loss before you submit. After orders fill, track batches, adjust stops, take partial profits, or hedge net exposure. The downloadable demo runs on MT5 hedging-mode demo accounts.

<p align="center">
  <a href="./assets/guide/01-gold-chart-overview.png"><img src="./assets/guide/01-gold-chart-overview.png" alt="Gold demo-account chart showing session shading, the trading panel, an order-entry zone, and position and order levels" width="100%"></a>
  <br><sub>Gold M5 on a demo account. The rectangle marks an order-entry zone. The price labels show pending orders, positions, stop-losses, and targets. The screenshots show the Chinese interface. Select any image to view it at full size.</sub>
</p>

## Installation and Quick Start

**The demo edition supports trading on MT5 demo accounts in hedging mode.** Hedging mode lets you hold long and short positions on the same symbol, which is required to try the hedging and reverse-exposure tools.

1. Download `TokiQuantLab-Demo.ex5`. Release notes and older versions are available on the releases page. [Download the latest demo](https://github.com/TokiQuantLab/toki-mt5-trading-assistant/releases/latest/download/TokiQuantLab-Demo.ex5) · [Release history](https://github.com/TokiQuantLab/toki-mt5-trading-assistant/releases)
2. In MT5, choose **File → Open Data Folder** and put the file in `MQL5/Experts`.
3. Refresh **Navigator → Expert Advisors**, then drag **TokiQuantLab-Demo** onto a chart. To submit demo trades, enable **Algo Trading** in MT5 and allow algorithmic trading in the EA properties. Press **F7** to open the EA settings.

For your first batch, review the batch loss limit in **Risk** (`风控`), then go to **Trade → Zone Orders** (`交易 → 区域吸筹`). Choose a direction and sizing mode, then select **Draw a Zone** (`在 K 线上画区`). Drag across the price range, review the pending prices, shared stop, and estimated loss, then select **Review and Submit** (`核对并提交`). In **Positions → Batch Tracking** (`持仓 → 批次追踪`), you can see what filled and what is still pending.

## Chart Workspace

The panel header shows both **account-wide** and **current-symbol** figures. Daily P&L reflects the account's change in equity, adjusted for deposits and withdrawals. Current-symbol floating P&L includes open positions on that symbol, including hedge and reverse-exposure positions. The net volume, pending order count, and open position count appear side by side. Long and short stop-loss exposure are estimated separately so you can compare each side's risk with your net exposure.

### Drawing Tools

<p align="center">
  <a href="./assets/guide/02-chart-drawing-tools.png"><img src="./assets/guide/02-chart-drawing-tools.png" alt="Drawing sidebar with the Fibonacci retracement, time zones, fan, arcs, channel, and expansion tools" width="100%"></a>
  <br><sub>Drawing sidebar and the More menu, with the Fibonacci tools open.</sub>
</p>

- Choose a horizontal line, vertical line, trendline, rectangle, or text tool in the sidebar, then place the anchors on the chart. Mark a price with a horizontal line, connect two points with a trendline, or outline a range with a rectangle.
- **More** lists lines, channels, Gann, Fibonacci, Elliott Wave, shapes, arrows, and symbols. For example, place a Fibonacci retracement across the two ends of a price swing to see its retracement levels.
- **Undo** reverses the latest drawing action. **Reset View** brings the latest candles back into view. You can also select an existing rectangle in the Zone Orders drawing mode.

### Indicators and Layers

<p align="center">
  <a href="./assets/guide/03-chart-indicator-menu.png"><img src="./assets/guide/03-chart-indicator-menu.png" alt="Indicator menu with common, trend, oscillator, volume, Bill Williams, and custom categories" width="100%"></a>
  <br><sub>The indicator menu. Moving averages, Bollinger Bands, RSI, MACD, and ATR are also available from the top bar.</sub>
</p>

- **Indicators** are organized by category. Use them to check trend, momentum, or volatility. **Custom** lists compatible MT5 indicators you have installed. Chart indicators and automated strategies have separate controls.
- **Gold Sessions** shade stages of the Asian, London, and U.S. sessions. The upper-right countdown shows the next key time, with daylight-saving changes handled by the session schedule. The **RSI, Bollinger Bands, and Countdown** layer shows indicator readings and the time left in the current candle.
- **Trend and pullback layers** show the weighted moving-average channel, indicators from the multi-indicator trend strategy, pullback triangles, and reference hedge-exit lines. A triangle marks a detected signal. Check the Positions panel and the hedge-exit line's status to confirm whether a hedge was placed.
- **Order display** gives you separate controls for order levels, trade history, and runner levels. The order layer shows regular positions, pending orders, stop-losses, take-profits, and Zone Orders rectangles. The runner layer shows the entry price and stop of the portion left open after a partial take-profit. Hiding a layer only affects the chart.

## Trading

<p align="center">
  <a href="./assets/guide/04-trade-panel.png"><img src="./assets/guide/04-trade-panel.png" alt="Trading panel with quick entry, short-term and long-term presets, partial take-profit, pending-order tracking, and Zone Orders" width="420"></a>
  <br><sub>The upper panel uses the current quote for quick entry. The lower panel places orders within a drawn range.</sub>
</p>

- **Batch Market Entry** submits market orders using your chosen side, volume per order, and orders per batch. **Quick Ladder** opens one market position and places the remaining orders at preset intervals on the pullback side. Buy limits sit below the quote, and sell limits sit above it. A 10-order ladder starts with one market order and nine limits.
- **Zone Orders** distributes limits within the price band you draw. Quick Ladder uses the current quote and preset spacing instead. A zone batch also starts with an auxiliary market order. Preview the pending levels, shared stop, and estimated loss before submitting. The panel prompts you to adjust the range or order count if the zone is too narrow or violates the broker's minimum distances.
- **Manual Sizing** uses the volume per order you enter, subject to pre-trade checks. **Risk-Based Sizing** calculates volume from the batch's estimated loss budget, taking into account per-order and directional limits and the broker's volume increment. The chosen short-term or long-term preset determines the batch's stop, target, and protection settings.
- **Ladder Tracking** and **Zone Tracking** manage their own pending orders. When price advances far enough in the intended direction, the EA rearranges the unfilled limits using the batch's spacing and replenishes eligible levels. Replenishment depends on the tracking trigger, available risk budget, per-order checks, and the number of active orders.
- **Partial Take-Profit** can be enabled separately for Quick Ladder and Zone Orders. When an eligible leg reaches its original target, the EA closes about half its volume. Once the protective stop is in place, the remainder becomes an independent runner with no take-profit order. If the position is too small to split into two valid trade sizes, the whole leg closes at its target. Runner trailing has its own switch under Risk Controls.

## Strategies

<p align="center">
  <a href="./assets/guide/05-strategy-panel.png"><img src="./assets/guide/05-strategy-panel.png" alt="Strategies panel with three trend-entry modes, grid direction, and MACD start conditions" width="420"></a>
  <br><sub>Trend Entry and Limit Grid have separate on/off controls. Scroll down in the panel for grid position protection.</sub>
</p>

### Trend Entry

Choose one of the three strategies. When its signal, trade permissions, and entry limits align, the EA submits a trend ladder. If that strategy already has an active batch, the EA manages the existing one first. Pausing Trend Entry stops new signal-driven entries and keeps established positions open.

- **Multi-Indicator Trend** uses the chart's current timeframe. For a long signal, price must be above the fast EMA, and the fast EMA must be above the slow EMA. The RSI of the last closed candle must be in the bullish range, and the current Bollinger Bands must be wider than on the previous candle. Short signals use the corresponding bearish conditions.
- **Weighted Moving-Average Channel** waits for a candle close. A long signal can occur when price closes above a bullish channel after being below it, or when price retests the upper boundary from above and closes back above it. The short logic mirrors this with a bearish channel and its lower boundary.
- **Previous Session Breakout** uses the prior trading session's high and low as boundaries. The first close above or below the range during the current session signals a possible long or short entry. An intrabar break that closes back within the range does not meet the entry condition.

### Two-Way Limit Grid

Choose **Both**, **Long Only**, or **Short Only**. Each side checks its own entry conditions. The daily trend acts as a filter. The selected MACD rule then checks either the gap between the MACD and signal lines or whether the MACD line crosses a threshold. A running grid places limit orders at its price levels and manages replacement and follow-up orders on the corresponding side.

With **Cancel and Pause on an Opposite Signal** enabled, an exit signal cancels the remaining pending orders on that side and pauses new grid placements. The grid resumes when its recovery conditions are met. Existing positions remain under their protection rules. The grid has its own controls for reward-to-risk trailing, percentage-based break-even protection, and floating-profit reduction.

## Positions

### Batch Tracking and Hedge Management

<p align="center">
  <a href="./assets/guide/06-positions-hedge-management.png"><img src="./assets/guide/06-positions-hedge-management.png" alt="Positions panel with quick hedge, reverse exposure, dynamic hedging, session and time schedules, and position scope" width="420"></a>
  <br><sub>Hedge management. Session-based and time-based controls each have their own switch.</sub>
</p>

- **Batch Tracking** shows each active batch's source, preset, direction, position count, and pending count. **Stop Tracking and Cancel Pending Orders** ends tracking for the selected batch and cancels its remaining orders while keeping filled positions open.
- **Quick Hedge** places an opposite order to offset net volume. If you are net long 1 lot, the EA aims to open a 1-lot short hedge. Existing pending orders remain, and Quick Ladder and Zone Orders can continue tracking when their conditions are met. If another 0.2 lots of longs fill, the EA checks the new exposure and attempts to adjust the hedge accordingly. Once hedged, you can close the hedge directly or draw and drag a **hedge-exit line** on the chart. When a price-based exit triggers, the protection leg closes and the original positions remain.
- **Dynamic Hedge** uses price structure on the current timeframe to identify pullbacks against net exposure. It looks for a move down against net longs and a bounce against net shorts. When the conditions are met, the EA opens a hedge and sets an exit line that can adjust with the pullback structure. For regular exposure it also checks for matching Quick Ladder or Zone Orders limits. The line can move down as a long position's pullback develops. The short logic is mirrored. Historical markers show where pullbacks were detected.
- **Reverse Exposure** aims to change the direction of your net exposure. For example, it can target a net short of about 1 lot when you start 1 lot net long. If a hedge is already active, it adds opposite exposure on top of that hedge. Select the button again to return to the prior state. While running reverse exposure, you can hedge it manually and draw an exit line, or let Dynamic Hedge manage protection.
- **Session-Based Hedge** permits new EA entries during the selected gold-session stages. At the end of a permitted stage, it hedges the net exposure of the EA-managed positions on that symbol. **Scheduled Hedge** applies the same approach at the configured Beijing time. Both keep existing positions and pending orders and use a hedge leg with no fixed take-profit or stop-loss.
- **Unhedge at Market Open** waits for the applicable trading session to reopen and switches itself off once the hedge exit is confirmed. **Scheduled Unhedge** accepts a Beijing-time `HH:MM` value and defaults to `07:00`. Enable the corresponding switch after setting the time. Spreads, commissions, swaps, and hedge execution can still change equity when net volume is close to zero.

### Batch Closing, Cancellation, and Reduction

<p align="center">
  <a href="./assets/guide/07-positions-batch-actions.png"><img src="./assets/guide/07-positions-batch-actions.png" alt="Position actions for selected scope, long and short positions, winners and losers, volume reduction, and adopting manual positions" width="420"></a>
  <br><sub>The upper controls use the selected scope. The lower reduction and management controls apply to the current symbol.</sub>
</p>

- **Scope** can cover EA orders on this symbol, all orders on this symbol, or the entire account. The long-only, short-only, winners-only, and losers-only actions narrow that scope. You can further filter **Close Winners** by regular or auxiliary positions.
- **Close Positions in Scope** applies to filled positions, and **Cancel Pending Orders** applies to orders that have yet to fill. The combined long-side and short-side actions do both for the selected direction and stop the corresponding tracking and automatic entries.
- **Reduce Positions by Half (Volume)** applies to the current symbol, including losing positions. **Reduce Winners by Half (Volume)** applies only to positions with a floating profit. The EA follows the broker's volume rules. When minimum-size positions cannot be split, it selects whole tickets and keeps a minimum number of positions open.
- **Offsetting Close** uses winning positions to offset losing ones on the current symbol. If floating profits cover the targeted losses, the EA closes the losing positions and only as much winning volume as needed. If the available profit is smaller, it uses that amount to close part of the losing exposure. A confirmation window shows the estimated amounts before execution.
- **Adopt Manual Positions** adds existing manual positions on the current symbol to the EA's management scope for actions such as break-even protection and take-profit updates.

### Break-Even, Average-Price Targets, and Clearing

<p align="center">
  <a href="./assets/guide/08-positions-protection.png"><img src="./assets/guide/08-positions-protection.png" alt="Move Stop to Break-Even, long and short average-price take-profit, clearing symbol EA orders, and clearing the entire account" width="420"></a>
  <br><sub>Protection and clearing actions. Review the scope before submitting.</sub>
</p>

- **Move Stop to Break-Even** attempts to move eligible profitable positions' stops near their entry price. It adds the configured buffer when price leaves enough room and skips stops that already offer better protection.
- **Long and Short Average-Price Take-Profit** calculates a volume-weighted average entry for the eligible side and applies the short-term or long-term target offset. The common target is above the average for longs and below it for shorts. For instance, 1 lot bought at 100 and 2 lots at 103 give a weighted entry of 102, which is the base for the offset.
- **Clear EA Orders on This Symbol** closes the relevant EA positions and cancels outstanding orders on the symbol, keeping manual positions and runners created by Partial Take-Profit. **Clear Entire Account** closes positions and cancels pending orders across all symbols, including manual trades and runners.

## Risk Controls

### Account Protection and Entry Limits

<p align="center">
  <a href="./assets/guide/09-risk-order-limits.png"><img src="./assets/guide/09-risk-order-limits.png" alt="Account protection, active-order cap, per-order, per-batch and directional limits, RSI filtering, and duplicate re-entry profit-taking" width="420"></a>
  <br><sub>Account settings control when trading stops for the day. Entry limits control how much risk a new order can use.</sub>
</p>

- **Daily Maximum Loss** and **Daily Profit Target** measure the change against the day's equity baseline, including floating P&L and adjusting for cash flows. Hitting either threshold starts account-wide position closing and order cancellation and pauses new entries for the day.
- **Active Order Limit** counts open positions and pending orders on the current symbol. **Per-Order, Per-Batch, and Directional Loss Limits** estimate loss at the stop as a percentage of equity. The EA checks each new order, the proposed batch, and the total risk in that direction. For example, 10,000 in equity and a 4% directional cap allow about 400 in estimated stop-loss exposure on that side. If an order in that direction has no stop, the panel may show that it cannot estimate the exposure.
- **RSI Trend Filter** checks RSI on the configured timeframe before applicable entries. It uses H4 by default. It blocks new longs below 40 and new shorts above 60. The chart's RSI display can follow the chart timeframe.
- **Automatic Profit-Taking on Duplicate Re-Entries** manages only eligible new fills at a repeated order level. For example, if the first position at that pending price remains open and tracking places another limit at the same price, the new fill qualifies for this check. Normally the EA attempts to close the duplicate after price moves one original batch interval in its favor. For eligible duplicates filled during a dynamic hedge, it prioritizes the hedge-exit price when that price meets the profitability checks. Otherwise, it falls back to the ladder interval.

### Short-Term and Long-Term Entry Presets

<p align="center">
  <a href="./assets/guide/10-risk-short-long-presets.png"><img src="./assets/guide/10-risk-short-long-presets.png" alt="Short-term and long-term presets for fixed stops, initial targets, auxiliary targets, ladder spacing, and the trailing trigger" width="420"></a>
  <br><sub>Price-based entry settings use percentages. The two presets can be configured separately.</sub>
</p>

- **Fixed Stop-Loss** sets the initial protection distance. Quick Ladder and Zone Orders calculate a shared stop beyond the deepest entry level when the batch is created. Zone Orders uses the selected range and valid limit prices as inputs.
- **Initial Take-Profit** can be set as a percentage of each leg's entry price. Set it to zero to calculate the target from the leg's entry-to-stop distance multiplied by the default reward-to-risk ratio, which is 2:1. Auxiliary positions can have a separate target percentage or run with their target turned off.
- **Ladder Spacing** controls the distance between adjacent Quick Ladder orders. Zone Orders derives its initial spacing from the usable range and the planned order count. The **Trailing Trigger** applies after a fill and measures how far price must move from that position's entry before protection starts to advance.

### Trailing Stops, Runners, and Floating-Profit Reduction

<p align="center">
  <a href="./assets/guide/11-risk-trailing-stops.png"><img src="./assets/guide/11-risk-trailing-stops.png" alt="Trailing step for regular positions, independent protection for auxiliary positions, runner trailing, and batch floating-profit reduction" width="420"></a>
  <br><sub>Regular positions and runners left after a partial take-profit have separate trailing settings.</sub>
</p>

- **Automatic Trailing Stop** measures price movement from each position's entry. At the trigger, the EA moves the stop toward break-even plus a buffer. Each full trailing step after that advances the stop in the favorable direction. For example, with a 0.35% trigger and step, a long at 100 reaches the first trigger around 100.35 and the next step around 100.70.
- **Independent Auxiliary Protection** lets the first auxiliary market position skip regular automatic trailing. **Runner Trailing Stop** applies to the remainder left open after Partial Take-Profit. It is off by default and has separate short-term and long-term steps of 0.70% and 1.20%. When enabled, the first adjustment requires a full favorable step beyond the partial take-profit target.
- **Batch Floating-Profit Reduction** is off by default. When enabled, it compares the sum of eligible winning positions' live floating profits on the symbol with the **account balance**. At the default 30% threshold, a balance of 10,000 needs 3,000 in eligible floating profit to trigger one reduction of winning volume. Hedge legs and runners are excluded. The ratio must fall below the threshold before another crossing can trigger a reduction.

## Settings

Use the panel for everyday decisions. Press **F7** to change defaults for the next load, including volume, batch size, both tracking modes, account protection, entry limits, short-term and long-term protection, scheduled hedging, and chart layers. Enable or select Trend Entry and Limit Grid from the Strategies panel. The demo edition uses built-in strategy parameters.

A checkmark means a feature is currently enabled. Refer to your own panel for active switches and values while following the screenshots. The EA must remain running in MT5 to track pending orders, execute partial take-profits, manage automatic hedges, and carry out scheduled actions.

## Contact

I'm **Toki**, the creator of TokiQuantLab. Scan the WeChat QR code to share feedback on the EA or discuss product, brand, or content collaborations.

**Email** · [toki.lai@outlook.com](mailto:toki.lai@outlook.com)

<p><a href="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/wechat-qr.png"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/wechat-qr.png" alt="TokiQuantLab WeChat contact QR code, select to view full size" width="220"></a></p>

Find more ways to get in touch on the [TokiQuantLab GitHub profile](https://github.com/TokiQuantLab).

## Related Projects

- [Toki Finance Daily](https://github.com/TokiQuantLab/toki-finance-daily) — Review key news, economic events, and market data before a session. The default coverage includes gold, WTI crude oil, Bitcoin, and the Nasdaq 100, with a daily infographic and an interactive research site.
