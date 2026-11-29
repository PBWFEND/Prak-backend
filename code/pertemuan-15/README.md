# Kode Praktikum Pertemuan 15 — Deployment dan Finalisasi Project

Contoh API Perpustakaan yang disiapkan untuk dijalankan pada lingkungan production: konfigurasi environment tervalidasi, endpoint kesehatan, penghentian terkendali, hasil build TypeScript, serta berkas Docker.

## Prasyarat

- Node.js 22.12 atau lebih baru (diuji pada Node.js 24)
- npm 10 atau lebih baru
- Docker opsional, hanya untuk latihan image dan Compose

## Perintah

```bash
npm install          # memasang dependency
npm test             # 24 test unit dan integrasi
npm run typecheck    # pemeriksaan tipe tanpa keluaran
npm run build        # kompilasi ke dist/
npm start            # menjalankan dist/server.js pada port 3015
npm run start:dev    # menjalankan server.ts langsung (tanpa build)
npm run preflight    # memeriksa konfigurasi dan hasil build sebelum deploy
```

Menjalankan pada lingkungan production:

```bash
npm run build
NODE_ENV=production DATABASE_URL=file:./data/production.db PORT=3015 npm start
```

## Endpoint

| Method | Path | Keterangan |
|:--|:--|:--|
| GET | `/health` | Liveness: proses hidup, tidak memeriksa dependency |
| GET | `/ready` | Readiness: konfigurasi dan penyimpanan siap, 200 atau 503 |
| GET | `/api/buku` | Daftar buku, mendukung `judul` dan `minStok` |
| GET | `/api/buku/:id` | Detail buku, 404 jika tidak ada |
| POST | `/api/buku` | Membuat buku, 201, 400, atau 409 |

Setiap response memuat `requestId` dan header `X-Request-Id` yang nilainya sama.

## Struktur

```text
app.ts                     rakit middleware, route kesehatan, route resource
server.ts                  buka port, tangani SIGTERM/SIGINT, batas penutupan
scripts/preflight.ts       periksa environment, versi Node.js, hasil build
src/config/env.ts          baca dan validasi environment, samarkan DATABASE_URL
src/config/jenis.ts        tipe lingkungan dan tingkat log
src/health/kesiapan.ts     susun data liveness/readiness
src/errors/                AppError dan error handler terpusat
src/middleware/            request id, penanganan 404
src/validation/            validasi body dan query
src/service/               aturan bisnis dengan penyimpanan di memori
src/controller/            terjemahan request menjadi panggilan service
src/routes/                pemetaan endpoint
tests/                     test unit dan integrasi
Dockerfile                 build multi-stage, runtime tanpa devDependency
compose.yaml               contoh layanan tunggal dengan healthcheck
.env.example               contoh variabel lingkungan
```

## Catatan

- `DATABASE_URL` wajib ketika `NODE_ENV=production`. Contoh ini belum membuka koneksi database; variabel tersebut menjadi pemeriksaan kesiapan deployment.
- `npm run preflight` mengembalikan exit code 1 jika ada masalah, sehingga dapat dipakai sebagai langkah pipeline.
- Dockerfile memakai `node:22-alpine` dan menjalankan proses sebagai pengguna `node`. Lingkungan pengembangan yang dipakai penyusunan materi tidak memiliki Docker, sehingga image tidak diuji di sini; perintah `docker build` perlu dijalankan pada mesin dengan Docker aktif.
