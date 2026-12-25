# Pelaksanaan skenario dan bukti konfigurasi

[Beranda](../README.md) · [Galeri](../06-Documentation/Galeri/README.md) · [Indeks](../07-Provenance/Indeks/PANDUAN-INDEKS.md) · [Kamus data](../06-Documentation/KAMUS-DATA.md) · [Program](../06-Documentation/PANDUAN-PROGRAM.md) · [Data mentah](../06-Documentation/RAW-DATA-GUIDE.md) · [Pengolahan](../05-Data-Processing/README.md)

Panduan ini menjelaskan hubungan masukan dan keluaran simulasi. Skrip pengendali historis bergantung pada susunan lingkungan penelitian dan belum memiliki bukti distribusi yang cukup. Direktori ini berisi panduan, tanpa skrip yang dapat dijalankan.

## Dari rancangan ke pengamatan

| Pertanyaan | Contoh P2 · cfg017 · Run2 | Yang perlu diperiksa |
|---|---|---|
| Apa yang dirancang? | [Konfigurasi](../02-Configuration/Pengujian-2/Run2/cfg017/configuration.json) | Elevasi, jumlah UE, laju agregat, seed dan nomor replikasi. |
| Apa yang bisa dibaca saat eksekusi? | [Atribut aktual](../02-Configuration/Pengujian-2/Run2/cfg017/actual-attributes.csv) | `gnb`, `bwp`, `attribute`, `value` dan `status`. Nilai yang hanya dikonfigurasi belum membuktikan nilai efektif. |
| Apa yang dicatat sumber trafik? | [Generator per UE](../02-Configuration/Pengujian-2/Run2/cfg017/generator-final.csv) | `total_UDP_Tx_bytes` dan `Tx_trace_attempts` mencatat sisi pengirim. Penerimaan perlu dilihat pada hasil. |
| Kapan peristiwa muncul? | [Tabel per detik](../04-Simulation-Results/Pengujian-2/Run2/Cases/cfg017/analysis-v2-final/per-second.csv) | Baca `bin_start_s` dan `window`. Pisahkan persiapan, aktivitas sumber dan penerimaan susulan. |
| Apa hasil kasusnya? | [Ringkasan kasus](../04-Simulation-Results/Pengujian-2/Run2/Cases/cfg017/metrics.json) | Bandingkan definisi indikator dengan [kamus data](../06-Documentation/KAMUS-DATA.md). |

## Geometri dan pencatatan

Gunakan [posisi UE](../02-Configuration/Geometry/batch-preparation-20261025/preflight/master-positions.csv), [pemetaan subset](../02-Configuration/Geometry/batch-preparation-20261025/preflight/subset-mapping.csv) dan [geometri terhadap waktu](../02-Configuration/Geometry/rm2-load-pilots-20261025/preflight/master-geometry-time.csv) sebagai konteks penempatan terminal. Nomor UE perlu dibaca dalam konteks skenario. Elevasi acuan di awal dan elevasi sesaat dapat berbeda.

Pengaturan pencatatan historis tersedia dalam [pengaturan pengamat B-startup](../02-Configuration/Master/research-versions/B-startup-20261028/observer-settings.json). Lihat [skema startup](../06-Documentation/Historical-Methods/B-startup-20261028/STARTUP-SCHEMA.md) untuk membedakan kejadian awal dan pengamatan aktif, serta [catatan domain analisis](../06-Documentation/Historical-Methods/B-startup-20261028/OFFLINE-CONTRACT-CORRECTION.md) untuk memahami batas prosedur pada varian tersebut. Istilah dan nama keluaran dalam catatan itu mengikuti lingkungan penelitian saat pencatatan.

## Membandingkan dua kondisi

Pada P3 Run1, mulai dari [cfg228](../02-Configuration/Pengujian-3/Run1/cfg228/configuration.json) dan [cfg229](../02-Configuration/Pengujian-3/Run1/cfg229/configuration.json). Keduanya menggunakan MCS 8, 30 UE, 6 Mbps dan elevasi awal 50°. Periksa kendali retransmisi HARQ dan cocokkan `RngRun`. Lanjutkan dengan [jejak peristiwa](../06-Documentation/RAW-DATA-GUIDE.md) untuk memeriksa proses transmisi.

Untuk menyiapkan eksperimen baru, tentukan dahulu varian dan kelengkapan sumber pada [panduan program](../06-Documentation/PANDUAN-PROGRAM.md). Jangan memperlakukan argumen historis pada konfigurasi sebagai perintah siap pakai. Bedakan keluaran penelitian lanjutan dari hasil tersimpan.
