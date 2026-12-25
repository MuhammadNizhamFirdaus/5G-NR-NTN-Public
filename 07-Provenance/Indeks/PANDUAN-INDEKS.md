# Menelusuri satu hasil

[Beranda](../../README.md) · [Galeri](../../06-Documentation/Galeri/README.md) · [Kamus data](../../06-Documentation/KAMUS-DATA.md) · [Program](../../06-Documentation/PANDUAN-PROGRAM.md) · [Data mentah](../../06-Documentation/RAW-DATA-GUIDE.md) · [Skenario](../../03-Simulation-Scripts/README.md) · [Pengolahan](../../05-Data-Processing/README.md)

Buka [indeks eksekusi](INDEKS-EKSEKUSI.csv) sebagai CSV UTF-8 dengan pemisah koma. Pertahankan ID sebagai teks. Baca `result_path_in_basis` dan `config_path_in_basis` dari **akar edisi ini**, sejajar dengan README utama. Nama kolom mengikuti indeks penelitian.

1. Pilih pengujian (`scenario`), ID konfigurasi (`configuration_id`) dan replikasi (`RngRun`). Ketiganya membedakan keanggotaan. `membership_id` unik untuk satu keanggotaan.
2. Cari `origin_execution_key` untuk mengetahui eksekusi asal. Setiap kunci memiliki tepat satu baris asal (`reuse=0`). Kolom `origin_scenario`, `origin_configuration_id` dan `origin_RngRun` menunjukkan kasus asal. Ikuti `result_path_in_basis` untuk membaca hasil.
3. Periksa `availability` sebelum memilih parameter. **ASLI** menyediakan berkas konfigurasi. **PARAMETER_TURUNAN** mengarahkan pembaca melalui `parameter_id` ke [enam objek JSON Lines](PARAMETER-TURUNAN.jsonl). Hanya satu rujukan konfigurasi yang terisi.
4. Cocokkan `variant` dengan [indeks varian](INDEKS-VARIAN.csv). Kolom `memberships`, `unique_executions` dan `reuse` memisahkan jumlah penggunaan, eksekusi asal dan penggunaan ulang.

## Tiga contoh

| Kasus | Cara memeriksa |
|---|---|
| P1 · cfg001 · Run1 | Baca [konfigurasi](../../02-Configuration/Pengujian-1/Run1/cfg001/configuration.json) dan [ringkasan hasil](../../04-Simulation-Results/Pengujian-1/Run1/Cases/cfg001/RM1-summary.json) bersama [rekap per replikasi](../../04-Simulation-Results/Rekap/P1-per-run.csv). Gunakan elevasi acuan 10° dan `RngRun=1` untuk menemukan baris yang sesuai. |
| P3 · cfg018 · Run1 | Cari pasangan P2 dan P3. Kedua label historis merujuk [satu hasil asal di P2](../../04-Simulation-Results/Pengujian-2/Run1/Cases/cfg018/metrics.json). Periksa `historical_label`, `reuse` dan kunci asal sebelum menghitung eksekusi. |
| cfg268 · Run1 | Bandingkan [hasil P2](../../04-Simulation-Results/Pengujian-2/Run1/Cases/cfg268/metrics.json) dengan [hasil P3](../../04-Simulation-Results/Pengujian-3/Run1/Cases/cfg268/metrics.json). Varian, eksekusi dan ID parameter keduanya berbeda. Gunakan objek turunan masing-masing. |

## Cakupan

P1 memuat 45 keanggotaan. P2 memuat 162 dan P3 memuat 288 per replikasi pada Run1 dan Run2. Dari 945 keanggotaan, 13 menggunakan hasil P2 di P3 (4 pada Run1 dan 9 pada Run2). Untuk menghitung eksekusi tanpa duplikasi gunakan 932 kunci asal. Untuk menelusuri desain setiap pengujian pertahankan semua keanggotaan.

Sebanyak 939 keanggotaan mengarah ke 926 konfigurasi asli unik. Enam kasus lain adalah P2 Run1 cfg267, cfg268, cfg269 dan cfg310, P2 Run2 cfg410, serta P3 Run1 cfg268. Hasil keenamnya tersedia. Parameter turunan memuat pilihan nilai rancangan saja. Nilai aktual perlu bukti pengamatan tersendiri.

Baca `parameter_rancangan` bersama `satuan` pada objek yang sama. `referenceElevationDeg` dalam derajat, `ueHeightM` dalam meter, `aggregate_Mbps` untuk seluruh UE dan `perUE_Mbps` per UE. `UDP_bytes` dalam byte dan waktu berakhiran `_s` dalam detik. `seed` adalah nilai awal generator acak, sedangkan `RngRun` membedakan replikasi. Jangan gunakan objek turunan sebagai masukan langsung simulator.
