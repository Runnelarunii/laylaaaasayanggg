FOR CRUSH WEBSITE
=================

Cara menjalankan:
1. Ekstrak file ZIP.
2. Buka folder for-crush-website.
3. Klik dua kali index.html untuk membukanya di browser.

Cara mengganti nama, PIN, dan pesan:
1. Buka index.html menggunakan VS Code atau editor teks.
2. Cari bagian CONFIG di dekat bagian bawah file.
3. Ubah:
   RECIPIENT_NAME : nama orang yang dituju
   SECRET_PIN     : PIN 4 digit (default: 1432)
   CONFESSION     : isi pesan pengakuan
   SIGNATURE      : nama/inisial pengirim
   WHATSAPP_NUMBER: nomor WhatsApp tujuan, format internasional tanpa +
                    Contoh Indonesia: 6281234567890
                    Kosongkan agar WhatsApp membuka pilihan kontak.
4. Simpan file.

Cara upload ke GitHub Pages:
1. Buat repository GitHub baru.
2. Upload index.html (README.txt opsional) ke root repository.
3. Buka Settings > Pages.
4. Pada Build and deployment, pilih Deploy from a branch.
5. Pilih branch main dan folder /(root), lalu Save.
6. Tunggu proses deployment selesai, lalu buka URL GitHub Pages.

Catatan:
- Website ini hanya memakai satu file utama (index.html) dan tidak memerlukan instalasi library.
- Font Google akan dimuat saat ada koneksi internet; jika offline, website memakai font cadangan.
- PIN di website statis hanya untuk kejutan/interaksi, bukan keamanan sungguhan karena bisa dilihat dari source code.
