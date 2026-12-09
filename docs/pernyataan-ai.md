# Pernyataan Penggunaan AI & Integritas Akademik — Kelompok 25

**Judul Proyek:** Integrasi Data Warehouse Skema Bintang dan Model Ensemble Berbasis Perubahan Harga Harian untuk Analitik serta Prediksi Harga Cabai Merah Keriting di Kota Medan  
**Mata Kuliah:** Proyek Terintegrasi Data Analitik (DALIS) & Data Science (DASI) — Institut Teknologi Del  
**Dosen Pengampu:** Oppir Hutapea, M.Kom  
**Anggota Tim:**
- **Dame Sisri Rumapea (41426085)** — Ketua Kelompok, Lead Data Analitik (DALIS) & Kontributor Lintas Lapisan DASI
- **Daniel Haganta Ginting (41426090)** — Project Manager & Lead Data Science (DASI)

---

## 1. Tujuan Pernyataan

Dokumen ini merupakan lampiran transparansi sesuai ketentuan integritas akademik mata kuliah mengenai penggunaan perangkat bantu AI generatif (*coding assistant* dan asisten penulisan) selama pelaksanaan proyek Minggu 1 hingga Minggu 15. Sesuai aturan perkuliahan, AI hanya dimanfaatkan sebagai alat bantu teknis dan penyuntingan, sementara perancangan arsitektur, keputusan metodologis, eksekusi kode, validasi metrik, interpretasi domain, dan pertanggungjawaban ilmiah sepenuhnya berada pada tim penulis.

---

## 2. Rincian Penggunaan Alat AI dan Verifikasi Manual

| Tahap Proyek | Alat AI yang Digunakan | Kegunaan Spesifik Bantuan AI | Pekerjaan & Verifikasi Manual oleh Tim |
|---|---|---|---|
| **Data Engineering & *Warehouse* (`etl/`, `warehouse/`)** | Antigravity AI Assistant | Bantuan penulisan *boilerplate* skrip ETL Python modular, *DDL constraint SQLite*, dan optimasi indeks kueri | Tim merancang skema bintang (`1` fakta, `3` dimensi), memverifikasi ulang seluruh data mentah PIHPS BI & Open-Meteo, memastikan 0 pelanggaran *foreign key* melalui `PRAGMA foreign_key_check`, serta memvalidasi kesesuaian 100% baris `v_harga_lengkap` terhadap `01_clean.csv` |
| **Pemodelan ML & Evaluasi (`notebooks/`, `models/`)** | Antigravity AI Assistant | Penulisan kerangka skrip `models/train.py`, penataan `TimeSeriesSplit`, eksperimen ablasi `run_ablation_m13`, serta fungsi ekspor grafik evaluasi `07_*.png` | Tim menetapkan aturan bebas *data leakage* (penghapusan kolom agregat $r = 0{,}9998$, pemisahan kronologis, target $\Delta y_t$, dan *in-fold target encoding*), mengeksekusi langsung `python models/train.py` & `nbclient`, serta memverifikasi seluruh angka metrik dan *residual* pada `models/metrics.json` |
| **Aplikasi Dashboard Streamlit (`app/`)** | Antigravity AI Assistant | Pembuatan komponen layout Streamlit, konfigurasi grafik interaktif Plotly, migrasi `use_container_width` $\to$ `width="stretch"`, dan penulisan skrip uji `AppTest` | Tim menguji langsung fungsionalitas 5 halaman secara lokal maupun pada deployment publik `https://cabai-medan-k25.streamlit.app/`, mengetes 5 skenario masukan baru, serta memeriksa keterbacaan visual oleh calon pengguna |
| **Dokumentasi & Tata Kelola GitHub (`docs/`, `reports/weekly/`)** | Antigravity AI Assistant | Penyusunan draf terstruktur `README.md`, `data-dictionary.md`, `model-card.md`, laporan kualitas data, laporan akhir bab DA/DS, dan laporan mingguan | Tim menelaah, mengoreksi tautan commit/PR aktual di GitHub, menjalankan seluruh *Pull Request* dengan proses *review & approve* antar-anggota, serta memastikan tidak ada angka yang dikarang |
| **Naskah Jurnal & Slide Presentasi (`paper/`, `docs/presentasi-*`)** | Antigravity AI Assistant | Penyuntingan tata bahasa akademik Bahasa Indonesia/Inggris, pengecekan konsistensi penomoran sitasi IEEE (`[1]`–`[25]`), serta penyusunan draf ringkasan slide CP5 | Tim memilih langsung jurnal target **Jurnal RESTI (SINTA 2)** di portal resmi SINTA/IAII, memverifikasi kecocokan seluruh angka tabel terhadap `metrics.json`, melakukan uji kemiripan teks (*similarity check*), dan menyusun presentasi bersama dosen pengampu |

---

## 3. Komitmen Integritas Akademik

1. **Kejujuran Data & Hasil Eksperimen:** Seluruh dataset (`6.352` baris bersih) berasal langsung dari sumber publik resmi PIHPS Nasional Bank Indonesia dan Open-Meteo (lisensi CC BY 4.0) tanpa manipulasi angka, dan seluruh metrik model bersumber langsung dari eksekusi pipeline `models/train.py`.
2. **Kepatuhan Sitasi & Orisinalitas:** Setiap rujukan metode, regulasi pangan, maupun studi terdahulu pada `paper/draf-lengkap.md` dicantumkan sumber aslinya sesuai gaya sitasi IEEE dan diaudit kemiripan teksnya pada `paper/laporan-similarity.md`.
3. **Pemahaman Penuh & Kesiapan Tanya Jawab Individu:** Kedua anggota tim memahami alur data, skema *Data Warehouse*, rancangan dashboard interaktif, logika pencegahan *data leakage*, formulasi target perubahan harian $\Delta y_t$, serta alasan pemilihan model terbaik, dan siap mempertanggungjawabkannya secara individu pada sesi tanya jawab presentasi akhir CP5.

---

Laguboti, Desember 2026  

**Tim Penyusun Kelompok 25:**  
1. Dame Sisri Rumapea (`41426085`)  
2. Daniel Haganta Ginting (`41426090`)
