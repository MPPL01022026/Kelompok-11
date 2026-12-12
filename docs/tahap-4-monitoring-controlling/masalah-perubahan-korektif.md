# Tahap 4 — Daftar Masalah, Perubahan Ruang Lingkup, dan Tindakan Korektif (WBS 8.4)

[⬅️ Anggaran](anggaran-aktual.md) &nbsp;|&nbsp; [README ➡️](../../README.md)

---

Hanya masalah yang benar-benar terjadi yang dicatat. Hanya masalah yang terjadi yang dicatat.

## 1. Daftar Masalah

| No | Masalah | Terjadi pada (WBS) | Tanggal | Dampak (waktu/biaya/mutu) | Risiko terkait | Pemilik |
| --- | --- | :-: | :-: | --- | :-: | :-: |
| M1 | Tenggat Tahap 4 dan 5 dari dosen berubah (14 Nov → 26 Nov; 28 Nov → 3 Des) sehingga jadwal Gantt dan README perlu disesuaikan | 8.x, 9.x | 17 Okt (diedit dosen) | Waktu: lebih longgar; biaya dan mutu: tidak terpengaruh | R02 | Hafiz |
| M0 | Data menu, harga, dan info dari pemilik kedai baru masuk 8 Des 2026 (rencana 26–28 Okt), sehingga pengembangan, pengujian, dan perbaikan mundur ke Desember | 3.1, 5.2, 5.3, 6.x | 8 Des | Waktu: terlambat sampai 41 hari; biaya dan mutu: tidak terpengaruh | R01 | Kharisa |
| M2 | Dokumen bukti (tangkapan layar, tautan commit) baru dikumpulkan dari GitHub di akhir sehingga memakan waktu | 3, 5 | Akhir proyek | Waktu: ringan | R11 | Andi |

## 2. Perubahan Ruang Lingkup dan Jadwal

Ruang lingkup mengacu pada [Project Charter](../project-charter.md). Setiap perubahan dicatat di sini (mitigasi R04).

| No | Perubahan | Pengusul | Dampak waktu | Dampak biaya | Keputusan | Tanggal |
| --- | --- | --- | --- | --- | --- | :-: |
| P1 | Tenggat Tahap 4 bergeser dari 14 Nov ke 26 Nov, dan Tahap 5 dari 28 Nov ke 3 Des 2026 (tertera di Google Classroom) | Dosen | Jadwal 8.x dan 9.x lebih longgar | Tidak ada | Diterima | Sesuai pengumuman di Classroom |
| P2 | Tidak ada permintaan fitur tambahan dari pemilik kedai di luar Project Charter | — | — | — | — | — |

## 3. Tindakan Korektif

| No | Untuk masalah/perubahan | Tindakan korektif | PIC | Tenggat | Status |
| --- | :-: | --- | :-: | :-: | :-: |
| K0 | M0 | Kerangka halaman dibuat lebih dulu (22 Okt) agar saat data masuk tinggal diisi; website final selesai 3 hari setelah data masuk | Arya, Kharisa | 11 Des | ✅ |
| K1 | M1 | Perbarui tenggat di README dan Gantt | Hafiz | Tahap 4 | ✅ |
| K2 | M2 | Simpan bukti di `assets/` sambil bekerja, jangan di akhir | Andi | Tahap 5 | ✅ |

## 4. Tinjauan Risk Register

Status risiko ditinjau ulang. Hasil tinjauan akhir tiap risiko.

| ID | Risiko | Skor awal | Pemilik | Terjadi? | Status | Catatan |
| --- | --- | :-: | :-: | :-: | :-: | --- |
| R01 | Data menu, harga, dan foto kedai terlambat atau tidak lengkap | 🔴 Tinggi | Kharisa | **Ya** | Teratasi | Data pemilik terlambat sekitar 41 hari (lihat M0); dampak ditekan karena kerangka sudah siap |
| R02 | Jadwal proyek bentrok dengan kuliah dan tugas lain | 🟡 Sedang | Andi | Tidak | Terkendali | Hanya tenggat dosen yang bergeser (lihat M1); jadwal tim tidak terganggu |
| R03 | Estimasi manday dan durasi terlalu optimis | 🟡 Sedang | Hafiz | Sebagian | Terkendali | Jadwal fase pengembangan mundur karena menunggu data, bukan karena durasi kerja; manday dinilai sesuai estimasi tim |
| R04 | Perubahan ruang lingkup (mis. pemilik meminta pemesanan online) | 🟡 Sedang | Andi | Tidak | Terkendali | Tidak ada permintaan di luar Project Charter |
| R05 | Anggota berhalangan (sakit atau keperluan keluarga) | 🟡 Sedang | Andi | Tidak | Terkendali | Tidak terjadi selama proyek |
| R06 | Cacat ditemukan banyak saat pengujian dan mepet tenggat | 🟡 Sedang | Arya | Tidak | Terkendali | Tidak terjadi selama proyek |
| R07 | Anggota belum terbiasa Git/GitHub sehingga berkas tertimpa atau konflik | 🟡 Sedang | Hafiz | Sebagian | Teratasi | Tidak ada konflik, tetapi folder terunggah bersarang di tempat salah (8 Des) dan dirapikan 11 Des |
| R08 | Koneksi internet tidak stabil saat unggah atau rapat daring | 🟡 Sedang | Hafiz | Tidak | Terkendali | Tidak terjadi selama proyek |
| R09 | Menu atau harga berubah setelah data dikumpulkan | 🟡 Sedang | Kharisa | Tidak | Terkendali | Tidak terjadi selama proyek |
| R10 | Harapan pemilik berbeda dengan rancangan tim | 🟡 Sedang | Arya | Tidak | Terkendali | Tidak terjadi selama proyek |
| R11 | Berkas lokal hilang atau rusak | 🟡 Sedang | Hafiz | Tidak | Terkendali | Tidak terjadi selama proyek |
| R12 | Foto produk kurang berkualitas | 🟢 Rendah | Kharisa | Sebagian | Terbuka | Foto di website masih foto pengganti; foto asli kedai dapat diunggah ke `produk-akhir/foto/` |
| R13 | Layanan hosting gratis tidak tersedia atau bermasalah | 🟢 Rendah | Hafiz | Tidak | Terkendali | Tidak terjadi selama proyek |

## 5. Kesimpulan Monitoring

Dokumen Tahap 2–4 selesai lebih cepat dari tenggat dosen, tetapi pekerjaan website tertunda karena data pemilik kedai (R01) baru masuk 8 Des. Dari 13 risiko, R01 benar-benar terjadi, R03, R07, dan R12 terjadi sebagian. Ruang lingkup dan anggaran tidak berubah. Setelah data masuk, website final selesai dalam 3 hari (8–11 Des) karena kerangka sudah siap sejak 22 Okt.
