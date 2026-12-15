# GO DIGITAL UMKM — Website

Website statis responsif yang dibuat berdasarkan proposal GO DIGITAL UMKM.

## Menjalankan website
### Melalui localhost
1. Buka terminal di folder `go-digital-umkm`.
2. Jalankan:
   ```powershell
   .\.venv\Scripts\python.exe -m http.server 5500
   ```
3. Buka `http://localhost:5500` di browser.

Jika `.venv` belum tersedia, jalankan `python -m http.server 5500` sebagai alternatif.

Kamu juga dapat membuka `index.html` langsung di browser atau menjalankan folder melalui ekstensi Live Server di Visual Studio Code.

## File
- `index.html` — struktur halaman dan konten.
- `style.css` — desain responsif dan tampilan.
- `script.js` — menu navigasi mobile dan tahun footer.
- `assets/logo-go-digital-umkm.jpeg` — logo dari pengguna.

## Catatan
- Website ini merupakan front-end statis; pemesanan diarahkan ke WhatsApp.
- Tautan WhatsApp menggunakan nomor yang tercantum dalam proposal.
- Konten paket, harga, layanan, alur pemesanan, lokasi, email, dan media sosial mengikuti proposal yang diberikan.
