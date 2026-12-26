<p align="center">
  <img src="docs/readme/readme-banner.svg" alt="Banner Zadify, bekal digital untuk membaca Al-Qur'an dan menjaga rutinitas ibadah" width="100%" />
</p>

<p align="center">
  <img src="public/zadify-logo.svg" alt="Logo Zadify" width="120" height="120" />
</p>

<h1 align="center">Zadify</h1>

<p align="center">
  <strong>Bekal digital untuk membaca Al-Qur'an dan menjaga rutinitas ibadah.</strong><br>
  <em>Baca mushaf, dengarkan murottal, cek jadwal sholat dan arah kiblat, belajar materi dasar, lalu catat progres tilawah dalam satu aplikasi web.</em>
</p>

<p align="center">
  <a href="https://zadify.vercel.app/"><strong>Buka Live Demo</strong></a> •
  <a href="#modul-utama">Modul Utama</a> •
  <a href="#cara-memakai">Cara Memakai</a> •
  <a href="#menjalankan-lokal">Menjalankan Lokal</a> •
  <a href="#status-dan-batasan">Status dan Batasan</a>
</p>

## Tentang Zadify

Nama Zadify diambil dari kata *zad* yang berarti bekal. Aplikasi ini dibuat untuk membantu muslim menjadikan Al-Qur'an dan ibadah harian lebih mudah diakses dari browser, tanpa harus berpindah ke banyak aplikasi untuk kebutuhan yang saling berkaitan.

Zadify adalah aplikasi web berbasis Next.js dan React. Demo publiknya tersedia di [zadify.vercel.app](https://zadify.vercel.app/).

## Visualisasi Website

Urutan visualnya mengikuti alur memakai Zadify: dashboard sebagai pintu masuk, reader Al-Fatihah untuk fitur inti, Skill Tree & Roadmap Belajar untuk progres belajar, jadwal sholat dan kiblat untuk rutinitas harian, pencarian ayat untuk eksplorasi, lalu Arcade dan Zad Mentor AI sebagai penutup gamifikasi.

![Dashboard Zadify dengan workspace ibadah, edukasi, dan tools](docs/readme/01-dashboard.svg)

*Dashboard sebagai pintu masuk modul ibadah, edukasi, dan tools dalam satu layar.*

![Reader Al-Fatihah dengan teks Arab bertajwid, transliterasi, terjemahan, dan tombol murottal per ayat](docs/readme/02-reader-al-fatihah.svg)

*Reader Al-Fatihah: teks Arab, transliterasi Latin, terjemahan, dan kontrol murottal per ayat.*

![Skill Tree dan Roadmap Belajar dengan level dasar dan modul bertahap](docs/readme/03-skill-tree.svg)

*Skill Tree & Roadmap Belajar: jalur materi bertahap dari level dasar.*

![Jadwal sholat dan arah kiblat dengan countdown sholat berikutnya](docs/readme/04-jadwal-kiblat.svg)

*Jadwal sholat harian, amalan sunnah, dan kompas arah kiblat. Kompas aktif sesudah izin sensor perangkat diberikan.*

![Pencarian ayat kata Sabar dengan hasil ter-highlight](docs/readme/05-pencarian-ayat.svg)

*Pencarian ayat berdasarkan terjemahan dan teks Arab, dengan kata kunci ter-highlight pada hasil.*

![Arcade Islami dan panel Zad Mentor AI](docs/readme/06-arcade-zad-mentor.svg)

*Arcade Islami untuk latihan sambil bermain, ditemani panel Zad Mentor AI. Jawaban AI adalah bantuan belajar, bukan fatwa.*

## Modul Utama

### Al-Qur'an dan Murottal

- Membaca teks Al-Qur'an per surah dan ayat dari Quran.com API v4.
- Bantuan tajwid visual dengan legenda tujuh kelompok hukum, transliterasi Latin, dan terjemahan.
- Audio murottal per ayat dan per surah. Pilihan qari pada source mencakup Mishari Rashid al-Afasy, Abdul Basit Abdul Samad, Abu Bakr al-Shatri, Maher Al Muaiqly, dan Saad al-Ghamdi.
- Membuat, mengunduh, dan membagikan kartu kutipan ayat sebagai gambar.
- Mengunduh surah untuk disimpan di IndexedDB perangkat, sesuai dukungan browser.

### Jadwal Sholat dan Kiblat

- Jadwal sholat harian dari Aladhan API, termasuk Terbit atau Syuruq.
- Lokasi GPS atau pilihan manual 25 kota Indonesia. Koordinat bawaan source adalah Banjarbaru.
- Kompas kiblat memakai geolokasi dan sensor orientasi perangkat bila browser dan perangkat mendukungnya.
- Checklist harian dan tracker amalan sunnah, termasuk Dhuha dan rekomendasi puasa sunnah.

### Kalender Hijriyah

- Widget tanggal Hijriyah pada beranda dan tanggal Hijriyah pada halaman jadwal sholat.
- Daftar 18 momen Islam pada source, dari Tahun Baru Hijriyah sampai Hari Tasyrik, dengan navigasi momen berikutnya.
- Ini widget dan pengingat, bukan halaman kalender Hijriyah penuh.

### Skill Tree & Roadmap Belajar

- Sembilan modul belajar pada source: Rukun Iman dan Islam, tata cara bersuci, panduan sholat, huruf hijaiyah, tajwid dasar, adab dan doa harian, sirah nabi, tafsir ayat populer, serta fikih muamalah.
- Delapan belas subtopik materi dan kuis pemahaman pada tiap modul.
- Level dan progres belajar sebagai penanda perjalanan.

### Kalkulator Syariat

- Kalkulator zakat.
- Kalkulator waris faraid.
- Perencana tabungan haji dan umroh.

Hasil kalkulator adalah alat bantu hitung. Untuk keputusan zakat, waris, atau ibadah yang berdampak besar, tetap periksa kembali ke sumber syariat dan pihak yang kompeten.

### Game dan Latihan

- Enam game arcade pada hub: Tebak Ayat, Sambung Ayat, Trivia Islam, Wordle Islami, Memory Match, dan Tajwid Ninja.
- Mode PvP Quiz Arena sebagai route tanding terpisah.
- Zad Points, pencapaian, dan leaderboard sebagai lapisan gamifikasi.

### Pencarian Al-Qur'an

- Mencari kata atau frasa melalui proxy `/api/search` ke Quran.com API v4.
- Menyorot hasil yang cocok agar ayat tujuan lebih cepat ditemukan.
- Fallback exact phrase untuk kata umum yang tidak memberi hasil pada pencarian utama.

### Progres Tilawah

- Heatmap konsistensi tilawah dan ibadah 70 hari terakhir.
- Ringkasan mingguan, streak, dan pelacak target khatam berdasarkan progres bacaan.

### Zad Mentor AI

- Asisten percakapan untuk membantu bertanya seputar Al-Qur'an, fiqih, dan adab.
- Source memakai Google Generative AI dengan model `gemini-3.6-flash`, riwayat percakapan terbatas, dan rate limit 15 request per menit per IP pada memori server.
- Jawaban AI adalah bantuan belajar, bukan fatwa. Periksa kembali dalil dan konteksnya sebelum dijadikan pegangan.

## Cara Memakai

1. Buka [zadify.vercel.app](https://zadify.vercel.app/).
2. Pilih modul dari beranda, misalnya Al-Qur'an, Jadwal Sholat, Skill Tree & Roadmap Belajar, atau Kalkulator.
3. Untuk membaca, buka surah lalu pilih ayat. Gunakan kontrol audio bila ingin mendengarkan murottal.
4. Untuk jadwal sholat dan kiblat, izinkan akses lokasi atau pilih lokasi secara manual. Kompas membutuhkan sensor perangkat dan izin browser.
5. Untuk belajar, selesaikan materi lalu kerjakan kuisnya.
6. Untuk bertanya ke Zad Mentor AI, tulis pertanyaan yang spesifik dan periksa kembali rujukan pada jawabannya.

## Teknologi

| Bagian | Teknologi | Kegunaan |
|---|---|---|
| Framework | Next.js 16.3.0 | Routing, rendering, dan API route |
| Antarmuka | React 19.2.8 dan React DOM 19.2.8 | Komponen dan interaksi pengguna |
| Bahasa | TypeScript 5 | Tipe data dan pemeriksaan statis |
| Styling | Tailwind CSS 4 | Utility styling dan design token |
| Animasi | Framer Motion 12.43.0 | Transisi dan animasi antarmuka |
| State | Zustand 5.0.14 | State global aplikasi |
| AI | Google Generative AI SDK 0.24.1 | Integrasi Zad Mentor AI |
| Data Al-Qur'an | Quran.com API v4 | Surah, ayat, terjemahan, recitation, dan pencarian |
| Jadwal sholat | Aladhan API | Waktu sholat berdasarkan koordinat dan metode perhitungan source |
| Penyimpanan lokal | Zustand, IndexedDB, localStorage fallback | Progres, pengaturan, storage berat, dan surah unduhan |
| PWA | Web App Manifest dan Service Worker | Instalasi standalone dan cache rute/aset penting |
| Deployment | Vercel | Hosting demo publik |

Versi di atas mengikuti `package.json` pada audit 26 Desember 2026. Tanda rentang versi pada dependency tidak ditulis sebagai versi terkunci.

## Arsitektur

```text
Pengguna
  -> Next.js App Router dan komponen React
  -> Zustand store untuk progres, audio, belajar, sholat, dan gamifikasi
  -> IndexedDB untuk storage berat dan surah unduhan, localStorage sebagai fallback
  -> API route Zadify
       -> Quran.com API v4 untuk data dan pencarian Al-Qur'an
       -> Aladhan API untuk jadwal sholat
       -> Google Gemini untuk Zad Mentor AI
  -> Service Worker untuk cache aset, chunk, dan fallback navigasi offline
```

## Struktur Direktori

Struktur berikut cocok dengan tree source yang diaudit pada 26 Desember 2026:

```text
Zadify/
├── public/              # Banner, logo, ikon PWA, manifest.json, sw.js
├── src/
│   ├── app/             # Route halaman dan API route Next.js
│   ├── components/      # Komponen home, layout, prayer, quran, dua, settings, ui
│   ├── data/            # Asmaul Husna, doa, bank soal kuis dan trivia
│   ├── hooks/           # Hook store dan tema waktu
│   ├── lib/             # API, parser tajwid, IndexedDB, offline Quran, utilitas
│   ├── store/           # Store Zustand per domain
│   └── types/           # Tipe Quran dan prayer
├── components.json      # Konfigurasi komponen
├── eslint.config.mjs    # Konfigurasi ESLint
├── next.config.ts       # Konfigurasi Next.js
├── package.json         # Dependency dan script
├── package-lock.json    # Lockfile npm
├── postcss.config.mjs   # Konfigurasi PostCSS dan Tailwind CSS 4
└── tsconfig.json        # Konfigurasi TypeScript
```

## Menjalankan Lokal

### Prasyarat

- Node.js dan npm.
- Kunci API Google Gemini bila ingin memakai fitur Zad Mentor AI secara lokal.

### Instalasi

```bash
git clone https://github.com/RahmannCH/Zadify.git
cd Zadify
npm install
```

### Konfigurasi

Buat file `.env.local` di root project untuk fitur AI:

```env
GEMINI_API_KEY=isi_kunci_api_sendiri
```

Jangan commit `.env.local` dan jangan membagikan nilai kunci API ke publik.

### Jalankan Development Server

```bash
npm run dev
```

Buka `http://localhost:3000` di browser.

### Script yang Tersedia

| Perintah | Kegunaan |
|---|---|
| `npm run dev` | Menjalankan development server |
| `npm run build` | Membuat build production |
| `npm run start` | Menjalankan hasil build production |
| `npm run lint` | Menjalankan ESLint |

Belum ada script test pada `package.json` yang diaudit.

## Status dan Batasan

- Demo publik berjalan di Vercel pada domain `zadify.vercel.app`.
- Fitur AI membutuhkan konfigurasi kunci API dan koneksi ke layanan Google Gemini.
- Kompas kiblat bergantung pada sensor, izin browser, dan kalibrasi perangkat.
- Jadwal sholat bergantung pada lokasi dan metode perhitungan yang dipakai aplikasi.
- PWA punya manifest standalone, ikon 192 dan 512, serta service worker yang precache rute penting, cache-first aset statis, stale-while-revalidate chunk Next.js, dan network-first navigasi dengan fallback cache. Itu bukan janji semua fitur dan data tersedia offline. Instalasi dan perilaku offline tetap perlu diuji di perangkat nyata sebelum disebut offline ready penuh.
- Rate limit Zad Mentor disimpan di memori proses server, jadi batasnya bisa reset saat instance berganti dan tidak sama dengan rate limit terdistribusi.
- Homepage repo GitHub masih menunjuk domain lama. Domain demo kanonis README ini adalah zadify.vercel.app.

## Lisensi

Zadify dirilis dengan [Lisensi MIT](LICENSE). Kamu boleh memakai, menyalin, mengubah, dan mendistribusikan software ini, termasuk untuk keperluan komersial, selama pemberitahuan copyright dan teks lisensi MIT tetap disertakan. Software ini disediakan apa adanya tanpa garansi.

## Penutup

Dibuat oleh [Rahman CH](https://github.com/RahmannCH). Semoga Zadify bermanfaat sebagai bekal belajar dan ibadah sehari hari.
