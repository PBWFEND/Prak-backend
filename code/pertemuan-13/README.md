# Praktikum Pertemuan 13 — Testing REST API

Contoh test suite untuk API resource buku memakai `node:test` dan `node:assert/strict`, yaitu test runner bawaan Node.js. Test unit menguji fungsi validasi tanpa server, sedangkan test integrasi memanggil endpoint melalui request HTTP pada server sementara. Penyimpanan memakai `Map` agar setiap test dapat dikembalikan ke keadaan awal tanpa migrasi database.

## Prasyarat dan Menjalankan

- Node.js 22.12+; Node.js 24 LTS direkomendasikan.
- npm.
- Newman 6.2.3 diambil melalui `npx` saat skrip koleksi dijalankan.

```bash
npm install
npm test
npm run typecheck
```

Server untuk demonstrasi manual berjalan pada port `3013`:

```bash
npm start
curl -i http://localhost:3013/health
```

## Struktur Test

| Berkas | Jenis | Cakupan |
|:-------|:------|:--------|
| `tests/unit/validasi.test.ts` | Unit | Fungsi `validasiDataBuku` dan `validasiFilter`, tanpa server |
| `tests/integration/buku.test.ts` | Integrasi | Endpoint `/health`, `/api/buku`, `/api/buku/:id`, dan 404 |
| `tests/helpers.ts` | Pendukung | Server port 0, `fetch`, pembacaan body, dan pengosongan penyimpanan |
| `postman/perpustakaan.postman_collection.json` | Koleksi | 12 request dan script `pm.test` untuk Postman dan Newman |
| `postman/perpustakaan.postman_environment.json` | Environment | Variabel `baseUrl` untuk server demonstrasi |

## Kasus yang Diuji

| Endpoint | Kasus positif | Kasus negatif |
|:---------|:--------------|:--------------|
| `GET /health` | 200 dan `X-Request-Id` | — |
| `GET /api/buku` | Daftar kosong dan filter `minStok` | 400 untuk `minStok=abc` |
| `GET /api/buku/:id` | 200 untuk id yang ada | 400 id bukan bilangan; 404 id tidak ada |
| `POST /api/buku` | 201 untuk data lengkap | 400 body tidak valid; 400 JSON rusak; 409 duplikat |
| `GET /tidak-ada` | — | 404 dengan kode `NOT_FOUND` |

## Cara Kerja Test Integrasi

Test tidak menyalakan `server.ts`. Berkas `tests/helpers.ts` memanggil `app.listen(0, "127.0.0.1")` sehingga sistem operasi memilih port yang kosong. Setiap request dikirim dengan `fetch`, lalu body JSON diurai menjadi `unknown` sebelum diuji. Fungsi `kosongkanToko()` dipanggil pada `beforeEach` supaya urutan test tidak memengaruhi hasil.

## Koleksi Postman

Berkas `postman/perpustakaan.postman_collection.json` berisi dua belas request beserta script `pm.test`. Berkas environment hanya menetapkan `baseUrl` agar variabel koleksi tidak tertimpa nilai kosong. Variabel `judulUnik` dibentuk pada pre-request script sebelum pembuatan buku, lalu `idBuku` diambil dari response. Karena judulnya berbeda setiap kali koleksi dijalankan, koleksi dapat diulang pada server yang sama.

Jalankan server pada terminal terpisah, lalu jalankan Newman:

```bash
npm start
npm run test:postman
```

Skrip memakai `npx --yes newman@6.2.3`, sehingga Newman tidak perlu dipasang sebagai dependency proyek. Newman mencetak ringkasan dua belas request dan dua puluh assertion.

## Batasan

Penyimpanan dalam memori berlaku untuk satu proses sehingga tidak mencakup transaksi database, migrasi, atau konkurensi antarproses. Contoh ini belum menguji authentication, authorization, atau beban. Dokumentasi OpenAPI dibahas pada pertemuan berikutnya.
