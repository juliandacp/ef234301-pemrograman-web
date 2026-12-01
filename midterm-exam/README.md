# Mijusan

Website toko pakaian online yang dibangun menggunakan **Laravel**, **PHP**, dan **SQLite** dengan tampilan **Bootstrap** sebagai media menampilkan, memilih, dan memesan pakaian terpopuler. Terinspirasi dari gaya Uniqlo yang sederhana dan fungsional, koleksi dikelompokkan ke dalam tiga kategori (Outer, Top, dan Bottom). Website menyediakan fitur untuk pengguna maupun administrator, serta dideploy dengan **Wasmer**.

## Fitur

- **Fitur Pengguna**:
  - **Authentication**: Pengguna dapat mendaftar (*registration*), masuk (*login*), dan keluar (*logout*) dengan aman.
  - **Search Engine**: Pencarian produk berdasarkan kata kunci.
  - **Product Details**: Informasi lengkap produk, meliputi gambar, nama, harga, dan deskripsi.
  - **Wishlist**: Menyimpan produk favorit untuk dilihat kembali.
  - **Cart**: Menambah produk ke keranjang, mengubah jumlah item, menghapus item, dan melihat total harga sebelum *checkout*.
  - **Checkout**: Membeli satu produk langsung dari halaman detail, atau memproses seluruh isi keranjang sekaligus setelah meninjau produk yang dipilih.
  - **My Order**: Riwayat pesanan milik pengguna yang sedang masuk.
- **Fitur Administrator**:
  - **Dashboard Overview**: Ringkasan statistik utama website, termasuk pesanan dan pengguna terdaftar.
  - **Order Management**: Melihat dan mengelola data pesanan pelanggan beserta informasi transaksinya.
  - **Product Management**: Menambah, melihat, dan mengelola produk pada katalog.
  - **Account Management**: Melihat dan mengelola akun pengguna beserta informasinya.
- **Fitur Umum**:
  - **Header**: Tautan navigasi untuk mengakses berbagai halaman dan bagian website.
  - **Footer**: Identitas website dan tautan media sosial di bagian bawah halaman.

## Struktur Proyek

```text
webpro-d-midterm-2026/
├── app/                       # Logika aplikasi (model dan controller)
├── bootstrap/                 # Inisialisasi framework Laravel
├── config/                    # Konfigurasi aplikasi
├── database/                  # Migrasi, seeder, dan file basis data SQLite
├── docs/                      # Catatan pengembangan
├── public/                    # Entry point web dan aset publik (gambar produk)
├── resources/                 # View Blade, CSS, dan JavaScript
├── routes/                    # Definisi rute aplikasi
├── storage/                   # Log, cache, dan file unggahan
├── tests/                     # Pengujian otomatis
├── .editorconfig              # Aturan format penulisan kode
├── .env.example               # Contoh konfigurasi environment
├── .gitattributes
├── .gitignore
├── .npmrc
├── artisan                    # CLI Laravel
├── composer.json              # Dependensi PHP
├── composer.lock
├── package.json               # Dependensi Node.js
├── package-lock.json
├── phpunit.xml                # Konfigurasi PHPUnit
├── vite.config.js             # Konfigurasi Vite
└── README.md
```

## Cara Menjalankan Server Lokal

Pastikan **PHP 8.2+**, **Composer**, dan **Node.js** sudah terpasang, kemudian pasang dependensi dari root proyek:

```bash
composer install
npm install
```

Salin file environment, buat *application key*, lalu siapkan basis data SQLite:

```bash
cp .env.example .env
php artisan key:generate
touch database/database.sqlite
php artisan migrate
```

Jalankan server Laravel:

```bash
php artisan serve
```

Kemudian buka `http://localhost:8000`.

Untuk memuat aset *frontend* (CSS dan JavaScript) saat pengembangan, jalankan Vite di terminal terpisah:

```bash
npm run dev
```

Untuk menjalankan pengujian otomatis:

```bash
php artisan test
```