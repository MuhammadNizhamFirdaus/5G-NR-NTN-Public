# Dari hasil kasus ke tabel dan gambar

[Beranda](../README.md) · [Galeri](../06-Documentation/Galeri/README.md) · [Indeks](../07-Provenance/Indeks/PANDUAN-INDEKS.md) · [Kamus data](../06-Documentation/KAMUS-DATA.md) · [Program](../06-Documentation/PANDUAN-PROGRAM.md) · [Data mentah](../06-Documentation/RAW-DATA-GUIDE.md) · [Skenario](../03-Simulation-Scripts/README.md)

Dokumen ini memetakan hasil yang telah tersedia. Pengolahan historis menggunakan Python. Skrip pembentuk rekap dan grafik tidak disertakan. Tidak ada keharusan mengolah ulang data untuk mengikuti panduan ini.

## Memilih tingkat agregasi

| Pengujian | Titik awal | Rincian pembanding |
|---|---|---|
| P1 | [Rekap 45 eksekusi](../04-Simulation-Results/Rekap/P1-per-run.csv) | [Per detik](../04-Simulation-Results/Pengujian-1/Run1/Cases/cfg001/analysis-v2/per-second.csv) · [PHY per detik](../04-Simulation-Results/Pengujian-1/Run1/Cases/cfg001/RM1-PHY-per-second.csv) · [Per elevasi](../04-Simulation-Results/Pengujian-1/Combined45/RM1-summary-per-elevation.csv) |
| P2 | [Run1](../04-Simulation-Results/Rekap/P2-Run1-KPI.csv) dan [Run2](../04-Simulation-Results/Rekap/P2-Run2-KPI.csv) | [PHY Run1](../04-Simulation-Results/Rekap/P2-Run1-PHY.csv) · [Per UE Run1](../04-Simulation-Results/Pengujian-2/Run1/Tables/per-UE-active-all162.csv) · [Per UE Run2](../04-Simulation-Results/Pengujian-2/Run2/Tables/KPI-MAIN-PER-UE.csv) |
| P3 | [Run1](../04-Simulation-Results/Rekap/P3-Run1-KPI.csv) dan [Run2](../04-Simulation-Results/Rekap/P3-Run2-KPI.csv) | [PHY dan layanan Run2](../04-Simulation-Results/Pengujian-3/Run2/Tables/RM3-RUN2-PHY-LAYANAN-PER-KONDISI.csv) · [Jendela BLER cfg226 Run1](../04-Simulation-Results/Case-Statistics/Pengujian-3/Run1/cfg226/TB-and-BLER-windows.csv) |

Baca [definisi P1 Run1](../06-Documentation/KPI-Definitions/Pengujian-1/KPI-DEFINITIONS.md), [definisi P2 Run1](../06-Documentation/KPI-Definitions/Pengujian-2/Run1/KPI-DEFINITIONS.json) dan [definisi P3 Run2](../06-Documentation/KPI-Definitions/Pengujian-3/Run2/DEFINISI-KPI-RM3-RUN2.md) sesuai pengujian dan replikasi. Ketiganya merupakan dokumen historis. Nama berkas pendukung yang disebut di dalamnya dapat mengacu pada keluaran lama. Gunakan tautan pada halaman ini untuk materi yang tersedia di edisi ini.

### Jejak pembentukan rekap

Pada P1, `aggregate45.py` menyusun rekap lintas replikasi. Simpangan baku dan interval kepercayaan antarreplikasi menjawab pertanyaan yang berbeda dari sebaran sampel dalam satu eksekusi. Pada P2, `make_report.py` menggunakan hasil dan status penerimaan dari proses batch. Pada P3 Run2, `build_rm3_handover.py` berperan dalam penyiapan keluaran serah terima. Nama ini membantu mengenali metode historis. Masukan lengkap dan kemampuan menjalankan ulang prosedur tersebut belum dipastikan.

Enam rekap turunan mempertahankan seluruh baris data beserta urutannya. Kolom yang dikeluarkan meliputi rujukan berkas sumber, identitas proses internal, checksum rujukan dan catatan penggunaan komputer. Identitas kasus yang diperlukan pembaca tersedia melalui [indeks eksekusi](../07-Provenance/Indeks/INDEKS-EKSEKUSI.csv). Baca [kamus data](../06-Documentation/KAMUS-DATA.md) untuk membandingkan kolom antarreplikasi.

### Membaca pembanding Doppler

Lihat [acuan P1 sepanjang lintasan](../04-Simulation-Results/Pengujian-1/Combined45/physical-doppler-range-rate.csv) dan [contoh acuan P3 Run1](../04-Simulation-Results/Case-Statistics/Pengujian-3/Run1/cfg226/physical-Doppler-reference.csv). Impor kolom `contract` sebagai **teks** agar tanda minus di awal penjelasan rumus Doppler tidak ditafsirkan aplikasi lembar kerja sebagai awal formula. Nilai dan keterangan dipertahankan sesuai sumber.

## Lampiran metodologis · Pengujian 1

Keempat grafik di bawah berasal dari pengolahan historis 45 eksekusi. Lihat [galeri Bab IV](../06-Documentation/Galeri/README.md) untuk gambar yang digunakan dalam skripsi. Setiap tautan berikut membuka PNG historis terpisah.

| Grafik historis | Hal yang perlu dibandingkan |
|---|---|
| [Rugi propagasi](../04-Simulation-Results/Research-Figures/Pengujian-1/pathloss.png) | Rugi propagasi DL pada jendela aktif, dalam dB. |
| [SINR](../04-Simulation-Results/Research-Figures/Pengujian-1/sinr.png) | Rata-rata sampel SINR pada jendela aktif, dalam dB. |
| [CQI](../04-Simulation-Results/Research-Figures/Pengujian-1/cqi.png) | Rata-rata indeks dari sampel dekode. |
| [BLER](../04-Simulation-Results/Research-Figures/Pengujian-1/bler.png) | Empat seri dalam fraksi, mencakup transmisi pertama dan semua percobaan pada dua jendela. Panel 4.1(d) menampilkan BLER transmisi pertama dalam persen. |

Panel atas menunjukkan rata-rata antarreplikasi dan interval kepercayaan 95% Student-t. Panel bawah menunjukkan rentang elevasi aktual yang diamati. Baca [rentang tiap replikasi](../04-Simulation-Results/Aggregation-Evidence/Pengujian-1/Combined45/geometry-ranges-per-run.csv) bersama [statistik tiap indikator](../04-Simulation-Results/Aggregation-Evidence/Pengujian-1/Combined45/RM1-summary-long.csv). Kesamaan nilai pada dua seri tidak menentukan seri yang dipakai saat menyusun gambar akhir skripsi.
