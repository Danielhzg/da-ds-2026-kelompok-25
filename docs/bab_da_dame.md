# Laporan Akhir Proyek — Bagian Data Analitik: Data Warehouse, Pipeline ETL, dan Dashboard Interaktif

**Penyusun:** Dame Sisri Rumapea (NIM 41426085 — Ketua Kelompok 25, Lead Data Analitik / DALIS & Kontributor Lintas Lapisan DASI)  
**Institusi:** Institut Teknologi Del — Proyek Terintegrasi Data Analitik & Data Science (2026)  
**Aplikasi Live:** `https://cabai-medan-k25.streamlit.app/`  
**Repositori:** `Danielhzg/da-ds-2026-kelompok-25`

---

## 1. Ringkasan Eksekutif Kontribusi Data Analitik

Bagian Data Analitik (DALIS) bertanggung jawab membangun fondasi data yang bersih, terstruktur, dan dapat direproduksi dari berkas mentah hingga antarmuka visual pendukung keputusan bagi pemangku kepentingan di Kota Medan. Seluruh arsitektur dirancang agar menjadi *single source of truth* bagi dua sisi proyek sekaligus: analitik interaktif (`app/pages/01..03`) dan pemodelan prediktif *machine learning* (`models/train.py` & `app/pages/04_Prediksi_Harga.py`).

Capaian utama lapisan Data Analitik meliputi:
1. **Data Warehouse Skema Bintang SQLite (`warehouse/cabai_medan.db`, 880 KB):** 1 tabel fakta, 3 tabel dimensi, 3 indeks analitik, dan 1 *SQL View* `v_harga_lengkap` berisi **6.352 observasi bersih** (`31` kolom) dengan **0 pelanggaran *foreign key***.
2. **Pipeline ETL Otomatis (`etl/`):** 4 modul Python terstruktur (`extract.py`, `transform.py`, `load.py`, `run_etl.py`) yang mereplikasi pembersihan dari `10.437` baris mentah PIHPS dan `3.667` baris cuaca Open-Meteo dalam satu perintah.
3. **Dashboard Interaktif Streamlit Multipage (`app/`):** 5 halaman terintegrasi (Beranda, Ringkasan KPI, Analisis Mendalam, Storytelling, dan Prediksi Harga milik sisi DS) yang menyajikan **5 kartu KPI berpembanding**, **13 grafik interaktif Plotly** di lapisan DA (**7 jenis visualisasi lanjutan berbeda**), **Filter Global**, **Cross-Filter**, serta **Drill-Down 3 tingkat** lengkap dengan ekspor CSV.
4. **Kontribusi Dokumentasi & Lintas Lapisan:** Audit kualitas data (`docs/laporan-kualitas-data.md`), Model Card lintas lapisan Data Science (`models/model-card.md`), lembar jurnal target SINTA 2 Jurnal RESTI (`paper/jurnal-target.md`), draf pembahasan jurnal (`paper/02_abstrak_pembahasan_kesimpulan.md`), serta daftar periksa kepatuhan submisi (`paper/checklist-submission.md`).

---

## 2. Arsitektur *Data Warehouse* Skema Bintang (`warehouse/`)

### 2.1 Alur Data *End-to-End*

```mermaid
flowchart LR
    A["Data Mentah PIHPS BI<br/>(4 Excel · 10.437 baris)"] --> C["Pipeline ETL<br/>etl/run_etl.py"]
    B["Data Cuaca Open-Meteo<br/>(CSV · 3.667 baris)"] --> C
    C --> D["SQLite Star Schema<br/>warehouse/cabai_medan.db"]
    D --> E["SQL View<br/>v_harga_lengkap (6.352 × 31)"]
    E --> F["Dashboard Analitik DA<br/>app.py · Halaman 01–03"]
    E --> G["Pipeline ML & Prediksi DS<br/>models/train.py · Halaman 04"]
```

### 2.2 Desain Skema Bintang (Kimball Dimensional Modeling)

Skema didefinisikan secara eksplisit pada `warehouse/schema.sql` dan didokumentasikan pada `warehouse/erd.md` dengan **`PRAGMA foreign_keys = ON`**:

- **Grain Tabel Fakta (`fact_harga_harian`):** 1 baris merepresentasikan harga harian **1 komoditas (*Cabai Merah Keriting*)** pada **1 tanggal hari kerja** dan **1 kategori pasar** di Kota Medan selama periode irisan lengkap **`2019-12-31` s.d. `2026-01-29`** (`1.588` hari kerja Senin–Jumat $\times$ `4` pasar = **`6.352` baris**).

| Objek Database | Jenis | Baris | Kolom | Kunci Utama / Relasi | Fungsi Analitik Utama |
|---|---|---:|---:|---|---|
| `dim_tanggal` | Dimensi | 1.588 | 13 | `tanggal_key` (`YYYYMMDD`) | Kalender harian, tahun, kuartal, bulan, nama hari ID, `musim` (Hujan/Kemarau), serta `is_hari_libur` & `nama_libur` (**75 hari libur nasional** teridentifikasi pada rentang observasi) |
| `dim_pasar` | Dimensi | 4 | 5 | `pasar_key` (`1..4`) | 4 tingkat rantai pasok: `Produsen` (Hulu), `Pedagang Besar` (Grosir), `Pasar Tradisional` (Eceran Tradisional), dan `Pasar Modern` (Eceran Modern) |
| `dim_cuaca` | Dimensi | 1.588 | 8 | `cuaca_key` (`YYYYMMDD`) | Kode WMO + deskripsi Bahasa Indonesia, suhu rata-rata (°C), curah hujan (mm), kecepatan angin maks (km/jam), serta `kategori_hujan` standar BMKG |
| `fact_harga_harian` | Fakta | 6.352 | 10 | `id` (PK); FK ke 3 dimensi; `UNIQUE(tanggal_key, pasar_key)` | Menyimpan `harga_cabai_keriting`, `harga_cabai_agregat`, `perubahan_harian`, `persen_perubahan`, `markup_thd_produsen`, dan `is_imputasi` |
| `v_harga_lengkap` | SQL View | 6.352 | 31 | Join `fact` + 3 `dim` | Antarmuka denormalisasi siap kueri untuk seluruh halaman Streamlit dan pelatihan model ML |

### 2.3 Optimasi Kueri & Validasi Integritas

- **Indeks Analitik:** Tiga indeks (`idx_fact_tanggal`, `idx_fact_pasar`, `idx_fact_cuaca`) mempercepat operasi *slicing* filter global dan *drill-down* kronologis.
- **Aturan Integritas Domain:** *Constraint* `CHECK` memastikan harga selalu positif (`> 0`), rentang kuartal `1–4`, bulan `1–12`, `urutan_rantai` `1–4`, serta flag biner `0/1`.
- **Hasil Validasi Otomatis:** Pemeriksaan `PRAGMA foreign_key_check` menghasilkan **0 pelanggaran**, ukuran berkas `warehouse/cabai_medan.db` hanya **880,0 KB** (efisien untuk *deployment* Streamlit Community Cloud), dan nilai `v_harga_lengkap` terverifikasi **100% identik** dengan `data/processed/01_clean.csv`.

---

## 3. Pipeline ETL Otomatis & Audit Kualitas Data (`etl/`)

Pipeline ETL dipisahkan menjadi empat berkas modular agar mudah diuji dan diperbarui berkala:

1. **`etl/extract.py`:** Membaca keempat berkas Excel mentah PIHPS Bank Indonesia (format *wide* dengan header tanggal menyamping) lalu melakukan transformasi ke format *long* (`10.437` baris mentah), serta membaca berkas cuaca CSV Open-Meteo (`3.667` baris, melewatkan 3 baris metadata koordinat `3,55° LU, 98,68° BT`).
2. **`etl/transform.py`:** Menjalankan enam langkah pembersihan dan pengayaan otomatis:
   - *Parsing* tanggal berspasi (`DD/ MM/ YYYY`) menjadi ISO `YYYY-MM-DD`, konversi **16.909 sel harga bertipe teks berkoma** menjadi `int64`, serta pemangkasan spasi berlebih pada nama komoditas.
   - **Penyelarasan Periode Irisan:** Menghapus `4.085` baris di luar irisan serentak keempat pasar sehingga bebas *missing* struktural.
   - **Imputasi *Forward-Fill* Bebas Kebocoran:** Menangani nilai kosong berkode `'-'` (yang mayoritas bertepatan dengan hari libur nasional: **98,2%** pada Pasar Tradisional) menggunakan *forward-fill* per pasar (total **92 sel / 1,45%** bertanda `is_imputasi = 1`). Berdasarkan eksperimen simulasi *masking* 5% pada `docs/laporan-kualitas-data.md`, *forward-fill* mencatat **MAE Rp1.469/kg**, jauh lebih akurat dibanding median pasar (**Rp12.010/kg**) sekaligus bebas kebocoran masa depan dibanding interpolasi linear.
   - **Koreksi 1 *Spike Error* & Preservasi Outlier Riil:** Mendeteksi otomatis lonjakan satu hari $>40\%$ yang langsung kembali ke level semula ($<10\%$ selisih H-1 dan H+1) pada `2023-05-29` (`Rp30.200` $\to$ `Rp19.400`, `is_imputasi = 1`), sementara **372 outlier IQR harga nyata** dipertahankan karena merepresentasikan gejolak pasar sesungguhnya.
   - **Pembersihan & Pengayaan Cuaca:** Menghapus kolom duplikat identik `rain_sum (mm)`, memetakan kode WMO ke 17 deskripsi Bahasa Indonesia, serta mengklasifikasikan intensitas hujan harian menurut ambang BMKG (**1.215 hari Hujan Ringan**, **323 Hujan Sedang**, **38 Tidak Hujan**, dan **12 Hujan Lebat**).
   - **Perhitungan Metrik Fakta:** Menghitung `perubahan_harian`, `persen_perubahan`, serta `markup_thd_produsen` (selisih harga pasar terhadap harga Produsen pada tanggal yang sama).
3. **`etl/load.py` & `etl/run_etl.py`:** Mengeksekusi `warehouse/schema.sql`, memuat tabel dimensi terlebih dahulu (`dim_tanggal`, `dim_pasar`, `dim_cuaca`) sebelum `fact_harga_harian` agar taat *foreign key*, lalu mencetak ringkasan verifikasi jumlah baris.

---

## 4. Rancangan & Implementasi *Dashboard* Interaktif (`app/`)

Aplikasi web dibangun dengan **Streamlit multipage bawaan folder `app/pages/`** (tanpa `st.navigation`) sehingga halaman analitik DA (`01`–`03`) dan halaman prediksi DS (`04_Prediksi_Harga.py`) tampil menyatu dalam satu antarmuka publik di **`https://cabai-medan-k25.streamlit.app/`**.

### 4.1 Lapisan Koneksi Data & Filter Global (`app/utils.py`)
- Fungsi `load_warehouse_data()` menggunakan `@st.cache_data(ttl=3600)` untuk membaca `SELECT * FROM v_harga_lengkap ORDER BY tanggal, urutan_rantai` dari `warehouse/cabai_medan.db` dengan *auto-fallback* ke `data/processed/01_clean.csv`.
- Fungsi `render_filter_global(df)` menyediakan 4 kendali terpadu di sidebar kiri (**Rentang Tanggal**, **Kategori Pasar**, **Musim**, dan **Filter Hari Libur Nasional**) lengkap dengan tooltip bantuan (`help`), indikator jumlah baris aktif, dan tombol **Reset Filter Global**.
- Palet warna konsisten (`WARNA_PASAR`) diterapkan di seluruh grafik: Produsen (`#2e7d32`), Pedagang Besar (`#f9a825`), Pasar Tradisional (`#c62828`), dan Pasar Modern (`#1565c0`).

### 4.2 Inventaris Halaman, KPI, & Visualisasi Lanjutan

| Halaman | Berkas | Komponen KPI / Interaksi | Daftar Grafik Plotly & Jenis Visual |
|---|---|---|---|
| **Beranda** | `app/app.py` | 3 kartu status sumber/periode/tim, 4 tombol navigasi cepat (`st.page_link`), tabel ringkasan statistik pasar | — (ringkasan eksekutif & pintu masuk multipage) |
| **1. Ringkasan KPI** | `app/pages/01_Ringkasan_KPI.py` | **5 kartu KPI berpembanding** (*Harga Terakhir vs H-1*, *Rata-rata Paruh Akhir vs Awal*, *Volatilitas Std. Dev / CV%*, *Rata-rata Markup vs Produsen*, *Kelengkapan Data Asli PIHPS*) + 3 kotak centang kontrol overlay + tabel perbandingan pasar | **1.** Deret Waktu Multi-Pasar Beranotasi (*Line Chart* + *Overlay* MA-30 + Garis Rata-rata + Anotasi Puncak & Lembah) |
| **2. Analisis Mendalam** | `app/pages/02_Analisis_Mendalam.py` | **Panel Cross-Filter** (Pasar Fokus, Musim, Kategori Hujan, pilihan Treemap/Sunburst) + **Drill-Down 3 Level** (Tahun $\to$ Kuartal $\to$ Bulan/Harian) + Tabel Harian terformat & tombol **Unduh CSV** | **2.** Heatmap Kalender Tahun $\times$ Bulan (Rata-rata/Median)<br>**3.** Violin + Box Plot sebaran & outlier 4 pasar<br>**4.** Treemap / Sunburst hierarki Musim $\to$ Hujan $\to$ Pasar<br>**5.** Small Multiples (Faceted Box Plot) hujan $\times$ pasar<br>**6.** Bubble Chart transmisi Pedagang Besar $\to$ Pasar Tradisional (garis paritas 1:1, ukuran = curah hujan)<br>**7.** Tren Markup vs Produsen (Tab 1)<br>**8.** Rolling Volatility 30 Hari (Tab 2)<br>**9.** Grafik Drill-Down Bar+Line Bulanan / Line Harian |
| **3. Storytelling** | `app/pages/03_Storytelling.py` | 3 kotak temuan analitik utama, 4 kartu metrik model ML, tabel perbandingan 5 model + kotak temuan ablasi M13 dari `models/metrics.json`, serta **Panel Rekomendasi Kebijakan 3 Pihak** | **10.** Bar Chart Median Harga Lintas 4 Pasar<br>**11.** Bar Chart Frekuensi Perubahan Harga Harian (%)<br>**12.** Dual-Axis Combo Chart (Median Harga Bulanan vs Curah Hujan)<br>**13.** Line Chart Tren Markup Bulanan terhadap Produsen<br>**14.** Horizontal Bar Chart *Feature Importance* Model Random Forest |
| **4. Prediksi Harga** *(DS)* | `app/pages/04_Prediksi_Harga.py` | Form simulasi prediksi H+1, uji 5 skenario masukan baru, tabel perbandingan 5 model & ablasi M13 | 5 grafik diagnostik & perbandingan model (kolaborasi lintas lapisan dengan Daniel) |

Secara keseluruhan, lapisan DA menyajikan **5 kartu KPI berpembanding**, **14 grafik interaktif Plotly** dengan **7 jenis visualisasi lanjutan berbeda** (*Calendar Heatmap*, *Violin+Box Plot*, *Treemap*, *Sunburst*, *Small Multiples Facet*, *Bubble Chart*, dan *Dual-Axis Combo Chart*), *Cross-Filter*, *Drill-Down 3 Level*, serta *Data Storytelling* berbasis keputusan—melampaui seluruh ambang rubrik Nilai A mata kuliah DALIS ($\ge 4$ KPI, $\ge 10$ grafik, $\ge 5$ visual lanjutan).

---

## 5. Ringkasan Temuan Analitik Menjawab 3 Pertanyaan Proposal

1. **Tren & Volatilitas Lintas 4 Tingkat Pasar:**
   - Median harga meningkat bertingkat **2,09$\times$** dari hulu ke hilir: **Produsen Rp22.000/kg $\to$ Pedagang Besar Rp28.000/kg $\to$ Pasar Tradisional Rp33.700/kg $\to$ Pasar Modern Rp45.950/kg** (uji ANOVA $F = 662{,}2$).
   - **Pasar Tradisional** adalah simpul paling volatil: harga berubah pada **57,3% hari kerja** (553 hari berubah $>5\%$), jauh di atas Pedagang Besar (17,8%), Pasar Modern (13,0%), dan Produsen (4,6%, yang 70 dari 73 kali perubahannya bersifat periodik setiap tanggal 25–27).
2. **Pola Musiman, Curah Hujan, & Hari Besar:**
   - **Juni** mencatat median terendah (**Rp22.900/kg**) sedangkan **Februari** tertinggi (**Rp39.600/kg**, Kruskal-Wallis $p = 1{,}83 \times 10^{-23}$).
   - Puncak musim hujan **September–Desember** mencatat proporsi hari mahal **32,4%** dibanding **20,8%** pada bulan lain ($\chi^2$, $p = 6{,}84 \times 10^{-24}$), dengan puncak rata-rata bulanan historis mencapai **Rp85.267/kg pada Juli 2022**.
   - Menjelang **Idul Fitri**, pola 2020–2024 cenderung turun (-28,7% pada H-7 akibat panen), tetapi berbalik naik pada **Idul Fitri 2025 (+7,6%)** disertai lonjakan satu hari H-5 (`2025-03-26`) ke Rp58.300/kg.
3. **Selisih / *Markup* Antar Tingkat Pasar & Pelebaran Margin:**
   - Median harga **Pasar Tradisional** berada pada rasio **1,53$\times$** harga Produsen dan **1,21$\times$** harga Pedagang Besar.
   - Margin melebar tajam saat guncangan pasokan musim hujan akibat *asymmetric price transmission*: harga eceran langsung naik harian sementara harga kontrak produsen menyesuaikan lambat, dan penurunan pasca-puncak tertahan sebelum akhirnya mengalami koreksi tajam (*mean reversion*).

---

## 6. Kualitas Teknis, Iterasi UI/UX, & Integrasi Lintas Lapisan (M12–M14)

- **Standar Kode & Bebas Warning Streamlit:** Seluruh 19 pemakaian `use_container_width=True` pada `app/app.py`, `app/utils.py`, dan `app/pages/01..03` telah dimigrasi ke `width="stretch"` (branch `feat/perbaikan-ui-m13`), disertai penambahan tombol navigasi cepat `st.page_link`, tooltip `help` pada Filter Global & kartu KPI, sumbu tahun diskrit Heatmap, format facet bersih pada Small Multiples, format kolom angka `Rp%,d` + ekspor CSV pada tabel Drill-Down, dan sinkronisasi ringkasan ablasi M13 dari `models/metrics.json`.
- **Verifikasi Fungsional Otomatis (`AppTest`):** Pengujian otomatis menggunakan `streamlit.testing.v1.AppTest` pada seluruh 5 halaman (`app.py`, `01`–`04`) serta uji interaksi kontrol (`Sunburst`, `Median`, seleksi bulan Drill-Down) berhasil dengan **0 eksepsi** dan **0 peringatan deprecasi**.
- **Kontribusi Lintas Lapisan Data Science:** Penyusunan `models/model-card.md` mendokumentasikan spesifikasi model *Random Forest* (`best_model`, CV MAE Rp2.298,16; Test MAE Rp3.335,39; MAPE 6,85%; hari tenang MAE Rp1.289,10 / MAPE 3,36%), 12 fitur pohon vs 10 fitur linear ($\text{VIF} \le 9{,}61$), 10 residual terbesar, keterbatasan etika, serta rencana pemeliharaan kuartalan.
- **Evaluasi Kegunaan Pengguna:** Pengujian kegunaan bersama 3–5 calon pengguna pada aplikasi publik `https://cabai-medan-k25.streamlit.app/` didokumentasikan secara terpisah pada `docs/laporan-uji-pengguna.md` (`K7`).

---

## 7. Keterbatasan & Saran Pengembangan Lapisan Data Analitik

1. **Cakupan Spasial Cuaca:** Dimensi `dim_cuaca` saat ini merepresentasikan titik koordinat Kota Medan (`3,55° LU, 98,68° BT`); penambahan dimensi lokasi sentra produksi utama (Kabupaten Karo, Simalungun, dan Aceh) akan mempertajam analitik keterlambatan pasokan lintas daerah.
2. **Otomasi Penjadwalan ETL:** Saat ini `etl/run_etl.py` dijalankan secara *on-demand* terhadap berkas di `data/raw/`; pada tahap operasional penuh, modul `extract.py` dapat dihubungkan ke penjadwal berkala (*GitHub Actions* / *cron*) untuk menarik pembaruan API PIHPS dan Open-Meteo secara harian.
3. **Pemantauan *Data Drift* di Dashboard:** Penambahan panel peringatan otomatis apabila rasio harga Pasar Tradisional/Produsen melampaui ambang `1,80×` atau `Akumulasi_Hujan_7H > 100 mm` dapat memperkuat fungsi peringatan dini bagi TPID Kota Medan.
