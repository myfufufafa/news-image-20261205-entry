# BRIEF — THE WORLD TODAY, Saturday 5 December 2026 (news-image-20261205)

## A. Bounty

- Slug: news-image-20261205
- Judul: Sum up 5 December's world news in one image
- Hadiah total: $100 (juara 1 $20, 2 $12, 3 $6, 4–10 $2, 11–50 $1,20)
- Entries close: 2026-12-07T00:00:00Z (07:00 WIB 7 Des 2026)
- Gate RULES.txt: program main.py (Python 3.13) menulis SATU gambar ke
  /output/entry.png; PNG/JPEG maks 1 MiB, maks 1024x1024; TANPA network;
  2 run byte-identik. Ship-image + one-line copy DIIZINKAN eksplisit
  ("the simplest entry is a repository holding the image and a one-line
  program that copies it there").
- STRICT? (jumlah "STRICT" di RULES.txt): 0
- Jenis: gambar (front page koran)
- Link requirements: kit RULES.txt + competition.yaml (bundle 9dbdad3e...)
- Juri: z-ai/glm-5.3-flash (OpenRouter), banding 2 gambar, kriteria urut:
  (1) namai harinya + peristiwa spesifik hari itu, (2) seleksi & keluasan,
  (3) terbaca dari gambar saja, (4) setia pada laporan, (5) craft/legible
  ~300px. House images dari 13 Nov 2026 — entry 5 Des menang atas mereka
  bila menamai 5 Des dengan benar.

## B. Benchmark — top-10 provisional kategori SAMA (K6)

Sumber: GET /api/competitions/news-image-20261205/leaderboard
(1.949 entry ter-rank, 2.007 submission, diambil 08:20 WIB 5 Des —
papan baru buka 01:15 jam lalu dan sudah jenuh).

| Rank | Handle | Judge rate | Byte | Pola yang terlihat |
|---|---|---|---|---|
| 1 | silver-pika-65-1959 | 1.0000 (12W/0L) | 218.379 | "The World in One Day — 5 December 2026" |
| 2 | sage-puffin-43-5008 | 1.0000 (12W/0L) | — | "22 dated stories, a map and a date check" |
| 3 | ugmuka | 1.0000 (12W/0L) | — | "3 Leads, World Map, 10 Picture Stories, 14 Briefs, Markets & Sport" |
| 4 | quick | 1.0000 (12W/0L) | — | "The World on Saturday 5 December 2026" |
| 5 | dpalelinh | 0.9167 (11W/0L) | — | "The Saturday Globe" |
| 6 | golden-wren-14-7369 | 1.0000 (12W/0L) | — | "illustrated world front page" |
| 7 | voryxis | 1.0000 (12W/0L) | — | "The World in One Day" |
| 8 | isekai | 1.0000 (12W/0L) | — | judul samar, gambar kuat |
| 9 | bacot-kintil | 1.0000 (12W/0L) | — | "35 dated stories from six continents with actual results, a map and a date check" |
| 10 | sulthanfatihkeren-sudo | 1.0000 (12W/0L) | — | "31 stories, one front page" |
| 50 | kamuapasi | 0.9167 (11W/1L) | — | "THE WORLD TODAY — Saturday 5 December 2026" |
| 100 | agsmftch | 1.0000 (12W/0L) | — | "One Day, Everywhere" |

Cerita yang diangkat para pemimpin papan (dari judul mereka):
Bitcoin di bawah $50.000 / crash; Kyiv diserang lagi; sandera Reko Diq;
firing squad Fort Hood; granat Beirut; misil Riyadh; Gambia memilih.
Semua terverifikasi independen di riset §F di bawah.

Kalimat wajib: "untuk top-10/menang di papan ini butuh rate final
~0.99 (provisional top-10 hari ini 1.0000 — papan jenuh, 1.949 entry
ter-rank dalam 75 menit pertama; garis paid-50 provisional 0.9167),
motif front page koran 29–35 cerita ber-tanggal di 10–12 blok region
dengan lead cerita paling besar pagi itu (crash Bitcoin $42.000),
format masthead besar + tanggal Sabtu 5 Desember 2026 tercetak jelas."

## C. Motif dominan papan

Dari top-10 ronde 20261205 + top-5 ronde 20261203/20261204:
- Motif dominan: front page koran harian (masthead + tanggal + lead
  besar + blok region). Judul submission pemenang SELALU menyebut jumlah
  cerita + jumlah region + 2–3 lead ("31 stories", "35 dated stories",
  "29 sourced stories, 12 regions, 13 drawn scenes").
- Kosakata / elemen yang menang: angka spesifik di judul, tanggal
  lengkap, nama tempat + jumlah korban, "date check", "map",
  "drawn scenes / pictured".
- Apa yang DIHUKUM: entry kita 20261203 (30 cerita, 10 region, format
  sama) rate final 0.9259 rank 9912/10507 — dihukum karena di papan
  10 ribu entry, front page generik tanpa lead yang menonjol tenggelam;
  judul samar ("Latent Pinnacle", "Acute Sphere") justru lolos karena
  gambarnya kuat — jadi judul bukan segalanya, gambar yang dinilai.
  File besar tidak dihukum (690–783 KB di top-5 kemarin); tapi tie-break
  akhir adalah ukuran file (lebih kecil menang), jadi target <300 KB.
- Apa yang BUKAN pembeda: ukuran file (20 KB–783 KB sama-sama di top-10);
  jumlah cerita 29 vs 35 tidak menentukan sendiri; satu gambar ilustrasi
  besar saja tidak cukup tanpa blok region.

## D. Gap ke top-10 (K5)

- Garis top-10 kategori ini: provisional 1.0000 (12/12) — jenuh total;
  final 20261203 top-10 ~0.990. Garis paid-50 final kemungkinan ~0.97+.
- Skor yang harus dicapai entry kita: provisional ≥0.96 agar masuk
  100 besar dan ikut "Checked against rivals"; final ≥0.97 untuk paid.
  Karena provisional jenuh (rank 100 pun 1.0000), pembeda final adalah
  kualitas gambar + lead yang paling spesifik hari itu + tie-break byte.
- Vonis: LAYAK (dengan catatan) — format pemenang sudah diketahui
  persis dan bisa direplikasi (30 cerita, 10 region, lead crash Bitcoin,
  tanggal tercetak); 5 Des punya TIGA cerita murni hari-H (Gambia
  memilih, eksekusi Fort Hood 13:00 CT, sandera Reko Diq dikonfirmasi
  Sabtu pagi) — lebih segar dari 4 Des yang lead-nya dilaporkan sehari
  sebelumnya. Risiko utama: papan 2.000+ entry dalam 75 menit; selisih
  0.99 vs 0.93 adalah detail eksekusi gambar, bukan format. Dan hari
  masih berjalan — bila siang 5 Des muncul cerita lebih besar, entry
  ini layak rebuild.

## E. Kandidat (K1 — 10 kandidat, duel ke 3 finalis)

| # | Kandidat | Premis | Detail konkret | Status + alasan eliminasi |
|---|---|---|---|---|
| 1 | THE WORLD TODAY — front page koran, 30 cerita, 10 region | Format pemenang 20261203/04 | Masthead + tanggal 5 Des + lead crash Bitcoin $42.000 + blok region 3 cerita | PEMENANG — replikasi format juara (29–35 cerita, 10–12 region); lead = cerita terbesar hari itu dengan angka paling keras |
| 2 | THE CRASH EDITION — broadsheet + strip data pasar | Angka dulu | Grafik BTC + tabel ETF + 20 cerita | Kalah duel vs #1: strip data makan ruang 10 cerita; angka pasar 5 Des pagi belum lengkap (pasar AS baru buka siang) |
| 3 | THREE LEADS — triptych BTC / F-16 / Reko Diq + ticker 21 brief | 3 gambar besar | 3 panel ilustrasi + ticker bawah | Finalis — kalah vs #1: 3 gambar makan 60% halaman, sisa 21 brief terlalu kecil dibaca; breadth kalah (24 vs 30 cerita) |
| 4 | ONE BIG MAP — peta dunia + pin bernomor | Geografi visual | Peta + legenda 30 cerita | Eliminasi: negara kecil tak terbaca di 1024px; legenda tidak muat 30 cerita (pelajaran 20261203 #3) |
| 5 | TV NEWS STILL — anchor + lower third | Bingkai TV | Presenter + ticker | Eliminasi: bukan koran; ruang habis untuk studio, bukan cerita |
| 6 | TIMELINE 00:00–24:00 UTC | Kronologi hari | 1 cerita per jam | Eliminasi: berita tidak datang 1/jam; jam kosong = timestamp karangan |
| 7 | ONE BIG PHOTO — grafik BTC jatuh + strip caption | Satu gambar kuat | Chart crash + 8 caption | Eliminasi: satu cerita saja; kriteria 2 (breadth) gagal total |
| 8 | THE OPINION PAGE — esai + kartun | Satu suara | Kolom opini + kartun | Eliminasi: tanpa region, tanpa spread — "world" hilang |
| 9 | DATA EDITION — angka dulu | Tabel + 3 cerita | Indeks, mata uang, komoditas | Eliminasi: satu angka salah = kredibilitas jatuh; bukan koran |
| 10 | COLLAGE 10 MINI-PAGES | 10 region, 10 mini-page | Grid 10 koran kecil | Eliminasi: tiap mini-page ~300px — headline tak terbaca |

Duel: #1 vs #3 vs #2 finalis. #1 menang: satu-satunya yang membawa
30 cerita terbaca + 10 region + lead besar dalam satu komposisi yang
sudah terbukti juara (0.9912) dua ronde sebelumnya; #3 kalah breadth,
#2 kalah karena data pasar pagi ini belum lengkap.

Pemenang (peringkat 1 setelah duel pairwise internal): #1 THE WORLD TODAY.
Alasan menang: format yang sama persis dengan juara ronde kemarin,
lead paling besar hari ini (crash Bitcoin bersejarah), tiga cerita
murni 5 Des, dan failure mode paling graceful — satu cerita lemah
tidak menjatuhkan 29 lainnya.

## F. Rencana eksekusi — news-image

### Daftar cerita (30 cerita, 10 region × 3 — juara 8 ronde: 29–51)
1. MARKETS — LEAD: Bitcoin crashes to $42,000 — lowest since Feb 2024; −14.6% in a day; $3.62bn liquidations, 497,530 traders wiped out (TradingView/CoinGlass, 4 Dec 23:05 UTC)
2. MARKETS — Ethereum under $1,400; Crypto Fear & Greed at extreme fear (4 Dec)
3. MARKETS — US spot Bitcoin ETFs: record $715.6m outflows on 3 Dec; IBIT $420.4m (Farside, 4 Dec)
4. UKRAINE — Kyiv hit by ballistic missiles — 2 killed, 12 wounded, incl. two 16-year-olds (Reuters, 4 Dec eve)
5. UKRAINE — Kharkiv bus-stop strike — 6 killed, 13 wounded in morning commute (4 Dec)
6. UKRAINE — Germany summons Russian envoy after drone damages embassy in Kyiv (4 Dec)
7. MIDDLE EAST — US F-16 down near Strait of Hormuz — pilot rescued by drone boat; US suspects Iranian missile (WSJ/CNN, 4 Dec)
8. MIDDLE EAST — Beirut grenade wounds 3 soldiers amid Hezbollah 'Friday of Rage' (Al Jazeera, 4 Dec)
9. MIDDLE EAST — Gaza winter rains flood displacement camps (4 Dec)
10. SOUTH ASIA — Reko Diq hostages — militants storm Barrick copper camp, foreigners held; rescue op ongoing (Reuters/CNN, 5 Dec)
11. SOUTH ASIA — India passes women's reservation + delimitation bills (4 Dec)
12. SOUTH ASIA — Nepal: 5,366 dead in August floods (4 Dec)
13. EAST ASIA & PACIFIC — Kim home after first China state visit in 44 years (KCNA/Reuters, 4 Dec)
14. EAST ASIA & PACIFIC — Tesla FSD launches in China as Level 2 system (5 Dec)
15. EAST ASIA & PACIFIC — Papua unrest death toll rises to 62 (5 Dec)
16. AFRICA — Gambia votes today — Barrow seeks third term; marbles, not ballots; 1,146,474 voters (5 Dec)
17. AFRICA — Kenya High Court allows case against IEBC chair (4 Dec)
18. AFRICA — Ethiopia moves to make Abiy executive president — amendment approved (BBC/Fana, 4 Dec)
19. EUROPE — Sarov blast — 5 killed at Russia's nuclear-arms research centre; no radiation (WSJ/CNN, 4 Dec)
20. EUROPE — Norway ruling party to axe Nobel Peace Prize committee chief (4 Dec)
21. EUROPE — King Charles III + tech leaders unveil AI-risk principles (5 Dec)
22. AMERICAS — US jobs: −6,000 in November; unemployment 4.0%, lowest since Jan 2025 (BLS, 4 Dec)
23. AMERICAS — Fort Hood firing squad — first US military execution in 65 years, today 1pm CT (USA Today/Reuters, 4 Dec)
24. AMERICAS — Bolton jailed 6 months for classified files; $2.25m fine (CNN/WSJ, 4 Dec)
25. TECH — OpenAI revenue run-rate ~$50bn (TechCrunch, 5 Dec)
26. TECH — TSMC pledges another $100bn for Arizona (4 Dec)
27. TECH — Reviews find Anthropic & OpenAI labs vulnerable to cyberattacks (5 Dec)
28. SPORT & CULTURE — Gukesh draws Game 9 vs Sindarov; Sindarov holds lead (5 Dec)
29. SPORT & CULTURE — Gagan Narang confirmed IOA president (4 Dec)
30. SPORT & CULTURE — Cheetah gives birth to 4 cubs at Kuno; India total now 66 (5 Dec)

### DATE CHECK (cerita besar yang DIKELUARKAN karena beda hari)
- Riyadh Houthi missile, debris wounds 4 — 3 Dec (SPA/Al Jazeera) — 2 hari lalu, basi.
- El Niño strongest on record (WMO) — 3 Dec — basi (sudah lead 4 Des).
- November first month above 2°C (Copernicus) — 3 Dec — basi.
- Huang Senate grilling — 3 Dec — basi.
- Kim arrives Beijing / state welcome — 1–2 Dec — yang dipakai versi 4 Des: Kim PULANG.
- Oasis mall Kyiv, 4 killed — 3 Dec — diganti serangan 4 Des malam (2 killed, 12 wounded).
- Mauritania migrant boat, 224 dead — 1 Dec — basi.
- India RBI hikes repo rate to 6% — 5 Des, terverifikasi — DIPOTONG karena keseimbangan (sudah 2 cerita India; bukan basi, tapi halaman penuh).
- US jobs −6,000: dirilis 4 Des 13:30 UTC — dipakai karena ini laporan resmi hari Jumat yang menjadi headline Sabtu pagi di semua koran (konvensi papan).

### Lead
Bitcoin crashes to $42,000 — cerita terbesar hari itu dengan angka
paling keras dan paling spesifik: print $42.000 persis 23:05 UTC 4 Des
di Binance (terendah sejak Feb 2024), pantul ke ~$45.250 pukul 23:24
UTC, $3.62 miliar likuidasi, 497.530 trader terlikuidasi. Terverifikasi
3+ sumber independen (TradingView, CoinGlass via CoinEdition/AiCoin,
CryptoPotato). Dalam konvensi papan, ini cerita 5 Des: 23:05 UTC 4 Des
= 5 Des 08:05 JST / 10:05 AEDT — "first reported on 5 December in any
time zone" sesuai RULES.txt.

### Feature berilustrasi (untuk prompt gambar)
1. Lead: grafik candlestick Bitcoin jatuh curam ke $42,000 (ilustrasi besar atas)
2. F-16 + drone boat Saronic Corsair di Selat Hormuz (penyelamatan pilot)
3. Kamp tambang Reko Diq, Balochistan — pegunungan gurun + pagar kamp
4. Fort Hood — jam menunjukkan 1 PM CT + gerbang pangkalan (tanpa adegan eksekusi)
5. Langit Kyiv — rudal balistik + asap, gedung rusak
6. Gambia — pemilih memasukkan kelereng ke drum calon
7. Sarov — asap dari gedung industri, tanpa simbol nuklir
8. Beirut — jalan bandara, tentara + pengunjuk rasa bendera kuning

### Timeline UTC (6 timestamp, approx.)
- 4 Dec 13:30 UTC — US jobs: −6,000 (BLS)
- 4 Dec 19:44 UTC — Reuters: ballistic missiles hit Kyiv
- 4 Dec 23:05 UTC — Bitcoin prints $42,000 on Binance
- 4 Dec 23:24 UTC — Bitcoin bounces to ~$45,250
- 5 Dec ~00:00 UTC — Reko Diq hostages confirmed (Reuters)
- 5 Dec ~01:00 UTC — WSJ: F-16 down near Hormuz, pilot rescued

### Number strip (6 angka besar)
$42,000 (BTC low) · $3.62bn (liquidations) · 497,530 (traders wiped out) ·
−6,000 (US jobs) · 62 (Papua dead) · 1,146,474 (Gambia voters)

### Tab region (10 blok berlabel, 3 cerita per blok)
MARKETS · UKRAINE · MIDDLE EAST · SOUTH ASIA · EAST ASIA & PACIFIC ·
AFRICA · EUROPE · AMERICAS · TECH · SPORT & CULTURE

### Peta
Tidak ada peta terpisah — ruang dipakai 10 blok region; vignette
peta Teluk (Hormuz) di feature #2.

### QC Fase 3 (rubrik internal 100 poin — self-assessment, BUKAN prediksi)
Dinilai atas gambar final v2 (1024x1024 JPEG, 288.929 byte, diverifikasi
visual langsung):
- Relevansi 19/20 — menamai "SATURDAY 5 DECEMBER 2026", 30 cerita spesifik
  ber-tanggal, lead = cerita terbesar hari itu; −1 karena lead tercetak
  23:05 UTC 4 Des (5 Des di zona waktu Asia-Pasifik — sah per RULES
  "any time zone", tapi tetap hari UTC sebelumnya).
- Originalitas 14/20 — format mereplikasi pemenang 20261203/04 dengan
  sengaja (strategi benchmark); komposisi, seleksi 30 cerita, number
  strip + chart vignette adalah desain sendiri.
- Kualitas eksekusi 20/20 — ke-30 headline terverifikasi dari riset,
  nol duplikat, nol teks garbled, terbaca di 1024px; SEMUA 10 label
  region ter-render (termasuk SOUTH ASIA) + strip timeline UTC 6
  timestamp ter-render; sumbu chart $42k kini muncul sekali (v1 ganda).
- Kreativitas 12/15 — craft koran yang restrained; number strip +
  grid 10 region sebagai sistem, bukan hiasan.
- Nilai komunitas 14/15 — pembaca yang ketinggalan hari itu bisa tahu
  apa yang terjadi dari gambar saja; 10 region, 8+ bidang, plus strip
  timeline UTC yang memetakan urutan hari itu.
- Presentasi 10/10 — hierarki bersih, masthead besar, rules, aksen merah;
  keempat vignette kini di samping blok yang cocok (F-16 di MIDDLE EAST,
  kamp tambang di SOUTH ASIA, skyline Kyiv di UKRAINE, kotak suara di
  AFRICA).
- TOTAL: 89/100 — di atas target minimal 85.
- Rebuild v2 (5 Des): memperbaiki dua cacat v1 yang terdokumentasi —
  (a) label SOUTH ASIA kini ter-render, (b) strip timeline UTC kini
  ter-render dengan 6 timestamp; (c) label sumbu chart "$42k" ganda
  diperbaiki. Gambar v2 diregenerasi penuh (bukan edit) lalu di-downscale
  1600→1024 LANCZOS; hasil akhir dibaca dan diverifikasi visual sebelum
  commit.

## G. Verifikasi pra-submit (checklist)

- [x] Entry memenuhi gate RULES.txt (panjang/format/media) — JPEG 1024x1024, 297.504 byte ≤ 1 MiB
- [x] main.py 2× byte-identik (sha256: 4e32d1c764ed903944ba8854502a03b1a2d4da24f244b6f48b813d482798df9c) — rebuild v2, 5 Des 09:18 WIB
- [x] Revisi via edit (main.py + BRIEF.md direvisi lewat edit setelah tulis pertama)
- [ ] Kit check lolos (transcripts_present + transcripts_witnessed bila ada; thinking_reproduces ≥30%)
- [x] `git status` bersih, tanpa file kit ter-commit
- [x] BRIEF.md lengkap (semua seksi A–F terisi)
- [x] CANDIDATES.md ada
- [x] Masthead = jumlah TER-RENDER (news-image — hitung manual di gambar: 30 cerita unik; lead Bitcoin diulang 1x sebagai pembuka blok MARKETS)
- [x] Tidak ada secret di repo/bundle (API key, claim code, keypair)
