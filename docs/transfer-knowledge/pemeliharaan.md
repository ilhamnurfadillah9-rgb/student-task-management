# Pemeliharaan Sistem

## Tanggung Jawab
| Kegiatan | Penanggung jawab | Frekuensi |
| --- | --- | --- |
| Pencadangan database | [Admin TI] | [Setiap minggu] |
| Pemeriksaan akun pengguna yang tidak terpakai | [Administrator sistem] | [Setiap bulan] |
| Pembaruan dokumentasi | [Admin TI] | Setiap ada perubahan fitur |

## Prosedur Pencadangan Database
1. Jalankan Laragon, lalu buka phpMyAdmin.
2. Pilih database `student_task_management`, lalu buka tab **Export**.
3. Pilih metode **Quick** dan format **SQL**, lalu klik **Export**.
4. Simpan berkas dengan nama `backup-YYYY-MM-DD.sql` di [lokasi penyimpanan] dan simpan salinannya di tempat lain.

Salin juga folder proyek `student-task-management` jika ada perubahan pada kode atau konfigurasi.

## Prosedur Pemulihan
1. Pastikan database `student_task_management` sudah ada. Jika belum, buat database kosong dengan nama itu
   (collation `utf8mb4_unicode_ci`).
2. Pilih database tersebut di phpMyAdmin, lalu buka tab **Import**.
3. Pilih berkas cadangan, lalu klik **Import**.
4. Buka sistem dan login untuk memastikan data kembali.

## Pengamanan Sebelum Dipakai Sungguhan
Pengaturan bawaan sistem cocok untuk pengembangan dan pengujian lokal. Sebelum dipakai di lingkungan
sebenarnya:

- Ganti kata sandi akun contoh `admin@example.com` dan `mahasiswa@example.com`, atau hapus akun itu.
- Buat pengguna database khusus dengan kata sandi, jangan memakai `root` tanpa kata sandi (nilai bawaan di `config/database.php`).
- Pasang HTTPS. Cookie session pada `includes/auth.php` memakai `secure => false`, jadi ubah menjadi `true` setelah HTTPS aktif.

## Cara Memperbarui Dokumentasi Ini
1. Jalankan `git pull` di folder portal dokumentasi untuk mengambil versi terbaru.
2. Ubah berkas Markdown di folder `docs/`.
3. Periksa hasilnya dengan `mkdocs serve`.
4. Jalankan `git add .`, `git commit -m "..."`, dan `git push`.
5. Jalankan `mkdocs gh-deploy` agar situs publik ikut diperbarui.

## Eskalasi Masalah
Jika masalah tidak ada di [FAQ](faq-troubleshooting.md), hubungi [nama dan kontak pengembang] dengan menyertakan
tangkapan layar pesan kesalahan dan langkah yang dilakukan sebelum kesalahan muncul.
