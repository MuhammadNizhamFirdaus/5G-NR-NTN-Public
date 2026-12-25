# Membaca program dan menyiapkan simulasi

[Beranda](../README.md) · [Galeri](Galeri/README.md) · [Indeks](../07-Provenance/Indeks/PANDUAN-INDEKS.md) · [Kamus data](KAMUS-DATA.md) · [Data mentah](RAW-DATA-GUIDE.md) · [Skenario](../03-Simulation-Scripts/README.md) · [Pengolahan](../05-Data-Processing/README.md)

**Status program.** Tersedia satu [program utama C++](../01-Source-Code/Base-B-startup-20261028/scratch/ntn-rm1-main.cc) dan 38 berkas pilihan dari modul NR. Kumpulan ini berguna untuk menelusuri implementasi. Menjalankan simulasi memerlukan pohon simulator lengkap dan revisi yang sesuai dengan kasus. Build dari lingkungan bersih belum diuji.

## Mulai dari satu kasus

1. Pilih [cfg226 Run1](../02-Configuration/Pengujian-3/Run1/cfg226/configuration.json) dan [cfg227 Run1](../02-Configuration/Pengujian-3/Run1/cfg227/configuration.json) pada P3. Lihat [indeks eksekusi](../07-Provenance/Indeks/INDEKS-EKSEKUSI.csv) untuk mencocokkan nomor replikasi, varian dan ringkasan hasil. Keduanya memakai MCS 6.
2. Di `ntn-rm1-main.cc`, cari `AddValue` lalu `Parse`. Telusuri `referenceElevationDeg` dan `numUes` untuk skenario. Periksa `useFixedMcs` sebelum membaca `fixedDlMcs`. Pisahkan pengaturan retransmisi `enableHarqReTx` dari pengaturan umpan balik `dlHarqFeedbackDisabled`.
3. Ikuti konfigurasi perangkat, aplikasi dan pencatatan sampai `Simulator::Run`. Bandingkan [hasil HARQ nonaktif](../04-Simulation-Results/Pengujian-3/Run1/Cases/cfg226/metrics.json) dan [hasil HARQ aktif](../04-Simulation-Results/Pengujian-3/Run1/Cases/cfg227/metrics.json) dengan [rekap P3 Run1](../04-Simulation-Results/Rekap/P3-Run1-KPI.csv). Gunakan [kamus data](KAMUS-DATA.md) untuk membedakan peristiwa transmisi dari hasil dekode.

## Lingkungan yang diperlukan

Identitas sumber dalam `VERSION` adalah **ns-3 3.48**. Sebutan historis ns-3.45 berasal dari nama direktori. Catatan modul menunjukkan **NR 5G-LENA v5.2 dalam pengembangan** dengan perubahan lokal. Revisi upstream yang sepenuhnya setara belum dipastikan. Lihat [lima varian historis](../07-Provenance/Indeks/INDEKS-VARIAN.csv) untuk konteks setiap kelompok hasil.

Untuk menjalankan kasus bila komponen lengkap tersedia, lakukan langkah berikut di lingkungan kerja terpisah.

1. Cocokkan pohon sumber dan modul NR dengan varian pada indeks. Siapkan compiler C++, CMake dan dukungan build ns-3 yang sesuai dengan revisi tersebut. Periksa modul mobilitas orbit, kanal NTN, antena, jaringan IP dan aplikasi UDP.
2. Pastikan header penelitian tersedia, termasuk `ntn-research-geometry.h`, `rm1-gain-collector.h` dan `rm2-load-observers.h`. Berkas pilihan juga merujuk `tb-acceptance-diag.h`, `rx-passive-diag.h`, `nr-renewal-diagnostics.h` dan `admission-window-diag.h`. Ketujuh header ini tidak disertakan. Kebutuhan kompilasi dapat berbeda menurut varian dan opsi diagnostik.
3. Gunakan sistem build pada pohon sumber yang cocok untuk mengonfigurasi modul, mengompilasi program di `scratch` dan memeriksa daftar argumen target. Jangan menumpuk berkas dari varian berbeda ke satu pohon. Tidak tersedia perintah sekali jalan yang sudah teruji untuk pilihan kode ini.
4. Untuk konfigurasi berstatus ASLI, cocokkan argumen yang diterima program, `seed` dan `RngRun` dengan rekaman kasus. Tentukan direktori keluaran baru. Simpan identitas revisi, parameter aktual dan hasil eksperimen lanjutan secara terpisah. Enam representasi turunan tidak memadai sebagai masukan eksekusi.

Skrip pengendali batch dan pengolahan historis bergantung pada lingkungan asal atau belum memiliki bukti izin distribusi yang cukup. Edisi ini tidak menyertakan skrip tersebut maupun seluruh trace mentah. Pembaca dapat memeriksa hasil tersimpan tanpa membangun simulator. Kesamaan numerik pada lingkungan lain belum teruji.

## Membandingkan implementasi

Program utama dipakai bersama. Untuk menafsirkan tabel di bawah, cocokkan nama varian di indeks dengan kolom sebelum dan sesudah. Setiap sisi ditentukan dari nama komponen dan SHA-256 isinya. Jika suatu berkas tidak berubah pada satu transisi, versi yang sama dapat tersimpan pada direktori basis atau varian lain.

Dari 26 pasangan perubahan yang terdokumentasi, 19 pasangan memiliki kedua sisi di edisi ini. Tujuh pasangan lain tidak disertakan. Gunakan tabel untuk pembacaan per komponen. Tabel ini tidak memuat seluruh pohon sumber.

### RM1-main-20261026 → B-startup-20261028

| Berkas | Versi awal | Versi berikutnya |
|---|---|---|
| nr-gnb-phy.cc | [Sebelum](../01-Source-Code/Historical-Variants/RM1-main-20261026/contrib/nr/model/nr-gnb-phy.cc) | [Sesudah](../01-Source-Code/Base-B-startup-20261028/contrib/nr/model/nr-gnb-phy.cc) |
| nr-mac-scheduler-ns3.cc | [Sebelum](../01-Source-Code/Historical-Variants/RM1-main-20261026/contrib/nr/model/nr-mac-scheduler-ns3.cc) | [Sesudah](../01-Source-Code/Base-B-startup-20261028/contrib/nr/model/nr-mac-scheduler-ns3.cc) |
| nr-spectrum-phy.cc | [Sebelum](../01-Source-Code/Historical-Variants/RM1-main-20261026/contrib/nr/model/nr-spectrum-phy.cc) | [Sesudah](../01-Source-Code/Base-B-startup-20261028/contrib/nr/model/nr-spectrum-phy.cc) |
| nr-ue-phy.cc | [Sebelum](../01-Source-Code/Historical-Variants/RM1-main-20261026/contrib/nr/model/nr-ue-phy.cc) | [Sesudah](../01-Source-Code/Base-B-startup-20261028/contrib/nr/model/nr-ue-phy.cc) |

### B-startup-20261028 → C-independent-DL-20261029

| Berkas | Versi awal | Versi berikutnya |
|---|---|---|
| nr-ue-phy.cc | [Sebelum](../01-Source-Code/Base-B-startup-20261028/contrib/nr/model/nr-ue-phy.cc) | [Sesudah](../01-Source-Code/Historical-Variants/C-independent-DL-20261029/contrib/nr/model/nr-ue-phy.cc) |
| nr-ue-phy.h | [Sebelum](../01-Source-Code/Base-B-startup-20261028/contrib/nr/model/nr-ue-phy.h) | [Sesudah](../01-Source-Code/Historical-Variants/C-independent-DL-20261029/contrib/nr/model/nr-ue-phy.h) |

### C-independent-DL-20261029 → C-admission-observation-20261030

| Berkas | Versi awal | Versi berikutnya |
|---|---|---|
| nr-spectrum-phy.cc | [Sebelum](../01-Source-Code/Base-B-startup-20261028/contrib/nr/model/nr-spectrum-phy.cc) | [Sesudah](../01-Source-Code/Historical-Variants/C-admission-observation-20261030/contrib/nr/model/nr-spectrum-phy.cc) |

### C-admission-observation-20261030 → RM2-teardown-fixedFDD-main-20261101-170614

| Berkas | Versi awal | Versi berikutnya |
|---|---|---|
| nr-gnb-mac.cc | [Sebelum](../01-Source-Code/Base-B-startup-20261028/contrib/nr/model/nr-gnb-mac.cc) | [Sesudah](../01-Source-Code/Historical-Variants/RM2-teardown-fixedFDD-main-20261101-170614/contrib/nr/model/nr-gnb-mac.cc) |
| nr-gnb-phy.cc | [Sebelum](../01-Source-Code/Base-B-startup-20261028/contrib/nr/model/nr-gnb-phy.cc) | [Sesudah](../01-Source-Code/Historical-Variants/RM2-teardown-fixedFDD-main-20261101-170614/contrib/nr/model/nr-gnb-phy.cc) |
| nr-harq-phy.cc | [Sebelum](../01-Source-Code/Base-B-startup-20261028/contrib/nr/model/nr-harq-phy.cc) | [Sesudah](../01-Source-Code/Historical-Variants/RM2-teardown-fixedFDD-main-20261101-170614/contrib/nr/model/nr-harq-phy.cc) |
| nr-harq-phy.h | [Sebelum](../01-Source-Code/Base-B-startup-20261028/contrib/nr/model/nr-harq-phy.h) | [Sesudah](../01-Source-Code/Historical-Variants/RM2-teardown-fixedFDD-main-20261101-170614/contrib/nr/model/nr-harq-phy.h) |
| nr-interference.cc | [Sebelum](../01-Source-Code/Base-B-startup-20261028/contrib/nr/model/nr-interference.cc) | [Sesudah](../01-Source-Code/Historical-Variants/RM2-teardown-fixedFDD-main-20261101-170614/contrib/nr/model/nr-interference.cc) |
| nr-interference.h | [Sebelum](../01-Source-Code/Base-B-startup-20261028/contrib/nr/model/nr-interference.h) | [Sesudah](../01-Source-Code/Historical-Variants/RM2-teardown-fixedFDD-main-20261101-170614/contrib/nr/model/nr-interference.h) |
| nr-phy.cc | [Sebelum](../01-Source-Code/Base-B-startup-20261028/contrib/nr/model/nr-phy.cc) | [Sesudah](../01-Source-Code/Historical-Variants/RM2-teardown-fixedFDD-main-20261101-170614/contrib/nr/model/nr-phy.cc) |
| nr-phy.h | [Sebelum](../01-Source-Code/Base-B-startup-20261028/contrib/nr/model/nr-phy.h) | [Sesudah](../01-Source-Code/Historical-Variants/RM2-teardown-fixedFDD-main-20261101-170614/contrib/nr/model/nr-phy.h) |
| nr-spectrum-phy.cc | [Sebelum](../01-Source-Code/Historical-Variants/C-admission-observation-20261030/contrib/nr/model/nr-spectrum-phy.cc) | [Sesudah](../01-Source-Code/Historical-Variants/RM2-teardown-fixedFDD-main-20261101-170614/contrib/nr/model/nr-spectrum-phy.cc) |
| nr-spectrum-phy.h | [Sebelum](../01-Source-Code/Base-B-startup-20261028/contrib/nr/model/nr-spectrum-phy.h) | [Sesudah](../01-Source-Code/Historical-Variants/RM2-teardown-fixedFDD-main-20261101-170614/contrib/nr/model/nr-spectrum-phy.h) |
| nr-ue-phy.cc | [Sebelum](../01-Source-Code/Historical-Variants/C-independent-DL-20261029/contrib/nr/model/nr-ue-phy.cc) | [Sesudah](../01-Source-Code/Historical-Variants/RM2-teardown-fixedFDD-main-20261101-170614/contrib/nr/model/nr-ue-phy.cc) |
| nr-ue-phy.h | [Sebelum](../01-Source-Code/Historical-Variants/C-independent-DL-20261029/contrib/nr/model/nr-ue-phy.h) | [Sesudah](../01-Source-Code/Historical-Variants/RM2-teardown-fixedFDD-main-20261101-170614/contrib/nr/model/nr-ue-phy.h) |

## Komponen pelengkap

| Fungsi | Implementasi | Deklarasi |
|---|---|---|
| Model sambungan NTN | [nr-ntn-link-models.cc](../01-Source-Code/Base-B-startup-20261028/contrib/nr/model/nr-ntn-link-models.cc) | [Header NTN](../01-Source-Code/Base-B-startup-20261028/contrib/nr/model/nr-ntn-link-models.h) |
| Model kesalahan | [nr-eesm-ir-t1.cc](../01-Source-Code/Base-B-startup-20261028/contrib/nr/model/nr-eesm-ir-t1.cc) | [Header EESM](../01-Source-Code/Base-B-startup-20261028/contrib/nr/model/nr-eesm-ir-t1.h) |
| Penjadwalan TDMA | [nr-mac-scheduler-tdma-rr.cc](../01-Source-Code/Base-B-startup-20261028/contrib/nr/model/nr-mac-scheduler-tdma-rr.cc) | [Header TDMA](../01-Source-Code/Base-B-startup-20261028/contrib/nr/model/nr-mac-scheduler-tdma-rr.h) |

## Atribusi kode

Implementasi menggunakan ns-3 dan modul NR 5G-LENA dari CTTC beserta kontribusi pengembang lain. Kredit pengembang, hak cipta dan penanda lisensi dipertahankan pada berkas terkait. Seluruh 39 berkas C++ dan header yang tersedia memuat `GPL-2.0-only`. Periksa [GNU General Public License versi 2](../01-Source-Code/LICENSES/GPL-2.0-only.txt), [teks ns-3](Simulator-Version/B-startup-20261028/LICENSE) dan [teks modul NR](Simulator-Version/B-startup-20261028/contrib/nr/LICENSE). Atribusi skripsi tidak mengalihkan kepemilikan kode pihak ketiga.
