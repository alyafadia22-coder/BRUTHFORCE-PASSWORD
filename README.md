# ANIMASI BRUTE FORCE

Website pembelajaran interaktif untuk memahami cara kerja algoritma **Brute Force** melalui simulasi pencarian kombinasi password contoh.

## Fitur pembelajaran
- Animasi kandidat karakter yang diperiksa satu per satu.
- Input password contoh dengan batas aman maksimal 3 karakter.
- Simulasi alfabet edukasi tetap: huruf `a`, `b`, dan `c`.
- Pilihan kecepatan: pelan, normal, dan cepat.
- Tombol mulai, jeda, lanjut, dan ulangi.
- Penghitung percobaan, waktu, dan total kemungkinan.
- Jejak percobaan serta indikator kemajuan.
- Visualisasi pertumbuhan jumlah kombinasi berdasarkan panjang password.
- Penjelasan tahapan algoritma dan kesimpulan keamanan.

## Cara menjalankan
1. Buka file `index.html` atau pilih **Raw** untuk menjalankannya secara lokal.
2. Masukkan password contoh yang hanya terdiri dari huruf `a`, `b`, dan `c`, maksimal 3 karakter.
3. Pilih kecepatan animasi.
4. Klik **Mulai**, lalu amati kandidat, jumlah percobaan, waktu, dan jejaknya.
5. Gunakan **Jeda**, **Lanjut**, atau **Ulangi** untuk mengendalikan simulasi.

## Menampilkan melalui GitHub Pages
1. Buka **Settings** pada repository.
2. Pilih **Pages**.
3. Pada bagian **Build and deployment**, pilih **Deploy from a branch**.
4. Pilih branch **main** dan folder **/(root)**.
5. Klik **Save**. Setelah proses publikasi selesai, alamat website akan tampil pada halaman Pages.

## Konsep algoritma
Brute Force mencoba kandidat solusi secara sistematis sampai kandidat cocok dengan nilai contoh. Jika alfabet memiliki 3 karakter, jumlah kemungkinan untuk panjang 1, 2, dan 3 berturut-turut adalah 3, 9, dan 27. Secara umum, ruang kemungkinan bertumbuh secara eksponensial terhadap panjang input.

## Batasan dan keamanan
Proyek ini merupakan simulasi edukasi lokal di browser. Alfabet dibatasi pada `a`, `b`, dan `c`, dengan panjang maksimal 3 karakter. Aplikasi hanya membandingkan teks contoh yang dimasukkan pengguna; tidak mengakses akun, formulir login, jaringan, layanan pihak ketiga, atau password sungguhan. Jangan masukkan kredensial asli.

---
**ANIMASI BRUTE FORCE** · Media pembelajaran algoritma dan keamanan password
