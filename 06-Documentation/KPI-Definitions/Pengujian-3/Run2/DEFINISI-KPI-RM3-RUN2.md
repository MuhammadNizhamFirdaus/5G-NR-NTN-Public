# Definisi operasional KPI RM3 Run2

Dokumen ini menjelaskan ekspor serah terima dari hasil valid, tanpa menghitung ulang simulasi. Nama dan byte hasil asli dipertahankan. `KPI-DEFINITIONS.md` di folder `historis` adalah kontrak pendahulu; keterangannya tentang belum tersedianya propagasi murni bukan status Run2 ini. Ringkasan kasus dan kode exact yang disalin di `kode-berdasarkan-SHA256` adalah rujukan untuk nilai diterima. `SCRIPT-STAGE-PER-KONDISI.csv` memetakan kode yang benar-benar dipakai.

## Rancangan dan jendela

9 elevasi referensi t0: 10°–90° per 10°, 30 UE, agregat 6 Mbps (0,2 Mbps/UE), UDP 1200 byte, seed 1, RngRun 2. DL MCS tetap 0,2,…,28 atau adaptif, setiap mode HARQ retransmisi global aktif/nonaktif, UL adaptif. Manifest berisi konfigurasi keluarga/run lain juga; subset resmi RM3 seed1/RngRun2 tepat 288. HARQ global bukan hanya flag umpan balik DL. `fixedDlMcs=14` pada adaptif bukan MCS efektif tetap: baca `useFixedMcs=0` dan `fixedDlOnly=0`.

Persiapan [0,1) s; sumber aktif [1,9) s; drain [9,10) s; observasi [0,10) s. Durasi aktif 8 s. Interval aktual 48.000.000 ns, 167 paket per UE, TX=5010 per kondisi; offered finite-window 6,012 Mbps berbeda dari interval-rate 6 Mbps. Elevasi adalah label awal, bukan elevasi konstan selama lintasan.

## PHY dan propagasi

Rugi propagasi menggunakan **hanya** `propagation_active_db`, bersumber `propagation_loss_db` pada komponen propagasi pasif native DL BWP0 gNB→UE yang terpetakan. Tidak diisi dari `combined_attenuation_active_db`. Identitas komponen: combined_attenuation = propagation_loss − tx_antenna_gain − rx_antenna_gain. Gain antena bisa nol sehingga nilai kebetulan sama; kesamaan nilai tidak mengubah definisi. Tidak ada pemisahan FSPL/shadowing/rain/scintillation per komponen dalam tabel ini.

SINR (dB), CQI (indeks) memakai native DL RxPacketTrace pada timestamp [1,9), dipetakan dengan epoch RNTI. Mean SINR adalah mean aritmetika sampel dalam dB, bukan effective SINR atau combining HARQ. CQI rata-rata bukan MCS tetap. Statistik propagasi berbobot jumlah query, statistik SINR/CQI berbobot jumlah decode; bukan mean waktu, bukan mean 30 UE. N sampel, min, max, jendela dan sumber dicantumkan.

BLER empiris pertama = first_NACK/first_decode (NDI=1); semua attempt = NACK/decode (ACK+NACK). Ekspor memuat kedua jendela [0,10) dan [1,9), numerator serta denominator. Attempt tanpa decode tidak dimasukkan; BLER bukan PLR aplikasi atau prediksi TBLER. Sumber: TB-and-BLER-windows.csv. Retx = event DATA_TX retx pada per-second.csv; proporsi = retx/(new+retx), bukan retry aplikasi. Jumlah retx nol pada HARQ nonaktif adalah nol teramati.

## Layanan

Goodput aktif = Rx_active × 1200 × 8 /(8 × 10^6) Mbps. Ukuran 1200 byte termasuk 12 byte SeqTs; bukan laju berguna 1188 byte. PDR_cohort = (Rx_active+Rx_drain)/TX semua paket sumber [1,9) diterima sebelum stop 10 s. RX_active_fraction_of_TX dipisah agar tidak mencampur drain. Tidak diterima pada stop mencakup hilang maupun masih tertunda, bukan seluruhnya backlog.

Delay hanya paket diterima: timestamp RX − timestamp sumber tepat (UE+sequence+timestamp); UID tidak wajib sama. Aktif memakai waktu RX [1,9), drain [9,10). Mean dari sampel packet-level yang digabung seluruh UE. p95 nearest rank: sorted[ceil(0.95*n)-1]; p50 median. Tidak boleh merata-ratakan p95 per UE sebagai p95 agregat. Tidak ada sampel => NA, bukan 0 ms. Jain memakai semua 30 UE termasuk nol: (sum g)^2/(30*sum g^2); semua g=0 => NA.

## Utilisasi

DL allocation utilization = sum allocated_RB_symbols / sum opportunity_RB_symbols untuk slot [1,9). Kesempatan data DL memakai availableRB × min(availableSymbols,14−DlCtrlSymbols), bukan 14 simbol penuh; konfigurasi ini 160 RB ×13 data symbols per slot. Split new/retx waveform memakai jumlah RB bitmap aktual dan jumlah simbol setiap attempt; reshape HARQ tidak diasumsikan fullband. Numerator, denominator RB-symbols dan jumlah slot tercantum pada ekspor panjang. Ini utilisasi sumber daya DL data, bukan efisiensi throughput, okupansi semua sinyal, atau kapasitas maksimum.

## NA, sumber dan label lama

CSV asli dapat memakai field kosong untuk null. CSV tambahan menulis literal NA untuk null/nonfinite/tidak terdefinisi. Nol dipertahankan hanya jika benar-benar teramati. Semua kolom tambahan mempunyai unit, jendela, jumlah sampel/penyebut, kunci sumber dan jalur sumber di ZIP pada RM3-RUN2-METRIK-DENGAN-SUMBER.csv; CAKUPAN-KPI.csv merangkum keterisian.

Nama `technical`, `RM2-results`, disposition berlabel RM2, `KPI_publication=diagnostic only`, dan beberapa field `no_research_credit` adalah artefak helper lama; status kredit dibaca dari indeks MAIN_VALID, MAIN-ACCEPTANCE, GATES dan commit, bukan nama direktori. Tidak ada uji teknis diberi kredit. `source_collector_SHA256` pada MAIN-KPI-SUMMARY adalah hash RM2-summary.json sebelum publikasi, bukan hash source code collector; hash source code sebenarnya ada pada STAGES.json dan SCRIPT-STAGE-PER-KONDISI.csv.
