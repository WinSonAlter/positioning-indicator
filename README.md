# Positioning Indicator — Bullish / Bearish / Sideway

Skill analisis positioning futures (default BTC) dengan kerangka kontrarian:

- **SIDEWAY** — keseimbangan dua sisi: posisi long dan short seimbang.
- **BEARISH** — kelebihan sisi atas: long ramai by size, bahan bakar dump.
- **BULLISH** — kelebihan sisi bawah: short ramai by size, bahan bakar squeeze.

Verdict tidak berdasarkan perasaan: tujuh blok bukti (rasio posisi by size, entry rata-rata dan floating PnL, keseimbangan kluster likuidasi dalam rentang sama, kluster setara terdekat, perubahan OI dan funding, arus taker spot vs futures, likuidasi terealisasi dan struktur close) masing-masing diberi skor −2 sampai +2, dengan ambang verdict, aturan keyakinan, dan level pembatal dua arah.

Alur lengkapnya: pertanyaan → pencarian data → penyaringan → pengolahan → penalaran → verifikasi → kesimpulan → evaluasi.

Lihat [`SKILL.md`](SKILL.md) untuk aturan lengkap dan format output `INDIKATOR: BULLISH/BEARISH/SIDEWAY`.

Analisis dan edukasi saja, bukan sinyal trading dan bukan rekomendasi beli/jual.
