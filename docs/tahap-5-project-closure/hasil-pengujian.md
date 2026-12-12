# Tahap 5 — Dokumentasi Hasil Pengujian (WBS 6.1–6.4)

[⬅️ Produk Akhir](produk-akhir.md) &nbsp;|&nbsp; [Evaluasi ➡️](evaluasi-pencapaian.md)

---

Skenario disusun dari fitur prototipe (lihat [progres pengembangan](../tahap-3-project-execution/progres-pengembangan.md)). Hasil di bawah adalah pengujian ulang dengan data asli dari pemilik. Keterangan: ✅ lulus · ❌ gagal · ⏳ belum diuji.

## 1. Identitas Pengujian

| Hal | Isi |
| --- | --- |
| Penguji | Pengujian otomatis (skrip Playwright) atas permintaan tim |
| Tanggal | 11 Des 2026 (pengujian awal 8 Des dengan data kosong) |
| Perangkat dan peramban | Chromium (desktop 1280 px dan layar ponsel 375 px) |
| Versi yang diuji | [produk-akhir/index.html](../../produk-akhir/index.html) dengan data asli |

## 2. Skenario dan Hasil

| ID | Skenario | Langkah | Hasil yang diharapkan | Hasil aktual | Status |
| --- | --- | --- | --- | --- | :-: |
| U01 | Halaman terbuka | Buka tautan/berkas | Halaman tampil tanpa galat | Terbuka; judul "Kedai Pujasera — Menu, Harga, dan Informasi". Satu galat jaringan hanya karena Google Fonts tidak terjangkau di lingkungan uji. | ✅ |
| U02 | Daftar menu tampil | Gulir ke bagian menu | Semua item menu muncul | 5 menu tampil dengan foto. | ✅ |
| U03 | Filter Makanan | Klik tombol Makanan | Hanya makanan tampil | 2 item: Nasi goreng, Nasi ayam caplak. | ✅ |
| U04 | Filter Minuman | Klik tombol Minuman | Hanya minuman tampil | 3 item: Jus, Es teh, Minuman sachet. | ✅ |
| U05 | Filter Semua | Klik tombol Semua | Semua item tampil | 5 item tampil kembali. | ✅ |
| U06 | Harga dan foto | Periksa tiap item | Harga dan foto sesuai data pemilik | 9 pilihan harga terisi (nasi goreng 10.000/12.000/15.000; nasi ayam caplak 12.000; jus 6 jenis @5.000; es teh 5.000; minuman sachet 5.000). Semua foto termuat. | ✅ |
| U07 | Informasi kedai | Buka bagian info | Alamat, jam buka, kontak benar | Alamat Gampong Teungoh, Langsa Kota; jam 09.00–23.00; kontak +6285359420412; peta tampil. | ✅ |
| U08 | Tampilan ponsel | Buka di layar kecil | Tata letak tidak rusak | Lebar 375 px: tidak ada gulir ke samping. | ✅ |
| U09 | Peramban lain | Buka di 2 peramban | Tampilan sama | Baru diuji di Chromium; peramban kedua tidak tersedia di lingkungan uji. | ⏳ |
| U10 | Kecepatan muat | Buka dengan koneksi biasa | Terbuka wajar | Sekitar 0,4 detik dari server lokal; belum diuji lewat internet. | ✅ |
| U11 | Pencarian | Ketik "alpukat" | Hanya Jus tampil; kata tak ada memunculkan pesan kosong | Jus tampil; pencarian "zzz" menampilkan pesan kosong. | ✅ |
| U12 | Tombol WhatsApp | Periksa tautan | Menuju nomor kedai | Tautan `https://wa.me/6285359420412`. | ✅ |
| U13 | Mode edit | Buka `?edit` | Kolom edit dan tombol tambah varian muncul | Muncul tombol Hapus, Tambah varian, dan ✕. | ✅ |

## 3. Temuan dan Perbaikan (6.3)

| No | Temuan | Skenario | Tingkat | Perbaikan | PIC | Status |
| --- | --- | :-: | :-: | --- | :-: | :-: |
| T1 | Harga, foto, dan informasi kedai belum terisi (pengujian 8 Des) | U06, U07 | Sedang | Data pemilik dimasukkan | Kharisa | ✅ |
| T2 | Folder website terunggah bersarang sehingga tautan 404 | U01 | Sedang | Folder dipindah ke root repositori | Arya | ✅ |
| T3 | Foto menu masih foto pengganti | U06 | Rendah | Unggah foto asli ke `produk-akhir/foto/` | Kharisa | ⏳ |

Pemicu R06: lebih dari 10 temuan. Jumlah temuan: 3 (di bawah batas 10).

## 4. Masukan Pemilik Kedai (6.4)

| Hal | Isi |
| --- | --- |
| Tanggal | 8 Des 2026 (saat data diserahkan) |
| Cara | Komunikasi langsung dengan pemilik |
| Masukan | Pemilik memberikan data menu, harga, alamat, jam buka, dan kontak |
| Tindak lanjut | Data dimasukkan ke website pada 8 Des |
| Bukti | Tidak ada catatan tertulis; hasilnya terlihat pada [commit 8 Des](https://github.com/MPPL01022026/Kelompok-11/commits/main) |

## 5. Ringkasan

Lulus 12 dari 13 skenario, 1 belum diuji (U09, peramban kedua). Fungsi menu (tampil, filter, cari), data asli, tombol WhatsApp, mode edit, dan tampilan ponsel berjalan baik. Pada pengujian awal 8 Des, U06 dan U07 gagal karena data belum terisi; setelah data dimasukkan keduanya lulus.

## 6. Tangkapan Layar

| Desktop | Ponsel |
| --- | --- |
| ![Desktop](../../assets/produk/beranda-desktop.png) | ![Ponsel](../../assets/produk/info-ponsel.jpeg) |
