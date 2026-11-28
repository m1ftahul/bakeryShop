# SweetBake Bakery — Projek Website Kelas

Laman web statik (HTML + Tailwind CSS) untuk kedai bakery **SweetBake Bakery**,
dibina mengikut senarai keperluan kelas.

## Cara buka

Klik dua kali `index.html` — tiada pemasangan diperlukan.

## Maklumat wajib (mesti sama pada semua halaman)

| Perkara | Nilai |
|---|---|
| Nama brand | SweetBake Bakery |
| Slogan | Roti Segar, Kehidupan Lebih Manis |
| Alamat | No 12, Jalan Seri Murni 1, Taman Seri Murni, 43000 Kajang, Selangor |
| No. telefon | 012-345 6789 |
| No. WhatsApp | 012-345 6789 |
| E-mel | hello@sweetbakery.com |
| Waktu operasi | Isnin – Ahad, 8.00 pagi – 7.00 malam |
| Instagram | @sweetbakebakery |

## Struktur fail

| Fail | Halaman |
|---|---|
| `index.html` | 01 Home |
| `tentang.html` | 02 Tentang Kami |
| `produk.html` | 03 Produk (senarai + penapis kategori) |
| `blog.html` | 04 Blog (senarai artikel) |
| `hubungi.html` | 05 Hubungi Kami (borang, peta, FAQ) |
| `produk-*.html` | 6 halaman detail produk |
| `blog-*.html` | 3 halaman artikel |
| `assets/config.js` | Warna & font Tailwind |
| `assets/site.js` | Menu mudah alih, penapis, borang, animasi |
| `assets/style.css` | Gaya tambahan kecil |
| `arkib/` | Fail lama sebelum projek ini (tidak digunakan) |

## Senarai semak keperluan

- [x] Homepage yang menarik — `index.html`
- [x] About Us / Tentang Kami — `tentang.html`
- [x] Senarai produk / menu bakery — `produk.html`
- [x] Halaman detail produk — 6 halaman `produk-*.html`
- [x] Blog / artikel — `blog.html` + 3 artikel
- [x] Contact Page — `hubungi.html`
- [x] Borang pertanyaan — `hubungi.html`
- [x] Butang WhatsApp — navbar, hero, butang terapung (semua halaman)
- [x] Lokasi kedai + Google Map — `index.html` dan `hubungi.html`
- [x] Testimoni pelanggan — `index.html` dan `tentang.html`
- [x] FAQ — `hubungi.html#faq`
- [x] Link media sosial — footer semua halaman
- [x] Nama brand, alamat, telefon, e-mel, waktu operasi — semua 14 halaman
- [x] Mesra telefon (responsif)
- [x] Mudah dilayari
- [x] Asas SEO — title & meta description unik, canonical, Open Graph, satu `<h1>`, teks alt, data berstruktur `Bakery`
- [x] Loading laju — imej `loading="lazy"`, satu fail font, JS ringkas

## Perkara untuk ditukar sebelum guna sebenar

1. **Nombor WhatsApp** — cari `60123456789` dan ganti dengan nombor sebenar.
2. **Google Map** — sekarang mencari "Taman Seri Murni, Kajang". Untuk pin tepat,
   ambil kod embed sebenar dari Google Maps (Share → Embed a map).
3. **Borang pertanyaan** — sekarang menyediakan mesej WhatsApp; sambungkan ke
   Formspree/e-mel jika mahu simpan rekod.
4. **Domain** — `canonical` guna `https://sweetbakery.com/`; tukar kepada domain sebenar.
5. **Tailwind CDN** — sesuai untuk latihan kelas. Untuk laman sebenar, guna Tailwind CLI
   supaya fail CSS lebih kecil dan laman lebih laju.
