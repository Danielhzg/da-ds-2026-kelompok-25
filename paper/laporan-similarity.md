# Laporan Pra-Audit Orisinalitas & Uji Kemiripan Teks (*Similarity Check*) — Kelompok 25

**Dokumen yang Diaudit:** `paper/draf-lengkap.md` (menuju `paper/naskah-final.docx`)  
**Jurnal Target:** **Jurnal RESTI (Rekayasa Sistem dan Teknologi Informasi)** — SINTA 2 (IAII, e-ISSN `2580-0760`)  
**Ambang Batas Kemiripan:** **$\le 20\%$** (ketentuan proyek & standar publikasi ilmiah)  
**Penanggung Jawab:** Daniel Haganta Ginting (`41426090`)  

---

## 1. Hasil Pra-Audit Orisinalitas & Konsistensi Internal (Otomatis, Minggu 14)

Sebelum berkas dikonversi ke template Word resmi Jurnal RESTI dan diunggah ke layanan *Turnitin* / *iThenticate* kampus, dilakukan pemeriksaan otomatis terukur pada draf lengkap `paper/draf-lengkap.md`:

| Indikator Pra-Audit (`paper/draf-lengkap.md`) | Hasil Terukur | Ketentuan / Target | Status |
|---|---|---|---|
| **Total kata keseluruhan berkas** | **5.153 kata** (badan tanpa pustaka: **4.506 kata**) | 4.000–7.500 kata (~6–12 hal. A4 RESTI) | Memenuhi |
| **Panjang Abstrak (ID / EN)** | **186 kata (ID)** · **200 kata (EN)** | Maksimal 250 kata per bahasa | Memenuhi |
| **Jumlah Kata Kunci / *Keywords*** | **6 frasa (ID)** · **6 frasa (EN)** | 3–6 frasa sesuai template RESTI | Memenuhi |
| **Blok narasi & paragraf utama** | **42 blok paragraf/daftar** (`4.526` token teks bagian 1–5) | Tersusun ulang dengan parafrasa mandiri | Memenuhi |
| **Pengulangan internal *10-word sliding window*** | **22 dari 4.517 *n-gram* (`0,49%`)** | Rendah (tidak menyalin-tempel blok kalimat antar-bab) | Sangat Baik |
| **Kelengkapan & sinkronisasi sitasi IEEE** | **25/25 referensi (`[1]`–`[25]`)** | 100% terpasang di teks & daftar pustaka ($\ge 20$) | Memenuhi |
| **Atribusi sumber data & kode** | **PIHPS BI** & **Open-Meteo (CC BY 4.0)** eksplisit di teks & etika | Bebas klaim data tak berizin | Memenuhi |

**Catatan Jujur Pra-Audit:** Pemeriksaan di atas mengukur orisinalitas struktur penulisan internal repositori dan kesiapan sitasi IEEE, **bukan pengganti** indeks kesamaan eksternal (*Similarity Index*) dari perangkat lunak *Turnitin* atau *iThenticate*.

---

## 2. Log Verifikasi Resmi *Turnitin* / *iThenticate* (Diisi Saat Unggah Portal Kampus M14–M15)

> **Instruksi Pengisian Final:** Setelah berkas `paper/naskah-final.docx` (dengan blok metadata awal dihapus) diunggah ke akun *Turnitin* / *iThenticate* Institut Teknologi Del, catat skor akhir dan lampirkan tautan/arsip bukti PDF hasil pemeriksaan di tabel berikut sebelum presentasi akhir CP5.

| Atribut Verifikasi Eksternal | Detail / Pengaturan Standar |
|---|---|
| **Alat Pemeriksa Resmi** | Turnitin / iThenticate (Portal Akademik IT Del) |
| **Berkas yang Diperiksa** | `paper/naskah-final.docx` (konversi final `paper/draf-lengkap.md` ke template RESTI) |
| **Status Saat Ini (Minggu 14)** | **Menunggu hasil unggah resmi Turnitin / iThenticate pada naskah `.docx` final** |
| **Pengaturan Filter Standar** | *Exclude bibliography = Yes*; *Exclude quotes = Yes*; *Small sources = Off* (transparan) |
| **Target Skor Maksimal** | **$\le 20\%$** |
| **Skor Kesamaan Eksternal (%)** | `[Diisi skor hasil Turnitin/iThenticate setelah konversi M15]` |
| **Tanggal Pemeriksaan Resmi** | `[DD/MM/2026]` |
| **Bukti Hasil (PDF / Tangkapan Layar)** | `[Simpan file bukti non-publik di lokal atau cantumkan nomor bukti untuk dosen]` |

---

## 3. Daftar Periksa Mitigasi Kemiripan Sebelum Submisi

- [x] Seluruh definisi metode (*Ridge Regression*, *Random Forest*, *XGBoost*, *LightGBM*, *star schema*, dan *asymmetric price transmission*) ditulis dalam kalimat parafrasa Bahasa Indonesia aktif yang merujuk sumber `[5]`–`[19]` tanpa menyalin definisi mentah kata per kata.
- [x] Seluruh metrik angka (`CV MAE`, `Test MAE`, `RMSE`, `MAPE`, $R^2$, analisis *residual*, dan ablasi M13) merupakan hasil eksekusi primer kelompok pada dataset Kota Medan (`6.352` baris) sehingga unik dari literatur sebelumnya.
- [x] Nama penulis, program studi, email korespondensi, dan kalimat template seremonial baru akan ditambahkan/disesuaikan saat menyusun `paper/naskah-final.docx`.
- [ ] Jalankan pemindaian resmi *Turnitin* / *iThenticate* pada `paper/naskah-final.docx` di awal Minggu ke-15, pastikan skor akhir $\le 20\%$, dan lakukan parafrasa ulang apabila masih ada paragraf dengan sorotan kemiripan beruntun ($\ge 10$ kata berturut-turut).
