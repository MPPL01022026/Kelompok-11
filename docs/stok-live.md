# Panduan Stok Live (Supabase)

Stok menu bisa diubah pengelola dari HP dan langsung terlihat pengunjung (maksimal sekitar 10 detik). Data stok disimpan di tabel `stok` pada Supabase.

## A. Menyiapkan Supabase (sekali saja)

1. Buka [supabase.com](https://supabase.com), login, lalu pakai proyek yang sudah ada atau buat proyek baru. Tabel baru ini tidak mengganggu tabel lama.
2. Menu **SQL Editor → New query**, tempel SQL ini, lalu **Run**:

```sql
create table if not exists public.stok (
  kunci text primary key,
  habis boolean not null default false,
  diperbarui timestamptz not null default now()
);

alter table public.stok enable row level security;

create policy "semua boleh melihat stok"
  on public.stok for select using (true);

create policy "hanya pengelola login boleh mengubah stok"
  on public.stok for all to authenticated
  using (true) with check (true);
```

3. **Authentication → Sign In / Providers → Email**: matikan **Allow new users to sign up**. Ini penting. Kalau tidak dimatikan, orang lain bisa mendaftar sendiri lalu ikut mengubah stok.
4. **Authentication → Users → Add user → Create new user**: isi email dan kata sandi pengelola, centang **Auto Confirm User**.
5. **Project Settings → API** (atau **API Keys**): salin **Project URL** (bentuknya `https://xxxx.supabase.co`) dan kunci **anon public**. Jangan pakai kunci `service_role`.

## B. Memasukkan ke website

Di `produk-akhir/index.html`, isi baris ini lalu commit:

```js
const LIVE = { url: "PROJECT_URL", anonKey: "ANON_KEY" };
```

Kunci anon memang boleh terlihat publik. Yang menjaga keamanan adalah kebijakan RLS pada langkah A.2.

## C. Mengubah stok

1. Buka `https://mppl01022026.github.io/Kelompok-11/produk-akhir/admin/` (atau klik tulisan kecil **Admin** di footer website).
2. Masuk dengan email dan kata sandi pengelola. Tekan Enter atau klik **Masuk**.
3. Di dashboard, geser saklar tiap menu atau varian: hijau berarti tersedia, abu-abu berarti habis. Tersedia juga pencarian, filter "Habis", dan tombol **Set semua tersedia**.

Pengunjung melihat perubahan dalam sekitar 10 detik. Halaman admin mengambil daftar menu dari `produk-akhir/index.html`, jadi menu baru yang ditambahkan di sana otomatis muncul di admin.

## D. Catatan

- Jangan bagikan kata sandi pengelola.
- Paket gratis Supabase cukup untuk kedai kecil. Proyek gratis yang lama tidak dipakai bisa dijeda otomatis; buka dashboard-nya bila itu terjadi.
