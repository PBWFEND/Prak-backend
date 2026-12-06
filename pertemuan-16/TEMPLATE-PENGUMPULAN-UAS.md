# Template Pengumpulan Final Project UAS

Template ini membantu mahasiswa menyiapkan folder dan README untuk pengumpulan final project UAS. Gunakan sebagai kerangka: ganti semua placeholder, sesuaikan perintah dengan project yang dibuat, dan hapus bagian opsional yang tidak digunakan. Jangan mencantumkan secret atau hasil pengujian yang belum dijalankan.

## Repository dan Lokasi Project

Pilih repository GitHub sesuai kelas:

| Kelas | Repository kelas | Folder pengumpulan |
|:--|:--|:--|
| SI-VA | [PBWFEND/SI-VA-Backend](https://github.com/PBWFEND/SI-VA-Backend) | `UAS/` |
| SI-VB | [PBWFEND/SI-VB-Backend](https://github.com/PBWFEND/SI-VB-Backend) | `UAS/` |

Setiap mahasiswa menggunakan branch bernama NIM yang sudah tersedia pada repository kelas. Jangan membuat branch baru. Di branch tersebut, buat folder `UAS/` pada root repository dan salin isi project ke dalamnya. `README.md` dan `package.json` harus berada langsung di dalam `UAS/`, bukan di dalam folder bersarang lain.

```text
repository-kelas/
└── UAS/
    ├── README.md
    ├── package.json
    ├── package-lock.json
    ├── tsconfig.json
    ├── app.ts
    ├── server.ts
    ├── src/
    ├── tests/
    ├── prisma/                 # jika menggunakan Prisma
    ├── docs/
    │   └── openapi.yaml        # atau format OpenAPI yang digunakan
    ├── .env.example
    ├── .gitignore
    ├── Dockerfile              # jika menggunakan Docker
    └── compose.yaml            # jika menggunakan Docker
```

Struktur ini hanya contoh. Sesuaikan nama berkas dan folder dengan project, tetapi sertakan semua berkas yang dibutuhkan untuk memasang dependency, menyiapkan database, menguji, membangun, dan menjalankan aplikasi. Jangan sertakan `node_modules/`, `dist/`, `.env`, atau database lokal.

## Langkah Pengumpulan

1. Buka atau clone repository kelas yang sesuai dengan kelas Anda.
2. Dari root repository kelas, ambil daftar branch terbaru lalu pindah ke branch NIM yang sudah tersedia. Ganti `<nim>` dengan NIM Anda; jangan gunakan perintah untuk membuat branch baru:

   ```bash
   git fetch origin
   git switch <nim>
   ```


3. Buat folder `UAS/` pada root repository, lalu salin **isi** project ke dalamnya. Pastikan project tidak tersimpan sebagai `UAS/<nama-project>/`.
4. Dari root repository, salin `UAS/.env.example` menjadi `UAS/.env` dan isi nilai lokal yang diperlukan. Pada PowerShell, gunakan `Copy-Item UAS\.env.example UAS\.env`; pada shell Bash, gunakan `cp UAS/.env.example UAS/.env`. Jangan commit `.env` atau nilai secret.
5. Dari root repository, masuk ke folder project dan jalankan pemeriksaan:

   ```bash
   cd UAS
   npm ci
   ```

   Jika project memerlukan migration atau seed database, jalankan perintah yang dijelaskan pada README sebelum pengujian. Setelah itu, jalankan:

   ```bash
   npm run typecheck
   npm test
   npm run build
   npm start
   ```

   Biarkan server berjalan saat memeriksa endpoint dari terminal atau client lain. Setelah pemeriksaan selesai, hentikan server dengan `Ctrl+C`.

6. Isi README menggunakan kerangka di bawah. Catat hanya hasil yang benar-benar diperoleh saat menjalankan test dan perintah project.
7. Dari root repository kelas, periksa perubahan dengan `git status`. Pastikan tidak ada secret, `.env`, database lokal, `node_modules/`, atau `dist/` yang akan dikirim.
8. Tambahkan hanya folder tugas Anda, lalu commit dan push branch:

   ```bash
   git add UAS
   git commit -m "submit UAS <nim>"
   git push origin <nim>
   ```

## Template README Project UAS

Salin seluruh kerangka berikut ke `UAS/README.md`. Ganti teks dalam tanda kurung siku dengan informasi project Anda dan hapus bagian opsional yang tidak digunakan.

Contoh praktikum menggunakan SQLite sebagai database. Jika project Anda menggunakan PostgreSQL atau database lain, tuliskan prasyarat layanan database, provider/driver yang dipakai, konfigurasi environment, langkah migration dan seed, serta cara menjalankan test. Untuk Prisma, pastikan provider pada schema dan migration sesuai dengan database yang dipilih; jangan hanya mengganti nilai `DATABASE_URL` tanpa menyiapkan migration dan menguji ulang aplikasi.

````markdown
# [Nama Project] — Final Project Backend

## Identitas

| Informasi | Isi |
|:--|:--|
| Nama | [Nama lengkap] |
| NIM | [NIM] |
| Kelas | [SI-VA atau SI-VB] |
| Lokasi folder | `UAS/` pada branch `<nim>` |

## Ringkasan Project

- **Masalah yang ditangani:** [Jelaskan masalah secara singkat.]
- **Pengguna atau pihak yang dilayani:** [Sebutkan pengguna project.]
- **Tujuan aplikasi:** [Jelaskan fungsi utama aplikasi.]
- **Batasan project:** [Tuliskan cakupan yang belum ditangani.]

## Tahap Pengembangan Project

- **Pertemuan 1–7 — Fondasi:** [Jelaskan fondasi runtime, HTTP/API, struktur aplikasi, dan database yang digunakan.]
- **Pertemuan 8 — Mini project:** [Jelaskan mini project yang menjadi pengalaman dasar; nyatakan apakah final project melanjutkannya atau menggunakan use case baru.]
- **Pertemuan 9–15 — Pengembangan:** [Jelaskan penerapan authentication, authorization, keamanan, error handling, logging, dan testing serta dokumentasi API. Deployment online atau Docker dapat dicatat jika Anda memilih bereksperimen.]

## Fitur dan Teknologi

- **Fitur utama:** [Daftar fitur yang benar-benar tersedia.]
- **Teknologi:** [Node.js, Express.js, database, ORM, dan versi yang digunakan.]
- **Prasyarat:** [Versi Node.js dan perangkat lunak lain yang diperlukan.]

## Menyiapkan dan Menjalankan Project

1. Pastikan prasyarat di atas sudah tersedia.
2. Pasang dependency:

   ```bash
   npm ci
   ```

3. Salin `.env.example` menjadi `.env`, lalu isi nilai lokal yang diperlukan. Jangan commit `.env`.
4. Siapkan database dan data awal:

   ```bash
   [perintah migration atau seed, jika diperlukan]
   ```

5. Jalankan pemeriksaan dan build:

   ```bash
   npm run typecheck
   npm test
   npm run build
   ```

6. Jalankan aplikasi:

   ```bash
   npm start
   ```

## Konfigurasi Environment

| Nama variabel | Tujuan | Wajib |
|:--|:--|:--:|
| `[NAMA_VARIABEL]` | [Kegunaan variabel sesuai `.env.example`] | [Ya/Tidak] |

Jangan cantumkan nilai secret pada tabel ini. Nilai lokal diatur pada `.env`, sedangkan `.env.example` berisi nama variabel dan contoh nonrahasia.

## Endpoint Utama

| Method | Path | Authentication/Role | Fungsi | Status penting |
|:--|:--|:--|:--|:--|
| `[GET/POST/...]` | `[path endpoint]` | `[Publik atau role]` | [Fungsi endpoint] | `[status code]` |

Dokumentasi API: [tautan relatif ke file OpenAPI atau URL dokumentasi].

## Struktur dan Arsitektur

Jelaskan alur request sesuai pembagian komponen pada project Anda. Ganti nama komponen pada diagram contoh berikut agar sama dengan implementasi; hapus atau tambahkan bagian jika arsitektur project berbeda.

```mermaid
flowchart LR
    Client["Client"] --> RequestLog["Logging middleware<br/>requestId"]
    RequestLog --> Router["Express Router"]
    Router --> Middleware["Middleware<br/>validasi/auth jika diperlukan"]
    Middleware --> Controller["Controller"]
    Controller --> Service["Service"]
    Service --> ORM["ORM / data access"]
    ORM --> Database[("Database")]
    Controller --> Success["Success response"]
    Controller -. error .-> ErrorHandler["Central error handler"]
    Service -. error .-> ErrorHandler
    ErrorHandler --> ErrorResponse["Error response"]
```

## Pengujian

| Perintah atau skenario | Hasil aktual |
|:--|:--|
| `npm run typecheck` | [Lulus/Gagal; catat hasil aktual] |
| `npm test` | [Jumlah test lulus/gagal sesuai keluaran] |
| `npm run build` | [Lulus/Gagal; catat hasil aktual] |
| [Skenario positif] | [Status dan hasil aktual] |
| [Skenario negatif] | [Status dan hasil aktual] |

## Keamanan dan Keandalan

- **Validasi:** [Aturan masukan dan respons untuk masukan tidak valid.]
- **Authentication/authorization:** [Cara kerja atau alasan jika tidak relevan.]
- **Error handling dan logging:** [Format error serta penggunaan `requestId`, jika tersedia.]
- **Health check:** [Endpoint atau pemeriksaan kesehatan yang digunakan.]
- **Rahasia:** [Jelaskan cara menyimpan secret tanpa mencantumkan nilainya.]

## Deployment (Opsional)

[Jika melakukan eksperimen deployment, jelaskan platform, konfigurasi, dan batasan free tier. Jika tidak, Anda dapat menuliskan bahwa deployment online tidak dilakukan karena bersifat opsional.]

Referensi untuk eksperimen: [Render Free Web Service](https://render.com/docs/your-first-deploy) dan [Supabase Free PostgreSQL](https://supabase.com/pricing). Periksa batasan terbaru pada [Render Free](https://render.com/docs/free) dan [kebijakan jeda project Free Supabase](https://supabase.com/docs/guides/platform/free-project-pausing). Layanan free tier hanya untuk pembelajaran; jangan menyimpan data penting atau rahasia di sana.

Jika memilih menggunakan Docker, cantumkan cara menjalankan `Dockerfile` dan `compose.yaml`. Docker bukan persyaratan UAS.

## Keputusan Teknis dan Retrospektif

- **Keputusan:** [Keputusan teknis yang dibuat.]
- **Alasan:** [Mengapa keputusan tersebut dipilih.]
- **Konsekuensi atau batasan:** [Dampak dan batas yang diketahui.]
- **Perbaikan berikutnya:** [Perbaikan yang akan dilakukan jika project dilanjutkan.]

## Penggunaan AI

[Nyatakan apakah AI digunakan. Jika digunakan, jelaskan bagian yang dibantu dan cara Anda memeriksa hasilnya.]
````

## Contoh Pengisian README (Ilustrasi)
Nama dan domain final project bebas dipilih. Mahasiswa boleh melanjutkan mini project Pertemuan 8 atau memilih use case baru; mini project tersebut bukan topik wajib. Contoh berikut menggunakan project fiktif **API Inventaris Barang** untuk memperlihatkan pengembangan bertahap: fondasi pada Pertemuan 1–7, mini project pada Pertemuan 8, lalu pengembangan fitur dan kualitas pada Pertemuan 9–15. Topik yang sama boleh dipilih mahasiswa lain, tetapi implementasi dan dokumen harus dikerjakan secara individual. Nama, teknologi, endpoint, hasil pengujian, dan keputusan di bawah hanya ilustrasi. Ganti semuanya dengan informasi project Anda dan catat hasil pengujian yang benar-benar Anda peroleh.

Berikut isi `UAS/README.md` yang sudah terisi. Salin bagian di dalam blok berikut, lalu ganti setiap keterangan ilustratif.

````markdown
# API Inventaris Barang — Contoh Final Project Backend

## Identitas

| Informasi | Isi |
|:--|:--|
| Nama | Contoh Mahasiswa |
| NIM | Contoh NIM — ganti dengan NIM Anda |
| Kelas | SI-VA — contoh |
| Lokasi folder | `UAS/` pada branch `<nim>` |

## Ringkasan Project

- **Masalah yang ditangani:** Pencatatan barang dan perubahan stok masih dilakukan secara manual sehingga riwayat stok sulit ditelusuri.
- **Pengguna atau pihak yang dilayani:** Administrator dan petugas gudang.
- **Tujuan aplikasi:** Menyediakan API untuk mengelola barang, kategori, akun pengguna, dan mutasi stok.
- **Batasan project:** Contoh ini belum mencakup integrasi dengan sistem akuntansi atau aplikasi mobile.

## Tahap Pengembangan Project

- **Pertemuan 1–7 — Fondasi:** Project dimulai dengan pemahaman runtime Node.js, HTTP, dan struktur API. Endpoint dan operasi CRUD disusun, lalu data barang dan kategori disimpan menggunakan SQLite.
- **Pertemuan 8 — Mini project:** Mini project awal berupa API inventaris sederhana untuk melihat, menambah, memperbarui, dan menghapus data barang.
- **Pertemuan 9–15 — Pengembangan:** Mini project dilengkapi authentication menggunakan JWT, authorization berbasis role, validasi dan pengamanan masukan, error handling terpusat, logging dengan `requestId`, test, dan dokumentasi OpenAPI. Deployment dengan Docker dicoba sebagai eksperimen opsional.

## Fitur dan Teknologi

- **Fitur utama:** Login pengguna, pengelolaan barang dan kategori, pencatatan barang masuk/keluar, serta pemeriksaan stok.
- **Teknologi:** Node.js 22.12, Express.js 5, TypeScript, SQLite, dan Prisma ORM.
- **Prasyarat:** Node.js 22.12 dan npm. Contoh ini menggunakan SQLite sehingga tidak memerlukan server database terpisah. Jika memilih PostgreSQL, sediakan server PostgreSQL dan konfigurasi koneksinya.

## Menyiapkan dan Menjalankan Project

1. Pastikan Node.js 22.12 dan npm tersedia.
2. Pasang dependency:

   ```bash
   npm ci
   ```

3. Salin `.env.example` menjadi `.env`, lalu isi konfigurasi lokal. Jangan commit `.env`.
4. Siapkan database. Contoh ini memakai SQLite; migration membuat atau memperbarui berkas database sesuai konfigurasi Prisma. Jika menggunakan PostgreSQL, pastikan server tersedia dan `DATABASE_URL` menunjuk ke database tersebut sebelum menjalankan migration.

   ```bash
   npx prisma migrate deploy
   npm run db:seed
   ```

5. Jalankan pemeriksaan dan build:

   ```bash
   npm run typecheck
   npm test
   npm run build
   ```

6. Jalankan aplikasi:

   ```bash
   npm start
   ```

## Konfigurasi Environment

| Nama variabel | Tujuan | Wajib |
|:--|:--|:--:|
| `DATABASE_URL` | SQLite: `file:./dev.db`; PostgreSQL: `postgresql://USER:PASSWORD@HOST:5432/DB?schema=public` | Ya |
| `JWT_SECRET` | Kunci penandatanganan token JWT | Ya |
| `PORT` | Port aplikasi; contoh nilai nonrahasia: `3016` | Tidak |

Nilai rahasia hanya disimpan pada `.env` lokal atau secret manager deployment. `.env.example` mencantumkan nama variabel tanpa nilai rahasia.

## Endpoint Utama

| Method | Path | Authentication/Role | Fungsi | Status penting |
|:--|:--|:--|:--|:--|
| `POST` | `/api/auth/login` | Publik | Memeriksa kredensial dan memberikan token | `200`, `401` |
| `GET` | `/api/items` | Administrator/Petugas | Menampilkan daftar barang | `200`, `401`, `403` |
| `POST` | `/api/items` | Administrator | Menambahkan barang baru | `201`, `400`, `409` |
| `POST` | `/api/stock-movements` | Administrator/Petugas | Mencatat barang masuk atau keluar | `201`, `400`, `404` |
| `GET` | `/health` | Publik | Memeriksa liveness aplikasi | `200` |

Dokumentasi API: [`docs/openapi.yaml`](./docs/openapi.yaml).

## Struktur dan Arsitektur

Request dari client melewati middleware logging untuk memperoleh `requestId`, kemudian diteruskan ke router Express.js. Route yang memerlukan akses terbatas melewati middleware authentication dan authorization. Controller meneruskan operasi ke service, yang menjalankan aturan bisnis dan mengakses SQLite melalui Prisma. Hasil dikirim kembali sebagai response; error diteruskan ke error handler terpusat.

```mermaid
flowchart LR
    Client["Client"] --> RequestLog["Logging middleware<br/>requestId"]
    RequestLog --> Router["Express Router"]
    Router --> Auth["Authentication / authorization middleware<br/>pada route tertentu"]
    Auth --> Controller["Item controller"]
    Controller --> Service["Item service"]
    Service --> Prisma["Prisma ORM"]
    Prisma --> Database[("SQLite")]
    Database --> Prisma
    Prisma --> Service
    Service --> Controller
    Controller --> Success["Success response"]
    Controller -. error .-> ErrorHandler["Central error handler"]
    Service -. error .-> ErrorHandler
    ErrorHandler --> ErrorResponse["Error response"]
```

## Pengujian

> Hasil berikut hanya contoh pengisian, bukan hasil pengujian project Anda. Ganti setelah menjalankan perintah dan skenario pada project sendiri.

| Perintah atau skenario | Contoh hasil (fiktif; ganti setelah verifikasi) |
|:--|:--|
| `npm run typecheck` | Lulus — contoh; verifikasi pada project Anda |
| `npm test` | 18 test lulus, 0 gagal — contoh; ganti sesuai keluaran aktual |
| `npm run build` | Lulus — contoh; verifikasi pada project Anda |
| Menambah barang dengan data valid | `201 Created` — contoh hasil |
| Menambah barang dengan SKU duplikat | `409 Conflict` — contoh hasil |
| Mencatat mutasi untuk barang yang tidak tersedia | `404 Not Found` — contoh hasil |

## Keamanan dan Keandalan

- **Validasi:** SKU wajib unik, jumlah mutasi harus positif, dan data wajib diperiksa sebelum diproses.
- **Authentication/authorization:** Pengguna masuk melalui endpoint login dan menggunakan JWT. Administrator mengelola barang, sedangkan petugas dapat melihat barang dan mencatat mutasi stok.
- **Error handling dan logging:** Error menggunakan bentuk response yang konsisten. Log mencatat `requestId` tanpa menyimpan token atau kredensial.
- **Health check:** `GET /health` melaporkan liveness aplikasi.
- **Rahasia:** `JWT_SECRET` dan kredensial database tidak disimpan di repository; deployment menggunakan secret manager atau environment variable.

## Deployment (Opsional)

Sebagai eksperimen opsional, contoh ini tidak melakukan deployment online dan menggunakan SQLite untuk menjalankan project secara lokal. Jika ingin bereksperimen dengan layanan hosting yang filesystem-nya sementara, jangan mengandalkan berkas SQLite lokal untuk menyimpan data secara persisten. Salah satu alternatif adalah menggunakan PostgreSQL terkelola, misalnya Supabase Free; sesuaikan provider Prisma, `DATABASE_URL`, dan migration, lalu uji ulang project. Docker dan deployment online bukan persyaratan UAS.

## Keputusan Teknis dan Retrospektif

- **Keputusan:** SQLite digunakan untuk menyimpan barang, kategori, pengguna, dan mutasi stok; Prisma digunakan untuk akses database dan migration.
- **Alasan:** SQLite memudahkan project dijalankan secara lokal tanpa menyiapkan server database terpisah, sementara kebutuhan relasi dan transaksi tetap dapat dipenuhi.
- **Konsekuensi atau batasan:** Perubahan skema memerlukan migration. Jika database diganti ke PostgreSQL, provider dan migration perlu disesuaikan serta diuji kembali. Contoh ini belum menerapkan sinkronisasi stok dengan sistem eksternal.
- **Perbaikan berikutnya:** Menambah laporan stok berkala dan pengujian beban untuk endpoint daftar barang.

## Penggunaan AI

Contoh ini menggunakan AI untuk menyusun draf dokumentasi OpenAPI. Draf dibandingkan dengan route dan response aktual, lalu setiap endpoint diperiksa melalui test sebelum dokumentasi digunakan.
````

## Catatan Penutup

Sebelum push final, periksa kembali tiga hal yang paling sering terlewat: perintah `npm ci` sampai `npm start` benar-benar dapat dijalankan pada clone baru, seluruh variabel pada `.env.example` benar-benar dibaca kode, dan setiap angka hasil pengujian pada README berasal dari keluaran yang benar-benar diperoleh. Bagian opsional seperti Docker dan deployment online boleh dihapus jika tidak digunakan.

