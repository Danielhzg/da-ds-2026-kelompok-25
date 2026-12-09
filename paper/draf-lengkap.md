> **Draf Lengkap Naskah Jurnal (Revisi Minggu 14 — Siap Uji Similarity & Konversi Template Word RESTI)**  
> **Jurnal Target:** *Jurnal RESTI (Rekayasa Sistem dan Teknologi Informasi)* — Terakreditasi SINTA 2 (IAII, e-ISSN `2580-0760`)  
> **Sumber Gabungan:** `paper/01_pendahuluan_metode_hasil.md` (Daniel Haganta Ginting), `paper/02_abstrak_pembahasan_kesimpulan.md` (Dame Sisri Rumapea), serta pembaruan eksperimen ablasi Minggu 13 (`models/metrics.json`, *single source of truth* dari `warehouse/cabai_medan.db`).

---

# Integrasi Data Warehouse Skema Bintang dan Model Ensemble Berbasis Perubahan Harga Harian untuk Analitik serta Prediksi Harga Cabai Merah Keriting di Kota Medan

*(Integration of Star-Schema Data Warehouse and Daily Price-Change Ensemble Models for Price Analytics and Forecasting of Curly Red Chili in Medan City)*

**Dame Sisri Rumapea¹, Daniel Haganta Ginting², Oppir Hutapea³**  
¹,²Program Studi S1 Sistem Informasi / Informatika, Institut Teknologi Del, Laguboti, Toba, Sumatera Utara, Indonesia  
³Dosen Pengampu Proyek Terintegrasi Data Analitik & Data Science, Institut Teknologi Del, Laguboti, Toba, Sumatera Utara, Indonesia

---

## Abstrak

Fluktuasi harga cabai merah keriting merupakan penyumbang utama inflasi kelompok *volatile foods* di Kota Medan akibat sifat komoditas yang mudah rusak, sensitivitas terhadap anomali curah hujan, serta rantai pasok empat tingkat. Penelitian ini mengembangkan sistem terintegrasi berbasis *Data Warehouse* skema bintang SQLite yang memadukan data harga harian Pusat Informasi Harga Pangan Strategis (PIHPS) Bank Indonesia lintas empat tingkat pasar (Produsen, Pedagang Besar, Pasar Tradisional, dan Pasar Modern) dengan data cuaca historis Open-Meteo periode 2019–2026, menghasilkan 6.352 observasi bersih. Lima pendekatan pemodelan berbasis target perubahan harga harian ($\Delta y_t$)—*Naive Persistence*, *Ridge Regression*, *Random Forest*, *XGBoost*, dan *LightGBM*—dievaluasi secara kronologis menggunakan *TimeSeriesSplit* lima lipatan bebas kebocoran data pada set latih (*n* = 1.286) dan diuji *out-of-time* pada data 2025–2026 (*n* = 282). *Random Forest* terpilih sebagai model produksi berdasarkan CV MAE terendah sebesar Rp2.298,16/kg (Test MAE Rp3.335,39/kg; MAPE 6,85%), sementara pada hari tenang akurasi mencapai MAE Rp1.289,10/kg (MAPE 3,36%). Eksperimen ablasi lanjutan dengan menambahkan fitur koreksi pasca-lonjakan (*mean-reversion*) menurunkan galat uji *LightGBM* dari MAE Rp3.322,42/kg menjadi Rp3.268,58/kg (MAPE 6,72%; $R^2 = 0{,}9122$). Seluruh analitik dan simulasi prediksi dioperasionalkan dalam aplikasi *dashboard* Streamlit multipage untuk mendukung pengendalian inflasi daerah.

**Kata Kunci:** cabai merah keriting, *data warehouse* skema bintang, *random forest*, *lightgbm*, prediksi perubahan harga, inflasi pangan

---

## Abstract

Price volatility of curly red chili is a major driver of *volatile foods* inflation in Medan City due to its perishable nature, sensitivity to rainfall anomalies, and a four-tier supply chain. This study builds an integrated decision-support system anchored on a SQLite star-schema Data Warehouse combining daily price records from Bank Indonesia's Strategic Food Price Information Center (PIHPS) across four market levels (Producer, Wholesaler, Traditional Market, and Modern Market) with Open-Meteo historical weather records from 2019 to 2026, yielding 6,352 clean observations. Five daily price-change ($\Delta y_t$) forecasting approaches—*Naive Persistence*, *Ridge Regression*, *Random Forest*, *XGBoost*, and *LightGBM*—are evaluated chronologically using five-fold *TimeSeriesSplit* without data leakage on the training set (*n* = 1,286) and tested out-of-time on 2025–2026 data (*n* = 282). *Random Forest* is selected as the primary model based on the lowest ML cross-validation MAE of IDR 2,298.16/kg (test MAE IDR 3,335.39/kg; MAPE 6.85%), reaching high precision on calm days (MAE IDR 1,289.10/kg; MAPE 3.36%). A follow-up ablation study incorporating post-spike mean-reversion features further reduces *LightGBM* out-of-time test error from IDR 3,322.42/kg to IDR 3,268.58/kg (MAPE 6.72%; $R^2 = 0.9122$). All supply-chain analytics and live forecasting modules are deployed in a multipage Streamlit dashboard to support regional inflation control.

**Keywords:** curly red chili, star-schema data warehouse, random forest, lightgbm, price-change forecasting, food inflation

---

## 1. Pendahuluan

Komoditas hortikultura strategis seperti cabai merah keriting merupakan salah satu penyumbang utama gejolak inflasi kelompok *volatile foods* (bahan makanan bergejolak) di Indonesia [1], [2]. Berbeda dengan komoditas pangan yang memiliki daya simpan panjang, cabai merah keriting bersifat mudah rusak (*perishable*), sensitif terhadap anomali curah hujan pada fase pembungaan hingga panen, serta memiliki struktur rantai pasok berlapis dari tingkat petani (produsen), pedagang besar, pasar tradisional, hingga pasar modern [2], [3]. Di Kota Medan sebagai salah satu pusat konsumsi utama di Sumatra Utara, data Pusat Informasi Harga Pangan Strategis (PIHPS) Nasional Bank Indonesia periode 2019–2026 mencatat rata-rata harga cabai merah keriting di Pasar Tradisional mencapai Rp37.853/kg (median Rp33.700/kg), dengan lonjakan bulanan tertinggi hingga **Rp85.267/kg pada Juli 2022** dan puncak harian mencapai **Rp109.500/kg** [4]. Ketidakstabilan tersebut berdampak langsung pada daya beli rumah tangga, margin pedagang pasar, serta efektivitas intervensi pasar oleh Tim Pengendalian Inflasi Daerah (TPID).

Sejumlah penelitian terdahulu telah mengkaji peramalan harga komoditas pertanian menggunakan pendekatan deret waktu statistik maupun *machine learning*. Metode klasik seperti regresi linear berpenalti (*Ridge Regression*) memberikan interpretabilitas koefisien yang baik dalam meredam multikolinearitas [5], namun sering kali kurang fleksibel menangkap interaksi non-linear antara guncangan pasokan, musiman hari besar keagamaan, dan kondisi cuaca. Sebaliknya, algoritma *ensemble* berbasis pohon keputusan—seperti *Random Forest* [6], *XGBoost* [7], dan *LightGBM* [8]—terbukti unggul pada data tabular multivariat untuk memodelkan hubungan non-linear serta interaksi fitur [9], [10]. Meskipun demikian, penerapan model *machine learning* pada peramalan harga pangan harian sering menghadapi tiga tantangan metodologis: (1) **kebocoran data (*data leakage*)** akibat pemakaian fitur hari-H atau pemisahan data acak (*random split*) yang melanggar urutan kronologis [11], (2) **kegagalan ekstrapolasi skala** ketika model berbasis pohon memprediksi harga absolut $y_t$ pada rezim lonjakan baru [12], dan (3) **terputusnya alur pemodelan dengan sistem pendukung keputusan** yang langsung dapat dimanfaatkan pemangku kepentingan di lapangan.

Berdasarkan celah penelitian (*research gap*) tersebut, studi ini membangun sistem terintegrasi dari hulu data hingga antarmuka prediksi dengan empat kontribusi utama:
1. **Integrasi Data Lintas Rantai Pasok & Cuaca Terkurasi:** Menggabungkan catatan harga harian 4 tingkat pasar Kota Medan (PIHPS-BI) dan variabel cuaca historis Kota Medan (Open-Meteo) [13] ke dalam *Data Warehouse* skema bintang SQLite (`1` tabel fakta, `3` tabel dimensi, `6.352` baris bersih).
2. **Formulasi Target Perubahan Harga Harian ($\Delta y_t$) Bebas Kebocoran Data:** Mengevaluasi *Naive Persistence*, *Ridge Regression* (10 fitur bebas multikolinearitas $\text{VIF} \le 9{,}61$), *Random Forest*, *XGBoost*, dan *LightGBM* (12 fitur konsensus) dengan pemisahan kronologis murni, `TimeSeriesSplit(n_splits=5)`, dan *out-of-fold target encoding* [14].
3. **Analitik Galat (*Error Analysis*) & Eksperimen Ablasi *Mean Reversion*:** Membedah 10 galat prediksi terbesar berdasarkan rezim cuaca dan hari besar keagamaan, lalu menindaklanjutinya dengan studi ablasi penambahan fitur koreksi pasca-lonjakan berbasis riwayat $\le t-1$.
4. **Aplikasi Web Terintegrasi Siap Pakai:** Mengoperasionalkan model dan analitik ke dalam *dashboard* Streamlit multipage yang terhubung langsung ke *Data Warehouse* serta diuji melalui lima skenario masukan operasional baru.

---

## 2. Metode Penelitian

Alur penelitian dirancang agar dapat direproduksi sepenuhnya (*reproducible*) dari tahap akuisisi data mentah hingga evaluasi model dan penyajian *dashboard* melalui repositori kode terstruktur.

### 2.1 Akuisisi, Pembersihan, dan Arsitektur *Data Warehouse*

Data harga harian diperoleh dari PIHPS Nasional Bank Indonesia (empat berkas tingkat pasar Kota Medan: *Produsen*, *Pedagang Besar*, *Pasar Tradisional*, dan *Pasar Modern*) [1] sebanyak 10.437 baris mentah (`20-10-2016` s.d. `21-10-2026`), yang diselaraskan menjadi periode irisan lengkap **31 Desember 2019 hingga 29 Januari 2026** (1.588 hari kerja Senin–Jumat $\times$ 4 tingkat pasar = **6.352 baris**). Sebanyak 4.085 baris di luar rentang irisan dibuang karena ketiadaan survei struktural di awal periode *Pasar Modern* dan akhir periode *Produsen*. Nilai kosong eksplisit berkode tanda strip `'-'` (sebanyak 1.970 sel atau 18,88% pada berkas mentah sebelum pemangkasan rentang, yang mayoritas bertepatan dengan hari libur nasional pengamatan) ditangani melalui *forward-fill* terbatas per pasar (total 92 sel atau **1,45%** pada periode irisan, termasuk koreksi 1 *spike error* salah ketik pada `2023-05-29` dari Rp30.200 ke Rp19.400, ditandai kolom `Is_Imputasi`), yang pada uji simulasi *masking* 5% mencatat MAE jauh lebih rendah (Rp1.469/kg) dibanding imputasi median (Rp12.010/kg) sekaligus bebas kebocoran masa depan dibanding interpolasi linear.

Data cuaca harian Kota Medan pada koordinat $3{,}55^\circ\text{ LU}, 98{,}68^\circ\text{ BT}$ (elevasi 28 m) diambil dari Open-Meteo Historical Weather API (2.402 baris kalender, 0 nilai kosong) [13], disertai penghapusan 1 kolom duplikat identik (`rain_sum` vs `precipitation_sum`). Ringkasan audit kualitas data disajikan pada Tabel 1. Seluruh data bersih dimuat otomatis oleh pipeline *Extract-Transform-Load* (`etl/run_etl.py`) sesuai prinsip pemodelan dimensional Kimball & Ross [16] dan teknik pembersihan ETL Kimball & Caserta [17] ke basis data SQLite `warehouse/cabai_medan.db` berarsitektur skema bintang: tabel fakta `fact_harga_harian` yang berelasi dengan dimensi `dim_tanggal`, `dim_pasar`, dan `dim_cuaca` (0 pelanggaran *foreign key*), serta diekspos melalui *SQL View* `v_harga_lengkap`.

**Tabel 1.** Ringkasan Audit Kualitas Data Sebelum dan Sesudah *Cleaning* serta Validasi *Warehouse*

| Indikator Kualitas | Sebelum *Cleaning* (Mentah) | Sesudah *Cleaning* & *Warehouse* | Tindakan Teknis |
|---|---:|---:|---|
| Jumlah baris harga | 10.437 baris | **6.352 baris** | Penyelarasan periode irisan 1.588 hari kerja $\times$ 4 pasar |
| Sel harga kosong (`'-'`) | 1.970 sel (18,88%) | **0 sel (0,00%)** | *Forward-fill* per pasar (92 sel ditandai `Is_Imputasi`) |
| Angka bertipe teks berkoma | 16.909 sel | **0 sel** | Normalisasi format ke tipe numerik `int64` |
| Kesalahan input (*spike*) | 1 kasus (`2023-05-29`) | **0 kasus** | Koreksi `30.200` $\to$ `19.400` dengan `Is_Imputasi = 1` |
| Pelanggaran *foreign key* & domain | — | **0 pelanggaran** | Lolos 9 aturan domain & `PRAGMA foreign_key_check` |

### 2.2 Rekayasa Fitur, Seleksi Fitur, dan Pencegahan *Data Leakage*

Dari data historis pada `v_harga_lengkap`, disusun 35 fitur kandidat dalam 10 kelompok (waktu siklik, lag harga per pasar $\le t-1$, rata-rata bergerak *rolling*, rasio/momentum, harga pasar hulu $t-1$, akumulasi curah hujan hingga $t-1$, kalender hari besar, interaksi musim hujan, serta *encoding* pasar). Kolom `Harga_Cabai_Merah_Agregat` dibuang sejak awal karena berkorelasi ekstrem dan identik pada $99{,}9\%$ baris Pasar Tradisional ($r = 0{,}9998$), yang akan memicu *data leakage*, sedangkan kolom *quasi-konstan* `Is_Imputasi` ($98{,}43\%$ bernilai `0`) juga dieliminasi. Untuk menjaga kausalitas, seluruh fitur lag dan cuaca hanya memanfaatkan informasi sampai hari $t-1$, sedangkan fitur kategorikal `TE_Pasar_Bulan` dihitung menggunakan *out-of-fold target encoding* dengan faktor *smoothing* $m = 20$ yang di-fit ulang di dalam setiap lipatan data latih [14].

Seleksi fitur menggunakan mekanisme pemungutan suara konsensus (*voting* $\ge 2$ dari empat metode: *Lasso*, *RFECV* [15], korelasi *Spearman*, dan *Mutual Information*), menghasilkan **12 fitur terpilih** untuk model berbasis pohon:
- **Sinyal harga internal pasar:** `Harga_Lag1`, `Harga_Lag5`, `Harga_Lag20`, `Harga_MA7`, `Harga_MA20`.
- **Sinyal rantai pasok hulu ($t-1$) & posisi pasar:** `Harga_Produsen_Lag1`, `Harga_PB_Lag1`, `Level_Rantai_Pasok`, `TE_Pasar_Bulan`.
- **Sinyal cuaca, musim & kalender permintaan:** `Interaksi_Lag1_x_MusimHujan`, `Akumulasi_Hujan_7H`, `Hari_Menuju_Idul_Fitri`.

Khusus untuk model linear (*Ridge Regression*), pemeriksaan *Variance Inflation Factor* (VIF) mendeteksi multikolinearitas ekstrem pada `Harga_MA7` ($\text{VIF} = 147{,}7$) dan `Harga_MA20` ($\text{VIF} = 35{,}6$). Kedua fitur rata-rata bergerak tersebut dieliminasi secara iteratif hingga tersisa **10 fitur linear** dengan nilai $\text{VIF} \le 9{,}61$.

### 2.3 Formulasi Target Perubahan Harian ($\Delta y_t$) & Validasi Kronologis

Pemodelan difokuskan pada tingkat eceran utama **Pasar Tradisional** (setelah membuang 20 hari kerja awal untuk inisialisasi lag, tersisa $N = 1.568$ hari pengamatan dari `2020-01-28` s.d. `2026-01-29`). Pembagian data dilakukan secara kronologis (*out-of-time split*) [11]:
- **Data Latih (*Train Set*):** `2020-01-28` s.d. `2024-12-31` ($n_{\text{train}} = 1.286$ hari).
- **Data Uji (*Out-of-Time Test Set*):** `2025-01-01` s.d. `2026-01-29` ($n_{\text{test}} = 282$ hari).

Agar algoritma berbasis pohon tidak gagal melakukan ekstrapolasi ketika harga menembus rentang historis maupun melebihi puncak latih, target prediksi diubah menjadi selisih harga harian $\Delta y_t = y_t - \text{Harga\_Lag1}$, lalu hasil prediksi direkonstruksi kembali ke satuan Rupiah melalui Persamaan (1) [12]:

$$\hat{y}_t = \text{Harga\_Lag1}_t + \widehat{\Delta y}_t$$

Penalaan hiperparameter (*RandomizedSearchCV* dengan `random_state=42`, `GridSearchCV` untuk *Ridge*) divalidasi di dalam *Train Set* menggunakan `TimeSeriesSplit(n_splits=5)` dengan fungsi objektif utama **Mean Absolute Error (MAE)** [11], [12]. Lima pendekatan dibandingkan secara adil pada set uji yang sama:
1. **Naive (Persistence):** Memprediksi $\widehat{\Delta y}_t = 0$ ($\hat{y}_t = \text{Harga\_Lag1}$).
2. **Ridge Regression (Baseline Linear):** Penalaan `alpha` terbaik $= 5000{,}0$ dengan `StandardScaler` pada 10 fitur bebas multikolinearitas [5].
3. **Random Forest:** 300 pohon (`criterion="absolute_error"`, `max_depth=8`, `min_samples_leaf=50`, `max_features=0.5`) [6].
4. **XGBoost:** 200 pohon (`objective="reg:pseudohubererror"`, `huber_slope=300.0`, `max_depth=2`, `learning_rate=0.015`, `min_child_weight=25`, `subsample=0.75`) [7].
5. **LightGBM:** 200 pohon (`objective="mae"`, `num_leaves=7`, `max_depth=4`, `learning_rate=0.025`, `min_child_samples=30`, `colsample_bytree=0.75`, `alpha=600.0`) [8].

Model produksi dipilih berdasarkan **CV MAE terendah** di antara model terlatih untuk menghindari pemilihan yang condong (*overfit*) terhadap set uji. Evaluasi akhir menggunakan metrik MAE, *Root Mean Squared Error* (RMSE), *Mean Absolute Percentage Error* (MAPE), dan Koefisien Determinasi ($R^2$).

### 2.4 Desain Eksperimen Ablasi Fitur Koreksi Pasca-Lonjakan (*Mean Reversion*)

Menindaklanjuti evaluasi fitur dan *Error Analysis* (yang menunjukkan fitur `Level_Rantai_Pasok` bernilai konstan pada Pasar Tradisional serta terjadinya galat negatif besar akibat pembalikan harga sehari setelah puncak), dirancang eksperimen ablasi terkontrol di dalam `models/train.py` menggunakan set hiperparameter teroptimasi yang sama:
1. **V0 (Baseline 12 Fitur):** Set fitur konsensus awal pada *Random Forest*.
2. **V1 (Drop Konstan 11 Fitur):** Menghapus `Level_Rantai_Pasok` yang berkontribusi `0,00%`.
3. **V2 (Mean-Reversion 14 Fitur):** Menguji penambahan tiga fitur berbasis riwayat $\le t-1$ (bebas *leakage*) untuk menangkap tekanan koreksi harga:
   - `Deviasi_Lag1_MA7` $= \text{Harga\_Lag1} - \text{Harga\_MA7}$ (mengukur seberapa jauh harga kemarin melampaui rata-rata mingguannya),
   - `Momentum_Lag1_Lag5` $= \text{Harga\_Lag1} - \text{Harga\_Lag5}$ (laju kenaikan/penurunan 5 hari terakhir), dan
   - `Spread_Trad_PB_Lag1` $= \text{Harga\_Lag1} - \text{Harga\_PB\_Lag1}$ (selisih margin eceran terhadap grosir kemarin).

Ketiga skema diuji menggunakan `TimeSeriesSplit(n_splits=5)` dengan *out-of-fold target encoding* serta diukur pada set uji *out-of-time* 2025–2026 ($n=282$) pada *Random Forest*, *LightGBM*, dan *XGBoost*.

---

## 3. Hasil Penelitian

### 3.1 Karakteristik Transmisi Harga Lintas Pasar & Dinamika Musiman

Analisis statistik atas `6.352` baris data bersih menunjukkan struktur harga bertingkat yang konsisten dari hulu ke hilir (uji *ANOVA* $F = 662{,}2$, *Kruskal-Wallis* bulanan $p = 1{,}83 \times 10^{-23}$). Harga median naik bertahap dari **Produsen** (`Rp22.000/kg`) ke **Pedagang Besar** (`Rp28.000/kg`), **Pasar Tradisional** (`Rp33.700/kg`, rasio $1{,}53\times$ harga produsen dan $1{,}21\times$ pedagang besar), dan **Pasar Modern** (`Rp45.950/kg`). Pasar Tradisional mencatat frekuensi perubahan harga harian tertinggi (**57,3%** hari kerja mengalami perubahan harga dan **553 hari** berubah $>5\%$), jauh melampaui Pedagang Besar (17,8%), Pasar Modern (13,0%), dan Produsen (4,6%), dengan korelasi paling kuat terhadap harga grosir *Pedagang Besar* satu hari sebelumnya ($\rho = 0{,}840$ hingga $0{,}89$).

Dari sisi faktor eksternal, persentase hari berharga tinggi lebih sering terjadi pada **musim hujan (September–Desember)** sebesar **32,4%** dibanding bulan lain sebesar **20,8%** ($\chi^2$, $p = 6{,}84 \times 10^{-24}$). Curah hujan kumulatif jendela 60 hari memiliki korelasi signifikan terhadap kenaikan harga dengan jeda $\pm 11$ minggu ($\rho = 0{,}200$, $p = 7{,}68 \times 10^{-16}$), selaras dengan siklus biologis pembungaan hingga panen tanaman cabai.

### 3.2 Perbandingan Kinerja Lima Model pada Validasi Silang & Set Uji (2025–2026)

Hasil eksperimen lengkap kelima pendekatan prediksi pada data latih (*TimeSeriesSplit* 5-fold) dan data uji masa depan (`2025-01-01` s.d. `2026-01-29`, $n=282$) disajikan pada Tabel 2 dan divisualisasikan pada Gambar 1 (`docs/figures/07_perbandingan_5_model.png`).

**Tabel 2.** Perbandingan Performa Model Prediksi Harga Cabai Merah Keriting (*Pasar Tradisional*)

| Model | Jml Fitur | CV MAE (Rp) | CV RMSE (Rp) | CV MAPE (%) | CV $R^2$ | Test MAE (Rp) | Test RMSE (Rp) | Test MAPE (%) | Test $R^2$ | Waktu Latih (s) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Naive (Persistence) | 10 | 2.297,01 | 4.680,30 | 5,62 | 0,9181 | 3.340,43 | 5.561,93 | 6,87 | 0,9091 | 0,02 |
| Ridge Regression (Baseline) | 10 | 2.329,81 | **4.662,23** | 5,75 | **0,9187** | 3.353,21 | **5.532,61** | 6,95 | **0,9101** | 0,25 |
| **Random Forest** *(Model Terpilih)* | 12 | **2.298,16** | 4.679,74 | **5,63** | 0,9181 | 3.335,39 | 5.558,99 | 6,85 | 0,9092 | 30,64 |
| XGBoost | 12 | 2.322,79 | 4.667,59 | 5,70 | 0,9185 | 3.325,29 | 5.541,36 | 6,82 | 0,9098 | 16,34 |
| LightGBM | 12 | 2.304,08 | 4.669,43 | 5,64 | 0,9185 | **3.322,42** | 5.535,51 | **6,78** | 0,9100 | 10,72 |

Berdasarkan kriteria seleksi objektif (CV MAE terendah di antara model ML tanpa menyentuh set uji), **Random Forest** dipilih sebagai model produksi utama (`best_model`) dengan CV MAE **Rp2.298,16/kg** (CV $R^2 = 0{,}9181$) serta mampu mengungguli tolok ukur *Naive Persistence* maupun *Ridge Regression* pada set uji 2025–2026 (Test MAE **Rp3.335,39/kg**, median galat absolut **Rp1.679,30/kg**, MAPE **6,85%**). Sementara itu, pada data uji, **LightGBM** meraih MAE dan MAPE terbaik (**Rp3.322,42/kg**; **6,78%**), dan **Ridge Regression** meraih RMSE terendah (**Rp5.532,61/kg**; $R^2 = 0{,}9101$).

### 3.3 *Feature Importance* & Segmentasi *Error Analysis* (282 Hari Uji)

Analisis kontribusi fitur model terpilih (*Random Forest*, Gambar 2: `docs/figures/07_top10_residual_dan_importance.png`) menempatkan **`Interaksi_Lag1_x_MusimHujan`** sebagai penyumbang dominan (**55,70%**), diikuti **`Akumulasi_Hujan_7H` (7,69%)**, **`Harga_Lag1` (6,98%)**, **`Hari_Menuju_Idul_Fitri` (6,43%)**, **`Harga_MA7` (6,10%)**, `Harga_Lag20` (4,63%), `Harga_Lag5` (4,31%), `Harga_MA20` (3,13%), `Harga_PB_Lag1` (2,79%), `Harga_Produsen_Lag1` (1,31%), `TE_Pasar_Bulan` (0,92%), sedangkan `Level_Rantai_Pasok` bernilai **0,00%** karena konstan pada sub-sampel Pasar Tradisional.

Distribusi galat pada set uji (Gambar 3: `docs/figures/07_diagnostik_prediksi_dan_residual.png`) bersifat simetris dan hampir tidak bias (rata-rata residual **+Rp0,32/kg**, median **Rp0,00/kg**; 131 hari *underpredict*, 126 hari *overpredict*, dan 25 hari tepat). Namun, pemilahan galat berdasarkan rezim (Gambar 4: `docs/figures/07_error_per_rezim_dan_bulan.png`) mengungkap perbedaan tajam:
- **Hari Tenang vs Hari Lonjakan Ekstrem:** Pada **212 hari tenang** ($|\Delta y_t| \le \text{Rp5.000/kg}$, 75,2% dari total hari uji), model mencapai akurasi sangat tinggi dengan MAE hanya **Rp1.289,10/kg (MAPE 3,36%)** (terbaik di Juli 2025 dengan MAE Rp842,81/kg dan Juni 2025 dengan MAE Rp875,92/kg). Sebaliknya, pada 70 hari lonjakan mendadak ($|\Delta y_t| > \text{Rp5.000/kg}$), MAE melonjak ke **Rp9.532,72/kg (MAPE 17,42%)**.
- **Musim Hujan (Sep–Des) vs Bulan Lain (Jan–Agu):** MAE selama musim hujan Sep–Des ($n=88$ hari, rata-rata harga Rp63.913,64/kg) mencapai **Rp5.995,07/kg (MAPE 9,49%)**, hampir tiga kali lipat lebih tinggi dibanding periode Jan–Agu ($n=194$ hari, rata-rata harga Rp36.279,90/kg) yang hanya mencatat MAE **Rp2.128,93/kg (MAPE 5,66%)**.

Penelusuran terhadap 10 residual absolut terbesar (lima besar disajikan pada Tabel 3) mengidentifikasi tiga akar penyebab utama: (1) guncangan pasokan hujan ekstrem Sep–Des 2025 saat `Akumulasi_Hujan_7H` menembus 111,6 mm hingga 368,5 mm, (2) koreksi tajam pasca-puncak (*mean reversion*) pada `2025-12-03`, `2025-12-08`, dan `2025-09-09`, serta (3) lonjakan permintaan H-5 Idul Fitri pada `2025-03-26`.

**Tabel 3.** Lima Besar Galat Absolut Terbesar Model *Random Forest* pada Set Uji 2025–2026

| Tanggal | Harga $t-1$ (Rp) | Aktual (Rp) | Prediksi (Rp) | Residual (Rp) | APE (%) | Hujan 7H (mm) | Klasifikasi Penyebab |
|---|---:|---:|---:|---:|---:|---:|---|
| 2025-10-20 | 69.600 | 93.300 | 69.436,7 | +23.863,3 | 25,58 | 131,2 | Guncangan pasokan hujan ekstrem |
| 2025-09-01 | 40.300 | 62.100 | 40.293,3 | +21.806,7 | 35,12 | 67,6 | Volatilitas awal musim hujan |
| 2025-11-26 | 51.100 | 72.700 | 50.933,7 | +21.766,3 | 29,94 | 189,9 | Guncangan pasokan hujan ekstrem |
| 2025-09-08 | 61.800 | 81.300 | 61.627,3 | +19.672,7 | 24,20 | 65,1 | Volatilitas awal musim hujan |
| 2025-12-03 | 81.200 | 62.200 | 81.033,7 | -18.833,7 | 30,28 | 267,1 | Koreksi tajam pasca-puncak |

### 3.4 Hasil Eksperimen Ablasi Fitur Koreksi Pasca-Lonjakan (*Mean Reversion*)

Hasil evaluasi enam konfigurasi ablasi dari *SQLite Warehouse* disajikan pada Tabel 4.

**Tabel 4.** Perbandingan Kinerja Eksperimen Ablasi M13 (*Drop* Fitur Konstan & Tambahan 3 Fitur *Mean-Reversion*)

| Eksperimen | Model | Jml Fitur | CV MAE (Rp) | CV RMSE (Rp) | Test MAE (Rp) | Test RMSE (Rp) | Test MAPE (%) | Test $R^2$ |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| `V0_Baseline_12f_RF` | Random Forest | 12 | **2.298,16** | 4.679,74 | 3.335,39 | 5.558,99 | 6,85 | 0,9092 |
| `V1_DropConst_11f_RF` | Random Forest | 11 | 2.298,66 | 4.679,86 | 3.335,85 | 5.558,69 | 6,85 | 0,9092 |
| `V2_MeanRev_14f_RF` | Random Forest | 14 | 2.298,76 | 4.680,00 | 3.336,50 | 5.558,83 | 6,86 | 0,9092 |
| `V1_DropConst_11f_LGB` | LightGBM | 11 | 2.304,08 | 4.669,43 | 3.322,42 | 5.535,51 | 6,78 | 0,9100 |
| `V2_MeanRev_14f_LGB` | **LightGBM** | 14 | 2.303,87 | 4.669,12 | **3.268,58** | **5.465,66** | **6,72** | **0,9122** |
| `V2_MeanRev_14f_XGB` | XGBoost | 14 | 2.320,94 | **4.667,19** | 3.321,32 | 5.535,41 | 6,81 | 0,9100 |

Terlihat bahwa menghapus `Level_Rantai_Pasok` (`V1`) pada *Random Forest* mempertahankan galat pada level hampir identik, sedangkan penambahan fitur *mean-reversion* (`V2`) pada *gradient boosting* meningkatkan akurasi secara nyata: pada **LightGBM**, CV MAE membaik tipis ke **Rp2.303,87/kg** sementara pada set uji masa depan 2025–2026 Test MAE turun **Rp53,84/kg** menjadi **Rp3.268,58/kg**, Test RMSE turun **Rp69,85/kg** menjadi **Rp5.465,66/kg**, MAPE turun menjadi **6,72%**, dan $R^2$ meningkat menjadi **0,9122**. Namun, mengikuti aturan pemilihan model bebas *leakage* berbasis CV MAE terendah di dalam data latih (*Random Forest* Rp2.298,16 vs *LightGBM* Rp2.303,87), *Random Forest* tetap dipertahankan sebagai model produksi utama sedangkan `V2_MeanRev_14f_LGB` dicatat sebagai kandidat pembaruan kuat.

### 3.5 Integrasi Sistem & Pengujian Lima Skenario Masukan Baru

Model produksi (`models/best_model.joblib` & `models/baseline_ridge.joblib`) diintegrasikan ke dalam halaman `app/pages/04_Prediksi_Harga.py` bersama tiga halaman analitik (`01_Ringkasan_KPI`, `02_Analisis_Mendalam`, dan `03_Storytelling`) dalam aplikasi Streamlit publik (`https://cabai-medan-k25.streamlit.app/`) yang membaca langsung `warehouse/cabai_medan.db`. Pengujian fungsional otomatis *AppTest* pada kelima halaman berjalan dengan **0 eksepsi**, dan uji lima skenario masukan baru (Pasar Normal, Musim Hujan Ekstrem `180 mm`, Lonjakan Harga Hulu `+25%`, Menjelang H-5 Idul Fitri, dan Panen Raya Juni) menghasilkan respons perubahan harga harian yang selaras secara domain ekonomi.

---

## 4. Pembahasan

### 4.1 Dinamika Transmisi Harga Hulu–Hilir Empat Tingkat Pasar Kota Medan

Integrasi 6.352 observasi bersih ke dalam model dimensional skema bintang (`1` tabel fakta dan `3` tabel dimensi sesuai prinsip Kimball & Ross [16] serta teknik pembersihan Kimball & Caserta [17]) memungkinkan penelusuran transmisi harga lintas empat simpul rantai pasok secara konsisten. Data historis menunjukkan eskalasi median harga yang tegas dari hulu ke hilir: **Produsen Rp22.000/kg $\to$ Pedagang Besar Rp28.000/kg $\to$ Pasar Tradisional Rp33.700/kg $\to$ Pasar Modern Rp45.950/kg** (ANOVA $F = 662{,}2$). Secara agregat, median harga Pasar Tradisional berada pada rasio **1,53$\times$** tingkat Produsen dan **1,21$\times$** tingkat Pedagang Besar.

Disparitas frekuensi penyesuaian harga harian memperlihatkan pola *asymmetric price transmission* [19]: Pasar Tradisional mencatat perubahan harga pada **57,3% hari kerja** (dengan 553 hari kerja berubah $>5\%$), jauh melampaui Pedagang Besar (17,8%), Pasar Modern (13,0%), dan Produsen (4,6%, di mana 70 dari 73 kali perubahan terjadi secara periodik pada tanggal 25–27 setiap bulan). Saat terjadi gangguan pasokan, harga eceran Pasar Tradisional langsung bereaksi harian dan melebarkan *markup* terhadap hulu, sedangkan penurunan pasca-puncak berlangsung lebih lambat atau memicu koreksi mendadak.

### 4.2 Interpretasi Dominasi Fitur Interaksi Momentum Harga dan Musim Hujan

Evaluasi kontribusi fitur pada model **Random Forest** menunjukkan bahwa dua fitur teratas menyumbang **63,39%** dari total bobot prediksi, yakni **`Interaksi_Lag1_x_MusimHujan` (55,70%)** dan **`Akumulasi_Hujan_7H` (7,69%)**, diikuti `Harga_Lag1` (6,98%), `Hari_Menuju_Idul_Fitri` (6,43%), dan `Harga_MA7` (6,10%). Dominasi fitur interaksi tersebut menegaskan bahwa dinamika perubahan harga harian cabai merah keriting bersifat *regime-dependent*: inersia harga harian sangat kuat (autokorelasi lag-1 $\rho = 0{,}961$), tetapi amplitudo gejolak hari berikutnya berubah tajam ketika harga tinggi bertemu periode musim hujan September–Desember (proporsi hari mahal **32,4%** dibanding **20,8%** pada bulan lain). Komponen hujan kumulatif 7 hari menangkap sinyal gangguan panen dan transportasi distribusi di lapangan.

### 4.3 Perbandingan Hasil dengan Studi Peramalan Komoditas Pangan Terdahulu

Pada set uji *out-of-time* 2025–2026 ($n = 282$), seluruh model *tree-based ensemble* (**LightGBM** Test MAE Rp3.322,42/kg, MAPE 6,78%; **XGBoost** Test MAE Rp3.325,29/kg, MAPE 6,82%; **Random Forest** Test MAE Rp3.335,39/kg, MAPE 6,85%) konsisten mengungguli *Naive Persistence* (Test MAE Rp3.340,43/kg, MAPE 6,87%) dan model linear **Ridge Regression** (Test MAE Rp3.353,21/kg, MAPE 6,95%). Keunggulan metode *ensemble* berbasis pohon atas model linear pada data tabular multivariat sejalan dengan temuan komparatif Shwartz-Ziv & Armon [9] serta Grinsztajn et al. [10].

Secara khusus, studi Rahmah et al. [20] dan Afandi & Supriyanto [21] pada *Jurnal RESTI* memperlihatkan keandalan *Random Forest* dan *boosting* ketika memadukan deret waktu dengan variabel cuaca. Sementara itu, Lestari et al. [22], Riando & Afiyati [23], serta Erissafilla & Sulistyono [24] melaporkan capaian MAPE pada rentang 5–10% untuk peramalan harga cabai dan komoditas hortikultura menggunakan *Random Forest* dan *gradient boosting*. Formulasi target perubahan harga harian ($\Delta y_t$) yang diintegrasikan kembali melalui $\hat{y}_t = \text{Harga\_Lag1} + \widehat{\Delta y}_t$ menjaga galat uji di bawah ambang MAPE 7% tanpa kegagalan ekstrapolasi harga absolut saat lonjakan ekstrem.

### 4.4 Bedah Akar Masalah Galat Besar & Implikasi Temuan Ablasi M13

Segmentasi galat memperlihatkan ketajaman **Random Forest** pada **hari tenang** ($|\Delta y_t| \le \text{Rp5.000}$, $n = 212$) dengan **MAE Rp1.289,10/kg (MAPE 3,36%)** serta periode **Januari–Agustus** ($n = 194$) dengan **MAE Rp2.128,93/kg (MAPE 5,66%)**. Sebaliknya, pada **musim hujan puncak September–Desember** ($n = 88$), galat meningkat menjadi **MAE Rp5.995,07/kg (MAPE 9,49%)** akibat tiga akar masalah: (1) hujan ekstrem >111 mm dalam 7 hari yang memicu lonjakan satu hari hingga >Rp20.000/kg, (2) pembalikan tajam pasca-puncak (*mean reversion*) pada `2025-12-03`, `2025-12-08`, dan `2025-09-09`, serta (3) anomali lonjakan H-5 Idul Fitri 2025 (`2025-03-26`, `+Rp18.501,8`) ketika tren harga menjelang Lebaran berbalik dari pola penurunan historis 2020–2024 (-28,7% menjadi +7,6%).

Hasil eksperimen ablasi Minggu 13 (Tabel 4) membuktikan secara empiris bahwa penyisipan sinyal *mean-reversion* (`Deviasi_Lag1_MA7`, `Momentum_Lag1_Lag5`, dan `Spread_Trad_PB_Lag1`) efektif membantu algoritma *gradient boosting* seperti **LightGBM** membaca kondisi jenuh beli (*overbought*) setelah lonjakan ekstrem—memangkas Test MAE sebesar **Rp53,84/kg** (`3.322,42` $\to$ `3.268,58`) dan Test RMSE sebesar **Rp69,85/kg** (`5.535,51` $\to$ `5.465,66`) tanpa melanggar aturan kausalitas $\le t-1$. Sebaliknya, pada *Random Forest* dengan daun besar (`min_samples_leaf=50`), pembagian pohon yang lebih kasar belum memanfaatkan fitur deviasi kontinyu seoptimal pemisahan residu berurutan pada *LightGBM*.

### 4.5 Implikasi Kebijakan Peringatan Dini bagi TPID, Pedagang, dan Konsumen

Mengikuti prinsip transparansi *Model Cards* [18] dan kerangka ketahanan pasokan hortikultura [25], hasil analitik dan prediksi diterjemahkan menjadi rekomendasi operasional:
- **TPID & Dinas Ketahanan Pangan Kota Medan:** Mengaktifkan protokol operasi pasar dan pasokan antar-daerah secara proaktif setiap kali `Akumulasi_Hujan_7H > 100 mm` muncul pada periode September–Desember, menyiapkan stok *buffer* minimal H-14 menjelang Idul Fitri, serta melakukan audit distribusi bila rasio harga Pasar Tradisional terhadap Produsen melampaui **1,80$\times$**.
- **Pedagang Besar & Pedagang Eceran:** Memanfaatkan simulasi halaman `04_Prediksi_Harga.py` untuk perencanaan stok H+1, mendiversifikasi sumber pasokan antar-kabupaten saat curah hujan tinggi, dan mewaspadai risiko koreksi tajam (*mean reversion*) ketika harga eceran menembus >Rp70.000/kg.
- **Konsumen Rumah Tangga:** Memanfaatkan periode panen melimpah Mei–Juli (median terendah pada **Juni Rp22.900/kg**) untuk pembelian atau pengolahan cabai awet, serta memantau perbandingan stabilitas harga di Pasar Modern saat Pasar Tradisional bergejolak.

---

## 5. Kesimpulan dan Saran Pengembangan

### 5.1 Kesimpulan

1. **Data Warehouse & Pipeline ETL Terotomatisasi:** Pipeline `etl/run_etl.py` mengintegrasikan data harga PIHPS Bank Indonesia dan cuaca Open-Meteo ke dalam skema bintang SQLite `warehouse/cabai_medan.db` berisi `6.352` baris bersih (`1` fakta, `3` dimensi, `1` *view* `v_harga_lengkap`) dengan integritas referensial 100%.
2. **Pemodelan Bebas Kebocoran Data & Ablasi *Mean Reversion*:** Formulasi target perubahan harga harian ($\Delta y_t$) yang dievaluasi dengan `TimeSeriesSplit(n_splits=5)` menempatkan **Random Forest** sebagai model produksi terbaik via CV MAE (**Rp2.298,16/kg**; Test MAE **Rp3.335,39/kg**, MAPE **6,85%**, hari tenang MAE **Rp1.289,10/kg** / MAPE **3,36%**). Eksperimen ablasi dengan fitur *mean-reversion* lebih lanjut meningkatkan kinerja uji **LightGBM** hingga **Test MAE Rp3.268,58/kg (MAPE 6,72%, $R^2 = 0{,}9122$)**.
3. **Dashboard Interaktif & Sistem Pendukung Keputusan:** Aplikasi Streamlit multipage (`app.py`, `01_Ringkasan_KPI`, `02_Analisis_Mendalam`, `03_Storytelling`, dan `04_Prediksi_Harga`) menyajikan analitik transmisi harga, diagnostik galat, dan simulasi input baru secara langsung dari *Data Warehouse*.

### 5.2 Saran Pengembangan

1. **Integrasi Data Eksogen Sentra Produksi:** Menambahkan data curah hujan, luas tanam, dan perkiraan panen dari daerah pemasok utama (Kabupaten Karo, Simalungun, dan Aceh) serta prakiraan cuaca prospektif (+72 jam) untuk menekan galat pada guncangan hujan ekstrem September–Desember.
2. **Prediksi Multi-Horizon & Interval Ketidakpastian:** Mengembangkan prediksi horizon 3–7 hari ke depan dengan interval kepercayaan (*quantile regression* pada LightGBM) guna mendukung perencanaan logistik mingguan pedagang dan TPID.
3. **Otomasi Pembaruan & Pemantauan *Drift*:** Menghubungkan `etl/run_etl.py` ke penjadwal berkala serta menerapkan pemantauan pergeseran galat (*concept drift*) setiap kuartal sebelum pelatihan ulang model.

---

## Ucapan Terima Kasih

Penulis menyampaikan terima kasih kepada Program Studi dan Dosen Pengampu mata kuliah Proyek Terintegrasi Data Analitik & Data Science di Institut Teknologi Del atas bimbingan metodologis selama pengembangan *Data Warehouse*, pemodelan prediktif, serta penulisan naskah ilmiah ini.

---

## Pernyataan Ketersediaan Data & Etika Penggunaan AI

- **Ketersediaan Data & Kode:** Data harga pangan publik bersumber dari PIHPS Nasional Bank Indonesia (`https://www.bi.go.id/hargapangan`) dan data meteorologi historis bersumber dari Open-Meteo (`https://open-meteo.com`, lisensi CC BY 4.0). Seluruh skrip ETL, DDL *warehouse*, *notebook* eksperimen, *model card*, dan kode aplikasi Streamlit tersedia pada repositori `da-ds-2026-kelompok-25`.
- **Etika Penggunaan AI:** Perangkat bantu AI generatif digunakan secara terbatas untuk membantu penyusunan kerangka teks, verifikasi konsistensi sitasi, dan penulisan kode pembantu antarmuka; seluruh rancangan metodologi, eksekusi eksperimen, validasi statistik, interpretasi hasil, serta pertanggungjawaban ilmiah sepenuhnya dilakukan dan diverifikasi oleh tim penulis.

---

## Daftar Pustaka

- [1] Bank Indonesia, *Pusat Informasi Harga Pangan Strategis (PIHPS) Nasional: Metodologi dan Data Harga Pangan Harian*, Jakarta: Bank Indonesia, 2025. [Daring]. Tersedia: https://www.bi.go.id/hargapangan
- [2] Badan Pusat Statistik (BPS), *Statistik Hortikultura Indonesia & Tinjauan Inflasi Kelompok Volatile Foods*, Jakarta: BPS RI, 2024.
- [3] Food and Agriculture Organization (FAO), *Agricultural Commodity Price Volatility and Early Warning Market Information Systems*, Rome: FAO, 2023.
- [4] Kelompok 25 IT Del, *Dataset Terintegrasi Harga Cabai Merah Keriting PIHPS-BI Kota Medan dan Cuaca Open-Meteo (2019–2026)*, Repositori `da-ds-2026-kelompok-25`, 2026.
- [5] A. E. Hoerl and R. W. Kennard, "Ridge Regression: Biased Estimation for Nonorthogonal Problems," *Technometrics*, vol. 12, no. 1, pp. 55–67, 1970.
- [6] L. Breiman, "Random Forests," *Machine Learning*, vol. 45, no. 1, pp. 5–32, 2001.
- [7] T. Chen and C. Guestrin, "XGBoost: A Scalable Tree Boosting System," in *Proc. 22nd ACM SIGKDD Int. Conf. Knowledge Discovery and Data Mining*, San Francisco, CA, USA, 2016, pp. 785–794.
- [8] G. Ke et al., "LightGBM: A Highly Efficient Gradient Boosting Decision Tree," in *Advances in Neural Information Processing Systems (NeurIPS)*, vol. 30, 2017, pp. 3146–3154.
- [9] R. Shwartz-Ziv and A. Armon, "Tabular Data: Deep Learning Is Not All You Need," *Information Fusion*, vol. 81, pp. 84–90, 2022.
- [10] L. Grinsztajn, E. Oyallon, and G. Varoquaux, "Why Do Tree-Based Models Still Outperform Deep Learning on Typical Tabular Data?," in *NeurIPS Datasets and Benchmarks Track*, 2022.
- [11] L. J. Tashman, "Out-of-Sample Tests of Forecasting Accuracy: An Analysis and Review," *International Journal of Forecasting*, vol. 16, no. 4, pp. 437–450, 2000.
- [12] R. J. Hyndman and G. Athanasopoulos, *Forecasting: Principles and Practice*, 3rd ed. Melbourne, Australia: OTexts, 2021.
- [13] P. Zippenfenig, "Open-Meteo.com Weather API," Zenodo, 2023. [Daring]. Tersedia: https://open-meteo.com (Lisensi CC BY 4.0).
- [14] D. Micci-Barreca, "A Preprocessing Scheme for High-Cardinality Categorical Attributes in Classification and Prediction Problems," *ACM SIGKDD Explorations Newsletter*, vol. 3, no. 1, pp. 27–32, 2001.
- [15] I. Guyon, J. Weston, S. Barnhill, and V. Vapnik, "Gene Selection for Cancer Classification Using Support Vector Machines," *Machine Learning*, vol. 46, pp. 389–422, 2002.
- [16] R. Kimball and M. Ross, *The Data Warehouse Toolkit: The Definitive Guide to Dimensional Modeling*, 3rd ed. Indianapolis, IN, USA: John Wiley & Sons, 2013.
- [17] R. Kimball and J. Caserta, *The Data Warehouse ETL Toolkit: Practical Techniques for Extracting, Cleaning, Conforming, and Delivering Data*. Indianapolis, IN, USA: Wiley Publishing, 2004.
- [18] M. Mitchell et al., "Model Cards for Model Reporting," in *Proc. Conf. Fairness, Accountability, and Transparency (FAT\*)*, Atlanta, GA, USA, 2019, pp. 220–229.
- [19] J. Meyer and S. von Cramon-Taubadel, "Asymmetric Price Transmission: A Survey," *Journal of Agricultural Economics*, vol. 55, no. 3, pp. 581–611, 2004.
- [20] N. D. A. Rahmah, B. Handoko, and A. A. Pravitasari, "Machine Learning Methods for Forecasting Intermittent Tin Ore Production," *Jurnal RESTI (Rekayasa Sistem dan Teknologi Informasi)*, vol. 8, no. 5, 2024. [Daring]. Tersedia: https://jurnal.iaii.or.id/index.php/RESTI/article/view/6462
- [21] A. Afandi and A. Supriyanto, "Thermal Comfort Projection on Northern Coast of Central Java Using Machine Learning," *Jurnal RESTI (Rekayasa Sistem dan Teknologi Informasi)*, vol. 9, no. 4, 2025. [Daring]. Tersedia: https://jurnal.iaii.or.id/index.php/RESTI
- [22] D. R. Lestari, E. A. S. Bangun, F. L. Gaol, and T. Matsuo, "Machine Learning-Based Forecasting of Agricultural Commodity Prices Using Ensemble Models," *Journal of Human, Earth, and Future*, 2025.
- [23] D. Riando and A. Afiyati, "Implementation of XGBoost Algorithm to Predict the Selling Price of Cayenne Peppers in DKI Jakarta," *Eduvest – Journal of Universal Studies*, 2024.
- [24] M. A. Erissafilla and M. Y. Sulistyono, "Data-Driven Model for Predicting Essential Commodity Demand: A Comparative Study of Weekend–Weekday Patterns in Chili Commodities Using Decision Tree and Random Forest Regression," *Journal of Applied Informatics and Computing*, 2026.
- [25] Kementerian Pertanian Republik Indonesia, *Outlook Komoditas Pertanian Subsektor Hortikultura: Cabai Merah*, Jakarta: Pusat Data dan Sistem Informasi Pertanian (Pusdatin) Kementan RI, 2024.
