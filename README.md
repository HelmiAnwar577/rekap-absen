# Rekap Absensi Siswa

Aplikasi web untuk merekap absensi siswa per semester (ganjil/genap) atau setahun, untuk banyak kelas dan tahun ajaran, dari foto lembar daftar hadir bulanan.
Foto dibaca dengan Gemini API (kolom NIS, Nama, Sakit, Ijin, Lain-lain, Jumlah), hasilnya bisa diperiksa dan diedit, lalu digabung menjadi rekap semester dan diunduh ke Excel.

## Cara pakai
1. Buka halaman GitHub Pages repo ini di Safari (iPhone) atau browser lain.
2. Buka **Pengaturan**, tempel API key Gemini dari https://aistudio.google.com/apikey, tekan **Cek key & muat daftar model**.
3. **Scan foto**: tekan **Buka kamera**, potret lembar demi lembar (tidak perlu menunggu — tiap foto langsung dibaca di latar, 3 sekaligus), lalu **Selesai**. Bisa juga **Pilih dari galeri** untuk banyak foto sekaligus.
4. **Periksa**: cocokkan baris yang ditandai kuning dengan foto.
5. **Rekap semester**: unduh Excel.

API key dan hasil baca hanya disimpan di browser perangkat Anda (localStorage).

## Fitur cepat
- Kamera langsung di aplikasi, foto bisa ditumpuk; status baca tiap foto tampil di bawah jendela kamera.
- Pembacaan paralel dengan coba-ulang otomatis bila server Gemini sibuk (HTTP 429/5xx).
- Layar dijaga tetap menyala selama membaca.
- Bulan terdeteksi otomatis; foto ganda untuk bulan yang sama → foto terbaru yang dipakai.
- Bar "langkah berikutnya": Periksa / Lihat rekap / Unduh Excel sekali tekan.
- Bisa dipasang di layar utama iPhone: Safari → Bagikan → **Tambahkan ke Layar Utama**.

## Banyak kelas & tahun ajaran
- Pilih **Kelas** di bagian atas sebelum memotret; foto disimpan di kelas itu.
- Semester dan tahun ajaran dikenali otomatis dari tulisan "Bulan / Tahun" (Juli–Desember = Ganjil, Januari–Juni = Genap).
- Periode **Ganjil**, **Genap**, atau **Setahun** (12 bulan, dengan subtotal per semester).
- Tab **Arsip** berisi semua kelas dan tahun ajaran yang pernah discan.

## Cara kerja pembacaan (sejak Desember 2026)
1. Aplikasi memetakan tabel sendiri (tanpa AI): orientasi foto, garis baris di tiap halaman, kolom tanggal 1–31 dan kolom Sakit/Ijin/Lain-lain/Jumlah. Baris dicocokkan menurut urutan garis per halaman, jadi halaman kiri dan kanan yang tidak sejajar tidak lagi membuat angka bergeser.
2. Kotak tanggal yang berisi huruf (bukan titik) dan kotak ringkasan dipotong menjadi ubin bernomor; AI hanya membaca isi tiap ubin (S/I/A/D/angka) dan daftar nama.
3. Hitungan tanda S/I/A wali kelas dibandingkan dengan kolom ringkasan sekretaris. Rekap memakai tanda wali kelas; perbedaan ditandai kuning.
4. Catatan kegiatan (REMEDIAL, ASTS, KUNJUNGAN INDUSTRI, dll.) dikenali dan tidak dihitung sebagai absen.
