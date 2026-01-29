# Sistem Perpustakaan dengan Backend Geolocation API

Sistem backend sederhana untuk manajemen perpustakaan yang memiliki fitur manajemen buku, peminjaman dengan pelacakan lokasi (geolocation), dan simulasi kontrol akses berbasis peran (admin/user).

## Cara Menjalankan Aplikasi

### 1. Prasyarat
- **Node.js** dan **NPM** sudah terinstal.
- **MySQL** server sudah berjalan (misalnya menggunakan Laragon, XAMPP, atau MySQL Workbench).

### 2. Instalasi
1. Ekstrak folder proyek.
2. Buka terminal di dalam folder tersebut dan jalankan:
   ```bash
   npm install
   ```

### 3. Konfigurasi Database
Perbarui file `.env` dengan kredensial MySQL Anda:
```env
PORT=3000
DB_HOST=localhost
DB_PORT=3309
DB_USER=root
DB_PASSWORD=password_anda
DB_NAME=library_db
DB_DIALECT=mysql
```
*Catatan: Database `library_db` akan dibuat secara otomatis saat Anda menjalankan server.*

### 4. Jalankan Server
Gunakan perintah berikut:
```bash
npm start
```
Server akan berjalan di `http://localhost:3000`.

---

## 🧪 Panduan Pengujian Lengkap

### A. Pengujian via Web (Dashboard Interaktif)
Ini adalah cara termudah untuk menguji fitur Geolocation asli:
1. Buka `http://localhost:3000`.
2. **Panel Simulasi**: Gunakan dropdown di atas untuk memilih role (**Admin** atau **User**).
3. **Mode User**: Klik tombol **Pinjam**. Browser akan meminta izin lokasi. Jika diizinkan, koordinat GPS asli Anda akan dicatat.
4. **Mode Admin**: Gunakan form di kanan untuk menambah buku atau klik **Hapus** pada tabel. Riwayat peminjaman global muncul di bawah.

### B. Pengujian via Postman (API Direct)

#### 1. Manajemen Buku (Role: Admin)
- **Tambah Buku** (`POST /api/books`)
  - **Header**: `x-user-role: admin`
  - **Body (JSON)**:
    ```json
    {
      "title": "Clean Code",
      "author": "Robert C. Martin",
      "stock": 10
    }
    ```
- **Hapus Buku** (`DELETE /api/books/:id`)
  - **Header**: `x-user-role: admin`

#### 2. Peminjaman Buku (Role: User)
- **Pinjam Buku** (`POST /api/borrow`)
  - **Header**: `x-user-role: user`, `x-user-id: 1`
  - **Body (JSON)**:
    ```json
    {
      "bookId": 1,
      "latitude": -6.2088,
      "longitude": 106.8456
    }
    ```
- **Respon Sukses (201 Created)**:
    ```json
    {
      "message": "Book borrowed successfully",
      "borrowLog": { ... },
      "remainingStock": 4
    }
    ```

#### 3. Riwayat Peminjaman (Role: Admin)
- **Lihat History** (`GET /api/borrow/history`)
  - **Header**: `x-user-role: admin`

---

## 📸 Hasil Aplikasi (Screenshot)

### 1. Tampilan Web
<img width="1920" height="1200" alt="Screenshot 2026-01-29 135441" src="https://github.com/user-attachments/assets/faf15495-8215-4c62-b443-0a5bb05bf760" />
<img width="1920" height="1200" alt="Screenshot 2026-01-29 135608" src="https://github.com/user-attachments/assets/1b4446de-fe10-4f62-85af-47ac25c202a4" />
<img width="1920" height="1200" alt="Screenshot 2026-01-29 135613" src="https://github.com/user-attachments/assets/0bbfe956-9625-4727-bafe-5441db73b807" />


### 2. Pengujian Endpoint API
1. Admin menambahkan buku baru
   <img width="1919" height="1145" alt="Screenshot 2026-01-29 140416" src="https://github.com/user-attachments/assets/a9b7a34a-5be2-4dc5-9f69-b5eded66a993" />
   <img width="1919" height="1143" alt="Screenshot 2026-01-29 140433" src="https://github.com/user-attachments/assets/68f805ba-9096-41e7-a2d9-87db48f08228" />
   <img width="1919" height="1143" alt="Screenshot 2026-01-29 140451" src="https://github.com/user-attachments/assets/cfbb74ac-59da-499c-bfa8-7dbee9dcd169" />
2. Admin menghapus data buku
   <img width="1919" height="1144" alt="Screenshot 2026-01-29 140628" src="https://github.com/user-attachments/assets/0a5d74e0-cbcb-4b37-a5f3-95b5c7968377" />
   <img width="1919" height="1142" alt="Screenshot 2026-01-29 140644" src="https://github.com/user-attachments/assets/67511146-5d26-418b-9772-ff3b89d9324b" />
   <img width="1919" height="1148" alt="Screenshot 2026-01-29 140659" src="https://github.com/user-attachments/assets/b2886e4f-b38b-4f63-b587-831197d7d3a8" />
3. Admin mengupdate data buku
   <img width="1920" height="1200" alt="Screenshot 2026-01-28 210952" src="https://github.com/user-attachments/assets/d27ab5bc-1386-4fd5-8a12-ffd0cf6a9026" />
4. User meminjam buku
   <img width="1918" height="1144" alt="Screenshot 2026-01-29 140850" src="https://github.com/user-attachments/assets/ac4db2a8-00fa-4b4a-a54a-594afd79d51d" />
   <img width="1919" height="1144" alt="Screenshot 2026-01-29 140912" src="https://github.com/user-attachments/assets/8da29dd8-141c-4229-9993-4feceb6830d2" />
   <img width="1919" height="1144" alt="Screenshot 2026-01-29 140931" src="https://github.com/user-attachments/assets/1c39a7ca-84cf-432d-be4a-67ebc986d713" />
5. User meminjam buku yang stocknya sudah 0
    <img width="1917" height="1143" alt="Screenshot 2026-01-29 140956" src="https://github.com/user-attachments/assets/160ee3f4-55fe-4ca8-b12d-ecc846499a5e" />
   <img width="1919" height="1143" alt="Screenshot 2026-01-29 141004" src="https://github.com/user-attachments/assets/f4959847-fc6a-4254-97c9-0e286d45c80d" />
   <img width="1919" height="1142" alt="Screenshot 2026-01-29 141016" src="https://github.com/user-attachments/assets/023efca1-f601-40df-9278-278684e1c936" />
   <img width="1919" height="1144" alt="Screenshot 2026-01-29 141025" src="https://github.com/user-attachments/assets/203881c6-8b97-40d7-9415-ff68119cd248" />
6. Admin melihat history peminjaman buku
   <img width="1919" height="1147" alt="Screenshot 2026-01-29 141129" src="https://github.com/user-attachments/assets/03b5ea14-99f4-4093-8ee4-e7d4ef3e9551" />
7. Implementasi validasi sederhana
   <img width="1919" height="1144" alt="Screenshot 2026-01-29 141535" src="https://github.com/user-attachments/assets/2a6e3561-5120-4067-9e55-22344cf46a29" />


## 🛠 Fitur & Teknologi
- **Backend**: Node.js, Express.js, Sequelize ORM.
- **Frontend**: Vanilla JS, Geolocation API.
- **Fitur**: Transaksi stok atomik, pelacakan GPS, simulasi role header-based, auto-migration database.
