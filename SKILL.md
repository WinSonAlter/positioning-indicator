---
name: positioning-indicator
description: Scored crowding read for futures assets (default BTC) giving INDIKATOR BULLISH, BEARISH, or SIDEWAY. Use whenever Ali asks for a positioning read, long/short balance, squeeze or dump fuel, or liquidation cluster balance.
---

# Positioning Indicator v2: Bullish / Bearish / Sideway

Ali's framework. Analysis and education only: never a buy/sell recommendation, never an entry signal with SL/TP, never a position calculator. Decisions stay Ali's. Answer in plain Indonesian using Ali's terms.

## Core definitions (do not invert)

- **SIDEWAY**: long and short open positions are broadly balanced.
- **BEARISH**: longs are crowded by size. They are dump fuel if price turns.
- **BULLISH**: shorts are crowded by size. They are squeeze fuel.

This is a contrarian crowding read, not a momentum read. So the score uses crowding and fuel only. Momentum evidence changes confidence, never the score.

## Flow

1. State asset, timeframe, and what would change the verdict. Never substitute a shorter window.
2. Collect data, each figure with source and snapshot time (WIB).
3. Drop stale or duplicated figures and single-venue figures presented as market-wide. Liquidation clusters are model estimates. Basis-trade and market-maker shorts are not directional views.
4. Score the five blocks. Score only blocks with real data.
5. Explain the mechanism: which fuel is stored, which is spent.
6. Check confirmations and disagreements.
7. Give verdict, score, confidence, and invalidation both ways.
8. Evaluate past verdicts when Ali returns.

## Scored blocks

Positive = short crowding or squeeze fuel nearer. Each block is limited to -2..+2.

### A. Position ratio by size (weight x2)
Long/short by position size, not account count. Use two venues, or one venue plus readable on-chain positions.
- Largest venue long ≥62% and others ≥55%: -2
- Largest venue long >53%, not meeting the above: -1
- Largest venue 47–53%: 0 (name any crowded smaller venue)
- Mirror for shorts: +1 / +2
- Venues disagree in direction: score by the largest, cap confidence at sedang.

### B. Entry cushion and floating PnL (weight x1)
Use the first rule that applies. Label aggregator whale figures as samples.
1. One side deeply underwater and within 5% of its liquidation zone: toward its forced exit (shorts +2, longs -2).
2. One side's average entry >3% from price with large profit, the other within 1% of break-even or underwater: the cushioned side survives (shorts cushioned +1, longs cushioned -1).
3. Otherwise 0. If both profit with entries far apart, note layered old positions.

### C. Liquidation clusters (weight x1)
Sum two parts. Report every band collected (±3%, ±5%, ±10%).
- **Balance (±3%)**, R = shorts above / longs below: R ≥1.2: +1; R ≤0.83: -1; otherwise 0. If models disagree on direction: 0, cap confidence at sedang-rendah.
- **Distance**: take the largest clusters on each side that are within 20% of each other in size. Short cluster at ≤0.75x the long cluster's distance: +1; long cluster at ≤0.75x: -1; otherwise, or no comparable pair: 0.

This shows which forced flow price reaches first, not where price must go.

### D. Funding (weight x1)
Sustained = last three funding intervals, normalised to 8h.
- >0.1%: -2; >0.05% to 0.1%: -1; -0.05% to 0.05%: 0; mirror for negative.

### E. Fuel already spent (weight x1)
- Last 24h liquidations >75% shorts: -1; >75% longs: +1. Ignore if OI has since rebuilt to its pre-flush level.
- OI falling while price rises (short covering): -1. OI falling while price falls (long capitulation): +1.
- If both describe the same flush, count it once.
- OI rising with funding near zero: 0, but note which side is storing fuel.

## Verdict

Weighted sum ÷ maximum of the scored blocks. Maximum: A = 4, B to E = 2 each (all five = 12).

Block A plus at least two others are required. Otherwise give no indicator and say what is missing.

- ≥ +35%: **INDIKATOR: BULLISH**
- ≤ -35%: **INDIKATOR: BEARISH**
- Between: **INDIKATOR: SIDEWAY**; if |result| ≥15%, add condong bullish or bearish.

These thresholds are starting values, not yet tested.

## Confidence

Start:
- **Tinggi**: directional verdict, all five blocks, |result| ≥50%.
- **Sedang**: at least four blocks.
- **Rendah**: three blocks.

Then apply:
- Venue disagreement: cap sedang.
- Model disagreement or thin liquidity (holiday, weekend): cap sedang-rendah.
- **Confirmations**: (1) spot and futures taker flow, same window; (2) close beyond the named level in Ali's timeframe. Wicks are sapuan until the close decides. If both point against the verdict or lean, drop one level (tinggi, sedang, sedang-rendah, rendah). Price rising on futures takers with spot flat or selling is unconfirmed: say so.

State catalysts in the window (session opens, expiry, macro).

## Output

```
INDIKATOR: [verdict] (condong ...) | skor x/y (z%), keyakinan ...
Harga $X (sumber, jam WIB) | timeframe: ...
```

Then, briefly:
- One line per block: figure, source, time, score x weight.
- Penalaran: fuel stored vs spent.
- Verifikasi: confirmations, disagreements, which cap applied.
- Pembatal dua arah: close level that flips the read up, and close level that confirms down.
- "Analisis saja, bukan sinyal."

Never give a verdict without the score breakdown, or a score without sources and times.

## Evaluation

Check each verdict at 24h and 7d.
- BULLISH / BEARISH is right if price moved that way by the check time without first closing beyond the opposite invalidation level.
- SIDEWAY is right if no close went beyond either level.

Log date, verdict, block scores, and outcome. After about 30 verdicts, review thresholds and which blocks misled. Do not tune after a single miss.

## Worked example (BTC, 2026-12-31; illustrates the arithmetic)

- A: Binance top positions 65.8% long, venues disagreed: -1 x2 = -2
- B: both sides in profit, layered (short entry $52,635, long $50,043): 0
- C: ±3% $157M vs $163M: 0; short $270M at +3.5% vs long $258M at -7.0%: +1; total +1
- D: funding near 0: 0
- E: liquidations 92% short: -1

Sum -2 of 12 = -17%: **SIDEWAY condong bearish**. Taker buy and the close above $50,000 both oppose the lean, and venues disagreed: keyakinan sedang-rendah. Invalidation: close above $52,200 flips; close below $50,000 confirms.
