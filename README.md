# CineRent — Online DVD/Blu-ray Rental Platform

Proyek Akhir Kelompok (4 Orang) — *COSC6050 Programming for Business*.

## Tech Stack
* **Environment:** XAMPP 8.2.12 (PHP 8.2+, Apache, MySQL/MariaDB)
* **Backend:** PHP Native (tanpa framework eksternal)
* **Frontend:** HTML, CSS, JavaScript

## Struktur Proyek
* `cinerent/` — Root aplikasi web PHP
  * `assets/css/` — Stylesheet global Dark Mode
  * `assets/images/films/` — Penyimpanan poster film (`.jpg`/`.png`)
  * `config/` — Koneksi database & auth middleware
  * `includes/` — Komponen global (`header.php`, `footer.php`)
  * `actions/` — Handler form POST / aksi CRUD
  * `admin/` — Halaman khusus role Admin
* `cinerent_project_knowledge_base.md` — Spesifikasi teknis, skema DB, dan pembagian tugas tim
* `O272-COSC6050-HW02-00.docx.md` — Dokumen panduan soal proyek

## Cara Menjalankan (XAMPP)
1. Clone repository ini ke dalam folder `htdocs/` (atau arahkan Apache `DocumentRoot` ke folder `cinerent/`).
2. Import `cinerent/cinerent_db.sql` ke MySQL/phpMyAdmin (akan dibuat pada Step 2).
3. Nyalakan modul **Apache** dan **MySQL** di XAMPP Control Panel.
4. Akses melalui browser di `http://localhost/cinerent/`.
