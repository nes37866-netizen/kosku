KOSKU — APLIKASI KEUANGAN ANAK KOS

Isi:
- index.html: aplikasi utama
- manifest.webmanifest dan sw.js: dukungan PWA/installasi dan cache offline

Cara menjalankan:
1. Buka index.html di browser untuk mencoba versi lokal.
2. Agar bisa diakses melalui HP dan laptop lewat alamat website serta bisa dipasang seperti aplikasi, unggah seluruh isi folder ini ke hosting yang mendukung HTTPS (misalnya GitHub Pages, Netlify, atau hosting sendiri).
3. Buka alamat HTTPS di Chrome/Edge. Pilih "Install app" atau "Tambahkan ke layar utama".

Fitur:
- Catat pemasukan dengan tanggal dan sumber.
- Catat pengeluaran per kategori (belanja, kos, bensin, dll).
- Saldo tersedia otomatis berkurang saat ada pengeluaran.
- Sisihkan uang ke tabungan; saldo tersedia otomatis berkurang.
- Ambil kembali uang tabungan jika diperlukan.
- Riwayat transaksi dan tanggal.
- Ringkasan saldo serta ekspor riwayat CSV.

PENTING:
Data saat ini disimpan di penyimpanan browser pada perangkat yang digunakan. Data tidak otomatis tersinkron antara HP dan laptop. Untuk sinkronisasi lintas perangkat diperlukan backend/database dan akun pengguna. Simpan cadangan melalui tombol Unduh CSV secara berkala.


Lihat PANDUAN_SUPABASE.txt untuk mengaktifkan login dan sinkronisasi online.