---
name: positioning-indicator
description: Scored crowding read for futures assets (default BTC) giving INDIKATOR BULLISH, BEARISH, or SIDEWAY. Use whenever Ali asks for a positioning read, long/short balance, squeeze or dump fuel, or liquidation cluster balance.
---

# Positioning Indicator v2.6: Bullish / Bearish / Sideway

Ali's framework. Analysis and education only: never a buy/sell recommendation, never an entry signal with SL/TP, never a position calculator. Decisions stay Ali's. Answer in plain Indonesian using Ali's terms.

## Core definitions (do not invert)

- **SIDEWAY** (keseimbangan dua sisi): long and short open positions are broadly balanced.
- **BEARISH** (kelebihan sisi atas): longs are crowded by size. They are dump fuel if price turns.
- **BULLISH** (kelebihan sisi bawah): shorts are crowded by size. They are squeeze fuel.

The verdict is forward-looking: it states which side is more exposed to forced exits over the stated timeframe from now, until an invalidation close. It is not a tested probability. It does not describe current price action — price can be trending today while the verdict is SIDEWAY, meaning neither side is crowded enough to force a directional move next. This is a contrarian crowding read, not a momentum read. So the score uses crowding and fuel only. Momentum evidence changes confidence, never the score.

## Flow

1. State asset, timeframe, and what would change the verdict. Never substitute a shorter window.
2. Collect data, each figure with source and snapshot time (WIB).
3. Clean and filter data:
   - Drop stale or duplicated figures and single-venue figures presented as market-wide.
   - Label liquidation clusters as model estimates.
   - Basis-trade and market-maker shorts are not directional views. Before treating short skew as squeeze fuel, cross-check CME/quarterly futures basis, spot ETF flows, or perp funding vs spot borrow rate when available; note any likely delta-neutral hedging. If hedging likely explains the short skew, cap a BULLISH verdict at `sedang-rendah`. Mirror: if long skew is likely spot-hedging or inventory, cap a BEARISH verdict the same way.
4. Score the five blocks. Score only blocks with real data.
5. Explain the mechanism: which fuel is stored, which is spent.
6. Check confirmations, disagreements, and volatility context (daily ATR or recent daily range).
7. Give verdict, score, confidence, and invalidation both ways.
8. Log and evaluate past verdicts when Ali returns.

## Scored blocks

Positive = short crowding or squeeze fuel nearer. Each block is limited to -2..+2.

### A. Position ratio by size (weight x2)
Long/short by position size, not account count. Use two venues, or one venue plus readable on-chain positions.

- Largest venue long >=62% and others >=55%: -2
- Largest venue long >53%, not meeting the above: -1
- Largest venue 47-53%: 0 (name any crowded smaller venue)
- Mirror for shorts: +1 / +2
- Venues disagree in direction: score by the largest, cap confidence at `sedang`.

### B. Entry cushion and floating PnL (weight x1)
Use the first rule that applies. Label aggregator whale figures as samples. If sample coverage is too thin or unrepresentative to trust, skip Block B rather than guessing.

1. One side deeply underwater (price has moved against the average entry by >=10% or >1.5x daily ATR, unleveraged) and within 5% of its liquidation zone: toward its forced exit (shorts +2, longs -2).
2. One side's average entry >3% from price in its favour, the other within 1% of break-even or underwater: the cushioned side survives (shorts cushioned +1, longs cushioned -1).
3. Otherwise 0. If both profit with entries far apart, note layered old positions.

### C. Liquidation clusters (weight x1)
Sum two parts. Report every band collected (±3%, ±5%, ±10%). Always note how far the largest cluster sits relative to 1x daily ATR (e.g., inside 1x ATR vs beyond) so calm and high-volatility days are not read the same way.

- **Balance (±3%)**, R = shorts above / longs below: R >=1.2: +1; R <=0.83: -1; otherwise 0. If models disagree on direction: 0, cap confidence at `sedang-rendah`.
- **Distance**: take the largest clusters on each side that are within 20% of each other in size. Short cluster at <=0.75x the long cluster's distance: +1; long cluster at <=0.75x: -1; otherwise, or no comparable pair: 0.

This shows which forced flow price reaches first, not where price must go.

### D. Funding (weight x1)
Sustained = last three funding intervals, normalised to 8h.

- >0.1%: -2; >0.05% to 0.1%: -1; -0.05% to 0.05%: 0; mirror for negative.

### E. Fuel already spent (weight x1)
Report OI change for 24h and 7d (% and USD when available). Score on 24h; 7d is context. A 24h change under 3% counts as flat (starting value).

- Last 24h liquidations >75% shorts: -1; >75% longs: +1. Ignore if OI has since rebuilt to >=90% of its pre-flush level.
- OI falling while price rises (short covering): -1. OI falling while price falls (long capitulation): +1.
- If both describe the same flush, count it once.
- OI rising with funding near zero: 0, but note which side is storing fuel.

## Verdict

Weighted sum ÷ maximum of the scored blocks. Maximum: A = 4, B to E = 2 each (all five = 12).

Block A plus at least two others are required. Otherwise give no indicator and say what is missing.

- >= +35%: **INDIKATOR: BULLISH**
- <= -35%: **INDIKATOR: BEARISH**
- A directional verdict also needs at least one block besides A scoring in the same direction. Otherwise it is SIDEWAY with a lean.
- Otherwise: **INDIKATOR: SIDEWAY**; if |result| >=15%, add `condong bullish` or `condong bearish`.

These thresholds are starting values, not yet tested. Do not tune until ~30 logged verdicts exist.

## Confidence

Apply strictly in this order:

1. **Start level**:
   - `tinggi`: directional verdict, all five blocks, |result| >=50%.
   - `sedang`: at least four blocks.
   - `rendah`: three blocks.
2. **Hard caps** (take the lowest applicable cap):
   - Venue disagreement: cap at `sedang`.
   - Model disagreement or thin liquidity (holiday, weekend): cap at `sedang-rendah`.
   - Hedging likely explains the crowded side (Flow step 3): cap a directional verdict at `sedang-rendah`.
   - Unreleased binary catalyst inside the timeframe: cap at `sedang`.
3. **Confirmations** (after caps; floor at `rendah`):
   - Check (1) spot and futures taker flow on the same window, and (2) close beyond the named level in Ali's timeframe. Wicks are `sapuan` until the close decides.
   - If both point against the verdict or lean, drop one level (`tinggi` -> `sedang` -> `sedang-rendah` -> `rendah`).
   - Price rising on futures takers with spot flat or selling is unconfirmed: say so.

State catalysts in the window (session opens, expiry, macro) and mark each `belum`, `sebagian`, or `sudah` priced-in, with the evidence (price run into the event, funding/OI change, implied volatility, prediction markets). Without evidence, write `tidak diketahui`. This status is logged only: it never changes block scores or verdict thresholds.

## Output

```
INDIKATOR: [verdict] (condong ...) | skor x/y (z%), keyakinan ...
Harga $X (sumber, jam WIB) | timeframe: ... | rezim/vol: ...
```

Then, briefly:
- One line per block: figure, source, time, score x weight.
- Penalaran: fuel stored vs spent (termasuk cek basis-trade/hedging bila relevan).
- Verifikasi: confirmations, disagreements, caps and drops in the order applied.
- Pembatal dua arah: close level that flips the read up, and close level that confirms down.
- "Analisis saja, bukan sinyal."

Never give a verdict without the score breakdown, or a score without sources and times.

## Evaluation

Check each verdict at 24h and 7d.
- BULLISH / BEARISH is right if price moved that way by the check time without first closing beyond the opposite invalidation level.
- SIDEWAY is right if no close went beyond either level.

Rezim: daily ADX(14) >=25 = `trending`, below = `ranging` (starting value).

End every verdict with this table row, so Ali can paste it into his own log. Do not assume earlier verdicts are remembered. Mark skipped blocks `-`; leave results blank until checked.

| Tanggal (WIB) | Aset | TF | Harga Awal | Rezim | A | B | C | D | E | % | Verdict | Keyakinan | Invalidation (Atas / Bawah) | Katalis (status, bukti) | Hasil 24h | Hasil 7d |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

Column A is the weighted score. After about 30 verdicts from the same skill version, review thresholds and which blocks misled, split by regime and catalyst status. Do not tune after a single miss.

## Worked example (BTC, 2026-12-31; illustrates the arithmetic)

- A: Binance top positions 65.8% long, venues disagreed: -1 x2 = -2
- B: both sides in profit, layered (short entry $52,635, long $50,043): 0
- C: ±3% $157M vs $163M: 0; short $270M at +3.5% vs long $258M at -7.0%: +1; total +1
- D: funding near 0: 0
- E: liquidations 92% short (OI not rebuilt to >=90%): -1

Sum -2 of 12 = -17%: **SIDEWAY condong bearish**. Start: `sedang` (five blocks, SIDEWAY). Cap: `sedang` (venue disagreement). Taker buy and the close above $50,000 both oppose the lean: drop to `sedang-rendah`. Invalidation: close above $52,200 flips; close below $50,000 confirms.
