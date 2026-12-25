# Analisis Kinerja PHY Layer dan MAC Layer pada Downlink 5G NR Non-Terrestrial Network Menggunakan Model Kanal 3GPP TR 38.811

**Muhammad Nizham Firdaus**  
Program Studi Teknik Elektro S1 · Fakultas Teknik · Universitas Riau · 2026

Bagaimana sudut elevasi satelit memengaruhi kualitas sambungan? Apa yang berubah ketika lebih banyak terminal berbagi kanal, atau ketika pengiriman ulang diaktifkan? Tiga pengujian menghubungkan kondisi radio, keputusan penjadwalan dan hasil yang dialami pengguna.

**Akses cepat** · [Program utama](01-Source-Code/Base-B-startup-20261028/scratch/ntn-rm1-main.cc) · [Galeri Bab IV](06-Documentation/Galeri/README.md) · [Indeks eksekusi](07-Provenance/Indeks/INDEKS-EKSEKUSI.csv) · [Hasil P1](04-Simulation-Results/Rekap/P1-per-run.csv) · [Hasil P2](04-Simulation-Results/Rekap/P2-Run1-KPI.csv) · [Hasil P3](04-Simulation-Results/Rekap/P3-Run1-KPI.csv)

| Tujuan pembaca | Mulai di sini |
|---|---|
| Melihat delapan grafik pilihan dan indeks 24 gambar | [Galeri penelitian](06-Documentation/Galeri/README.md) |
| Menelusuri replikasi, konfigurasi dan asal hasil | [Panduan indeks](07-Provenance/Indeks/PANDUAN-INDEKS.md) |
| Memeriksa satuan, definisi dan contoh kolom | [Kamus data](06-Documentation/KAMUS-DATA.md) |
| Membaca data per paket, per blok atau per UE | [Panduan data mentah dan turunan](06-Documentation/RAW-DATA-GUIDE.md) |
| Menghubungkan konfigurasi dengan pelaksanaan | [Panduan skenario](03-Simulation-Scripts/README.md) |
| Mempelajari kode, dependensi dan perbedaan varian | [Panduan program](06-Documentation/PANDUAN-PROGRAM.md) |
| Memahami asal tabel dan grafik historis | [Pengolahan hasil](05-Data-Processing/README.md) |

## Daftar isi

1. [Deskripsi penelitian](#deskripsi-penelitian)
2. [Tujuan penelitian](#tujuan-penelitian)
3. [Lingkungan simulasi](#lingkungan-simulasi)
4. [Parameter utama penelitian](#parameter-utama-penelitian)
5. [Jenis pengujian](#jenis-pengujian)
6. [Indikator kinerja](#indikator-kinerja)
7. [Struktur repositori](#struktur-repositori)
8. [Lokasi kode program utama](#lokasi-kode-program-utama)
9. [Lokasi hasil simulasi](#lokasi-hasil-simulasi)
10. [Ketertelusuran hasil penelitian](#ketertelusuran-hasil-penelitian)
11. [Panduan penggunaan repositori](#panduan-penggunaan-repositori)
12. [Keterbatasan repositori](#keterbatasan-repositori)
13. [Lisensi dan atribusi](#lisensi-dan-atribusi)
14. [Informasi sitasi](#informasi-sitasi)

## Deskripsi penelitian

*Non-Terrestrial Network* (NTN) menggunakan wahana seperti satelit untuk menyediakan sambungan komunikasi. Penelitian ini memodelkan *downlink* (DL) *Fifth Generation New Radio* (5G NR) dari stasiun basis NR (*gNodeB*, gNB) pada satelit *Low Earth Orbit* (LEO) menuju perangkat pengguna (*User Equipment*, UE) di permukaan bumi. Satelit membawa muatan regeneratif sehingga sambungan radio NR berakhir di satelit.

Simulasi menggunakan ns-3 dan modul NR 5G-LENA dengan model kanal NTN yang mengacu pada laporan teknis 3GPP TR 38.811 dari *3rd Generation Partnership Project*. Pada lapisan fisik (*Physical Layer*, PHY), pengamatan mencakup rugi propagasi, kualitas sinyal, dan keberhasilan dekode. Pada lapisan *Medium Access Control* (MAC), penelitian mengamati alokasi sumber daya dan pengiriman ulang blok data. Statistik penerimaan paket di aplikasi melengkapi pengamatan kedua lapisan tersebut.

## Tujuan penelitian

1. Menganalisis pengaruh sudut elevasi terhadap kualitas sambungan radio.
2. Menganalisis pengaruh elevasi, jumlah UE, dan beban trafik terhadap kinerja layanan dan penggunaan sumber daya.
3. Membandingkan *Modulation and Coding Scheme* (MCS) tetap dan adaptif saat pengiriman ulang *Hybrid Automatic Repeat Request* (HARQ) aktif dan nonaktif.

## Lingkungan simulasi

| Komponen | Implementasi dan bukti |
|---|---|
| Lingkungan | Ubuntu (Linux), C++, CMake dan peluncur ns-3. Versi sistem operasi setiap eksekusi belum dipastikan. |
| Simulator | ns-3 cabang NTN, [VERSION](01-Source-Code/Base-B-startup-20261028/VERSION) **3.48**. Nama direktori lama ns-3.45 tidak menentukan versi sumber. |
| Modul NR | 5G-LENA berbasis NR-v5.2 dalam pengembangan, dengan perubahan lokal. Lihat [identitas varian](07-Provenance/Indeks/INDEKS-VARIAN.csv). |
| Orbit dan mobilitas | Orbit lingkaran LEO, `LeoCircularOrbitMobilityModel` dan UE diam. Lihat [posisi terminal](02-Configuration/Geometry/batch-preparation-20261025/preflight/master-positions.csv) dan [geometri sepanjang waktu](02-Configuration/Geometry/rm2-load-pilots-20261025/preflight/master-geometry-time.csv). |
| Kanal radio | `NTN-Suburban`, profil `sc9handset` dan model kanal 3GPP TR 38.811. Lihat [model sambungan NTN](01-Source-Code/Base-B-startup-20261028/contrib/nr/model/nr-ntn-link-models.cc). |
| Trafik | Paket periodik UDP. Laju per UE mengikuti konfigurasi dan interval pengiriman. |
| Model kesalahan | [NrEesmIrT1](01-Source-Code/Base-B-startup-20261028/contrib/nr/model/nr-eesm-ir-t1.cc) untuk PHY dan adaptasi modulasi dan pengodean. |
| Penjadwalan | [NrMacSchedulerTdmaRR](01-Source-Code/Base-B-startup-20261028/contrib/nr/model/nr-mac-scheduler-tdma-rr.cc) menggunakan pembagian waktu secara bergilir. |
| HARQ | 16 proses dikonfigurasi. Kendali retransmisi global `enableHarqReTx` terpisah dari kendali umpan balik DL. |
| Pengolahan | Python untuk pengumpulan dan agregasi. Pengujian 1 menggunakan SciPy untuk distribusi t dan Matplotlib untuk visualisasi historis. |

## Parameter utama penelitian

Tabel ini merangkum pengaturan bersama. Telusuri [program utama](01-Source-Code/Base-B-startup-20261028/scratch/ntn-rm1-main.cc), [contoh konfigurasi](02-Configuration/Pengujian-1/Run1/cfg001/configuration.json) dan [atribut yang tercatat](02-Configuration/Pengujian-1/Run1/cfg001/actual-attributes.csv). Baca kolom `status` untuk membedakan atribut yang terbaca saat eksekusi dari nilai rancangan.

| Parameter | Pengaturan bersama |
|---|---|
| Satelit dan terminal | Ketinggian orbit 600 km, tinggi UE 1,5 m |
| Frekuensi dan dupleks | DL 2 GHz, *uplink* (UL) 1,81 GHz, *Frequency Division Duplex* (FDD) |
| Lebar pita | Pembawa DL 30 MHz. BWP 0 (*Bandwidth Part*) untuk data DL juga selebar 30 MHz. |
| Numerologi | μ = 0, jarak antarsubpembawa 15 kHz, durasi slot 1 ms |
| Antena gNB dan UE | `ns3::UniformPlanarArray` 1 × 1 secara spasial, polarisasi ganda, dua elemen dan dua port. Model elemen `ns3::IsotropicAntennaModel`. Gain gNB 30 dBi, gain dasar UE 0 dBi dengan penyesuaian dinamis sesuai posisi UE dalam cakupan pancaran satelit. |
| Daya | Daya pancar PHY gNB sekitar 48,77 dBm per BWP, termasuk BWP 0 untuk DL. Profil menetapkan kerapatan *Equivalent Isotropically Radiated Power* (EIRP) satelit 34 dBW/MHz. Keduanya berbeda besaran dan satuan. |
| Elevasi referensi | 10°, 20°, 30°, 40°, 50°, 60°, 70°, 80°, 90° pada waktu awal. Elevasi aktual berubah sepanjang lintasan. |
| Paket | 1.200 byte per paket UDP, termasuk 12 byte untuk nomor urut dan cap waktu `SeqTs` |
| Waktu | Simulasi 10 s. Persiapan `[0, 1)` s, sumber aktif `[1, 9)` s, penerimaan susulan (*drain*) `[9, 10)` s. |
| Replikasi | `RngSeed = 1`. Nilai `RngRun` membedakan replikasi dalam setiap pengujian. |

**Propagasi dan Doppler.** Waktu rambat geometris menggunakan jarak gNB–UE dan kecepatan rambat. Pembanding Doppler Pengujian 1 memakai laju perubahan jarak sepanjang lintasan selama 0–10 s. Bandingkan [ringkasan satu kasus](04-Simulation-Results/Pengujian-1/Run1/Cases/cfg001/RM1-summary.json) dengan [komponen propagasi](04-Simulation-Results/Representative-Raw-Data/Pengujian-1/Run1/cfg001/propagation-components.csv).

## Jenis pengujian

Beban dalam tabel adalah laju agregat nominal. Jumlah paket diskret dalam jendela 8 s dapat membuat laju yang dihitung dari jumlah paket terkirim sedikit berbeda. Label historis `RM1`, `RM2`, dan `RM3` masing-masing merujuk pada Pengujian 1, 2, dan 3.

| Pengujian | UE | Beban agregat (Mbps) | MCS DL | Retransmisi HARQ | Konfigurasi | RngRun | Hasil |
|---|---:|---|---|---|---:|---|---:|
| Pengujian 1 | 1 | 0,1 | Adaptif | Aktif | 9 | 1–5 | 45 |
| Pengujian 2 | 5, 10, 15, 20, 25, 30 | 1,2 / 6 / 24 | Adaptif | Aktif | 162 | 1–2 | 324 |
| Pengujian 3 | 30 | 6 | 15 indeks tetap dan satu mode adaptif | Aktif dan nonaktif | 288 | 1–2 | 576 |

### Pengujian 1 — Pengaruh sudut elevasi terhadap kualitas sambungan radio

Satu UE menerima trafik dengan beban tetap. Masing-masing dari sembilan elevasi memiliki lima replikasi. Tabel per replikasi memuat nilai elevasi aktual dan jumlah sampel, sedangkan ringkasan per elevasi menyajikan statistik antarreplikasi dan interval kepercayaan 95%.

[Konfigurasi P1](02-Configuration/Pengujian-1/Run1/cfg001/configuration.json) · [45 hasil per replikasi](04-Simulation-Results/Rekap/P1-per-run.csv) · [Statistik per elevasi](04-Simulation-Results/Pengujian-1/Combined45/RM1-summary-per-elevation.csv)

### Pengujian 2 — Pengaruh elevasi, jumlah UE, dan beban trafik terhadap kinerja layanan dan penggunaan sumber daya

Pada setiap elevasi, enam pilihan jumlah UE dipasangkan dengan tiga beban agregat. Beban dibagi di antara UE. Tabel per kondisi menyajikan kinerja agregat, sedangkan tabel per UE memperlihatkan pembagian layanan di antara perangkat.

[Konfigurasi P2](02-Configuration/Pengujian-2/Run2/cfg017/configuration.json) · [Run1](04-Simulation-Results/Rekap/P2-Run1-KPI.csv) · [Run2](04-Simulation-Results/Rekap/P2-Run2-KPI.csv) · [PHY Run1](04-Simulation-Results/Rekap/P2-Run1-PHY.csv)

### Pengujian 3 — Perbandingan MCS tetap dan adaptif dengan HARQ aktif dan nonaktif

Pada setiap elevasi, 30 UE berbagi beban 6 Mbps. Indeks MCS DL tetap yang diuji ialah **0, 2, 4, 6, 8, 10, 12, 14, 16, 18, 20, 22, 24, 26, dan 28**. Setiap indeks dan mode adaptif dipasangkan dengan kedua status retransmisi HARQ. MCS UL tetap adaptif.

Untuk menentukan mode DL, baca `DL_MCS` bersama `FixedMcsDl`. Nilai `fixedDlMcs=14` pada perintah adaptif tidak mengunci MCS ketika `useFixedMcs=0` dan `fixedDlOnly=0`. Demikian pula, HARQ nonaktif di sini berarti retransmisi global dinonaktifkan. Pengaturan umpan balik DL dicatat tersendiri.

[Konfigurasi P3](02-Configuration/Pengujian-3/Run1/cfg226/configuration.json) · [Run1](04-Simulation-Results/Rekap/P3-Run1-KPI.csv) · [Run2](04-Simulation-Results/Rekap/P3-Run2-KPI.csv) · [Asal penggunaan ulang](07-Provenance/Indeks/PANDUAN-INDEKS.md)

## Indikator kinerja

Indikator kinerja utama (*Key Performance Indicators*, KPI) menggunakan populasi sampel yang berbeda. Periksa nama kolom, jumlah sampel, dan jendela yang menyertainya. Kolom fraksi dapat bernilai 0–1 meskipun suatu tabel menyajikannya dalam persen.

| Indikator | Satuan | Definisi operasional |
|---|---|---|
| *Path loss* DL | dB | Rata-rata komponen `propagation_loss_db` dari pengamatan propagasi DL pada jendela aktif. Sampel dapat mencakup kontrol dan data. Gain antena dan atenuasi gabungan dipisahkan. |
| *Signal-to-Interference-plus-Noise Ratio* (SINR) | dB | Rata-rata aritmetika sampel SINR dalam dB pada dekode data DL selama jendela aktif. Setiap dekode menyumbang satu sampel. |
| *Channel Quality Indicator* (CQI) | Indeks | Rata-rata CQI dari sampel dekode data DL pada jendela aktif. CQI menunjukkan kualitas kanal dan berbeda dari indeks MCS yang dipakai untuk mengirim data. |
| *Block Error Rate* (BLER) transmisi pertama | Fraksi atau % | Jumlah respons negatif (*negative acknowledgement*, NACK) pada dekode pertama dibagi jumlah dekode pertama, dengan *New Data Indicator* (NDI) = 1. BLER seluruh percobaan juga memasukkan dekode ulang. Keduanya berbeda dari kegagalan akhir setelah seluruh kesempatan retransmisi. |
| *Goodput* aktif | Mbps | Jumlah paket aplikasi yang diterima pada `[1, 9)` s dikalikan 1.200 byte dan 8 bit/byte, lalu dibagi 8 s dan 10⁶. Goodput di sini mencakup `SeqTs` dan berbeda dari *throughput* lapisan radio yang dapat mencakup header dan transmisi ulang. |
| *Packet Delivery Ratio* (PDR) | Fraksi atau % | Dari seluruh paket yang dikirim selama jendela aktif, bagian yang diterima sebelum 10 s, termasuk penerimaan susulan. Rasio penerimaan aktif saja memiliki pembilang berbeda. |
| *Mean delay* aplikasi | ms | Rata-rata selisih waktu terima dan cap waktu sumber untuk paket yang diterima saat aktif. Semua sampel paket digabung lintas UE sehingga bobot tiap UE mengikuti jumlah paket yang diterimanya. |
| Persentil ke-95 *delay* (p95) | ms | Setelah delay paket aktif diurutkan, ambil nilai pada peringkat ⌈0,95 × n⌉ dengan peringkat dimulai dari 1. Hitung per replikasi dari sampel paket. |
| *Downlink Resource Utilization* | Fraksi atau % | Jumlah RB-simbol teralokasi dibagi jumlah RB-simbol yang tersedia untuk data DL pada BWP 0 selama jendela aktif. Profil layanan menggunakan 160 *resource block* (RB) × 13 simbol data per slot selama 8.000 slot. |
| *Jain’s Fairness Index* | Tanpa satuan | Untuk `N` UE dan goodput aktif `gᵢ`, indeksnya `(Σgᵢ)² / (N × Σgᵢ²)`. Semua UE yang dituju ikut dihitung, termasuk UE dengan goodput nol. Indeks tidak terdefinisi jika penyebut nol. |
| Proporsi pengiriman ulang blok DL | Fraksi atau % | Jumlah transmisi ulang *transport block* (TB) dibagi jumlah transmisi TB baru dan ulang pada jendela yang sama. Unit hitungnya peristiwa transmisi radio. |
| *Propagation delay* | ns atau ms | Selang dari transmisi radio hingga sinyal tiba di penerima. Pembanding geometris menggunakan jarak dibagi kecepatan rambat. Waktu tunggu dan pemrosesan yang tercakup dalam delay aplikasi tidak diukur oleh indikator ini. |
| *Doppler shift* | Hz atau kHz | Pergeseran frekuensi orde pertama `f_D = −(f_c / c) × dr/dt`. Besaran `f_c` adalah frekuensi pembawa, `c` kecepatan rambat, dan `dr/dt` laju perubahan jarak. Jarak yang berkurang menghasilkan pergeseran positif. |

**Membaca jendela pengamatan.** Untuk BLER, bedakan kolom aktif `[1, 9)` s dari kolom observasi hingga 10 s, misalnya `BLER_first_active1to9` dan `BLER_first_until10` pada Pengujian 1. Untuk delay aplikasi, paket yang diterima saat *drain* dicatat terpisah. Tanpa paket diterima, mean dan p95 tidak terdefinisi. Pertahankan `NA` atau `null` sesuai sumber dan bedakan dari nol teramati.

Pada Gambar 4.1(d), definisi BLER transmisi pertama mengacu pada [0, 10) s. Untuk Gambar 4.24, **jendela aktual pembentukan gambar belum dapat dikonfirmasi**. Keduanya menggunakan populasi peristiwa berbeda. Lihat [kamus data](06-Documentation/KAMUS-DATA.md).

## Struktur repositori

| Lokasi | Isi yang tersedia |
|---|---|
| `01-Source-Code` | Program utama, komponen NR, pilihan berkas antarvarian dan teks lisensi kode. |
| `02-Configuration` | Geometri, atribut aktual, rekap generator dan konfigurasi asli yang tersedia. |
| `03-Simulation-Scripts` | [Panduan pelaksanaan skenario](03-Simulation-Scripts/README.md). Skrip eksekusi historis tidak disertakan. |
| `04-Simulation-Results` | Hasil per kasus, rekap, data per detik, sampel trace, tabel turunan dan grafik metodologis. |
| `05-Data-Processing` | [Dokumentasi pengolahan](05-Data-Processing/README.md) dan penelusuran tabel. Skrip pengolahan historis tidak disertakan. |
| `06-Documentation` | Galeri, definisi KPI, kamus, panduan teknis, catatan metode dan lisensi komponen. |
| `07-Provenance` | [Indeks hasil dan varian](07-Provenance/Indeks/PANDUAN-INDEKS.md), serta enam representasi parameter. |

## Lokasi kode program utama

Mulai dari [ntn-rm1-main.cc](01-Source-Code/Base-B-startup-20261028/scratch/ntn-rm1-main.cc). Program utama identik pada kelima varian menurut bukti historis. Perbedaan pada modul NR dan pustaka pendukung tetap penting. Cari `AddValue` dan `Parse` untuk menelusuri parameter, lalu ikuti konfigurasi kanal, UE, aplikasi dan pencatatan sampai `Simulator::Run`.

[Panduan program](06-Documentation/PANDUAN-PROGRAM.md) menghubungkan berkas sebelum dan sesudah perubahan yang tersedia. Direktori varian hanya memuat komponen pilihan. Jangan menumpuk semua varian ke satu instalasi.

## Lokasi hasil simulasi

| Fokus | Rekap | Rincian |
|---|---|---|
| P1 · kualitas radio | [Per replikasi](04-Simulation-Results/Rekap/P1-per-run.csv) · [Per indikator](04-Simulation-Results/Aggregation-Evidence/Pengujian-1/Combined45/RM1-summary-long.csv) | [Hitungan BLER](04-Simulation-Results/Pengujian-1/Combined45/TB-counts-and-BLER-windows.csv) · [Distribusi MCS](04-Simulation-Results/Pengujian-1/Combined45/MCS-distribution-per-run.csv) |
| P2 · trafik dan layanan | [Run1](04-Simulation-Results/Rekap/P2-Run1-KPI.csv) · [Run2](04-Simulation-Results/Rekap/P2-Run2-KPI.csv) | [Per UE Run1](04-Simulation-Results/Pengujian-2/Run1/Tables/per-UE-active-all162.csv) · [Per UE Run2](04-Simulation-Results/Pengujian-2/Run2/Tables/KPI-MAIN-PER-UE.csv) |
| P3 · MCS dan HARQ | [Run1](04-Simulation-Results/Rekap/P3-Run1-KPI.csv) · [Run2](04-Simulation-Results/Rekap/P3-Run2-KPI.csv) | [Per UE Run1](04-Simulation-Results/Pengujian-3/Run1/Tables/RM3-RngRun1-per-UE.csv) · [Per UE Run2](04-Simulation-Results/Pengujian-3/Run2/Tables/KPI-MAIN-PER-UE.csv) · [PHY dan layanan](04-Simulation-Results/Pengujian-3/Run2/Tables/RM3-RUN2-PHY-LAYANAN-PER-KONDISI.csv) |

Enam tabel di `04-Simulation-Results/Rekap` merupakan representasi turunan tanpa referensi lingkungan lokal. Urutan baris, isi sel ilmiah, satuan dan presisi dipertahankan. [Panduan pengolahan](05-Data-Processing/README.md) membedakan hasil per replikasi, agregat, data per UE dan grafik.

Di [galeri Bab IV](06-Documentation/Galeri/README.md), buka Gambar 4.12 dalam ukuran penuh untuk membedakan skala panel dan nilai dekat batas bawah. Tanda silang pada 4.21 dan 4.23 menunjukkan rata-rata tidak tersedia. Jangan menafsirkannya sebagai nol.

## Ketertelusuran hasil penelitian

Satu hasil dapat digunakan oleh lebih dari satu pengujian. Dari **945 keanggotaan**, terdapat **932 eksekusi unik** serta **13 penggunaan ulang** dari P2 oleh P3, empat pada Run1 dan sembilan pada Run2. Gunakan [indeks eksekusi](07-Provenance/Indeks/INDEKS-EKSEKUSI.csv) untuk membedakan keanggotaan dan asalnya. Semua eksekusi memiliki ringkasan hasil.

- 939 keanggotaan merujuk 926 konfigurasi asli unik.
- Enam keanggotaan lain merujuk [parameter rancangan terpilih](07-Provenance/Indeks/PARAMETER-TURUNAN.jsonl). Objek tersebut tidak dapat langsung dijalankan sebagai konfigurasi.
- Pada cfg018 Run1, dua label historis merujuk satu eksekusi. Pada cfg268 Run1, P2 dan P3 memakai dua eksekusi berbeda.

### Lima varian program

| Varian historis | Pemakaian pada hasil yang diterima |
|---|---|
| `RM1-main-20261026` | Pengujian 1 Run1–Run5 |
| `B-startup-20261028` | Sebagian Pengujian 2 Run1, sekaligus basis perbandingan sumber |
| `C-independent-DL-20261029` | Sebagian Pengujian 2 Run1 |
| `C-admission-observation-20261030` | Sebagian Pengujian 2 Run1 |
| `RM2-teardown-fixedFDD-main-20261101-170614` | Sebagian Pengujian 2 Run1, seluruh Pengujian 2 Run2 serta Pengujian 3 Run1 dan Run2 |

Cocokkan kolom `variant` pada indeks dengan [rekap varian](07-Provenance/Indeks/INDEKS-VARIAN.csv). Nomor replikasi saja tidak membedakan semua varian P2 Run1.

## Panduan penggunaan repositori

**Contoh untuk P2, cfg017, Run2** · Elevasi awal 10°, 30 UE, beban agregat 1,2 Mbps.

1. Temukan cfg017 di [tabel per kasus](04-Simulation-Results/Rekap/P2-Run2-KPI.csv) dan [rincian per UE](04-Simulation-Results/Pengujian-2/Run2/Tables/KPI-MAIN-PER-UE.csv).
2. Baca [konfigurasi](02-Configuration/Pengujian-2/Run2/cfg017/configuration.json), [atribut](02-Configuration/Pengujian-2/Run2/cfg017/actual-attributes.csv) dan [catatan generator](02-Configuration/Pengujian-2/Run2/cfg017/generator-final.csv).
3. Cocokkan [ringkasan JSON](04-Simulation-Results/Pengujian-2/Run2/Cases/cfg017/metrics.json) dengan [data per detik](04-Simulation-Results/Pengujian-2/Run2/Cases/cfg017/analysis-v2-final/per-second.csv). Periksa jendela pengamatan setiap metrik.
4. Ikuti [panduan indeks](07-Provenance/Indeks/PANDUAN-INDEKS.md) untuk menemukan eksekusi asal dan varian. Gunakan [peta kode](06-Documentation/PANDUAN-PROGRAM.md) saat mempelajari implementasi.

Untuk contoh penelusuran paket dan blok, mulai dari [panduan trace](06-Documentation/RAW-DATA-GUIDE.md). Data peristiwa tersedia untuk kasus terpilih.

## Keterbatasan repositori

- Kesimpulan berlaku pada lingkungan simulasi dan rentang parameter penelitian. Validasi lapangan memerlukan bukti terpisah.
- Edisi ini tidak mencakup instalasi simulator lengkap, semua header, skrip historis atau seluruh trace mentah. Build bersih dan reproduksi numerik penuh belum diuji.
- Rekap dan grafik dapat dibaca tanpa simulator. Tabel pendukung tidak dengan sendirinya membuktikan skrip atau masukan persis pembentuk grafik skripsi.

## Lisensi dan atribusi

Kode ns-3, NR 5G-LENA dan komponen pihak ketiga mengikuti ketentuan masing-masing. Kredit pengembang serta pemberitahuan hak cipta dipertahankan pada berkas kode. Periksa [lisensi ns-3](06-Documentation/Simulator-Version/B-startup-20261028/LICENSE), [lisensi NR](06-Documentation/Simulator-Version/B-startup-20261028/contrib/nr/LICENSE) dan [teks GPL versi 2](01-Source-Code/LICENSES/GPL-2.0-only.txt). Penanda `GPL-2.0-only` pada berkas kode yang disertakan tidak menetapkan lisensi umum bagi gambar, dokumentasi dan data penelitian.

## Informasi sitasi

> Muhammad Nizham Firdaus. 2026. *Analisis Kinerja PHY Layer dan MAC Layer pada Downlink 5G NR Non-Terrestrial Network Menggunakan Model Kanal 3GPP TR 38.811*. Skripsi, Program Studi Teknik Elektro S1, Fakultas Teknik, Universitas Riau.

Saat mengutip hasil, sebutkan nomor pengujian, konfigurasi, replikasi, indikator dan tabel atau gambar yang dirujuk. Dalam penelitian lanjutan, jelaskan perubahan kode maupun parameter, pisahkan temuan baru dari hasil asal dan pertahankan atribusi pengembang. Anjuran akademik ini tidak mengubah hak yang diberikan lisensi komponen.
