# Positioning Indicator — Bullish / Bearish / Sideway

Skill analisis positioning futures (default BTC) dengan kerangka kontrarian keramaian posisi (crowding), versi 3.1:

- **SIDEWAY** — keseimbangan dua sisi: posisi long dan short seimbang.
- **BEARISH** — kelebihan sisi atas: long ramai by size, bahan bakar dump.
- **BULLISH** — kelebihan sisi bawah: short ramai by size, bahan bakar squeeze.

Verdict tidak berdasarkan perasaan: lima blok bukti (rasio posisi by size, entry dan floating PnL, kluster likuidasi, funding, bahan bakar yang sudah terpakai) masing-masing diberi skor −2 sampai +2 dengan bobot, ambang verdict, aturan keyakinan berurutan, dan level pembatal dua arah dengan timeframe candle.

Sejak v3.1 indikator dibaca dalam tiga horizon — **Intraday** (pembatal close 1/4 jam), **Harian** (pembatal close harian), **Mingguan** (pembatal close mingguan) — masing-masing verdict, skor, dan baris log sendiri, dengan data lengkap di belakangnya: angka, sumber, dan jam snapshot untuk tiap blok.

Aturan lengkap ada di [SKILL.md](SKILL.md). Analisis dan edukasi saja, bukan sinyal trading.
