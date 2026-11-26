# Analisis Strategi dari 102 Screenshot Sinyal (Telegram.zip)

Sumber: 102 file JPG di `Telegram.zip` (2 duplikat byte-identik → 100 gambar unik).
Rentang tanggal chart: Apr–Nov 2026. Semua chart TradingView, dark theme, akun "japfx".
Sebagian besar sinyal muncul berpasangan: **foto sinyal** (rencana + panah proyeksi) dan **foto hasil** (box posisi + label profit).
Total ±55 setup unik; 41 di antaranya memiliki level Entry/SL/TP yang terbaca jelas dan dipakai untuk statistik.

---

## 1. Ringkasan Satu Paragraf

Ini strategi **Supply/Demand + Struktur (Elliott/ABC) + Harmonic** di **timeframe rendah (M2–M15)**.
Analis menandai **zona base** (dua kotak bertumpuk), mengklasifikasinya sebagai *fresh/kuat* (tempat entry) atau *not strong* (equal high/low = likuiditas = target),
menunggu **koreksi selesai** (gelombang C / (v) / titik D harmonik / pullback setelah break struktur) tepat di zona itu,
lalu memasang **2 limit order berjenjang**, **SL di luar swing/zona**, dan **TP ke struktur/zona seberang** (median ≈ 2.2R).
Di TP, ia sering langsung merencanakan **arah sebaliknya** (TP = zona entry berikutnya).

---

## 2. Instrumen & Timeframe

| Kelompok | Instrumen yang muncul |
|---|---|
| Metal | **XAUUSD (paling sering)**, XAGUSD |
| FX | USDJPY, GBPJPY, GBPUSD, NZDJPY, AUDNZD, AUDUSD, EURJPY, EURUSD, GBPNZD, USDCAD |
| Index/Komoditas | US100, JP225, USOIL (WTI) |
| Crypto | BTCUSDT, SOLUSDT, ZECUSDT, HYPEUSDT |

Timeframe: **M2, M3, M5, M7, M10, M15, M20, M30**, satu kali H1. Mayoritas M3/M5/M7 → gaya **scalping/intraday**.
Arah: 25 buy, 16 sell (dari 41 setup terukur) → tidak bias satu arah.

---

## 3. Kamus Label (istilah analis → arti teknis)

| Label di chart | Arti teknis |
|---|---|
| Transaksi Area / Transaksi Area Validasi / Area Transaksi validation | Zona base (konsolidasi pendek) asal impuls → supply/demand |
| Transaksi LTF / Base Support LTF / Base Last Transaksi | Zona demand/supply di timeframe kecil, biasanya base terakhir sebelum impuls |
| Rbs potential Area / SBR AREA / Sbr potential Area Fresh / Validasi area SBR | **Flip zone**: Resistance-Become-Support / Support-Become-Resistance |
| Fresh area Support / Fresh Sellers ++ / Fresh area Transaksi / Validasi Support Fresh | Zona **belum pernah disentuh ulang** → dianggap kuat → tempat entry |
| Not Strong Support / Not Strong Resistance / Resistence not Strong / Consolidation area Not Strong Support data | Equal highs/lows atau range dengan banyak sentuhan → **likuiditas**, dipakai sebagai **target/tempat sweep**, bukan entry |
| Biggest Zone AREA / Resistence key Level / Strong Resistance Validation | Zona HTF/dominan, dipakai sebagai invalidasi atau target besar |
| Confirmation breakmove Down / Confirm Bullish LTF / Confirmation / Move Breakout | **Break of Structure / CHoCH** – garis swing yang ditembus (konfirmasi arah) |
| Invalidation level Sellers ++ / Validasi / Rijectpoiint | Level struktur yang jika ditembus = bias berubah |
| Fakeout / Manipulation | **Liquidity sweep** (wick menembus high/low lalu kembali) |
| Stoplose / Stoplose area | Zona SL (sering juga jadi zona entry lawan arah) |
| Buy zone Area / SELL ZONE AREA / Zonea area BUY 1 / Buy Zone LAST Area | Zona limit order (Last = zona cadangan/re-entry terakhir) |
| $$Neckline / Line kemiringan derajat 50% | Trendline (target atau area reversal) |
| (i)–(v), A-B-C, (a)(b)(c), W-X-Y, a-b-c-d-e | Hitungan Elliott (impuls, koreksi, kompleks, segitiga) |
| X-A-B-C-D (segitiga abu-abu + rasio) | Pola Harmonic (rasio tampak: 0.38–0.89, 1.13–1.63, 2.0–3.4) |

---

## 4. Cara Analis Menggambar Zona (dua kotak bertumpuk)

Hampir setiap zona digambar sebagai **2 rectangle yang overlap**:
- **Kotak dalam** ≈ rentang **body** candle-candle base (konsolidasi).
- **Kotak luar** ≈ rentang **wick** base (sedikit lebih lebar/digeser).

Ciri zona yang dipilih:
1. Ada **base kecil** (3–15 candle sempit) lalu **impuls kuat** keluar darinya.
2. Zona bernilai lebih jika jadi **flip** (dulu resist → setelah ditembus jadi support, atau sebaliknya).
3. Zona yang sudah disentuh berkali-kali / equal highs-lows diberi label **"Not Strong"** → diharapkan ditembus.

---

## 5. Lima Keluarga Setup

### A. Koreksi selesai di zona (Elliott/ABC) — paling dominan
Contoh: 001/008, 006, 010, 011/019, 044, 047, 092, 094, 101, 102.
- Ada impuls jelas → koreksi 3 gelombang (A-B-C atau (a)(b)(c)) atau impuls 5 gelombang berlawanan ((i)–(v)).
- Entry di akhir **C** / **(v)** yang jatuh **di dalam/dekat zona fresh atau flip**.
- Sering (B) adalah **retest zona dari sisi lain** (mis. 006: B menyentuh Transaksi Area dari bawah lalu turun ke C).
- SL di luar ujung C/(v) + buffer; TP = high (B)/awal koreksi atau zona seberang.

### B. Break of Structure → Pullback (BOS/flip retest)
Contoh: 004/005, 012/021, 013/024, 022, 052/055, 061/062, 076/077, 085/086.
- Garis horizontal (swing low/high atau batas range) **ditembus** ("Confirmation breakmove", "Move Breakout").
- Entry limit di **retest garis/zona flip** tersebut atau di gelombang (b) setelah break.
- Termasuk **bear/bull flag** (076) dan **breakout range konsolidasi** (016, 052).

### C. Harmonic Pattern di zona
Contoh: 025, 026, 050, 058, 078/082, 080/081, 091, 094, 096/097/099.
- XABCD bullish/bearish; **D** dikombinasikan dengan zona (D sering menyapu sedikit di bawah zona lalu reclaim, mis. 094).
- Entry 2 level di sekitar D, SL di bawah D/zona, TP awal = retest zona B / level C.
- Catatan: di 099→097 titik D **direvisi lebih dalam** 16 menit kemudian (proyeksi harmonic bisa berubah).

### D. Liquidity sweep / Fakeout reversal
Contoh: 051 (Manipulation), 065/070 (Fakeout), 016/020 (fake breakout di atas range), 089/090 (crash news).
- Equal highs/lows atau range tersapu → kembali ke dalam → entry ke arah berlawanan.

### E. Rencana 2 arah (TP = zona reversal)
Contoh: 018, 031/036, 035/043, 047, 053/056, 078/082, 079/083.
- Analis memasang **buy ke zona X**, lalu **sell dari zona X** (atau sebaliknya). TP trade pertama = entry trade kedua.

---

## 6. Mekanik Order (hasil hitung dari 41 setup terukur)

| Parameter | Temuan |
|---|---|
| Jenis order | Limit order (pending) di zona, bukan market |
| Jumlah entry | 28/41 memakai **2 level entry** (ladder) |
| Jarak entry-2 | Median **0.32** × (jarak entry-1 ke SL) (p25 0.30, p75 0.41) |
| Penempatan SL | Di luar swing ekstrem (C, (v), D, B) atau di luar zona + buffer kecil |
| R:R (dari entry-1 ke TP akhir) | **median 2.22R**, mean 2.47R, min 1.36R, max 5.29R |
| TP | TP1 = struktur terdekat (~1–1.5R), TP2 = zona/likuiditas seberang (2–5R). Sering ada 2 TP |
| Ukuran SL (XAU) | ±5–14 USD; FX ±6–30 pips → dihitung dari struktur, bukan fixed |
| Re-entry | Eksplisit di 051: "jika kena SL, coba lagi di atas zona SL terdekat"; juga "Buy Zone LAST Area" (075) |
| Invalidasi bias | Eksplisit di 071: "masih bisa turun selama di bawah 3920; jika 3920 tersentuh, bullish dominan" |

---

## 7. Hasil yang Terlihat (hati-hati bias seleksi)

- Mayoritas foto hasil menunjukkan **profit** (0.13%–4.09% per trade dalam % harga).
- Loss yang terlihat: **053 US100** (SL tertembus spike), **079 XAGUSD** (trendline patah ke SL), **084 XAU** entry pertama -0.15% sebelum re-entry profit.
- Channel sinyal cenderung memposting hasil yang bagus → **winrate dari foto TIDAK bisa dipakai sebagai ekspektasi**. Validasi harus lewat backtest.

---

## 8. Yang Bisa Dijadikan Aturan EA (deterministik, no-repaint)

| Elemen | Definisi yang bisa dikode | Catatan anti-repaint |
|---|---|---|
| Swing high/low | Fractal N-kiri/N-kanan | Hanya valid setelah N bar kanan **tertutup** |
| Zona base | ≥K bar sempit (range ≤ x·ATR) diikuti impuls (body ≥ y·ATR, menembus swing) | Zona dibuat saat bar impuls close |
| Fresh vs Not Strong | Hitung jumlah sentuhan; equal high/low dalam toleransi ε·ATR | Pakai bar tertutup saja |
| Flip zone | Zona ditembus close lalu dipakai sisi lawan | Close-based break |
| BOS/CHoCH | Close menembus swing terkonfirmasi terakhir | Hanya bar[1] |
| Koreksi ABC | ZigZag dari fractal terkonfirmasi: impuls → 3 swing kontra | Leg terakhir belum selesai = tidak dihitung |
| Harmonic | Rasio XA/AB/BC/CD dari swing terkonfirmasi, PRZ dihitung **sebelum** D terbentuk | Entry = limit di PRZ (tanpa menunggu D konfirmasi) |
| Entry ladder | E1 di tepi zona, E2 = E1 − 0.32·(E1−SL) | — |
| SL/TP | SL = ekstrem zona/swing + buffer; TP1 = swing seberang, TP2 = zona seberang; filter minimal 1.5R | — |

Bagian yang masih **diskresioner** (perlu disederhanakan/diuji saat jadi EA): pemilihan hitungan Elliott, pemilihan pola harmonic mana yang valid, dan konteks "zona mana yang paling penting".

---

## 9. Lampiran — Catatan per Gambar

Penomoran = urutan nama file di zip (001 = `IMG_20261126_222639_090.jpg`, dst.).

001 USDJPY M5 RESULT: ABC naik, (A)=“Rbs potential Area” (2 kotak overlap). Sell limit 159.928 dekat high C, SL 160.099 (di atas C), TP 159.155 (~4.5R). WIN.
002/003 XAUUSD M3: downtrend, zona supply (2 kotak overlap). Buy limit 3540.793, SL 3532.421 (8.4), TP1 3550.081 (~1.1R), TP2 3559.368 (=bawah zona). 002=hasil, harga ke ~3558.
004/005 XAUUSD M3: “Transaksi Area Validasi” (zona base demand) → rally → “Confirmation breakmove Down” (garis swing-low minor ditembus). Sell 3676.53 dari high, TP ~3630 (= dekat zona). Lalu buy 3630.42/3625.50 (2 entry), SL 3613.8, TP 3644.6. Hasil +15.35.
006 XAUUSD M3: impuls Elliott i–v naik, zona “Transaksi area Validation” di iii/iv. Koreksi ABC turun, (B) retest zona dari bawah. Buy di (C) 3699.17/3696.73, SL 3689.85, TP 3726.13 (=high B/zona).
008 USDJPY M3: sinyal awal dari 001.
009 US100 M2: zona demand 14:00-16:30. Buy 27666.99/27638.21, SL 27553.31, TP 27885.16/27944.16.
010 USDJPY M5: struktur A-B-C turun; sell setelah (b) minor: 159.934/159.864, SL 160.098 (atas B), TP 159.425. WIN, proyeksi pantulan di C.
011 XAUUSD: “Validasi Support Fresh” di swing low. Impuls 1-5 naik, lalu i–v turun; garis di level (i)/4 jadi resist, zona supply 3892. Buy di (v) 3860.16/3856.89, SL 3849.93. +27.68 (0.72%).
012/014 AUDNZD M7: garis horizontal di low (b) = support lama → ditembus → retest jadi resist. Sell 1.22644/1.22596, SL 1.22747, TP 1.22342. WIN (c).
013 NZDJPY: “Rijectpoiint” garis support lama→resist. (b) retest dekat garis. Sell 88.482, SL 88.656 (atas b), TP 88.192. WIN.
015 JP225 M7: “Base Last Transaksi” zona. Garis resist ~61.5k. Sell 61579, TP bertahap 61109/60823, TP 60204 HIT; trade lanjutan -1895 poin (profit sell).
016/020 GBPUSD M7/M5: “Consolidation area Not Strong Support data” (range banyak sentuhan = support lemah). (A)=low range, (B)=fake breakout ke atas range lalu jatuh. Sell 1.32270, SL “Stoplose” 1.32414 (atas B), TP 1.31825 (C). Lanjut rencana buy di trendline turun (proyeksi).
017 SOLUSDT M7: “Base Support LTF”, a-b-c naik lalu drop. Buy 78.95/78.40, SL 77.52, TP 81.80. +1.67 (2.12%).
018 BTCUSDT: garis struktur ~69k, zona demand abu-abu 67.8k. Sell 70023.9/69851.0 (spike high), SL 70415.6, TP 68217 HIT. Lalu buy limit 68002/67787 (zona demand).
019 = sinyal awal 011 (XAU). 021 = sinyal awal 012 (AUDNZD).
POLA: tiap sinyal sering 2 foto (sinyal + hasil). TF tidak standar: M2, M3, M5, M7. Entry 2 level (ladder), SL di luar swing (B/high/low), TP ke zona/struktur seberang.
022 ZECUSDT M15: garis horizontal (resist range) ditembus → “Confirm Bullish LTF”. Gelombang (a) naik, buy di pullback (b) 924.29/901.84, SL 880.15 (bawah swing low), TP 1028.30 (c) ~5R.
023=sinyal 017 (SOL). 024=sinyal 013 (NZDJPY). 027=sinyal 010 (USDJPY).
025 US100 M7: pola HARMONIK XABCD (segitiga abu), zona “Sbr potential Area Fresh”. Drop impulsif. Buy limit di titik D 27544.01/27483.21, SL “Stoplose” 27369.96, target naik.
026 GBPJPY M5: pola harmonik + “Line kemiringan derajat 50%” (trendline turun). Buy 211.555, SL 211.316, TP 211.983 (=trendline), lalu rencana sell dari trendline.
028=sinyal 018 (BTC). 029=sinyal 015 (JP225).
030 XAUUSD M5: “Not Strong Resistence” (equal highs/double top ~4131 = likuiditas), zona “Transaksi LTF” demand. Buy 4103.89, SL 4097.98 (5.9), TP1 4124.96, TP2 4148.10 (DI ATAS resist lemah). WIN ~7R.
031 JP225 M5: sell 60829.61/60678.28, SL 61181.03, TP 59969.30 HIT → flip buy di TP yg sama, SL 59494.65, TP 61443.45. WIN.
032 US100 M5: zona demand (abu-abu) di base impuls. Buy 27835.80, SL 27731.97, TP 28057.16 (~2.1R). WIN.
033 BTCUSDT M5: “Respect Support rijection” zona, A-B-C naik, garis breakout di sekitar B. Buy 74667.15/74456.32, SL 73947.98, TP 75765.76 (C). Berjalan profit.
034 USDJPY M15: “Line Top Horizontal line” (double top), zona “Fresh area Support”. Sell 158.213 → +0.557 (0.35%). Rencana lanjutan: “Stoplose area” 158.354–158.509 = sell zone lagi, target 157.605.
035 GBPJPY M15: “$$Neckline” trendline turun, “Fresh Sellers ++” supply, “Rijection support Area” demand. Garis atas range ditembus → buy pullback 211.879/211.705 → +0.941 (0.44%). Lanjut: “SELL ZONE AREA” 212.872 = sweep di atas neckline lalu turun.
036 = sinyal 031 (JP225), menampilkan “SELL ZONE AREA” dan “BUY ZONE AREA” sekaligus (2 skenario).
037 = sinyal 032 (US100). 038/039 = sinyal 030 (XAU) entry 4109.40/4103.89, TP awal 4124.96.
040/041 = sinyal 033 (BTC). 042 = sinyal 034 (USDJPY M15, entry sell 158.213, SL zone 158.354-158.509, TP 157.605). 043 = sinyal 035 (GBPJPY).
044 ZECUSDT M20: impuls turun i–v, zona “Area Transaksi validation” di (iv) (S→R flip). A-B-C dengan B retest zona; C = (v). Buy 1219.71/1206.05, SL 1174.61, TP1 1268.49, TP2 1317.70.
045 USOIL M15(?): “Not Strong SUPPORT Area” (double bottom). Rally ke “Stoplose area”. Sell 91.79/91.23, SL 93.01, TP1 88.79, TP2 87.04 (= puncak base support lemah). WIN.
046/048 SOLUSDT M30/M10: “Area Chrushial LTF” = zona supply asal drop impulsif (iii). Retrace (iv) → sell 91.23/90.46, SL 92.23, TP 87.54 (v) → tembus 85.10. WIN.
047/049 XAUUSD M5: “Transaksi Area” (supply asal drop), “Not Strong Support” (equal lows). A-B-C naik: buy pullback B 4062.31/4058.14, SL 4052.06, TP 4091.84 (C, tepat di bawah Transaksi Area). Lanjut sell zone 4091.84–4099.14.
050 NZDJPY M7: HARMONIK bullish (XABCD). Buy di D 88.274/88.175, SL 87.955 “Staplose”, TP 88.857.
051 EURJPY M7: “Manipulation” (sweep high), “Respect” demand, range konsolidasi besar (2 kotak). Catatan: “ada 2 zona di atas SL, peluang kecil; jika kena SL coba lagi (re-entry) di atas zona SL terdekat”. Sell 177.896/177.807, SL 178.065, TP 177.197 → +0.609 (0.34%). “Zona BUY Area yang harus dipantau” 177.001–176.838.
052/055 AUDUSD M5: “Consolidation Area” (range, 2 kotak). A-B-C: C = “Move Breakout” tembus low range. Sell retest 0.70107/0.70085, SL 0.70169 (atas B), TP 0.69951 → +0.00283 (0.40%). Proyeksi channel turun.
053/056 US100 M5: “Resistence not Strong” (equal highs) + “Buy zone Area”. Buy 28137.38 (b), SL 28012.78, TP 28453 (c, di atas resist lemah). HASIL 053: LOSS – spike menembus SL ke 27872. Rencana “SELL ZONE AREA FRESH” 28451.85–28537.65.
054 = sinyal 051 (EURJPY). 057 = sinyal 045 (USOIL), trendline turun dari support lemah sudah ditembus → rally → sell di stoplose area.
058 XAUUSD M7: HARMONIK bullish + trendline turun di atas + trendline naik ditembus; “Transaksi LTF” zona di bawah. Buy di D “Buy zone Area” 4105.32/4102.06 (tepat di atas zona), SL 4093.64, TP 4125.18.
059/063 USDJPY M7/M5: “Fresh area Transaksi” (zona flip) + “Strong Support” (low tajam). Harga naik ke sell zone: sell 158.585/158.684, SL 158.853 → +0.904 (0.57%) WIN.
060 GBPUSD M7: a-b-c naik, “Lowest zone Terakhir untuk GBPUSD LTF. Buy Area Last.” Buy 1.34672/1.34605, SL 1.34483, TP1 1.35201, TP2 1.35355 → berjalan +0.00386.
061/062 GBPNZD M7/M5: a-b-c naik (harmonik), “Validasi area SBR Fresh data” di (b). “Invalidation level Sellers ++” = garis breakout di bawah (c) ditembus turun → bias sell. Sell pullback 2.39948/2.39790, SL 2.40254, TP1 2.39217, TP2 2.38762 → +0.01032 (0.43%) WIN.
064 = sinyal 060 (GBPUSD), TP awal 1.34992 (= high c), TP lanjutan 1.35201/1.35355.
065 HYPEUSDT M15: “Sellers ++” supply (range sebelum drop), “Fakeout” = sweep equal lows lalu reclaim. Buy 84.19/83.74, SL 82.60, TP1 86.54, TP2 87.59 → +3.44 (4.09%) WIN.
066/069 EURUSD M5: “Zone area Validation” supply di atas. Dua skenario buy: “Zonea area BUY 1” 1.11801 SL 1.11736 dan zona kedua 1.11688 SL 1.11595, TP 1.12075 (sama). Hasil buy 1: +0.00210 (0.19%).
067 GBPUSD M5: “Resistence area” (asal drop). Buy 1.34078, SL 1.33944 “Stoplose”, TP 1.34370 (di bawah resist). WIN ~2.2R.
068 XAUUSD M3: “Transaksi AREA” supply di atas (downtrend). Sell 3910.558 (alt 3914.852), TP 3891.655 → +11.395 (0.29%).
070 = sinyal 065 (HYPE). 072 = sinyal 067 (GBPUSD).
071 = sinyal 068 (XAU M5). Teks: “Skenario GOLD masih bisa JATUH di LTF jika masih di bawah 3920. Kecuali 3920 sudah tersentuh → antisipasi bullish dominan lagi.” → level invalidasi = batas atas Transaksi AREA.
073 XAUUSD M3: zona (2 kotak) support→ditembus→resist. Drop, lalu buy 4149.326/4146.515, SL 4139.110, TP 4166.000 → lanjut ke 4177 (bawah zona). WIN.
074/075 XAUUSD M5: “Biggest Zone AREA” supply besar di atas, downtrend kuat. Buy 4147.970/4142.280, SL 4134.028; cadangan “Buy Zone LAST Area” 4131.562. Hasil +25.303 (0.61%).
076/077 USDJPY M5: double top/zona supply 160.2, drop impulsif → “Flag Pattern” (bear flag) → breakdown. Pullback sell 159.865/159.821, SL 159.967, TP 159.612. WIN (TP tersentuh).
078 GBPUSD M5: HARMONIK bullish → buy di D 1.36237/1.36193, SL 1.36085 → +0.00363 (0.27%). Lalu flip sell 1.36557, SL 1.36662 → +0.00366 (0.27%).
079 XAGUSD M5: (A)-(B)-(C) naik, zona breakout (flip) + trendline naik. Buy 69.51780, SL 69.03, TP 71.11829 → (C) “SELL ZONE AREA” 71.11829–71.54873. Hasil: trendline patah, harga ke SL (LOSS kemungkinan).
080/081 USDJPY M10: HARMONIK (bearish?) dengan “SBR AREA” zona flip + garis “Validasi” di high C. Sell 158.991/158.869 (retest bawah SBR), TP ~158.4 → +0.440 (0.28%).
082 = sinyal 078 (GBPUSD harmonik) – sudah ada rencana 2 arah: buy D lalu sell zona 1.36557-1.36662.
083 = sinyal 079 (XAGUSD).
084 XAUUSD M15: “Resistence key Level”, koreksi (a)(b)(c) turun dalam channel, trendline turun ditembus + garis (a)/(b) ditembus = struktur bullish. Lalu (A)-(B)-(C): buy di (B) 4361.27/4353.58, SL 4344.07 → entry pertama -6.66 (-0.15%) (stop/kecil), re-entry → +66.02 (1.51%).
085/086 GBPUSD M15/M7: uptrend, garis breakout (flip) 1.3535. Sell zone 1.35673 (SL 1.35808) / 1.35570, TP 1.35070 → +0.00473 (0.35%).
087 USDCAD H1: Triangle/wedge a-b-c-d-e → breakdown, impuls (1)-(5) dalam channel turun. Buy zona (5) 1.38494/1.38122, target 1.39569 dan 1.40622. (HTF swing).
088 = sinyal 084 (XAU M15).
089/090 GBPJPY M5 (Mei): crash vertikal ~350 pips (news). Buy langsung di low 210.815, SL 210.157 → +1.873 (0.89%). Indikator di chart: “MA Ribbon”.
091 GBPJPY M5: HARMONIK XABCD (rasio 0.381 / 1.328 / 3.427 / 1.61), zona supply di C (sweep high). Buy di D 212.241, SL 211.934. Indikator: “Japsku [Execution] V3 Penguat Scalper”, “Japsku [Algorithm] V3 Penguat Scalper”, SMA.
092/093 XAUUSD M2: zona supply (2 kotak) di atas, impuls turun (i)-(v) sampai garis support horizontal (equal lows). Buy di (v)/garis 4711.30, SL 4706.42, TP 4723.92 → hit ~4726.99. WIN.
094/095 XAUUSD M3: HARMONIK XABCD (0.573/0.885/1.634), D menyapu di bawah zona demand (2 kotak) lalu reclaim. “Confirmation” = break high minor setelah D (CHoCH). Lalu (a)-(b)-(c): buy di (b) 4754.49/4751.83, SL 4748.75, TP (c) 4774.04 → +28.86 (0.61%). Indikator SMA.
096/097/099 XAUUSD M2: HARMONIK bullish (0.578 / 1.155 / 1.311–2.087), zona flip di B. Versi awal (099, 00:42) D=4737.19/4734.45 SL 4730.61; direvisi (097, 00:58) D lebih dalam 4726.50/4723.08 SL 4719.24. TP 4748.82/4750.99 (= retest zona B, lalu proyeksi sell). Hasil +17.91 (0.38%).
098 GBPJPY M2: dua trendline (wedge turun melebar). Buy di trendline bawah 212.773/212.730, SL 212.652 → +0.266 (0.13%).
100 = sinyal 098 (GBPJPY M2).
101 GBPJPY M3: impuls (i)-(v) naik, koreksi segitiga a-b-c-d-e ke zona demand besar, breakout trendline → (a)(b)(c) naik; “Strong Resistence Validation” = high (c). Koreksi kompleks W-X-Y: sell di X 212.761/212.720, SL 212.837, target Y = zona demand 212.21.
102 XAUUSD M3: impuls turun (i)-(v) ke zona demand (2 kotak) + trendline turun ditembus, impuls naik (i)-(v), koreksi (a)(b)(c): buy di (c) 4794.92, SL 4788.99, TP 4826.29.
007 = duplikat 006.

### Peta nomor → nama file

```
001  IMG_20261126_222639_090.jpg
002  IMG_20261126_222640_243.jpg
003  IMG_20261126_222641_614.jpg
004  IMG_20261126_222643_721.jpg
005  IMG_20261126_222645_127.jpg
006  IMG_20261126_222646_064.jpg
007  IMG_20261126_222647_306.jpg
008  IMG_20261126_222648_833.jpg
009  IMG_20261126_222704_836.jpg
010  IMG_20261126_222706_465.jpg
011  IMG_20261126_222707_708.jpg
012  IMG_20261126_222708_885.jpg
013  IMG_20261126_222711_002.jpg
014  IMG_20261126_222711_888.jpg
015  IMG_20261126_222713_222.jpg
016  IMG_20261126_222715_382.jpg
017  IMG_20261126_222716_656.jpg
018  IMG_20261126_222718_155.jpg
019  IMG_20261126_222721_200.jpg
020  IMG_20261126_222722_164.jpg
021  IMG_20261126_222724_502.jpg
022  IMG_20261126_222725_843.jpg
023  IMG_20261126_222728_309.jpg
024  IMG_20261126_222733_620.jpg
025  IMG_20261126_222735_512.jpg
026  IMG_20261126_222737_401.jpg
027  IMG_20261126_222739_229.jpg
028  IMG_20261126_222740_221.jpg
029  IMG_20261126_222741_396.jpg
030  IMG_20261126_222742_979.jpg
031  IMG_20261126_222744_687.jpg
032  IMG_20261126_222746_111.jpg
033  IMG_20261126_222747_250.jpg
034  IMG_20261126_222747_917.jpg
035  IMG_20261126_222748_987.jpg
036  IMG_20261126_222750_388.jpg
037  IMG_20261126_222751_869.jpg
038  IMG_20261126_222753_480.jpg
039  IMG_20261126_222754_433.jpg
040  IMG_20261126_222755_546.jpg
041  IMG_20261126_222757_709.jpg
042  IMG_20261126_222758_542.jpg
043  IMG_20261126_222800_330.jpg
044  IMG_20261126_222801_735.jpg
045  IMG_20261126_222802_441.jpg
046  IMG_20261126_222803_677.jpg
047  IMG_20261126_222805_713.jpg
048  IMG_20261126_222806_733.jpg
049  IMG_20261126_222808_245.jpg
050  IMG_20261126_222809_761.jpg
051  IMG_20261126_222811_033.jpg
052  IMG_20261126_222811_927.jpg
053  IMG_20261126_222813_278.jpg
054  IMG_20261126_222814_892.jpg
055  IMG_20261126_222817_617.jpg
056  IMG_20261126_222819_054.jpg
057  IMG_20261126_222819_771.jpg
058  IMG_20261126_222820_997.jpg
059  IMG_20261126_222823_732.jpg
060  IMG_20261126_222825_497.jpg
061  IMG_20261126_222826_312.jpg
062  IMG_20261126_222827_221.jpg
063  IMG_20261126_222828_588.jpg
064  IMG_20261126_222829_821.jpg
065  IMG_20261126_222831_136.jpg
066  IMG_20261126_222833_203.jpg
067  IMG_20261126_222833_945.jpg
068  IMG_20261126_222835_181.jpg
069  IMG_20261126_222837_454.jpg
070  IMG_20261126_222838_467.jpg
071  IMG_20261126_222839_886.jpg
072  IMG_20261126_222841_956.jpg
073  IMG_20261126_222847_745.jpg
074  IMG_20261126_222917_609.jpg
075  IMG_20261126_222922_114.jpg
076  IMG_20261126_222923_619.jpg
077  IMG_20261126_222925_823.jpg
078  IMG_20261126_222926_495.jpg
079  IMG_20261126_222928_448.jpg
080  IMG_20261126_222930_632.jpg
081  IMG_20261126_222932_028.jpg
082  IMG_20261126_222933_273.jpg
083  IMG_20261126_222934_475.jpg
084  IMG_20261126_222935_476.jpg
085  IMG_20261126_222937_248.jpg
086  IMG_20261126_222939_043.jpg
087  IMG_20261126_222940_373.jpg
088  IMG_20261126_222942_047.jpg
089  IMG_20261126_222956_496.jpg
090  IMG_20261126_222959_013.jpg
091  IMG_20261126_223005_354.jpg
092  IMG_20261126_223007_464.jpg
093  IMG_20261126_225917_512.jpg
094  IMG_20261126_225923_294.jpg
095  IMG_20261126_225924_675.jpg
096  IMG_20261126_225928_207.jpg
097  IMG_20261126_225948_376.jpg
098  IMG_20261126_225952_783.jpg
099  IMG_20261126_225954_508.jpg
100  IMG_20261126_225955_839.jpg
101  IMG_20261126_225957_621.jpg
102  IMG_20261126_225958_949.jpg
```
