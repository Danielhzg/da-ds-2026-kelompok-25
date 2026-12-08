# Daftar Periksa Kepatuhan Submisi (*Author Guidelines Checklist*) — Jurnal RESTI (SINTA 2)

Dokumen ini merupakan audit kepatuhan naskah lengkap [paper/draf-lengkap.md](draf-lengkap.md) terhadap *Author Guidelines* jurnal target terverifikasi pada [paper/jurnal-target.md](jurnal-target.md) sebagai prasyarat konsultasi dosen (Minggu 13), revisi dan uji kemiripan teks (Minggu 14), hingga submisi naskah final `paper/naskah-final.docx` (Minggu 15).

---

## 1. Identitas Naskah & Jurnal Target

| Komponen | Keterangan |
|---|---|
| **Judul (ID)** | Integrasi Data Warehouse Skema Bintang dan Model Ensemble Berbasis Perubahan Harga Harian untuk Analitik serta Prediksi Harga Cabai Merah Keriting di Kota Medan |
| **Judul (EN)** | *Integration of Star-Schema Data Warehouse and Daily Price-Change Ensemble Models for Price Analytics and Forecasting of Curly Red Chili in Medan City* |
| **Urutan Penulis** | 1) Dame Sisri Rumapea (41426085), 2) Daniel Haganta Ginting (41426090), 3) Oppir Hutapea |
| **Jurnal Target** | **Jurnal RESTI (Rekayasa Sistem dan Teknologi Informasi)** — e-ISSN `2580-0760` |
| **Penerbit & Peringkat** | Ikatan Ahli Informatika Indonesia (IAII) — Terakreditasi Nasional **SINTA 2** |
| **Portal OJS & Panduan** | `https://jurnal.iaii.or.id/index.php/RESTI/about/submissions` |
| **Sumber Draf yang Diaudit** | `paper/draf-lengkap.md` (konsolidasi Minggu 13, terhubung ke `models/metrics.json` & `warehouse/cabai_medan.db`) |
| **Tanggal Audit** | Minggu ke-13 (Desember 2026) |

---

## 2. Ringkasan Hasil Audit Kuantitatif `paper/draf-lengkap.md`

| Aspek Terukur | Hasil Audit Aktual | Standar Jurnal RESTI / Rubrik | Status |
|---|---|---|---|
| Panjang naskah keseluruhan | **5.152 kata** (~9–11 halaman A4 dua kolom) | 6–12 halaman A4 (maks. 15 hal.; ~4.000–7.500 kata) | Memenuhi |
| Panjang Abstrak (Indonesia) | **186 kata** | Maksimal 250 kata (1 paragraf terstruktur) | Memenuhi |
| Panjang Abstract (Inggris) | **200 kata** | Maksimal 250 kata (1 paragraf terstruktur) | Memenuhi |
| Jumlah Kata Kunci / *Keywords* | **7 frasa** (ID & EN) | Umumnya 3–6 kata kunci (sesuai template RESTI) | Perlu ringkas jadi 5–6 frasa |
| Kelengkapan bagian IMRaD | Judul ID/EN, Abstrak/Abstract, Pendahuluan, Metode, Hasil, Pembahasan, Kesimpulan, Ucapan Terima Kasih, Etika AI, Daftar Pustaka | Struktur lengkap IMRaD + pernyataan etika | Memenuhi |
| Jumlah & konsistensi sitasi IEEE | **25 referensi** (`[1]`–`[25]`), **100% sinkron** (0 sitasi yatim, 0 referensi tak dirujuk) | Gaya IEEE bernomor urut `[1]`, minimal 20–25 referensi | Memenuhi (jumlah & sinkronisasi) |
| Kemutakhiran referensi | **13/25 (52,0%)** terbit 2022–2026 ($\le 5$ thn); **17/25 (68,0%)** terbit 2016–2026 ($\le 10$ thn); 8 rujukan metodologi klasik | Minimal 80% rujukan primer 5–10 tahun terakhir & bertautan DOI | Perlu penguatan di revisi M14 |
| Jumlah Tabel | **4 tabel** (`Tabel 1`–`Tabel 4`), seluruhnya dirujuk di teks | Bernomor urut, judul di atas tabel, tanpa garis vertikal pada Word | Memenuhi (draf); format di `.docx` |
| Jumlah & kualitas Gambar | **4 gambar** (`Gambar 1`–`Gambar 4`), seluruh PNG tersedia di `docs/figures/` (`2657×940` s.d. `2880×1061` px; `145–595 KB`) | Resolusi tinggi ($\ge 300$ DPI), tajam terbaca, judul di bawah gambar | Memenuhi |

---

## 3. Checklist Kepatuhan *Author Guidelines* Jurnal RESTI

### A. Verifikasi Jurnal & Kesesuaian *Focus & Scope*
- [x] Jurnal target (**Jurnal RESTI**, e-ISSN `2580-0760`) terverifikasi aktif peringkat **SINTA 2** di portal SINTA Kemdiktisaintek dan diterbitkan resmi oleh IAII (`https://jurnal.iaii.or.id/index.php/RESTI`).
- [x] Topik naskah sesuai dengan *Focus & Scope* Jurnal RESTI (Rekayasa Sistem Informasi: *Data Warehouse* skema bintang, pipeline ETL, *decision support dashboard*; serta Kecerdasan Buatan / *Data Science*: *ensemble machine learning* dan peramalan deret waktu harga pangan).
- [x] Dua artikel contoh terbaru dari Jurnal RESTI telah ditinjau dan disitasi sebagai pembanding domain (`[20]` Rahmah et al., Vol. 8 No. 5, 2024; `[21]` Afandi & Supriyanto, Vol. 9 No. 4, 2025).
- [x] Jurnal menerapkan *double-blind peer review* (estimasi 4–12 minggu) dan transparan terhadap biaya (Rp0 untuk submisi/review; APC Rp8.500.000 hanya bila dinyatakan *Accepted*, diskon 10% anggota IAII).

### B. Struktur, Bahasa, & Format Template Resmi
- [x] Judul tersedia dalam Bahasa Indonesia dan Bahasa Inggris, ringkas, spesifik, serta mencerminkan kontribusi metode dan lokasi studi (Kota Medan).
- [x] Abstrak (186 kata) dan *Abstract* (200 kata) berada di bawah batas maksimal 250 kata serta memuat latar belakang, metode, hasil kuantitatif utama, dan kontribusi aplikasi.
- [x] Penulisan angka dan istilah Bahasa Indonesia konsisten (desimal koma pada teks ID, titik pada teks EN, cetak miring untuk istilah asing).
- [x] Struktur naskah lengkap mencakup Pendahuluan (dengan *research gap* dan 4 kontribusi eksplisit), Metode (2.1–2.4), Hasil (3.1–3.5), Pembahasan (4.1–4.5), dan Kesimpulan & Saran (5.1–5.2).
- [ ] **Revisi M14:** Pangkas jumlah kata kunci/keywords dari 7 frasa menjadi 5–6 frasa yang paling mewakili agar tepat mengikuti batas template resmi Jurnal RESTI.
- [ ] **Revisi M14:** Finalkan baris afiliasi penulis di naskah (mengganti penulisan gabungan `Sistem Informasi / Informatika` menjadi nama program studi resmi masing-masing penulis) serta lengkapi alamat surel penulis korespondensi dan ORCID (bila ada).
- [ ] **Revisi M14–M15:** Konversi penuh `paper/draf-lengkap.md` ke berkas `paper/naskah-final.docx` memakai template Word resmi Jurnal RESTI (ukuran A4, layout 2 kolom, jenis/ukuran huruf template, penomoran persamaan rata kanan `(1)`, serta penghapusan blok metadata internal baris 1–3).

### C. Tabel, Gambar, & Konsistensi Angka Eksperimen
- [x] Seluruh angka metrik 5 model utama (*Naive*, *Ridge*, *Random Forest*, *XGBoost*, *LightGBM*), 10 galat terbesar, *feature importance*, dan hasil eksperimen ablasi M13 (`V2_MeanRev_14f_LGB` Test MAE Rp3.268,58/kg; MAPE 6,72%; $R^2 = 0{,}9122$) telah diverifikasi 100% cocok dengan `models/metrics.json`.
- [x] Seluruh angka audit kualitas data (`10.437` baris mentah $\to$ `6.352` baris bersih, `1.970` sel `'-'`, `92` baris imputasi / `1,45%`, `0` pelanggaran *foreign key*) cocok dengan `docs/laporan-kualitas-data.md` dan `warehouse/cabai_medan.db`.
- [x] Keempat berkas gambar yang dirujuk (`07_perbandingan_5_model.png`, `07_top10_residual_dan_importance.png`, `07_diagnostik_prediksi_dan_residual.png`, `07_error_per_rezim_dan_bulan.png`) tersedia dengan resolusi tinggi (`>2600 px` lebar, `<600 KB`) dan siap ditempatkan di dokumen Word.
- [ ] **Revisi M14–M15:** Sisipkan keempat gambar langsung ke dalam `paper/naskah-final.docx` dengan keterangan (*caption*) resmi di bawah gambar serta hapus rujukan *path* berkas lokal (`docs/figures/...`) dari badan teks.
- [ ] **Revisi M14–M15:** Pastikan seluruh 4 tabel pada `paper/naskah-final.docx` mengikuti gaya tabel Jurnal RESTI (judul di atas tabel, hanya garis horizontal tipis tanpa garis vertikal, tidak terpotong antar-kolom/halaman).

### D. Sitasi IEEE & Kualitas Daftar Pustaka
- [x] Jumlah referensi mencapai **25 sumber** (`[1]`–`[25]`), melampaui batas minimal mata kuliah ($\ge 20$) maupun target awal RESTI.
- [x] Seluruh nomor sitasi `[1]` hingga `[25]` terpakai secara konsisten di dalam teks dan sesuai urutan penomoran IEEE.
- [ ] **Revisi M14:** Kelola seluruh daftar pustaka menggunakan *reference manager* (**Mendeley** atau **Zotero**) dengan gaya **IEEE** saat menyusun `paper/naskah-final.docx` sebagaimana disyaratkan Jurnal RESTI.
- [ ] **Revisi M14:** Tingkatkan proporsi artikel jurnal ilmiah primer terbit 5–10 tahun terakhir (dari saat ini 13/25 untuk 2022–2026 dan 17/25 untuk 2016–2026 menjadi $\ge 80\%$ referensi mutakhir) dengan menambahkan/memutakhirkan rujukan jurnal bereputasi serta melengkapi **DOI** aktif pada setiap artikel jurnal.

### E. Orisinalitas, *Similarity Check*, & Etika Penelitian
- [x] Pernyataan ketersediaan data, lisensi sumber data publik (PIHPS Bank Indonesia & Open-Meteo CC BY 4.0), dan pernyataan etika penggunaan AI generatif telah tercantum eksplisit pada draf naskah.
- [ ] **Target M14 (`D8`):** Jalankan pemeriksaan kemiripan teks (*Turnitin* / *iThenticate*) pada draf lengkap, pastikan skor kemiripan $\le 20\%$ (tanpa mengabaikan daftar pustaka/kutipan secara tidak wajar), dan simpan buktinya di `paper/laporan-similarity.md`.

### F. Persiapan *Double-Blind Peer Review* & Administrasi Submisi OJS
- [ ] **Target M15:** Siapkan salinan naskah teranonimkan (*blinded manuscript*) apabila diwajibkan pada tahap unggah OJS Jurnal RESTI (hapus nama penulis, afiliasi, ucapan terima kasih yang merujuk institusi secara langsung, serta ganti sitasi `[4]` repositori internal menjadi rujukan anonim saat proses *review*).
- [ ] **Target M15:** Lengkapi formulir persetujuan hak cipta / pernyataan keaslian naskah (*Author Statement / Copyright Transfer*) sesuai portal OJS RESTI.
- [ ] **Target M15:** Dapatkan persetujuan akhir dari seluruh penulis termasuk dosen pengampu/pembimbing (`Oppir Hutapea`) sebelum menekan tombol *Submit* di OJS.

---

## 4. Rencana Tindak Lanjut Revisi Sebelum Submisi Final (M14–M15)

| No | Item Revisi Spesifik (Hasil Audit M13) | Penanggung Jawab | Target |
|---|---|---|---|
| 1 | Konsultasi `paper/draf-lengkap.md` dan checklist ini kepada dosen pengampu untuk mencatat masukan metodologi & narasi | Dame & Daniel | Awal M14 |
| 2 | Penguatan daftar pustaka: tambah/mutakhirkan rujukan jurnal primer 2021–2026 bertautan DOI ($\ge 80\%$ mutakhir) & sinkronisasi ke Mendeley/Zotero (IEEE) | Dame & Daniel | M14 |
| 3 | Perapihan kata kunci (ringkas menjadi 5–6 frasa), finalisasi afiliasi program studi, email korespondensi, dan penghapusan *path* berkas lokal | Dame Sisri Rumapea | M14 |
| 4 | Uji kemiripan teks (*similarity check* $\le 20\%$) dan dokumentasi `paper/laporan-similarity.md` | Daniel Haganta Ginting | M14 |
| 5 | Konversi final ke template Word 2 kolom resmi Jurnal RESTI (`paper/naskah-final.docx`), validasi 4 tabel & 4 gambar resolusi tinggi, serta persetujuan akhir dosen | Daniel & Dame | M15 |
