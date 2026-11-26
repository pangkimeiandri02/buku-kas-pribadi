# Buku Kas Pribadi — proyek Android Capacitor

Aplikasi kas pribadi offline. Antarmuka dibundel di dalam APK; tidak memakai server atau layanan online saat digunakan.

## Fitur MVP
- PIN lokal (default awal: 1234; segera ubah di menu Pengaturan)
- Pemasukan dan pengeluaran
- Kategori, tanggal, metode, dan catatan
- Saldo berjalan dan ringkasan bulan berjalan
- Daftar transaksi dan filter bulan
- Catatan utang/piutang sederhana
- Ekspor CSV yang bisa dibuka Excel
- Backup dan pemulihan JSON
- Cetak/simpan laporan melalui fitur cetak Android (pilih Save as PDF)

## Build APK otomatis
1. Buat repositori GitHub baru dan unggah seluruh isi ZIP ini.
2. Buka tab **Actions** pada repositori dan aktifkan Actions jika diminta.
3. Jalankan workflow **Build APK Android** dengan tombol **Run workflow**.
4. Setelah selesai, buka hasil run dan unduh artifact `BukuKasPribadi-debug-apk`.
5. Ekstrak ZIP artifact, lalu pasang `app-debug.apk` di Android. Izinkan pemasangan dari sumber tersebut jika Android meminta.

Build memerlukan internet hanya saat mengunduh dependensi dan menyusun APK. Aplikasi yang sudah terpasang dapat digunakan offline.

## Catatan keamanan dan data
- PIN awal 1234 hanya untuk penggunaan awal; ubah setelah membuka aplikasi.
- Data tersimpan lokal di penyimpanan aplikasi Android. Menghapus aplikasi/data aplikasi dapat menghapus data; lakukan backup secara berkala.
- MVP ini menggunakan Capacitor Preferences untuk menyimpan satu paket data JSON. Untuk penggunaan dengan ribuan transaksi, sebaiknya ditingkatkan ke SQLite terenkripsi.
- Ini APK debug untuk uji/pemasangan pribadi, bukan rilis Play Store.
