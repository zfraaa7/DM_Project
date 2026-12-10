# 🍳 Dapur Mama – POS & Manajemen Restoran

Prototipe aplikasi Point of Sale (POS) dan manajemen restoran. Satu file `index.html`, tanpa build step.

## Fitur
- **3 peran:** Pelanggan (tanpa sandi), Pelayan/Kasir, Pemilik Restoran
- **Order:** katalog menu, keranjang, bayar QRIS (timer 20 menit) atau tunai (timer 30 menit)
- **Daftar Pesanan:** tab Diproses / Belum Dibayar / Selesai, klik card untuk detail dan Print Pembelian
- **Stok & BOM:** potong stok otomatis sesuai resep (hanya saat toko buka), stock opname dan edit BOM oleh pemilik
- **Laporan Keuangan:** pemasukan, pengeluaran, laba bersih, grafik, input pengeluaran terintegrasi stok
- **Responsif:** pratinjau Desktop/Tablet dan HP (390px)
- Data tersimpan di `localStorage` browser

## Akun demo
| Peran | Sandi |
|---|---|
| Pelanggan | tanpa sandi |
| Pelayan / Kasir | `kasir123` |
| Pemilik | `owner123` |

> Sandi hanya untuk demo dan tertanam di kode. Jangan dipakai untuk produksi.

## Menjalankan
Buka `index.html` di browser (butuh internet untuk memuat React, Tailwind, dan Babel dari CDN).

## Deploy ke GitHub Pages
1. Upload `index.html` dan `README.md` ke repositori baru.
2. **Settings → Pages → Source:** pilih branch `main`, folder `/ (root)`.
3. Situs aktif di `https://<username>.github.io/<nama-repo>/`.

## Teknologi
React 18 (UMD), Tailwind CSS (CDN), Babel Standalone.
