# ⚖️ Sistem Pencatatan dan Pengarsipan Pengadilan Agama

Aplikasi desktop berbasis Java untuk membantu proses pencatatan administrasi perkara, pengelolaan data, serta pengarsipan dokumen pada Pengadilan Agama.

## 📖 Tentang Project

**Sistem Pencatatan dan Pengarsipan Pengadilan Agama** merupakan aplikasi desktop yang dikembangkan untuk mendukung pengelolaan administrasi perkara dan dokumen secara terkomputerisasi.

Aplikasi ini dibuat menggunakan bahasa pemrograman **Java** dengan **NetBeans IDE**, serta **MySQL** sebagai sistem manajemen basis data. Aplikasi dirancang untuk mengelola berbagai data yang berkaitan dengan proses administrasi perkara, mulai dari data pihak yang berperkara, hakim dan panitera, pendaftaran perkara, persidangan, hingga pengarsipan dokumen.

Dalam rancangan awal, aplikasi memiliki tiga bagian utama, yaitu **Form Master, Form Transaksi, dan Form Laporan**. Namun, berdasarkan arahan dosen dalam pengerjaan project perkuliahan, implementasi difokuskan pada Form Master dan Form Transaksi. Form Laporan tidak dilanjutkan ke tahap pengembangan.

Project ini merupakan penerapan kemampuan pemrograman Java, pengelolaan basis data relasional, dan pengembangan aplikasi desktop dalam lingkungan perkuliahan.

## ✨ Fitur Aplikasi

### 1. Form Master

Form Master berfungsi untuk mengelola data utama yang dibutuhkan dalam proses administrasi perkara.

Fitur yang dirancang dan dikelola meliputi:

- **Jenis Perkara** – Mengelola data kategori atau jenis perkara yang tersedia.
- **Data Penggugat dan Data Tergugat** – Mengelola informasi pihak-pihak yang terlibat dalam suatu perkara.
- **Hakim dan Panitera** – Mengelola data hakim serta panitera yang berkaitan dengan proses persidangan.
- **Arsip Dokumen** – Mengelola data dokumen yang diperlukan dalam administrasi perkara.

### 2. Form Transaksi

Form Transaksi berfungsi untuk mengelola proses administrasi dan aktivitas perkara berdasarkan data master yang tersedia.

Fitur yang tersedia meliputi:

- **Pendaftaran Perkara** – Mencatat dan mengelola informasi pendaftaran perkara.
- **Sidang Perkara** – Mengelola informasi persidangan, termasuk data yang berkaitan dengan jadwal sidang.
- **Keputusan dan Putusan** – Mengelola data keputusan serta putusan perkara.
- **Pengarsipan Dokumen** – Mengelola penyimpanan dokumen perkara secara digital.

### 3. Form Laporan

Form Laporan merupakan bagian yang direncanakan dalam rancangan awal aplikasi untuk mendukung penyajian informasi dan dokumen administrasi perkara.

Bagian ini mencakup:

- Akta Nikah.
- Surat Gugatan.
- Putusan Hakim.
- Jadwal Laporan Sidang.
- Laporan Biaya Perkara.

**Status pengembangan:** Form Laporan tidak diimplementasikan karena berdasarkan arahan dosen, pengerjaan project difokuskan pada Form Master dan Form Transaksi.

## 🛠️ Teknologi yang Digunakan

| Teknologi | Keterangan |
|---|---|
| Java | Bahasa pemrograman utama |
| NetBeans IDE | Lingkungan pengembangan aplikasi |
| Java Swing | Pembuatan antarmuka desktop |
| MySQL | Sistem manajemen basis data |
| XAMPP | Server lokal dan pengelolaan database |
| JDBC | Penghubung aplikasi Java dengan MySQL |

## 🗄️ Database

Aplikasi menggunakan MySQL sebagai media penyimpanan data dengan nama database:

```sql
pengadilan_agama
```

Beberapa tabel yang digunakan dalam pengelolaan data aplikasi antara lain:

| Nama Tabel | Fungsi |
|---|---|
| `jenis_perkara` | Menyimpan data jenis perkara |
| `pendaftaran_perkara` | Menyimpan data pendaftaran perkara |
| `sidang_perkara` | Menyimpan data persidangan |
| `putusan` | Menyimpan data putusan perkara |

Database digunakan untuk menghubungkan data master dan data transaksi sehingga pengelolaan administrasi perkara dapat dilakukan secara terstruktur.

## 📂 Struktur Project

Berikut gambaran umum pengelompokan struktur project:

```text
Sistem-Pengarsipan-Pengadilan-Agama/
│
├── src/
│   ├── koneksi/
│   │   └── Koneksi.java
│   │
│   ├── form_master/
│   │   ├── FormJenisPerkara.java
│   │   ├── FormPenggugat.java
│   │   ├── FormTergugat.java
│   │   ├── FormHakim.java
│   │   ├── FormPanitera.java
│   │   └── FormArsipDokumen.java
│   │
│   ├── form_transaksi/
│   │   ├── FormPendaftaranPerkara.java
│   │   ├── FormSidangPerkara.java
│   │   ├── FormPutusan.java
│   │   └── FormPengarsipanDokumen.java
│   │
│   └── main/
│       └── Main.java
│
├── database/
│   └── pengadilan_agama.sql
│
└── README.md
```

*Catatan: Struktur di atas merupakan ilustrasi. Sesuaikan nama folder dan file dengan struktur project sebenarnya.*

## ⚙️ Cara Menjalankan Project

### 1. Persiapan

Pastikan perangkat telah memiliki:
- JDK (Java Development Kit).
- NetBeans IDE.
- XAMPP.
- MySQL Connector/J.

### 2. Clone Repository

```bash
git clone https://github.com/USERNAME/sistem-pengarsipan-pengadilan-agama.git
```

### 3. Import Project

1. Buka NetBeans IDE.
2. Pilih menu **File → Open Project**.
3. Pilih folder project yang telah diunduh.
4. Tunggu hingga project selesai dimuat.

### 4. Konfigurasi Database

1. Jalankan XAMPP.
2. Aktifkan Apache dan MySQL.
3. Buka phpMyAdmin melalui browser.
4. Buat database dengan nama `pengadilan_agama`.
5. Import file database SQL apabila tersedia.

### 5. Konfigurasi Koneksi Database

Sesuaikan konfigurasi koneksi database pada aplikasi Java.

Contoh konfigurasi JDBC:

```java
String url = "jdbc:mysql://localhost:3306/pengadilan_agama";
String username = "root";
String password = "";

Connection connection = DriverManager.getConnection(
    url,
    username,
    password
);
```

### 6. Jalankan Aplikasi

1. Buka project melalui NetBeans IDE.
2. Pastikan koneksi database berhasil.
3. Pilih file utama aplikasi.
4. Klik **Run Project** atau tekan `F6`.

## 🎯 Tujuan Pengembangan

Project ini dikembangkan untuk:

- Membantu pengelolaan data administrasi perkara Pengadilan Agama.
- Mempermudah pencatatan data pihak yang berperkara.
- Mengelola informasi hakim, panitera, dan persidangan.
- Mendukung pengarsipan dokumen perkara secara digital.
- Menerapkan konsep pemrograman Java dan integrasi database MySQL.

## 👥 Kontributor

Project ini dikembangkan secara berkelompok sebagai bagian dari project akademik perkuliahan.

**Developer:** Farhan Firmansyah

## 📌 Catatan

Project ini dibuat sebagai bagian dari proses pembelajaran dan penerapan ilmu Teknik Informatika, khususnya dalam pengembangan aplikasi desktop menggunakan Java dan pengelolaan basis data MySQL.

---

<p align="center">
  ⭐ Terima kasih telah mengunjungi repository ini!
</p>
