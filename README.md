# Auth API - Full Features & Testing (RESTful API)

![Node.js](https://img.shields.io/badge/Node.js-v18%2B-green.svg)
![Express](https://img.shields.io/badge/Express-v5.x-blue.svg)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-blue.svg)
![Vitest](https://img.shields.io/badge/Testing-Vitest-yellow.svg)
![License](https://img.shields.io/badge/License-ISC-brightgreen.svg)

Auth API adalah layanan RESTful API untuk autentikasi dan manajemen pengguna (*User & Authentication Management*) yang dibangun dengan pendekatan **Clean Architecture**, pengujian otomatis (*Automated Testing/TDD*), dan siap untuk dideploy ke cloud platform seperti **Amazon EC2** & **Amazon RDS**.

---

## 🛠️ Fitur Utama

- 🔐 **Manajemen Pengguna (Users)**: Pendaftaran pengguna baru (*Register User*) dengan hashing kata sandi aman (`bcrypt`).
- 🔑 **Autentikasi (Authentications)**: 
  - Login dan alokasi **Access Token** & **Refresh Token** berbasis JWT (*JSON Web Token*).
  - Pembaharuan token (*Refresh Access Token*).
  - Logout (*Delete Refresh Token*).
- 🏗️ **Clean Architecture**: Pemisahan layer secara bersih (*Entities, Use Cases, Repositories, Handlers/Routes, & Infrastructure*).
- 🧪 **Automated Testing**: Unit test dan Integration test komprehensif menggunakan **Vitest** dan **Supertest**.
- 🗄️ **Database Migration**: Manajemen skema database PostgreSQL menggunakan `node-pg-migrate`.

---

## 📂 Struktur Proyek (Clean Architecture)

```text
src/
├── Applications/       # Layer Use Cases & Abstraksi Business Logic
├── Commons/            # Utilities, Exceptions, & Config
├── Domains/            # Domain Entities & Interfaces / Contract Repository
├── Infrastructures/    # Implementasi Database (PG), Security (Bcrypt, JWT), Container (DI)
│   ├── container.js   # Dependency Injection (DI) Container
│   └── http/          # Express Server setup
└── Interfaces/         # Interface HTTP Routes & Handlers
```

---

## ⚙️ Persyaratan Sistem

- **Node.js**: v18.x atau lebih baru
- **PostgreSQL**: Database server lokal / Amazon RDS

---

## 🚀 Panduan Memulai

### 1. Klon & Install Dependensi

```bash
git clone <repository-url>
cd Auth-api-Full-Features-plus-testing-test-Deployment-Restfull-Api-keAmazaon-EC2-dan-Amazon-RDS
npm install
```

### 2. Pengaturan Environment (`.env`)

Buat file `.env` di direktori utama (root) proyek dan isi variabel berikut:

```env
# Server Config
PORT=5000
HOST=localhost

# Database Config (PostgreSQL)
PGHOST=localhost
PGUSER=postgres
PGPASSWORD=secret
PGDATABASE=authapi
PGPORT=5432

# JWT Secret Keys
ACCESS_TOKEN_KEY=your_super_secret_access_key
REFRESH_TOKEN_KEY=your_super_secret_refresh_key
ACCESS_TOKEN_AGE=3000
```

Untuk kebutuhan testing, Anda juga bisa membuat file `.test.env` dengan database terpisah (misal: `PGDATABASE=authapi_test`).

### 3. Jalankan Migrasi Database

```bash
# Migrasi Database Utama
npm run migrate

# Migrasi Database Testing (opsional)
npm run migrate:test
```

### 4. Jalankan Aplikasi

```bash
# Mode Mode Pengembangan (Dev Mode with Nodemon)
npm run start:dev

# Mode Produksi
npm run start
```

Aplikasi akan berjalan di `http://localhost:5000`.

---

## 🧪 Pengujian (Testing)

Proyek ini dilengkapi dengan suite pengujian otomatis berbasis **Vitest**.

```bash
# Menjalankan seluruh pengujian sekali
npm run test

# Menjalankan pengujian dalam mode watch (otomatis saat kode berubah)
npm run test:watch

# Menjalankan linter kode (ESLint)
npm run lint
```

---

## 📌 Endpoint API

| Method | Endpoint | Deskripsi | Body Request |
|---|---|---|---|
| `POST` | `/users` | Registrasi Pengguna Baru | `{ "username": "", "password": "", "fullname": "" }` |
| `POST` | `/authentications` | Login (Mendapatkan Token) | `{ "username": "", "password": "" }` |
| `PUT` | `/authentications` | Refresh Access Token | `{ "refreshToken": "" }` |
| `DELETE` | `/authentications` | Logout (Hapus Refresh Token) | `{ "refreshToken": "" }` |

---

## ☁️ Deployment (Amazon EC2 & RDS)

1. **Amazon RDS**: Buat instance PostgreSQL di AWS RDS, izinkan akses inbound dari Security Group EC2, lalu sesuaikan nilai `PGHOST`, `PGUSER`, `PGPASSWORD`, dan `PGDATABASE` pada `.env` server EC2.
2. **Amazon EC2**:
   - SSH ke instance EC2 Linux (Ubuntu/Amazon Linux).
   - Install Node.js dan PM2 (`npm install -g pm2`).
   - Clone repositori ini, jalankan `npm install`, sesuaikan `.env`, dan jalankan `npm run migrate`.
   - Jalankan aplikasi dengan PM2: `pm2 start src/app.js --name "auth-api"`.

---

## 📄 Lisensi

Proyek ini dilisensikan di bawah [ISC License](LICENSE).
