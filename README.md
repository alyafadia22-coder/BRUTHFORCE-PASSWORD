# ANIMASI BRUTE FORCE

Website pembelajaran interaktif untuk memahami algoritma **Brute Force** melalui simulasi pencarian kombinasi password contoh.

## Fitur
- Pengguna dapat memasukkan password contoh sendiri, termasuk huruf besar, huruf kecil, angka, simbol, dan spasi.
- Batas input demo maksimal 4 karakter agar simulasi tetap ringan.
- Alfabet percobaan dibentuk dari karakter unik yang ada pada contoh yang dimasukkan.
- Animasi kandidat, pilihan kecepatan, mulai, jeda, lanjut, dan ulangi.
- Penghitung percobaan, waktu, total kombinasi, dan jejak percobaan.
- Penjelasan tahapan algoritma dan pertumbuhan jumlah kombinasi.

## Cara menjalankan
1. Buka website melalui GitHub Pages atau jalankan `index.html` di browser.
2. Masukkan teks contoh 1–4 karakter. Boleh memakai huruf, angka, simbol, atau spasi.
3. Pilih kecepatan animasi, lalu klik **Mulai**.
4. Amati kandidat yang diperiksa, jumlah percobaan, dan waktu.

## Catatan cara kerja demo
Agar demo dapat menerima berbagai karakter tanpa menghasilkan ruang pencarian yang sangat besar, simulasi menggunakan kumpulan karakter unik yang terdapat di dalam teks contoh. Contohnya, untuk teks `aA7`, alfabet demo adalah `a`, `A`, dan `7`, sehingga jumlah kandidatnya adalah 3³ = 27. Ini merupakan penyederhanaan pembelajaran, bukan gambaran penuh serangan terhadap sistem sungguhan.

## GitHub Pages
Repository ini menggunakan GitHub Pages. Jika sumber publikasi sudah diatur melalui GitHub Actions, perubahan akan dipublikasikan setelah workflow selesai.

## Keamanan
Gunakan hanya teks contoh buatan sendiri. Jangan masukkan password akun, PIN, atau kredensial asli. Simulasi berjalan lokal di browser dan tidak mengakses akun, jaringan, layanan login, maupun sistem pihak ketiga.

---
**ANIMASI BRUTE FORCE** · Media pembelajaran algoritma dan keamanan password
