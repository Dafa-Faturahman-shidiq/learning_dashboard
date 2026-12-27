# Learning Dashboard

Platform **Dashboard Belajar & Kursus (Mini LMS)** berbasis web yang dibangun secara bertahap dimulai dari **HTML dan CSS murni** untuk memperkuat fondasi web sebelum menggunakan JavaScript maupun framework.

> **Status Proyek:** Tahap 1 — Fondasi HTML & CSS Murni (statis & responsif). Struktur folder `js/` sudah disiapkan untuk tahap interaktivitas berikutnya.

## Daftar Isi

- [Fitur Utama](#fitur-utama)
- [Halaman Aplikasi](#halaman-aplikasi)
- [Konsep & Best Practice](#konsep--best-practice)
- [Struktur Direktori](#struktur-direktori)
- [Cara Menjalankan](#cara-menjalankan)
- [Aturan Pemanggilan File](#aturan-pemanggilan-file)
- [Roadmap Pengembangan](#roadmap-pengembangan)
- [Lisensi](#lisensi)

## Fitur Utama

### Tahap 1: HTML & CSS Murni (Saat Ini)
- Tata letak dashboard responsif dengan pendekatan *mobile-first* (sidebar, header, area konten utama).
- Katalog kursus berbasis CSS Grid dengan rasio gambar konsisten (`aspect-ratio: 16 / 9`).
- Ruang belajar dengan daftar silabus model akordion menggunakan elemen bawaan `<details>` dan `<summary>`.
- Mode gelap (*dark mode*) otomatis mengikuti preferensi perangkat via `@media (prefers-color-scheme: dark)` dan CSS Custom Properties.
- Validasi form dasar HTML5 (`required`, `type="email"`, `minlength`) lengkap dengan styling `:valid`, `:invalid`, dan `:focus-visible`.

### Tahap 2: JavaScript Murni (Direncanakan)
- Pencarian dan filter kategori kursus secara *real-time*.
- Penyimpanan progres materi selesai ke `localStorage`.
- Toggle *dark/light mode* manual yang tersimpan lintas halaman.
- Navigasi modul dinamis dan pembaruan profil sederhana di sisi klien.
- Validasi interaktif form masuk dan daftar akun.

## Halaman Aplikasi

| File | Deskripsi |
| :--- | :--- |
| `index.html` | Dashboard utama (sapaan, ringkasan progres, kursus aktif, *lanjutkan belajar*) |
| `pages/courses.html` | Katalog seluruh kursus |
| `pages/course-detail.html` | Ringkasan dan daftar silabus per kursus |
| `pages/lesson.html` | Ruang belajar (area materi/video, blok kode, dan panel modul) |
| `pages/profile.html` | Profil pelajar, statistik belajar, dan form pengaturan |
| `pages/login.html` | Halaman masuk akun |
| `pages/register.html` | Halaman pendaftaran akun baru |
| `404.html` | Halaman cadangan saat URL tidak ditemukan *(opsional)* |

## Konsep & Best Practice

**HTML**
- **Struktur Semantik:** Menggunakan `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`, `<figure>`, dan `<figcaption>`.
- **Hierarki Heading:** Satu `<h1>` per halaman, diikuti `<h2>` dan `<h3>` secara berurutan.
- **Aksesibilitas Dasar:** Atribut `alt` pada gambar, pasangan `<label for="...">` dan `id` pada input, serta tautan *skip to content*.
- **Performa Media:** Penggunaan `loading="lazy"` pada thumbnail kartu kursus dan `<meta name="viewport">` di setiap halaman.

**CSS**
- **Design Tokens:** Warna, jarak (*spacing*), tipografi, radius sudut, dan bayangan dikelola terpusat di `css/variables.css`.
- **Grid & Flexbox:** CSS Grid untuk kerangka utama dan galeri kartu; Flexbox untuk perataan komponen satu arah.
- **Mobile-First:** Gaya dasar ditulis untuk layar ponsel, lalu diperluas dengan `@media (min-width: ...)`.
- **Penamaan Konsisten:** Menggunakan pola BEM pada class CSS dan format `kebab-case` huruf kecil untuk seluruh nama file/folder.
- **Unit Relatif:** Mengutamakan `rem` untuk ukuran huruf/padding dan `ch` untuk lebar baris bacaan yang nyaman (60–75 karakter).

## Struktur Direktori

```text
learning-dashboard/
├── index.html                  # Halaman utama dashboard
├── 404.html                    # (Opsional) Halaman tidak ditemukan
├── README.md                   # Dokumentasi proyek
├── .gitignore                  # File/folder yang diabaikan Git
│
├── pages/
│   ├── courses.html            # Katalog semua kursus
│   ├── course-detail.html      # Ringkasan & daftar silabus kursus
│   ├── lesson.html             # Ruang belajar (materi + panel modul)
│   ├── profile.html            # Profil pelajar & pengaturan
│   ├── login.html              # Halaman masuk
│   └── register.html           # Halaman daftar akun baru
│
├── css/
│   ├── reset.css               # Normalisasi gaya bawaan browser
│   ├── variables.css           # Design tokens & dark mode
│   ├── layout.css              # Kerangka Grid (sidebar, header, main, footer)
│   ├── components.css          # Komponen ulang pakai (tombol, kartu, badge, form)
│   └── pages/
│       ├── dashboard.css       # Gaya khusus index.html
│       ├── courses.css         # Gaya khusus courses.html & course-detail.html
│       ├── lesson.css          # Gaya khusus lesson.html
│       ├── profile.css         # Gaya khusus profile.html
│       └── auth.css            # Gaya khusus login.html & register.html
│
├── js/
│   ├── main.js                 # Logika global (sidebar mobile, menu aktif)
│   ├── data/
│   │   ├── courses.js          # Data katalog kursus
│   │   └── lessons.js          # Data modul & isi materi
│   ├── utils/
│   │   ├── storage.js          # Helper localStorage
│   │   └── theme.js            # Toggle dark/light mode
│   └── pages/
│       ├── dashboard.js        # Logika khusus index.html
│       ├── courses.js          # Filter & pencarian kursus
│       ├── lesson.js           # Progres & navigasi modul
│       ├── profile.js          # Validasi & simpan profil
│       └── auth.js             # Validasi form login & register
│
└── assets/
    ├── images/
    │   ├── courses/            # Thumbnail kursus (16:9)
    │   ├── avatars/            # Foto profil pelajar & instruktur
    │   └── banners/            # Ilustrasi hero & halaman autentikasi
    ├── icons/
    │   ├── favicon.svg         # Ikon tab browser
    │   └── ui/                 # Ikon SVG antarmuka
    └── fonts/                  # (Opsional) File font lokal .woff2
```

## Cara Menjalankan

1. Clone atau unduh repositori ini:
   ```bash
   git clone [https://github.com/username/learning-dashboard.git](https://github.com/username/learning-dashboard.git)
   cd learning-dashboard
   ```
2. Buka proyek melalui server lokal agar jalur aset dan ES Module (`type="module"`) nantinya berjalan tanpa kendala CORS:
   - **Menggunakan VS Code:** Instal ekstensi **Live Server**, klik kanan `index.html`, lalu pilih **Open with Live Server**.
   - **Menggunakan Python:** Jalankan perintah berikut di folder root, lalu buka `http://localhost:8000` di browser:
     ```bash
     python3 -m http.server 8000
     ```

> Untuk tahap HTML & CSS murni, `index.html` juga bisa dibuka langsung di browser tanpa server lokal.

## Aturan Pemanggilan File

- Muat file CSS menggunakan `<link rel="stylesheet">` secara berurutan (hindari `@import` di dalam CSS):
  1. `reset.css`
  2. `variables.css`
  3. `layout.css` *(tidak perlu dimuat pada `login.html` dan `register.html`)*
  4. `components.css`
  5. CSS khusus halaman di dalam `css/pages/`
- Perhatikan perbedaan jalur relatif (*relative path*):
  - Di `index.html`: gunakan awalan `css/...`, `js/...`, `assets/...`
  - Di dalam folder `pages/`: gunakan awalan `../css/...`, `../js/...`, `../assets/...`
- Saat menambahkan file JavaScript nanti, muat di dalam `<head>` menggunakan atribut `defer` atau `type="module"` (jika memakai `import`/`export`).

## Roadmap Pengembangan

- [ ] Setup struktur folder, `reset.css`, dan `variables.css`
- [ ] Kerangka layout responsif & navigasi (`index.html`)
- [ ] Halaman katalog dan detail kursus (`courses.html`, `course-detail.html`)
- [ ] Halaman ruang belajar dengan akordion modul (`lesson.html`)
- [ ] Halaman profil & autentikasi (`profile.html`, `login.html`, `register.html`)
- [ ] Audit responsivitas & aksesibilitas dasar (kontras warna, navigasi keyboard)
- [ ] Integrasi JavaScript murni (`localStorage`, filter, dan toggle tema manual)

## Lisensi

Proyek ini dibuat untuk tujuan pembelajaran. Hak cipta © 2026 Dafa Faturahman Shidiq.