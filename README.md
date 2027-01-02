<p align="center"><img src="assets/logo.webp" alt="Logo Hakim Learning Center" width="140"></p>

# Hakim Learning Center

Situs statis resmi **Hakim Learning Center** — kursus Bahasa Prancis, Jerman, dan Spanyol level **A1–B1**. **Kelas Reguler & Intensif** khusus offline tatap muka di **Pare**, Jawa Timur; **Private Class (1-on-1)** tersedia online (Google Meet 60 menit/meeting, jam fleksibel) dan offline di Pare.

- **Live:** https://hakimlc.web.id
- **WhatsApp Admin:** [+62 823-3265-7247](https://wa.me/6282332657247)
- **Instagram:** [@hakimlcpare](https://www.instagram.com/hakimlcpare)
- **Alamat Offline:** Jl. Krakatau No. 62, Tulungrejo, Pare, Jawa Timur ([Google Maps](https://share.google/ncJcxyfSZCNutGvRH))

## Struktur Folder

```text
.
├── index.html                        # Halaman utama
├── 404.html                          # Halaman tidak ditemukan (noindex)
├── kursus-bahasa-prancis-pare/
│   └── index.html                    # Halaman kursus Bahasa Prancis A1–B1
├── kursus-bahasa-jerman-pare/
│   └── index.html                    # Halaman kursus Bahasa Jerman A1–B1
├── kursus-bahasa-spanyol-pare/
│   └── index.html                    # Halaman kursus Bahasa Spanyol A1–B1
├── assets/
│   ├── foto/
│   │   ├── kelas-1.webp              # Foto real suasana belajar (peserta & tutor)
│   │   ├── kelas-2.webp              # Foto real suasana belajar (kegiatan luar ruang)
│   │   ├── kelas-3.webp              # Foto real suasana belajar (sesi diskusi santai)
│   │   ├── kelas-4.webp              # Foto real suasana belajar (kelas tatap muka)
│   │   ├── kelas-5.webp              # Foto real suasana belajar (peserta putra)
│   │   └── kelas-6.webp              # Foto real suasana belajar (peserta putri)
│   ├── logo.webp                     # Logo resmi
│   ├── og-image.png                  # Gambar preview sosial (Open Graph & Twitter Card)
│   ├── favicon.png                   # Favicon 64×64
│   ├── favicon-32.png                # Favicon 32×32
│   └── apple-touch-icon.png          # Ikon Apple Touch 180×180
├── CNAME                             # Domain kustom GitHub Pages (hakimlc.web.id)
├── robots.txt                        # Aturan crawler & lokasi sitemap
├── sitemap.xml                       # Peta situs halaman utama dan 3 halaman bahasa
├── llms.txt                          # Ringkasan resmi entitas untuk mesin pencari AI
└── README.md                         # Dokumentasi repositori
```

## Fitur Utama

- **Galeri foto real:** Section **Suasana Belajar di Hakim** (`#galeri`) menampilkan 6 foto asli kegiatan belajar (`assets/foto/kelas-1.webp`–`kelas-6.webp`) tepat sebelum ulasan di halaman utama dan 3 halaman bahasa — grid rapi di desktop, carousel geser horizontal dengan navigasi dots di mobile, bingkai kartu pos, `aspect-ratio: 4 / 3`, `object-fit: cover`, `loading="lazy"`, `decoding="async"`, dan teks `alt` deskriptif Bahasa Indonesia.
- **No pinch zoom:** Tag meta `viewport` di halaman utama, 3 halaman bahasa, dan `404.html` diset ke `width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover`, dilengkapi `touch-action: manipulation` pada `html`/`body` untuk mematikan double-tap zoom tanpa mengganggu scroll maupun carousel.
- **Animasi smooth:** Animasi pesawat hero (mengikuti kurva lintasan SVG) dan route plane, scroll reveal 3D perspektif serta parallax hero berbasis `requestAnimationFrame`/lerp yang hanya mengubah `transform`/`opacity` dengan `will-change` seperlunya, hover tilt di desktop, dan dukungan penuh `prefers-reduced-motion`.

## Catatan Fakta Penting

- **Level & bahasa:** Bahasa Prancis (FR), Bahasa Jerman (DE), dan Bahasa Spanyol (ES) level **A1–B1** secara bertahap dari dasar.
- **Mode belajar:** **Kelas Reguler & Intensif** hanya **offline** tatap muka di **Pare** (Jl. Krakatau No. 62, Tulungrejo, Pare, Jawa Timur). **Private Class (1-on-1)** tersedia **online** via Google Meet (60 menit/meeting, jam fleksibel) untuk seluruh Indonesia dan **offline** tatap muka di Pare.
- **Jam layanan (profil Google):** Senin–Jumat 07.00–17.00 WIB, Sabtu 08.00–12.00 WIB, Minggu tutup.
- **Harga & program resmi (Prancis / Jerman / Spanyol):**
  - **Kelas Reguler (khusus offline di Pare):** Rp1.200.000/bulan (4 pekan), 1,5 jam/hari Senin–Jumat. Level **A1 ditempuh 4 bulan** (total A1: 4 × Rp1.200.000 = Rp4.800.000). Durasi A2 dan B1 tidak ditetapkan tetap. Fasilitas buku pelajaran, softcopy & audio materi, dan e-certificate.
  - **Kelas Intensif (khusus offline di Pare):** Rp2.300.000/bulan (4 pekan), 3 jam/hari (180 menit) Senin–Jumat, tanpa minimal kuota. Level **A1 ditempuh 2 bulan** (total A1: 2 × Rp2.300.000 = Rp4.600.000). Durasi A2 dan B1 tidak ditetapkan tetap. Fasilitas buku pelajaran, softcopy & audio materi, dan e-certificate (Prancis A1.1: Méthode de Français Tendance A1, Cahier d'activité Tendance A1, video & audio Tendance A1; Jerman A1.1: Netzwerk Kursbuch A1.1, Hören und Sprechen A1.1, Grammatik Übungen A1.1, kelas baru dibuka tiap bulan).
  - **Private Class (1-on-1, online & offline di Pare):** 5 jam Rp495.000 · 10 jam Rp950.000 · 20 jam Rp1.850.000 — progres tergantung kecepatan siswa & variatif tiap peserta; via Google Meet 60 menit/meeting (online), flexible time, bisa request materi, free soft-copy materi & free e-certificate tiap selesai program; cetak buku +Rp100.000 (kelas offline).
- **Jadwal & pendaftaran:** Konfirmasi jadwal terbaru dan pendaftaran dilakukan langsung melalui **WhatsApp admin** (`+62 823-3265-7247`).
- **Pengelolaan aset:** File `CNAME`, `robots.txt`, `sitemap.xml`, `llms.txt`, dan `404.html` berada di root situs; gambar dan ikon berada di `assets/`, sedangkan foto galeri real berada di `assets/foto/`.
