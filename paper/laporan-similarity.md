# Laporan Pra-Audit Orisinalitas & Uji Kemiripan Teks (*Similarity Check*) — Kelompok 25

**Dokumen yang Diaudit:** `paper/naskah-final.docx` (konversi 11 halaman A4 dua kolom dari `paper/draf-lengkap.md`)  
**Jurnal Target:** **Jurnal RESTI (Rekayasa Sistem dan Teknologi Informasi)** — SINTA 2 (IAII, e-ISSN `2580-0760`)  
**Ambang Batas Kemiripan:** **$\le 20\%$** (ketentuan proyek & standar publikasi ilmiah)  
**Penanggung Jawab:** Daniel Haganta Ginting (`41426090`)  

---

## 1. Hasil Pra-Audit Orisinalitas & Verifikasi Frasa (Finalisasi 16 Desember 2026)

Pemeriksaan terukur dilakukan pada naskah sumber `paper/draf-lengkap.md` beserta berkas siap submisi `paper/naskah-final.docx`:

| Indikator Audit | Hasil Terukur | Ketentuan / Target | Status |
|---|---|---|---|
| **Format & panjang naskah Word final** | **11 halaman A4 dua kolom** (`5.153` kata di Markdown; badan tanpa pustaka `4.506` kata) | 6–12 halaman A4 (~4.000–7.500 kata) | Memenuhi |
| **Panjang Abstrak (ID / EN)** | **186 kata (ID)** · **200 kata (EN)** | Maksimal 250 kata per bahasa | Memenuhi |
| **Jumlah Kata Kunci / *Keywords*** | **6 frasa (ID)** · **6 frasa (EN)** | 3–6 frasa sesuai template RESTI | Memenuhi |
| **Blok narasi & paragraf utama** | **42 blok paragraf/daftar** (`4.526` token teks bagian 1–5) | Tersusun ulang dengan parafrasa mandiri | Memenuhi |
| **Pengulangan internal *10-word sliding window*** | **22 dari 4.517 *n-gram* (`0,49%`)** | Rendah (tidak menyalin-tempel blok kalimat antar-bab) | Sangat Baik |
| **Uji sampel frasa ke sumber web (16 Des 2026)** | **0 kecocokan salin-tempel verbatim** pada judul ID, abstrak EN, & pembuka Pendahuluan | Bebas duplikasi verbatim daring | Memenuhi |
| **Kelengkapan & sinkronisasi sitasi IEEE** | **25/25 referensi (`[1]`–`[25]`)** di teks dan daftar pustaka | Minimal 20–25 referensi sinkron | Memenuhi |
| **Atribusi sumber data & kode** | **PIHPS BI** & **Open-Meteo (CC BY 4.0)** eksplisit di teks & pernyataan etika | Bebas klaim data tak berizin | Memenuhi |

**Catatan Transparansi:** Pengukuran di atas memverifikasi keaslian redaksi internal (`0,49%` pengulangan *10-gram*), ketidakberadaan salin-tempel verbatim pada uji sampel frasa web, dan kelengkapan atribusi sitasi IEEE (`[1]`–`[25]`).

---

## 2. Prosedur Verifikasi *Turnitin* / *iThenticate* Institusi

Akun mahasiswa tidak memiliki akses mandiri ke portal *Turnitin* / *iThenticate* institusi, sehingga berkas **`paper/naskah-final.docx`** (`11` halaman A4 dua kolom, bersih dari metadata draf internal serta mencantumkan afiliasi resmi *Program Studi Sarjana Terapan (D-IV) Teknologi Rekayasa Perangkat Lunak, Institut Teknologi Del*) telah disiapkan dalam kondisi **siap pindai (*scan-ready*)** untuk verifikasi resmi melalui dosen pengampu atau akun *No Repository* program studi sebelum submisi ke OJS Jurnal RESTI.

| Atribut Verifikasi Eksternal | Spesifikasi Kesiapan Naskah |
|---|---|
| **Layanan Target Kampus** | Turnitin / iThenticate Portal Akademik IT Del (mode *No Repository* melalui dosen/prodi) |
| **Berkas Siap Pindai** | `paper/naskah-final.docx` (`1.132,8 KB`, 11 halaman A4 dua kolom) |
| **Pengaturan Filter Disarankan** | *Exclude bibliography = Yes*; *Exclude quotes = Yes*; *Small sources = Off* (transparan) |
| **Ambang Batas Target** | **$\le 20\%$** |
| **Status Kesiapan Pra-Submisi** | **Siap dipindai resmi bersama dosen pembimbing sebelum unggah ke OJS Jurnal RESTI** |

---

## 3. Daftar Periksa Mitigasi Kemiripan Sebelum Submisi OJS

- [x] Seluruh definisi metode (*Ridge Regression*, *Random Forest*, *XGBoost*, *LightGBM*, *star schema*, dan *asymmetric price transmission*) ditulis dalam kalimat parafrasa Bahasa Indonesia aktif yang merujuk sumber `[5]`–`[19]` tanpa menyalin definisi mentah kata per kata.
- [x] Seluruh metrik angka (`CV MAE`, `Test MAE`, `RMSE`, `MAPE`, $R^2$, analisis *residual*, dan ablasi M13) merupakan hasil eksekusi primer kelompok pada dataset Kota Medan (`6.352` baris) sehingga unik dari literatur sebelumnya.
- [x] Nama penulis, afiliasi resmi (*Program Studi Sarjana Terapan (D-IV) Teknologi Rekayasa Perangkat Lunak*), email korespondensi, blok metadata internal bersih, 4 tabel IEEE, Persamaan `(1)`, serta 4 gambar resolusi tinggi telah tersusun utuh pada `paper/naskah-final.docx`.
- [x] Uji sampel frasa utama ke sumber daring terkonfirmasi bebas duplikasi verbatim dan seluruh 25 sumber pustaka terpasang lengkap.
- [ ] Pemindaian *Turnitin* / *iThenticate* resmi ($\le 20\%$) melalui akun dosen/prodi sebelum menekan tombol *Submit* akhir pada OJS Jurnal RESTI.
