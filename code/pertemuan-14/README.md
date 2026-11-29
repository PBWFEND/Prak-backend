# Praktikum Pertemuan 14 — Dokumentasi API dan Integrasi Client

Contoh API perpustakaan yang menyajikan dokumen OpenAPI 3.1 pada `/openapi.json` dan menampilkan daftar endpoint pada `/docs`. Client pada `client.ts` memakai dokumen yang sama sebagai kontrak: status response diperiksa terhadap daftar status yang terdokumentasi, lalu body dicek terhadap skema sebelum data dipakai. Penyimpanan memakai `Map` agar test dapat mengosongkannya tanpa database.

## Prasyarat dan Menjalankan

- Node.js 22.12+; Node.js 24 LTS direkomendasikan.
- npm.

```bash
npm install
npm test
npm run typecheck
```

Server untuk demonstrasi manual berjalan pada port `3014`:

```bash
npm start
curl -i http://localhost:3014/openapi.json
```

Buka `http://localhost:3014/docs` untuk melihat daftar endpoint. Jalankan server pada terminal pertama, lalu jalankan client pada terminal kedua:

```bash
npm run client
```

## Struktur Berkas

| Berkas | Peran |
|:-------|:------|
| `src/docs/openapi.ts` | Dokumen OpenAPI berisi `info`, `servers`, `paths`, dan `components` |
| `src/docs/skema.ts` | Pemeriksa skema sederhana untuk `type`, `required`, batas nilai, dan `$ref` |
| `src/docs/halaman.ts` | Pembentuk halaman HTML dari dokumen yang sama |
| `src/routes/docs.routes.ts` | Route `/openapi.json` dan `/docs` |
| `client.ts` | Client yang memeriksa status dan skema sebelum memakai response |
| `tests/unit/dokumen.test.ts` | Contoh skema, batas nilai, rujukan, dan kelengkapan operasi |
| `tests/integration/integrasi.test.ts` | Kesesuaian response nyata dengan dokumen |
| `tests/helpers.ts` | Server port 0, `fetch`, pembacaan body, dan pengosongan penyimpanan |

## Alur Integrasi Client

1. Client membaca `/openapi.json` dan memastikan dokumen berbentuk objek.
2. Untuk setiap request, client memeriksa apakah status yang diterima tercantum pada operasi yang bersangkutan.
3. Body response dicek terhadap skema pada `components.schemas` memakai `$ref`.
4. Data yang lolos pemeriksaan baru dipakai; yang gagal menghentikan alur dengan pesan jelas.

## Endpoint yang Didokumentasikan

| Method dan path | Status sukses | Status error |
|:----------------|:--------------|:-------------|
| `GET /health` | 200 | — |
| `GET /api/buku` | 200 | 400 |
| `GET /api/buku/{id}` | 200 | 400, 404 |
| `POST /api/buku` | 201 | 400, 409 |
| `GET /openapi.json` | 200 | — |
| `GET /docs` | 200 | — |

## Batasan

Pemeriksa di `src/docs/skema.ts` hanya mencakup sebagian kata kunci JSON Schema. Kata kunci seperti `oneOf`, `pattern`, dan `format` tercantum pada dokumen tetapi tidak ikut diperiksa, sehingga hasil lulus tidak setara dengan validator OpenAPI penuh. Halaman `/docs` juga bukan Swagger UI; halaman ini dibentuk langsung dari dokumen supaya praktikum tetap berjalan tanpa paket tambahan. Swagger UI dapat memakai berkas JSON dari `/openapi.json` jika diperlukan pada mini project.
