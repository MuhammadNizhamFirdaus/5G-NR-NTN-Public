# Membaca program dan menyiapkan simulasi

[Beranda](../README.md) · [Galeri](Galeri/README.md) · [Indeks](Indeks/PANDUAN-INDEKS.md) · [Kamus data](KAMUS-DATA.md)

**Status program.** Tersedia satu [program utama C++](../01-Source-Code/scratch/ntn-rm1-main.cc) dan 13 berkas pilihan dari perubahan modul NR. Kumpulan ini berguna untuk menelusuri implementasi. Menjalankan simulasi memerlukan pohon simulator lengkap dan revisi yang sesuai dengan kasus. Build dari lingkungan bersih belum diuji.

## Mulai dari satu kasus

1. Pilih [cfg226 Run1](../02-Configuration/Pengujian-3/Run1/cfg226/configuration.json) dan [cfg227 Run1](../02-Configuration/Pengujian-3/Run1/cfg227/configuration.json) pada P3. Lihat [indeks eksekusi](Indeks/INDEKS-EKSEKUSI.csv) untuk mencocokkan nomor replikasi, varian dan ringkasan hasil. Keduanya memakai MCS 6.
2. Di `ntn-rm1-main.cc`, cari `AddValue` lalu `Parse`. Telusuri `referenceElevationDeg` dan `numUes` untuk skenario. Periksa `useFixedMcs` sebelum membaca `fixedDlMcs`. Pisahkan pengaturan retransmisi `enableHarqReTx` dari pengaturan umpan balik `dlHarqFeedbackDisabled`.
3. Ikuti konfigurasi perangkat, aplikasi dan pencatatan sampai `Simulator::Run`. Bandingkan [hasil HARQ nonaktif](../04-Simulation-Results/Pengujian-3/Run1/Cases/cfg226/metrics.json) dan [hasil HARQ aktif](../04-Simulation-Results/Pengujian-3/Run1/Cases/cfg227/metrics.json) dengan [rekap P3 Run1](../04-Simulation-Results/Rekap/P3-Run1-KPI.csv). Gunakan [kamus data](KAMUS-DATA.md) untuk membedakan peristiwa transmisi dari hasil dekode.

## Lingkungan yang diperlukan

Identitas sumber dalam `VERSION` adalah **ns-3 3.48**. Sebutan historis ns-3.45 berasal dari nama direktori. Catatan modul menunjukkan **NR 5G-LENA v5.2 dalam pengembangan** dengan perubahan lokal. Revisi upstream yang sepenuhnya setara belum dipastikan. Lihat [lima varian historis](Indeks/INDEKS-VARIAN.csv) untuk konteks setiap kelompok hasil.

Untuk menjalankan kasus bila komponen lengkap tersedia, lakukan langkah berikut di lingkungan kerja terpisah.

1. Cocokkan pohon sumber dan modul NR dengan varian pada indeks. Siapkan compiler C++, CMake dan dukungan build ns-3 yang sesuai dengan revisi tersebut. Periksa modul mobilitas orbit, kanal NTN, antena, jaringan IP dan aplikasi UDP.
2. Pastikan header penelitian tersedia, termasuk `ntn-research-geometry.h`, `rm1-gain-collector.h` dan `rm2-load-observers.h`. Berkas pilihan juga merujuk `tb-acceptance-diag.h`, `rx-passive-diag.h`, `nr-renewal-diagnostics.h` dan `admission-window-diag.h`. Ketujuh header ini tidak disertakan. Kebutuhan kompilasi dapat berbeda menurut varian dan opsi diagnostik.
3. Gunakan sistem build pada pohon sumber yang cocok untuk mengonfigurasi modul, mengompilasi program di `scratch` dan memeriksa daftar argumen target. Jangan menumpuk berkas dari varian berbeda ke satu pohon. Tidak tersedia perintah sekali jalan yang sudah teruji untuk pilihan kode ini.
4. Untuk konfigurasi berstatus ASLI, cocokkan argumen yang diterima program, `seed` dan `RngRun` dengan rekaman kasus. Tentukan direktori keluaran baru. Simpan identitas revisi, parameter aktual dan hasil eksperimen lanjutan secara terpisah. Enam representasi turunan tidak memadai sebagai masukan eksekusi.

Skrip pengendali batch dan pengolahan historis bergantung pada lingkungan asal atau belum memiliki bukti izin distribusi yang cukup. Edisi ini tidak menyertakan skrip tersebut maupun seluruh trace mentah. Pembaca dapat memeriksa hasil tersimpan tanpa membangun simulator. Kesamaan numerik pada lingkungan lain belum teruji.

## Berkas perubahan terpilih

Setiap tautan menunjuk berkas utuh pada sisi sesudah perubahan yang tercatat. Subdirektori membedakan asal varian. Berkas penjadwal berasal dari B-startup. Berkas MAC dan PHY lainnya berasal dari varian teardown. Satu program utama yang disertakan tidak mewakili kelima pohon secara lengkap.

| Varian asal | Komponen NR |
|---|---|
| RM2-teardown-fixedFDD-main-20261101-170614 | [nr-gnb-mac.cc](../01-Source-Code/RM2-teardown-fixedFDD/contrib/nr/model/nr-gnb-mac.cc) |
| RM2-teardown-fixedFDD-main-20261101-170614 | [nr-gnb-phy.cc](../01-Source-Code/RM2-teardown-fixedFDD/contrib/nr/model/nr-gnb-phy.cc) |
| RM2-teardown-fixedFDD-main-20261101-170614 | [nr-harq-phy.cc](../01-Source-Code/RM2-teardown-fixedFDD/contrib/nr/model/nr-harq-phy.cc) |
| RM2-teardown-fixedFDD-main-20261101-170614 | [nr-harq-phy.h](../01-Source-Code/RM2-teardown-fixedFDD/contrib/nr/model/nr-harq-phy.h) |
| RM2-teardown-fixedFDD-main-20261101-170614 | [nr-interference.cc](../01-Source-Code/RM2-teardown-fixedFDD/contrib/nr/model/nr-interference.cc) |
| RM2-teardown-fixedFDD-main-20261101-170614 | [nr-interference.h](../01-Source-Code/RM2-teardown-fixedFDD/contrib/nr/model/nr-interference.h) |
| RM2-teardown-fixedFDD-main-20261101-170614 | [nr-phy.cc](../01-Source-Code/RM2-teardown-fixedFDD/contrib/nr/model/nr-phy.cc) |
| RM2-teardown-fixedFDD-main-20261101-170614 | [nr-phy.h](../01-Source-Code/RM2-teardown-fixedFDD/contrib/nr/model/nr-phy.h) |
| RM2-teardown-fixedFDD-main-20261101-170614 | [nr-spectrum-phy.cc](../01-Source-Code/RM2-teardown-fixedFDD/contrib/nr/model/nr-spectrum-phy.cc) |
| RM2-teardown-fixedFDD-main-20261101-170614 | [nr-spectrum-phy.h](../01-Source-Code/RM2-teardown-fixedFDD/contrib/nr/model/nr-spectrum-phy.h) |
| RM2-teardown-fixedFDD-main-20261101-170614 | [nr-ue-phy.cc](../01-Source-Code/RM2-teardown-fixedFDD/contrib/nr/model/nr-ue-phy.cc) |
| RM2-teardown-fixedFDD-main-20261101-170614 | [nr-ue-phy.h](../01-Source-Code/RM2-teardown-fixedFDD/contrib/nr/model/nr-ue-phy.h) |
| B-startup-20261028 | [nr-mac-scheduler-ns3.cc](../01-Source-Code/B-startup/contrib/nr/model/nr-mac-scheduler-ns3.cc) |

## Atribusi kode

Implementasi memanfaatkan ns-3 dan modul NR 5G-LENA dari CTTC beserta kontribusi pengembang lain. Kredit, hak cipta dan penanda lisensi tetap ada pada masing-masing berkas. Keempat belas berkas C++ yang disertakan memuat `GPL-2.0-only`. Baca [GNU General Public License versi 2](../01-Source-Code/LICENSES/GPL-2.0-only.txt) untuk ketentuan penggunaan dan distribusinya. Lisensi itu tidak otomatis berlaku atas semua materi lain dalam edisi ini.
