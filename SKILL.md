# Positioning Indicator — Bullish / Bearish / Sideway

Ali's framework (2026-12-31), refined into a scored evidence system. Use when Ali asks for a positioning read, long/short balance, liquidation-cluster balance, or an explicit `INDIKATOR: BULLISH/BEARISH/SIDEWAY` verdict on a futures-traded asset (default BTC). Analysis and education only: never a buy/sell recommendation, never a complete entry signal with SL/TP, never Ali's position calculator. Decisions stay Ali's.

## Core definitions (Ali's, do not invert)

- **SIDEWAY** — keseimbangan dua sisi: long and short open positions are broadly balanced.
- **BEARISH** — kelebihan sisi atas: long positions are crowded by size. Crowded longs are dump fuel if price turns; their liquidations force selling.
- **BULLISH** — kelebihan sisi bawah: short positions are crowded by size. Crowded shorts are squeeze fuel; their liquidations force buying.

This is a contrarian crowding read, not a momentum read. A rising price with crowded longs is not "bullish" in this framework; it is a squeeze spending its fuel.

## The flow (always in this order)

1. **Pertanyaan** — asset, timeframe, and what would change the verdict. State the timeframe in the answer; never substitute a shorter window.
2. **Pencarian data** — collect the seven evidence blocks below, each with source and snapshot time (WIB).
3. **Penyaringan** — drop stale, duplicated, or single-venue figures presented as market-wide. Label liquidation clusters as model estimates, never recorded positions. Note hedging contamination: basis-trade and market-maker shorts are not directional views.
4. **Pengolahan** — score each block -2 to +2 (positive = bullish in Ali's sense: short crowding / squeeze fuel nearer).
5. **Penalaran** — explain the mechanism behind the score, including which force is spending fuel and which is storing it.
6. **Verifikasi** — cross-exchange and cross-model agreement check (rules below). Name what disagrees.
7. **Kesimpulan** — the indicator line, score, confidence, and invalidation levels both ways.
8. **Evaluasi** — when Ali returns to a past verdict, check it against what price did and say which block misled.

## Seven evidence blocks and scoring

Score only blocks with real data. Fewer than four scored blocks: no indicator, say what is missing.

### 1. Position ratio by size (weight: core)
Long/short **by position size**, not account count. Minimum two venues or one venue plus readable on-chain positions (e.g. Hyperliquid whale dollars). Account ratios are context only.
- Long share ≥62% on the largest venue and ≥55% elsewhere: **-2**
- Long share 57–62% largest venue, others near balance: **-1**
- Both sides 47–53% broadly: **0**
- Mirror for short crowding: **+1 / +2**
- Venues disagree in direction: score by the largest venue, cap confidence at sedang, name the disagreement.

### 2. Average entry and floating PnL cushion
Weighted average entry and unrealized PnL per side (readable positions preferred; aggregator whale samples labelled as samples).
- One side's average entry is >3% away with large floating profit while the other side sits near break-even or underwater: the cushioned side will not be forced out; score **toward the cushioned side's survival** (+1 if shorts cushioned, -1 if longs cushioned).
- Both sides in profit with entries far apart: layered old positions, score **0** and say so; the fight is between newer, smaller positions.
- One side deeply underwater near its liquidation zone: score toward its forced exit (+2 if shorts underwater, -2 if longs).

### 3. Liquidation cluster balance, same range
Compare estimated long liquidations below vs short liquidations above inside identical bands: ±3% (near), ±5%, ±10% (far). Report all bands collected; judge mainly on ±3–5%.
- Shorts above ≥1.5× longs below in near band: **+2**; 1.2–1.5×: **+1**
- Ratio 0.85–1.2×: **0** (seimbang)
- Mirror below: **-1 / -2**
- Models disagree on direction: score **0** for magnitude, keep only the agreed direction in block 4, cap confidence at sedang-rendah.

### 4. Nearest equal-size cluster distance
Find the largest cluster each side with accumulations within ~20% of each other; compare distance from price.
- Equal-size short cluster at most half the distance of the long cluster: **+2**; clearly nearer but not half: **+1**
- Similar distances: **0**; mirror: **-1 / -2**
This is Ali's "akumulasi hampir sama, mana yang lebih dekat" test. It measures which forced flow price reaches first, not where price must go.

### 5. Open interest change and funding
- OI rising into the move + funding near zero: new positions, no forced exit pressure yet: **0**, but note fuel is being stored on the crowded side.
- Funding strongly positive (longs paying heavily, e.g. >0.05%/8h sustained): crowded longs under pressure: **-1**; extreme (>0.1%): **-2**. Mirror negative funding: **+1 / +2**.
- OI falling while price rises: short covering spending fuel; each further rise has less squeeze left: **-1** for continuation. OI falling while price falls: long capitulation spending dump fuel: **+1**.

### 6. Taker flow, spot vs futures
Aggressive buy/sell share and net, same window, spot and futures separately.
- Spot taker buy dominant and futures confirming: real demand under the move: **+1** (offsets crowding; it does not erase it).
- Price rising on futures taker only, spot flat or selling: positioning move until spot confirms: **-1**.
- Mirror for downside. Near 50/50: **0**.

### 7. Realized liquidations and price structure
- Last 24h liquidations heavily one-sided (e.g. >75% shorts): that side's fuel is partly burned; score **against continuation** of the squeeze (-1 after short flush, +1 after long flush), unless OI rebuilt the same side since.
- Judge structure by closes in Ali's timeframe, not wicks: reclaim/loss of the named level on a close scores **+1 / -1**; intraday sweeps score 0 and are named sapuan, not penolakan, until the close decides.
- Catalyst calendar inside the window (session opens, expiry, macro, holiday-thin liquidity) is stated; thin liquidity caps confidence, never flips the score alone.

## Verdict thresholds

Sum the block scores (range -14..+14 with all seven):

- **≥ +5: INDIKATOR: BULLISH**
- **≤ -5: INDIKATOR: BEARISH**
- **-4..+4: INDIKATOR: SIDEWAY**, with the lean named from the sign (sideway condong bearish/bullish) when |score| ≥ 2.

Confidence:
- **Tinggi**: ≥6 blocks scored, venues and models agree in direction, |score| ≥ 7.
- **Sedang**: ≥5 blocks, minor disagreement.
- **Sedang-rendah / rendah**: venue or model direction disagreement, thin-liquidity window, or only 4 blocks. Say which cap applied.

A verdict without its score breakdown is not allowed. A score without named sources and snapshot times is not allowed.

## Output format

Lead with the verdict, then the evidence. Indonesian, plain, Ali's terms.

```
INDIKATOR: SIDEWAY (condong bearish) — skor -3 dari 7 blok, keyakinan sedang-rendah
Harga $X (sumber, jam WIB), timeframe: ...
```

Then one short section per block actually scored: figure, source, snapshot time, score. Then penalaran (mechanism, fuel stored vs spent), verifikasi (what disagrees), and pembatal dua arah: the close level that flips the read up and the close level that confirms it down. End with one line: analisis saja, bukan sinyal.

## Worked reference (2026-12-31 BTC, first use)

Binance top positions 65,8% long (-1, venues disagreed), Hyperliquid short cushion entry $52.635 +$23,7M vs long $50.043 +$10,7M (0, both profit, layered), clusters ±3% seimbang $157M vs $163M (0), equal-size cluster short $270M at +3,5% vs long $258M at -7,0% (+2), OI rising + funding ~0 (0), taker spot+futures buy (+1), 24h liquidations 92% short, fuel burned (-1), close above $50.000 held (+1). Net around -3..0 depending on block-1 weight: SIDEWAY condong bearish, keyakinan sedang-rendah. Invalidation: close above $52.200 flips; close below $50.000 confirms bearish lean.
