# Pertemuan 13 — Testing REST API

| | |
|:--|:--|
| **Minggu** | 13 |
| **Tanggal** | Senin, 7 Desember 2026 (SI-VA) / Selasa, 8 Desember 2026 (SI-VB) |
| **CPMK** | CPMK118 |
| **Model Pembelajaran** | Case Based Learning / Problem Based Learning |
| **Stack** | Node.js 22.12+, Express.js 5, TypeScript, `node:test`, `node:assert/strict` |

> **Catatan penting:** Pada Pertemuan 12, Anda menambahkan `AppError`, error handler terpusat, logging terstruktur, dan konfigurasi tervalidasi agar API tetap dapat dipahami dan dipulihkan saat terjadi kegagalan. Pada pertemuan ini, Anda memeriksa apakah perilaku itu masih benar setelah kode diubah. Pengujian otomatis menjawab satu pertanyaan yang tidak dapat dijawab oleh pembacaan kode saja: apakah endpoint masih menghasilkan status, bentuk response, dan aturan bisnis yang diharapkan? Anda akan memakai test unit dan test integrasi, lalu menyusun kumpulan kasus uji positif dan negatif untuk endpoint utama.

---

## Daftar Isi

- [Pertemuan 13 — Testing REST API](#pertemuan-13--testing-rest-api)
  - [Daftar Isi](#daftar-isi)
  - [1. Keterkaitan Pertemuan dengan RPS OBE](#1-keterkaitan-pertemuan-dengan-rps-obe)
  - [2. Capaian Pembelajaran Pertemuan](#2-capaian-pembelajaran-pertemuan)
  - [3. Pemantik Kasus: Perubahan Kecil yang Merusak Endpoint Lama](#3-pemantik-kasus-perubahan-kecil-yang-merusak-endpoint-lama)
  - [4. Lapisan Pengujian REST API](#4-lapisan-pengujian-rest-api)
  - [5. Test Runner Bawaan Node.js](#5-test-runner-bawaan-nodejs)
  - [6. Test Unit untuk Fungsi Validasi](#6-test-unit-untuk-fungsi-validasi)
  - [7. Assertion yang Bermakna](#7-assertion-yang-bermakna)
  - [8. Menyiapkan Aplikasi untuk Test Integrasi](#8-menyiapkan-aplikasi-untuk-test-integrasi)
  - [9. Isolasi Data dan Determinism](#9-isolasi-data-dan-determinism)
  - [10. Test Integrasi Jalur Sukses](#10-test-integrasi-jalur-sukses)
  - [11. Test Integrasi Jalur Kegagalan](#11-test-integrasi-jalur-kegagalan)
  - [12. Kontrak Response dan Korelasi Request](#12-kontrak-response-dan-korelasi-request)
  - [13. Alur Perbaikan Regresi](#13-alur-perbaikan-regresi)
  - [14. Menjalankan Seluruh Suite dan Membaca Hasil](#14-menjalankan-seluruh-suite-dan-membaca-hasil)
    - [Koleksi Postman dengan Newman](#koleksi-postman-dengan-newman)
  - [15. Merancang Daftar Kasus Uji dari Peta Kegagalan](#15-merancang-daftar-kasus-uji-dari-peta-kegagalan)
  - [16. Kesalahan Umum](#16-kesalahan-umum)
  - [17. Batasan Implementasi](#17-batasan-implementasi)
  - [18. Aktivitas Kelompok](#18-aktivitas-kelompok)
  - [19. Latihan Individu](#19-latihan-individu)
  - [20. Pemanfaatan AI sebagai Coding Assistant](#20-pemanfaatan-ai-sebagai-coding-assistant)
  - [21. Kuis Formatif](#21-kuis-formatif)
  - [22. Output Pembelajaran — Tugas Test Suite Endpoint Utama](#22-output-pembelajaran--tugas-test-suite-endpoint-utama)
    - [Cara Pengumpulan — Push ke Repository GitHub Kelas](#cara-pengumpulan--push-ke-repository-github-kelas)
  - [23. Rubrik Tugas Test Suite](#23-rubrik-tugas-test-suite)
  - [24. Persiapan menuju Pertemuan 14](#24-persiapan-menuju-pertemuan-14)
  - [Lampiran: Kode Referensi](#lampiran-kode-referensi)

---

## 1. Keterkaitan Pertemuan dengan RPS OBE

Pertemuan 13 membuka fase **Quality dan Delivery** pada CPMK118. Setelah API dapat diamankan dan kegagalan ditangani secara terpusat, pengujian otomatis dipakai untuk memeriksa apakah perilaku itu tetap konsisten. Test suite menjadi dasar bagi dokumentasi API pada Pertemuan 14 dan proses deployment pada Pertemuan 15, karena perubahan pada kedua tahap itu perlu diverifikasi tanpa menguji setiap endpoint secara manual.

```mermaid
timeline
    title Posisi Pertemuan 13 dalam Peta 16 Minggu
    section API Core
        Minggu 4-5 : Express.js dan RESTful API
        Minggu 6-7 : Database, ORM, dan CRUD
        Minggu 8 : UTS Mini Project
    section Keamanan dan Keandalan
        Minggu 9 : Authentication dan password hashing
        Minggu 10 : JWT dan authorization
        Minggu 11 : Keamanan backend dan API
        Minggu 12 : Error handling, logging, konfigurasi
    section Quality dan Delivery
        Minggu 13 : Testing REST API (pertemuan ini)
        Minggu 14-15 : Dokumentasi API dan deployment
        Minggu 16 : UAS Final Project
```

## 2. Capaian Pembelajaran Pertemuan

| No. | Kemampuan | Indikator |
| :-: | --------- | --------- |
| 1 | Menjelaskan lapisan pengujian API | Membedakan test unit, test integrasi, dan test end-to-end beserta cakupannya |
| 2 | Menulis test unit dengan `node:test` | Fungsi validasi diuji tanpa server, database, atau jaringan |
| 3 | Memakai assertion yang tepat | Memilih `equal`, `deepEqual`, dan `throws` sesuai bentuk data yang diuji |
| 4 | Menyiapkan aplikasi untuk test integrasi | `app` diekspor tanpa `listen()`, lalu dijalankan pada port `0` |
| 5 | Menulis kasus positif dan negatif | Satu endpoint memiliki pengujian sukses, validasi gagal, dan data tidak ditemukan |
| 6 | Menjaga isolasi dan determinisme test | `beforeEach` mengembalikan keadaan awal sehingga urutan test tidak berpengaruh |
| 7 | Memeriksa kontrak response | Test memeriksa status, `code`, `details`, dan `requestId`, bukan hanya status |
| 8 | Menindaklanjuti kegagalan test | Perubahan kode dibuktikan oleh test yang gagal lebih dulu, lalu lulus setelah diperbaiki |

## 3. Pemantik Kasus: Perubahan Kecil yang Merusak Endpoint Lama

Seorang mahasiswa mengubah aturan stok pada mini project dari `stok >= 0` menjadi `stok > 0` agar barang habis tidak dapat disimpan. Perubahan itu terlihat wajar, tetapi endpoint `POST /api/buku` yang selama ini menerima `stok: 0` mulai mengembalikan `400`, sehingga client yang mengirim data buku baru dengan stok kosong berhenti berfungsi. Tidak ada yang menyadari perubahan tersebut sampai saat demonstrasi.

Diskusikan: mengapa pembacaan kode tidak cukup untuk mendeteksi perubahan ini? Assertion apa yang seharusnya sudah ada sebelum perubahan dilakukan, sehingga kegagalan muncul di komputer pengembang, bukan di hadapan pengguna? Mengapa test perlu memeriksa kode error dan bentuk response, bukan hanya status `200`?

## 4. Lapisan Pengujian REST API

Luas cakupan dan kecepatan membedakan tiga lapisan pengujian API.

| Lapisan | Yang diuji | Kecepatan | Contoh pada praktikum ini |
|:--------|:-----------|:----------|:--------------------------|
| Unit | Satu fungsi atau kelas secara terpisah | Paling cepat | `validasiDataBuku`, `validasiFilter` |
| Integrasi | Beberapa lapisan yang bekerja bersama, misalnya route, controller, service, dan error handler | Sedang | Request HTTP ke `app` pada port sementara |
| End-to-end | Seluruh sistem termasuk database, authentication, dan client | Paling lambat | Belum tercakup dalam contoh ini |

```mermaid
flowchart LR
    A[Test unit<br/>fungsi validasi] --> B[Test integrasi<br/>route dan middleware]
    B --> C[Test end-to-end<br/>sistem lengkap]
    A --- D[Cakupan sempit<br/>lokasi kegagalan jelas]
    B --- E[Cakupan menengah<br/>kontrak HTTP teruji]
    C --- F[Cakupan luas<br/>biaya dan waktu lebih besar]
```

Ketiga lapisan saling melengkapi karena test unit menunjukkan fungsi mana yang salah, sedangkan test integrasi menunjukkan apakah kegagalan fungsi itu berubah menjadi status dan response yang benar. Test end-to-end menjawab apakah sistem secara keseluruhan dapat dipakai, tetapi memerlukan lingkungan yang lebih lengkap.

## 5. Test Runner Bawaan Node.js

Node.js menyediakan `node:test` sebagai test runner dan `node:assert/strict` sebagai pustaka assertion. Keduanya termasuk module bawaan, sehingga test dapat dijalankan tanpa memasang kerangka penguji tambahan. Antarmuka grafis tersedia melalui Postman; koleksi request yang sama dapat dijalankan dari terminal dengan Newman.

```json
{
  "scripts": {
    "test": "node --experimental-strip-types --test tests/unit/validasi.test.ts tests/integration/buku.test.ts",
    "typecheck": "tsc --noEmit"
  }
}
```

Sebuah test memakai `describe` untuk mengelompokkan kasus dan `it` untuk satu keadaan yang diuji:

```typescript
import assert from "node:assert/strict";
import { describe, it } from "node:test";

describe("validasiFilter", () => {
  it("menerima minStok berupa teks bilangan", () => {
    assert.deepEqual(validasiFilter({ minStok: "3" }), { minStok: 3 });
  });
});
```

Nama `describe` dan `it` ditulis dalam bahasa Indonesia yang menjelaskan perilaku, sehingga ketika test gagal nama itulah yang muncul pada keluaran dan memberi petunjuk langsung tentang aturan yang dilanggar.

## 6. Test Unit untuk Fungsi Validasi

Fungsi validasi pada praktikum ini menerima data mentah dan mengembalikan objek bersih, atau melempar `AppError` jika ada `field` yang tidak valid. Karena tidak membaca berkas, jaringan, atau waktu, fungsi ini dapat diuji secara langsung.

```typescript
const judul = typeof record.judul === "string" ? record.judul.trim() : "";
const penulis = typeof record.penulis === "string" ? record.penulis.trim() : "";
const stok = typeof stokMentah === "number" && Number.isSafeInteger(stokMentah) && stokMentah >= 0
  ? stokMentah
  : undefined;
```

Berikut contoh test untuk jalur sukses dan jalur gagal:

```typescript
it("menerima data lengkap dan membuang spasi di sekitar teks", () => {
  const hasil = validasiDataBuku({
    judul: "  Clean Code  ",
    penulis: " Robert Martin ",
    stok: 5,
  });
  assert.deepEqual(hasil, { judul: "Clean Code", penulis: "Robert Martin", stok: 5 });
});

it("mengumpulkan beberapa kesalahan dalam satu AppError", () => {
  assert.throws(
    () => validasiDataBuku({ judul: "", penulis: "" }),
    (galat: unknown) => {
      assert.ok(galat instanceof AppError);
      assert.equal(galat.code, "VALIDATION_ERROR");
      assert.deepEqual(galat.details, ["judul wajib diisi", "penulis wajib diisi"]);
      return true;
    },
  );
});
```

Test kedua tidak hanya memeriksa bahwa error terjadi, tetapi juga memeriksa kode error dan daftar `details`, sehingga perubahan pada urutan atau isi pesan validasi segera terlihat.

## 7. Assertion yang Bermakna

Assertion yang baik menolak perubahan yang tidak diinginkan tanpa menolak perubahan yang memang sah. Tabel berikut merangkum pilihan yang dipakai pada praktikum ini.

| Kebutuhan | Assertion | Alasan |
|:----------|:----------|:-------|
| Membandingkan angka atau teks tunggal | `assert.equal` | Perbandingan langsung dan pesan kegagalan jelas |
| Membandingkan objek atau array | `assert.deepEqual` | Isi struktur diperiksa, bukan hanya identitas objek |
| Memastikan fungsi melempar error | `assert.throws` | Jenis error dan isinya dapat diperiksa di dalam fungsi penguji |
| Memastikan nilai memenuhi pola | `assert.match` | Cocok untuk `X-Request-Id` berbentuk UUID |
| Memastikan array tersedia | `assert.ok(Array.isArray(...))` | Menyaring bentuk data sebelum indeks dibaca |

Hindari `assert.ok(true)` atau assertion yang selalu benar. Hindari pula membandingkan teks pesan error yang mudah berubah karena penyuntingan bahasa. Kode error seperti `VALIDATION_ERROR` dan `CONFLICT` adalah kontrak yang jauh lebih stabil.

## 8. Menyiapkan Aplikasi untuk Test Integrasi

Test integrasi memanggil endpoint melalui HTTP, tetapi tidak perlu menyalakan server pada port tetap. Pemisahan dilakukan dengan mengekspor `app` dari `app.ts`, sedangkan `server.ts` hanya bertugas memanggil `listen()`.

```mermaid
sequenceDiagram
    participant T as Test
    participant H as helpers.ts
    participant A as Express app
    participant R as Router dan service
    T->>H: mulaiApp()
    H->>A: app.listen(0, "127.0.0.1")
    A-->>H: port sementara
    H-->>T: baseUrl
    T->>A: fetch(baseUrl + "/api/buku")
    A->>R: route, controller, service
    R-->>A: data atau AppError
    A-->>T: status, header, body JSON
    T->>H: hentikanApp(server)
```

Port `0` membuat sistem operasi memilih port yang kosong, sehingga bentrok dapat dihindari ketika beberapa berkas test dijalankan secara bersamaan oleh test runner. Setelah seluruh kasus dalam satu berkas selesai, server ditutup melalui `server.close()`.

```typescript
const server = app.listen(0, "127.0.0.1");
await once(server, "listening");
const alamat = server.address();
if (alamat === null || typeof alamat === "string") {
  throw new Error("Alamat server tidak tersedia");
}
return { server, baseUrl: `http://127.0.0.1:${alamat.port}` };
```

## 9. Isolasi Data dan Determinism

Hasil test tidak boleh bergantung pada test sebelumnya; pada contoh ini, service menyimpan buku dalam `Map`, lalu `bersihkanToko()` sebagai alias `kosongkanToko()` dipanggil pada `beforeEach`.

```typescript
beforeEach(() => {
  bersihkanToko();
});
```

Tanpa langkah ini, test yang membuat buku lebih dulu akan memengaruhi test yang mengharapkan daftar kosong, sehingga suite dapat lulus ketika dijalankan berurutan tetapi gagal ketika dijalankan sebagian. Sifat ini disebut determinisme: dengan keadaan awal yang sama, hasil test selalu sama.

Pada aplikasi yang memakai database, pengganti `kosongkanToko()` dapat berupa transaksi yang digulung kembali setelah setiap test, atau database khusus untuk test yang dihapus sebelum suite dijalankan. Pola `beforeEach` tetap sama.

## 10. Test Integrasi Jalur Sukses

Kasus positif memeriksa apakah alur normal berjalan sesuai kontrak. Tiga contoh berikut menguji kesehatan aplikasi, pembuatan data, dan penyaringan daftar.

```typescript
const balasan = await buatBuku();
const isi = sebagaiObjek(balasan.body);

assert.equal(balasan.status, 201);
assert.equal(isi.success, true);
assert.deepEqual(isi.data, { id: 1, judul: "Clean Code", penulis: "Robert Martin", stok: 5 });
assert.equal(typeof isi.requestId, "string");
```

Test penyaringan menyiapkan dua buku dengan stok berbeda, lalu meminta `?minStok=3`. Assertion memeriksa bahwa yang dikembalikan hanya buku yang stoknya memenuhi syarat, sehingga test memeriksa status `200` sekaligus hasil dari aturan bisnisnya.

## 11. Test Integrasi Jalur Kegagalan

Kasus negatif memeriksa apakah aplikasi menolak masukan yang salah dengan status dan kode yang tepat; tanpa kasus ini, perubahan pada error handler dapat mengirim `200` untuk kegagalan tanpa terdeteksi.

| Skenario | Status | Kode error | Assertion utama |
|:---------|:------:|:-----------|:----------------|
| Judul dan penulis kosong | 400 | `VALIDATION_ERROR` | `details` berisi dua pesan |
| Judul dan penulis sama dengan data lama | 409 | `CONFLICT` | `success` bernilai `false` |
| Id tidak ditemukan | 404 | `NOT_FOUND` | Kode error tetap stabil |
| Id bukan bilangan | 400 | `VALIDATION_ERROR` | Parameter ditolak sebelum service dipanggil |
| `minStok=abc` | 400 | `VALIDATION_ERROR` | Query tidak menghasilkan `NaN` |
| Body JSON rusak | 400 | `VALIDATION_ERROR` | Error body parser dipetakan, bukan `500` |

Contoh pengujian duplikat:

```typescript
await buatBuku();
const balasan = await kirim(baseUrl, "/api/buku", jsonPost({
  judul: "clean code",
  penulis: "robert martin",
  stok: 1,
}));
const isi = sebagaiObjek(balasan.body);

assert.equal(balasan.status, 409);
assert.equal(isi.code, "CONFLICT");
```

Perbandingan duplikat memakai huruf kecil, sehingga `clean code` dan `Clean Code` dianggap sama. Test ini menjaga aturan tersebut tetap berlaku setelah kode service diubah.

## 12. Kontrak Response dan Korelasi Request

Setiap response, baik sukses maupun gagal, membawa `requestId` yang juga dikirim sebagai header `X-Request-Id`. Test memeriksa bahwa keduanya sama, sehingga penelusuran log dari Pertemuan 12 tetap dapat diandalkan.

```typescript
const balasan = await kirim(baseUrl, "/health");
const isi = sebagaiObjek(balasan.body);
const headerId = balasan.headers.get("x-request-id") ?? "";

assert.match(headerId, /^[0-9a-f-]{36}$/);
assert.equal(isi.requestId, headerId);
```

Kontrak response mencakup lima bagian yang diuji: `success` sebagai penanda hasil, `code` sebagai pengenal kegagalan yang stabil, `message` untuk dibaca manusia, `details` untuk daftar kesalahan validasi, dan `requestId` untuk korelasi. Test memeriksa bagian yang menentukan perilaku program, bukan gaya bahasa pada `message`.

## 13. Alur Perbaikan Regresi

Regresi adalah kegagalan pada fitur yang sebelumnya berfungsi. Alur yang dipakai pada praktikum ini dimulai dari test yang gagal, bukan dari perbaikan kode.

```mermaid
flowchart TD
    A[Perilaku lama berubah] --> B[Tulis test yang menangkap perilaku itu]
    B --> C[Jalankan test dan pastikan gagal]
    C --> D[Perbaiki kode sampai test lulus]
    D --> E[Jalankan seluruh suite]
    E --> F[Commit kode beserta test]
```

Misalnya, jika aturan stok diubah menjadi `> 0`, tambahkan test bahwa `stok: 0` tetap diterima. Jalankan test dan pastikan test gagal pada kode yang sudah diubah. Setelah aturan dikembalikan menjadi `>= 0`, test harus lulus. Urutan ini menunjukkan bahwa test benar-benar mendeteksi perubahan yang dimaksud dan tidak hanya mengikuti kode yang ada.

## 14. Menjalankan Seluruh Suite dan Membaca Hasil

Perintah `npm test` menjalankan kedua berkas test. Keluarannya menampilkan nama `describe` dan nama setiap `it`, disusul status lulus atau gagal dan ringkasan jumlah test, suite, dan durasi.

```text
ℹ tests 20
ℹ suites 7
ℹ pass 20
ℹ fail 0
ℹ duration_ms 186.303958
```

Perintah `npm run typecheck` tetap dijalankan meskipun seluruh test lulus, karena test runner memeriksa perilaku saat kode dijalankan, sedangkan TypeScript memeriksa bentuk data dan tipe sebelum kode dijalankan. Keduanya memeriksa hal yang berbeda, sehingga salah satunya tidak dapat menggantikan yang lain.

### Koleksi Postman dengan Newman

Postman menyimpan request, script assertion, dan variabel dalam satu berkas koleksi. Berkas `postman/perpustakaan.postman_collection.json` memuat dua belas request yang mengikuti kasus pada bagian sebelumnya, sedangkan `postman/perpustakaan.postman_environment.json` menetapkan `baseUrl` ke `http://localhost:3013`. Variabel `judulUnik` dibentuk sebelum request pembuatan buku, lalu `idBuku` diambil dari response. Karena judul yang dipakai berbeda setiap kali koleksi dijalankan, koleksi dapat diulang pada server yang sama tanpa menimpa data sebelumnya.

Jalankan server demonstrasi pada terminal terpisah, lalu jalankan koleksi dengan Newman:

```bash
npm start
npm run test:postman
```

Skrip `test:postman` memanggil Newman melalui `npx --yes newman@6.2.3`, sehingga alat tersebut tidak perlu menjadi dependency proyek. Newman mencetak ringkasan dua belas request dan dua puluh assertion yang lulus. Koleksi yang sama dapat dibuka di Postman untuk demonstrasi, lalu dijalankan lagi dengan Newman pada lingkungan integrasi berkelanjutan.

## 15. Merancang Daftar Kasus Uji dari Peta Kegagalan

Peta kegagalan yang dibuat pada Pertemuan 12 dapat dipakai sebagai daftar awal kasus uji. Untuk setiap endpoint, tulis satu kasus sukses dan dua kasus negatif, yaitu kesalahan masukan client serta kesalahan yang berasal dari server atau kondisi data.

| Endpoint | Kasus positif | Kesalahan client | Kesalahan server atau data |
|:---------|:--------------|:-----------------|:---------------------------|
| `GET /api/buku` | Daftar dikembalikan | `minStok=abc` | Koneksi database gagal |
| `GET /api/buku/:id` | Detail dikembalikan | Id bukan bilangan | Id ada tetapi data hilang |
| `POST /api/buku` | Data dibuat | Judul kosong | Pelanggaran unique constraint |

Pada praktikum ini, dua kolom pertama diuji dengan test integrasi, sedangkan kolom ketiga menjadi catatan batasan karena penyimpanan memakai `Map`. Pada mini project yang memakai database, kolom tersebut dapat diuji dengan memetakan kode Prisma seperti `P2002` menjadi `409`. Peta yang sama dapat diekspor sebagai koleksi Postman agar anggota kelompok menjalankan request yang identik.

## 16. Kesalahan Umum

1. Test bergantung pada data yang dibuat oleh test sebelumnya.
2. Test integrasi memakai port tetap sehingga bentrok dengan server yang sedang berjalan.
3. Assertion hanya memeriksa status code, sehingga bentuk response yang salah tetap lolos.
4. Test membandingkan teks pesan error yang mudah berubah.
5. Server sementara tidak ditutup setelah test selesai.
6. Test menguji detail implementasi internal, bukan kontrak yang terlihat client.
7. Seluruh kasus yang ditulis bersifat positif sehingga jalur kegagalan tidak pernah diuji.
8. `npm run typecheck` diabaikan dengan alasan test sudah lulus.
9. Nilai query dikonversi menjadi angka tanpa gerbang tipe, sehingga `NaN` lolos ke service.
10. Satu `it` mencampur beberapa endpoint sehingga lokasi kegagalan menjadi kabur.

## 17. Batasan Implementasi

Penyimpanan dalam memori hanya berlaku untuk satu proses sehingga contoh ini tidak menguji transaksi, migrasi, atau konkurensi database. Authentication dan authorization tidak disertakan dalam contoh ini, sehingga test belum mencakup status `401` dan `403`. Cakupan juga belum mencakup pengujian beban dan pengukuran cakupan kode, begitu pula integrasi dengan layanan pemantauan. Test runner bawaan tidak menyediakan antarmuka grafis; hasilnya dibaca dari terminal. Test dapat dijalankan pada lingkungan integrasi berkelanjutan. Koleksi Postman menambah pilihan antarmuka grafis yang dapat dijalankan ulang dengan Newman.

## 18. Aktivitas Kelompok

Susun **peta kasus uji** untuk mini project kelompok. Untuk setiap endpoint, tuliskan kasus positif, dua kasus negatif yang berasal dari client, dan satu kondisi yang berasal dari server atau database. Tandai assertion yang dipakai, yaitu status, kode error, `details`, dan `requestId`. Tukarkan peta tersebut antarkelompok, lalu periksa apakah setiap kasus dapat dijalankan secara mandiri dan tidak memerlukan data dari kasus lain. Simpan peta itu pula sebagai koleksi Postman agar dapat dijalankan ulang tanpa menulis ulang request.

## 19. Latihan Individu

1. Tambahkan endpoint `DELETE /api/buku/:id` beserta test untuk status `204` dan `404`.
2. Tambahkan test yang memeriksa apakah filter `judul` tidak membedakan huruf besar dan kecil.
3. Ubah teks pesan `conflictError`, lalu jalankan test dan amati bahwa test tetap lulus karena memakai `code`.
4. Tambahkan test untuk judul sepanjang 101 karakter yang harus ditolak dengan `400`.
5. Ubah sementara aturan stok menjadi `> 0`, buktikan test gagal, lalu kembalikan aturan dan buktikan test lulus.
6. Jalankan `npm test` dua kali berturut-turut dan bandingkan ringkasan hasilnya.

## 20. Pemanfaatan AI sebagai Coding Assistant

**Gunakan AI untuk:**

- Menghasilkan kasus negatif yang belum tercantum dalam daftar kelompok, misalnya query berulang atau body bukan objek.
- Menjelaskan pesan kegagalan test yang belum Anda pahami.
- Menyarankan nama `describe` dan `it` yang lebih spesifik.

**Jangan gunakan AI untuk:**

- Menimpa assertion yang sudah ditulis tanpa memahami mengapa assertion itu gagal.
- Menghapus kasus negatif agar test tampak lulus.
- Menentukan status code hanya dari perkiraan, tanpa merujuk kontrak API dan dokumentasi HTTP.

**Etika di kelas:**

1. Cantumkan penggunaan AI pada README atau refleksi tugas dan jelaskan saran yang diterapkan.
2. Verifikasi setiap test dengan `npm test`, bukan dengan membaca kode yang dihasilkan AI.
3. Anda tetap bertanggung jawab atas cakupan kasus uji yang dikirim.

## 21. Kuis Formatif

1. Mengapa test unit lebih cepat daripada test integrasi?
2. Apa perbedaan assertion pada `code` dan pada `message`?
3. Mengapa `app.listen(0)` dipakai pada test integrasi?
4. Apa manfaat `beforeEach` dalam menjaga determinisme test?
5. Mengapa kasus negatif wajib disertakan dalam test suite?
6. Apa akibatnya jika test bergantung pada data yang dibuat test lain?
7. Apa yang dibuktikan oleh kesamaan antara header `X-Request-Id` dan `requestId` pada body?
8. Mengapa `npm run typecheck` tetap dijalankan ketika seluruh test sudah lulus?

## 22. Output Pembelajaran — Tugas Test Suite Endpoint Utama

Tambahkan test suite pada mini project kelompok. Cakupan minimum adalah tiga endpoint utama, masing-masing dengan satu kasus positif dan dua kasus negatif. Sertakan satu pengujian kontrak response yang memeriksa kode error dan satu pengujian yang memeriksa apakah test dapat dijalankan berulang kali dengan hasil yang sama. Jika kelompok memakai Postman, sertakan koleksi dan environment pada repository. Catat cara menjalankan test pada README project.

### Cara Pengumpulan — Push ke Repository GitHub Kelas

| Kelas | Repository | Folder |
|:------|:-----------|:-------|
| SI-VA | `SI-VA-Backend` | `tugas/<nim>-<nama>/` |
| SI-VB | `SI-VB-Backend` | `tugas/<nim>-<nama>/` |

Langkah pengumpulan:

1. Buat branch menggunakan NIM Anda.
2. Perbarui mini project pada folder `tugas/<nim>-<nama>/`.
3. Jalankan `npm install`, lalu jalankan perintah test dan typecheck sesuai README project.
4. Catat jumlah test, daftar endpoint yang diuji, dan satu contoh keluaran test pada README.
5. Commit dan push branch, lalu buat Pull Request.

Pastikan `node_modules/`, `.env`, dan file database `.db` tidak ikut di-*commit*.

## 23. Rubrik Tugas Test Suite

| Kriteria | Bobot | 4 (Sangat Baik) | 3 (Baik) | 2 (Cukup) | 1 (Perlu Bimbingan) |
|:---------|:-----:|:----------------|:---------|:----------|:--------------------|
| Kasus positif | 20% | Seluruh endpoint utama memiliki kasus sukses dengan assertion data | Sebagian besar endpoint memiliki kasus sukses | Hanya satu endpoint yang diuji sukses | Tidak ada kasus positif |
| Kasus negatif | 25% | Validasi, duplikat, dan data tidak ditemukan diuji dengan status tepat | Dua jenis kegagalan diuji | Hanya satu jenis kegagalan diuji | Tidak ada kasus negatif |
| Isolasi dan determinisme | 15% | Keadaan awal dikembalikan sebelum tiap test; hasil konsisten berulang kali | Isolasi ada tetapi sebagian test masih berbagi data | Isolasi tidak konsisten | Test saling bergantung |
| Assertion kontrak | 20% | Status, `code`, `details`, dan `requestId` diperiksa | Status dan `code` diperiksa | Hanya status yang diperiksa | Assertion tidak berkaitan dengan kontrak |
| Struktur dan keterbacaan | 10% | Nama test jelas dan satu `it` menguji satu perilaku | Nama test cukup jelas | Beberapa `it` mencampur beberapa perilaku | Test sulit dibaca |
| Eksekusi dan dokumentasi | 10% | `npm test` dan typecheck lulus; README memuat cara menjalankan | Test lulus tetapi README singkat | Test dapat dijalankan dengan bantuan | Test tidak dapat dijalankan |

**Nilai akhir = Σ(bobot × skor) / 4 × 100**, dengan bobot berupa proporsi, misalnya 20% ditulis sebagai 0,20.

## 24. Persiapan menuju Pertemuan 14

Pertemuan berikutnya membahas **dokumentasi API dan integrasi client**: OpenAPI/Swagger, skema request dan response, serta penggunaan dokumentasi untuk menghubungkan backend dengan client. Bawa test suite yang sudah dibuat hari ini, karena daftar endpoint dan kasus negatif di dalamnya dapat menjadi deskripsi awal dokumentasi. Pastikan README project memuat cara menjalankan server dan test agar proses integrasi dapat diperiksa langsung.

## Lampiran: Kode Referensi

Kode lengkap tersedia pada [`code/pertemuan-13/`](../code/pertemuan-13/).

| File | Tujuan |
|:-----|:-------|
| `package.json` | Skrip `npm test`, `npm run test:postman`, dan `npm run typecheck` |
| `app.ts` | Aplikasi Express tanpa `listen()` agar dapat diuji |
| `server.ts` | Server demonstrasi manual pada port `3013` |
| `src/validation/buku.validation.ts` | Fungsi validasi yang diuji pada test unit |
| `src/service/buku.service.ts` | Aturan bisnis dan pengosongan penyimpanan untuk test |
| `src/errors/app-error.ts` | Kelas error dan kode error yang dijadikan assertion |
| `src/errors/error-handler.ts` | Pemetaan error menjadi status dan bentuk response |
| `src/middleware/request-context.middleware.ts` | Pembentukan `X-Request-Id` |
| `src/middleware/not-found.middleware.ts` | Penerusan 404 ke error handler |
| `src/controller/buku.controller.ts` | Handler yang mengembalikan response dengan `requestId` |
| `src/routes/buku.routes.ts` | Pemetaan endpoint buku |
| `tests/helpers.ts` | Server port `0`, `fetch`, dan pembantu assertion |
| `tests/unit/validasi.test.ts` | Test unit untuk fungsi validasi |
| `tests/integration/buku.test.ts` | Test integrasi untuk seluruh endpoint buku |
| `postman/perpustakaan.postman_collection.json` | Koleksi request dan script `pm.test` untuk Postman dan Newman |
| `postman/perpustakaan.postman_environment.json` | Variabel `baseUrl` untuk server demonstrasi pada port `3013` |
