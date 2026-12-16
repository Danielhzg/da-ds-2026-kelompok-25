# Laporan Mingguan - Kelompok 25 - Minggu ke-14

Periode : 07/12 - 13/12/2026
Status  : Hijau

## 1. Target vs capaian

| Target minggu ini | Status (selesai/sebagian/belum) | Bukti |
|---|---|---|
| Merge PR M13 Daniel (`paper/draf-lengkap-m13` & laporan M5–M8 `docs/laporan-mingguan-m05-m08`) ke `main` | selesai | [PR #15](https://github.com/Danielhzg/da-ds-2026-kelompok-25/pull/15) (`8d5c53e`) & [PR #16](https://github.com/Danielhzg/da-ds-2026-kelompok-25/pull/16) (`43f5120`) |
| `K8` — Perbaikan UI pasca-uji (`use_container_width` $\to$ `width="stretch"` 0 sisa, format `NumberColumn`) & audit kepatuhan RESTI (`paper/checklist-submission.md`) | selesai | [PR #17](https://github.com/Danielhzg/da-ds-2026-kelompok-25/pull/17) (`43f3370`, branch `feat/perbaikan-ui-m13`) |
| `K9` — Bab DA laporan akhir (`docs/bab_da_dame.md`), kerangka presentasi (`docs/outline-presentasi.md`), & slide CP5 (`docs/presentasi-cp5-kelompok-25.pdf`, 0,54 MB) | selesai | [PR #18](https://github.com/Danielhzg/da-ds-2026-kelompok-25/pull/18) (`098725e`, branch `docs/laporan-slide-m14`) |
| `D8` — Bab DS laporan akhir (`docs/bab_ds_daniel.md`), pernyataan AI (`docs/pernyataan-ai.md`), revisi `paper/draf-lengkap.md`, pra-audit `paper/laporan-similarity.md`, finalisasi `README.md`, & laporan M14 | selesai | [PR #19](https://github.com/Danielhzg/da-ds-2026-kelompok-25/pull/19) (`f03633d`, branch `docs/finalisasi-m14`) |
| `D9` (Persiapan Awal M15) — Konversi naskah Word 2 kolom Jurnal RESTI (`paper/naskah-final.docx`, 11 hal. A4) | selesai | [PR #20](https://github.com/Danielhzg/da-ds-2026-kelompok-25/pull/20) (`5025ba8`, branch `paper/naskah-final-docx`) |
| `K7` — Uji kegunaan aplikasi publik bersama pengguna (`docs/laporan-uji-pengguna.md`) | catatan penutup | Aplikasi live https://cabai-medan-k25.streamlit.app/; perbaikan UI (`K8`) sudah diterapkan di dashboard, laporan tertulis disusulkan Dame bila tersedia sebelum demo |
| Pemasangan tag *Code Freeze* (`v1.0-final`) pada `main` | selesai | Tag `v1.0-final` terpasang resmi di GitHub (`f03633d` + PR #20 ter-merge) |

## 2. Kontribusi anggota

| Nama | Tugas | Tautan commit/PR/issue | Jam kerja |
|---|---|---|---|
| Dame Sisri Rumapea | Review, Approve, & Merge PR #15 & PR #16; membersihkan 19 warning `use_container_width` di `app/` & memperbaiki format `NumberColumn` (`K8`); menyusun audit `paper/checklist-submission.md` (`K8`); menyusun `docs/bab_da_dame.md`, `docs/outline-presentasi.md`, & slide PDF CP5 (`K9`) | [PR #17](https://github.com/Danielhzg/da-ds-2026-kelompok-25/pull/17) (`d6b8bbf`, `d60fcf3`) & [PR #18](https://github.com/Danielhzg/da-ds-2026-kelompok-25/pull/18) (`7227b55`) | 10 jam |
| Daniel Haganta Ginting | Review PR #17 & PR #18; menyusun `docs/bab_ds_daniel.md` & `docs/pernyataan-ai.md`; merevisi kata kunci `paper/draf-lengkap.md` menjadi 6 frasa & pra-audit `paper/laporan-similarity.md`; memfinalisasi `README.md` dan menyusun laporan M14 (`D8`) | Branch `docs/finalisasi-m14` (`0fde5a1` & commit finalisasi); Review PR #17 & PR #18 | 8 jam |

## 3. Metrik minggu ini

- Aplikasi Streamlit 5/5 halaman (`app.py`, `01_Ringkasan_KPI`, `02_Analisis_Mendalam`, `03_Storytelling`, `04_Prediksi_Harga`) lolos `AppTest` dengan **0 eksepsi** dan **0 sisa pemanggilan `use_container_width`** pada branch `feat/perbaikan-ui-m13`.
- Ukuran slide presentasi CP5 (`docs/presentasi-cp5-kelompok-25.pdf`): **0,54 MB** (jauh di bawah batas 50 MB).
- Metrik model produksi (`Random Forest`, `warehouse/cabai_medan.db`): CV MAE **Rp2.298,16**, Test MAE **Rp3.335,39**, Test MAPE **6,85%**, Test $R^2 = 0{,}9092$ (hari tenang MAE **Rp1.289,10**, MAPE **3,36%**); kandidat ablasi M13 (`V2_MeanRev_14f_LGB`) Test MAE **Rp3.268,58**, Test MAPE **6,72%**, $R^2 = \mathbf{0{,}9122}$.

## 4. Progres jurnal

| Bagian naskah | Penanggung jawab | % selesai |
|---|---|---|
| Draf Lengkap & Naskah Word Jurnal RESTI (`paper/draf-lengkap.md` & `paper/naskah-final.docx`: 11 hal. A4 2 kolom, `[1]`–`[25]` IEEE sinkron 100%) | Daniel Haganta Ginting & Dame Sisri Rumapea | 100% (siap tinjau OJS) |
| Checklist *Author Guidelines* RESTI (`paper/checklist-submission.md`) | Dame Sisri Rumapea | 100% |
| Pra-audit orisinalitas (`paper/laporan-similarity.md`: pengulangan 10-gram `0,49%`, uji sampel frasa web `0` duplikasi verbatim, siap pindai Turnitin prodi) | Daniel Haganta Ginting | 100% (siap pindai Turnitin dosen/prodi) |

## 5. Kendala dan bantuan yang dibutuhkan

- Seluruh PR kode, model ML, aplikasi Streamlit 5 halaman, laporan akhir DA/DS, slide CP5, dan naskah Word Jurnal RESTI (`PR #5` s.d. `PR #20`) telah ter-merge rapi ke `main`.
- Mahasiswa tidak memiliki akun mandiri *Turnitin*, sehingga pemindaian resmi akan dijalankan melalui akun dosen/prodi sebelum pengunggahan OJS Jurnal RESTI.

## 6. Rencana minggu depan (Minggu 15: 14/12 - 20/12/2026 — CP5 Presentasi Akhir)

| Nama | Rencana tugas | Target Luaran |
|---|---|---|
| Daniel Haganta Ginting & Dame Sisri Rumapea | Tinjauan akhir `paper/naskah-final.docx` bersama dosen, pemindaian resmi *Turnitin/iThenticate* melalui akun institusi ($\le 20\%$), presentasi akhir **CP5** 12 menit + demo live `cabai-medan-k25.streamlit.app`, tanya jawab individu, serta *peer assessment* | `D9` & `K10` (CP5 & Naskah Final) |
