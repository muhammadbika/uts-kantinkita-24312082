# Ruang Lingkup Proyek KantinKita

## Fitur Dalam Lingkup (Rilis Pertama)
1. **Manajemen Transaksi Kasir**: Login kasir, melihat daftar menu, pencatatan transaksi, perhitungan total otomatis, pencatatan metode pembayaran, pembatalan sesuai aturan, dan pembuatan bukti transaksi.
2. **Preorder & Status Pesanan Mahasiswa**: Pencarian menu, tampilan harga, pembuatan preorder, pemilihan waktu pengambilan, pemantauan status pesanan, dan riwayat pesanan.
3. **Pengelolaan Menu & Stok Pemilik Stan**: Penambahan menu baru, pembaruan stok berkala, serta pemblokiran otomatis pemesanan untuk menu yang stoknya habis.
4. **Pelaporan Penjualan Pengelola**: Tampilan laporan penjualan harian dan penyaringan laporan berdasarkan rentang tanggal.
5. **Penanganan Kendala Jaringan**: Menampilkan pesan kesalahan yang jelas ketika koneksi internet terputus.

## Fitur Di Luar Lingkup (Rilis Pertama) beserta Alasan Pengecualian
1. **Integrasi Pembayaran Otomatis (Payment Gateway / E-Wallet API)**
   - *Alasan dikecualikan*: Membutuhkan proses pendaftaran merchant resmi, biaya transaksi, serta pengujian keamanan pembayaran pihak ketiga yang melampaui durasi dan prioritas rilis pertama. Pada rilis awal, kasir cukup mencatat metode pembayaran secara manual (tunai/QRIS statis).
2. **Layanan Pengantaran Makanan ke Ruang Kelas (Delivery)**
   - *Alasan dikecualikan*: Kantin kampus belum memiliki kurir internal dan alur utama rilis pertama berfokus pada pengambilan mandiri (self-pickup) melalui preorder.
3. **Program Poin Loyalitas dan Kupon Diskon Dinamis**
   - *Alasan dikecualikan*: Bukan kebutuhan inti operasional transaksi harian dan dapat ditambahkan pada rilis lanjutan setelah sistem kasir serta preorder stabil.