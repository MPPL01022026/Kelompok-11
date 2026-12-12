# Tahap 4 — Rekap Rencana vs Realisasi Waktu (WBS 8.1)

[⬅️ README](../../README.md) &nbsp;|&nbsp; [Manday ➡️](manday-aktual.md)

---

Dokumen ini membandingkan jadwal baseline di [Jadwal dan Gantt Chart](../tahap-2-project-planning/jadwal-gantt.md) dengan realisasi pekerjaan. Kolom **Rencana** sudah diambil dari baseline. Kolom **Realisasi** diambil dari tanggal commit di [riwayat GitHub](https://github.com/MPPL01022026/Kelompok-11/commits/main), bukan diperkirakan.

**Keterangan status:** ✅ tepat waktu · ⚠️ terlambat · ⏩ lebih cepat · 🔄 berjalan · ⏳ belum dimulai

**Rumus selisih:** `Selisih = tanggal selesai aktual − tanggal selesai rencana` (hari kalender; positif = terlambat).

## 1. Rekap per Aktivitas

| Kode | Aktivitas | PIC | Rencana | Realisasi | Selisih (hari) | Status | Bukti |
| --- | --- | --- | :-: | :-: | :-: | :-: | --- |
| 2.3 | Jadwal dan Gantt Chart | Hafiz | 19–20 Okt | 21 Okt | +1 | ⚠️ | Commit 21 Okt |
| 2.5 | Resource & Responsibility Plan | Andi | 19–20 Okt | 21 Okt | +1 | ⚠️ | Commit 21 Okt |
| 2.6 | Estimasi manday | Kharisa | 21 Okt | 21 Okt | 0 | ✅ | Commit 21 Okt |
| 2.7 | Estimasi biaya | Hafiz | 22 Okt | 21 Okt | -1 | ⏩ | Commit 21 Okt |
| 2.8 | Risk Register | Arya | 19–20 Okt | 21 Okt | +1 | ⚠️ | Commit 21 Okt |
| 2.9 | Review dan unggah dokumen Tahap 2 | Andi, Hafiz | 23 Okt | 21–23 Okt | 0 | ✅ | Commit 21–23 Okt |
| 3.1 | Pengumpulan data menu, harga, foto, info kedai | Kharisa | 26–28 Okt | 8 Des | +41 | ⚠️ | Data masuk ke website 8 Des |
| 3.2 | Kebutuhan pengguna | Andi | 26–27 Okt | 11 Des | +45 | ⚠️ | [kebutuhan-sistem.md](../tahap-3-project-execution/kebutuhan-sistem.md) |
| 3.3 | Kebutuhan fungsional dan nonfungsional | Andi | 28–29 Okt | 11 Des | +43 | ⚠️ | [kebutuhan-sistem.md](../tahap-3-project-execution/kebutuhan-sistem.md) |
| 4.1 | Struktur informasi/halaman | Arya | 26–27 Okt | 22 Okt | -5 | ⏩ | [prototype](../../prototype/index.html), commit 22 Okt |
| 4.2 | Wireframe/mockup | Arya | 28–30 Okt | 22 Okt | -8 | ⏩ | [prototype](../../prototype/index.html), [wireframe](../../assets/wireframe.svg) |
| 4.3 | Menentukan teknologi | Hafiz | 26 Okt | 22 Okt | -4 | ⏩ | Commit 22 Okt |
| 5.1 | Lingkungan pengembangan | Hafiz | 27 Okt | 3 Okt | -24 | ⏩ | Repositori dibuat 3 Okt |
| 5.2 | Tampilan halaman | Arya | 2–9 Nov | 8–11 Des | +29 | ⚠️ | Commit 8 dan 11 Des |
| 5.3 | Pemasukan menu, foto, harga, info kedai | Kharisa | 10–13 Nov | 8 Des | +25 | ⚠️ | Commit 8 Des |
| 5.4 | Pengelolaan versi di GitHub | Hafiz | 27 Okt–13 Nov | Sampai 11 Des | +28 | ⚠️ | Riwayat commit |
| 6.1 | Skenario pengujian | Andi | 30 Okt–2 Nov | 19 Nov | +17 | ⚠️ | [hasil-pengujian.md](../tahap-5-project-closure/hasil-pengujian.md) |
| 6.2 | Pengujian tampilan dan fungsi | Arya, Andi | 16–17 Nov | 11 Des | +24 | ⚠️ | [hasil-pengujian.md](../tahap-5-project-closure/hasil-pengujian.md) |
| 6.3 | Perbaikan temuan pengujian | Kharisa, Hafiz | 18–19 Nov | 11 Des | +22 | ⚠️ | Commit 11 Des |
| 6.4 | Masukan dari pemilik kedai | Andi | 18 Nov | 8 Des | - | ➖ | Pemilik mengonfirmasi data; tidak ada catatan tertulis |

Keterangan: ➖ = tidak ada catatan. Dokumen Tahap 2 diunggah bersama pada 21 Okt, sehingga pekerjaan yang direncanakan selesai 20 Okt tercatat +1 hari.

## 2. Rekap per Tahap Tugas Dosen

| Tahap | Tenggat dosen | Dokumen diunggah | Selisih | Status |
| --- | :-: | :-: | :-: | :-: |
| Tahap 2 — Project Planning | 24 Okt 2026 | 21 Okt 2026 | -3 hari | ⏩ |
| Tahap 3 — Project Execution | 31 Okt 2026 | 22 Okt 2026 (dilengkapi 11 Des) | -9 hari | ⏩ |
| Tahap 4 — Monitoring & Controlling | 26 Nov 2026 | 19 Nov 2026 (dilengkapi 11 Des) | -7 hari | ⏩ |
| Tahap 5 — Project Closure | 3 Des 2026 | 19 Nov 2026 (dilengkapi 11 Des) | -14 hari | ⏩ |

> Tenggat Tahap 4 pada baseline Gantt tertulis 14 Nov dan Tahap 5 tertulis 28 Nov, sedangkan di Google Classroom tertera 26 Nov dan 3 Des 2026. Ini perubahan tenggat dari dosen, bukan perubahan ruang lingkup. Website final baru selesai 8–11 Des, jadi tim perlu memastikan batas pengumpulan Tahap 5 di Classroom.

## 3. Ringkasan

| Indikator | Nilai |
| --- | :-: |
| Aktivitas tepat waktu atau lebih cepat | 7 dari 20 |
| Aktivitas terlambat | 12 (1 aktivitas tanpa catatan) |
| Keterlambatan terpanjang | 45 hari (3.2) |
| Dampak pada jalur kritis | Ada: pengembangan dan pengujian bergeser ke Desember |

## 4. Analisis Singkat

Dokumen perencanaan (Tahap 2) dan kerangka awal (Tahap 3) selesai lebih cepat dari jadwal. Keterlambatan terjadi pada pekerjaan yang bergantung pada data pemilik kedai: data menu, harga, dan info baru masuk 8 Desember, sekitar 41 hari setelah rencana. Akibatnya pemasukan data (5.3), tampilan akhir (5.2), pengujian (6.2), dan perbaikan (6.3) ikut mundur. Ini adalah risiko R01 yang benar-benar terjadi (lihat [masalah dan tindakan korektif](masalah-perubahan-korektif.md)). Dokumen kebutuhan (3.2, 3.3) juga baru ditulis 11 Desember. Pengerjaan website setelah data masuk berjalan cepat, yaitu 3 hari (8–11 Des), karena kerangka sudah tersedia sejak 22 Okt.
