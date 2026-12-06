# Museum Zoologi Frater Vianney 🐍

Halaman pembungkus (GitHub Pages) untuk aplikasi web Google Apps Script
**Sistem Informasi Pengelolaan Koleksi Museum Zoologi Frater Vianney**.

📍 Jl. Mahameru VE 7 Tidar No.10, Doro, Karangwidoro, Kec. Dau, Kota Malang, Jawa Timur 65146

- `index.html` → aplikasi utama (login petugas)
- `tamu.html` → buku tamu pengunjung (tanpa login)

## Cara upload ke GitHub Pages

1. Login ke github.com → klik **＋ → New repository**.
2. Nama repo misalnya `museum-zoologi` → pilih **Public** → **Create repository**.
3. Klik **uploading an existing file** → seret semua file di folder ini
   (`index.html`, `tamu.html`, `manifest.webmanifest`, `icon.svg`, dan semua file `.png`) → **Commit changes**.
4. Buka **Settings → Pages** → *Source*: **Deploy from a branch** → Branch: **main**, folder **/ (root)** → **Save**.
5. Tunggu 1–2 menit. Alamatnya: `https://USERNAME-GITHUB.github.io/museum-zoologi/`
   Buku tamu: `https://USERNAME-GITHUB.github.io/museum-zoologi/tamu.html`

## Pasang di HP (ikon ular)

- **Android/Chrome**: buka alamat di atas → menu ⋮ → **Tambahkan ke layar utama** / **Instal aplikasi**.
- **iPhone/Safari**: tombol Bagikan → **Tambah ke Layar Utama**.

## Kalau deploy ulang Apps Script dengan URL baru

Ganti URL `https://script.google.com/macros/s/.../exec` di `index.html` dan `tamu.html`
(klik file di GitHub → ikon pensil → ganti → Commit). Kalau memakai
**Kelola deployment → Edit → Versi baru**, URL-nya tetap sama dan tidak perlu diganti.

## Catatan

- `Code.gs` harus memakai `.setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL)` (sudah ada),
  dan deployment Apps Script harus **Yang memiliki akses: Siapa saja**, supaya bisa tampil di dalam halaman ini.
- GitHub Pages gratis untuk repo **Public**. File di sini tidak berisi password atau data apa pun.
