# Arsitektur dan Kebutuhan Sistem

## Gambaran Arsitektur
Student Task Management adalah aplikasi web dengan arsitektur client-server sederhana.
Browser mengirim permintaan ke Apache, PHP Native memproses permintaan itu, lalu PHP membaca
dan menulis data ke MySQL lewat PDO. Sistem **tidak menyediakan API**. Semua interaksi
berlangsung lewat halaman PHP dan formulir HTTP.

```mermaid
flowchart LR
    A[Pengguna / Browser] --> B[Apache Laragon]
    B --> C[Halaman PHP Native]
    C --> D[(MySQL: student_task_management)]
    C --> E[includes: auth, csrf, helpers]
```

## Struktur Folder
| Folder atau berkas | Fungsi |
| --- | --- |
| `index.php`, `login.php`, `logout.php`, `profile.php` | Pintu masuk, autentikasi, dan pengaturan profil |
| `admin/` | Dashboard administrator dan pengelolaan pengguna (`users/`) |
| `mahasiswa/` | Dashboard, mata kuliah, kategori, tugas, kalender, dan laporan |
| `includes/` | Komponen bersama: autentikasi, CSRF, fungsi bantu, dan tata letak (header, sidebar, topbar, footer) |
| `config/` | `config.php` (nama aplikasi dan alamat dasar) dan `database.php` (koneksi database) |
| `database/` | `student_task_management.sql` (struktur tabel dan data contoh) |
| `assets/` | Berkas CSS dan JavaScript |

## Komponen Sistem
| Komponen | Fungsi | Teknologi |
| --- | --- | --- |
| Antarmuka | Tampilan halaman dan formulir | HTML, CSS, JavaScript |
| Logika aplikasi | Validasi, pengelolaan session, dan aturan peran | PHP 8.1+ (PHP Native) |
| Akses data | Koneksi dan query database | PDO MySQL, prepared statement |
| Database | Penyimpanan pengguna, mata kuliah, kategori, dan tugas | MySQL 5.7+ atau MariaDB |

## Kebutuhan Fungsional
| Kode | Kebutuhan | Pengguna |
| --- | --- | --- |
| KF-01 | Sistem dapat memproses login dan logout dengan session | Semua |
| KF-02 | Sistem membatasi akses halaman berdasarkan peran | Semua |
| KF-03 | Sistem menampilkan dashboard statistik | Mahasiswa, Administrator |
| KF-04 | Sistem mengelola data mata kuliah (tambah, ubah, hapus) | Mahasiswa |
| KF-05 | Sistem mengelola kategori tugas (tambah, ubah, hapus) | Mahasiswa |
| KF-06 | Sistem mengelola tugas (tambah, ubah, hapus) lengkap dengan prioritas, status, dan catatan | Mahasiswa |
| KF-07 | Sistem mendukung pencarian, filter (mata kuliah, status, prioritas), dan pengurutan tugas | Mahasiswa |
| KF-08 | Sistem menampilkan kalender deadline bulanan | Mahasiswa |
| KF-09 | Sistem menampilkan laporan tugas yang dapat dicetak | Mahasiswa |
| KF-10 | Sistem mengelola akun pengguna (tambah, ubah, hapus) | Administrator |
| KF-11 | Sistem memungkinkan pengguna mengubah profil dan kata sandi | Semua |

## Kebutuhan Non-Fungsional
| Kode | Aspek | Kebutuhan |
| --- | --- | --- |
| KNF-01 | Keamanan | Kata sandi disimpan dengan `password_hash()` dan diverifikasi dengan `password_verify()` |
| KNF-02 | Keamanan | Semua query memakai PDO prepared statement |
| KNF-03 | Keamanan | Formulir yang mengubah data dilindungi token CSRF |
| KNF-04 | Keamanan | Cookie session bersifat HTTP-only dan mode session ketat aktif |
| KNF-05 | Privasi data | Query data mahasiswa difilter berdasarkan `user_id`, sehingga pengguna tidak dapat mengubah data milik pengguna lain |
| KNF-06 | Integritas data | Mata kuliah atau kategori yang masih dipakai tugas tidak dapat dihapus |
| KNF-07 | Kompatibilitas | Berjalan di PHP 8.1+, MySQL 5.7+ atau MariaDB, dan browser modern |

## Struktur Database
Database bernama `student_task_management` berisi empat tabel.

```mermaid
erDiagram
    users ||--o{ courses : memiliki
    users ||--o{ categories : memiliki
    users ||--o{ tasks : memiliki
    courses ||--o{ tasks : "dipakai oleh"
    categories ||--o{ tasks : "dipakai oleh"
    users {
        int id PK
        varchar name
        varchar email UK
        varchar password
        enum role
    }
    courses {
        int id PK
        int user_id FK
        varchar code
        varchar name
        varchar lecturer_name
        varchar semester
    }
    categories {
        int id PK
        int user_id FK
        varchar name
    }
    tasks {
        int id PK
        int user_id FK
        int course_id FK
        int category_id FK
        varchar title
        date assigned_date
        datetime deadline
        enum priority
        enum status
    }
```

| Tabel | Kolom penting | Aturan |
| --- | --- | --- |
| `users` | `role` bernilai `admin` atau `student`; `email` unik | Menghapus pengguna ikut menghapus datanya (CASCADE) |
| `courses` | `code` unik per pengguna | Tidak dapat dihapus jika masih dipakai tugas (RESTRICT) |
| `categories` | `name` unik per pengguna | Tidak dapat dihapus jika masih dipakai tugas (RESTRICT) |
| `tasks` | `priority`: rendah, sedang, tinggi. `status`: belum_dikerjakan, sedang_dikerjakan, selesai | Deadline tidak boleh sebelum tanggal pemberian tugas (divalidasi di aplikasi) |
