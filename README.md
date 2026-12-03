# Kedai Pedagang

Aplikasi kasir dan manajemen untuk pemilik cafe. Satu file HTML, tanpa instalasi dan tanpa server.

## Fitur
- **Kasir:** pilih menu per kategori, atur jumlah, nomor meja, metode bayar (Tunai/QRIS/Kartu).
- **Pesanan:** alur baru, proses, siap, selesai, dengan struk yang bisa dicetak.
- **Menu & stok:** tambah menu, isi ulang stok, sembunyikan menu, peringatan stok menipis.
- **Laporan:** penjualan hari ini, rata-rata per pesanan, grafik 7 hari, menu terlaris.

## Fitur tambahan
- **HPP per menu:** isi saat menambah menu, ubah lewat tombol HPP. Laba kotor dihitung dari harga jual dikurangi HPP.
- **Laporan penjualan:** pilih rentang tanggal (hari ini, 7 hari, 30 hari, bulan ini, atau manual), lengkap dengan per menu, metode bayar, per kasir, dan unduh CSV.
- **Keuangan:** laba rugi dan neraca per rentang tanggal, pencatatan biaya operasional, serta pengaturan modal, utang, dan peralatan.
- **Manajemen pengguna:** login PIN dengan peran Pemilik, Manajer, dan Kasir.

## Pembelian stok
Tab Menu punya form "Catat pembelian stok" (jumlah dan total harga beli). Stok dihitung otomatis dari stok awal ditambah pembelian dikurangi penjualan, dan kas di neraca ikut berkurang sesuai pembelian.

## Berbagi data antara owner dan kasir (Firebase)
GitHub Pages hanya hosting statis, jadi data bersama butuh database. Gunakan Firebase Realtime Database (gratis):
1. Buka console.firebase.google.com, buat project, lalu **Build, Realtime Database, Create Database**. Pilih **test mode**.
2. Salin URL database, misalnya `https://nama-project-default-rtdb.firebaseio.com`.
3. Buka aplikasi, di layar login buka **Hubungkan database**, tempel URL, tekan **Hubungkan**. Ulangi sekali di setiap perangkat kasir. Atau isi `SYNC_URL` di bagian atas skrip `index.html` sebelum diunggah.
4. Pemilik: sebelum kasir terhubung, buka tab Pengguna lalu tekan **Hapus data contoh**.

Data disinkronkan tiap beberapa detik. Pesanan, pembelian, dan biaya digabung dari semua perangkat. Untuk menu, pengguna, dan pengaturan neraca, perubahan terbaru yang menang.

**Keamanan:** mode test Firebase terbuka untuk siapa pun yang tahu URL-nya dan kedaluwarsa setelah 30 hari. Login PIN hanya pengaman di sisi aplikasi. Jangan simpan data sensitif, dan rahasiakan URL database.

## Akun awal
- Admin (Pemilik), PIN `1234`
- Kasir 1 (Kasir), PIN `0000`

Segera ganti PIN lewat tab Pengguna. PIN tersimpan di browser dan belum aman untuk data sensitif.

## Cara memakai
Buka `index.html` di browser, atau aktifkan GitHub Pages (Settings, Pages, Branch `main`, folder root).

## Catatan
- Data disimpan di browser (localStorage), jadi hanya ada di perangkat yang dipakai dan hilang jika data browser dihapus.
- Data awal (menu dan grafik 7 hari) hanyalah contoh. Ubah di bagian atas skrip di `index.html`.
- Untuk pemesanan pelanggan antar perangkat, dibutuhkan backend (misalnya Firebase atau Supabase).

## Lisensi
Bebas dipakai dan dimodifikasi.
