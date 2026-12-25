# Makna pencatatan startup

Logger defaultOFF: env NR_STARTUP_DIAG_FILE. Gate enabled dan0<=Now<1s dievaluasi SEBELUM seluruh argumen payload. No NetDevice/PHY/MAC/event dibuat oleh logger. Kolom bwp adalah BWP aktor: grant SRS ditransmisikan pada DL BWP0, ditujukan pada UL BWP1 yang tercatat pada SRS_ALLOC dengan grant_id sama. RNTI target berasal DCI; receiver_rnti adalah RNTI aktor atau UE yang sedang di-lookup. peer_node dipakai pada lookup/admission.

ID grant diagnostik dibuat pada SRS_ALLOC asli, atau saat RAR_TX untuk Msg3. ID pesan dibuat pada batch final gNB setelah pengurutan existing. Registry menyimpan address→generasi tanpa shared/Ptr yang mempertahankan objek; alamat bukan urutan protokol. Lifetime in-flight shared pointer mencegah reuse alamat selama pesan/grant yang sama masih hidup. Bind baru mengganti ID ketika alamat dipakai ulang setelah lifecycle objek selesai. ID tidak dipasang dalam field protokol atau dipakai keputusan scheduler. Verifikasi semua jalur memakai ID/payload/slot, bukan nearest-time.

- RAR_TX aux1=raPreambleId,aux2=rapId,aux3=RA-RNTI. Target RNTI dari ulMsg3Dci. target_slot=slotDLgNB+k2.
- RAR_PHY_CHECK aux1=preamble lokal,aux2=payloadpreamble,aux3=RA-RNTI. Keputusan persis kondisi PHY. DELIVER/RETURN mengapit callbackMAC native; bukan mengganti pemeriksaanMAC.
- RAR_MAC_CHECK memakai IMSI (node=-1, dipetakan dari scenario-radio-identities); aux1=preamblelokal,aux2=payload,aux3=waitingForRaResponse. Predikat MAC lokal adalah waiting+preamble; logger tidak menambahkan validasi RA-RNTI yang tidak dijalankan sumber.
- RNTI_PHY_SET receiver_rnti=nilai sebelumnya,aux1=nilai baru. BWP dan node aktual; saat konstruksi belum ada device, node=-1 dicatat tanpa dereference.
- SRS_GRANT_UE_CHECK sesudah trace umum native tetapi sebelum filterpenerima; recipient_match/reject_RNTI memakai kondisi yang sama. message_id mengikat ke Tx, bukan menebak dari waktu.
- SRS_UE_INSERT terjadi pada cabang return keputusan native. aux1=nominal waktuTx berdasarkan targetslot dan TA yang SUDAH tersimpan,aux2=TA_ns,aux3=slotperiod_ns. Tambahan aritmetikaTime ini hanya pencatatan, tidak memanggil callbackperbaruanTA/geometri/model.
- SRS_UE_TX tepat sebelum StartTxUlControlFrames; aux1=TA tersimpan,duration_ns=durasi argumennative. Dipasangkan ke actualsignalID melalui tuple tepat(node,BWP,Tx_ns,duration), harusunik, bukan nearest-time.
- SRS_GNB_WINDOW mencatat slot/RNTI/durasi yang sama dengan AddExpectedSrsRnti; LOOKUP mencatat ueRnti lokal yang SUDAH dibaca loopnative. NO_MATCH hanya pada cabang !found; tidak menafsirkan sebab RAR dari tekswarning.
- SRS_RX_ADMITTED hanya setelah switchadmissionnative dan ChangeState(RX_UL_SRS), aux1=targetEndRx native,duration_ns=durasiRX. GetSignal map.find membaca metadata sudah ada; tidak querychannel. END_RX masukcallbacknative setelahassertion, denganIDsignal diagnostik yang disimpan dalam registrylogger.

Jendela logger hanya[0,1)s untuk startup, tidak membuktikan identitasSRS1–10s. Bukti selanjutnya memakai trace native/validator tanpa memasangkan waktu terdekat. N2defaultsource2slot tidak diubah; uji margin mencatat waktu grantavailable→TxSRS aktual,slotperiod diambil dari stateUE aktual saatinsert. N2runtimegetter tidak ditambahkan.
