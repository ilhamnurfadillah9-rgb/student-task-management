# Hasil Testing

## 1. Pengujian Black Box
Kolom **Hasil diharapkan** disusun dari perilaku sistem pada kode program. Kolom **Hasil aktual**
dan **Status** diisi setelah setiap kasus dijalankan langsung di sistem. Isi apa adanya,
termasuk jika hasilnya tidak sesuai harapan.

### Autentikasi dan akses
| ID | Skenario | Langkah | Hasil diharapkan | Hasil aktual | Status |
| --- | --- | --- | --- | --- | --- |
| TC-01 | Login administrator | Isi `admin@example.com` dan `password`, klik **Masuk** | Dashboard administrator tampil | [isi] | [isi] |
| TC-02 | Login mahasiswa | Isi `mahasiswa@example.com` dan `password`, klik **Masuk** | Dashboard mahasiswa tampil | [isi] | [isi] |
| TC-03 | Kata sandi salah | Isi email benar dan kata sandi salah, klik **Masuk** | Pesan "Email atau kata sandi salah." | [isi] | [isi] |
| TC-04 | Kolom kosong | Kosongkan email dan kata sandi, klik **Masuk** | Login ditolak. Pesan berasal dari sistem ("Email dan kata sandi wajib diisi.") atau dari browser | [isi] | [isi] |
| TC-05 | Logout | Klik **Keluar**, lalu buka kembali alamat dashboard | Kembali ke halaman login | [isi] | [isi] |
| TC-06 | Batas peran | Login sebagai mahasiswa, buka `/admin/dashboard.php` | Akses ditolak (HTTP 403) | [isi] | [isi] |

### Mata kuliah dan kategori
| ID | Skenario | Langkah | Hasil diharapkan | Hasil aktual | Status |
| --- | --- | --- | --- | --- | --- |
| TC-07 | Tambah mata kuliah | **Mata Kuliah**, **Tambah Mata Kuliah**, isi kode dan nama, **Simpan** | Pesan "Mata kuliah berhasil ditambahkan." | [isi] | [isi] |
| TC-08 | Mata kuliah tanpa nama | Kosongkan kode atau nama, **Simpan** | Data tidak tersimpan, ada pesan wajib diisi | [isi] | [isi] |
| TC-09 | Hapus mata kuliah terpakai | Hapus mata kuliah yang dipakai sebuah tugas | Pesan "Mata kuliah tidak dapat dihapus karena masih digunakan oleh tugas." | [isi] | [isi] |
| TC-10 | Tambah kategori | **Kategori**, isi nama, **Simpan** | Pesan "Kategori berhasil ditambahkan." | [isi] | [isi] |
| TC-11 | Kategori kosong | Kosongkan nama kategori, **Simpan** | Data tidak tersimpan, ada pesan wajib diisi | [isi] | [isi] |
| TC-12 | Hapus kategori terpakai | Hapus kategori yang dipakai sebuah tugas | Pesan "Kategori tidak dapat dihapus karena masih digunakan oleh tugas." | [isi] | [isi] |

### Tugas
| ID | Skenario | Langkah | Hasil diharapkan | Hasil aktual | Status |
| --- | --- | --- | --- | --- | --- |
| TC-13 | Tambah tugas valid | **Tugas**, **Tambah Tugas**, lengkapi semua kolom wajib, **Simpan** | Pesan "Tugas berhasil ditambahkan." dan tugas muncul di daftar | [isi] | [isi] |
| TC-14 | Deadline sebelum tanggal pemberian | Isi deadline lebih awal dari tanggal pemberian, **Simpan** | Pesan "Deadline tidak boleh sebelum tanggal pemberian tugas." | [isi] | [isi] |
| TC-15 | Ubah status tugas | **Edit** pada sebuah tugas, ubah status menjadi **Selesai**, **Simpan** | Pesan "Tugas berhasil diperbarui." dan status di daftar berubah | [isi] | [isi] |
| TC-16 | Cari tugas | Isi kolom **Cari** dengan sebagian judul, klik **Filter** | Hanya tugas yang cocok yang tampil | [isi] | [isi] |
| TC-17 | Filter status | Pilih status tertentu, klik **Filter** | Hanya tugas berstatus itu yang tampil | [isi] | [isi] |
| TC-18 | Hapus tugas | Klik **Hapus**, setujui konfirmasi | Pesan "Tugas berhasil dihapus." | [isi] | [isi] |
| TC-19 | Data milik pengguna lain | Buka `/mahasiswa/tasks/form.php?id=` dengan ID tugas milik akun lain | Data tidak dapat dibuka (HTTP 404) | [isi] | [isi] |

### Kalender, laporan, dan profil
| ID | Skenario | Langkah | Hasil diharapkan | Hasil aktual | Status |
| --- | --- | --- | --- | --- | --- |
| TC-20 | Kalender | Buka **Kalender**, klik tanda panah bulan | Kalender berpindah bulan dan deadline tampil di tanggalnya | [isi] | [isi] |
| TC-21 | Laporan | Buka **Laporan** | Angka Total, Selesai, Belum Selesai, dan Terlambat sesuai data tugas | [isi] | [isi] |
| TC-22 | Cetak laporan | Klik **Cetak Laporan** | Dialog cetak browser terbuka | [isi] | [isi] |
| TC-23 | Ubah profil | **Pengaturan**, ubah nama, **Simpan Profil** | Pesan "Profil berhasil diperbarui." | [isi] | [isi] |
| TC-24 | Kata sandi baru terlalu pendek | Isi **Kata Sandi Baru** kurang dari 6 karakter | Pesan "Kata sandi baru minimal 6 karakter." | [isi] | [isi] |

### Administrator
| ID | Skenario | Langkah | Hasil diharapkan | Hasil aktual | Status |
| --- | --- | --- | --- | --- | --- |
| TC-25 | Tambah pengguna | **Pengguna**, **Tambah Pengguna**, isi data valid, **Simpan** | Pesan "Pengguna berhasil ditambahkan." | [isi] | [isi] |
| TC-26 | Kata sandi pengguna terlalu pendek | Isi kata sandi kurang dari 6 karakter saat menambah pengguna | Pesan "Kata sandi minimal 6 karakter." | [isi] | [isi] |
| TC-27 | Hapus akun sendiri | Hapus akun administrator yang sedang login | Pesan "Akun yang sedang login tidak dapat dihapus." | [isi] | [isi] |

**Ringkasan:** [jumlah] kasus dijalankan, [jumlah] lulus, [jumlah] gagal.

!!! tip "Jika ada kasus yang gagal"
    Catat gejalanya di tabel dan jelaskan penyebab serta tindak lanjutnya di bawah tabel.
    Hasil yang jujur beserta analisisnya lebih bernilai daripada tabel yang lulus semua.

## 2. User Acceptance Test (UAT)
UAT dilakukan oleh peserta simulasi setelah mereka mencoba sistem (lihat
[Skenario Pelatihan](../pelatihan/skenario-pelatihan.md)).

**Kuesioner:** [jumlah] pernyataan berskala 1 (sangat tidak setuju) sampai 5 (sangat setuju),
misalnya "Sistem mudah digunakan untuk mencatat tugas".

**Rumus:**

```
Persentase penerimaan = total skor seluruh responden
                        / (skor maksimal x jumlah pernyataan x jumlah responden) x 100%
```

**Batas penerimaan:** minimal [70]%, dengan alasan [isi].

| Pernyataan | Rata-rata skor (1-5) |
| --- | --- |
| [isi] | [isi] |

**Hasil:** persentase penerimaan [isi]%, sehingga sistem dinyatakan [diterima / belum diterima].
