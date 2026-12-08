# Pengembangan Website E-Commerce Pakaian Berbasis Odoo 19 ERP

Implementasi sistem *e-commerce* terintegrasi (*Website/eCommerce, Sales, Inventory, Invoicing,* dan *Project*) menggunakan **Odoo 19 Community Edition** dan **PostgreSQL** pada studi kasus **Toko Busana Nusantara**.

## Modul Terintegrasi
- **Website & eCommerce:** Katalog produk multi-varian (Ukuran `S–XXL`, Warna `Hitam, Putih, Biru Navy`), keranjang belanja, dan *checkout* otomatis.
- **Sales:** Otomatisasi pembuatan *Sales Order* dari pesanan web dan perhitungan pajak 12%.
- **Inventory:** Reservasi stok otomatis saat konfirmasi pesanan, pemotongan stok fisik (*on-hand*) *real-time* saat validasi *Delivery Order*, serta aturan *reordering* minimum 5 unit.
- **Invoicing:** Penerbitan faktur tagihan pelanggan (*Customer Invoice*) dalam format PDF.
- **Project:** Pengelolaan papan Kanban 4 fase dan 12 paket kerja (WBS) dengan evaluasi jadwal & biaya (SPI = 1,00; CPI = 1,02).

## Cara Restore & Menjalankan Sistem
1. Jalankan layanan **Odoo 19** (port `10019`) dan **PostgreSQL**.
2. Buka `http://localhost:10019/web/database/manager` → klik **Restore Database** dan unggah file `database/backup_toko_busana_nusantara.zip`.
3. Login menggunakan akun Admin untuk mengakses modul *back-office* dan halaman depan website.

## Tim Pengembang (Kelompok 12 — UIN Maulana Malik Ibrahim Malang)
- Muhammad Dzulkarnain Aji Pamungkas
- Muhamad Irfan Suryanto