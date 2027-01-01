# Portofolio Usman

Website *landing page* portofolio pribadi **Usman Baqri Danadiyaksa** yang dibuat menggunakan HTML5 semantik, CSS3 (file terpisah `style.css`), dan JavaScript murni (*frontend* tanpa *backend*/database).

## Identitas
- **Nama:** Usman Baqri Danadiyaksa
- **NIM:** 5250411012
- **Repositori:** https://github.com/usmanbqr/portofolio
- **Live Demo:** https://usmanbqr.github.io/portofolio/

## Struktur Halaman
- **Header & Navigasi (`<header>`, `<nav>`):** Logo dua warna, menu navigasi responsif, dan tombol pengubah tema.
- **Hero Section (`#beranda`):** Perkenalan singkat, foto profil (`fotoku.jpeg`), dan dua tombol CTA (*Hubungi Saya* & *Lihat Portofolio*).
- **Keunggulan & Kemampuan (`#keunggulan`):** 3 kartu keterampilan teknis dan sikap kerja (*Hardware & Jaringan*, *Disiplin & Tanggung Jawab*, serta *Kerja Keras & Kerja Tim*).
- **Portofolio & Pengalaman / Social Proof (`#portofolio`):** 6 kartu pengalaman dan proyek (PKL Hardware, Lomba Jaringan Komputer, Kasir & Cek Stok Petshop, PMR, Aplikasi Bankir Sampah Python/Supabase, dan Proyek Robotik).
- **Hubungi Saya (`#kontak`):** Formulir kontak interaktif beserta kartu **Kontak Langsung** (tautan eksternal ke Instagram `@usmanza23`, Gmail, dan WhatsApp).
- **Footer (`<footer>`):** Informasi hak cipta situs.

## Teknologi & Syarat Teknis
- **HTML5 Semantik:** Menggunakan elemen `header`, `nav`, `main`, `section`, `article`, dan `footer`, lengkap dengan atribut `alt`, `aria-label`, dan `aria-hidden` pada elemen pendukung.
- **CSS3 (`style.css`):** Tata letak *Grid* dan *Flexbox* responsif untuk layar *desktop* (±1280 px) dan *mobile* (±375 px) tanpa *overflow* horizontal, dengan tema merah-hitam (gelap) dan putih-merah (terang).
- **JavaScript Murni:** Berjalan langsung di sisi browser tanpa *framework*, *database*, maupun `node_modules`.

## Fitur Interaktif (JavaScript)
- **Mode Gelap / Terang:** Tombol pengubah tema antara mode gelap (merah-hitam) dan mode terang (putih-merah).
- **Navigasi Responsif (Hamburger Menu):** Menu berubah menjadi ikon hamburger pada layar ≤768 px dan otomatis tertutup setelah salah satu tautan navigasi dipilih.
- **Validasi Form Kontak & Deteksi Typo:** Mengecek panjang minimal nama (≥3 karakter) dan menolak angka, memeriksa format serta typo pada 9 domain email umum (`gmial.com`, `gamil.com`, `gmai.com`, `gmail.con`, `gmail.co`, `yaho.com`, `yahoo.con`, `outlok.com`, `hotmial.com`), mengecek panjang pesan (≥10 karakter), lalu menampilkan peringatan merah per kolom atau pesan sukses.

## Struktur File
- `index.html` — Struktur HTML semantik utama dan logika JavaScript.
- `style.css` — Pengaturan gaya, tema gelap/terang, kartu kontak, dan tata letak responsif.
- `fotoku.jpeg` — Foto profil pada bagian Hero.
- `README.md` — Dokumentasi proyek.
- `screenshot-desktop.png` s.d. `screenshot-desktop4.png` — Tangkapan layar tampilan *desktop* (4 file).
- `screenshot-mobile.jpeg` s.d. `screenshot-mobile5.jpeg` — Tangkapan layar tampilan *mobile* (5 file).

## Tangkapan Layar

### Desktop
![Tampilan Desktop 1](screenshot-desktop.png)
![Tampilan Desktop 2](screenshot-desktop2.png)
![Tampilan Desktop 3](screenshot-desktop3.png)
![Tampilan Desktop 4](screenshot-desktop4.png)

### Mobile
<img src="screenshot-mobile.jpeg" alt="Tampilan Mobile 1" width="180" />
<img src="screenshot-mobile2.jpeg" alt="Tampilan Mobile 2" width="180" />
<img src="screenshot-mobile3.jpeg" alt="Tampilan Mobile 3" width="180" />
<img src="screenshot-mobile4.jpeg" alt="Tampilan Mobile 4" width="180" />
<img src="screenshot-mobile5.jpeg" alt="Tampilan Mobile 5" width="180" />

## Cara Menjalankan
1. Buka tautan Live Demo di https://usmanbqr.github.io/portofolio/, **atau**
2. Unduh/clone repositori ini (`https://github.com/usmanbqr/portofolio`), pastikan `index.html`, `style.css`, dan `fotoku.jpeg` berada dalam satu folder yang sama, lalu buka `index.html` langsung di browser.
