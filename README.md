# Kontrakan — Aplikasi Pengelolaan Rumah Kontrakan

Aplikasi web untuk pemilik kontrakan dan penyewanya. Admin mengelola unit, penyewa, dan tagihan sewa bulanan; penyewa melihat tagihannya, mengunggah bukti transfer, dan melaporkan kerusakan dari HP.

## Fitur

**Admin**
- Login dengan nomor HP WhatsApp dan pembagian peran: super admin, admin, dan penyewa.
- Kelola unit, penyewa (kode `KT-xxxx`), kontrak sewa, dan KTP penyewa.
- Tagihan sewa dibuat otomatis tiap bulan, dengan periode bayar yang boleh melewati pergantian bulan.
- Aturan tunggakan: batas satu bulan, dan pembayaran selalu melunasi tagihan paling lama lebih dulu.
- Cek bukti transfer lewat pop-up, lalu setujui atau tolak.
- Pengingat tagihan lewat WhatsApp dan kuitansi PDF.
- Pengumuman untuk penyewa dan riwayat aktivitas.

**Penyewa**
- Beranda berisi tagihan dan statusnya.
- Unggah bukti transfer dan unduh kuitansi.
- Laporan kerusakan dengan foto (listrik, air atau pipa, tembok, atap, pintu, lainnya).

Tampilan dibuat untuk HP lebih dulu: daftar berubah jadi kartu di layar kecil.

## Teknologi

Laravel 13, PHP 8.3, Livewire 4, Tailwind CSS, Vite, SQLite, DomPDF, Pest.

## Menjalankan di komputer lokal

Butuh PHP 8.3+, Composer, dan Node.js. Semua perintah dijalankan dari folder `web/`.

```bash
cd web
composer setup                          # pasang dependensi, buat .env, migrasi, dan build aset
# isi SUPER_ADMIN_PHONE dan SUPER_ADMIN_PASSWORD di .env
php artisan db:seed                     # buat akun super admin
php artisan db:seed --class=DemoSeeder  # opsional: data contoh dengan beragam status penyewa
composer dev
```

## Pengujian

```bash
cd web
composer test
```

Ada 20 berkas uji fitur, antara lain untuk hak akses per peran, tagihan otomatis, aturan tunggakan, cek bukti transfer, dan kuitansi.

## Struktur

```
web/app/Http/Controllers/Admin     halaman admin: tagihan, unit, penyewa, pengumuman, riwayat
web/app/Http/Controllers/Penyewa   halaman penyewa: beranda, pembayaran, KTP, laporan
web/app/Models                     kontrak, tagihan, pembayaran, laporan kerusakan, pengumuman
web/database                       migrasi dan data contoh
web/tests/Feature                  uji fitur
```
