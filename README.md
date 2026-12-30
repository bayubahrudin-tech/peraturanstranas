# Stranas Finder: Portal Pencarian Peraturan

Aplikasi web pencarian peraturan berbasis teks penuh (full-text search) hingga tingkat halaman dan pasal, dilengkapi penampil PDF asli dengan lapisan highlight tanpa mengubah berkas PDF sumber.

## Prinsip Integritas Berkas
- Seluruh berkas PDF dari Google Drive disimpan utuh di `data/pdfs/` (diverifikasi header `%PDF-` dan checksum SHA-256).
- Aplikasi tidak pernah menulis ulang atau memodifikasi isi PDF asli.
- Highlight kata kunci digambar sebagai lapisan persegi panjang (overlay) di atas kanvas PDF.js berdasarkan koordinat kata yang diekstrak saat pengindeksan.

## Persyaratan
- Node.js 24+ (memakai modul bawaan `node:sqlite` dengan FTS5, tanpa database eksternal).

## Perintah Utama
1. **Sinkronisasi PDF asli dari Google Drive** (dapat dilanjutkan kapan saja, melewati file yang sudah terverifikasi):
   ```powershell
   npm run sync:drive
   ```
2. **Pengindeksan teks, koordinat kata, dan segmentasi BAB/Pasal** (inkremental, melewati hash yang sudah terindeks):
   ```powershell
   npm run index
   ```
   Untuk mengindeks ulang semua dari awal:
   ```powershell
   npm run index:force
   ```
3. **Build antarmuka web**:
   ```powershell
   npm run build
   ```
4. **Jalankan server aplikasi** (`http://localhost:3000`):
   ```powershell
   npm start
   ```

*(Catatan Windows PowerShell: bila eksekusi skrip `.ps1` diblokir, gunakan `npm.cmd` sebagai pengganti `npm`.)*

## Akun Administrator Awal
Dibuat otomatis saat basis data pertama kali diinisialisasi:
- Email: `admin@stranas.local` (atau env `ADMIN_EMAIL`)
- Kata sandi: `StranasAdmin2026!` (atau env `ADMIN_PASSWORD`)

Pengguna umum dapat mendaftar melalui tombol **Masuk -> Daftar akun**.

## Struktur Direktori
- `data/pdfs/`: Salinan utuh file PDF peraturan dari Google Drive (tidak pernah diubah).
- `data/uploads/`: File PDF yang diunggah pengguna melalui antarmuka web.
- `data/stranas.sqlite`: Basis data SQLite + indeks FTS5, metadata, koordinat kata, akun, log audit, dan analitik.
- `scripts/sync-drive.mjs`: Pengunduh PDF Drive yang dapat dilanjutkan (resumable).
- `scripts/index-pdfs.mjs`: Pengindeks inkremental ke SQLite FTS5.
- `server/`: Backend Express, parser kueri bahasa Indonesia, ekstraktor koordinat kata PDF.js, antrean latar belakang, dan otorisasi peran.
- `src/`: Antarmuka React + Vite (mode terang dan gelap, responsif desktop hingga ponsel, viewer PDF.js dengan highlight kuning/oranye).

## Fitur Utama
- **Pencarian full-text bahasa Indonesia**: stemming awalan/akhiran ringan, operator `"frasa pasti"`, `AND`/`OR`, `-pengecualian`, `awalan*`, dan saran ejaan.
- **Hasil ganda**: tampilan per pasal/halaman dan tampilan terkelompok per dokumen dengan lencana halaman interaktif (`Hal. X`).
- **Faceted filter**: saring per tema (multi-pilih), jenis, tahun, status (berlaku/diubah/dicabut), dan instansi dengan jumlah hasil dinamis.
- **Viewer PDF asli dengan highlight**: lompat langsung ke halaman, semua kemunculan di-highlight kuning dan kemunculan aktif oranye berbingkai, navigasi `P`/`N`, lompat halaman `G`, fokus cari `/`, zoom, putar, layar penuh, salin kutipan, penanda, dan unduh PDF asli.
- **Unggah dan moderasi**: validasi `%PDF-`, deteksi duplikat SHA-256, status pemrosesan real-time, kontrol visibilitas (privat/organisasi/diajukan publik/publik), panel admin (tema, moderasi, antrean OCR/gagal, pengguna, log audit, analitik nyata).

## Catatan Desain
Lihat `DESIGN.md`. Desain antarmuka menggunakan label *draft without direction* (antislop R-37) dengan dial **ENERGY 1 / RHYTHM 1 / MOTION 1**.

## Catatan Hukum
Portal ini bukan sumber hukum resmi dan tidak memberikan nasihat hukum. Verifikasi selalu rujukan Anda terhadap salinan PDF asli.
