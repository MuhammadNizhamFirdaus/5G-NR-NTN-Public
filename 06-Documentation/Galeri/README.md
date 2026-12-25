# Galeri hasil simulasi · Bab IV

[Beranda](../../README.md) · [Indeks](../../07-Provenance/Indeks/PANDUAN-INDEKS.md) · [Kamus data](../KAMUS-DATA.md) · [Program](../PANDUAN-PROGRAM.md) · [Data mentah](../RAW-DATA-GUIDE.md) · [Skenario](../../03-Simulation-Scripts/README.md) · [Pengolahan](../../05-Data-Processing/README.md)

Delapan gambar pilihan memperkenalkan tiga pengujian. Indeks di bawah memuat seluruh 24 PNG dalam resolusi penuh. Tabel dan contoh kasus membantu penelusuran. Keterkaitan itu tidak membuktikan input persis skrip pembentuk gambar.

## Pengujian 1 · Kualitas radio dan lintasan

### Gambar 4.1 · Kualitas sambungan radio

![Empat panel terhadap elevasi awal memperlihatkan rugi propagasi dan SINR dalam dB, indeks CQI dan BLER transmisi pertama dalam persen.](Media/Bab-IV/gambar-4-01.png)

Baca keempat panel pada elevasi yang sama. Panel (d) memakai persen. Definisi skripsi untuk BLER transmisi pertama memakai [0, 10) detik. Kesamaan statistik dua jendela tidak mengidentifikasi seri yang dipakai untuk menggambar panel.

[Buka resolusi penuh](Media/Bab-IV/gambar-4-01.png) · [Rekap per elevasi](../../04-Simulation-Results/Pengujian-1/Combined45/RM1-summary-per-elevation.csv) · [BLER per jendela](../../04-Simulation-Results/Pengujian-1/Combined45/TB-counts-and-BLER-windows.csv)

### Gambar 4.2 · Waktu rambat dan Doppler

![Waktu rambat satu arah dalam milidetik dan rentang pergeseran Doppler downlink dalam kHz pada sembilan elevasi.](Media/Bab-IV/gambar-4-02.png)

Bandingkan waktu rambat radio dengan acuan geometris. Waktu ini berbeda dari waktu tunda aplikasi. Ringkasan kasus menyediakan acuan Doppler untuk 0–10 detik.

[Buka resolusi penuh](Media/Bab-IV/gambar-4-02.png) · [45 replikasi](../../04-Simulation-Results/Rekap/P1-per-run.csv) · [Contoh cfg001](../../04-Simulation-Results/Pengujian-1/Run1/Cases/cfg001/RM1-summary.json)

## Pengujian 2 · Trafik dan jumlah UE

### Gambar 4.4 · Goodput pada beban 6 Mbps

![Goodput agregat aktif dalam Mbps untuk enam jumlah UE pada beban total 6 Mbps, dengan garis acuan beban.](Media/Bab-IV/gambar-4-04.png)

Beban adalah laju agregat seluruh UE. Bandingkan jumlah UE pada elevasi yang sama.

[Buka resolusi penuh](Media/Bab-IV/gambar-4-04.png) · [Run1](../../04-Simulation-Results/Rekap/P2-Run1-KPI.csv) · [Run2](../../04-Simulation-Results/Rekap/P2-Run2-KPI.csv)

### Gambar 4.12 · Rata-rata dan P95 pada 30 UE

![Tiga panel waktu tunda dalam ms membandingkan rata-rata dan P95 pada 30 UE untuk beban 1,2, 6 dan 24 Mbps.](Media/Bab-IV/gambar-4-12.png)

Perhatikan perbedaan skala vertikal. Pada panel 24 Mbps beberapa penanda berada di batas bawah area plot. Buka gambar penuh dan periksa P95 per kasus untuk N = 30. Jangan merata-ratakan P95 per UE.

[Buka resolusi penuh](Media/Bab-IV/gambar-4-12.png) · [Delay Run1](../../04-Simulation-Results/Rekap/P2-Run1-KPI.csv) · [Delay Run2](../../04-Simulation-Results/Rekap/P2-Run2-KPI.csv)

### Gambar 4.15 · Utilisasi pada beban 24 Mbps

![Utilisasi sumber daya downlink dalam persen menurut elevasi untuk 5 sampai 30 UE pada beban 24 Mbps.](Media/Bab-IV/gambar-4-15.png)

Untuk Run2, lihat `active_data_allocation_utilization` per kasus. Contoh cfg219 hanya mewakili 50°, 30 UE dan 24 Mbps.

[Buka resolusi penuh](Media/Bab-IV/gambar-4-15.png) · [Run1](../../04-Simulation-Results/Rekap/P2-Run1-KPI.csv) · [Contoh cfg219 Run2](../../04-Simulation-Results/Pengujian-2/Run2/Cases/cfg219/metrics.json)

## Pengujian 3 · MCS dan HARQ

### Gambar 4.19 · Goodput menurut MCS dan HARQ

![Sembilan panel goodput dalam Mbps membandingkan HARQ aktif dan nonaktif untuk MCS tetap dan adaptif.](Media/Bab-IV/gambar-4-19.png)

Setiap panel memuat satu elevasi. Bandingkan kedua status HARQ pada MCS yang sama. Kolom Ad. menunjukkan mode adaptif.

[Buka resolusi penuh](Media/Bab-IV/gambar-4-19.png) · [Run1](../../04-Simulation-Results/Rekap/P3-Run1-KPI.csv) · [Run2](../../04-Simulation-Results/Pengujian-3/Run2/Tables/RM3-RUN2-PHY-LAYANAN-PER-KONDISI.csv)

### Gambar 4.22 · Utilisasi menurut MCS dan HARQ

![Sembilan panel utilisasi downlink dalam persen menurut MCS dan status HARQ untuk elevasi 10° sampai 90°.](Media/Bab-IV/gambar-4-22.png)

Gunakan pasangan pada elevasi dan MCS yang sama. Utilisasi mengacu pada alokasi sumber daya data DL selama jendela aktif.

[Buka resolusi penuh](Media/Bab-IV/gambar-4-22.png) · [Run1](../../04-Simulation-Results/Rekap/P3-Run1-KPI.csv) · [Run2](../../04-Simulation-Results/Pengujian-3/Run2/Tables/RM3-RUN2-PHY-LAYANAN-PER-KONDISI.csv)

### Gambar 4.24 · Pengiriman ulang blok downlink

![Sembilan panel proporsi pengiriman ulang blok downlink dalam persen menurut MCS, dengan HARQ nonaktif dan aktif.](Media/Bab-IV/gambar-4-24.png)

Penyebutnya adalah seluruh peristiwa transmisi baru dan ulang. Tabel Run2 menyediakan dua jendela. **Jendela aktual pembentukan Gambar 4.24 belum dapat dikonfirmasi.** BLER memakai peristiwa dekode.

[Buka resolusi penuh](Media/Bab-IV/gambar-4-24.png) · [Kedua jendela Run2](../../04-Simulation-Results/Pengujian-3/Run2/Tables/RM3-RUN2-PHY-LAYANAN-PER-KONDISI.csv) · [Definisi indikator](../KAMUS-DATA.md)

## Indeks lengkap Bab IV

Pilih nomor untuk membuka PNG asli. ★ menandai gambar pilihan. Pada **4.21 dan 4.23**, tanda silang berarti rata-rata tidak tersedia. Jangan membacanya sebagai nol. Untuk **4.19–4.24**, gunakan ukuran penuh agar label MCS dan legenda terbaca.

| Gambar | Pengujian | Keterangan |
|---|---|---|
| [4.1](Media/Bab-IV/gambar-4-01.png) ★ | 1 | Kualitas Sambungan Radio terhadap Sudut Elevasi Acuan pada Pengujian 1. (a) Path loss, (b) SINR, (c) CQI, dan (d) BLER Transmisi Pertama |
| [4.2](Media/Bab-IV/gambar-4-02.png) ★ | 1 | (a) Propagation Delay Satu Arah dan (b) Rentang Doppler Shift Downlink Selama 0–10 Detik pada Pengujian 1 |
| [4.3](Media/Bab-IV/gambar-4-03.png) | 2 | Goodput Agregat Aktif pada Beban 1,2 Mbps |
| [4.4](Media/Bab-IV/gambar-4-04.png) ★ | 2 | Goodput Agregat Aktif pada Beban 6 Mbps |
| [4.5](Media/Bab-IV/gambar-4-05.png) | 2 | Goodput Agregat Aktif pada Beban 24 Mbps |
| [4.6](Media/Bab-IV/gambar-4-06.png) | 2 | PDR pada Beban 1,2 Mbps |
| [4.7](Media/Bab-IV/gambar-4-07.png) | 2 | PDR pada Beban 6 Mbps |
| [4.8](Media/Bab-IV/gambar-4-08.png) | 2 | PDR pada Beban 24 Mbps |
| [4.9](Media/Bab-IV/gambar-4-09.png) | 2 | Mean Delay pada Beban 1,2 Mbps |
| [4.10](Media/Bab-IV/gambar-4-10.png) | 2 | Mean Delay pada Beban 6 Mbps |
| [4.11](Media/Bab-IV/gambar-4-11.png) | 2 | Mean Delay pada Beban 24 Mbps |
| [4.12](Media/Bab-IV/gambar-4-12.png) ★ | 2 | Rata-Rata dan P95 Waktu Tunda pada 30 UE |
| [4.13](Media/Bab-IV/gambar-4-13.png) | 2 | Downlink Resource Utilization pada Beban 1,2 Mbps |
| [4.14](Media/Bab-IV/gambar-4-14.png) | 2 | Downlink Resource Utilization pada Beban 6 Mbps |
| [4.15](Media/Bab-IV/gambar-4-15.png) ★ | 2 | Downlink Resource Utilization pada Beban 24 Mbps |
| [4.16](Media/Bab-IV/gambar-4-16.png) | 2 | Jain’s Fairness Index pada Beban 1,2 Mbps |
| [4.17](Media/Bab-IV/gambar-4-17.png) | 2 | Jain’s Fairness Index pada Beban 6 Mbps |
| [4.18](Media/Bab-IV/gambar-4-18.png) | 2 | Jain’s Fairness Index pada Beban 24 Mbps |
| [4.19](Media/Bab-IV/gambar-4-19.png) ★ | 3 | Goodput Agregat Aktif menurut Indeks MCS dan Status HARQ pada Elevasi 10°–90° |
| [4.20](Media/Bab-IV/gambar-4-20.png) | 3 | PDR menurut Indeks MCS dan Status HARQ pada Elevasi 10°–90° |
| [4.21](Media/Bab-IV/gambar-4-21.png) | 3 | Mean Delay menurut Indeks MCS dan Status HARQ pada Elevasi 10°–90° |
| [4.22](Media/Bab-IV/gambar-4-22.png) ★ | 3 | Downlink Resource Utilization menurut Indeks MCS dan Status HARQ pada Elevasi 10°–90° |
| [4.23](Media/Bab-IV/gambar-4-23.png) | 3 | Jain’s Fairness Index menurut Indeks MCS dan Status HARQ pada Elevasi 10°–90° |
| [4.24](Media/Bab-IV/gambar-4-24.png) ★ | 3 | Proporsi Pengiriman Ulang Blok Downlink menurut Indeks MCS dan Status HARQ pada Elevasi 10°–90° |

[Lampiran metodologis · Empat grafik historis P1](../../05-Data-Processing/README.md) · [Kembali ke beranda](../../README.md)
