# Prediksi Harga Cabai Merah Keriting di Pasar Tradisional Kota Medan

Proyek Terintegrasi Data Analitik & Data Science — **Kelompok 25** — IT Del

| NIM | Nama | Peran |
|---|---|---|
| 41426085 | **Dame Sisri Rumapea** | Ketua kelompok — lead sisi Data Analitik (ETL, warehouse, dashboard). DASI + DALIS |
| 41426090 | **Daniel Haganta Ginting** | Project Manager (laporan mingguan) — lead sisi Data Science (model, evaluasi). DASI |

## Aplikasi Online (Live Demo)

- **URL Publik Streamlit Cloud:** https://cabai-medan-k25.streamlit.app/
- **Video Demo Aplikasi:** https://youtu.be/V6W1a_XhWD8
- **Sumber Data Live:** SQLite *Data Warehouse* (`warehouse/cabai_medan.db` melalui view `v_harga_lengkap`) dan artefak model `models/best_model.joblib` (`Random Forest`) + `models/baseline_ridge.joblib`.
- **Halaman Tersedia:**
  1. `01_Ringkasan_KPI.py` — 5 kartu KPI berpembanding & deret waktu beranotasi.
  2. `02_Analisis_Mendalam.py` — 7 visualisasi lanjutan Plotly (heatmap, violin+box, treemap, small multiples, bubble transmisi, markup/volatilitas) + *drill-down* & *cross-filter*.
  3. `03_Storytelling.py` — Narasi menjawab 3 pertanyaan analitik, *Feature Importance*, & rekomendasi TPID/pedagang/konsumen.
  4. `04_Prediksi_Harga.py` — Simulasi prediksi harga harian masukan baru, bukti uji 5 skenario operasional, & evaluasi 5 model.

## Tujuan proyek

Menyiapkan sistem analitik dan model prediksi harga harian **cabai merah keriting di Pasar Tradisional Kota Medan**.
Dashboard menyajikan KPI harga untuk pemangku kepentingan (TPID/Dinas, pedagang, konsumen); model memprediksi
harga/perubahan harga agar lonjakan (mis. Jul 2022, rata-rata Rp85.267/kg) dapat diantisipasi lebih awal.

## Dataset

| Item | Keterangan |
|---|---|
| Sumber harga | **PIHPS Nasional – Bank Indonesia** (https://www.bi.go.id/hargapangan): Kota Medan, Cabai Merah Keriting, 4 level pasar (Produsen, Pedagang Besar, Pasar Tradisional, Pasar Modern) |
| Sumber cuaca | **Open-Meteo Historical Weather API** (https://open-meteo.com), titik 3,55° LU 98,68° BT (Medan), harian — lisensi CC BY 4.0 |
| Ukuran bersih | 6.352 baris × 10 kolom (31-12-2019 s.d. 29-01-2026; 1.588 hari × 4 pasar) |
| Target | `Harga_Cabai_Merah_Keriting` (Rp/kg) — regresi; fokus baris `Kategori_Pasar = Pasar Tradisional` |

## Struktur folder

```
da-ds-2026-kelompok-25/
├── README.md             # dokumentasi utama proyek & cara menjalankan
├── CONTRIBUTING.md       # tata cara branch, commit, PR, review
├── requirements.txt      # dependensi Python (ETL, ML, Streamlit)
├── data/                 # data mentah & data bersih (<50 MB per file)
├── etl/                  # skrip extract-transform-load ke warehouse SQLite
├── warehouse/            # DDL skema bintang (1 fakta + 3 dimensi) & ERD
├── notebooks/            # notebook 01–07 (EDA, FE, pemodelan, error analysis)
├── models/               # pipeline train.py, artefak .joblib & metrics.json
├── app/                  # dashboard interaktif Streamlit & modul prediksi
├── paper/                # naskah jurnal & lembar jurnal target
├── reports/weekly/       # laporan mingguan perkembangan kelompok
└── docs/                 # proposal, kamus data, grafik & laporan analisis
```

## Cara menjalankan

```bash
pip install -r requirements.txt

# 1. Bangun Data Warehouse SQLite (opsional, database sudah tersedia di repo)
python etl/run_etl.py

# 2. Latih ulang model ML & perbarui artefak evaluasi
python models/train.py

# 3. Jalankan Dashboard Analitik & Modul Prediksi Streamlit
streamlit run app/app.py
```

Untuk mereproduksi seluruh alur riset dari pembersihan hingga *error analysis*, jalankan notebook di folder `notebooks/` **secara berurutan (`01` → `07`)** menggunakan `random_state = 42`.

## Ringkasan Performa Model & Ablasi (Minggu 13–14)

- **Model Produksi Terpilih (`models/best_model.joblib`):** **Random Forest** (12 fitur bebas *leakage*, target selisih harga harian $\Delta y_t$) — `CV MAE = Rp2.298,16`, `Test MAE = Rp3.335,39`, `MAPE = 6,85%`, $R^2 = 0{,}9092$ (akurasi pada **hari tenang** `n=212`: `MAE = Rp1.289,10`, `MAPE = 3,36%`).
- **Hasil Eksperimen Ablasi M13 (`V2_MeanRev_14f_LGB`):** Penambahan 3 fitur koreksi pasca-lonjakan (*mean-reversion* $\le \text{H-1}$) pada **LightGBM** menurunkan galat uji *out-of-time* ke **`Test MAE = Rp3.268,58`**, `RMSE = Rp5.465,66`, **`MAPE = 6,72%`**, dan **$R^2 = 0{,}9122$**.

## Dokumentasi Laporan Akhir, Presentasi, & Jurnal Target

| Kategori | Dokumen Utama | Penanggung Jawab |
|---|---|---|
| **Laporan Akhir & Tata Kelola** | `docs/laporan-akhir-kelompok-25.pdf` (Laporan Akhir terpadu 23 hlm.), `docs/bab_da_dame.md`, `docs/bab_ds_daniel.md`, `docs/laporan-uji-pengguna.md`, `docs/pernyataan-ai.md`, `docs/data-dictionary.md`, `docs/laporan-kualitas-data.md`, `models/model-card.md` | Dame & Daniel |
| **Presentasi Akhir (CP5)** | `docs/outline-presentasi.md`, `docs/presentasi-cp5-kelompok-25.pdf` (`0,54 MB`) | Dame & Daniel |
| **Naskah Jurnal SINTA 2 (RESTI)** | `paper/jurnal-target.md`, `paper/draf-lengkap.md`, `paper/naskah-final.docx` (11 hal. A4 2 kolom), `paper/checklist-submission.md`, `paper/laporan-similarity.md` | Daniel & Dame |

## Alur kerja

Semua perubahan lewat **pull request** melalui branch fitur tersendiri (dilarang push langsung ke `main`), menggunakan format *Conventional Commits* + nomor issue serta wajib review oleh anggota tim sebelum merge. Rilis checkpoint terpasang lengkap: `v0.1-cp1`, `v0.2-cp2`, `v0.3-cp3`, `v0.4-cp4`, dan `v1.0-final` (*Code Freeze*). Panduan kontribusi lengkap: [CONTRIBUTING.md](CONTRIBUTING.md). Laporan mingguan: [reports/weekly/](reports/weekly/).
