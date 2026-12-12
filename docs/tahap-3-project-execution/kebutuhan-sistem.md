# Tahap 3 — Data Kedai dan Kebutuhan Sistem (WBS 3.1, 3.2, 3.3)

[⬅️ Pembagian Tugas](pembagian-tugas.md) &nbsp;|&nbsp; [Perancangan Halaman ➡️](perancangan-halaman.md)

---

## 1. Data Kedai (3.1)

Data diberikan oleh pemilik kedai dan dimasukkan ke website pada 8 Desember 2026. Sumber data ada di `const DATA` pada [produk-akhir/index.html](../../produk-akhir/index.html).

| Info | Isi |
| --- | --- |
| Alamat | Gampong Teungoh, Kecamatan Langsa Kota, Kota Langsa |
| Jam buka | Setiap hari, 09.00–23.00 |
| Kontak | WhatsApp 0853-5942-0412 |

| Menu | Kategori | Varian dan harga |
| --- | --- | --- |
| Nasi goreng | Makanan | Original Rp10.000 · Pakai telur Rp12.000 · Pakai ayam Rp15.000 |
| Nasi ayam caplak | Makanan | Rp12.000 |
| Jus | Minuman | Alpukat, mangga, jeruk, jambu, semangka, buah naga: masing-masing Rp5.000 |
| Es teh | Minuman | Rp5.000 |
| Minuman sachet | Minuman | Rp5.000 |

> Catatan: foto menu pada website saat ini masih foto pengganti. Foto asli kedai dapat diganti kapan saja lewat folder `produk-akhir/foto/` (lihat [README foto](../../produk-akhir/foto/README.txt)).

## 2. Kebutuhan Pengguna (3.2)

Dari masalah pada [Project Charter](../project-charter.md), pengguna website ada dua.

| Pengguna | Kebutuhan |
| --- | --- |
| Pelanggan | Melihat daftar menu dan harga dengan cepat; tahu varian (misalnya nasi goreng dengan telur atau ayam); tahu alamat dan jam buka; bisa menghubungi kedai; nyaman dibuka dari HP |
| Pemilik kedai | Menu dan harga mudah diubah; foto bisa diganti sendiri; tidak perlu biaya server |

## 3. Kebutuhan Fungsional (3.3)

| ID | Kebutuhan | Uji terkait ([hasil pengujian](../tahap-5-project-closure/hasil-pengujian.md)) |
| --- | --- | :-: |
| F01 | Menampilkan daftar menu beserta foto | U01, U02 |
| F02 | Menampilkan varian dan harga tiap menu | U06 |
| F03 | Filter menu berdasarkan kategori | U03–U05 |
| F04 | Pencarian menu berdasarkan nama | U11 |
| F05 | Menampilkan alamat, jam buka, dan peta | U07 |
| F06 | Tombol WhatsApp untuk menghubungi kedai | U12 |
| F07 | Mode edit (`?edit`) untuk mengubah data dan menghasilkan data baru | U13 |

## 4. Kebutuhan Nonfungsional

| ID | Kebutuhan | Cara mengukur |
| --- | --- | --- |
| N01 | Tampilan responsif di layar HP | U08 |
| N02 | Halaman termuat cepat (tanpa server atau database) | U10 |
| N03 | Dapat dibuka di lebih dari satu browser | U09 |
| N04 | Biaya hosting nol (GitHub Pages) | [anggaran](../tahap-4-monitoring-controlling/anggaran-aktual.md) |
| N05 | Mudah dirawat: satu berkas HTML dan satu folder foto | Penilaian tim |

## 5. Batasan

Tidak ada pemesanan atau pembayaran online, login, maupun database. Website hanya untuk informasi (sesuai ruang lingkup di Project Charter).
