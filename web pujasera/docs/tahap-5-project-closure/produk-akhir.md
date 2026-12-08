# Tahap 5 — Produk Akhir / Prototipe (WBS 9.1)

[⬅️ README](README.md) &nbsp;|&nbsp; [Hasil Pengujian ➡️](hasil-pengujian.md)

---

| Hal | Isi |
| --- | --- |
| Nama produk | Website informasi Kedai Pujasera |
| Berkas utama | [`produk-akhir/index.html`](../../produk-akhir/index.html) (pengembangan dari prototipe v0.1) |
| Tautan publik (GitHub Pages) | https://mppl01022026.github.io/Kelompok-11/produk-akhir/ |
| Tag/rilis di GitHub | v1.0 |
| Tanggal final | 8 Des 2026 |

## 1. Fitur Akhir

| Fitur | Kode WBS | Ada di produk akhir? | Catatan |
| --- | :-: | :-: | --- |
| Kepala halaman dan identitas kedai | 5.2 | Ada | |
| Daftar menu dengan filter Semua/Makanan/Minuman dan kolom pencarian | 5.2 | Ada | |
| Varian menu dengan harga berbeda (mis. nasi goreng original, telur, ayam; aneka jus) | 5.3 | Ada | Diisi lewat mode ubah data |
| Harga menu | 5.3 | Tampilan ada, data belum | Data dari pemilik |
| Foto produk | 5.3 | Tampilan ada, foto belum | Taruh berkas di `produk-akhir/foto/` dengan nama menu, mis. `nasi-goreng.jpg` |
| Informasi kedai (alamat, jam buka, kontak) | 5.3 | Tampilan ada, data belum | Tombol WhatsApp dan peta muncul otomatis setelah diisi |
| Data terpusat dalam objek `DATA` | 5.3 | Ada | Mitigasi R09 |
| Menu lainnya | 5.3 | Belum | Menunggu data pemilik; tambah lewat mode ubah data |

## 2. Tangkapan Layar

*Tambahkan tangkapan layar beranda, daftar menu, info kedai, dan tampilan ponsel di `assets/produk/`.*

## 3. Cara Menjalankan

1. Unduh atau salin repositori.
2. Buka `produk-akhir/index.html` di peramban, atau lewat GitHub Pages: `.../Kelompok-11/produk-akhir/`.
3. Untuk mengisi data: buka `produk-akhir/index.html?edit`, isi alamat, jam, kontak, dan harga menu, klik **Hasilkan data**, lalu tempel hasilnya menggantikan blok `DATA` di `index.html`.

## 4. Hal yang Belum Selesai

| Hal | Alasan | Saran lanjutan |
| --- | --- | --- |
| Harga, foto, alamat, jam buka, kontak | Data dari pemilik belum dimasukkan | Isi lewat mode ubah data, lalu uji ulang U06 dan U07 |
