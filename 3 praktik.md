# Database & SQL — Tahap 3

# Praktik DBMS MySQL dari Nol

> “Pada tahap pertama kita memahami cara berpikir database.
> Sekarang kita mulai menggunakan database nyata seperti yang dipakai aplikasi modern.”

Di tahap ini kita mulai praktik langsung menggunakan:

# MySQL

MySQL adalah salah satu DBMS paling populer di dunia.

Digunakan oleh:

* website
* aplikasi mobile
* marketplace
* sistem perusahaan
* backend modern

---

# Tujuan Pembelajaran

Setelah mempelajari materi ini,
Anda mampu:

* memahami apa itu DBMS
* menginstall MySQL
* menjalankan MySQL
* membuat database
* membuat tabel
* menjalankan SQL langsung
* memahami relasi sederhana
* melakukan CRUD
* memahami alur kerja database nyata

---

# 1. Apa Itu DBMS

Sebelum praktik,
kita perlu memahami satu hal penting.

SQL bukan database.

SQL adalah bahasa.

Sedangkan software yang menjalankan database disebut:

# DBMS

(Database Management System)

DBMS adalah aplikasi untuk:

* membuat database
* menyimpan data
* menjalankan SQL
* mengatur tabel
* mengatur user
* mengatur relasi data

---

# DBMS Populer

| DBMS       | Keterangan          |
| ---------- | ------------------- |
| MySQL      | populer untuk web   |
| PostgreSQL | modern dan powerful |
| SQLite     | ringan              |
| Oracle     | enterprise          |
| SQL Server | milik Microsoft     |

Dalam materi ini kita menggunakan:

# MySQL

Karena:

* mudah dipelajari
* populer
* banyak dipakai web development
* cocok untuk pemula

---

# 2. Instalasi MySQL

## Windows

Beberapa opsi populer:

* XAMPP
* Laragon
* MySQL Installer

Untuk pemula,
paling mudah menggunakan:

# XAMPP

Karena:

* sudah ada MySQL
* sudah ada Apache
* mudah digunakan

---

# 3. Menjalankan MySQL

Setelah install XAMPP:

## Langkah

1. buka XAMPP Control Panel
2. tekan tombol `Start` pada:

   * Apache
   * MySQL

Jika berhasil,
status berubah hijau.

---

# Pertanyaan Penting

> “Kenapa MySQL harus dijalankan?”

Karena database bukan file biasa.

Database adalah service/server
yang terus berjalan dan menunggu permintaan data.

---

# Cara Kerja Sederhana

```text
Frontend
   ↓
Backend
   ↓
MySQL
   ↓
Data dikirim kembali
```

Sekarang pikirkan.

Jika MySQL mati,
apakah aplikasi masih bisa mengambil data?

Tidak.

Karena sumber data tidak berjalan.

---

# 4. Mengakses MySQL

Ada dua cara populer.

---

# Cara 1 — phpMyAdmin

Buka browser:

```text
http://localhost/phpmyadmin
```

Ini adalah tampilan visual MySQL.

Cocok untuk pemula.

---

# Cara 2 — Terminal MySQL

Cara yang lebih profesional.

Buka terminal:

```bash
cd \xampp\mysql\bin

mysql -u root -p
```

---

# Penjelasan

| Bagian  | Arti               |
| ------- | ------------------ |
| mysql   | menjalankan MySQL  |
| -u root | login sebagai root |
| -p      | meminta password(Jika ada)  |

---

# Pertanyaan Reflektif

> “Kenapa database memiliki login user?”

Karena database juga membutuhkan keamanan.

Tidak semua orang boleh mengakses data.

---

# Database & SQL — Tahap 3



## Studi Kasus: Toko Online

> “Jika aplikasi memiliki banyak data,
> bagaimana database menjaga data tetap benar,
> terhubung,
> dan mudah dicari?”

Pada tahap sebelumnya,
kita sudah belajar:

* membuat database
* membuat tabel
* INSERT
* SELECT
* UPDATE
* DELETE

Sekarang kita masuk ke:

# Query SQL Lanjutan & Validasi Database

menggunakan studi kasus:

# Toko Online

Di tahap ini,
Anda disarankan ikut praktik langsung sambil membaca.

Dokumen dasar direvisi dari materi sumber: 

---

# Tujuan Pembelajaran

Setelah mempelajari materi ini,
Anda mampu:

* memahami constraint database
* menggunakan NOT NULL
* menggunakan UNIQUE
* menggunakan DEFAULT
* memahami FOREIGN KEY
* memahami ON DELETE CASCADE
* menggunakan ORDER BY
* menggunakan LIMIT
* menggunakan WHERE lanjutan
* menggunakan JOIN

---

# 1. Menggunakan Database

Pastikan database aktif.

```sql
USE toko_online;
```

---
# Tipe Data Kolom dalam Database

Saat membuat tabel database,
kita tidak hanya menentukan nama kolom.

Kita juga harus menentukan:

> jenis data apa yang boleh disimpan.

Karena komputer perlu memahami:

- apakah data berupa angka
- text
- tanggal
- atau nilai logika

Inilah yang disebut:

# Tipe Data (Data Type)

---

# Kenapa Tipe Data Penting?

Mari berpikir.

Apakah masuk akal jika:

```text
umur = "Laptop"
```

Tentu tidak.

Karena:

- umur seharusnya angka
- nama seharusnya text
- tanggal seharusnya format waktu

Database menggunakan tipe data
untuk menjaga struktur informasi tetap benar.

---

# 1. INT — Bilangan Bulat

Digunakan untuk angka bulat.

Contoh:

- umur
- stok barang
- jumlah transaksi

---

## Contoh

```sql
umur INT
```

---

# Studi Kasus

```sql
CREATE TABLE users (
  id INT,
  umur INT
);
```

---

# Pertanyaan Reflektif

> “Kenapa umur tidak menggunakan VARCHAR?”

Karena umur digunakan untuk operasi matematika.

---

# 2. VARCHAR — Text Pendek

Digunakan untuk text atau string.

Biasanya memiliki batas karakter.

---

## Contoh

```sql
nama VARCHAR(100)
```

Artinya:

- text
- maksimal 100 karakter

---

# Studi Kasus

```sql
CREATE TABLE product (
  nama_produk VARCHAR(100)
);
```

---

# Kenapa VARCHAR Memiliki Angka?

```sql
VARCHAR(100)
```

karena database perlu mengetahui:

> berapa maksimal ukuran text.

---

# 3. TEXT — Text Panjang

Digunakan untuk text yang sangat panjang.

Contoh:

- deskripsi produk
- artikel
- komentar panjang

---

## Contoh

```sql
deskripsi TEXT
```

---

# Studi Kasus

```sql
CREATE TABLE product (
  deskripsi TEXT
);
```

---

# Pertanyaan Reflektif

> “Kenapa tidak semua text menggunakan TEXT saja?”

Karena tipe data lebih besar
biasanya memakan resource lebih banyak.

---

# 4. DECIMAL — Angka Desimal

Digunakan untuk angka pecahan yang presisi.

Sangat penting untuk:

- harga
- uang
- keuangan

---

## Contoh

```sql
harga DECIMAL(10,2)
```

---

# Penjelasan

```text
10 = total digit
2 = angka di belakang koma
```

---

# Studi Kasus

```sql
CREATE TABLE product (
  harga DECIMAL(10,2)
);
```

---

# Pertanyaan Penting

> “Kenapa harga tidak menggunakan FLOAT?”

Karena FLOAT bisa menghasilkan
kesalahan pembulatan kecil.

Dalam sistem keuangan,
presisi sangat penting.

---

# 5. FLOAT — Angka Pecahan

Digunakan untuk angka desimal umum.

Contoh:

- tinggi badan
- berat badan
- data sensor

---

## Contoh

```sql
berat FLOAT
```

---

# 6. DATE — Tanggal

Digunakan untuk menyimpan tanggal.

---

## Contoh

```sql
tanggal_lahir DATE
```

---

# Format DATE

```text
YYYY-MM-DD
```

---

# Studi Kasus

```sql
CREATE TABLE users (
  tanggal_lahir DATE
);
```

---

# 7. DATETIME — Tanggal dan Waktu

Digunakan untuk:

- waktu transaksi
- waktu login
- waktu upload

---

## Contoh

```sql
created_at DATETIME
```

---

# Studi Kasus

```sql
CREATE TABLE orders (
  created_at DATETIME
);
```

---

# Pertanyaan Reflektif

> “Kenapa transaksi perlu menyimpan waktu?”

Karena sistem modern
perlu mengetahui kapan suatu peristiwa terjadi.

---

# 8. BOOLEAN — Nilai True atau False

Digunakan untuk data logika.

---

## Contoh

```sql
is_admin BOOLEAN
```

---

# Nilai BOOLEAN

```text
TRUE
FALSE
```

---

# Studi Kasus

```sql
CREATE TABLE users (
  is_admin BOOLEAN
);
```

---

# 9. ENUM — Pilihan Tetap

Digunakan jika nilai sudah ditentukan.

---

## Contoh

```sql
status ENUM('pending', 'paid', 'cancel')
```

---

# Studi Kasus

```sql
CREATE TABLE orders (
  status ENUM('pending', 'paid', 'cancel')
);
```

---

# Pertanyaan Penting

> “Kenapa status dibuat terbatas?”

Karena database perlu menjaga
agar nilai tetap konsisten.

---

# 10. AUTO_INCREMENT

Digunakan agar angka bertambah otomatis.

Biasanya dipakai pada:

```sql
id INT AUTO_INCREMENT
```

---

# Studi Kasus

```sql
CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY
);
```

---

# Cara Kerja

```text
1
2
3
4
```

Database otomatis menambah angka.

---

# Cara Berpikir Penting

Pemilihan tipe data bukan sekadar syntax.

Pemilihan tipe data mempengaruhi:

- performa database
- validasi data
- penggunaan storage
- konsistensi sistem

---

# Contoh Tabel Nyata

```sql
CREATE TABLE product (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nama VARCHAR(100) NOT NULL,
  deskripsi TEXT,
  harga DECIMAL(10,2) NOT NULL,
  stok INT NOT NULL DEFAULT 0,
  status ENUM('tersedia', 'habis') NOT NULL DEFAULT 'tersedia',
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

```

---

# Kesimpulan

Tipe data membantu database memahami:

- bentuk data
- aturan data
- cara menyimpan data

Database modern tidak hanya menyimpan informasi.

Database juga mengatur struktur informasi
agar tetap konsisten dan efisien.



---


# 2. Lanjut Membuat Tabel Users dengan Constraint

Sekarang kita upgrade tabel users
agar lebih aman.

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nama VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    status VARCHAR(20) DEFAULT 'active'
);
```

---

# Mari Analisis

## PRIMARY KEY

```sql
PRIMARY KEY
```

Sebagai identitas unik setiap user.

---

## NOT NULL

```sql
NOT NULL
```

Artinya:

> kolom wajib diisi.

---

# Pertanyaan Reflektif

> “Apakah nama user boleh kosong?”

Jika iya,
database akan memiliki data yang tidak jelas.

Karena itu database membutuhkan validasi.

---

## UNIQUE

```sql
UNIQUE
```

Artinya:

> nilai tidak boleh sama.

---

# Pertanyaan Penting

> “Apakah dua user boleh memiliki email yang sama?”

Jika iya:

* login bisa bermasalah
* identitas user bentrok
* validasi kacau

Karena itu email biasanya dibuat UNIQUE.

---

## DEFAULT

```sql
DEFAULT 'active'
```

Jika status tidak diisi,
database otomatis memberi nilai:

```text
active
```

---

# Cara Berpikir Penting

Database modern
tidak hanya menyimpan data.

Database juga menjaga aturan data.

---

# 3. Menambahkan User

```sql
INSERT INTO users (nama, email, status) VALUES 
('Udin ', 'Udin@email.com', 'active'),
('Siti Aminah', 'siti@email.com', 'active');
```

---

# Melihat Data

```sql
SELECT * FROM users;
```

---

# Coba Error UNIQUE

Sekarang coba:

```sql
INSERT INTO users (nama, email)
VALUES ('Andi', 'Udin@email.com');
```

---

# Apa yang Terjadi?

Database menolak query.

Kenapa?

Karena email harus unik.

---

# Pertanyaan Reflektif

> “Kenapa database menolak data?”

Karena database sedang menjaga konsistensi sistem.

---

# 4. Versi Membuat Tabel product Sederhana

Sekarang kita membuat tabel produk.

```sql
CREATE TABLE product (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nama VARCHAR(100) NOT NULL,
    harga DECIMAL(10,2) NOT NULL,
    stok INT NOT NULL DEFAULT 0
);
```

---

# Pertanyaan Penting

> “Kenapa harga tidak boleh NULL?”

Karena produk tanpa harga
akan membuat transaksi bermasalah.

---

# Menambahkan Produk

```sql
INSERT INTO product (nama, deskripsi, harga, stok, status) VALUES 
('Sepatu Running', 'Sepatu lari yang ringan dan nyaman digunakan sehari-hari.', 300000.00, 10, 'tersedia'),
('Kemeja Flanel', 'Kemeja kotak-kotak bahan katun tebal berkualitass.', 150000.00, 5, 'tersedia');

```

---

# Melihat Produk

```sql
SELECT * FROM product;
```

---

# 5. Membuat Tabel Orders

Sekarang kita masuk ke relasi database.

```sql
CREATE TABLE orders (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    total DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id)

  ON DELETE CASCADE
  ON UPDATE CASCADE
);
```

---
## Efek Setelah Query Yang memiliki Foreign Key Dijalankan 
Setelah perintah ini sukses dieksekusi, sistem database akan menjaga integritas data secara otomatis:

* Validasi Input: Anda tidak akan bisa memasukkan angka user_id acak ke tabel orders jika angka tersebut belum terdaftar di kolom id tabel users.
* Proteksi Data: Anda tidak bisa menghapus data pengguna (user) di tabel induk jika pengguna tersebut masih memiliki riwayat belanja di tabel orders.

# FOREIGN KEY

```sql
FOREIGN KEY (user_id)
REFERENCES users(id)
```

Artinya:

```text
orders.user_id
```

harus mengacu ke:

```text
users.id
```

---

# Jika tabel sudah terlanjut dibuat bagaimana cara Foreign Key?
```sql
ALTER TABLE orders
ADD CONSTRAINT fk_orders_user
FOREIGN KEY (user_id) 
REFERENCES users(id);
ON DELETE CASCADE
ON UPDATE CASCADE;
```
Berikut adalah penjelasan terstruktur mengenai perintah SQL di atas:


## Bedah Komponen Query

* ALTER TABLE orders
* Fungsi: Mengubah struktur tabel.
   * Alasan: Digunakan karena tabel orders sudah terlanjur dibuat sebelumnya dan kita ingin memodifikasinya.
* ADD CONSTRAINT fk_orders_user
* Fungsi: Menambahkan batasan (constraint) aturan baru ke dalam tabel.
   * Alasan: fk_orders_user adalah nama pengenal (id) untuk hubungan relasi ini. Nama ini bebas ditentukan, namun disarankan jelas agar mudah dihapus atau diubah di masa depan jika diperlukan.
* FOREIGN KEY (user_id)
* Fungsi: Menentukan kolom target lokal.
   * Alasan: Kolom user_id yang berada di dalam tabel orders ditunjuk secara resmi sebagai kunci tamu (foreign key).
* REFERENCES users(id)
* Fungsi: Menentukan tabel induk dan kolom rujukan utama.
   * Alasan: Menghubungkan secara mutlak kolom user_id (tabel orders) ke kolom induk id milik tabel users.

* Masalah yang Diselesaikan ON DELETE CASCADEMasalah: Data sampah atau "Yatim Piatu" (Orphan Records).

*  Masalah yang Diselesaikan ON UPDATE CASCADEMasalah: Data tidak sinkron (Data Inconsistency) dan Eror Relasi.


>Bahasa manusia:
> “Ubah tabel orders dan tambahkan aturan bernama fk_orders_user. Jadikan kolom user_id sebagai Foreign Key yang mengacu ke kolom id di tabel users. Jika data pengguna dihapus, otomatis hapus pesanannya (ON DELETE CASCADE). Jika ID pengguna diubah, otomatis perbarui juga ID di tabel pesanan (ON UPDATE CASCADE).” 
------------------------------






---
# Pertanyaan Reflektif

> “Kenapa database perlu memastikan relasi?”

Karena transaksi
tidak boleh memiliki user palsu.

---

# ON DELETE CASCADE

```sql
ON DELETE CASCADE
```

Jika user dihapus,
order miliknya ikut terhapus otomatis.

---

# ON UPDATE CASCADE

```sql
ON UPDATE CASCADE
```

Jika ID user berubah,
database otomatis memperbarui relasi.

---

# Cara Berpikir Penting

Relasi database bukan sekadar koneksi.

Relasi adalah cara menjaga konsistensi informasi.

---

# Menambahkan Order

```sql
INSERT INTO orders (user_id, total)
VALUES
(1,  600000.00),

```

---

# Coba Error FOREIGN KEY

```sql
INSERT INTO orders (user_id, total)
VALUES (999, 50000);
```

---

# Apa yang Terjadi?

Database menolak data.

Kenapa?

Karena:

```text
user_id 999
```

tidak ada di tabel users.

---

# 6. ORDER BY — Mengurutkan Data

Sekarang bayangkan.

Jika toko memiliki ribuan produk,
bagaimana cara melihat produk termahal?

Gunakan:

```sql
SELECT * FROM product
ORDER BY harga DESC;
```

---

# DESC

```text
descending
```

Artinya:

dari besar ke kecil.

---

# ASC

```sql
SELECT * FROM product
ORDER BY harga ASC;
```

Artinya:

dari kecil ke besar.

---

# Pertanyaan Reflektif

> “Kenapa manusia membutuhkan data terurut?”

Karena pola lebih mudah terlihat
saat informasi tersusun.

---

# 7. LIMIT — Membatasi Data

Kadang data terlalu banyak.

```sql
SELECT * FROM product
LIMIT 2;
```

Artinya:

> hanya tampilkan 2 data.

---

# Studi Kasus

Menampilkan 2 produk termahal:

```sql
SELECT * FROM product
ORDER BY harga DESC
LIMIT 2;
```

---

# 8. WHERE — Filter Data

Mencari produk mahal:

```sql
SELECT * FROM product
WHERE harga > 500000;
```

---

# Menggunakan AND

```sql
SELECT * FROM product
WHERE harga > 100000
AND harga < 5000000;
```

---

# Menggunakan OR

```sql
SELECT * FROM product
WHERE nama = 'Laptop'
OR nama = 'Mouse';
```

---

# Pertanyaan Penting

> “Kenapa pencarian data membutuhkan banyak kondisi?”

Karena kebutuhan manusia
jarang sesederhana satu syarat.

---

# 9. JOIN Pertama

Sekarang kita ingin melihat:

| nama | total   |
| ---- | ------- |
| Udin | 7000000 |

Padahal data berada di tabel berbeda.

Gunakan:

```sql
SELECT users.nama, orders.total
FROM users
JOIN orders
ON users.id = orders.user_id;
```

---

# Cara Kerja JOIN

```text
users.id
=
orders.user_id
↓
jika cocok
↓
data digabung
```

---

# Pertanyaan Reflektif

> “Kenapa database dipisah menjadi banyak tabel,
> tetapi akhirnya digabung lagi?”

Karena:

* penyimpanan perlu rapi
* data perlu efisien
* relasi perlu fleksibel

---

---
## Jika ada Studi Kasus pebuatan Nota, maka siapkan:



```sql
-- 1. BUAT TABEL USERS (Induk)
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nama VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    status VARCHAR(20) DEFAULT 'active'
);

-- 2. BUAT TABEL PRODUCT (Induk - Menggunakan DECIMAL untuk Harga)
CREATE TABLE product (
     id INT AUTO_INCREMENT PRIMARY KEY,
  nama VARCHAR(100) NOT NULL,
  deskripsi TEXT,
  harga DECIMAL(10,2) NOT NULL,
  stok INT NOT NULL DEFAULT 0,
  status ENUM('tersedia', 'habis') NOT NULL DEFAULT 'tersedia',
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- 3. BUAT TABEL ORDERS (Anak dari Users)
CREATE TABLE orders (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    total DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE ON UPDATE CASCADE
);

-- 4. BUAT TABEL ORDER_ITEMS (Anak dari Orders dan Product - Pusat JOIN Anda)
CREATE TABLE order_items (
    id INT AUTO_INCREMENT PRIMARY KEY,
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    jumlah INT NOT NULL,
    harga_satuan DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES product(id) ON DELETE RESTRICT
);


-- 5 ISI TABEL BARU 
INSERT INTO `order_items` (`id`, `order_id`, `product_id`, `jumlah`, `harga_satuan`) VALUES
(1, 1, 1, 1, 300000.00),
(2, 1, 2, 2, 150000.00);


```



```sql
SELECT 
    orders.id AS nomor_nota,
    users.nama AS nama_pembeli,
    product.nama AS nama_barang,
    order_items.jumlah AS kuantitas,
    order_items.harga_satuan AS harga_per_item,
    (order_items.jumlah * order_items.harga_satuan) AS subtotal,
    orders.total AS total_bayar
FROM order_items
JOIN orders ON order_items.order_id = orders.id
JOIN users ON orders.user_id = users.id
JOIN product ON order_items.product_id = product.id
WHERE orders.id = 1;
```
---

# 10. INNER JOIN dan LEFT JOIN

## INNER JOIN

```sql
SELECT users.nama, orders.total
FROM users
INNER JOIN orders
ON users.id = orders.user_id;
```

Hanya mengambil data
yang memiliki pasangan.

---

# LEFT JOIN

```sql
SELECT 
    users.id,
    users.nama,
    users.email,
    orders.id,
    orders.total
FROM users
LEFT JOIN orders 
    ON users.id = orders.user_id;

```

> "Query ini menampilkan seluruh pengguna yang terdaftar. Jika pengguna belum pernah membeli, kolom dari tabel orders akan otomatis berisi nilai NULL."

---

# Pertanyaan Reflektif

> “Kenapa LEFT JOIN dibutuhkan?”

Karena dalam dunia nyata,
tidak semua data selalu lengkap.

---

## GABUNGAN LEFT DAN RIGHT

```sql 
SELECT users.nama, orders.id AS nomor_nota, orders.total 
FROM users 
LEFT JOIN orders ON users.id = orders.user_id

UNION

SELECT users.nama, orders.id AS nomor_nota, orders.total 
FROM users 
RIGHT JOIN orders ON users.id = orders.user_id;

```
## Emang ada Right join?

```sql
SELECT 
    users.id,
    users.nama,
    orders.id,
    orders.total
FROM users
RIGHT JOIN orders 
    ON users.id = orders.user_id;

```
>"Query ini berfokus pada tabel orders (kanan). Pengguna yang belum pernah belanja tidak akan masuk ke dalam hasil query ini."


# 11. Error adalah Bagian Belajar

Saat belajar database,
Anda akan sering menemukan:

* syntax error
* typo
* tabel tidak ditemukan
* relasi gagal
* duplicate entry

Itu normal.

---

# Cara Berpikir Penting

Error bukan selalu tanda gagal.

Kadang error berarti:

> database berhasil melindungi data.

---

# 12. Mini Practice

Coba praktikkan sendiri.

---

# 1

Coba masukkan email yang sama.

Apa yang terjadi?

---

# 2

Coba masukkan order dengan:

```text
user_id = 999
```

Apa yang terjadi?

---

# 3

Tampilkan produk dari harga tertinggi ke terendah.

---

# 4

Tampilkan hanya 2 produk pertama.

---

# 5

Tampilkan nama user dan total belanja menggunakan JOIN.

---

# 13. Kesimpulan

Pada tahap ini,
Anda mulai memahami bahwa database modern bukan sekadar tempat menyimpan data.

Database juga bertugas:

* menjaga validitas data
* menjaga relasi
* menjaga konsistensi
* mengatur informasi

Anda sudah belajar:

* NOT NULL
* UNIQUE
* DEFAULT
* FOREIGN KEY
* ON DELETE CASCADE
* ORDER BY
* LIMIT
* WHERE
* JOIN

Ini adalah fondasi penting
untuk membangun aplikasi nyata berbasis database.
