# Laporan Akhir Proyek — Bagian Data Science: Rekayasa Fitur, Pemodelan Prediktif, Evaluasi, & Modul Simulasi

**Penyusun:** Daniel Haganta Ginting (NIM 41426090 — Project Manager & Lead Data Science / DASI)  
**Institusi:** Institut Teknologi Del — Proyek Terintegrasi Data Analitik & Data Science (2026)  
**Aplikasi Live:** `https://cabai-medan-k25.streamlit.app/`  
**Repositori:** `Danielhzg/da-ds-2026-kelompok-25`

---

## 1. Ringkasan Eksekutif Kontribusi Data Science & Manajemen Proyek

Lapisan Data Science (DASI) bertanggung jawab membangun alur pemodelan prediktif harga harian **Cabai Merah Keriting di Pasar Tradisional Kota Medan** yang bebas kebocoran data (*data leakage*), tervalidasi kronologis, transparan terhadap galat per rezim, dan terintegrasi langsung ke antarmuka web berbasis *Data Warehouse* SQLite (`warehouse/cabai_medan.db`).

Capaian utama lapisan Data Science & Manajemen Proyek meliputi:
1. **Pipeline Pemodelan Reproducible (`notebooks/06–07`, `models/train.py`):** Evaluasi lima pendekatan prediksi perubahan harga harian ($\Delta y_t$) dari *SQLite View* `v_harga_lengkap` (*Naive Persistence*, *Ridge Regression*, *Random Forest*, *XGBoost*, dan *LightGBM*) dengan `TimeSeriesSplit(n_splits=5)` dan *out-of-fold target encoding*.
2. **Pemilihan Model Produksi & Eksperimen Ablasi M13 (`models/`):** **Random Forest** (12 fitur) terpilih sebagai model produksi (`best_model.joblib`) berdasarkan **CV MAE terendah sebesar Rp2.298,16/kg** (Test MAE **Rp3.335,39/kg**, MAPE **6,85%**, $R^2 = 0{,}9092$; hari tenang MAE **Rp1.289,10/kg**, MAPE **3,36%**). Eksperimen ablasi Minggu 13 menambahkan 3 fitur *mean-reversion* bebas *leakage* yang menurunkan galat uji **LightGBM** menjadi **Test MAE Rp3.268,58/kg (MAPE 6,72%, $R^2 = 0{,}9122$)**.
3. **Modul Prediksi Interaktif & Uji Skenario (`app/pages/04_Prediksi_Harga.py`):** Antarmuka 4 tab (Simulasi Input Baru, Uji Terstruktur 5 Skenario Operasional, Perbandingan 5 Model + Tabel Ablasi M13, serta Diagnostik & 10 Residual Terbesar) dengan hasil `AppTest` **0 eksepsi**.
4. **Kontribusi Lintas Lapisan DA & Manajemen Proyek:** Penyusunan kamus data terpadu lintas lapisan DA (`docs/data-dictionary.md`), konsolidasi naskah Jurnal RESTI SINTA 2 (`paper/draf-lengkap.md`), pra-audit orisinalitas (`paper/laporan-similarity.md`), pernyataan etika penggunaan AI (`docs/pernyataan-ai.md`), serta pengelolaan laporan mingguan `reports/weekly/minggu-05.md` s.d. `minggu-14.md`.

---

## 2. Arsitektur Pipeline Pemodelan & Pencegahan *Data Leakage*

### 2.1 Alur Pemodelan *End-to-End*

```mermaid
flowchart LR
    A["SQLite Warehouse<br/>v_harga_lengkap (6.352 × 31)"] --> B["Filter Pasar Tradisional<br/>& Inisialisasi Lag (N = 1.568)"]
    B --> C["Split Kronologis<br/>Train 1.286 · Test 282"]
    C --> D["Seleksi Fitur Konsensus<br/>12 Fitur Pohon · 10 Linear (VIF<=9,61)"]
    D --> E["TimeSeriesSplit 5-Fold<br/>Out-of-Fold TE_Pasar_Bulan"]
    E --> F["Target Delta Harian (dy_t)<br/>y_hat = Lag1 + dy_hat"]
    F --> G["best_model.joblib (RF)<br/>& baseline_ridge.joblib"]
    G --> H["Halaman Prediksi Live<br/>app/pages/04_Prediksi_Harga.py"]
```

### 2.2 Empat Mekanisme Pencegahan *Data Leakage*

| No | Mekanisme Teknis | Implementasi pada Pipeline | Masalah yang Dicegah |
|---:|---|---|---|
| 1 | **Eliminasi Fitur Target-Proksi** | Membuang `Harga_Cabai_Merah_Agregat` ($r = 0{,}9998$, identik pada $99{,}9\%$ baris Pasar Tradisional) dan kolom *quasi-konstan* `Is_Imputasi` ($98{,}43\%$ bernilai `0`) | Skor akurasi artifisial akibat membocorkan harga hari-$t$ ke fitur |
| 2 | **Kausalitas Fitur Lag & Cuaca ($\le t-1$)** | Seluruh `Harga_Lag1/5/20`, `Harga_MA7/20`, `Harga_Produsen_Lag1`, `Harga_PB_Lag1`, dan `Akumulasi_Hujan_7H` dihitung menggunakan `.shift(1)` sebelum agregasi *rolling* | Pemakaian informasi masa depan atau observasi hari-$t$ yang belum rilis saat prediksi |
| 3 | **Pemisahan Kronologis (*Out-of-Time Split*)** | **Train Set:** `2020-01-28` s.d. `2024-12-31` ($n=1.286$); **Test Set:** `2025-01-01` s.d. `2026-01-29` ($n=282$), tanpa pengacakan baris | Kebocoran autokorelasi deret waktu akibat *random split* |
| 4 | **Out-of-Fold *Target Encoding*** | Fungsi `apply_smoothed_te(..., smoothing=20)` menghitung `TE_Pasar_Bulan` murni dari bagian latih di setiap lipatan `TimeSeriesSplit(n_splits=5)` | Kebocoran distribusi target dari lipatan validasi maupun data uji |

---

## 3. Formulasi Target Perubahan Harian ($\Delta y_t$) & Konfigurasi 5 Model

Model berbasis pohon keputusan tidak mampu mengekstrapolasi angka di luar rentang target pada data latih apabila memprediksi harga absolut $y_t$ saat harga menembus puncak baru. Untuk mengatasi kendala tersebut, seluruh model mempelajari **selisih perubahan harga harian** $\Delta y_t = y_t - \text{Harga\_Lag1}_t$, lalu hasilnya direkonstruksi kembali ke satuan Rupiah:

$$\hat{y}_t = \text{Harga\_Lag1}_t + \widehat{\Delta y}_t$$

Penalaan hiperparameter dijalankan dengan `RandomizedSearchCV` / `GridSearchCV` (`random_state=42`, objektif `neg_mean_absolute_error`) di dalam `TimeSeriesSplit(n_splits=5)`:

| Kandidat Model | Fitur | Konfigurasi / Hiperparameter Terbaik (`models/metrics.json`) |
|---|---|---|
| **Naive (Persistence)** | 10 | Acuan baseline tanpa pelatihan ($\widehat{\Delta y}_t = 0 \implies \hat{y}_t = \text{Harga\_Lag1}_t$) |
| **Ridge Regression (Baseline)** | 10 | `StandardScaler` + `Ridge(alpha=5000.0)` pada 10 fitur bebas multikolinearitas ($\text{VIF} \le 9{,}61$; `Harga_MA7` & `Harga_MA20` dibuang) |
| **Random Forest** *(Terpilih)* | 12 | `criterion="absolute_error"`, `n_estimators=300`, `max_depth=8`, `min_samples_leaf=50`, `max_features=0.5` |
| **XGBoost** | 12 | `objective="reg:pseudohubererror"`, `huber_slope=300.0`, `n_estimators=200`, `max_depth=2`, `learning_rate=0.015`, `min_child_weight=25`, `subsample=0.75`, `colsample_bytree=1.0` |
| **LightGBM** | 12 | `objective="mae"`, `n_estimators=200`, `num_leaves=7`, `max_depth=4`, `learning_rate=0.025`, `min_child_samples=30`, `subsample=1.0`, `subsample_freq=1`, `colsample_bytree=0.75`, `alpha=600.0` |

---

## 4. Hasil Evaluasi Komparatif 5 Model & Eksperimen Ablasi M13

### 4.1 Perbandingan Kinerja 5 Kandidat Model (*Cross-Validation* & *Out-of-Time Test*)

Seluruh angka berikut diambil langsung dari `models/metrics.json` setelah pelatihan ulang dari `SQLite Warehouse (warehouse/cabai_medan.db)`:

| Model | Fitur | CV MAE (Rp) | CV RMSE (Rp) | CV MAPE (%) | CV $R^2$ | Test MAE (Rp) | Test RMSE (Rp) | Test MAPE (%) | Test $R^2$ | Waktu Latih (s) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **Naive (Persistence)** | 10 | 2.297,01 | 4.680,30 | 5,6225 | 0,91809 | 3.340,43 | 5.561,93 | 6,8655 | 0,90911 | 0,02 |
| **Ridge Regression (Baseline)** | 10 | 2.329,81 | **4.662,23** | 5,7485 | **0,91872** | 3.353,21 | **5.532,61** | 6,9491 | **0,91006** | 0,25 |
| **Random Forest** *(`best_model`)* | 12 | **2.298,16** | 4.679,74 | **5,6259** | 0,91811 | 3.335,39 | 5.558,99 | 6,8519 | 0,90920 | 30,64 |
| **XGBoost** | 12 | 2.322,79 | 4.667,59 | 5,7007 | 0,91854 | 3.325,29 | 5.541,36 | 6,8157 | 0,90978 | 16,34 |
| **LightGBM** | 12 | 2.304,08 | 4.669,43 | 5,6415 | 0,91847 | **3.322,42** | 5.535,51 | **6,7802** | 0,90997 | 10,72 |

**Justifikasi Pemilihan Model:** Seleksi `best_model` dikunci secara ketat pada **CV MAE terendah di antara model ML pada data latih** agar pemilihan model tidak *overfit* terhadap data uji. **Random Forest** meraih CV MAE terendah (`Rp2.298,16/kg`) sekaligus mengungguli *Naive Persistence* (`Rp3.340,43`) dan *Ridge Regression* (`Rp3.353,21`) pada data uji 2025–2026 (`Test MAE Rp3.335,39`, median galat absolut `Rp1.679,30`).

### 4.2 Studi Ablasi Minggu ke-13 (`eksperimen_ablasi_m13`)

Menindaklanjuti temuan *Error Analysis* (fitur `Level_Rantai_Pasok` bernilai konstan `= 3` pada Pasar Tradisional serta terjadinya galat negatif besar pasca-puncak harga), ditambahkan fungsi `run_ablation_m13()` di `models/train.py` untuk menguji penghapusan fitur konstan (`11f`) serta penambahan 3 fitur *mean-reversion* berbasis riwayat $\le \text{H-1}$ (`Deviasi_Lag1_MA7`, `Momentum_Lag1_Lag5`, `Spread_Trad_PB_Lag1`):

| Eksperimen | Model | Fitur | CV MAE (Rp) | CV RMSE (Rp) | Test MAE (Rp) | Test RMSE (Rp) | Test MAPE (%) | Test $R^2$ |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| `V0_Baseline_12f_RF` | Random Forest | 12 | **2.298,16** | 4.679,74 | 3.335,39 | 5.558,99 | 6,8519 | 0,90920 |
| `V1_DropConst_11f_RF` | Random Forest | 11 | 2.298,66 | 4.679,86 | 3.335,85 | 5.558,69 | 6,8535 | 0,90921 |
| `V2_MeanRev_14f_RF` | Random Forest | 14 | 2.298,76 | 4.680,00 | 3.336,50 | 5.558,83 | 6,8554 | 0,90921 |
| `V1_DropConst_11f_LGB` | LightGBM | 11 | 2.304,08 | 4.669,43 | 3.322,42 | 5.535,51 | 6,7802 | 0,90997 |
| `V2_MeanRev_14f_LGB` | **LightGBM** | 14 | 2.303,87 | 4.669,12 | **3.268,58** | **5.465,66** | **6,7230** | **0,91222** |
| `V2_MeanRev_14f_XGB` | XGBoost | 14 | 2.320,94 | **4.667,19** | 3.321,32 | 5.535,41 | 6,8088 | 0,90997 |

**Temuan Kunci:** Fitur *mean-reversion* menurunkan Test MAE **LightGBM** sebesar **Rp53,84/kg** dan Test RMSE sebesar **Rp69,85/kg** (`MAPE 6,72%`, `$R^2 = 0,91222$`), membuktikan manfaat sinyal koreksi harga pasca-lonjakan tanpa mengubah keputusan seleksi produksi yang berpatokan pada CV MAE terendah (`Random Forest`).

---

## 5. *Feature Importance* & Segmentasi *Error Analysis*

Empat gambar diagnostik resmi tersimpan di folder `docs/figures/` dari eksekusi `notebooks/07_evaluasi_dan_error_analysis.ipynb`:
- `docs/figures/07_perbandingan_5_model.png` — Perbandingan CV vs Test MAE dan RMSE lima model.
- `docs/figures/07_top10_residual_dan_importance.png` — Peringkat kontribusi fitur dan 10 residual terbesar.
- `docs/figures/07_diagnostik_prediksi_dan_residual.png` — Deret waktu Aktual vs Prediksi, sebaran *Actual vs Predicted*, dan residual kronologis.
- `docs/figures/07_error_per_rezim_dan_bulan.png` — Segmentasi galat per rezim volatilitas dan bulan uji.

Ringkasan temuan utama pada set uji 2025–2026 ($n = 282$ hari):
1. **Dominasi Kontribusi Fitur (*Random Forest*):** `Interaksi_Lag1_x_MusimHujan` (**55,70%**), `Akumulasi_Hujan_7H` (**7,69%**), `Harga_Lag1` (**6,98%**), `Hari_Menuju_Idul_Fitri` (**6,43%**), `Harga_MA7` (**6,10%**), disusul lag menengah dan harga hulu, sementara `Level_Rantai_Pasok` bernilai `0,00%`.
2. **Hari Tenang vs Hari Lonjakan:** Pada **212 hari tenang** ($|\Delta y_t| \le \text{Rp5.000/kg}$, 75,2% hari uji), model mencapai **MAE Rp1.289,10/kg (MAPE 3,36%)**; sedangkan pada **70 hari lonjakan** ($|\Delta y_t| > \text{Rp5.000/kg}$), MAE meningkat menjadi **Rp9.532,72/kg (MAPE 17,42%)**.
3. **Musim Hujan (Sep–Des) vs Bulan Lain (Jan–Agu):** Periode Sep–Des ($n = 88$, rata-rata Rp63.913,64/kg) mencatat **MAE Rp5.995,07/kg (MAPE 9,49%)**, dibanding Jan–Agu ($n = 194$, rata-rata Rp36.279,90/kg) dengan **MAE Rp2.128,93/kg (MAPE 5,66%)**.
4. **Tiga Akar Masalah 10 Residual Terbesar:** (a) Guncangan pasokan hujan ekstrem (`Akumulasi_Hujan_7H` 111,6–368,5 mm pada `2025-10-20` `+Rp23.863,3`, `2025-11-26` `+Rp21.766,3`, `2025-12-01` `+Rp17.566,3`), (b) pembalikan tajam pasca-puncak pada `2025-12-03` (`-Rp18.833,7`), `2025-12-08` (`-Rp18.733,7`), dan `2025-09-09` (`-Rp16.619,0`), serta (c) lonjakan mendadak H-5 Idul Fitri pada `2025-03-26` (`+Rp18.501,8`).

---

## 6. Integrasi Modul Prediksi (`04_Prediksi_Harga.py`) & Kontribusi Lintas Lapisan DA

1. **Empat Tab pada `app/pages/04_Prediksi_Harga.py`:**
   - **Tab 1 — Simulasi Prediksi Input Baru:** Form masukan parameter harga H-1/H-5/H-20, MA7/MA20, harga Produsen & Pedagang Besar, curah hujan 7 hari, serta tanggal target yang otomatis menghitung 12 fitur dan menampilkan prediksi `Random Forest`, pembanding `Ridge Regression` & `Naive`, sinyal pergerakan, serta rentang wajar ($\pm$ Test MAE).
   - **Tab 2 — Uji Terstruktur 5 Skenario Input Baru:** Pengujian otomatis skenario Pasar Normal, Musim Hujan Ekstrem `180 mm`, Lonjakan Harga Hulu `+25%`, Menjelang H-5 Idul Fitri, dan Panen Raya Juni.
   - **Tab 3 — Perbandingan 5 Model & Ablasi M13:** Tabel metrik, grafik batang CV vs Test MAE dan Test RMSE, *expander* hiperparameter terbaik, serta *expander* tabel eksperimen ablasi M13.
   - **Tab 4 — Diagnostik & Analisis Galat:** Grafik interaktif Aktual vs Prediksi, *scatter Actual vs Predicted*, residual kronologis, *Feature Importance*, dan tabel 10 residual terbesar.
2. **Verifikasi Otomatis Streamlit (`AppTest`):** Pengujian otomatis pada `app/app.py` dan `app/pages/04_Prediksi_Harga.py` lulus dengan **0 eksepsi**.
3. **Kontribusi Lintas Lapisan DA (`docs/data-dictionary.md`):** Mendokumentasikan kamus data lengkap tabel mentah, dataset bersih, skema bintang SQLite (`dim_tanggal`, `dim_pasar`, `dim_cuaca`, `fact_harga_harian`, `v_harga_lengkap`), serta 12 fitur pemodelan agar tim Data Analitik dan Data Science memiliki definisi skema yang seragam.

---

## 7. Reproduksibilitas & Keterbatasan Teknis

```bash
# 1. Segarkan warehouse SQLite (opsional, database sudah tersedia)
python etl/run_etl.py

# 2. Latih ulang 5 model + eksperimen ablasi M13 (random_state = 42)
python models/train.py

# 3. Jalankan dashboard & modul prediksi
streamlit run app/app.py
```

**Keterbatasan & Pemeliharaan:** Data cuaca baru mencakup titik Kota Medan (`3,55° LU, 98,68° BT`), belum menyertakan curah hujan dan jadwal panen di sentra pasokan utama (Kabupaten Karo, Simalungun, dan Aceh). Model disarankan dilatih ulang secara berkala setiap kuartal serta dipantau pergeseran MAE khususnya memasuki periode September–Desember.
