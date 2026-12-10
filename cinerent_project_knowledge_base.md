# 🎬 CineRent — Project Knowledge Base & Technical Specification

Dokumen ini merupakan panduan arsitektur, spesifikasi sistem, dan pembagian kerja untuk proyek **CineRent** (Platform Rental DVD/Blu-ray berbasis PHP Native & MySQL). Dokumen ini dirancang sebagai *source of truth* untuk memastikan konsistensi kode sejak tahap inisiasi (**Langkah 0 & Orang 1**) hingga tahap integrasi oleh anggota tim lainnya (**Orang 2, 3, dan 4**).

---

## 1. Gambaran Umum Proyek & Tech Stack

* **Nama Aplikasi:** CineRent
* **Jenis Proyek:** Proyek Akhir / Tugas Kelompok (4 Orang) — *Programming for Business*
* **Environment & Software:** XAMPP 8.2.12 (PHP 8.2+, Apache, MySQL/MariaDB), Visual Studio Code
* **Tech Stack Wajib:** PHP Native (HTTP Requests untuk CRUD), HTML, CSS, JavaScript (opsional untuk interaksi ringan). *Dilarang menggunakan framework eksternal.*
* **Desain & Tema UI:** Dark Mode dengan aksen warna merah (`#E50914` / `#DC2626`), latar belakang gelap (`#0A0A0A` / `#141414`), kartu abu-abu gelap (`#1A1A1A`), dan tipografi modern sans-serif.

---

## 2. Role & Hak Akses (Access Control)

Sistem memiliki **3 jenis role** dengan batasan akses halaman yang ketat:

| Role | Deskripsi | Halaman yang Dapat Diakses |
| :--- | :--- | :--- |
| **Guest** | Pengguna yang belum login (`!isset($_SESSION['user_id'])`) | Home, Film Catalog, Film Detail (tidak bisa Add to Cart -> redirect Login), Login, Register. |
| **Member** | Pengguna terdaftar dengan `role = 'Member'` | Home, Film Catalog, Film Detail (+ Add to Cart), Cart, My Rentals, Profile, Logout. |
| **Admin** | Pengelola sistem dengan `role = 'Admin'` | Home, Film Catalog, Admin Dashboard, Manage Films, Add/Edit Film, Manage Genres, Manage Users, Manage Rentals, Profile, Logout. |

> **Aturan Global:** Setiap halaman yang diakses oleh Member atau Admin **wajib menampilkan nama user (username)** pada Navbar. Jika user klik namanya, arahkan ke halaman `profile.php`.

---

## 3. Langkah 0: Fondasi Arsitektur (Shared Setup)

Tahap ini dikerjakan di awal sebagai kerangka kerja bersama agar seluruh tim dapat bekerja secara paralel tanpa konflik.

### A. Skema Database (6 Tabel Utama dari ERD)
Nama Database: `cinerent_db`

1. **`Users`**
   * `id` — `INT(10) AUTO_INCREMENT PRIMARY KEY`
   * `username` — `VARCHAR(20) NOT NULL UNIQUE`
   * `email` — `VARCHAR(100) NOT NULL UNIQUE`
   * `password` — `VARCHAR(255) NOT NULL` *(gunakan `password_hash()`)*
   * `gender` — `VARCHAR(10) NOT NULL` *('Male' / 'Female')*
   * `dateOfBirth` — `DATE NOT NULL`
   * `role` — `VARCHAR(10) NOT NULL DEFAULT 'Member'` *('Admin' / 'Member')*
   * `createdAt` — `TIMESTAMP DEFAULT CURRENT_TIMESTAMP`

2. **`Genre`** *(Catatan: Di ERD tertulis `Genre`)*
   * `id` — `INT(10) AUTO_INCREMENT PRIMARY KEY`
   * `name` — `VARCHAR(30) NOT NULL UNIQUE`

3. **`Films`**
   * `id` — `INT(10) AUTO_INCREMENT PRIMARY KEY`
   * `genreId` — `INT(10) NOT NULL` *(Foreign Key -> `Genre(id)`)*
   * `title` — `VARCHAR(50) NOT NULL`
   * `description` — `VARCHAR(300) NOT NULL`
   * `director` — `VARCHAR(50) NOT NULL`
   * `releaseYear` — `INT(10) NOT NULL`
   * `stock` — `INT(10) NOT NULL`
   * `image` — `VARCHAR(255) NULL` *(Tambahan wajib untuk menyimpan nama file poster `.jpg`/`.png` sesuai tampilan UI & form Add/Edit Film)*

4. **`CartItems`**
   * `filmId` — `INT(10) NOT NULL` *(Primary Key, Foreign Key -> `Films(id)` ON DELETE CASCADE)*
   * `userId` — `INT(10) NOT NULL` *(Primary Key, Foreign Key -> `Users(id)` ON DELETE CASCADE)*
   * `addedDate` — `DATE NOT NULL`

5. **`Rentals`**
   * `id` — `INT(10) AUTO_INCREMENT PRIMARY KEY`
   * `userId` — `INT(10) NOT NULL` *(Foreign Key -> `Users(id)` ON DELETE CASCADE)*
   * `borrowDate` — `DATE NOT NULL`
   * `dueDate` — `DATE NOT NULL` *(Umumnya +7 hari dari borrowDate)*
   * `returnDate` — `DATE NULL`
   * `status` — `VARCHAR(15) NOT NULL` *('Active' / 'Returned')*
   * `createdAt` — `TIMESTAMP DEFAULT CURRENT_TIMESTAMP`

6. **`RentalDetails`**
   * `rentalId` — `INT(10) NOT NULL` *(Primary Key, Foreign Key -> `Rentals(id)` ON DELETE CASCADE)*
   * `filmId` — `INT(10) NOT NULL` *(Primary Key, Foreign Key -> `Films(id)` ON DELETE CASCADE)*

### B. Struktur Folder & Naming Convention
Gunakan struktur folder modular berikut agar pemisahan tugas antar anggota tim berjalan bersih:

```text
cinerent/
├── assets/
│   ├── css/
│   │   └── style.css           # Global Dark Mode styling & komponen reusable
│   └── images/
│       └── films/              # Folder upload & penyimpanan poster film (.jpg/.png)
├── config/
│   ├── database.php            # Koneksi MySQLi / PDO ($conn)
│   └── auth_middleware.php     # Session start, auto-login cookie, fungsi cek role
├── includes/
│   ├── header.php              # Tag <head>, load CSS, dan komponen Navbar dinamis
│   └── footer.php              # Komponen Footer global
├── actions/                    # Handler form POST / aksi CRUD (opsional atau digabung di page)
│   ├── auth_login.php
│   ├── auth_register.php
│   ├── auth_logout.php
│   └── profile_action.php
├── admin/                      # Khusus halaman Role Admin
│   ├── dashboard.php           # (Orang 2)
│   ├── manage_films.php        # (Orang 4)
│   ├── film_form.php           # Add & Edit Film (Orang 4)
│   ├── manage_genres.php       # (Orang 2)
│   ├── manage_users.php        # (Orang 3)
│   └── manage_rentals.php      # (Orang 3)
├── index.php                   # Home Page (Orang 1)
├── login.php                   # Login Page (Orang 1)
├── register.php                # Register Page (Orang 1)
├── profile.php                 # Profile Page (Orang 1)
├── catalog.php                 # Film Catalog (Orang 2)
├── film_detail.php             # Film Detail (Orang 2)
├── cart.php                    # Cart & Checkout (Orang 3)
├── my_rentals.php              # My Rentals (Orang 3)
└── cinerent_db.sql             # File SQL lengkap (DDL + Seed Admin/Member awal)
```

**Naming Convention:**
* **File & Folder:** `snake_case.php` (contoh: `manage_films.php`, `film_detail.php`).
* **Database Table & Column:** Ikuti persis nama di ERD (`camelCase` untuk kolom seperti `userId`, `dateOfBirth`, `releaseYear`).
* **PHP Variables & Functions:** `snake_case` atau `camelCase` yang konsisten, diawali prefix jelas untuk fungsi helper (contoh: `require_login()`, `require_admin()`, `is_guest()`).

---

## 4. Fokus Kerja Utama: Orang 1 (Fondasi & Auth)

Bagian ini adalah tanggung jawab penuh Anda sebelum kode diserahkan ke anggota tim lainnya. Pastikan seluruh fungsi autentikasi, middleware, dan komponen global berjalan tanpa *bug*.

### Deliverable 1: `cinerent_db.sql` & `config/database.php`
* Membuat file `.sql` berisi pembuatan 6 tabel sesuai ERD di atas.
* Menyertakan **data dummy minimal** untuk testing:
  * 1 Akun **Admin** (misal: `admin@gmail.com` / `admin123`)
  * 1–2 Akun **Member** (misal: `john@gmail.com` / `john1234`)
  * Beberapa data **Genre** awal (Action, Drama, Comedy, Sci-Fi, Horror, Romance, Thriller, Animation) dan 6+ data **Films** sementara agar halaman `index.php` (Home) dapat langsung diuji sebelum Orang 4 memasukkan 18 film lengkap.
* `config/database.php`: Menyediakan koneksi database yang aman dan siap di-`require_once` oleh semua file.

### Deliverable 2: Session, Cookie ("Remember Me"), & Middleware (`config/auth_middleware.php`)
* Menjalankan `session_start()` secara otomatis.
* **Logika Remember Me (1 Minggu / 7 Hari):**
  * Jika `$_SESSION['user_id']` belum ada, tetapi `$_COOKIE['remember_user_id']` tersedia, sistem otomatis mengambil data user dari database berdasarkan ID di cookie tersebut dan mengisi `$_SESSION` (`user_id`, `username`, `role`).
* **Helper Proteksi Halaman (Wajib dipakai oleh Orang 2, 3, & 4):**
  * `redirect_if_logged_in()`: Untuk halaman `login.php` dan `register.php` (jika sudah login, lempar ke `index.php`).
  * `require_login()`: Untuk halaman khusus user login (`profile.php`, `cart.php`, `my_rentals.php`). Jika Guest, redirect ke `login.php`.
  * `require_member()`: Memastikan hanya `Member` yang bisa akses fitur rental/cart.
  * `require_admin()`: Untuk seluruh halaman di folder `admin/`. Jika bukan Admin, redirect ke `index.php`.

### Deliverable 3: Navbar & Footer Global (`includes/header.php` & `includes/footer.php`)
* **Navbar (`header.php`):**
  * Logo **CineRent** di kiri -> klik redirect ke `index.php`.
  * Menu navigasi dinamis berdasarkan role:
    * **Guest:** `Home`, `Film Catalog` | Kanan: `Login`, `Register`.
    * **Member:** `Home`, `Film Catalog`, `Cart` *(tampilkan badge jumlah item di cart jika memungkinkan)*, `My Rentals` | Kanan: Icon user + `username` (badge `Member`) -> klik redirect ke `profile.php`, serta tombol `Logout`.
    * **Admin:** `Home`, `Film Catalog`, `Dashboard` | Kanan: Icon user + `username` (badge `Admin`) -> klik redirect ke `profile.php`, serta tombol `Logout`.
* **Footer (`footer.php`):**
  * Menampilkan brand CineRent & deskripsi singkat, Quick Links sesuai role, Contact Us (`support@cinerent.com`, `+62 21 1234-5678`, `Jakarta, Indonesia`), dan Copyright `© 2026 CineRent — All rights reserved.`.

### Deliverable 4: Home Page (`index.php`)
* Dapat diakses oleh semua role (Guest, Member, Admin).
* Hero section dengan sambutan **"Welcome to CineRent"** dan tombol CTA (`Browse Catalog`, dan `Join Free` khusus Guest).
* Menampilkan **6 film secara acak (random)** dari database (`ORDER BY RAND() LIMIT 6`).
* Setiap kartu film menampilkan: Poster gambar, Badge Genre, Judul Film, Tahun Rilis, Indikator Stok (`Available` / `Low stock`), dan tombol **View Detail** yang mengarah ke `film_detail.php?id={id}`.

### Deliverable 5: Login (`login.php`) & Register (`register.php`)
* **Login Page:**
  * Validasi: Email harus diisi & terdaftar di DB; Password harus diisi & cocok (`password_verify()`).
  * Checkbox **Remember me for 7 days**: Jika dicentang, set cookie `remember_user_id` dengan durasi `time() + (7 * 24 * 60 * 60)`.
  * Jika gagal: Tampilkan pesan error yang jelas di halaman login.
  * Jika sukses: Simpan data ke `$_SESSION` dan redirect ke `index.php`.
* **Register Page:**
  * Validasi ketat sesuai spesifikasi soal:
    1. **Username:** Wajib diisi, panjang **4 – 20 karakter**, harus **unik** di DB.
    2. **Email:** Wajib diisi, **harus diakhiri dengan `@gmail.com`**, harus **unik** di DB.
    3. **Password:** Wajib diisi, **minimal 8 karakter**.
    4. **Confirm Password:** Harus sama persis dengan Password.
    5. **Gender:** Wajib memilih `'Male'` atau `'Female'`.
    6. **Date of Birth:** Wajib tanggal yang valid **di masa lalu** (`< today`).
  * Role default saat registrasi adalah `'Member'`.
  * Jika gagal: Tampilkan pesan error pada halaman register (pertahankan input lama agar UX baik).
  * Jika sukses: Simpan ke DB (dan langsung login-kan session user), lalu **redirect ke halaman Film Catalog (`catalog.php`)**.

### Deliverable 6: Profile Page (`profile.php`)
* Dapat diakses oleh **Member** dan **Admin**.
* Terdiri dari 3 bagian utama + info detail akun (Role & Member since):
  1. **Update Profile Info:** Form ubah `Username`, `Email`, `Gender`, `Date of Birth`. Validasi mengikuti aturan Register (pastikan pengecekan unik username/email mengecualikan ID user yang sedang login).
  2. **Change Password:** Input `Current Password` (harus cocok dengan DB), `New Password` (min. 8 karakter), dan `Confirm New Password` (harus cocok dengan New Password).
  3. **Delete Account:** Input `Confirm Password` untuk verifikasi keamanan. Jika benar, hapus akun user dari database, hancurkan session & cookie, lalu redirect ke `index.php` / `login.php`.

---

## 5. Peta Jalan & Pembagian Tugas Rekan Tim (Handoff Guide)

Setelah fondasi di atas selesai dan dikirimkan ke tim, berikut panduan kerja bagi 3 anggota tim lainnya agar langsung menyambung dengan fondasi yang telah dibuat:

### 👤 Orang 2: Katalog & Genre
* **`catalog.php` (Semua Role):** Tampilkan semua film (judul, sutradara, tahun rilis, genre, deskripsi/ringkasan, poster, stok) + tombol `View Detail`. Tambahkan fitur **Search** (by title/director), **Filter Genre** (dropdown dari tabel `Genre`), dan **Sort** (misal: Title A-Z, Z-A, Release Year terbaru/terlama).
* **`film_detail.php` (Semua Role):** Tampilkan detail lengkap film (poster, genre, judul, director, release year, stock, description) dan tombol **+ Add to Cart**. *Validasi:* Jika Guest klik `Add to Cart`, redirect ke `login.php`. Jika Member klik `Add to Cart`, masukkan ke tabel `CartItems` (cegah duplikasi item yang sama di cart atau tangani sesuai kebutuhan) dan redirect/beri notifikasi.
* **`admin/dashboard.php` (Admin Only):** Sapaan ke admin, 4 kartu statistik utama (`Total Films`, `Members`, `Total Rentals`, `Active Rentals` + jumlah Genres), dan kartu navigasi cepat ke `Manage Films`, `Manage Genres`, `Manage Users`, dan `Manage Rentals`.
* **`admin/manage_genres.php` (Admin Only):** Tampilkan tabel semua genre beserta jumlah film pada masing-masing genre. Sediakan form inline untuk **Add** dan **Edit** genre (validasi: wajib diisi, max 30 karakter, unik). Sediakan tombol **Delete** dengan validasi **tidak boleh menghapus genre jika masih digunakan oleh minimal 1 film**.

### 👤 Orang 3: Alur Rental & Manajemen Transaksi/User
* **`cart.php` (Member Only):** Tampilkan daftar film di `CartItems` milik user yang login (poster, judul, genre, sutradara, status stok). Sediakan tombol **Remove** per item dan tombol **Checkout**.
* **Proses Checkout:** Validasi bahwa **semua film di cart memiliki `stock > 0`**. Jika lolos, buat record baru di `Rentals` (`borrowDate = CURDATE()`, `dueDate = CURDATE() + 7 hari`, `status = 'Active'`), pindahkan item ke `RentalDetails`, kurangi `stock` masing-masing film sebanyak 1 di tabel `Films`, dan kosongkan `CartItems` user tersebut.
* **`my_rentals.php` (Member Only):** Tampilkan riwayat peminjaman user (`rental ID`, `borrowDate`, `dueDate`, `returnDate`, `status`, dan daftar judul film yang dipinjam).
* **`admin/manage_rentals.php` (Admin Only):** Tampilkan seluruh transaksi rental dari semua member (`rental ID`, `username`, `email`, daftar film, `borrowDate`, `dueDate`, `returnDate`, `status`). *(Opsional/Nilai Plus: Tambahkan tombol aksi "Mark as Returned" untuk mengubah status menjadi `Returned`, mengisi `returnDate`, dan mengembalikan `stock` film).*
* **`admin/manage_users.php` (Admin Only):** Tampilkan seluruh user (`username`, `email`, `gender`, `dateOfBirth`, `role`, `createdAt`) beserta tombol **Delete** untuk menghapus user (cegah admin menghapus dirinya sendiri di halaman ini).

### 👤 Orang 4: Manajemen Film, Data Seeding, & QA Final
* **`admin/manage_films.php` (Admin Only):** Tampilkan daftar semua film dalam tabel (poster thumbnail, title, genre, director, release year, stock) + tombol `+ Add New Film`, tombol `Edit`, dan tombol `Delete`. Tambahkan fitur **Search** (title/director) dan **Filter Genre**.
* **`admin/film_form.php` (Admin Only - Add & Edit Film):**
  * Validasi form: `Title` (wajib, 3–50 karakter), `Description` (wajib), `Director` (wajib, maks 50 karakter — *catatan: di dokumen tertulis "Minimum 50 characters" namun tipe kolom ERD `varchar(50)` dan placeholder UI tertulis "Max 50 characters", gunakan validasi `1–50 karakter` agar sesuai DB*), `Release Year` (wajib, angka, `<= tahun sekarang`), `Stock` (wajib, angka, `>= 0`), `Genre` (pilih dari list DB), `Image` (wajib saat Add, opsional saat Edit; format wajib `.jpg` atau `.png`, simpan ke `assets/images/films/`).
* **Seeding 18 Film Referensi:** Melengkapi database dengan 18 film referensi beserta gambar posternya:
  1. *Forrest Gump*
  2. *Get Out*
  3. *Hereditary*
  4. *Home Alone*
  5. *Inception*
  6. *Interstellar*
  7. *La La Land*
  8. *Mad Max* (Mad Max: Fury Road)
  9. *Parasite*
  10. *Pulp Fiction*
  11. *Spirited Away*
  12. *The Avenger* (The Avengers)
  13. *The Dark Knight*
  14. *The Budapest Hotel* (The Grand Budapest Hotel)
  15. *The Notebook*
  16. *The Shawshank Redemption*
  17. *The Silent of the Lambs* (The Silence of the Lambs)
  18. *Toy Story*
* **Final Integration & Testing:** Menggabungkan seluruh file dari Orang 1–4, mengekspor ulang `cinerent_db.sql` final (berisi 18 film + data testing), serta melakukan pengujian end-to-end untuk role **Guest**, **Member**, dan **Admin**.