# BEFORE & AFTER CODE REVIEW

## 1. Validasi Data Barang

**File:** models/Barang.php

Sebelum:
- Belum terdapat pemeriksaan khusus untuk memastikan harga dan stok tidak bernilai negatif pada fungsi tambah barang.

Sesudah:
- Menambahkan validasi harga dan stok sebelum data disimpan.
- Data dengan nilai negatif akan ditolak.

## 2. Validasi Edit Barang

**File:** models/Barang.php

Sebelum:
- Fungsi edit barang belum memiliki pemeriksaan nilai harga dan stok.

Sesudah:
- Menambahkan validasi sebelum proses perubahan data.
- Data yang tidak sesuai akan ditolak.

## 3. Validasi Transaksi Penjualan

**File:** penjualan.php

Sebelum:
- Pemeriksaan stok di sisi server perlu diperkuat.

Sesudah:
- Menambahkan pemeriksaan stok sebelum transaksi diproses.
- Transaksi ditolak jika stok tidak mencukupi.

## 4. Nomor Transaksi

**File:** models/Penjualan.php

Sebelum:
- Nomor transaksi dibuat berdasarkan jumlah transaksi harian.

Sesudah:
- Menggunakan kombinasi tanggal dan kode acak untuk mengurangi risiko nomor transaksi duplikat.

## 5. Keamanan Login

**File:** login.php

Sebelum:
- Belum terdapat pembatasan percobaan login pada implementasi yang diperiksa.

Sesudah:
- Menambahkan pembatasan percobaan login.
- Menambahkan regenerasi Session ID setelah login berhasil.

## 6. Penyimpanan Detail Transaksi

**File:** penjualan.php

Sebelum:
- Query penyimpanan detail transaksi perlu disesuaikan dengan struktur tabel database.

Sesudah:
- Menyesuaikan query dengan kolom yang tersedia pada database.

## Kesimpulan

Perbaikan dilakukan untuk meningkatkan validasi data, keamanan login, dan proses transaksi pada aplikasi POS Minimart.

Setiap perubahan perlu diuji kembali untuk memastikan aplikasi berjalan dengan baik.
