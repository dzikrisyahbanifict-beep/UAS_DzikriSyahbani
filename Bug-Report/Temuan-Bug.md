# Temuan Bug POS Minimart

Setelah melakukan pemeriksaan source code, ditemukan beberapa bagian yang perlu diperhatikan.

| No. | File | Temuan | Keterangan |
|---|---|---|---|
| 1 | install.php | Password akun default masih menggunakan password sederhana | Perlu peningkatan keamanan |
| 2 | config/config.php | URL aplikasi masih menggunakan localhost | Perlu disesuaikan dengan alamat aplikasi |
| 3 | penjualan.php | Validasi stok di server perlu diperiksa | Untuk mencegah penjualan melebihi stok |
| 4 | penjualan.php | Belum ditemukan validasi CSRF | Perlu penambahan perlindungan |
| 5 | models/Penjualan.php | Nomor transaksi menggunakan perhitungan jumlah transaksi harian | Berpotensi terjadi nomor duplikat |

Catatan: Temuan akan diuji kembali secara langsung sebelum dilakukan perbaikan.
