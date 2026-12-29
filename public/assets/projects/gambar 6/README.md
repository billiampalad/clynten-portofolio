<div align="center">

# 🌶️ Sistem Pakar Diagnosa Hama & Penyakit Daun Cabai Rawit

Aplikasi web sistem pakar berbasis metode **Backward Chaining** (*goal-driven reasoning*) untuk membantu petani mengidentifikasi hama dan penyakit pada daun tanaman cabai rawit beserta saran pengendaliannya.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-pakar.infinityfreeapp.com-10b981?style=for-the-badge&logo=googlechrome&logoColor=white)](http://pakar.infinityfreeapp.com)
[![Laravel](https://img.shields.io/badge/Laravel-12.x-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)](https://laravel.com)
[![PHP](https://img.shields.io/badge/PHP-8.4%2B-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4.x-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![Alpine.js](https://img.shields.io/badge/Alpine.js-3.x-8BC0D0?style=for-the-badge&logo=alpinedotjs&logoColor=white)](https://alpinejs.dev)

---

### 🌐 Live Demo
**Akses aplikasi secara langsung:** 👉 **[http://pakar.infinityfreeapp.com](http://pakar.infinityfreeapp.com)**

</div>

## ✨ Fitur Utama

### 1. Mode Kiosk Petani (Tanpa Login)
- **Antarmuka Ramah Sentuhan:** Tombol **YA / TIDAK** berukuran besar untuk memudahkan penggunaan di layar sentuh maupun perangkat mobile.
- **Penelusuran Interaktif (*Backward Chaining*):** Sistem mengajukan pertanyaan gejala secara bertahap berdasarkan hipotesis aturan yang aktif.
- **Fasilitas Penjelasan (*Explanation Facility*):** Fitur *"Mengapa pertanyaan ini diajukan?"* menampilkan aturan dan dugaan yang sedang dibuktikan, serta jejak penalaran pada halaman hasil.
- **Ubah Jawaban Sebelumnya:** Petani dapat kembali ke pertanyaan sebelumnya jika salah memilih jawaban.
- **Katalog Info Hama & Penyakit:** Daftar referensi hama, penyakit, penyebab, deskripsi, dan saran pengendalian.
- **Auto-Reset Kiosk:** Timer otomatis untuk mengembalikan layar ke halaman awal setelah idle.

### 2. Panel Administrator (Terproteksi Autentikasi & Role)
- **Dashboard Statistik:** Ringkasan jumlah hama/penyakit, gejala, aturan, grafik penyakit terbanyak, dan tren konsultasi 7 hari terakhir.
- **Manajemen Basis Pengetahuan:** CRUD lengkap untuk data **Hama & Penyakit**, **Gejala**, serta **Aturan (Rule)** dengan pratinjau aturan `IF ... THEN ...` secara real-time.
- **Riwayat & Laporan Konsultasi:** Filter berdasarkan penyakit, status diagnosa, dan rentang tanggal, dilengkapi detail jejak penalaran serta fitur cetak laporan.

---

## 🧠 Cara Kerja Mesin Inferensi

Mesin inferensi pada `App\Services\BackwardChaining` bekerja secara *goal-driven*:

```
1. Ambil aturan (R01, R02, ...) satu per satu sebagai hipotesis.
2. Periksa setiap gejala (premis) pada bagian IF:
   ├── Ada gejala dijawab TIDAK  ──▶ Hipotesis gagal, lanjut ke aturan berikutnya.
   ├── Ada gejala belum dijawab   ──▶ Ajukan pertanyaan gejala tersebut ke pengguna.
   └── Semua gejala dijawab YA    ──▶ Hipotesis TERBUKTI (diagnosa ditemukan).
3. Jika seluruh aturan gagal      ──▶ Kembalikan status tidak ditemukan.
```

---

## 🛠️ Teknologi yang Digunakan

| Komponen | Teknologi |
| :--- | :--- |
| **Backend** | PHP 8.2+, Laravel 12 |
| **Otorisasi** | Spatie Laravel Permission |
| **Frontend** | Blade, Tailwind CSS v4, FlyonUI, Alpine.js |
| **Build Tool** | Vite |
| **Database** | MySQL / MariaDB (atau SQLite untuk pengujian) |

---

## 🚀 Instalasi Lokal

1. **Clone repositori & masuk ke folder proyek:**
   ```bash
   git clone <url-repositori-anda>
   cd sistem-pakar
   ```

2. **Install dependensi PHP & JavaScript:**
   ```bash
   composer install
   npm install
   ```

3. **Salin konfigurasi environment & buat application key:**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

4. **Atur koneksi database pada file `.env`**, lalu jalankan migrasi & seeder:
   ```bash
   php artisan migrate --seed
   ```

5. **Build asset frontend & jalankan server lokal:**
   ```bash
   npm run build
   php artisan serve
   ```

---

## 🧪 Pengujian Mesin Inferensi

Proyek ini menyediakan perintah Artisan khusus untuk menguji skenario *Backward Chaining*:

```bash
# Menjalankan seluruh skenario uji
php artisan pakar:uji

# Menampilkan urutan pertanyaan tiap skenario
php artisan pakar:uji --jejak
```

---

## 📁 Struktur Direktori Inti

```text
app/
├── Console/Commands/UjiPakar.php        # Pengujian skenario inferensi via CLI
├── Http/Controllers/
│   ├── Admin/                           # Dashboard & CRUD basis pengetahuan
│   └── KioskController.php              # Alur konsultasi petani
└── Services/
    └── BackwardChaining.php             # Mesin inferensi penalaran mundur
resources/views/
├── admin/                               # Tampilan panel administrator
├── kiosk/                               # Tampilan mode kiosk petani
└── components/                          # Komponen Blade (ikon, konfirmasi hapus)
```

---

## 📄 Lisensi

Proyek ini menggunakan lisensi [MIT](https://opensource.org/licenses/MIT).
