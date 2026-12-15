# Rekap Absen Semester

Aplikasi web untuk merekap absensi siswa satu semester dari foto lembar daftar hadir bulanan.
Foto dibaca dengan Gemini API (kolom NIS, Nama, Sakit, Ijin, Lain-lain, Jumlah), hasilnya bisa diperiksa dan diedit, lalu digabung menjadi rekap semester dan diunduh ke Excel.

## Cara pakai
1. Buka halaman GitHub Pages repo ini di Safari (iPhone) atau browser lain.
2. Buka **Pengaturan**, tempel API key Gemini dari https://aistudio.google.com/apikey, tekan **Cek key & muat daftar model**.
3. **Scan foto**: pilih/potret foto absen tiap bulan.
4. **Periksa**: cocokkan baris yang ditandai kuning dengan foto.
5. **Rekap semester**: unduh Excel.

API key dan hasil baca hanya disimpan di browser perangkat Anda (localStorage).
