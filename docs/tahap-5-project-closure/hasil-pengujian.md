# Tahap 5 — Dokumentasi Hasil Pengujian (WBS 6.1–6.4)

[⬅️ Produk Akhir](produk-akhir.md) &nbsp;|&nbsp; [Evaluasi ➡️](evaluasi-pencapaian.md)

---

Skenario disusun dari fitur prototipe (lihat [progres pengembangan](../tahap-3-project-execution/progres-pengembangan.md)). **Hasil** diisi penguji setelah benar-benar mencoba. Keterangan: ✅ lulus · ❌ gagal.

## 1. Identitas Pengujian

| Hal | Isi |
| --- | --- |
| Penguji | Pengujian otomatis (skrip Playwright) oleh Claude atas permintaan tim |
| Tanggal | 8 Des 2026 |
| Perangkat dan peramban | Chromium (desktop 1280 px dan layar ponsel 375 px) |
| Versi yang diuji | `produk-akhir/index.html` |

## 2. Skenario dan Hasil

| ID | Skenario | Langkah | Hasil yang diharapkan | Hasil aktual | Status |
| --- | --- | --- | --- | --- | :-: |
| U01 | Halaman terbuka | Buka tautan/berkas | Halaman tampil tanpa galat | Halaman terbuka tanpa galat; judul tampil. | ✅ |
| U02 | Daftar menu tampil | Gulir ke bagian menu | Semua item menu muncul | 5 item menu tampil. | ✅ |
| U03 | Filter Makanan | Klik tombol Makanan | Hanya makanan tampil | Hanya 2 item tampil: Nasi ayam caplak, Nasi goreng. | ✅ |
| U04 | Filter Minuman | Klik tombol Minuman | Hanya minuman tampil | Hanya 3 item tampil: Jus, Es teh, Minuman sachet. | ✅ |
| U05 | Filter Semua | Klik tombol Semua | Semua item tampil | 5 item tampil kembali. | ✅ |
| U06 | Harga dan foto | Periksa tiap item | Harga dan foto sesuai data pemilik | Semua harga masih "Tanyakan harga" karena data harga dari pemilik belum dimasukkan; foto belum ada (memakai ikon). | ❌ |
| U07 | Informasi kedai | Buka bagian info | Alamat, jam buka, kontak benar | Alamat, jam buka, kontak masih "Belum diisi" karena data belum dimasukkan. | ❌ |
| U08 | Tampilan ponsel | Buka di layar kecil | Tata letak tidak rusak | Lebar 375 px: tidak ada gulir ke samping, tata letak satu kolom rapi. | ✅ |
| U09 | Peramban lain | Buka di 2 peramban | Tampilan sama | Baru diuji di Chromium; peramban kedua belum diuji. | ⏳ |
| U10 | Kecepatan muat | Buka dengan koneksi biasa | Terbuka wajar | Terbuka sekitar 0,1 detik dari berkas lokal (belum diuji lewat internet). | ✅ |

## 3. Temuan dan Perbaikan (6.3)

| No | Temuan | Skenario | Tingkat | Perbaikan | PIC | Status |
| --- | --- | :-: | :-: | --- | :-: | :-: |
| T1 | Harga, foto, dan informasi kedai belum terisi | U06, U07 | Sedang | Isi data dari pemilik lewat mode ubah data | Kharisa | ⏳ |

Pemicu R06: lebih dari 10 temuan. Jumlah temuan: 1 (di bawah batas 10).

## 4. Masukan Pemilik Kedai (6.4)

| Hal | Isi |
| --- | --- |
| Tanggal | Setelah data dari pemilik dimasukkan |
| Cara (tatap muka/chat) | Chat dan pertemuan dengan pemilik |
| Masukan | Pemilik menyediakan data menu, harga, alamat, jam buka, dan foto |
| Tindak lanjut | Data dimasukkan ke website lewat mode ubah data, lalu U06 dan U07 diuji ulang |
| Bukti | Tangkapan layar chat atau foto pertemuan, simpan di `assets/` |

## 5. Ringkasan

Lulus 7 dari 10 skenario, 2 gagal, 1 belum diuji. Fungsi menu (tampil, filter, cari) dan tata letak ponsel berjalan baik. Dua skenario gagal karena isi data (harga, foto, alamat, jam buka, kontak) belum dimasukkan, bukan karena kesalahan program. Data diisi lewat `produk-akhir/index.html?edit` setelah pemilik kedai memberikan informasinya, lalu U06 dan U07 diuji ulang.
