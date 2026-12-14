# User Manual

Panduan ini menjelaskan cara memakai Student Task Management. Gambar yang dirujuk disimpan di
folder `docs/gambar/` dengan nama seperti `um-01-login.png`.

!!! info "Peran pengguna"
    Ada dua peran: **Mahasiswa** (mengelola mata kuliah, tugas, kalender, dan laporan) dan
    **Administrator** (mengelola akun pengguna). Bagian 1 sampai 8 untuk mahasiswa,
    bagian 9 untuk administrator.

## 1. Login dan Logout
**Pengguna:** Semua
**Tujuan:** Masuk ke sistem dan keluar dengan aman.

1. Buka `http://localhost/student-task-management`.
2. Isi **Email** dan **Kata Sandi**.

![Halaman login](../gambar/um-01-login.png)

3. Klik **Masuk**. Mahasiswa diarahkan ke dashboard mahasiswa, administrator ke dashboard administrator.
4. Untuk keluar, klik tombol **Keluar** di bilah atas halaman.

!!! failure "Jika gagal"
    Pesan "Email atau kata sandi salah." berarti email atau kata sandi keliru. Periksa kembali ejaannya.

## 2. Dashboard
**Pengguna:** Mahasiswa
**Tujuan:** Melihat ringkasan tugas sekilas.

1. Klik **Dashboard** di menu kiri.
2. Empat kartu menampilkan **Total Tugas**, **Belum Dikerjakan**, **Sedang Dikerjakan**, dan **Selesai**.
3. Bagian di bawahnya menampilkan **Progres Pengerjaan**, **Perlu Perhatian**, **Tugas Terbaru**,
   **Tugas Aktif**, dan **Ringkasan Mata Kuliah**.

![Dashboard mahasiswa](../gambar/um-02-dashboard.png)

## 3. Mengelola Mata Kuliah
**Pengguna:** Mahasiswa
**Tujuan:** Mendaftarkan mata kuliah agar bisa dipilih saat membuat tugas.

1. Klik **Mata Kuliah** di menu kiri, lalu klik **Tambah Mata Kuliah**.
2. Isi **Kode Mata Kuliah** dan **Nama Mata Kuliah** (wajib). **Nama Dosen**, **Semester**, dan **Deskripsi** boleh dikosongkan.

![Formulir mata kuliah](../gambar/um-03-tambah-matakuliah.png)

3. Klik **Simpan**. Pesan "Mata kuliah berhasil ditambahkan." akan muncul.
4. Untuk mengubah data, klik **Edit** pada baris mata kuliah. Untuk menghapus, klik **Hapus**, lalu setujui konfirmasi.

!!! failure "Jika gagal"
    Pesan "Mata kuliah tidak dapat dihapus karena masih digunakan oleh tugas." berarti masih ada tugas
    di mata kuliah itu. Hapus atau pindahkan tugasnya terlebih dahulu.

## 4. Mengelola Kategori
**Pengguna:** Mahasiswa
**Tujuan:** Mengelompokkan tugas, misalnya Individu, Kelompok, atau Praktikum.

1. Klik **Kategori** di menu kiri.
2. Isi **Nama Kategori**, lalu klik **Simpan**.
3. Untuk mengubah nama, klik **Edit** pada baris kategori, ubah namanya, lalu **Simpan**.

![Halaman kategori](../gambar/um-04-kategori.png)

!!! tip "Tips"
    Akun baru belum punya kategori. Buat minimal satu kategori dan satu mata kuliah sebelum menambah tugas.

## 5. Mengelola Tugas
**Pengguna:** Mahasiswa
**Tujuan:** Mencatat tugas beserta deadline, prioritas, dan statusnya.

### Menambah tugas
1. Klik **Tugas** di menu kiri, lalu klik **Tambah Tugas**.
2. Isi **Judul Tugas**, pilih **Mata Kuliah** dan **Kategori**, lalu isi **Tanggal Pemberian** dan **Deadline**.
3. Pilih **Prioritas** (Rendah, Sedang, Tinggi) dan **Status** (Belum Dikerjakan, Sedang Dikerjakan, Selesai).
   **Deskripsi** dan **Catatan Pengerjaan** boleh dikosongkan.

![Formulir tugas](../gambar/um-05-tambah-tugas.png)

4. Klik **Simpan**. Pesan "Tugas berhasil ditambahkan." akan muncul.

!!! failure "Jika gagal"
    - "Deadline tidak boleh sebelum tanggal pemberian tugas." berarti deadline harus sama dengan atau lebih akhir dari tanggal pemberian.
    - "Data pendukung belum tersedia" berarti belum ada mata kuliah atau kategori. Tambahkan keduanya terlebih dahulu.

### Mencari dan memfilter tugas
1. Di halaman **Tugas**, isi **Cari** dengan sebagian judul atau deskripsi.
2. Pilih **Mata Kuliah**, **Status**, atau **Prioritas**, dan atur **Urutkan** (Deadline terdekat atau Judul A-Z).
3. Klik **Filter**.

![Pencarian dan filter tugas](../gambar/um-06-filter-tugas.png)

### Mengubah status atau menghapus tugas
1. Klik **Edit** pada baris tugas, ubah **Status** (misalnya menjadi **Selesai**), lalu **Simpan**.
2. Untuk menghapus, klik **Hapus**, lalu setujui konfirmasi.

## 6. Kalender
**Pengguna:** Mahasiswa
**Tujuan:** Melihat deadline per tanggal.

1. Klik **Kalender** di menu kiri.
2. Deadline tampil pada tanggalnya. Gunakan tanda panah di sisi nama bulan untuk berpindah bulan.

![Kalender deadline](../gambar/um-07-kalender.png)

## 7. Laporan
**Pengguna:** Mahasiswa
**Tujuan:** Melihat rekap tugas dan mencetaknya.

1. Klik **Laporan** di menu kiri.
2. Halaman menampilkan **Total Tugas**, **Tugas Selesai**, **Belum Selesai**, dan **Terlambat**,
   serta **Progres Keseluruhan** dan tabel **Berdasarkan Mata Kuliah**.
3. Klik **Cetak Laporan** untuk membuka dialog cetak browser.

![Halaman laporan](../gambar/um-08-laporan.png)

## 8. Pengaturan Profil
**Pengguna:** Semua
**Tujuan:** Mengubah nama, email, atau kata sandi.

1. Klik **Pengaturan** di menu kiri.
2. Ubah **Nama** atau **Email**. Isi **Kata Sandi Baru** hanya jika ingin menggantinya (minimal 6 karakter).
   Kosongkan jika tidak ingin mengubah kata sandi.
3. Klik **Simpan Profil**.

![Halaman pengaturan](../gambar/um-09-pengaturan.png)

## 9. Panduan Administrator
**Pengguna:** Administrator
**Tujuan:** Mengelola akun pengguna.

1. Login sebagai administrator. **Dashboard** menampilkan jumlah **Pengguna**, **Mahasiswa**, **Mata Kuliah**, dan **Tugas**.
2. Klik **Pengguna** di menu kiri untuk melihat daftar akun (Nama, Email, Role, Dibuat).
3. Klik **Tambah Pengguna**, isi **Nama**, **Email**, **Role** (Mahasiswa atau Administrator), dan **Kata Sandi** (minimal 6 karakter), lalu **Simpan**.
4. Untuk mengubah akun, klik **Edit**. Kolom kata sandi boleh dikosongkan jika tidak ingin mengubahnya.
5. Untuk menghapus akun, klik **Hapus**, lalu setujui konfirmasi.

![Daftar pengguna](../gambar/um-10-pengguna.png)

!!! failure "Jika gagal"
    Akun yang sedang dipakai login tidak dapat dihapus. Pesannya "Akun yang sedang login tidak dapat dihapus."
