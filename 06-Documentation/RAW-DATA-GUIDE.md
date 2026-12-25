# Membaca data mentah dan tabel per kejadian

[Beranda](../README.md) · [Galeri](Galeri/README.md) · [Indeks](../07-Provenance/Indeks/PANDUAN-INDEKS.md) · [Kamus data](KAMUS-DATA.md) · [Program](PANDUAN-PROGRAM.md) · [Skenario](../03-Simulation-Scripts/README.md) · [Pengolahan](../05-Data-Processing/README.md)

Mulai dari [indeks eksekusi](../07-Provenance/Indeks/INDEKS-EKSEKUSI.csv). Pilih pengujian, konfigurasi dan replikasi, lalu ikuti asal hasil jika `reuse=1`. Setiap eksekusi asal memiliki ringkasan dan tabel per detik. Jejak terperinci tersedia untuk sebagian kasus.

## Cakupan sampel

| Pengujian | Seri yang tersedia | Cakupan |
|---|---|---|
| P1 | Siklus hidup TB dan komponen propagasi | 45 eksekusi pada sembilan elevasi dan lima replikasi |
| P1 Run1 | Paket, PHY, MAC, alokasi dan tabel turunan | cfg001, cfg201, cfg401 pada 10°, 50° dan 90° |
| P2 Run1 | Paket, PHY, MAC, alokasi dan tabel turunan | cfg202, cfg204, cfg217, cfg219 pada 50°. Pasangan 5 dan 30 UE dengan 1,2 dan 24 Mbps |
| P3 Run1 | Paket, PHY, MAC, alokasi dan tabel turunan | 12 kondisi pada 50°, 30 UE dan 6 Mbps. MCS 0, 6, 8, 14, 28 dan adaptif dengan kedua status HARQ |
| P3 Run1 | Siklus hidup TB | Empat kondisi MCS 6 dan 8 pada tabel berikut |

Pengujian 2 dan 3 Run2 memiliki hasil dan rekap. Sebagian trace terperinci dilepas dalam prosedur penyimpanan historis HYBRID. Ringkasan tidak dapat memulihkan urutan lengkap peristiwa tersebut.

## Contoh pertama · P1 cfg001 Run1

| Berkas | Unit pembacaan |
|---|---|
| [Kejadian aplikasi](../04-Simulation-Results/Representative-Raw-Data/Pengujian-1/Run1/cfg001/application-events.csv) | Satu peristiwa. Gunakan `event`, `time_ns`, `ue` dan `sequence` dalam konteks kasus yang sama. |
| [Identitas dan delay paket](../04-Simulation-Results/Derived-Event-Data/Pengujian-1/Run1/cfg001/packet-delay-identity.csv) | Pasangan pengiriman dan penerimaan, dengan `tx_ns`, `rx_ns`, `delay_ns` serta jendela. |
| [Penerimaan radio](../04-Simulation-Results/Representative-Raw-Data/Pengujian-1/Run1/cfg001/RxPacketTrace.txt) | Pengamatan penerimaan dan dekode. Penerimaan pada lapisan radio berbeda dari penerimaan UDP. |
| [MAC DL](../04-Simulation-Results/Representative-Raw-Data/Pengujian-1/Run1/cfg001/NrDlMacStats.txt) dan [DCI di UE](../04-Simulation-Results/Representative-Raw-Data/Pengujian-1/Run1/cfg001/RxedUePhyDlDciTrace.txt) | Penjadwalan dan informasi kendali yang diterima. |
| [Sumber daya slot](../04-Simulation-Results/Representative-Raw-Data/Pengujian-1/Run1/cfg001/dl-slot-resources.csv) | Alokasi dalam slot. Bandingkan dengan [sumber daya per percobaan](../04-Simulation-Results/Derived-Event-Data/Pengujian-1/Run1/cfg001/waveform-resources-by-attempt.csv). |
| [Propagasi](../04-Simulation-Results/Representative-Raw-Data/Pengujian-1/Run1/cfg001/propagation-components.csv) | Rugi propagasi, gain antena, jarak, waktu geometris dan elevasi sesaat. |
| [Siklus hidup TB](../04-Simulation-Results/Representative-Raw-Data/Pengujian-1/Run1/cfg001/tb/tb-lifecycle.csv.gz) dan [Rangkaian percobaan](../04-Simulation-Results/Derived-Event-Data/Pengujian-1/Run1/cfg001/lineage-validation/attempt-chain.csv) | Urutan kejadian mentah dan hubungan antarkejadian yang sudah ditelusuri. |

Satuan `ns` menyatakan nanodetik. IMSI, RNTI dan UID pada trace merupakan pengenal dalam simulasi. Gunakan konteks koneksi dan identitas percobaan. Segmentasi dan penggabungan data membuat hubungan antara paket UDP dan TB tidak selalu satu banding satu.

## Contoh kedua · P3 Run1

| Kasus | MCS | Retransmisi HARQ | CSV gzip | CSV turunan | Ringkasan |
|---|---:|---|---|---|---|
| cfg226 | 6 | Nonaktif | [Kejadian TB](../04-Simulation-Results/Representative-Raw-Data/Pengujian-3/Run1/cfg226/tb/tb-lifecycle.csv.gz) | [Percobaan](../04-Simulation-Results/Derived-Event-Data/Pengujian-3/Run1/cfg226/lineage-validation/attempt-chain.csv) | [Hasil](../04-Simulation-Results/Pengujian-3/Run1/Cases/cfg226/metrics.json) |
| cfg227 | 6 | Aktif | [Kejadian TB](../04-Simulation-Results/Representative-Raw-Data/Pengujian-3/Run1/cfg227/tb/tb-lifecycle.csv.gz) | [Percobaan](../04-Simulation-Results/Derived-Event-Data/Pengujian-3/Run1/cfg227/lineage-validation/attempt-chain.csv) | [Hasil](../04-Simulation-Results/Pengujian-3/Run1/Cases/cfg227/metrics.json) |
| cfg228 | 8 | Nonaktif | [Kejadian TB](../04-Simulation-Results/Representative-Raw-Data/Pengujian-3/Run1/cfg228/tb/tb-lifecycle.csv.gz) | [Percobaan](../04-Simulation-Results/Derived-Event-Data/Pengujian-3/Run1/cfg228/lineage-validation/attempt-chain.csv) | [Hasil](../04-Simulation-Results/Pengujian-3/Run1/Cases/cfg228/metrics.json) |
| cfg229 | 8 | Aktif | [Kejadian TB](../04-Simulation-Results/Representative-Raw-Data/Pengujian-3/Run1/cfg229/tb/tb-lifecycle.csv.gz) | [Percobaan](../04-Simulation-Results/Derived-Event-Data/Pengujian-3/Run1/cfg229/lineage-validation/attempt-chain.csv) | [Hasil](../04-Simulation-Results/Pengujian-3/Run1/Cases/cfg229/metrics.json) |

Pada `tb-lifecycle.csv.gz`, satu baris menyatakan satu kejadian. Mulailah dengan `ordinal`, `time_ns` dan `event`, kemudian cocokkan `tb_uid`, `attempt_uid` dan `connection_epoch`. Baca `ndi`, `rv`, `mcs` dan `tbs` menurut jenis kejadian.

Pada `attempt-chain.csv`, satu baris mewakili satu percobaan yang ditelusuri. Gunakan `logicalTB` dan `attempt_uid` bersama penanda urutan untuk menghubungkan alokasi, transmisi, penerimaan, dekode dan umpan balik. Satu blok dapat memiliki beberapa percobaan.

Untuk pembacaan hemat ruang, pilih satu kasus, gunakan pembaca CSV yang mendukung gzip secara bertahap, lalu baca header dan sejumlah kecil baris dari awal. Tidak perlu mengekstrak seluruh koleksi. Bandingkan struktur dengan tabel turunan sebelum menafsirkan isi.
