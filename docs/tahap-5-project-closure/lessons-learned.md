# Tahap 5 — Lessons Learned

[⬅️ Evaluasi](evaluasi-pencapaian.md) &nbsp;|&nbsp; [Laporan Akhir ➡️](laporan-akhir.md)

---

Isi dari pengalaman nyata tim, hubungkan dengan [Risk Register](../tahap-2-project-planning/risk-register.md) dan [masalah Tahap 4](../tahap-4-monitoring-controlling/masalah-perubahan-korektif.md).

## 1. Yang Berjalan Baik

| No | Hal | Alasan | Pertahankan di proyek berikutnya |
| --- | --- | --- | --- |
| 1 | Data kedai diminta ke pemilik sejak awal | Pemilik sudah memberi data sehingga pengembangan tidak tertahan (mitigasi R01 berhasil) | Minta data sejak minggu pertama |
| 2 | Estimasi PERT dan pembagian tugas merata | Waktu dan manday sesuai rencana, beban kerja seimbang | Pakai lagi metode PERT dan RACI |
| 3 | Semua data terpusat di objek `DATA` | Harga dan info mudah diubah tanpa menyentuh tampilan (mitigasi R09) | Pisahkan data dari tampilan |

## 2. Yang Perlu Diperbaiki

| No | Masalah | Penyebab | Pelajaran / saran | Risiko terkait |
| --- | --- | --- | --- | :-: |
| 1 | Tenggat tugas dari dosen berubah di tengah proyek | Jadwal baseline memakai tanggal awal | Beri ruang cadangan dan pantau pengumuman | R02 |
| 2 | Bukti (tangkapan layar, tautan commit) dikumpulkan di akhir | Tidak dicatat sambil bekerja | Simpan bukti di `assets/` setiap selesai tugas | R11 |
| 3 | Pengujian baru dilakukan di satu peramban | Waktu dan perangkat terbatas | Uji di minimal dua peramban dan satu ponsel nyata | R06 |

## 3. Pelajaran per Bidang

| Bidang | Pelajaran |
| --- | --- |
| Perencanaan dan estimasi | Estimasi tiga titik (PERT) cukup akurat; asumsi biaya perlu dicatat jelas |
| Komunikasi dengan pemilik kedai | Permintaan data lebih awal dan jelas membuat pengumpulan lancar |
| Kerja tim dan pembagian tugas | Peran jelas di RACI membuat beban merata |
| Penggunaan Git dan GitHub | Branch dan pull request mencegah berkas saling menimpa; commit kecil dan sering |
| Pengujian | Skenario tertulis membantu menemukan data yang belum terisi sebelum rilis |

## 4. Saran untuk Pengembangan Lanjutan

Tambahkan fitur pembaruan menu oleh pemilik sendiri, lengkapi foto semua menu, dan pertimbangkan domain sendiri. Fitur pemesanan online sengaja tidak termasuk dalam ruang lingkup proyek ini.
