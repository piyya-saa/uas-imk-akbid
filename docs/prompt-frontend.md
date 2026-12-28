# Prompt Frontend — Tugas 8 (Portal Akademi Kebidanan)

Buatkan implementasi halaman publik dan antarmuka modul khusus **Kegiatan Pengabdian Masyarakat (`community_services`)** untuk **Portal Akademi Kebidanan** menggunakan **Laravel 13, Blade, Tailwind CSS, dan Alpine.js**.

## Acuan Proyek
- Spesifikasi fitur & alur pengguna: `docs/PRD.md`
- Aturan kerja agen: `AGENTS.md`
- Referensi visual & komponen: folder `design/` (`01-beranda-publik.html`, `02-pengabdian-masyarakat.html`, `03-detail-kegiatan-pengabdian.html`, `04-admin-dashboard-pengabdian.html`, `design-tokens.json`, `components/`)

## Halaman Publik yang Dibutuhkan
1. **Beranda Publik (`/`)**
   - Navbar responsif (menu mobile dengan Alpine.js)
   - Hero section, sambutan direktur, visi-misi, program studi, fasilitas
   - Ringkasan berita, pengumuman, dan cuplikan kegiatan `community_services`
   - Footer informasi institusi
2. **Daftar Pengabdian Masyarakat (`/pengabdian-masyarakat`)**
   - Grid/kartu kegiatan `community_services` dengan pencarian/filter sederhana
   - Badge kategori/status kegiatan dan tombol menuju detail
3. **Detail Kegiatan (`/pengabdian-masyarakat/{slug}`)**
   - Judul, tanggal, lokasi, sasaran masyarakat, deskripsi lengkap, dan navigasi kembali

## Kriteria Responsif & Teknis
- Wajib rapi tanpa horizontal scroll pada lebar **360 px** (mobile) dan **1366 px** (desktop).
- Gunakan token warna, tipografi, dan gaya komponen yang selaras dengan `design/design-tokens.json` dan `design/DESIGN.md`.
- Pisahkan layout utama (`layouts/app.blade.php`) dan komponen Blade yang dapat dipakai ulang.
- Jangan menaruh `.env`, API key, atau kredensial apa pun di dalam kode atau commit.
