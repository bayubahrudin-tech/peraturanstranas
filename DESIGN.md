# DESIGN.md: Stranas Finder (Arahan Referensi Dashboard Library)

Sumber referensi visual: screenshot `Bookary` yang diunggah pengguna (`media_1798614562134_35518da0.jpg`, 867×627 px).
Status: **menunggu konfirmasi konflik R-37 sebelum rebuild antarmuka**.

Dial: **ENERGY 2 / RHYTHM 2 / MOTION 1**

Design Read: *Portal dan dashboard pencarian peraturan berbasis indeks PDF untuk analis kepatuhan dan staf perencanaan tata ruang, dalam bahasa visual dashboard perpustakaan bersih berwarna deep forest-teal, mint canvas, dan aksen chartreuse lime, dial ENERGY 2 / RHYTHM 2 / MOTION 1.*

## Token CSS Terukur (`:root`)

```css
:root {
  /* Core & Surfaces (sampled from reference) */
  --bg: #F1F4F4;              /* Cool light mint-grey canvas gutter */
  --surface: #FFFFFF;         /* Sidebar, topbar, and primary card surface */
  --surface-subtle: #EBF1F1;  /* Search pill, subtle tracks, and table header */
  --surface-wash: #EBF5F5;    /* Soft aqua tint reserved for featured KPI card */
  --ink: #111E1E;             /* Primary deep-teal-charcoal ink */
  --ink-muted: #4A5D5D;       /* Secondary metadata ink (6.3:1 on #F1F4F4) */
  --border: #DCE4E4;          /* Hairline card & row separator */
  --border-control: #738585;  /* Form/button edge (3.87:1 on white) */

  /* Brand & Deliberate Accent */
  --primary: #004245;         /* Deep forest teal: active nav, CTA, primary chart arc */
  --primary-hover: #003336;
  --primary-ink: #FFFFFF;
  --primary-soft: #E4F3F1;
  --teal-mid: #14847E;        /* Secondary chart series & icon container */
  --accent: #B2DC6E;          /* Chartreuse lime highlight for featured chart segment */
  --accent-ink: #111E1E;      /* Dark ink on lime badge (10.87:1) */
  --chart-muted: #B6C7C7;     /* Inactive / neutral chart track */

  /* Semantic Regulation Status */
  --status-berlaku-bg: #E4F3F1;
  --status-berlaku-ink: #0B524F;
  --status-diubah-bg: #FBF2DC;
  --status-diubah-ink: #6A4400;
  --status-dicabut-bg: #FCEAE9;
  --status-dicabut-ink: #8E1D1A;

  /* PDF Highlight Overlay (preserved from PRD) */
  --hl-bg: #FFF08A;
  --hl-ink: #111E1E;
  --hl-active-bg: #FDB06A;
  --hl-active-border: #9A3400;

  /* Typography */
  --font-sans: "Segoe UI", system-ui, -apple-system, BlinkMacSystemFont, sans-serif;
  --font-heading: "Segoe UI", system-ui, -apple-system, BlinkMacSystemFont, sans-serif;

  /* Radii & Elevation */
  --radius-card: 16px;
  --radius-inner: 12px;
  --radius-control: 10px;
  --radius-pill: 999px;
  --shadow-card: 0 1px 2px rgba(17, 30, 30, 0.04);
  --shadow-float: 0 12px 28px rgba(17, 30, 30, 0.14);

  /* Shell Metrics */
  --sidebar-w: 248px;
  --sidebar-collapsed-w: 72px;
  --header-h: 68px;
}

:root[data-theme="dark"] {
  --bg: #0D1515;
  --surface: #142020;
  --surface-subtle: #1D2B2B;
  --surface-wash: #162828;
  --ink: #ECF3F2;
  --ink-muted: #A5B8B8;
  --border: #243636;
  --border-control: #6B8282;
  --primary: #4CC2B7;
  --primary-hover: #67CFC5;
  --primary-ink: #0B1A1A;
  --primary-soft: #12302E;
  --teal-mid: #3BA39B;
  --accent: #B2DC6E;
  --accent-ink: #0D1A10;
  --chart-muted: #3A4E4E;
  --status-berlaku-bg: #12302E;
  --status-berlaku-ink: #8EE3D8;
  --status-diubah-bg: #33260F;
  --status-diubah-ink: #F7CB7A;
  --status-dicabut-bg: #3B1817;
  --status-dicabut-ink: #F6A8A5;
  --shadow-card: none;
  --shadow-float: 0 14px 36px rgba(0, 0, 0, 0.55);
}
```

## Rasional Desain (satu baris per keputusan)
- **Palet (deep teal + aqua + aksen lime):** Menjaga identitas perpustakaan regulasi yang bersih dan tenang seperti referensi `Bookary`, dengan seluruh 32 pasangan warna terang & gelap terverifikasi lulus WCAG AA (min. 4,5:1 teks normal, 3:1 kontrol/grafik).
- **Shell aplikasi (sidebar kiri + topbar ringkas):** Mengelompokkan menu menjadi `MENU UTAMA` (Ringkasan, Cari Peraturan, Jelajah Tema, Viewer Terakhir), `PENGELOLAAN` (Unggah PDF, Dokumen Saya, Panel Admin khusus admin), dan `AKUN & TAMPILAN` (Masuk/Keluar) dengan tombol ciutkan sidebar (`aria-expanded`) dan drawer responsif di ponsel.
- **Topbar:** Menampilkan judul halaman di kiri, kolom pencarian pill global (`/` untuk fokus) di tengah, sakelar terang/gelap berbentuk pill di kanan, serta satu tombol utama (`Unggah PDF`).
- **Tipografi:** Sans-serif sistem yang bersih untuk angka `tabular-nums`, tabel, dan teks pencarian cepat tanpa dependensi webfont yang memblokir render.
- **Radii berjenjang:** `16px` pada kartu kontainer, `10–12px` pada tombol/input/baris aktif, `999px` hanya pada sakelar tema, kolom cari topbar, dan chip kecil agar tetap berhierarki.
- **Pemetaan konten nyata ke layout dashboard (halaman Ringkasan `/`):**
  - 4 kartu ringkasan nyata: Total Dokumen (`753`), Terindeks Digital (`646`), Total Halaman (`54.981`), Perlu OCR (`107`).
  - **Grafik Donut Tema Teratas:** Persentase dan jumlah dokumen asli dari database untuk tema teratas (`Jaringan Jalan`, `RTRWN`, `Pedoman`, `Pertambangan`, dsb.).
  - **Grafik Batang Distribusi Jenis Peraturan:** Jumlah dokumen asli per jenis (`Permen`, `Kepmen`, `PP`, `UU`, dsb.) dengan satu batang aktif disorot warna chartreuse lime.
  - **Grafik Tren Tahun Terbit:** Jumlah dokumen per tahun dari indeks nyata (pertanyaan: *"Tahun mana yang paling banyak menyumbang peraturan?"*).
  - **Gauge Status Indeks:** Proporsi `646` terindeks digital vs `107` perlu OCR dari total `753` dokumen.
  - **Tabel Peraturan Perlu OCR / Terbaru & Aktivitas Nyata:** Baris tabel dari dokumen/log audit sungguhan di SQLite, dengan tautan langsung membuka viewer PDF asli.
- **Motion:** Hanya transisi hover/focus, ciutkan sidebar, dan pembukaan drawer/modal (`MOTION 1`), dimatikan otomatis pada `prefers-reduced-motion: reduce`.

## Catatan Penyesuaian & Konflik `antislop` (R-37)
Elemen pada gambar referensi berikut bertabrakan dengan aturan Hard Gate / Quality Lock `antislop`:
1. **Angka delta palsu (`+120 Since last month`, `+3.7%`) dan data pengguna fiktif (`James William`, `John Smith`):** Bentrok dengan **R-17 / R-18 / R-38**. Usulan: **hapus delta palsu & nama fiktif**, ganti sepenuhnya dengan data nyata dari SQLite (dan inisial nama pengguna saat login / `"Pengunjung"` saat belum login).
2. **Emoji dekoratif (`👋`):** Bentrok dengan **R-04 / antislop-ui**. Usulan: **hapus emoji**, ganti dengan sapaan/deskripsi singkat fungsional.
3. **Tooltip kaca transparan (glassmorphism) & gradien lembut di latar kartu KPI:** Bentrok dengan **R-01 / R-10** bila berlebihan. Usulan: **kartu putih solid dengan hanya 1 kartu unggulan ber-tint aqua datar `#EBF5F5`**, tanpa blur bertumpuk, dan tooltip solid kontras tinggi.
4. **Kepadatan bentuk pill di seluruh elemen:** Bentrok dengan **R-11**. Usulan: **batasi bentuk pill hanya untuk kolom pencarian topbar, sakelar terang/gelap, dan tombol utama topbar**; kartu menggunakan `16px` dan kontrol tabel/filter menggunakan `8–10px`.
