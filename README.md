# Hakim Learning Center

Situs statis resmi **Hakim Learning Center** — kursus Bahasa Prancis, Jerman, dan Spanyol level **A1–B1** dengan kelas online jam fleksibel untuk seluruh Indonesia dan kelas offline tatap muka di **Pare**, Jawa Timur.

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
│   ├── logo.webp                     # Logo resmi (direferensikan via /assets/logo.webp)
│   └── og-image.png                  # Gambar preview sosial (Open Graph & Twitter Card)
├── favicon.png                       # Favicon 64×64 (tetap di root)
├── favicon-32.png                    # Favicon 32×32 (tetap di root)
├── apple-touch-icon.png              # Ikon Apple Touch 180×180 (tetap di root)
├── CNAME                             # Domain kustom GitHub Pages (hakimlc.web.id)
├── robots.txt                        # Aturan crawler & lokasi sitemap
├── sitemap.xml                       # Peta situs halaman utama dan 3 halaman bahasa
├── llms.txt                          # Ringkasan resmi entitas untuk mesin pencari AI
└── README.md                         # Dokumentasi repositori
```

## Deploy ke GitHub Pages

Situs ini berupa HTML statis murni tanpa build step.

1. Push isi folder ini ke branch **`main`** repositori GitHub.
2. Buka **Settings → Pages** di repositori GitHub.
3. Pada **Build and deployment → Source**, pilih **Deploy from a branch**.
4. Pilih branch **`main`** dan folder **`/ (root)`**, lalu klik **Save**.
5. Pastikan file `CNAME` tetap berada di root berisi `hakimlc.web.id`, dan arahkan DNS domain ke GitHub Pages agar HTTPS aktif.

## Catatan Fakta Penting

- **Level & bahasa:** Bahasa Prancis (FR), Bahasa Jerman (DE), dan Bahasa Spanyol (ES) level **A1–B1** secara bertahap dari dasar.
- **Mode belajar:** Kelas **online** dengan jam fleksibel untuk peserta dari seluruh Indonesia, serta kelas **offline** tatap muka di **Pare** (Jl. Krakatau No. 62, Tulungrejo, Pare, Jawa Timur).
- **Jam layanan (profil Google):** Senin–Jumat 07.00–17.00, Sabtu 08.00–12.00, Minggu tutup.
- **Biaya, jadwal & pendaftaran:** Harga tidak dipublikasikan di situs. Semua konfirmasi biaya, durasi, jadwal terbaru, dan metode pembayaran dilakukan langsung melalui **WhatsApp admin** (`+62 823-3265-7247`).
- **Pengelolaan aset:** File `CNAME`, `robots.txt`, `sitemap.xml`, `llms.txt`, `404.html`, serta `favicon.png`, `favicon-32.png`, dan `apple-touch-icon.png` wajib tetap berada di root.
