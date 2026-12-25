# Kamus data dan asal tabel

[Beranda](../README.md) · [Galeri](Galeri/README.md) · [Indeks](../07-Provenance/Indeks/PANDUAN-INDEKS.md) · [Program](PANDUAN-PROGRAM.md) · [Data mentah](RAW-DATA-GUIDE.md) · [Skenario](../03-Simulation-Scripts/README.md) · [Pengolahan](../05-Data-Processing/README.md)

Mulailah dari [indeks eksekusi](../07-Provenance/Indeks/INDEKS-EKSEKUSI.csv). P1, P2 dan P3 berarti Pengujian 1, 2 dan 3. Satu kasus merujuk satu konfigurasi pada satu replikasi dalam suatu pengujian. Tabel per UE memerinci terminal dalam kasus itu. Ringkasan JSON menyimpan statistik kasus. Untuk menelusuri peristiwa individual, gunakan [sampel trace](RAW-DATA-GUIDE.md) pada kasus yang tersedia.

## Enam rekap turunan

CSV di `04-Simulation-Results/Rekap/` mempertahankan urutan baris serta teks setiap nilai pada kolom yang dipertahankan, termasuk satuan dan presisi. Referensi lokasi, identitas proses, hash sumber dan kolom pemantauan komputer yang tidak diperlukan untuk membaca hasil telah dikeluarkan sesuai isi tiap tabel. Tidak ada penghitungan ulang indikator.

| Tabel | Baris | Kolom awal untuk penelusuran |
|---|---:|---|
| [P1 per replikasi](../04-Simulation-Results/Rekap/P1-per-run.csv) | 45 | `run_id`, `RngRun`, `elevation_reference_t0_deg`. Sudut aktual minimum dan maksimum tersedia terpisah. |
| [P2 Run1](../04-Simulation-Results/Rekap/P2-Run1-KPI.csv) | 162 | `configuration_id`, `N` (jumlah UE), `aggregate_Mbps`, `elevation_deg` |
| [P2 Run2](../04-Simulation-Results/Rekap/P2-Run2-KPI.csv) | 162 | Kunci P2 dan `RngRun`. Periksa `status` dan `delay_n`. |
| [P2 PHY Run1](../04-Simulation-Results/Rekap/P2-Run1-PHY.csv) | 162 | Kasus Run1 yang sama. Baca `path_loss_DL_value`, `SINR_DL_value` dan `CQI_DL_value` beserta akhiran `_unit`, `_sample_count` dan `_status`. |
| [P3 Run1](../04-Simulation-Results/Rekap/P3-Run1-KPI.csv) | 288 | `configuration_id`, `DL_MCS`, `HARQ_global`, `reuse`. Replikasi ditentukan oleh tabel. |
| [P3 Run2](../04-Simulation-Results/Rekap/P3-Run2-KPI.csv) | 288 | `configuration_id`, `DL_MCS`, `HARQ_global_retx`, `reused` |

Baca CSV dengan pengurai yang mengenali tanda petik. Beberapa sel seperti `application_active_delay` memuat struktur bertingkat. Nilai kosong, `null`, `NA` dan statistik yang tidak terdefinisi harus dibedakan dari nilai nol. Periksa populasi sampel sebelum membandingkan dua kolom.

## Radio dan blok transport

Pada P1, `propagation_loss_active_mean_dB` menyatakan rugi propagasi dalam dB. `SINR_active_sample_mean_dB` adalah rata-rata sampel SINR dalam dB, berbeda dari SINR efektif. `CQI_active_sample_mean` adalah rata-rata indeks kualitas kanal. Ketiganya memakai [1, 9) detik. Lihat [statistik per metrik](../04-Simulation-Results/Aggregation-Evidence/Pengujian-1/Combined45/RM1-summary-long.csv) dan [rekap per elevasi](../04-Simulation-Results/Pengujian-1/Combined45/RM1-summary-per-elevation.csv). Setiap replikasi berbobot sama dalam rata-rata lima replikasi. CI 95% menyatakan ketidakpastian rata-rata antarreplikasi.

| Indikator | Populasi dan arti |
|---|---|
| BLER transmisi pertama | `first_NACK / first_decode` pada percobaan pertama blok transport (TB). Definisi untuk Gambar 4.1(d) mengacu pada `BLER_first_until10` selama [0, 10) detik. |
| BLER seluruh percobaan | `NACK / decode` mencakup dekode awal dan ulang. Penyebut sama dengan ACK + NACK hanya bila setiap dekode pada populasi dan jendela yang sama terhitung tepat sekali dalam kedua kategori itu, tanpa kategori lain. |
| Prediksi TBLER | `mean_predicted_TBLER` merangkum probabilitas kesalahan menurut model. BLER empiris memakai hasil dekode teramati. |
| Proporsi pengiriman ulang DL | Jumlah transmisi TB ulang dibagi jumlah transmisi TB baru dan ulang pada jendela yang sama. Gunakan pasangan `retx_TB_TX_observation` dan `new_TB_TX_observation` atau pasangan berakhiran `_active` dalam [P3 Run2 per kondisi](../04-Simulation-Results/Pengujian-3/Run2/Tables/RM3-RUN2-PHY-LAYANAN-PER-KONDISI.csv). Jendela gambar 4.24 belum terkonfirmasi. |

Rasio memerlukan penyebut positif. Pada [tabel hitungan P1](../04-Simulation-Results/Pengujian-1/Combined45/TB-counts-and-BLER-windows.csv), bedakan jendela pengamatan [0, 10) dari jendela aktif [1, 9). Statistik tersimpan untuk `BLER_first_until10` dan `BLER_first_active1to9` berimpit pada sembilan elevasi, tetapi definisi waktunya berbeda. BLER disimpan sebagai fraksi dan ditampilkan dalam persen pada 4.1(d). NACK pada satu percobaan belum menentukan kegagalan akhir TB. Satu paket aplikasi juga tidak harus bersesuaian dengan satu TB.

## Layanan dan sumber daya

- **Goodput aktif** memakai muatan yang diterima selama [1, 9) detik, dalam Mbps. Cari `goodput_active_Mbps` pada Run1 dan `goodput_Mbps` pada rekap utama P2/P3 Run2.
- **PDR** mencakup penerimaan aktif dan penerimaan susulan (*drain*) pada [9, 10) untuk paket yang dikirim oleh sumber aktif. Bandingkan `PDR_cohort_until_stop` di P2 Run1 dengan `PDR_cohort` pada Run2. Paket yang belum diterima saat simulasi berhenti dicatat pada tingkat aplikasi.
- **Delay aplikasi** diukur dari pengiriman hingga penerimaan paket. Untuk penerimaan aktif gunakan `application_delay_mean_ms` dan `application_delay_p95_ms` di P2 Run1, `delay_mean_ms` dan `delay_p95_ms` di Run2. P95 adalah persentil ke-95 per kasus. Delay kedatangan radio di P1 (`radio_delay_active_mean_ns`) berbeda dari delay aplikasi (ms) dan acuan geometris jarak dibagi kecepatan rambat.
- **Utilisasi DL** menyatakan bagian sumber daya data yang dialokasikan selama waktu aktif. Cari `resource_allocation_utilization` pada P2/P3 Run1 atau `active_data_allocation_utilization` dalam [contoh hasil P2 Run2](../04-Simulation-Results/Pengujian-2/Run2/Cases/cfg219/metrics.json).
- **Indeks Jain** mengukur pemerataan goodput antar-UE. Cari `Jain_active_stored` dan `Jain_status` pada P2 Run1 atau `Jain` di Run2. Periksa status ketersediaan saat semua goodput nol.

Untuk rincian per terminal, gunakan [P2 Run1](../04-Simulation-Results/Pengujian-2/Run1/Tables/per-UE-active-all162.csv), [P2 Run2](../04-Simulation-Results/Pengujian-2/Run2/Tables/KPI-MAIN-PER-UE.csv), [P3 Run1](../04-Simulation-Results/Pengujian-3/Run1/Tables/RM3-RngRun1-per-UE.csv) atau [P3 Run2](../04-Simulation-Results/Pengujian-3/Run2/Tables/KPI-MAIN-PER-UE.csv). Cocokkan kasus terlebih dahulu. Identitas UE berada dalam konteks simulasi tersebut.
