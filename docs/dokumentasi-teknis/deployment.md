# Deployment Guide

Panduan ini memasang sistem di komputer Windows memakai Laragon. Sistem dapat dipasang
hanya dengan mengikuti halaman ini.

## Prasyarat
| Perangkat lunak | Versi minimal | Keterangan |
| --- | --- | --- |
| Laragon | Versi terbaru | Menyediakan Apache, PHP, dan MySQL |
| PHP | 8.1 | Ekstensi PDO MySQL harus aktif |
| MySQL atau MariaDB | 5.7 | Harus berjalan di port 3306 |
| Browser | Versi terbaru | Chrome, Edge, atau Firefox |

## Langkah Instalasi
1. Salin folder proyek ke `D:\laragon\www\student-task-management`.
2. Jalankan Laragon, lalu klik **Start All** agar Apache dan MySQL aktif.
3. Buka phpMyAdmin (atau HeidiSQL bawaan Laragon).
4. Impor berkas `database/student_task_management.sql`. Berkas ini membuat database
   `student_task_management`, keempat tabel, dan data contoh. Lakukan impor di tingkat server
   (tanpa memilih database lebih dulu).
5. Periksa `config/database.php`. Ubah nilainya jika konfigurasi MySQL kalian berbeda.
6. Buka `http://localhost/student-task-management` di browser.

!!! warning "Nama folder harus sama"
    Alamat dasar aplikasi diatur di `config/config.php` (`APP_BASE_URL = '/student-task-management'`).
    Jika nama folder diganti, ubah nilai itu juga, kalau tidak, tautan dan pengalihan halaman akan salah.

## Verifikasi Instalasi
1. Halaman login tampil dengan judul **Masuk ke akun Anda**.
2. Login dengan `admin@example.com` dan kata sandi `password`. Dashboard administrator harus tampil.
3. Logout, lalu login dengan `mahasiswa@example.com` dan kata sandi `password`. Dashboard mahasiswa
   harus tampil, berisi satu tugas contoh.

## Konfigurasi Penting
| Berkas | Nilai | Bawaan | Fungsi |
| --- | --- | --- | --- |
| `config/database.php` | `DB_HOST` | `127.0.0.1` | Alamat server database |
| `config/database.php` | `DB_PORT` | `3306` | Port MySQL |
| `config/database.php` | `DB_NAME` | `student_task_management` | Nama database |
| `config/database.php` | `DB_USER` | `root` | Pengguna database |
| `config/database.php` | `DB_PASSWORD` | kosong | Kata sandi database |
| `config/config.php` | `APP_BASE_URL` | `/student-task-management` | Alamat dasar aplikasi |

## Akun Contoh
| Peran | Email | Kata sandi |
| --- | --- | --- |
| Administrator | admin@example.com | password |
| Mahasiswa | mahasiswa@example.com | password |

Data contoh juga berisi satu mata kuliah (PW-101 Pemrograman Web), enam kategori
(Individu, Kelompok, Presentasi, Praktikum, Makalah, Proyek), dan satu tugas.
Semua data ini fiktif. Ganti kata sandi akun contoh sebelum sistem dipakai sungguhan.

## Memasang Ulang untuk Pengujian
Untuk menguji panduan ini tanpa menimpa instalasi yang ada, pasang di folder dan database baru:

1. Salin folder proyek ke folder baru, misalnya `D:\laragon\www\stm-uji`.
2. Ubah `APP_BASE_URL` di `config/config.php` menjadi `/stm-uji`.
3. Di berkas SQL, ganti nama database pada dua baris, yaitu `CREATE DATABASE IF NOT EXISTS ...`
   dan `USE ...`, misalnya menjadi `stm_uji`. Ubah juga `DB_NAME` di `config/database.php`.
4. Impor berkas SQL dan buka `http://localhost/stm-uji`.

Setelah selesai, hapus folder dan database uji tersebut.

Jika muncul masalah, lihat [FAQ dan Troubleshooting](../transfer-knowledge/faq-troubleshooting.md).
