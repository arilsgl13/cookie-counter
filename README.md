Experiment 1:

sessionTest: [hilang]
persistentTest: [ada?]


Experiment 2:

Halaman	cookieRoot	cookieAdmin
/index.html	✓ 	x
/admin/index.html	✓ 	✓ 
/admin/dashboard/index.html	✓ 	✓ 

Experiment 3:

Cookie Secure tersimpan di localhost HTTP? _____ (Tidak)
Mengapa bisa tersimpan? 

Pertanyaan Refleksi:

1. Mengapa session cookie (tanpa Max-Age) berguna untuk login?
   Karena cookie hanya bertahan selama sesi browser terbuka, otomatis hilang saat browser ditutup  mengurangi risiko penyalahgunaan setelah sesi selesai.

2. Jika kamu membuat aplikasi e-commerce, atribut apa yang akan kamu gunakan untuk cookie session ID? Jelaskan alasannya.
   Saya menggunakan:

   * `Secure` → supaya hanya dikirim lewat HTTPS, melindungi dari sniffing.
   * `HttpOnly` → mencegah akses dari JavaScript (XSS).
   * `SameSite=Strict`/`Lax` → kurangi CSRF.
     Ini untuk tingkat keamanan dan privasi yang lebih tinggi.

3. Apa risiko keamanan jika cookie session TIDAK menggunakan HttpOnly?
   JavaScript di halaman bisa membaca/mengubah cookie → rentan terhadap XSS yang bisa mencuri session ID.

4. Kapan sebaiknya menggunakan Expires vs Max-Age?

   * `Max-Age` untuk durasi relatif sejak saat ini.
   * `Expires` untuk waktu absolut tertentu.
     Gunakan `Max-Age` ketika ingin kontrol umur cookie secara relatif.

5. Apa yang terjadi jika Domain cookie di-set ke `.example.com`?
   Cookie akan tersedia untuk example.com dan semua subdomain (mis. `shop.example.com`).
