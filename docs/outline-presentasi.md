# Kerangka & Panduan Presentasi Akhir CP5 — Kelompok 25

**Judul Proyek:** Integrasi Data Warehouse Skema Bintang dan Model Ensemble Berbasis Perubahan Harga Harian untuk Analitik serta Prediksi Harga Cabai Merah Keriting di Kota Medan  
**Tim Penyaji:**
- **Dame Sisri Rumapea (41426085)** — Ketua Kelompok, Lead Data Analitik (DALIS) & Kontributor Lintas Lapisan DASI
- **Daniel Haganta Ginting (41426090)** — Project Manager & Lead Data Science (DASI)

**Durasi Target:** **12 menit** (rentang wajib 10–15 menit, menyisakan waktu leluasa untuk Tanya Jawab Individu)  
**Berkas Slide:** `docs/presentasi-cp5-kelompok-25.pdf` (12 slide rasio 16:9, `< 50 MB`)  
**URL Demo Live:** `https://cabai-medan-k25.streamlit.app/`

---

## 1. Struktur 12 Slide & Pembagian Waktu Presentasi

| Slide | Judul Slide | Penyaji | Durasi | Konten Inti & Aset Visual |
|---:|---|---|---:|---|
| **1** | Sampul & Identitas Proyek | Dame | 0,5 mnt | Judul proyek, identitas Kelompok 25 (IT Del), URL aplikasi publik `cabai-medan-k25.streamlit.app`, jurnal target Jurnal RESTI (SINTA 2) |
| **2** | Latar Belakang, Masalah, & 3 Pertanyaan Analitik | Dame | 1,0 mnt | Dampak inflasi *volatile foods* cabai merah keriting Medan (puncak Juli 2022 **Rp85.267/kg**, harian **Rp109.500/kg**), 3 pertanyaan analitik DA & tujuan prediksi DS |
| **3** | Sumber Data & Audit Kualitas Data (Sebelum vs Sesudah) | Dame | 1,0 mnt | PIHPS BI (`10.437` baris mentah) + Open-Meteo (`3.667` baris) $\to$ **6.352 baris bersih** (`1.588` hari $\times$ 4 pasar); imputasi *forward-fill* MAE **Rp1.469** vs median Rp12.010 (`92` sel / `1,45%`), koreksi 1 *spike*, preservasi 372 outlier riil |
| **4** | Arsitektur *Data Warehouse* Skema Bintang & Pipeline ETL | Dame | 1,0 mnt | Diagram skema bintang `warehouse/cabai_medan.db` (880 KB): `fact_harga_harian` + `dim_tanggal` + `dim_pasar` + `dim_cuaca` + `v_harga_lengkap` (`31` kolom, **0 pelanggaran FK**) & pipeline `etl/run_etl.py` |
| **5** | Temuan Analitik: Transmisi 4 Pasar & Pola Musiman | Dame | 1,0 mnt | Visual `02_multivariat_tren_pasar.png` & `02_multivariat_heatmap_tahun_bulan.png`: eskalasi median **Rp22.000 $\to$ Rp28.000 $\to$ Rp33.700 $\to$ Rp45.950**, Pasar Tradisional berubah **57,3% hari kerja**, Juni termurah (Rp22.900) vs Feb termahal (Rp39.600), hujan Sep–Des **32,4%** hari mahal |
| **6** | Desain Pemodelan Bebas *Data Leakage* & Seleksi Fitur | Daniel | 1,0 mnt | Target perubahan harian $\Delta y_t = y_t - \text{Harga\_Lag1}$ ($\hat{y}_t = \text{Harga\_Lag1} + \widehat{\Delta y}_t$), pemisahan kronologis (Train `1.286` vs Test 2025–2026 `282`), `TimeSeriesSplit(5)`, *out-of-fold target encoding*, 12 fitur pohon vs 10 fitur linear ($\text{VIF} \le 9{,}61$) |
| **7** | Perbandingan 5 Model & Eksperimen Ablasi M13 | Daniel | 1,5 mnt | Visual `07_perbandingan_5_model.png` + tabel metrik: **Random Forest** (`best_model` via CV MAE **Rp2.298,16**, Test MAE **Rp3.335,39**, MAPE **6,85%**), **LightGBM** (Test MAE **Rp3.322,42**, MAPE **6,78%**), serta ablasi M13 `V2_MeanRev_14f_LGB` (**Rp3.268,58**, MAPE **6,72%**, $R^2 = \mathbf{0{,}9122}$) |
| **8** | *Feature Importance* & Bedah *Error Analysis* per Rezim | Daniel | 1,0 mnt | Visual `07_top10_residual_dan_importance.png` & `07_error_per_rezim_dan_bulan.png`: dominasi `Interaksi_Lag1_x_MusimHujan` (**55,70%**) & `Akumulasi_Hujan_7H` (**7,69%**); hari tenang MAE **Rp1.289 (3,36%)** vs hujan Sep–Des **Rp5.995 (9,49%)**; 3 akar galat terbesar |
| **9** | Demo Live Aplikasi Web Streamlit (Sisi DA + DS) | Dame & Daniel | 2,5 mnt | Demo langsung di `https://cabai-medan-k25.streamlit.app/`: Dame (1,25 mnt) Halaman 01–03; Daniel (1,25 mnt) Halaman 04 simulasi prediksi input baru & uji 5 skenario |
| **10** | Rekomendasi Kebijakan Operasional (3 Pemangku Kepentingan) | Dame | 0,5 mnt | Aksi konkret untuk **TPID/Dinas Ketahanan Pangan Medan** (`Hujan 7H > 100 mm`, *buffer* H-14, audit rasio $>1{,}80\times$), **Pedagang**, dan **Konsumen** |
| **11** | Luaran Jurnal SINTA 2 (Jurnal RESTI) & Tata Kelola GitHub | Daniel | 0,5 mnt | Status naskah **Jurnal RESTI (SINTA 2)** (`paper/draf-lengkap.md` 5.152 kata, 25 referensi IEEE, checklist & similarity $\le 20\%$), kolaborasi GitHub lintas lapisan ($\ge 6$ PR/anggota, tag `v0.1-cp1` s.d. `v1.0-final`) |
| **12** | Kesimpulan, Keterbatasan, & Rencana Pengembangan | Dame | 0,5 mnt | 3 simpulan terintegrasi (Warehouse+ETL, ML $\Delta y_t$ + Ablasi, Dashboard Publik), keterbatasan spasial cuaca Medan, & saran pengembangan (sentra Karo/Simalungun, horizon 3–7 hari, otomasi ETL) |

**Total Alokasi Bicara:** Dame **~6,25 menit** | Daniel **~5,75 menit** (seimbang ~50:50).

---

## 2. Skenario Demo Live Aplikasi (2,5 Menit — `https://cabai-medan-k25.streamlit.app/`)

### Bagian A — Demo Sisi Data Analitik oleh Dame (±1 menit 15 detik)
1. **Beranda (`app.py`):** Tunjukkan koneksi langsung ke **SQLite Warehouse (`cabai_medan.db` · `v_harga_lengkap`)**, rentang 1.588 hari kerja, dan klik tombol cepat **Buka Ringkasan KPI**.
2. **Halaman 1 (`01_Ringkasan_KPI.py`):** Soroti **5 kartu KPI berpembanding** (dengan tooltip `help`) dan deret waktu beranotasi puncak Juli 2022 (`Rp85.267/kg` rata-rata bulan; puncak harian `Rp109.500/kg`). Ubah singkat **Filter Global** di sidebar (mis. pilih `Musim = Hujan`) untuk membuktikan pembaruan dinamis, lalu klik **Reset Filter Global**.
3. **Halaman 2 (`02_Analisis_Mendalam.py`):** Tunjukkan **Heatmap Kalender**, klik sakelar **Treemap $\leftrightarrow$ Sunburst** di panel Cross-Filter, lalu pilih tahun `2025` dan bulan tertentu pada **Drill-Down 3 Level** untuk menampilkan rincian harian & tombol unduh CSV.
4. **Halaman 3 (`03_Storytelling.py`):** Gulir cepat ke grafik dual-axis musiman, *Feature Importance*, temuan ablasi M13, dan 3 panel rekomendasi kebijakan.

### Bagian B — Demo Sisi Data Science oleh Daniel (±1 menit 15 detik)
1. **Halaman 4 (`04_Prediksi_Harga.py`):** Isi **Form Simulasi Input Baru** (mis. skenario Musim Hujan Ekstrem: harga kemarin Rp65.000/kg, `Akumulasi_Hujan_7H = 180 mm`) dan tunjukkan prediksi `Random Forest` vs `Ridge` & `Naive`.
2. Tunjukkan tab **Uji 5 Skenario Input Baru**, tabel **Perbandingan 5 Model + Eksperimen Ablasi M13**, dan visual diagnostik **Actual vs Predicted** & **10 Residual Terbesar**.

### Rencana Cadangan (*Fallback*) Bila Koneksi Internet Kampus Bermasalah
- Buka terminal lokal di direktori repositori dan jalankan `streamlit run app/app.py` (data `warehouse/cabai_medan.db` dan `models/best_model.joblib` seluruhnya tersimpan lokal sehingga 100% berfungsi luring/offline).

---

## 3. Bank Antisipasi Tanya Jawab Individu (30% Faktor Kontribusi)

### A. Pertanyaan Kunci Sisi DALIS (Data Warehouse, ETL, & Dashboard)
1. **Mengapa memilih Skema Bintang SQLite daripada langsung membaca CSV?**  
   *Jawaban:* Skema bintang memisahkan fakta terukur (`fact_harga_harian`) dari atribut deskriptif (`dim_tanggal`, `dim_pasar`, `dim_cuaca`) dengan `PRAGMA foreign_keys = ON` dan indeks pada tiga FK. SQL View `v_harga_lengkap` (`31` kolom) menjadi *single source of truth* bagi dashboard dan `models/train.py` agar definisi metrik (`markup_thd_produsen`, `kategori_hujan`, `is_hari_libur`) 100% seragam.
2. **Mengapa imputasi memakai *forward-fill* padahal interpolasi linear memiliki MAE uji *masking* lebih kecil (Rp1.189 vs Rp1.469)?**  
   *Jawaban:* Interpolasi linear memakai nilai harga hari sesudahnya ($t+1$), yang memicu *future data leakage* pada pemodelan deret waktu. *Forward-fill* hanya menggunakan observasi lampau ($\le t-1$), tetap jauh lebih akurat dari median pasar (Rp12.010), dan seluruh 92 sel (1,45%) ditandai transparan pada kolom `is_imputasi`.
3. **Mengapa 372 outlier IQR harga tidak dihapus atau di-*capping*?**  
   *Jawaban:* Berbeda dari 1 *spike error* salah ketik pada `2023-05-29` yang langsung kembali ke harga semula keesokan harinya, 372 outlier IQR terjadi serentak di 4 pasar selama berminggu-minggu (mis. krisis Juli 2022 dan hujan ekstrem 2025). Memangkasnya justru menghilangkan peristiwa lonjakan nyata yang paling penting diprediksi oleh TPID.
4. **Bagaimana mekanisme *Cross-Filter* dan *Drill-Down* di halaman 2?**  
   *Jawaban:* Filter Global di sidebar menyaring data dasar lintas halaman 1–3; di halaman 2 ditambahkan panel Cross-Filter lokal (Pasar Fokus, Musim, Kategori Hujan) yang menyaring seluruh 7 visual secara serentak, serta Drill-Down 3 tingkat (Tahun $\to$ Kuartal $\to$ Bulan/Harian) yang otomatis mengubah visual batang bulanan menjadi garis harian beserta tabel ekspor CSV.
5. **Mengapa aplikasi memakai folder `app/pages/` bawaan Streamlit dan bukan `st.navigation()`?**  
   *Jawaban:* Agar pengembangan paralel antara halaman DA (`01`–`03`, Dame) dan halaman DS (`04_Prediksi_Harga.py`, Daniel) berjalan tanpa *merge conflict* pada berkas routing utama.

### B. Pertanyaan Kunci Sisi DASI (Pemodelan, Evaluasi, & Model Card)
1. **Mengapa target prediksi berupa perubahan harian $\Delta y_t = y_t - \text{Harga\_Lag1}$, bukan harga absolut $y_t$?**  
   *Jawaban:* Model pohon keputusan (*Random Forest*, *XGBoost*, *LightGBM*) tidak dapat mengekstrapolasi nilai di atas rentang maksimum data latih. Dengan memprediksi $\Delta y_t$ lalu merekonstruksi $\hat{y}_t = \text{Harga\_Lag1} + \widehat{\Delta y}_t$, model tetap mampu mengikuti rezim harga ekstrem baru pada set uji 2025–2026.
2. **Mengapa `Random Forest` dipilih sebagai `best_model` padahal `LightGBM` punya Test MAE lebih rendah (Rp3.322,42 vs Rp3.335,39)?**  
   *Jawaban:* Untuk mencegah kebocoran seleksi (*selection leakage*) dari set uji, pemilihan model ditetapkan murni berdasarkan **CV MAE terendah** pada `TimeSeriesSplit(5)` di data latih: Random Forest mencatat CV MAE terendah **Rp2.298,16** (vs LightGBM Rp2.304,08).
3. **Apa kontribusi fitur dominan dan mengapa galat membengkak di September–Desember 2025?**  
   *Jawaban:* Dua fitur teratas adalah `Interaksi_Lag1_x_MusimHujan` (**55,70%**) dan `Akumulasi_Hujan_7H` (**7,69%**). Pada hari tenang model sangat akurat (MAE **Rp1.289**, MAPE **3,36%**), tetapi pada Sep–Des 2025 curah hujan 7 hari menembus 111–368,5 mm yang memicu kejutan pasokan $> \text{Rp20.000/hari}$ serta pembalikan tajam (*mean reversion*).
4. **Apa hasil eksperimen ablasi Minggu 13?**  
   *Jawaban:* Menghapus fitur konstan `Level_Rantai_Pasok` (0,00%) dan menambah 3 fitur koreksi pasca-lonjakan bebas *leakage* (`Deviasi_Lag1_MA7`, `Momentum_Lag1_Lag5`, `Spread_Trad_PB_Lag1`) menurunkan Test MAE **LightGBM** sebesar **Rp53,84/kg** menjadi **Rp3.268,58/kg** (MAPE **6,72%**, $R^2 = \mathbf{0{,}9122}$).
5. **Mengapa model linear (`Ridge`) hanya memakai 10 fitur sedangkan model pohon memakai 12 fitur?**  
   *Jawaban:* Pada uji multikolinearitas VIF, `Harga_MA7` ($\text{VIF} = 147{,}7$) dan `Harga_MA20` ($\text{VIF} = 35{,}6$) sangat kolinear dengan fitur lag sehingga dihapus iteratif untuk Ridge sampai seluruh 10 fitur tersisa memiliki $\text{VIF} \le 9{,}61$.
