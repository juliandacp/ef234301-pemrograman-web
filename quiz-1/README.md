# Quiz 1: Personal Website

Website personal statis yang dibangun menggunakan **HTML**, **CSS**, dan **JavaScript** murni (tanpa framework) sebagai media perkenalan diri. Proyek ini terdiri dari lima halaman, yaitu Homepage, Profile, Hometown (Tulungagung), Local Food, dan Tourist Places, serta dideploy dengan **Vercel** menggunakan *page routing* berawalan `/quiz1`.

## Fitur

- **Lima Halaman Utama**:
  - **Homepage**: Perkenalan singkat, tautan unduh CV, dan tautan media sosial.
  - **Profile**: Informasi diri beserta daftar pengalaman (*Experience*).
  - **Hometown**: Penjelasan singkat tentang Tulungagung lengkap dengan peta daerah.
  - **Local Food**: Enam makanan khas Tulungagung.
  - **Tourist Places**: Dua belas destinasi wisata di Tulungagung dan sekitarnya.
- **Efek Mengetik (*Typing Effect*)**: Teks peran pada Homepage berganti otomatis dengan animasi mengetik dan menghapus.
- **Mode Gelap/Terang**: Tema dapat diubah melalui navbar dan pilihan pengguna disimpan di `localStorage`.
- **Desain Responsif**: Tata letak menyesuaikan ukuran layar, dengan menu *hamburger* pada tampilan mobile.

## Struktur Proyek

```text
quiz1/
├── assets/
│   ├── food/                  # Foto makanan khas Tulungagung
│   ├── hometown/              # Peta Tulungagung
│   ├── tourist/               # Foto destinasi wisata
│   └── profile.png            # Foto profil
├── index.html                 # Homepage
├── profile.html               # Halaman Profile
├── hometown.html              # Halaman Hometown
├── food.html                  # Halaman Local Food
├── tourist.html               # Halaman Tourist Places
├── script.js                  # Tema, menu mobile, efek mengetik, dan tahun otomatis
├── style.css                  # Styling seluruh halaman (termasuk mode gelap & responsif)
├── vercel.json                # Konfigurasi routing /quiz1 pada Vercel
└── README.md
```

## Cara Menjalankan Server Lokal

Jalankan server statis dari root proyek menggunakan Python:

```bash
python -m http.server 8000
```

Kemudian buka `http://localhost:8000`.

Untuk menguji routing `/quiz1` sesuai `vercel.json`, gunakan Vercel CLI (`npm i -g vercel`):

```bash
vercel dev
```

Kemudian buka `http://localhost:3000/quiz1`.
