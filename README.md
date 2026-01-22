# my-project
I'm Newbie. Here I just document my learning outcomes while working. Just Native PHP User, iziinnn.

# 🛡️ Integrated QC System - Multi-Plant Dashboard

[![PHP Version](https://img.shields.io/badge/php-%3E%3D8.2-777bb4.svg?style=flat-square&logo=php)](https://www.php.net/)
[![Database](https://img.shields.io/badge/SQL%20Server-2019+-red.svg?style=flat-square&logo=microsoft-sql-server)](https://www.microsoft.com/en-us/sql-server/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-v5.3-563d7c.svg?style=flat-square&logo=bootstrap)](https://getbootstrap.com/)

Sistem monitoring Quality Control (QC) berbasis web yang dirancang untuk mengelola dan memantau data **Kakotora (Claim)** secara real-time dari dua lokasi pabrik yang berbeda (Plant 1 & Plant 2). Aplikasi ini dibangun menggunakan **PHP Native** dengan fokus pada efisiensi koneksi database terpusat.

## 🌟 Fitur Utama
* **Dynamic Multi-Plant Connection**: Berpindah server database (SQL Server) secara instan berdasarkan session tanpa perlu login ulang.
* **Modular Architecture**: Menggunakan struktur file yang rapi (Centralized Config & Includes) untuk mempermudah maintenance.
* **Secure Authentication**: Sistem login yang aman dengan enkripsi koneksi database menggunakan driver ODBC terbaru.
* **Responsive Dashboard**: Tampilan modern menggunakan Bootstrap 5 yang adaptif di berbagai perangkat.

## 🛠️ Tech Stack
* **Backend**: PHP 8.2 (Native)
* **Database**: Microsoft SQL Server
* **Frontend**: Bootstrap 5, Bootstrap Icons, jQuery
* **Driver**: SQLSRV & ODBC Driver 18 for SQL Server

## 📂 Struktur Proyek
```text
/qc
├── /config
│   └── database_master.php  # Konfigurasi koneksi SQL Server terpusat
├── /includes
│   └── sidebar.php          # Navigasi sidebar modular
├── /pages
│   ├── home_stats.php       # Tampilan dashboard statistik
│   └── page_kakotora.php    # Modul pengolah data Kakotora
├── index.php                # Kontroler utama aplikasi
└── login.php                # Autentikasi user & seleksi plant

## 🚀 Instalasi Lokal
* **Clone Repository:**
git clone [https://github.com/username/qc-system.git](https://github.com/username/qc-system.git)

* **Konfigurasi Database:** Buka config/database_master.php dan sesuaikan IP Server serta Nama Database dengan lingkungan kamu.
PHP
$config = [
    'p1' => ['host' => '192.168.0.4', 'db' => 'msData'],
    'p2' => ['host' => '192.168.0.9', 'db' => 'msdata']
];

* **Jalankan di XAMPP:* Pastikan ekstensi php_sqlsrv sudah aktif di php.ini kamu.

* **Akses:** Buka http://localhost/qc di browser kamu.

## 💡 Highlight Kode: Centralized Connection
Saya mengimplementasikan fungsi query tunggal q() untuk menyederhanakan penulisan query di seluruh aplikasi:

PHP
// Cukup panggil fungsi ini di halaman manapun
$data = q("SELECT * FROM table_name WHERE id = ?", [$id]);

Developed with ❤️ by Adib Fauza
