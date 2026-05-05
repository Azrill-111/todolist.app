# 📘 Todo List / Daily Activity System

## 📖 Deskripsi Project

To Do List adalah sistem pencatatan aktivitas harian berbasis PHP dan MySQL.  
User dapat melakukan login, menambahkan aktivitas, melihat daftar aktivitas, serta mencatat log aktivitas.

Project ini dibuat untuk memenuhi tugas kelompok mata pelajaran pemrograman / basis data.

---

# 🛠 Tools

- PHP Native
- MySQL
- XAMPP / Laragon
- HTML,CSS,PHP,JS

---

# 📁 Struktur Folder Project
basic set/
│
├── config/
│ └── koneksi.php
│
├── login.php
├── register.php
├── dashboard.php
├── tambah_activity.php
├── edit_activity.php
├── hapus_activity.php
├── logout.php
│
├── assets/
│ ├── css/
│ └── images/
│
└── README.md

NAMA DATABASE : todo.app
## Tabel users

Menyimpan data pengguna sistem.

| Field | Type | Keterangan |
|-------|------|------------|
| id | INT (PK, AUTO_INCREMENT) | ID user |
| name | VARCHAR(100) | Nama user |
| email | VARCHAR(100) | Email |
| password | VARCHAR(255) | Password |
| created_at | TIMESTAMP | Waktu dibuat |

---

## 2️⃣ Table: daily_activities

Menyimpan daftar aktivitas harian user.

| Field | Type | Keterangan |
|-------|------|------------|
| id | INT (PK, AUTO_INCREMENT) | ID aktivitas |
| user_id | INT | ID user pembuat aktivitas |
| activity_name | VARCHAR(150) | Nama aktivitas |
| description | TEXT | Deskripsi aktivitas |
| activity_date | DATE | Tanggal aktivitas |
| created_at | TIMESTAMP | Waktu dibuat |

Catatan:
- Field `user_id` digunakan untuk menyimpan ID user.
- Tidak menggunakan FOREIGN KEY.
- Data difilter menggunakan WHERE user_id saat query.

---

## 3️⃣ Table: activity_log (Opsional)

Menyimpan riwayat status aktivitas.

| Field | Type | Keterangan |
|-------|------|------------|
| id | INT (PK, AUTO_INCREMENT) | ID log |
| activity_id | INT | ID aktivitas |
| status | VARCHAR(50) | Status aktivitas |
| notes | TEXT | Catatan |
| logged_at | TIMESTAMP | Waktu dicatat |

Catatan:
- Tidak menggunakan relasi database.
- Pengambilan data berdasarkan ID yang sesuai.

---

# 🔐 Sistem Login

Sistem menggunakan:

- Session PHP
- Validasi email & password
- Redirect ke dashboard setelah login berhasil

Flow sistem:

1. User login
2. Sistem cek data ke tabel users
3. Jika berhasil → session dibuat
4. Dashboard menampilkan data berdasarkan user_id

---

# 🚀 Fitur Sistem

✔ Register User  
✔ Login & Logout  
✔ Tambah Aktivitas  
✔ Edit Aktivitas  
✔ Hapus Aktivitas  
✔ Filter aktivitas berdasarkan user  
✔ CRUD lengkap  

---

# ⚙ Cara Menjalankan Project

1. Jalankan XAMPP / Laragon
2. Aktifkan Apache & MySQL
3. Import file database (.sql) ke phpMyAdmin
4. Simpan project di folder htdocs
5. Buka browser:
   http://localhost/nama_folder_project

---

# 📌 Catatan Pengembangan

Pengembangan selanjutnya:

- Menambahkan FOREIGN KEY agar database lebih terstruktur
- Menambahkan password hashing
- Validasi input lebih aman
- Sistem role (admin & user)

---
