# Video Convert By Canvas JS

Alat pemroses dan pengonversi video ringan berbasi *client-side* yang dibangun dengan HTML5 canvas & Javascript. Proyek ini mendemonstrasikan cara manipulasi, rendering, dan konversi *frame* video langsung didalam browser tanpa ketergantungan pada server (*backend*).

## Fitur Utama
* **100% Client-Side:** Semua proses konversi terjadi langsung di browser pengguna. File anda aman dan tidak pernah diunggah ke server manapun.
* **Rendering Canvas:** Memanfaatkan HTML% Canvas API untuk menangkap (*capture*) dan memproses *frame* video secara *real-time*.
* **Cepat & Ringan:** Tidak memerlukan framework backend yang berat atau server pemrosesan konversi video.
* **Antarmuka & Sederhana:** Desain UI yang bersih dan intuitif untuk memudahkan proses konversi video.

## Cara Kerja

Logika utama proyek ini mengandalkan interaksi antara elemen `<canvas>` HTML% dan Canvas API:

1. **Input Video:** Pengguna mengunggah file video, yang kemudian dimuat kedalam elemen `<video>`.
2. **Pengambilan Frame:** Javascript menangkap *frame* dari video yang sedang berjalan pada tingkat FPS (*Frame Pe Second*) tertentu dan menggambarnya kedalam konteks `<canvas>`.
3. **Pemrosesan & ekspor:** *Frame* yang telah digambar pada canvas diproses dan disatukan kembali kedalam format target, seluruhnya didalam browser.

## Memulai (Cara Menjalankan)
### Prasyarat
Karena ini adalah proyek murni frontend, anda hanya memerlukan browser web modern (seperti Chrome, Firefox, Edge, atau Safari).

1. **Clone repositori ini:**
   ```Bash
   git clone [https://github.com/mehimolothloth-glitch/Video-Convert-By-Canvas_JS.git](https://github.com/mehimolothloth-glitch/Video-Convert-By-Canvas-JS.git).

2. Masuk ke direktori proyek:
   bash
     cd Video-Convert-By-Canvas-JS

3. Buka proyek:
   Cukup klik 2X file index.html untuk membukanya di browser, atau gunakan ekstensi seperti Live Server di VS Code.

## Teknologi yang digunakan
- HTML5: Untuk struktur halaman dan pemutaran video native (<video>, <canvas>).
- CSS3: Untuk penataan gaya (styling) dan tata letak yang rapi.
- Javascript(ES6+): Untuk manipulasi frame, penanganan event, dan logika konversi.

## Rencana Pengembangan (Roadmap)
- [] Menambahkan dukungan untuk lebih banyak format untuk lebih banyak format video output (misalnya WebM, MP4).
- [] Mengimplementasikan filter video (Grayscale, Sepia, Invert) selama proses konversi.
- [] Mengintegrasikan progress bar untuk proses konversi video yang berdurasi panjang.

## Kontribusi
Kontribusi, laporan masalah (issues), dan saran fitur baru sangat kami apresiasi! Jangan ragu untuk memeriksa halaman issues.
1. Fork proyek ini.
2. Buat branch fitur baru
   (git checkout -b fitur/fiturkeren).
3. Commit perubahan anda
   (git commit -m 'Menambahkan fiturkeren').
4. Push ke branch tersebut
   (git push origin fitur/fiturkeren).
5. Buka sebuah Pull Request.

## Link Akses:
   ("https://mehimolothloth-glitch.github.io/Video-Convert-By-Canvas-JS/")
