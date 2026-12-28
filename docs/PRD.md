## 1. Fitur Publik
- Hero, sambutan pimpinan, berita, pengumuman, visi-misi, program studi, fasilitas, footer.
- Modul khusus: daftar dan detail **Kegiatan pengabdian masyarakat** (`community_services`).

## 2. Fitur Admin
- CRUD lengkap untuk `community_services` (tambah, ubah, hapus, lihat daftar).
- Pengelolaan konten dasar portal (berita, pengumuman, informasi prodi/fasilitas).

## 3. Hak Akses
- Pengunjung (guest): hanya membaca halaman publik dan detail kegiatan.
- Admin: login dan mengelola data portal + `community_services`.

## 4. Data Utama (`community_services`)
- `id`, `title`, `slug`, `summary`, `location`, `event_date`, `prodi_target`, `status`, `timestamps`.

## 5. Kriteria Selesai (DoD)
- Tampilan responsif di lebar 360 px dan 1366 px.
- CRUD `community_services` berjalan (MySQL lokal -> PostgreSQL Supabase) dan versi online dapat diakses tanpa login.
