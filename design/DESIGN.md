---
name: "Akademi Kebidanan Harapan Bunda"
description: "Sistem desain bersih, menenangkan, dan profesional untuk portal akademik serta modul pengabdian masyarakat Akademi Kebidanan."
---

## Overview

Sistem desain ini dirancang untuk **Portal Institusi Akademi Kebidanan Harapan Bunda**, menghadirkan nuansa medis-akademik yang bersih, menenangkan, ramah, dan terpercaya. Pendekatan visual memadukan **Minimalism** dan **Corporate / Modern** melalui ruang putih yang lega, hierarki tipografi sans-serif yang jelas, serta palet warna teal kesehatan yang lembut dengan aksen hangat untuk ajakan bertindak (CTA) utama.

Antarmuka ditujukan bagi calon mahasiswa, dosen, mitra masyarakat, dan administrator kampus, dengan keterbacaan optimal pada layar ponsel (360 px) maupun desktop (1366 px).

## Colors

Palet warna berakar pada latar belakang putih bersih (`surface-container-lowest` dan `surface`) yang dipadukan dengan warna utama teal kesehatan (`primary`) untuk menumbuhkan rasa tenang dan profesionalisme, serta aksen hangat (`tertiary`) yang digunakan secara terukur pada tombol aksi utama dan sorotan penting.

- **Primary (Teal Kesehatan):** Mewakili ketenangan, kepedulian klinis, dan kepercayaan akademik.
- **Secondary (Sage Lembut):** Digunakan untuk lencana status, elemen pendukung, dan kontainer sekunder.
- **Tertiary (Aksen Hangat):** Digunakan secukupnya pada tombol aksi utama (*call-to-action*) dan indikator prioritas agar kontras namun tetap harmonis.
- **Status Semantic:** Warna `success`, `warning`, dan `info` hanya digunakan untuk menyampaikan status kegiatan (misalnya *Berlangsung*, *Terjadwal*, *Selesai*), bukan sebagai dekorasi.

```yaml
colors:
  success: "#15803D"
  on-success: "#FFFFFF"
  success-container: "#DCFCE7"
  on-success-container: "#14532D"
  warning: "#B45309"
  on-warning: "#FFFFFF"
  warning-container: "#FEF3C7"
  on-warning-container: "#78350F"
  info: "#0369A1"
  on-info: "#FFFFFF"
  info-container: "#E0F2FE"
  on-info-container: "#0C4A6E"
  light:
    primary: "#005C55"
    on-primary: "#FFFFFF"
    primary-container: "#0F766E"
    on-primary-container: "#A3FAEF"
    secondary: "#466460"
    on-secondary: "#FFFFFF"
    secondary-container: "#C5E6E1"
    on-secondary-container: "#173532"
    tertiary: "#9A4A00"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#B56100"
    on-tertiary-container: "#070606"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F7FAF8"
    on-background: "#181C1C"
    surface: "#F7FAF8"
    surface-dim: "#D7DBD9"
    surface-bright: "#FFFFFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F1F4F3"
    surface-container: "#EBEFED"
    surface-container-high: "#E5E9E7"
    surface-container-highest: "#E0E3E1"
    on-surface: "#181C1C"
    surface-variant: "#D9E5E2"
    on-surface-variant: "#3E4947"
    outline: "#6E7977"
    outline-variant: "#BDC9C6"
    inverse-surface: "#2D3130"
    inverse-on-surface: "#EEF1F0"
    inverse-primary: "#80D5CB"
    shadow: "#000000"
    scrim: "#000000"
  dark:
    primary: "#80D5CB"
    on-primary: "#003733"
    primary-container: "#0F766E"
    on-primary-container: "#A3FAEF"
    secondary: "#ACCDC8"
    on-secondary: "#173532"
    secondary-container: "#304E4B"
    on-secondary-container: "#C8E9E4"
    tertiary: "#FFB77D"
    on-tertiary: "#4D2600"
    tertiary-container: "#A15600"
    on-tertiary-container: "#FFE6D5"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#101414"
    on-background: "#E0E3E1"
    surface: "#101414"
    surface-dim: "#101414"
    surface-bright: "#363A39"
    surface-container-lowest: "#0B0F0E"
    surface-container-low: "#181C1C"
    surface-container: "#1C2020"
    surface-container-high: "#262B2A"
    surface-container-highest: "#313635"
    on-surface: "#E0E3E1"
    surface-variant: "#3E4947"
    on-surface-variant: "#BDC9C6"
    outline: "#889391"
    outline-variant: "#3E4947"
    inverse-surface: "#E0E3E1"
    inverse-on-surface: "#2D3130"
    inverse-primary: "#006A63"
    shadow: "#000000"
    scrim: "#000000"
```

## Typography

Sistem ini menggunakan pasangan font sans-serif yang modern dan sangat mudah dibaca: **Plus Jakarta Sans** untuk judul dan tajuk agar berwibawa namun ramah, **Lato** untuk teks isi dan label antarmuka yang nyaman dibaca dalam paragraf panjang maupun tabel data, serta **Spline Sans Mono** untuk kode kegiatan, tanggal numerik, dan data tabular.

```yaml
typography:
  display-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 52px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 30px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 40px
    letterSpacing: -0.25px
  headline-lg-mobile:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.15px
  headline-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.1px
  title-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Lato"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-md:
    fontFamily: "Lato"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Lato"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Lato"
    fontSize: 14px
    fontWeight: 700
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Lato"
    fontSize: 12px
    fontWeight: 700
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Lato"
    fontSize: 12px
    fontWeight: 700
    lineHeight: 14px
    letterSpacing: 0.25px
  mono-md:
    fontFamily: "Spline Sans Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

Tata letak menggunakan **Fluid Grid** pada layar ponsel (360 px) dengan margin halaman 16 px–24 px, dan **Fixed-Max-Width Grid** (maksimal 1200 px, 12 kolom dengan *gutter* 24 px) pada layar desktop (1366 px). Skala spasi berbasis kelipatan 8 px (dengan setengah langkah 4 px untuk penyesuaian mikro) menjaga ritme antar bagian tetap konsisten.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 48px
  page-margin: 24px
```

## Elevation & Depth

Hierarki visual dibangun melalui **Tonal Layers** dan **Low-Contrast Outlines**: latar belakang halaman menggunakan warna lembut (`light-surface`), sedangkan kartu konten, tabel admin, dan formulir menggunakan putih murni (`light-surface-container-lowest`) dengan garis tepi tipis (`light-outline-variant`) dan bayangan sangat halus pada elemen interaktif yang melayang. Hindari bayangan tebal atau batas ganda yang membuat antarmuka terasa berat.

## Shapes

Bahasa bentuk memadukan ketegasan akademik dengan keramahan layanan kesehatan melalui sudut membulat yang moderat: kartu dan kontainer utama menggunakan `rounded-lg` (16 px) atau `rounded-md` (12 px), tombol dan input menggunakan `rounded` (8 px), dan lencana status menggunakan `rounded-full`.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Gerakan bersifat tenang, cepat, dan fungsional. Umpan balik interaktif pada tombol dan tautan merespons dalam 100 ms, sedangkan panel modal atau laci navigasi masuk secara halus dengan perlambatan alami. Tidak ada animasi berulang yang mengalihkan perhatian dari konten.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 160ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Nada bicara:** Hangat, profesional, informatif, dan mudah dipahami oleh masyarakat umum maupun sivitas akademika.
- **Kapitalisasi:** Gunakan *Title Case* untuk nama institusi, menu navigasi, dan judul halaman utama; gunakan *Sentence case* untuk subjudul, label formulir, dan deskripsi.
- **Label tombol:** Gunakan frasa kata kerja yang jelas tujuannya (contoh: "Jelajahi Program Studi", "Lihat Detail Kegiatan", "Tambah Kegiatan", "Simpan Perubahan").
- **Format data:** Gunakan format tanggal Indonesia yang konsisten (`14 Mei 2026`), dan kelas `tabular-nums` pada tanggal, kode kegiatan, serta jumlah peserta.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
