# Sistem Manajemen Sepatu — Cibaduyut Shoes

Proyek ini merupakan tugas praktikum pembuatan antarmuka web berbasis Laravel untuk mensimulasikan sistem manajemen produk sepatu. 

---

## 🚀 Fitur

- 🔐 **Autentikasi** — Login & logout berbasis session Laravel
- 👟 **Manajemen Produk** — Menampilkan daftar sepatu beserta harga dan stok
- ⭐ **Wishlist** — Tambah dan hapus produk ke daftar wishlist
- 🌙 **Mode Gelap** — Toggle tampilan terang/gelap
- 📊 **Dashboard** — Ringkasan total produk, stok, dan kategori

---

## 🛠️ Tech Stack

| Layer      | Teknologi                  |
|------------|----------------------------|
| Backend    | PHP 8.x, Laravel 10.x      |
| Frontend   | Blade Template, Bootstrap 5.3 |
| Session    | Laravel Session (file)     |
| Styling    | CSS Custom + Bootstrap     |

---

## ⚙️ Instalasi

### Prasyarat
- PHP >= 8.1
- Composer
- Node.js & NPM
- MySQL / SQLite

### Langkah-langkah

```bash
# 1. Clone repositori
git clone https://github.com/username/cibaduyut-shoes.git
cd cibaduyut-shoes

# 2. Install dependensi PHP
composer install

# 3. Install dependensi frontend
npm install && npm run build

# 4. Salin file konfigurasi
cp .env.example .env

# 5. Generate app key
php artisan key:generate

# 6. Jalankan migrasi (jika ada)
php artisan migrate

# 7. Jalankan server
php artisan serve
```

Akses aplikasi di: `http://localhost:8000`

---

## 🗂️ Struktur Direktori

```
app/
├── Http/
│   └── Controllers/
│       ├── Controller.php          # Base controller
│       └── AuthController.php      # Login, logout, session
resources/
└── views/
    ├── index.blade.php             # Halaman utama (daftar produk)
    └── login.blade.php             # Halaman login
public/
├── assets/                         # Gambar produk sepatu
├── css/
│   └── style.css                   # Custom styles
└── js/
    └── script.js                   # Wishlist & dark mode logic
```

---

## 🔑 Akun Demo

| Username | Password |
|----------|----------|
| `admin`  | `123`    |

> ⚠️ **Peringatan:** Kredensial ini hanya untuk keperluan demo/pengembangan. Jangan gunakan di lingkungan produksi.

---

## 🌐 Routing

| Method | URI            | Controller                  | Keterangan          |
|--------|----------------|-----------------------------|---------------------|
| GET    | `/`            | —                           | Halaman utama       |
| GET    | `/login`       | `AuthController@showLogin`  | Tampilkan form login|
| POST   | `/login`       | `AuthController@login`      | Proses login        |
| GET    | `/logout`      | `AuthController@logout`     | Proses logout       |

---

## 🔒 Autentikasi

Autentikasi menggunakan **Laravel Session** secara manual (tanpa paket tambahan seperti Breeze atau Jetstream).

- Session disimpan dengan key `user` berisi username yang login.
- Proteksi halaman dilakukan dengan pengecekan `session()->has('user')` di controller.
- Fitur **"Ingat Saya"** tersedia di halaman login (via cookie).

---

## 🖼️ Asset Produk

Pastikan gambar berikut tersedia di folder `public/assets/`:

```
NIKE_P_6000.jpg
AIR_FORCE_1.jpg
AIR_JORDAN_1_LOW.jpg
```

---

## 📄 Lisensi

Proyek ini dibuat untuk keperluan pembelajaran dan tugas praktikum matakuliah IS Web.

---
