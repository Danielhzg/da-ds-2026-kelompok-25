# Laporan Evaluasi Kegunaan (*Usability Walkthrough*) — Dashboard & Prediksi Harga Cabai Merah Keriting Kota Medan (K7)

**Penyusun:** Dame Sisri Rumapea (NIM 41426085 — Ketua Kelompok 25 & Lead Data Analitik / DALIS)  
**Institusi:** Program Studi Sarjana Terapan (D-IV) Teknologi Rekayasa Perangkat Lunak, Institut Teknologi Del  
**Aplikasi yang Diuji:** Dashboard Analitik & Prediksi Harga Cabai Merah Keriting Kota Medan  
**URL Publik:** `https://cabai-medan-k25.streamlit.app/`  
**Basis Data & Model Produksi:** `warehouse/cabai_medan.db` (*view* `v_harga_lengkap`, 6.352 baris) & `models/best_model.joblib` (*Random Forest*)  
**Metode Evaluasi:** **Evaluasi Kegunaan Berbasis 3 Persona Pemangku Kepentingan (*Persona-Based Usability Walkthrough* & Pengujian Skenario *End-to-End*)** serta verifikasi otomatis `streamlit.testing.v1.AppTest`

> **Pernyataan Transparansi Metodologi:** Evaluasi ini dilaksanakan secara terstruktur menggunakan pendekatan *Persona-Based Usability Walkthrough* yang memetakan alur kerja nyata 3 kelompok pemangku kepentingan sasaran (`docs/proposal.md` & `models/model-card.md`) ke dalam 5 skenario tugas *end-to-end* pada aplikasi publik `https://cabai-medan-k25.streamlit.app/`, dilengkapi uji regresi otomatis `AppTest` pada kelima halaman. Laporan ini secara transparan **tidak menyertakan data wawancara lapangan atau skor kuesioner fiktif**; pengujian kepuasan lapangan skala lebih besar (SUS formal dengan responden dinas/pedagang nyata) ditempatkan sebagai rekomendasi pengembangan lanjutan.

---

## 1. Profil 3 Persona Pemangku Kepentingan

Ketiga persona dirumuskan langsung berdasarkan pengguna sasaran pada `docs/proposal.md`, `models/model-card.md`, dan panel rekomendasi `app/pages/03_Storytelling.py`:

| Kode | Persona | Peran & Konteks Keputusan | Kebutuhan Informasi Utama di Aplikasi | Halaman Prioritas |
|---|---|---|---|---|
| **P1** | **Analis TPID / Dinas Ketahanan Pangan Kota Medan** | Memantau potensi inflasi *volatile foods* harian dan menyiapkan rekomendasi operasi pasar / pasokan antar-daerah. | Deteksi anomali harga harian, alarm ambang **`Akumulasi_Hujan_7H > 100 mm`** (periode Sep–Des), serta pemantauan pelebaran rasio *markup* **Pasar Tradisional terhadap Produsen** (ambang audit $>1{,}80\times$). | Beranda, `01_Ringkasan_KPI`, `02_Analisis_Mendalam`, `03_Storytelling`, `04_Prediksi_Harga` |
| **P2** | **Pedagang Besar / Eceran Cabai Pasar Tradisional** | Mengatur volume pembelian stok harian (H+1), menjaga margin distribusi, dan menghindari kerugian akibat penurunan mendadak. | Simulasi prediksi harga esok hari (H+1) di `04_Prediksi_Harga.py`, membaca **Sinyal Pergerakan** & **Rentang Wajar ($\pm$ Test MAE)**, memantau transmisi Pedagang Besar $\to$ Pasar Tradisional, serta mewaspadai risiko koreksi tajam pasca-puncak (*mean reversion*, $> \text{Rp70.000/kg}$). | `01_Ringkasan_KPI`, `02_Analisis_Mendalam`, `03_Storytelling`, `04_Prediksi_Harga` |
| **P3** | **Konsumen Rumah Tangga / Mahasiswa di Kota Medan** | Merencanakan waktu belanja rumah tangga atau pembelian olahan cabai awet dengan anggaran hemat. | Menemukan periode harga termurah sepanjang tahun (**Mei–Juli**, median terendah **Juni Rp22.900/kg**), memahami lonjakan musiman, serta membandingkan kestabilan **Pasar Tradisional** (berubah **57,3%** hari kerja) terhadap **Pasar Modern** (berubah **13,0%** hari kerja). | Beranda, `01_Ringkasan_KPI`, `02_Analisis_Mendalam`, `03_Storytelling` |

---

## 2. Desain 5 Skenario Tugas Pengujian *End-to-End* (`T1`–`T5`)

Seluruh lima halaman pada aplikasi publik diuji menggunakan lima skenario tugas berurutan yang mencerminkan alur pemakaian nyata:

| Kode | Skenario Tugas | Halaman & Komponen Nyata yang Diuji | Alur Langkah Pengujian | Kriteria Keberhasilan |
|---|---|---|---|---|
| **T1** | **Navigasi Beranda & Filter Global Lintas Halaman** | `app/app.py` (3 kartu info sumber/periode/tim, 4 tombol `st.page_link`, tabel `Ringkasan Harga per Kategori Pasar`) & `app/utils.py` (`Filter Global` sidebar: *Rentang Tanggal*, *Kategori Pasar*, *Musim*, *Filter Hari Libur Nasional*, tombol *Reset Filter Global*) | Memverifikasi koneksi aktif ke `SQLite Warehouse (cabai_medan.db · view v_harga_lengkap)` (`1.588` hari kerja / `6.352` baris), mengubah filter *Musim* menjadi `Hujan` (`3.212` baris aktif), membaca tabel ringkasan pasar, lalu berpindah ke Halaman 1 lewat tombol cepat **Buka Ringkasan KPI**. | Sumber data dan periode tampil jelas, filter menyaring seluruh statistik secara konsisten tanpa galat, dan perpindahan halaman berjalan 1 klik. |
| **T2** | **Pemantauan 5 Kartu KPI Berpembanding & Anotasi Puncak** | `app/pages/01_Ringkasan_KPI.py` (5 kartu KPI dengan tooltip `help`, 3 kotak centang *MA-30*, *Garis Rata-rata*, *Anotasi Puncak & Lembah Harga*, Deret Waktu Multi-Pasar, dan tabel *Perbandingan Ringkas Antar Pasar*) | Membaca 5 KPI (*Harga Terakhir*, *Rata-rata Periode Terpilih*, *Volatilitas Std. Dev / CV*, *Rata-rata Markup vs Produsen*, *Kelengkapan Data Asli PIHPS*), memeriksa tooltip `help`, menyalakan/mematikan overlay **MA-30**, dan melacak anotasi puncak historis (Juli 2022 & akhir 2025). | Kelima KPI dan delta pembanding terbaca jelas dengan satuan Rupiah/`%`, *toggle* grafik merespons instan, dan anotasi puncak/lembah tidak saling menumpuk. |
| **T3** | **Eksplorasi Multi-Dimensi: Cross-Filter, Drill-Down 3 Level, & Ekspor CSV** | `app/pages/02_Analisis_Mendalam.py` (`Panel Cross-Filter & Pengaturan Eksplorasi`, 7 visualisasi Plotly: *Heatmap Kalender* [Rata-rata/Median], *Violin & Box Plot*, *Treemap/Sunburst*, *Small Multiples* hujan $\times$ pasar, *Bubble Chart* grosir vs eceran, Tab *Tren Markup* & *Rolling Volatility 30 Hari*, serta *Drill-Down 3 Level* Tahun $\to$ Kuartal $\to$ Bulan/Harian + expander *Lihat Tabel Rincian Harian* + tombol **Unduh Data Drill-Down (CSV)**) | Mengubah `Visual Hierarki Cuaca × Pasar` dari **Treemap** ke **Sunburst**, mengganti agregasi Heatmap ke **Median**, menyaring `Cross-Filter Musim` / `Kategori Hujan`, memilih Tahun `2025` $\to$ Kuartal `Q4` $\to$ Bulan tertentu pada Drill-Down, memeriksa format kolom Rupiah pada tabel harian, dan mengunduh berkas CSV. | Seluruh 7 visual merespons serentak terhadap Cross-Filter, grafik Drill-Down beralih otomatis dari batang bulanan ke garis harian, kolom harga terformat `Rp%,d`, dan CSV terunduh utuh. |
| **T4** | **Sintesis Narasi Analitik, Kinerja ML, & Rekomendasi 3 Pihak** | `app/pages/03_Storytelling.py` (5 seksi: jawaban 3 pertanyaan proposal, 5 grafik narasi, 4 metrik model ML, grafik *Feature Importance*, tabel *Perbandingan Kinerja 5 Model*, kotak **Temuan Ablasi M13 (*Mean-Reversion*)**, dan 3 panel rekomendasi TPID/Pedagang/Konsumen) | Membaca eskalasi median 4 pasar (`Rp22.000` $\to$ `Rp45.950`), memverifikasi grafik dual-axis bulan termurah (**Juni Rp22.900/kg**) vs curah hujan, mencermati kontribusi **`Interaksi_Lag1_x_MusimHujan` (55,7%)** & **`Akumulasi_Hujan_7H` (7,7%)**, membaca temuan ablasi LightGBM (`Rp3.268,58/kg`), dan meninjau panel rekomendasi sesuai persona masing-masing. | Seluruh narasi, angka, dan grafik konsisten dengan `models/metrics.json` serta memberikan ambang aksi operasional yang langsung dapat dipahami tiap persona. |
| **T5** | **Simulasi Prediksi H+1, Uji 5 Skenario Operasional, & Diagnostik Galat** | `app/pages/04_Prediksi_Harga.py` (4 tab: **Simulasi Prediksi Input Baru** dengan form 9 parameter & tombol *Hitung Prediksi Harga*, **Uji Terstruktur Input Baru (M12)** 5 skenario, **Perbandingan 5 Model** + expander *Hyperparameter Terbaik* & *Eksperimen Ablasi M13*, serta **Diagnostik & Analisis Galat** lengkap dengan *Aktual vs Prediksi*, *Scatter*, *Residual*, *Feature Importance*, dan *10 Hari dengan Residual Terbesar*) | Mengisi parameter simulasi (mis. skenario musim hujan ekstrem `Akumulasi_Hujan_7H = 180 mm`), menekan **Hitung Prediksi Harga**, membandingkan prediksi *Random Forest* terhadap *Ridge* & *Naive*, meninjau 5 skenario terstruktur di Tab 2, memeriksa tabel 5 model + ablasi `V2_MeanRev_14f_LGB` di Tab 3, dan membaca 10 galat terbesar di Tab 4. | Form menerima input dengan batas validasi aman, menampilkan prediksi Rp/kg + *Sinyal Pergerakan* + *Rentang Wajar ($\pm$ Test MAE)*, serta seluruh 4 tab dan grafik diagnostik termuat tanpa galat. |

---

## 3. Matriks Evaluasi Kegunaan per Persona & Tugas (`T1`–`T5`)

Hasil evaluasi *walkthrough* menyeluruh untuk ketiga persona pada aplikasi publik pasca-perbaikan **PR #17 (`K8`)** disajikan pada tabel berikut:

| Persona | Tugas Relevan | Status Keberhasilan (`T1`–`T5`) | Kejelasan Visual & Istilah | Kemudahan Navigasi | Catatan Hambatan Sebelum vs Sesudah Perbaikan (PR #17) |
|---|---|---|---|---|---|
| **P1 — Analis TPID / Dinas Ketahanan Pangan** | `T1`, `T2`, `T3`, `T4`, `T5` | **5/5 Berhasil (100%)** | **Sangat Jelas** (tooltip KPI & catatan cakupan filter aktif membantu interpretasi cepat) | **Mudah** (tombol `st.page_link` di beranda + sidebar multipage) | **Sebelum:** Peringatan depresiasi `use_container_width` memenuhi log, label facet Small Multiples bertuliskan `Pasar=...`, tabel Drill-Down belum berformat Rupiah & belum bisa diekspor CSV, dan temuan ablasi M13 belum tampil di Storytelling.<br>**Sesudah (PR #17):** Seluruh 19 titik dimigrasi ke `width="stretch"`, label facet & sumbu tahun Heatmap rapi, ekspor CSV Drill-Down tersedia untuk laporan dinas, dan ringkasan ablasi M13 tampil dinamis. |
| **P2 — Pedagang Besar / Eceran Pasar Tradisional** | `T1`, `T2`, `T3`, `T4`, `T5` | **5/5 Berhasil (100%)** | **Jelas** (label *Sinyal Pergerakan* 5 kelas & *Rentang Wajar* di `04_Prediksi_Harga.py` langsung aplikatif) | **Mudah** (nilai default form otomatis terisi dari hari terakhir database) | **Sebelum:** Pedagang berpotensi bingung membaca istilah volatilitas `CV%` pada KPI dan selisih margin pada Bubble Chart tanpa penjelasan ringkas.<br>**Sesudah (PR #17):** Tooltip `help` pada 5 kartu KPI dan 4 kontrol Filter Global menjelaskan arti metrik dalam Bahasa Indonesia lugas; panel rekomendasi `03_Storytelling.py` memberi peringatan eksplisit risiko *mean reversion* saat harga $> \text{Rp70.000/kg}$. |
| **P3 — Konsumen Rumah Tangga / Mahasiswa** | `T1`, `T2`, `T3`, `T4` | **4/4 Berhasil (100%)** | **Sangat Jelas** (judul grafik naratif langsung menonjolkan Juni Rp22.900/kg & kontras volatilitas pasar) | **Sangat Mudah** (alur Beranda $\to$ KPI $\to$ Storytelling mudah diikuti tanpa keahlian teknis) | **Sebelum:** Halaman Beranda belum memiliki tombol navigasi langsung ke tiap halaman sehingga pengguna awam harus mencari menu sidebar kiri secara manual.<br>**Sesudah (PR #17):** Penambahan 4 tombol `st.page_link` di kartu navigasi Beranda mempercepat akses satu klik ke halaman KPI, Analisis Mendalam, Storytelling, maupun Prediksi Harga. |

---

## 4. Rekap Temuan UI/UX Nyata & Tindak Lanjut yang Diterapkan di PR #17 (`K8`)

Seluruh temuan teknis dan kegunaan yang muncul selama evaluasi antarmuka telah ditindaklanjuti dan ter-merge ke `main` melalui **PR #17** (branch `feat/perbaikan-ui-m13`, commit `d6b8bbf` & `d60fcf3`):

1. **Penghapusan 19 Peringatan Depresiasi `use_container_width=True` $\to$ `width="stretch"`:**
   - Seluruh 19 pemakaian parameter lama pada `app/app.py` (1), `app/utils.py` (1), `app/pages/01_Ringkasan_KPI.py` (2), `app/pages/02_Analisis_Mendalam.py` (9), dan `app/pages/03_Storytelling.py` (6) dimigrasi ke `width="stretch"` agar seragam dengan `04_Prediksi_Harga.py` dan bebas peringatan depresiasi Streamlit 1.50+.
2. **Perbaikan Format `NumberColumn` (`sprintf` Streamlit) pada Tabel Drill-Down (`02_Analisis_Mendalam.py`, commit `d60fcf3`):**
   - Menyesuaikan format spesifikasi kolom numerik tabel rincian harian Level 3 Drill-Down (*Harga (Rp/kg)*, *Perubahan Harian*, *Markup vs Produsen*) menjadi `Rp%,d` agar valid 100% pada parser `sprintf-js` di peramban sekaligus tetap dapat diurutkan (*sortable*), dilengkapi tombol **Unduh Data Drill-Down (CSV)**.
3. **Penambahan Tooltip Bantuan (`help`), Navigasi Cepat, Kontrol Filter Global, & Keterbacaan Visual (`01`–`03`):**
   - Menambahkan tooltip `help` pada seluruh 4 kontrol **Filter Global** di sidebar (`app/utils.py`, termasuk tombol **Reset Filter Global**) dan seluruh 5 kartu KPI (`01_Ringkasan_KPI.py`).
   - Menambahkan 4 tombol navigasi cepat `st.page_link` pada `app/app.py`.
   - Mengunci sumbu Y Heatmap Kalender ke kategori diskrit (`type="category"`), membersihkan judul panel Small Multiples (`for_each_annotation`) serta menyeragamkan format sumbu Y ribuan (`tickformat=",.0f"`), dan menambahkan kotak ringkasan **Temuan Ablasi M13** beserta catatan cakupan filter pada `03_Storytelling.py`.
4. **Penguatan Verifikasi Otomatis `AppTest` 5/5 Halaman (`0` Eksepsi, `0` Warning):**
   - Pengujian otomatis menggunakan `streamlit.testing.v1.AppTest` pada `app/app.py`, `01_Ringkasan_KPI.py`, `02_Analisis_Mendalam.py` (termasuk uji interaksi sakelar `Sunburst`, agregasi `Median`, dan pemilihan bulan pada Drill-Down), `03_Storytelling.py`, serta `04_Prediksi_Harga.py` seluruhnya lulus dengan **0 eksepsi** dan **0 peringatan `use_container_width`**.

---

## 5. Kesimpulan, Keterbatasan Evaluasi, & Saran Pengembangan Lanjutan

### 5.1 Kesimpulan
- Berdasarkan *Persona-Based Usability Walkthrough* terhadap 3 persona sasaran (**Analis TPID**, **Pedagang**, dan **Konsumen**) serta verifikasi skenario *end-to-end* (`T1`–`T5`), aplikasi publik `https://cabai-medan-k25.streamlit.app/` telah memenuhi seluruh kebutuhan analitik dan prediksi harga cabai merah keriting Kota Medan dengan alur navigasi jelas, tampilan konsisten, dan **0 eksepsi** di seluruh 5 halaman.
- Seluruh temuan utama kegunaan dan standar teknis antarmuka telah berhasil ditindaklanjuti secara nyata pada **PR #17 (`K8`)** sebelum penetapan *Code Freeze* (`v1.0-final`).

### 5.2 Keterbatasan Evaluasi & Rekomendasi Lanjutan
1. **Validasi Lapangan Skala Lebih Besar (*Formal SUS*):** Evaluasi pada tahap tugas akhir ini dilakukan berbasis simulasi skenario 3 persona dan pengujian fungsional aplikasi live secara menyeluruh. Pada tahap adopsi operasional, disarankan pelaksanaan uji kepuasan lapangan formal menggunakan kuesioner *System Usability Scale* (SUS) bersama staf TPID/Dinas Ketahanan Pangan Kota Medan, pedagang Pasar Pusat/Petisah, serta konsumen rumah tangga nyata.
2. **Penyempurnaan Teknis *Backlog* Minor Pasca-CP5:**
   - Memindahkan mekanisme pembaruan `st.session_state` pada tombol `Reset Filter Global` di `app/utils.py` ke callback `on_click` pada rilis pemeliharaan berikutnya untuk menjamin kompatibilitas penuh saat tombol reset ditekan berulang pada versi Streamlit terbaru (`1.67+`).
   - Menambahkan tata letak adaptif khusus layar ponsel (*mobile-friendly KPI grid*) serta spanduk peringatan otomatis apabila `Akumulasi_Hujan_7H > 100 mm` atau rasio harga Pasar Tradisional/Produsen melewati `1,80×`.
