# Acceptance Criteria Utama KantinKita

## 1. Issue #1 â€” Kasir dapat masuk ke sistem
- **Given** kasir berada pada halaman login KantinKita,
- **When** kasir memasukkan username dan password yang valid lalu menekan tombol Masuk,
- **Then** sistem mengarahkan kasir ke dashboard transaksi; jika kredensial salah, sistem menolak akses dan menampilkan pesan kesalahan.

## 2. Issue #5 & #6 â€” Kasir mencatat transaksi & sistem menghitung total transaksi
- **Given** kasir membuka form transaksi baru,
- **When** kasir menambahkan beberapa item menu beserta jumlahnya lalu memilih metode pembayaran dan menyimpan transaksi,
- **Then** total harga terhitung 100% akurat secara otomatis, transaksi tersimpan dengan nomor unik, dan bukti transaksi terbentuk.

## 3. Issue #9 & #11 â€” Mahasiswa membuat preorder & melihat status pesanan
- **Given** mahasiswa telah memilih menu tersedia dan slot waktu pengambilan yang valid,
- **When** mahasiswa mengirimkan pesanan preorder,
- **Then** pesanan masuk ke daftar kasir berstatus "Menunggu" dan perubahan status oleh kasir langsung terlihat pada halaman status pesanan mahasiswa.

## 4. Issue #14 & #15 â€” Pemilik stan memperbarui stok & menu habis tidak dapat dipesan
- **Given** pemilik stan mengubah stok suatu menu menjadi 0,
- **When** mahasiswa atau kasir membuka daftar menu,
- **Then** menu tersebut tampil berlabel "Habis" dan tidak dapat dimasukkan ke keranjang atau dipesan.

## 5. Issue #16 & #17 â€” Pengelola melihat laporan penjualan harian & menyaring berdasarkan tanggal
- **Given** pengelola membuka halaman laporan penjualan,
- **When** pengelola memilih rentang tanggal tertentu,
- **Then** sistem menampilkan total transaksi dan total pendapatan yang cocok 100% dengan transaksi selesai pada rentang tanggal tersebut.