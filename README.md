# KantinKita â€” Manajemen Repositori Proyek (UTS PPL)

Repositori publik ini dibuat untuk memenuhi Ujian Tengah Semester (UTS) Praktik GitHub Mata Kuliah Proyek Perangkat Lunak (INF 224102) â€” Peserta `24312082`.

## Tujuan Singkat KantinKita
KantinKita adalah aplikasi layanan kantin kampus untuk membantu kasir mencatat transaksi secara akurat, memudahkan mahasiswa memesan makanan (preorder) dan memantau status pesanan, membantu pemilik stan mengelola menu serta stok, dan menyediakan laporan penjualan bagi pengelola kantin.

## Masalah Pengguna yang Ingin Diselesaikan
- Pencatatan transaksi manual di kasir rawan salah hitung dan lambat saat jam istirahat.
- Antrean panjang karena mahasiswa belum dapat memesan makanan lebih awal (preorder) dan tidak mengetahui kapan pesanan siap diambil.
- Pemilik stan kesulitan memperbarui ketersediaan stok sehingga menu yang sudah habis sering tetap dipesan.
- Pengelola kantin belum memiliki rekap laporan penjualan harian yang cepat disaring berdasarkan tanggal.

## Ruang Lingkup Proyek (Rilis Pertama)
- Pencatatan transaksi, perhitungan total otomatis, metode pembayaran, dan bukti transaksi oleh kasir.
- Pemesanan makanan (preorder), pemilihan waktu pengambilan, dan pemantauan status pesanan oleh mahasiswa.
- Penambahan menu, pembaruan stok, serta pemblokiran otomatis menu habis oleh pemilik stan.
- Laporan penjualan harian dan filter berdasarkan tanggal oleh pengelola.

## Daftar Berkas di Repositori
- `README.md` â€” Ringkasan proyek dan panduan penggunaan repositori.
- `docs/visi-produk.md` â€” Visi produk dan pengguna sasaran KantinKita.
- `docs/ruang-lingkup.md` â€” Fitur dalam lingkup dan di luar lingkup beserta alasannya.
- `docs/pengguna.md` â€” Profil pengguna KantinKita.
- `docs/kebutuhan-fungsional.md` â€” Daftar kebutuhan fungsional sistem.
- `docs/kebutuhan-nonfungsional.md` â€” Daftar kebutuhan nonfungsional terukur.
- `docs/user-stories.md` â€” Daftar user story beserta prioritas dan rujukan Issue.
- `docs/acceptance-criteria.md` â€” Kriteria penerimaan untuk Issue utama.

## Cara Menjalankan atau Menggunakan Repositori
1. Clone repositori ke komputer lokal:
   ```bash
   git clone https://github.com/muhammadbika/uts-kantinkita-24312082.git
   cd uts-kantinkita-24312082
   ```
2. Telusuri seluruh dokumen analisis dan kebutuhan proyek pada folder `docs/`.
3. Pantau progres pengerjaan, label status (`kk-status-backlog` / `kk-status-dikerjakan`), dan daftar 20 kebutuhan pada tab **Issues** di GitHub.
4. Untuk menambahkan atau memperbarui dokumentasi, pastikan memeriksa perubahan dengan `git status`, membuat commit bermakna per aktivitas, lalu jalankan `git push origin main`.