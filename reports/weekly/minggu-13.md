# Laporan Mingguan - Kelompok 25 - Minggu ke-13

Periode : 30/11 - 06/12/2026
Status  : Hijau

## 1. Target vs capaian

| Target minggu ini | Status (selesai/sebagian/belum) | Bukti |
|---|---|---|
| Eksperimen ablasi perbaikan model (`models/train.py`, *mean-reversion* bebas *leakage*, hapus fitur konstan) & integrasi tampilan di halaman prediksi (`04_Prediksi_Harga.py`) | selesai | Branch `paper/draf-lengkap-m13`, commit `95b931a` (`models/metrics.json` bersumber dari `warehouse/cabai_medan.db`) |
| Konsolidasi draf lengkap naskah **Jurnal RESTI (SINTA 2)** siap konsultasi dosen (`paper/draf-lengkap.md`, Abstrak $\le 250$ kata, 25 referensi IEEE terverifikasi) | selesai | Branch `paper/draf-lengkap-m13` (`paper/draf-lengkap.md`) |
| Penyelesaian laporan mingguan M5–M8 sesuai arahan dosen saat presentasi M12 | selesai (menunggu merge PR) | Branch `docs/laporan-mingguan-m05-m08` (commit `8f5c31c`, `minggu-05.md` s.d. `minggu-08.md`) |
| Uji kegunaan aplikasi publik bersama 3–5 calon pengguna (`K7`: `docs/laporan-uji-pengguna.md`) | proses | Aplikasi live https://cabai-medan-k25.streamlit.app/ siap diuji; dokumentasi dituntaskan akhir pekan oleh Dame |
| Perbaikan UI/UX pasca-uji pengguna (`app/pages/01..03`, migrasi `width="stretch"`) & daftar periksa kepatuhan template Jurnal RESTI (`K8`: `paper/checklist-submission.md`) | proses | Dituntaskan akhir pekan pada branch fitur oleh Dame sebelum Code Freeze M14 |
| Laporan mingguan periode Minggu ke-13 (`reports/weekly/minggu-13.md`) | selesai | Branch `paper/draf-lengkap-m13` (`reports/weekly/minggu-13.md`) |

## 2. Kontribusi anggota

| Nama | Tugas | Tautan commit/PR/issue | Jam kerja |
|---|---|---|---|
| Daniel Haganta Ginting | Menambahkan fungsi ablasi M13 (`run_ablation_m13`) pada `models/train.py` & menjalankan ulang pelatihan langsung dari SQLite `warehouse/cabai_medan.db`, menampilkan tabel hasil ablasi di `app/pages/04_Prediksi_Harga.py`, mengonsolidasikan `paper/draf-lengkap.md` (186 kata abstrak ID, 200 kata EN, 25 sitasi IEEE konsisten), serta menyusun `reports/weekly/minggu-13.md` | Branch `paper/draf-lengkap-m13` (commit `95b931a` & commit konsolidasi draf jurnal); PR `docs/laporan-mingguan-m05-m08` (`8f5c31c`) | 8 jam |
| Dame Sisri Rumapea | Melaksanakan uji kegunaan aplikasi publik (`K7`), menyusun perbaikan UI (`width="stretch"`) & `paper/checklist-submission.md` (`K8`), serta me-review & me-merge PR `docs/laporan-mingguan-m05-m08` dan PR `paper/draf-lengkap-m13` | Dijadwalkan selesai akhir pekan (5–6 Desember 2026) pada branch `docs/uji-pengguna-m12` & `feat/perbaikan-ui-m13` | 6 jam (berjalan) |

## 3. Metrik minggu ini

- Sumber pelatihan model resmi: **SQLite Warehouse (`warehouse/cabai_medan.db`, *view* `v_harga_lengkap`)**.
- Ringkasan 5 model utama (*Pasar Tradisional*, uji *out-of-time* `2025-01-01` s.d. `2026-01-29`, $n=282$):
  - **Random Forest** *(Model Terpilih via CV MAE)*: CV MAE **Rp2.298,16** ($R^2 = 0{,}9181$) | Test MAE **Rp3.335,39**, RMSE **Rp5.558,99**, MAPE **6,85%**, $R^2 = 0{,}9092$.
  - **LightGBM** *(Model Utama 12f)*: CV MAE **Rp2.304,08** | Test MAE **Rp3.322,42**, RMSE **Rp5.535,51**, MAPE **6,78%**, $R^2 = 0{,}9100$.
- **Sorotan Eksperimen Ablasi M13 (`eksperimen_ablasi_m13` di `models/metrics.json`):**
  - Menghapus fitur konstan `Level_Rantai_Pasok` (0,00%) serta menambahkan 3 fitur koreksi pasca-lonjakan bebas *leakage* ($\le t-1$: `Deviasi_Lag1_MA7`, `Momentum_Lag1_Lag5`, `Spread_Trad_PB_Lag1`):
  - **`V2_MeanRev_14f_LGB` (LightGBM 14 fitur):** CV MAE **Rp2.303,87** | Test MAE turun **Rp53,84/kg** ke **Rp3.268,58**, Test RMSE turun ke **Rp5.465,66**, Test MAPE **6,72%**, Test $R^2 = \mathbf{0{,}9122}$.
  - **`V0_Baseline_12f_RF` (Random Forest 12 fitur):** Tetap unggul di CV MAE (**Rp2.298,16** vs Rp2.303,87), sehingga tetap dipertahankan sebagai model produksi utama sesuai aturan seleksi bebas *leakage*.
- Uji fungsional Streamlit `AppTest` pada `app/pages/04_Prediksi_Harga.py`: **0 eksepsi**.

## 4. Progres jurnal

| Bagian naskah | Penanggung jawab | % selesai |
|---|---|---|
| Lembar Jurnal Target SINTA 2 — **Jurnal RESTI** (`paper/jurnal-target.md`) | Dame Sisri Rumapea | 100% |
| Draf Lengkap Terkonsolidasi (`paper/draf-lengkap.md`: Judul, Abstrak ID/EN $\le 250$ kata, Pendahuluan, Metode + Tabel Kualitas Data & Ablasi, Hasil 4 Tabel, Pembahasan, Kesimpulan, Etika AI, 25 Referensi IEEE) | Daniel Haganta Ginting & Dame Sisri Rumapea | 95% (siap konsultasi dosen) |
| Daftar Periksa *Author Guidelines* RESTI (`paper/checklist-submission.md`) | Dame Sisri Rumapea | Proses (akhir pekan M13) |

## 5. Kendala dan bantuan yang dibutuhkan

- Branch `docs/laporan-mingguan-m05-m08` (`minggu-05.md` s.d. `minggu-08.md`) masih menunggu proses review & merge oleh pasangan agar lengkap di `main`.
- Penyelesaian `K7` (laporan uji pengguna), `K8` (perbaikan warning `use_container_width` $\to$ `width="stretch"` dan checklist submission), serta *review/merge* PR `paper/draf-lengkap-m13` ditargetkan rampung akhir pekan ini sebelum memasuki pekan **Code Freeze (`v1.0-final`)** di Minggu ke-14.
- Konsultasi dengan dosen pengampu dijadwalkan awal Minggu ke-14 menggunakan `paper/draf-lengkap.md` guna memperoleh umpan balik sebelum finalisasi uji kemiripan teks (*similarity check* $\le 20\%$) dan konversi ke template Word resmi Jurnal RESTI.

## 6. Rencana minggu depan (Minggu 14: 07/12 - 13/12/2026 — Code Freeze)

| Nama | Rencana tugas | Target Luaran |
|---|---|---|
| Daniel Haganta Ginting | Menyusun ringkasan teknis DS (`docs/bab_ds_daniel.md`), pernyataan etika & AI (`docs/pernyataan-ai.md`), uji kemiripan teks (`paper/laporan-similarity.md` $\le 20\%$), finalisasi `README.md`, laporan M14, dan rilis tag **`v1.0-final`** | `D8` (Code Freeze) |
| Dame Sisri Rumapea | *Freeze* tampilan akhir *dashboard*, menyusun ringkasan teknis DA (`docs/bab_da_dame.md`), kerangka presentasi CP5 (`docs/outline-presentasi.md`), dan slide presentasi final (`< 50 MB`) | `K9` (Code Freeze) |
