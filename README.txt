PURPLE PIXEL - WEBSITE COMPANY PROFILE (VERSI DARK / ANIMASI)
=============================================================
Isi folder:
  index.html   -> halaman utama (semua section ada di sini)
  favicon.svg  -> ikon tab browser

CARA HOSTING
------------
1) Netlify / Cloudflare Pages / Vercel (paling mudah, gratis)
   Login, pilih "Add new site" > "Deploy manually" / "Upload", lalu seret folder ini.
2) GitHub Pages
   Buat repository, upload index.html dan favicon.svg, lalu buka
   Settings > Pages > Branch: main > Save.
3) Hosting biasa (cPanel / domain .com / .id)
   Upload index.html dan favicon.svg ke folder public_html.

CARA EDIT
---------
Buka index.html dengan editor teks (VS Code / Notepad++), lalu cari
bagian <script> di bagian bawah file:
  const W   -> daftar website live (judul, deskripsi, link, warna)
  const U   -> portfolio UI/UX (judul, deskripsi, gambar). Gambar saat ini
               tertanam di file; untuk mengganti, taruh gambar di folder ini
               (misal ui1.jpg) lalu isi src-nya.
  $('fd')   -> data founders
  $('ts')   -> testimoni klien
  $('pr')   -> paket dan harga
  $('fq')   -> FAQ
Nomor WhatsApp ada di bagian "contact" (link wa.me/62...).

CATATAN
-------
Website memakai Google Fonts lewat internet (CDN), jadi perlu koneksi
internet agar font tampil sempurna.
