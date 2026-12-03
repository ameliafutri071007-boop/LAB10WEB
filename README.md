# Lab10Web — Praktikum 10 PHP OOP dan Framework Modular

Repository ini berisi dokumentasi Praktikum 10 Pemrograman Web dengan materi **PHP Object-Oriented Programming (OOP)** dan kerangka aplikasi modular.

## Deskripsi
Praktikum membahas class dan object, property, method, constructor, visibility, class library `Form` dan `Database`, integrasi form dengan database, struktur direktori modular, template, front controller, routing, `.htaccess`, serta penanganan halaman 404.

Pengerjaan mengikuti urutan dan istilah pada Modul Praktikum 10. Project lokal dikerjakan menggunakan **XAMPP** dan **Visual Studio Code** pada Windows.

## Tujuan
1. Memahami hubungan class, object, property, method, constructor, dan visibility.
2. Membuat class dan object dengan operator `new`.
3. Membuat class library yang dapat digunakan kembali.
4. Menghasilkan field form text, password, textarea, select, radio, dan checkbox.
5. Mengelola koneksi dan operasi database menggunakan class `Database`.
6. Menyusun aplikasi dengan direktori `class`, `module`, `template`, dan konfigurasi.
7. Menerapkan front controller, routing, halaman 404, serta URL rewrite.

## Kebutuhan
- Windows
- XAMPP (Apache dan MySQL)
- PHP
- MySQL/MariaDB
- Visual Studio Code
- Browser

## Instalasi dan Menjalankan Project
1. Salin folder project ke `C:\xampp\htdocs\lab10_php_oop`.
2. Jalankan Apache dan MySQL melalui XAMPP Control Panel.
3. Buka folder `lab10_php_oop` menggunakan Visual Studio Code.
4. Buat/siapkan database sesuai konfigurasi pada `config.php` dan skema tabel yang digunakan project.
5. Pastikan nama database, tabel, dan kolom pada konfigurasi serta query sesuai dengan database lokal.
6. Pastikan Apache mengizinkan `.htaccess` (`AllowOverride All`) dan modul `mod_rewrite` aktif.
7. Buka `http://localhost/lab10_php_oop/` melalui browser.

> Sesuaikan konfigurasi database lokal sebelum menjalankan fitur yang memerlukan database. Jangan memasukkan password atau kredensial database produksi ke repository publik.

## Struktur Direktori
Struktur inti yang digunakan pada modul:

```text
lab10_php_oop/
├── .htaccess
├── config.php
├── index.php
├── class/
│   ├── Database.php
│   └── Form.php
├── module/
│   └── artikel/
│       ├── index.php
│       ├── tambah.php
│       └── ubah.php
└── template/
    ├── header.php
    ├── sidebar.php
    └── footer.php
```

File latihan awal seperti `mobil.php` dan `mahasiswa.php` dapat tetap disimpan di root project sesuai tahapan praktikum.

## Daftar Route
Route berikut mengikuti contoh whitelist pada modul:
- `/lab10_php_oop/artikel/index` — halaman daftar artikel.
- `/lab10_php_oop/artikel/tambah` — halaman tambah artikel.
- `/lab10_php_oop/artikel/ubah` — halaman ubah artikel.
- `/lab10_php_oop/admin/rahasia` — route tidak terdaftar; diharapkan menampilkan HTTP 404.

Route yang benar-benar tersedia bergantung pada file modul dan daftar `$routes` di `index.php`.

## Langkah Pengujian
1. Jalankan `mobil.php`; periksa informasi mobil pertama dan kedua serta perubahan warna mobil pertama.
    ![gambar](SS/hasil1.png)
3. Jalankan `mahasiswa.php`; periksa tiga object mahasiswa dan perubahan program studi pada object yang dipilih.
    ![gambar](SS/hasil3.png)
5. Jalankan halaman penggunaan `Form`; uji field text, email, password, radio, select, checkbox, dan textarea sesuai implementasi.
   ![gambar](SS/hasil4.png)
7. Uji koneksi database dan pastikan pesan koneksi berhasil muncul.
   ![gambar](SS/hasil8.png)
9. Uji operasi CRUD pada aplikasi yang diintegrasikan: tambah, tampil, ubah, dan hapus data.
    ![gambar](SS/hasil6.png)
11. Akses route artikel/index dan artikel/tambah.
    ![gambar2](SS/hasil11.png)
12. Uji route artikel/ubah sesuai implementasi.
    ![gambar](SS/hasil12.png)
14. Akses route yang tidak terdaftar `/admin/rahasia`; aplikasi seharusnya menampilkan halaman 404.
    ![gambar](SS/hasil17.png)


## Penempatan Screenshot
Simpan bukti praktikum pada folder `Screenshot/`. Daftar screenshot yang disarankan tersedia pada `Screenshot/README.md`. Tempelkan screenshot asli hasil pengerjaan sendiri; jangan menggunakan gambar contoh sebagai bukti hasil.

## Kendala dan Solusi
| Kendala | Pemeriksaan/solusi |
|---|---|
| Class not found | Periksa `require_once`, nama file, dan path; gunakan `__DIR__`. |
| Cannot redeclare class | Gunakan `require_once` agar class tidak dimuat berulang. |
| Koneksi database gagal | Pastikan MySQL aktif dan konfigurasi `config.php` sesuai. |
| Unknown table/column | Cocokkan nama database, tabel, kolom, dan query. |
| Data tidak tersimpan | Periksa request POST, validasi, hasil query, dan error log. |
| Route menghasilkan 404 | Pastikan route terdaftar pada whitelist dan nama file modul benar. |
| `.htaccess` tidak bekerja | Periksa `mod_rewrite`, `AllowOverride`, dan `RewriteBase`. |
| CSS tidak tampil | Periksa path file CSS pada browser. |

## Catatan Keamanan
- Validasi input dilakukan di sisi server.
- Output yang ditampilkan kembali ke HTML perlu di-escape menggunakan `htmlspecialchars`.
- Operasi yang menerima input sebaiknya menggunakan prepared statement untuk mengurangi risiko SQL injection.
- Router menggunakan whitelist route; jangan membentuk path file langsung dari input URL tanpa validasi.
- Jangan mengunggah kredensial database produksi.

## Laporan
Dokumen lengkap tersedia pada **`Laporan_Praktikum_10_PHP_OOP.docx`**. Dokumen berisi pendahuluan, alat dan bahan, langkah praktikum, penjelasan, pembahasan, jawaban 14 pertanyaan pemahaman, hasil pengujian, kendala, kesimpulan, serta penanda tempat screenshot.

## Pengumpulan
1. Lengkapi identitas pada dokumen Word.
2. Tempelkan screenshot asli pada bagian yang telah disediakan.
3. Sesuaikan hasil pengujian dan kendala dengan hasil nyata di komputer.
4. Buat repository GitHub bernama `Lab10Web`.
5. Unggah README, laporan, dan file project praktikum yang diperlukan.
6. Lakukan commit hasil pekerjaan.
7. Salin URL repository untuk dikirim melalui e-learning eCampus.

## kesimpulan 
Berdasarkan praktikum PHP Object-Oriented Programming (OOP), dapat disimpulkan bahwa OOP merupakan konsep pemrograman yang menggunakan class dan object untuk membuat program lebih terstruktur, rapi, dan mudah dikembangkan.
Melalui praktikum ini, saya mempelajari penggunaan class, object, property, method, constructor, visibility, encapsulation, inheritance, dan polymorphism. Saya juga memahami bagaimana menerapkan konsep pewarisan, melindungi data menggunakan private, serta mengakses dan mengubah data melalui getter dan setter.
Dengan adanya praktikum ini, saya menjadi lebih memahami cara kerja pemrograman berbasis objek dalam PHP dan mengetahui manfaat penerapannya dalam pembuatan aplikasi web agar kode program lebih mudah dikelola, digunakan kembali, dan dikembangkan.
