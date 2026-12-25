# Analisis Kinerja PHY Layer dan MAC Layer pada Downlink 5G NR Non-Terrestrial Network Menggunakan Model Kanal 3GPP TR 38.811

**Muhammad Nizham Firdaus** · Program Studi Teknik Elektro S1, Fakultas Teknik, Universitas Riau

Bagaimana kualitas sambungan berubah saat satelit bergerak? Bagaimana beban trafik dan pengiriman ulang memengaruhi layanan yang diterima pengguna? Penelitian ini menghubungkan pengukuran lapisan fisik (PHY) dengan kinerja kendali akses medium (MAC) dan penerimaan paket aplikasi pada arah turun (*downlink*).

**Mulai dari [galeri hasil](06-Documentation/Galeri/README.md)** untuk melihat delapan grafik pilihan dan indeks 24 gambar Bab IV. Untuk memeriksa satu kasus tanpa menjalankan simulator, buka [panduan indeks](06-Documentation/Indeks/PANDUAN-INDEKS.md).

## Peta penelitian

Semua pengujian memakai sembilan elevasi acuan, 10° hingga 90° dengan langkah 10°. Elevasi acuan ditetapkan pada awal simulasi. Elevasi aktual berubah sepanjang lintasan satelit LEO pada ketinggian 600 km.

| Pengujian | Pertanyaan | Kondisi | Keanggotaan | Rekap |
|---|---|---|---:|---|
| 1 · Radio | Bagaimana elevasi berkaitan dengan rugi propagasi, SINR, CQI dan BLER? | 1 UE, 0,1 Mbps, MCS adaptif, HARQ aktif | 9 × 5 = 45 | [Per replikasi](04-Simulation-Results/Rekap/P1-per-run.csv) · [Per elevasi](04-Simulation-Results/Pengujian-1/Combined45/RM1-summary-per-elevation.csv) |
| 2 · Layanan | Apa pengaruh jumlah UE dan beban terhadap goodput, delay dan utilisasi? | 5–30 UE dengan langkah 5, beban agregat 1,2 / 6 / 24 Mbps, MCS adaptif, HARQ aktif | 162 × 2 = 324 | [Run1](04-Simulation-Results/Rekap/P2-Run1-KPI.csv) · [Run2](04-Simulation-Results/Rekap/P2-Run2-KPI.csv) · [PHY Run1](04-Simulation-Results/Rekap/P2-Run1-PHY.csv) |
| 3 · Adaptasi | Apa perbedaan antara MCS tetap dan adaptif saat HARQ diubah? | 30 UE, 6 Mbps, MCS genap 0–28 atau adaptif, retransmisi HARQ aktif / nonaktif | 288 × 2 = 576 | [Run1](04-Simulation-Results/Rekap/P3-Run1-KPI.csv) · [Run2](04-Simulation-Results/Rekap/P3-Run2-KPI.csv) · [PHY dan layanan Run2](04-Simulation-Results/Pengujian-3/Run2/Tables/RM3-RUN2-PHY-LAYANAN-PER-KONDISI.csv) |

UE adalah terminal pengguna. MCS menentukan skema modulasi dan pengodean. HARQ menggabungkan umpan balik dan pengiriman ulang pada lapisan radio. **945 keanggotaan** mencakup **932 eksekusi unik** dan **13 penggunaan ulang** dari Pengujian 2 oleh Pengujian 3.

## Cara membaca hasil

| Tujuan | Langkah pertama |
|---|---|
| Membandingkan grafik dan tabel | [Galeri Bab IV](06-Documentation/Galeri/README.md) |
| Menemukan konfigurasi dan replikasi | [Indeks eksekusi](06-Documentation/Indeks/INDEKS-EKSEKUSI.csv) dan [contoh penelusuran](06-Documentation/Indeks/PANDUAN-INDEKS.md) |
| Memeriksa satuan, populasi dan kolom | [Kamus data dan asal tabel](06-Documentation/KAMUS-DATA.md) |
| Mempelajari implementasi | [Panduan program, dependensi dan batas reproduksi](06-Documentation/PANDUAN-PROGRAM.md) · [Program utama C++](01-Source-Code/scratch/ntn-rm1-main.cc) |

**Contoh pembacaan.** Pada Pengujian 3, bandingkan [cfg226 Run1](04-Simulation-Results/Pengujian-3/Run1/Cases/cfg226/metrics.json) dengan [cfg227 Run1](04-Simulation-Results/Pengujian-3/Run1/Cases/cfg227/metrics.json). Keduanya menggunakan MCS 6 pada elevasi acuan 50°. Retransmisi HARQ nonaktif pada kasus pertama dan aktif pada kasus kedua. Lihat Gambar 4.24 untuk konteks seluruh elevasi. Satu pasangan tidak mewakili semua kondisi.

## Lingkup dan batas penggunaan

Simulasi menggunakan ns-3 dengan identitas sumber **3.48** serta modul NR 5G-LENA berbasis **NR-v5.2 dalam pengembangan**, dengan perubahan lokal. Model kanal mengacu pada 3GPP TR 38.811. Pembawa DL menggunakan 2 GHz, lebar pita 30 MHz, FDD dan numerologi μ = 0. Paket UDP berukuran 1.200 byte. Dalam simulasi 10 detik, sumber aktif pada [1, 9) detik dan penerimaan susulan diamati pada [9, 10) detik.

- Hasil berasal dari simulasi pada kondisi yang diteliti. Pengukuran lapangan memerlukan pembuktian tersendiri.
- Tersedia 926 konfigurasi asli unik dan enam representasi parameter terpilih. Baca status setiap kasus pada indeks.
- Enam CSV di `04-Simulation-Results/Rekap/` adalah **tabel turunan**. Nilai ilmiah dan urutan baris dipertahankan. [Rincian kolom dan batas perbandingan](06-Documentation/KAMUS-DATA.md) menjelaskan penghilangan referensi lokal.
- Edisi ini menyediakan ringkasan hasil dan pilihan kode untuk dipelajari. Dependensi simulator, skrip dan trace mentah tidak lengkap. Build bersih serta reproduksi numerik penuh belum diuji.

## Sitasi dan atribusi

> Muhammad Nizham Firdaus. *Analisis Kinerja PHY Layer dan MAC Layer pada Downlink 5G NR Non-Terrestrial Network Menggunakan Model Kanal 3GPP TR 38.811*. Skripsi, Program Studi Teknik Elektro S1, Fakultas Teknik, Universitas Riau.

Saat menggunakan penelitian ini, sebutkan pengujian, konfigurasi, replikasi serta tabel atau gambar yang dirujuk. Untuk eksperimen lanjutan, jelaskan perubahan program dan parameter, lalu pisahkan hasil baru dari hasil penelitian asal.

Dokumen dan data merujuk pada penelitian tersebut. Kode yang disertakan memuat pemberitahuan kontributor masing-masing dan penanda `GPL-2.0-only`. Baca [teks lisensi kode](01-Source-Code/LICENSES/GPL-2.0-only.txt) serta [keterangan komponen](06-Documentation/PANDUAN-PROGRAM.md). Anjuran sitasi tidak mengubah ketentuan lisensi. Edisi ini tidak menetapkan lisensi tunggal untuk seluruh data, gambar dan dokumentasi.
