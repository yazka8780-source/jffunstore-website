JFFUNSTORE.id — website toko Robux

FITUR
- Paket 100 ROBUX seharga Rp13.000.
- Checkout nama dan username Roblox.
- QRIS saja, unggah bukti JPG/PNG/WEBP maks. 5 MB.
- Pesanan masuk ke dashboard admin.
- Admin dapat melihat bukti, mengubah status, dan membalas chat.
- Customer dapat membuka kembali halaman status dari link/ID pesanan.

MENJALANKAN
1. Install Node.js versi LTS.
2. Buka folder ini di terminal.
3. Jalankan: npm install
4. Password admin bawaan: 2468 (khusus pemilik; jangan dibagikan).
Untuk keamanan saat website online, sebaiknya atur environment variable ADMIN_PASSWORD dengan password rahasia yang hanya diketahui pemilik.
Atur password admin (opsional, untuk mengganti password bawaan):
   Windows CMD: set ADMIN_PASSWORD=password-ku
   PowerShell: $env:ADMIN_PASSWORD="password-ku"
   Linux/hosting: set environment variable ADMIN_PASSWORD
5. Jalankan: npm start
6. Buka http://localhost:3000
7. Dashboard admin: http://localhost:3000/admin.html

QRIS
QRIS toko sudah dipasang di public/qris.webp.

DEPLOY
Aplikasi membutuhkan hosting Node.js yang mendukung file persisten (persistent disk/volume), karena pesanan dan bukti disimpan di data.json dan public/uploads. Deploy sebagai Node web service, bukan static-only hosting. Set environment variable ADMIN_PASSWORD dengan password rahasia yang kuat.
Jangan bagikan password admin. Backup data.json dan folder public/uploads secara berkala.

CATATAN
Ini adalah implementasi dasar. Untuk penggunaan produksi dengan banyak admin/customer, disarankan menambahkan database terkelola, rate limiting, dan verifikasi pembayaran manual oleh admin.

PENTING UNTUK RAILWAY
- Buat Volume pada service aplikasi dan set Mount Path: /app/storage
- Server otomatis menyimpan data.json dan folder uploads di volume tersebut.
- Tambahkan variable ADMIN_PASSWORD=2468 pada Railway Variables.
- Aktifkan Public Networking / Generate Domain agar customer dapat membuka website.
- Jangan jalankan lebih dari satu replica untuk penyimpanan file JSON lokal ini.
