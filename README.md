# ArtaKu — Keuangan Pribadi, Portofolio Investasi & Laporan Akuntansi

Aplikasi web satu file (*standalone*) untuk mengatur keuangan pribadi, memantau persentase alokasi aset investasi (saham, crypto, reksadana/obligasi, emas, dan kas), melacak pos pengeluaran terbesar beserta anggaran bulanan, serta mencetak/mengekspor laporan bergaya akuntansi (*double-entry*).

100% berjalan di sisi klien (*client-side*) tanpa backend — semua data disimpan di `localStorage` browser pengguna sendiri.

## Fitur Utama

- **Ringkasan Keuangan**: KPI Kekayaan Bersih (*Net Worth*), Total Pemasukan, Total Pengeluaran, Arus Kas Bersih & Rasio Tabungan, grafik perbandingan arus kas bulanan, grafik donat persentase aset, daftar 5 pengeluaran terbesar, dan mode privasi (sembunyikan nominal).
- **Aset & Portofolio Investasi**:
  - Alokasi persentase otomatis untuk **Kas & Bank**, **Saham**, **Crypto**, **Reksadana & Obligasi**, dan **Emas & Lainnya**.
  - Perhitungan **Floating P/L** otomatis (Rp & %) dari harga beli rata-rata vs harga pasar (mendukung input *unit × harga* seperti BTC/saham atau nominal langsung untuk rekening kas).
  - **Target Alokasi & Rebalancing**: atur target persentase ideal (total 100%) dan lihat kelas aset mana yang *Overweight* / *Underweight* lengkap dengan estimasi nominal Rupiah yang perlu ditambah atau dikurangi.
  - Pencatatan **Liabilitas / Utang & Cicilan** agar nilai Kekayaan Bersih akurat.
- **Transaksi & Arus Kas**:
  - Mendukung 3 jenis pencatatan: **Pemasukan**, **Pengeluaran**, dan **Investasi** (pembelian aset dipisahkan dari beban konsumsi agar analisis pengeluaran tetap akurat).
  - Pencarian, filter periode/jenis/kategori, pengurutan, edit/hapus, opsi penyesuaian saldo kas otomatis, serta ekspor CSV.
- **Analisis Pengeluaran & Budget Bulanan**:
  - Sorotan **Pengeluaran Terbesar** lengkap dengan porsi %, jumlah transaksi, perbandingan bulan sebelumnya, dan rata-rata pengeluaran harian.
  - Rincian sumber pemasukan (gaji, freelance, dividen saham, profit crypto) dan kontrol batas anggaran bulanan (*Aman / Hampir Penuh / Over Budget*).
- **Cetak Laporan Akuntansi**:
  - **Laporan Lengkap**, **Laba Rugi / Arus Kas**, **Neraca Keuangan** (*Aktiva = Pasiva*, `SEIMBANG ✓`), dan **Jurnal Umum** (*double-entry*, `DEBIT = KREDIT ✓`).
  - Dilengkapi kolom nama pemilik, kota, dan tanda tangan; mendukung **Cetak / Simpan PDF** (`A4`), **Unduh HTML Siap Cetak**, serta **Ekspor CSV (Excel UTF-8 BOM)**.
- **Tema Terang & Gelap**: Otomatis mengikuti preferensi sistem dan dilengkapi tombol ganti tema di header.

## Cara Menggunakan

### 1. Jalankan Secara Lokal
Cukup *clone* repository ini lalu buka file `index.html` langsung di browser modern (Chrome, Edge, Safari, Firefox).

```bash
git clone https://github.com/ritajuarrifkiyanii/artaku-keuangan.git
```

### 2. Publikasikan via GitHub Pages (Gratis)
1. Buka repository di GitHub → tab **Settings** → **Pages**.
2. Pada **Build and deployment**, pilih **Deploy from a branch**.
3. Pilih branch **`main`** dan folder **`/ (root)`**, lalu klik **Save**.
4. Tunggu beberapa saat sampai link live `https://ritajuarrifkiyanii.github.io/artaku-keuangan/` aktif.

### 3. Pasang di iPhone (iOS) atau Android (Seperti Aplikasi Native / PWA)
Aplikasi ini sudah dilengkapi `manifest.webmanifest`, ikon PNG (`apple-touch-icon`), area aman layar (*safe-area* untuk notch/home bar), dan *Service Worker* (`sw.js`) agar bisa dipakai **full-screen & offline**.

- **iPhone (iOS tidak mendukung file `.apk`)**:
  1. Aktifkan GitHub Pages di atas, lalu buka `https://ritajuarrifkiyanii.github.io/artaku-keuangan/` di **Safari**.
  2. Tap ikon **Share** (kotak dengan panah ke atas).
  3. Pilih **Add to Home Screen / Tambah ke Layar Utama** → **Add / Tambah**.
- **Android**:
  - Buka link GitHub Pages di **Chrome** → menu **⋮** → **Install app / Tambahkan ke layar utama** (atau bungkus menjadi file `.apk` menggunakan [PWABuilder](https://www.pwabuilder.com/)).

## Mulai dari Data Kosong & Backup Data

Secara bawaan aplikasi memuat **Data Contoh** agar seluruh grafik dan laporan langsung terlihat. Untuk menggunakan data pribadimu:

1. Buka menu **Data & Pengaturan**.
2. Klik **Hapus Semua & Mulai Kosong**.
3. Gunakan **Ekspor Backup JSON** / **Impor Backup JSON** secara berkala agar datamu aman saat berganti perangkat atau membersihkan cache browser.

## Kode Akun Akuntansi (*Chart of Accounts*)

| Kelompok | Kode Akun | Contoh Pos |
| --- | --- | --- |
| Aktiva Lancar | `1-100` | Kas & Bank |
| Aktiva Investasi | `1-201` – `1-204` | Saham, Crypto, Reksadana & Obligasi, Emas |
| Liabilitas | `2-100`+ | Kartu Kredit, Cicilan |
| Ekuitas | `3-100` | Kekayaan Bersih |
| Pendapatan | `4-100` – `4-500` | Gaji, Freelance/Bonus, Dividen, Profit Crypto |
| Beban | `5-100` – `5-900` | Makanan & Minuman, Sewa, Transportasi, Tagihan, Hiburan, dll. |

## Catatan

- Nilai harga saham/crypto saat ini diperbarui secara manual (belum terhubung ke API harga *live*).
- Seluruh data disimpan lokal di browser masing-masing (`localStorage`) dan tidak dikirim ke server mana pun.
