# Dokumentasi Sistem Student Task Management

## Tentang Sistem
Student Task Management adalah aplikasi web untuk mencatat, memantau, dan melaporkan tugas perkuliahan.
Sistem ini digunakan oleh **mahasiswa** untuk mengelola mata kuliah dan tugas beserta deadline-nya,
dan oleh **administrator** untuk mengelola akun pengguna.

## Teknologi
| Komponen | Teknologi |
| --- | --- |
| Bahasa pemrograman | PHP 8.1 atau lebih baru (PHP Native) |
| Framework | Tidak memakai framework |
| Database | MySQL 5.7+ atau MariaDB, diakses lewat PDO |
| Antarmuka | HTML, CSS, dan JavaScript |
| Lingkungan lokal | Laragon (Apache, PHP, MySQL) |

## Fitur Utama
- Login, logout, dan pembatasan akses berdasarkan peran (Administrator dan Mahasiswa).
- Dashboard statistik untuk mahasiswa dan administrator.
- Pengelolaan mata kuliah, kategori tugas, dan tugas.
- Pencarian, filter, dan pengurutan daftar tugas.
- Kalender deadline bulanan.
- Laporan tugas yang dapat dicetak dari browser.
- Pengelolaan pengguna oleh administrator.
- Pengaturan profil dan kata sandi.

## Isi Portal
- **Dokumentasi Teknis**: arsitektur, panduan instalasi, dan hasil pengujian, untuk pengembang dan tim TI.
- **Pelatihan Pengguna**: user manual, video, skenario, dan evaluasi pelatihan, untuk pengguna akhir.
- **Transfer Knowledge**: serah terima, FAQ, dan pemeliharaan, untuk tim pengelola yang menerima sistem.

!!! note "Akun contoh"
    Sistem menyertakan dua akun contoh untuk pengujian (data fiktif):
    `admin@example.com` (Administrator) dan `mahasiswa@example.com` (Mahasiswa).
    Panduan lengkapnya ada di [Deployment Guide](dokumentasi-teknis/deployment.md).

## Tim Penyusun
Kelompok 6, mata kuliah Testing dan Implementasi Sistem.
