# Pengantar Database & SQL

> “Instagram menyimpan jutaan akun.
> Tokopedia menyimpan jutaan produk.
> Shopee menyimpan jutaan transaksi.
>
> Pernahkah Anda bertanya:
> semua data itu sebenarnya disimpan di mana?”

Selamat datang di materi pengantar Database & SQL.

Di materi ini kita tidak hanya menghafal syntax,
tetapi memahami cara berpikir database.

Database bukan sekadar tempat menyimpan data.

Database adalah cara komputer:

* menyusun informasi
* menjaga konsistensi data
* menghubungkan data
* mengelola informasi dalam skala besar

---

# Tujuan Pembelajaran

Setelah mempelajari materi ini, Anda mampu:

* memahami apa itu database
* memahami perbedaan data, informasi, dan database
* memahami kenapa database dibutuhkan
* memahami struktur tabel
* memahami SQL dasar
* memahami CRUD
* memahami relasi antar tabel
* memahami foreign key
* memahami JOIN
* memahami hubungan database dengan aplikasi web

---

# 1. Apa Itu Database

Mari berpikir sebentar.

Jika sebuah aplikasi memiliki:

* jutaan user
* jutaan komentar
* jutaan produk
* jutaan transaksi

Bagaimana cara menyimpan semuanya agar tidak berantakan?

Apakah cukup ditulis di file biasa?

Tentu tidak.

Karena data akan:

* sulit dicari
* mudah duplikat
* sulit diperbarui
* mudah rusak
* sulit dihubungkan

Maka dibutuhkan sistem khusus.

## Database adalah

> sistem penyimpanan dan pengelolaan data
> yang terstruktur agar data mudah:
>
> * disimpan
> * dicari
> * diubah
> * dihapus
> * dihubungkan

Database membantu komputer memahami hubungan antar informasi.

---

# 2. Data vs Informasi vs Database

Banyak pemula menganggap semuanya sama.

Padahal berbeda.

| Konsep    | Penjelasan               |
| --------- | ------------------------ |
| Data      | fakta mentah             |
| Informasi | data yang memiliki makna |
| Database  | sistem pengelolaan data  |

## Contoh

```text
Udin
20
Bandung
```

Itu masih data mentah.

Jika disusun menjadi:

```text
Udin berusia 20 tahun dan tinggal di Bandung.
```

Itu menjadi informasi.

Jika disimpan secara terstruktur dalam sistem:

| id | nama | umur | kota    |
| -- | ---- | ---- | ------- |
| 1  | Udin | 20   | Bandung |

maka itu menjadi bagian dari database.

---

# 3. Kenapa Database Dibutuhkan

Bayangkan data disimpan seperti ini:

```text
Udin - 08123
Udin - 08123
Udin - 08123
```

Apa masalahnya?

Coba pikirkan:

* mana data asli?
* kenapa ada data sama?
* bagaimana jika datanya jutaan?

Inilah alasan database dibuat.

## Fungsi Database

Database membantu:

* menjaga data tetap rapi
* mengurangi duplikasi
* mempercepat pencarian
* menjaga konsistensi data
* menghubungkan data antar bagian sistem

---

# 4. Konsep Tabel

Database terdiri dari tabel.

## Analogi Sederhana

Tabel database mirip spreadsheet atau Excel.

Contoh:

| id | nama | umur |
| -- | ---- | ---- |
| 1  | Udin | 20   |
| 2  | Ani  | 22   |

Sekarang pikirkan.

Mengapa data dipisah menjadi kolom?

Kenapa tidak ditulis menjadi satu kalimat panjang saja?

Karena komputer lebih mudah membaca data yang terstruktur.

---

# 5. Struktur Tabel

## Column

Column adalah jenis data.

Contoh:

* nama
* email
* umur

Column menjawab pertanyaan:

> “Data ini menyimpan informasi apa?”

---

## Row

Row adalah satu data lengkap.

Contoh:

* Udin, 20
* Ani, 22

Row menjawab:

> “Siapa atau data apa yang sedang disimpan?”

---

# 6. Primary Key

Sekarang pertanyaan penting.

Jika ada dua orang bernama Udin,
bagaimana database membedakan mereka?

Jawabannya:

## Primary Key

Primary key adalah identitas unik setiap data.

Contoh:

| id | nama |
| -- | ---- |
| 1  | Udin |
| 2  | Udin |

Nama boleh sama.

Tetapi `id` harus unik.

Kenapa?

Karena database membutuhkan cara pasti
untuk mengenali setiap data.

## Analogi Sederhana

Nama manusia bisa sama.

Tetapi nomor KTP berbeda.

Primary key bekerja seperti identitas unik.

---

# 7. Apa Itu SQL

Database menyimpan data.

Tetapi bagaimana kita berbicara dengan database?

Di sinilah SQL digunakan.

## SQL adalah

> bahasa untuk berkomunikasi dengan database.

Dengan SQL kita bisa:

* mengambil data
* menambah data
* mengubah data
* menghapus data

---

# 8. SELECT — Mengambil Data

Coba perhatikan query berikut:

```sql
SELECT * FROM users;
```

Mari pecahkan perlahan.

| Bagian     | Arti             |
| ---------- | ---------------- |
| SELECT     | ambil data       |
| *          | semua kolom      |
| FROM users | dari tabel users |

Sekarang pikirkan.

Kenapa harus ada kata `FROM`?

Karena database perlu tahu:
data diambil dari tabel mana.

---

# Visualisasi Query

```text
Database
   ↓
Tabel users
   ↓
SELECT
   ↓
Data keluar
```

---

# 9. WHERE — Memfilter Data

Bagaimana jika kita tidak ingin semua data?

Misalnya:

> hanya user umur di atas 20 tahun.

Gunakan:

```sql
SELECT * FROM users
WHERE umur > 20;
```

## Pertanyaan Penting

Apa yang terjadi jika tabel memiliki jutaan data,
tetapi kita tidak melakukan filter?

Jawaban:

query menjadi lebih berat dan lambat.

Karena itu `WHERE` sangat penting.

---

# WARNING Query Tanpa WHERE

⚠ PERINGATAN

`UPDATE` tanpa `WHERE`
dapat mengubah seluruh data.

`DELETE` tanpa `WHERE`
dapat menghapus seluruh tabel.

Contoh berbahaya:

```sql
DELETE FROM users;
```

Artinya:

> seluruh data users dihapus.

---

# 10. INSERT — Menambah Data

Sekarang bagaimana cara menambahkan data baru?

```sql
INSERT INTO users (nama, umur)
VALUES ('Udin', 20);
```

Coba perhatikan.

Kenapa database meminta:

* nama kolom
* nilai data

Karena database harus tahu:

> data masuk ke bagian mana.

---

# 11. UPDATE — Mengubah Data

```sql
UPDATE users
SET umur = 21
WHERE id = 1;
```

Pertanyaan penting.

Kenapa harus memakai `WHERE`?

Karena tanpa `WHERE`,
semua data bisa berubah.

---

# 12. DELETE — Menghapus Data

```sql
DELETE FROM users
WHERE id = 1;
```

SQL ini berarti:

> hapus user dengan id 1.

Sekarang pikirkan.

Apa yang terjadi jika kita menulis:

```sql
DELETE FROM users;
```

Jawaban:

semua data terhapus.

---

# 13. CRUD

Hampir semua aplikasi menggunakan 4 operasi utama.

| CRUD   | SQL    |
| ------ | ------ |
| Create | INSERT |
| Read   | SELECT |
| Update | UPDATE |
| Delete | DELETE |

---

# CRUD dalam Aplikasi Nyata

| Aktivitas Aplikasi | Operasi Database |
| ------------------ | ---------------- |
| Register akun      | CREATE           |
| Login              | READ             |
| Edit profil        | UPDATE           |
| Hapus akun         | DELETE           |
| Upload foto        | CREATE           |
| Melihat feed       | READ             |

Artinya CRUD ada di hampir semua aplikasi modern.

---

# 14. Relasi Antar Tabel

Sekarang masuk konsep paling penting.

Bayangkan Tokopedia.

Apakah:

* data user
* data transaksi
* data produk

Disimpan dalam satu tabel besar?

Tidak.

Karena akan berantakan.

Maka database memisahkan data.

---

# Tabel Users

| id | nama |
| -- | ---- |
| 1  | Udin |

---

# Tabel Orders

| id | user_id | total |
| -- | ------- | ----- |
| 1  | 1       | 50000 |

Perhatikan:

`user_id`

menghubungkan order dengan user.

---

# Apa Itu Foreign Key

`user_id` disebut:

## Foreign Key

Foreign key adalah kolom
yang menghubungkan tabel lain.

## Analogi Sederhana

Bayangkan transaksi belanja.

Transaksi tidak menyimpan ulang:

* nama lengkap
* alamat
* email user

Karena akan membuat data duplikat.

Maka transaksi cukup menyimpan:

```text
user_id = 1
```

Lalu database mengetahui:

```text
user_id 1 → Udin
```

---

# Visualisasi Relasi

```text
Users
+----+------+
| id | nama |
+----+------+
| 1  | Udin |
+----+------+

        │
        │ users.id
        │
        ▼

Orders
+----+---------+-------+
| id | user_id | total |
+----+---------+-------+
| 1  |    1    | 50000 |
+----+---------+-------+
```

Relasi membantu database:

* mengurangi duplikasi
* menjaga konsistensi
* menghubungkan informasi

---

# 15. JOIN — Menggabungkan Data

Sekarang kita ingin melihat:

| nama | total |
| ---- | ----- |
| Udin | 50000 |

Masalahnya:

Data berada di dua tabel berbeda.

Bagaimana cara menggabungkannya?

Gunakan JOIN.

```sql
SELECT users.nama, orders.total
FROM users
JOIN orders
ON users.id = orders.user_id;
```

---

# Cara Kerja JOIN

```text
users.id = orders.user_id

1 cocok dengan 1
↓
data digabung
↓
Udin - 50000
```

JOIN bekerja seperti:

> menyatukan informasi yang saling berhubungan.

---

# 16. Jenis Database

Tidak semua database bekerja dengan cara yang sama.

## Relational Database

Menggunakan tabel dan SQL.

Contoh:

* MySQL
* PostgreSQL
* MariaDB

Cocok untuk:

* transaksi
* data terstruktur
* aplikasi bisnis

---

## NoSQL Database

Tidak selalu menggunakan tabel.

Contoh:

* MongoDB
* Redis
* Cassandra

Cocok untuk:

* data fleksibel
* data sangat besar
* sistem real-time tertentu

---

# 17. Database dalam Web Development

Arsitektur sederhana web:

```text
Frontend → Backend → Database
```

---

## Frontend

Bagian tampilan:

* HTML
* CSS
* JavaScript

---

## Backend

Bagian logika:

* login
* validasi
* API

---

## Database

Bagian penyimpanan:

* user
* produk
* transaksi

---

# 18. Contoh Login

Saat user login:

```text
1. User input email & password
2. Backend menerima data
3. Backend query database
4. Database mencari user
5. Hasil dikirim kembali
```

Sekarang pikirkan.

Mengapa frontend tidak langsung mengakses database?

Karena alasan:

* keamanan
* validasi
* kontrol akses

---

# 19. Kesalahan Umum Pemula

## Menghafal SQL

SQL bukan hafalan.

SQL adalah cara berpikir tentang data.

---

## Tidak Memahami Relasi

Padahal relasi inti database modern.

---

## Tidak Memakai WHERE

Contoh berbahaya:

```sql
DELETE FROM users;
```

Satu query.

Semua data hilang.

---

# 20. Mini Practice

## Membuat Tabel

```sql
CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nama VARCHAR(100),
  umur INT
);
```

---

## Menambahkan Data

```sql
INSERT INTO users (nama, umur)
VALUES ('Udin', 20);
```

---

## Mengambil Data

```sql
SELECT * FROM users;
```

---

# 21. Kesimpulan

Database bukan sekadar tempat menyimpan data.

Database adalah:

* sistem pengelolaan data
* sistem struktur informasi
* fondasi aplikasi modern
* cara komputer memahami hubungan antar informasi

SQL adalah alat komunikasi dengan database.

Dan memahami database berarti:

> memahami bagaimana aplikasi bekerja di balik layar.

---

# 22. Refleksi

Coba jawab pertanyaan berikut:

1. Kenapa database membutuhkan primary key?
2. Kenapa data dipisah menjadi tabel?
3. Kenapa WHERE penting?
4. Kenapa JOIN dibutuhkan?
5. Kenapa frontend tidak langsung mengakses database?
6. Apa perbedaan primary key dan foreign key?
7. Kenapa relasi membantu mengurangi duplikasi data?

Jika Anda mulai bisa menjawab dengan logis,
berarti pemahaman Anda mulai terbentuk.

---

# Penutup

Database bukan hanya teknologi penyimpanan.

Database adalah cara manusia:

* menyusun realitas menjadi informasi
* mengorganisasi pengetahuan
* membangun sistem digital modern

Hampir semua aplikasi modern berdiri di atas database.

Dan memahami database berarti memahami fondasi dunia digital.
