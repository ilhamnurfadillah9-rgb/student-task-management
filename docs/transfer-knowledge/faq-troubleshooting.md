# FAQ dan Troubleshooting

!!! note "Sumber isi halaman ini"
    Masalah 1 sampai 6 berasal dari README sistem dan perilaku program. Tambahkan masalah nyata
    yang kalian temui saat instalasi dan simulasi pelatihan di bagian "Masalah dari Praktik Kelompok".

## Masalah Instalasi

??? question "Tidak dapat terhubung ke database"
    **Penyebab:** MySQL belum berjalan, atau nilai di `config/database.php` tidak sesuai.

    **Solusi:** pastikan MySQL aktif di Laragon (klik **Start All**), lalu cocokkan `DB_HOST`, `DB_PORT`,
    `DB_NAME`, `DB_USER`, dan `DB_PASSWORD` dengan konfigurasi MySQL Laragon.

??? question "Login gagal dengan akun contoh"
    **Penyebab:** berkas SQL belum diimpor, email salah ketik, atau kata sandi keliru.

    **Solusi:** impor `database/student_task_management.sql`. Kata sandi akun contoh adalah `password`.

??? question "Tautan atau pengalihan halaman menuju alamat yang salah"
    **Kemungkinan penyebab:** nama folder proyek tidak sama dengan `APP_BASE_URL` di `config/config.php`.

    **Solusi:** samakan keduanya. Jika folder bernama `student-task-management`, nilainya `/student-task-management`.

## Masalah Penggunaan

??? question "Permintaan ditolak setelah menekan Simpan"
    **Penyebab:** token CSRF pada halaman sudah kedaluwarsa.

    **Solusi:** muat ulang halaman agar token diperbarui, lalu ulangi pengisian formulir.

??? question "Mata kuliah atau kategori tidak dapat dihapus"
    **Penyebab:** masih ada tugas yang memakai data tersebut.

    **Solusi:** hapus atau pindahkan tugas yang terkait terlebih dahulu, lalu hapus mata kuliah atau kategorinya.

??? question "Tidak bisa menambah tugas: 'Data pendukung belum tersedia'"
    **Penyebab:** akun belum punya mata kuliah atau kategori. Kategori bawaan hanya ada pada akun contoh,
    bukan pada akun baru.

    **Solusi:** tambahkan minimal satu mata kuliah dan satu kategori, lalu tambah tugasnya.

??? question "Muncul pesan 'Anda tidak memiliki akses ke halaman ini.'"
    **Penyebab:** halaman itu hanya untuk peran lain, misalnya mahasiswa membuka halaman administrator.

    **Solusi:** login dengan akun yang berperan sesuai.

## Masalah dari Praktik Kelompok
[isi: masalah nyata dari catatan instalasi dan simulasi, masing-masing dengan penyebab dan solusi]

## Glosarium
| Istilah | Arti |
| --- | --- |
| CSRF | Serangan yang memaksa pengguna mengirim permintaan tanpa sadar. Sistem menangkalnya dengan token pada formulir |
| PDO | Cara PHP mengakses database dengan aman memakai prepared statement |
| Session | Data sementara yang menandai pengguna sudah login |
| Role | Peran pengguna: Administrator atau Mahasiswa |
| Deadline | Batas waktu pengumpulan tugas |
