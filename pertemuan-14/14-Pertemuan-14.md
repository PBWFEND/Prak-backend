# Pertemuan 14 — Dokumentasi API dan Integrasi Client

| | |
|:--|:--|
| **Minggu** | 14 |
| **Tanggal** | Senin, 14 Desember 2026 (SI-VA) / Selasa, 15 Desember 2026 (SI-VB) |
| **CPMK** | CPMK118 |
| **Model Pembelajaran** | Case Based Learning / Problem Based Learning |
| **Stack** | Node.js 22.12+, Express.js 5, TypeScript, OpenAPI 3.1, `fetch` |

> **Catatan penting:** Pada Pertemuan 13, Anda menyusun test suite yang memeriksa status, kode error, dan bentuk response dari endpoint perpustakaan. Pertemuan ini memakai hasil itu sebagai dasar dokumentasi. Dokumentasi API bukan catatan tambahan yang ditulis setelah kode selesai; dokumentasi adalah kontrak yang dipakai client untuk mengetahui alamat endpoint, bentuk masukan, bentuk keluaran, dan kemungkinan kegagalan. Anda akan menyusun dokumen OpenAPI, menyajikannya dari server yang sama, lalu menjalankan client yang membaca kontrak tersebut sebelum memakai data.

---

## Daftar Isi

- [Pertemuan 14 — Dokumentasi API dan Integrasi Client](#pertemuan-14--dokumentasi-api-dan-integrasi-client)
  - [Daftar Isi](#daftar-isi)
  - [1. Keterkaitan Pertemuan dengan RPS OBE](#1-keterkaitan-pertemuan-dengan-rps-obe)
  - [2. Capaian Pembelajaran Pertemuan](#2-capaian-pembelajaran-pertemuan)
  - [3. Pemantik Kasus: Client yang Menebak Bentuk Response](#3-pemantik-kasus-client-yang-menebak-bentuk-response)
  - [4. Peran Dokumentasi dalam Kontrak API](#4-peran-dokumentasi-dalam-kontrak-api)
  - [5. Spesifikasi OpenAPI 3.1](#5-spesifikasi-openapi-31)
  - [6. Struktur Dokumen OpenAPI](#6-struktur-dokumen-openapi)
  - [7. Mendokumentasikan Path, Method, dan Parameter](#7-mendokumentasikan-path-method-dan-parameter)
  - [8. Skema Request Body](#8-skema-request-body)
  - [9. Skema Response dan Komponen](#9-skema-response-dan-komponen)
  - [10. Contoh, Deskripsi, dan Rujukan](#10-contoh-deskripsi-dan-rujukan)
  - [11. Menyajikan Dokumen pada `/openapi.json`](#11-menyajikan-dokumen-pada-openapijson)
  - [12. Penampil Dokumentasi pada `/docs`](#12-penampil-dokumentasi-pada-docs)
  - [13. Swagger UI dalam Alur Kerja Tim](#13-swagger-ui-dalam-alur-kerja-tim)
  - [14. Mendokumentasikan Status Error dan `requestId`](#14-mendokumentasikan-status-error-dan-requestid)
  - [15. Memeriksa Kesesuaian Dokumen dengan Implementasi](#15-memeriksa-kesesuaian-dokumen-dengan-implementasi)
  - [16. Integrasi Client Berbasis Kontrak](#16-integrasi-client-berbasis-kontrak)
  - [17. Perubahan Kontrak dan Nomor Versi](#17-perubahan-kontrak-dan-nomor-versi)
  - [18. Aktivitas Kelompok](#18-aktivitas-kelompok)
  - [19. Latihan Individu](#19-latihan-individu)
  - [20. Pemanfaatan AI sebagai Coding Assistant](#20-pemanfaatan-ai-sebagai-coding-assistant)
  - [21. Kuis Formatif](#21-kuis-formatif)
  - [22. Output Pembelajaran — Tugas Dokumentasi API dan Demo Integrasi](#22-output-pembelajaran--tugas-dokumentasi-api-dan-demo-integrasi)
    - [Cara Pengumpulan — Push ke Repository GitHub Kelas](#cara-pengumpulan--push-ke-repository-github-kelas)
  - [23. Rubrik Tugas Dokumentasi API](#23-rubrik-tugas-dokumentasi-api)
  - [24. Persiapan menuju Pertemuan 15](#24-persiapan-menuju-pertemuan-15)
  - [Lampiran: Kode Referensi](#lampiran-kode-referensi)

---

## 1. Keterkaitan Pertemuan dengan RPS OBE

Pertemuan 14 berada di fase **Quality dan Delivery** pada CPMK118. Test suite dari Pertemuan 13 membuktikan bahwa endpoint berperilaku sesuai harapan. Dokumentasi API mengambil langkah berikutnya dengan menuliskan perilaku itu dalam bentuk yang dapat dibaca oleh pihak di luar tim backend. Deployment pada Pertemuan 15 dan pengumpulan final project pada Pertemuan 16 memerlukan kontrak yang sudah jelas agar perubahan tidak menimbulkan perbedaan tafsiran.

```mermaid
timeline
    title Posisi Pertemuan 14 dalam Peta 16 Minggu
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
        Minggu 13 : Testing REST API
        Minggu 14 : Dokumentasi API dan integrasi client (pertemuan ini)
        Minggu 15 : Deployment dan finalisasi project
        Minggu 16 : UAS Final Project
```

## 2. Capaian Pembelajaran Pertemuan

| No. | Kemampuan | Indikator |
| :-: | --------- | --------- |
| 1 | Menjelaskan peran dokumentasi sebagai kontrak API | Mahasiswa membedakan dokumentasi deskriptif dan kontrak yang dipakai client |
| 2 | Mengenali struktur dokumen OpenAPI 3.1 | Mahasiswa menunjukkan fungsi `info`, `servers`, `paths`, dan `components` |
| 3 | Menulis deskripsi endpoint | Mahasiswa mencantumkan method, parameter, request body, dan response beserta statusnya |
| 4 | Menyusun skema request dan response | Mahasiswa memakai `required`, `properties`, batas nilai, dan `$ref` |
| 5 | Menyajikan dokumen dari server | Mahasiswa menyediakan `/openapi.json` dan menampilkan daftar endpoint pada `/docs` |
| 6 | Mendokumentasikan bentuk error | Mahasiswa menuliskan status, kode error, `details`, dan `requestId` |
| 7 | Memeriksa kesesuaian dokumen dan kode | Mahasiswa membuktikan contoh skema dan response nyata sesuai kontrak |
| 8 | Mengintegrasikan client berbasis kontrak | Mahasiswa memeriksa status dan skema response sebelum memakai data |

## 3. Pemantik Kasus: Client yang Menebak Bentuk Response

Tim frontend menerima keterangan lisan bahwa endpoint daftar buku mengembalikan larik buku, sehingga pengembang client menulis `response.json().map(...)` dan hasilnya berjalan pada demonstrasi pertama. Saat backend diperbarui dengan penambahan `success`, `message`, dan `requestId`, larik buku berpindah ke properti `data` dan client berhenti berfungsi. Backend tetap berjalan sesuai aturannya; yang tidak tersedia sejak awal adalah bentuk response yang ditulis secara tertentu.

Diskusikan: informasi apa yang seharusnya tersedia sebelum baris pertama client ditulis? Jika perubahan bentuk response memang diperlukan, bagaimana tim dapat mengetahui endpoint mana yang terdampak tanpa membaca seluruh source code backend? Mengapa contoh response saja tidak cukup tanpa skema yang menyebut field wajib dan tipe datanya?

## 4. Peran Dokumentasi dalam Kontrak API

Dokumentasi API mencakup alamat endpoint, method HTTP, parameter, bentuk masukan, bentuk keluaran, dan kemungkinan kegagalan. Ketika informasi itu ditulis dalam format yang dapat dibaca mesin, client dapat memeriksa kontrak sebelum mengirim request, sehingga perkiraan yang selama ini bergantung pada kebiasaan tim dapat dikurangi.

```mermaid
flowchart LR
    A[Skema dan validasi backend] --> B[Dokumen OpenAPI]
    B --> C[Penampil untuk manusia]
    B --> D[Client untuk pemeriksaan otomatis]
    C --> E[Tim memahami kontrak]
    D --> F[Response dicek sebelum dipakai]
```

Kontrak yang baik bersifat spesifik pada bagian yang menentukan perilaku program, terutama nama field, tipe data, status code, dan kode error. Kalimat penjelas boleh ditulis ulang agar lebih mudah dibaca tanpa mengubah makna, selama bagian yang bersifat kontrak tetap sama. Prinsip ini sejalan dengan assertion pada Pertemuan 13 yang memakai `code`, bukan teks `message`, sebagai penentu perilaku.

## 5. Spesifikasi OpenAPI 3.1

OpenAPI adalah spesifikasi untuk mendeskripsikan HTTP API; versi 3.1 sejajar dengan JSON Schema dan memakai format JSON atau YAML. Dokumen OpenAPI dapat dibaca oleh manusia, dibuka pada penampil seperti Swagger UI, dan dipakai oleh alat pembangkit client.

| Bagian | Isi | Peran pada praktikum |
|:-------|:----|:---------------------|
| `openapi` | Nomor versi spesifikasi | Menandai dokumen sebagai OpenAPI 3.1.0 |
| `info` | Judul, versi API, dan deskripsi | Menjelaskan kegunaan API perpustakaan |
| `servers` | Alamat dasar server | Menunjukkan `http://localhost:3014` |
| `tags` | Pengelompokan endpoint | Memisahkan Kesehatan, Buku, dan Dokumentasi |
| `paths` | Daftar endpoint beserta operasinya | Menjadi sumber daftar endpoint pada halaman `/docs` |
| `components` | Skema dan response yang dipakai ulang | Menyimpan definisi `Buku`, `BukuBaru`, dan `ResponsError` |

Praktikum ini menulis dokumen dalam TypeScript, lalu menyajikannya sebagai JSON, sehingga dokumen tetap dekat dengan kode yang dijelaskannya. Pada project yang lebih besar, dokumen dapat disimpan sebagai berkas YAML terpisah dan diperiksa dengan alat validasi OpenAPI.

## 6. Struktur Dokumen OpenAPI

Objek dokumen disusun sebagai tipe TypeScript agar field yang wajib tidak terlewat; tipe `OperasiDokumen` mengharuskan setiap operasi memiliki `tags`, `summary`, `operationId`, dan `responses`.

```typescript
export type DokumenOpenAPI = {
  openapi: string;
  info: { title: string; version: string; description: string };
  servers: { url: string; description: string }[];
  tags: { name: string; description: string }[];
  paths: Record<string, Record<string, OperasiDokumen>>;
  components: {
    schemas: Record<string, Skema>;
    responses: Record<string, ResponsDokumen>;
  };
};
```

Struktur ini membantu pemeriksaan di dua arah: penampil membaca `paths` untuk membuat daftar endpoint, sedangkan test membaca `components.schemas` untuk memeriksa contoh dan response. Keduanya memakai objek yang sama, sehingga daftar endpoint pada halaman dokumentasi tidak mungkin tertinggal dari dokumen JSON.

## 7. Mendokumentasikan Path, Method, dan Parameter

Setiap path memuat method HTTP sebagai kunci; contoh pada `GET /api/buku` mencantumkan dua parameter query, yaitu `judul` dan `minStok`. Parameter bertanda `required: false` bersifat opsional, sedangkan `id` pada `GET /api/buku/{id}` bertanda `required: true` karena berada pada path.

```typescript
{
  name: "minStok",
  in: "query",
  required: false,
  description: "Stok minimum berupa bilangan bulat non-negatif.",
  schema: { type: "string", pattern: "^\\d+$" },
  example: "3",
}
```

Nilai query selalu berupa teks pada request HTTP, sehingga skema parameter menuliskan `type: "string"` dan pola `^\\d+$`; service mengubahnya menjadi angka setelah pola dan tipe dipastikan. Deskripsi menjelaskan aturan itu kepada pembaca agar client tidak mengirim `minStok=3.5` atau `minStok=abc`.

## 8. Skema Request Body

Request body untuk `POST /api/buku` memakai skema `BukuBaru`, dengan `judul` dan `penulis` sebagai field wajib serta `stok` sebagai field opsional bernilai awal nol. Batas panjang dan batas nilai ditulis pada skema agar aturan yang sama dapat dibaca oleh client.

```typescript
BukuBaru: {
  type: "object",
  required: ["judul", "penulis"],
  properties: {
    judul: { type: "string", minLength: 1, maxLength: 100 },
    penulis: { type: "string", minLength: 1, maxLength: 80 },
    stok: { type: "integer", minimum: 0, description: "Opsional; nilai awalnya nol." },
  },
  example: { judul: "Clean Code", penulis: "Robert Martin", stok: 5 },
}
```

Skema ini mengikuti validasi pada `validasiDataBuku`. Jika batas `maxLength` diubah pada dokumen tetapi tidak diubah pada validasi, test contoh tetap lulus karena contohnya tidak berubah; oleh sebab itu, perubahan aturan perlu disertai perubahan pada validasi, dokumen, dan kasus uji secara bersamaan.

## 9. Skema Response dan Komponen

Response sukses memakai empat properti yang sama, yaitu `success`, `message`, `data`, dan `requestId`; perbedaan terletak pada `data`, karena `ResponsDaftarBuku` memuat larik sedangkan `ResponsBuku` memuat satu objek. Keduanya memakai `$ref` untuk menunjukkan bahwa unsur larik dan objek itu berasal dari skema `Buku`.

```typescript
data: {
  type: "array",
  items: { $ref: "#/components/schemas/Buku" },
},
```

Rujukan `$ref` menghindari penulisan ulang definisi `Buku` pada beberapa tempat, sehingga perubahan penjelasan field cukup dilakukan pada satu komponen. Test unit memeriksa bahwa rujukan dapat diselesaikan, sehingga nama skema yang salah ketik segera terdeteksi.

## 10. Contoh, Deskripsi, dan Rujukan

Contoh membantu pembaca memahami skema dengan cepat; dokumen ini memakai satu objek `contohBuku` untuk skema `Buku`, response daftar, dan response detail. Contoh error memakai `VALIDATION_ERROR`, disusul variasi untuk `NOT_FOUND` dan `CONFLICT` pada status yang bersangkutan.

Helper `responsJson` mengurangi pengulangan header dan media type:

```typescript
const responsJson = (deskripsi: string, skema: Skema, contoh?: unknown): ResponsDokumen => ({
  description: deskripsi,
  headers: headerRequestId,
  content: {
    "application/json": {
      schema: skema,
      ...(contoh !== undefined ? { example: contoh } : {}),
    },
  },
});
```

Deskripsi ditulis sebagai kalimat lengkap yang menyatakan hasil operasi, misalnya `Daftar buku berhasil ditampilkan`. Pengenal request juga dicantumkan sebagai header `X-Request-Id` dengan penjelasan bahwa nilainya sama dengan `requestId` pada body.

## 11. Menyajikan Dokumen pada `/openapi.json`

Route dokumentasi menyajikan dokumen dari objek yang sama dengan yang dipakai penampil dan client, sedangkan header `Cache-Control: no-store` mencegah browser menyimpan salinan lama ketika dokumen berubah.

```typescript
docsRoutes.get("/openapi.json", (_request, response) => {
  response.setHeader("Cache-Control", "no-store");
  response.status(200).json(dokumenOpenAPI);
});
```

Dokumen tidak dibaca dari berkas pada praktikum ini, tetapi endpoint yang sama dapat membaca berkas YAML sekali saat aplikasi dimulai, lalu mengirimnya sebagai JSON. Alur bagi client tetap sama karena client hanya memerlukan alamat dokumen.

## 12. Penampil Dokumentasi pada `/docs`

Endpoint `/docs` menghasilkan halaman HTML dari objek dokumen yang sama; fungsi `halamanDokumentasi` membaca `info` untuk judul dan `paths` untuk daftar operasi. Setiap operasi menampilkan ringkasan, parameter, contoh request body, dan daftar status response.

```mermaid
flowchart LR
    A[dokumenOpenAPI] --> B[/openapi.json/]
    A --> C[halamanDokumentasi]
    C --> D[/docs/]
    B --> E[Client memeriksa kontrak]
    D --> F[Tim membaca endpoint]
```

Fungsi `amankan` mengubah karakter khusus HTML sebelum teks dari dokumen ditulis ke halaman, sehingga deskripsi yang memuat tanda `<` tidak dibaca sebagai markup. Halaman dibentuk setiap kali diminta agar daftar endpoint selalu mengikuti dokumen terbaru.

## 13. Swagger UI dalam Alur Kerja Tim

Swagger UI adalah penampil yang membaca dokumen OpenAPI dan menyediakan tombol untuk mencoba request langsung. Penampil pada praktikum ini sengaja dibuat sederhana agar tidak memerlukan paket tambahan, tetapi dokumen JSON yang dihasilkan tetap dapat dipakai oleh Swagger UI pada mini project.

| Kebutuhan tim | Alat yang dipakai | Hasil |
|:--------------|:------------------|:------|
| Membaca daftar endpoint | Halaman `/docs` atau Swagger UI | Daftar method, path, dan deskripsi |
| Mencoba request tanpa client | Tombol `Try it out` pada Swagger UI | Request dikirim dari browser |
| Memeriksa kontrak di terminal | `curl /openapi.json` | Dokumen JSON mentah |
| Memastikan response sesuai kontrak | Test integrasi | Status dan body dibandingkan dengan skema |

Pemilihan penampil tidak mengubah isi kontrak; yang perlu dijaga adalah satu sumber dokumen yang dipakai bersama, supaya penampil, test, dan client tidak membaca versi yang berbeda.

## 14. Mendokumentasikan Status Error dan `requestId`

Setiap operasi mencantumkan status error yang memang mungkin terjadi: `POST /api/buku` memiliki `400` untuk masukan tidak valid dan `409` untuk data yang sudah ada, sedangkan `GET /api/buku/{id}` memiliki `400` untuk id bukan bilangan dan `404` untuk data yang tidak ditemukan.

```typescript
ResponsError: {
  type: "object",
  required: ["success", "code", "message", "requestId"],
  properties: {
    success: { type: "boolean" },
    code: {
      type: "string",
      enum: ["VALIDATION_ERROR", "NOT_FOUND", "CONFLICT", "INTERNAL"],
    },
    message: { type: "string" },
    details: { type: "array", items: { type: "string" } },
    requestId: { type: "string", format: "uuid" },
  },
}
```

Daftar `enum` pada `code` menjadi acuan client ketika menentukan tindakan perbaikan, sehingga client tidak perlu mengurai kalimat `message` untuk membedakan kesalahan validasi dari data yang tidak ditemukan. Pengenal request yang dikembalikan pada error memungkinkan tim mencocokkan response dengan catatan log dari Pertemuan 12.

## 15. Memeriksa Kesesuaian Dokumen dengan Implementasi

Dokumen yang rapi tetapi tidak sesuai dengan kode justru menyesatkan, sehingga praktikum ini memakai dua pemeriksaan. Test unit memastikan contoh pada skema memang memenuhi skemanya, sedangkan test integrasi membandingkan response nyata dengan skema yang sama.

```typescript
const sesuaiDokumen = (namaSkema: string, nilai: unknown): boolean =>
  cocokSkema(
    { $ref: `#/components/schemas/${namaSkema}` },
    nilai,
    dokumenOpenAPI.components.schemas,
  );
```

Pemeriksa di `src/docs/skema.ts` mencakup `type`, `required`, `properties`, `items`, `enum`, batas nilai, dan `$ref`. Kata kunci `pattern` dan `format` tercantum pada dokumen tetapi belum ikut dicek, sehingga hasil lulus tidak setara dengan validator OpenAPI penuh. Batasan ini dinyatakan pada README praktikum agar tidak dianggap sebagai jaminan validasi penuh.

```mermaid
flowchart TD
    A[Contoh pada skema] --> B[Test unit cocokSkema]
    C[Response endpoint] --> D[Test integrasi cocokSkema]
    B --> E[Kontrak internal konsisten]
    D --> F[Kontrak sesuai implementasi]
    E --> G[Client dapat memakai dokumen]
    F --> G
```

## 16. Integrasi Client Berbasis Kontrak

Client pada `client.ts` membaca dokumen dari konstanta `dokumenOpenAPI`, lalu memeriksa dua hal sebelum memakai response: status yang diterima harus tercantum pada operasi yang bersangkutan, dan body harus sesuai dengan skema yang ditentukan.

```typescript
const templatePath = (path: string): string | undefined => {
  const unsur = pathKontrak(path).split("/");
  return Object.keys(dokumenOpenAPI.paths).find((template) => {
    const pola = template.split("/");
    return pola.length === unsur.length
      && pola.every((bagian, indeks) => bagian.startsWith("{") || bagian === unsur[indeks]);
  });
};
```

Fungsi `templatePath` memetakan `/api/buku/1` ke `/api/buku/{id}` karena kunci path pada dokumen memakai template, sedangkan query pada `/api/buku?judul=clean` dibuang lebih dulu oleh `pathKontrak`. Tanpa dua penyesuaian ini, client mengira status `200` tidak terdokumentasi hanya karena alamatnya tidak sama persis dengan kunci dokumen.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant K as Dokumen OpenAPI
    C->>K: baca paths dan components
    C->>S: GET /api/buku/1
    S-->>C: 200 dan body JSON
    C->>K: cari status pada template path
    C->>K: cocokkan body dengan skema ResponsBuku
    C->>C: pakai data setelah lolos pemeriksaan
```

Alur ini menghasilkan delapan langkah pada terminal dan diakhiri dua contoh pemeriksaan skema. Ketika client menerima status yang tidak dijelaskan pada dokumen, proses berhenti dengan pesan yang menyebut method dan path, sehingga lebih mudah ditelusuri daripada `TypeError` yang muncul saat mengakses field yang tidak ada.

## 17. Perubahan Kontrak dan Nomor Versi

Perubahan pada API terbagi dua: penambahan field opsional biasanya tidak memecah client lama, sedangkan perubahan nama field, tipe data, atau status dapat memecah client yang sudah ada. Penomoran versi pada `info.version` membantu tim mencatat kapan perubahan terjadi.

| Jenis perubahan | Contoh | Dampak pada client |
|:----------------|:-------|:-------------------|
| Penambahan field opsional | Menambahkan `penerbit` pada `Buku` | Client lama tetap berjalan |
| Penggantian nama field | `penulis` menjadi `author` | Client lama gagal membaca data |
| Perubahan bentuk `data` | Larik menjadi objek bersarang | Client lama gagal mengurai response |
| Penambahan status error | Menambahkan `429` pada endpoint | Perlu dicantumkan agar client menangani |

Sebelum perubahan dikirim, tim perlu menjalankan test suite dan test contoh skema. Jika perubahan memecah client lama, nomor versi dinaikkan dan client diberi waktu untuk menyesuaikan, sedangkan dokumen yang diperbarui tetap disajikan dari endpoint yang sama agar semua pihak membaca sumber yang identik.

## 18. Aktivitas Kelompok

Susun **kontrak API** untuk mini project kelompok dalam dokumen OpenAPI dengan berangkat dari daftar endpoint pada test suite Pertemuan 13. Untuk setiap endpoint, tuliskan ringkasan, parameter, request body, seluruh status response, dan contoh. Kelompokkan field yang berulang pada `components.schemas`, lalu pakai `$ref` di tempat yang sesuai. Tukarkan dokumen dengan kelompok lain dan minta mereka menuliskan client sederhana hanya berdasarkan dokumen tersebut. Bandingkan hasilnya dengan implementasi asli, lalu catat bagian yang masih menimbulkan tafsiran ganda.

## 19. Latihan Individu

1. Tambahkan field opsional `penerbit` pada skema `BukuBaru` dan `Buku`, lalu perbarui validasi dan contohnya.
2. Tambahkan status `429` pada `POST /api/buku` sebagai contoh pembatasan laju request, walaupun endpoint belum menerapkannya.
3. Ubah contoh `ResponsError` menjadi `INTERNAL`, lalu jalankan test unit dan amati skema masih menerima nilai tersebut.
4. Ubah `maxLength` judul pada dokumen menjadi `50`, lalu buktikan test contoh tetap lulus dan jelaskan mengapa hal itu berbahaya.
5. Jalankan `npm run client` dua kali dan bandingkan keluaran yang dihasilkan.
6. Tambahkan endpoint `DELETE /api/buku/{id}` pada dokumen beserta status `204` dan `404`, tanpa harus mengimplementasikan endpoint tersebut.

## 20. Pemanfaatan AI sebagai Coding Assistant

**Gunakan AI untuk:**

- Menyarankan deskripsi parameter yang lebih jelas berdasarkan aturan validasi yang sudah ada.
- Menunjukkan field yang belum tercantum pada skema response.
- Membantu merancang contoh request dan response yang mencerminkan kasus uji pada Pertemuan 13.

**Jangan gunakan AI untuk:**

- Menentukan status code hanya dari perkiraan tanpa merujuk kontrak dan spesifikasi HTTP.
- Menghapus status error agar dokumen tampak lebih pendek.
- Menyalin dokumen dari project lain tanpa menyesuaikan nama field dan aturan bisnis kelompok Anda.

**Etika di kelas:**

1. Cantumkan penggunaan AI pada README atau refleksi tugas dan jelaskan saran yang diterapkan.
2. Periksa setiap saran terhadap kode dan test yang sudah dijalankan.
3. Anda tetap bertanggung jawab atas keakuratan kontrak yang dikirim kepada tim client.

## 21. Kuis Formatif

1. Apa perbedaan dokumentasi deskriptif dan kontrak API yang dipakai client?
2. Apa fungsi bagian `components` pada dokumen OpenAPI?
3. Mengapa parameter `minStok` bertipe `string` pada dokumen, padahal service memakainya sebagai angka?
4. Apa manfaat `$ref` ketika satu skema dipakai beberapa response?
5. Mengapa `code` lebih stabil daripada `message` sebagai acuan client?
6. Apa yang diperiksa test unit pada contoh skema?
7. Mengapa client perlu memetakan `/api/buku/1` ke `/api/buku/{id}`?
8. Apa akibatnya jika dokumen dan implementasi menggunakan versi yang berbeda?

## 22. Output Pembelajaran — Tugas Dokumentasi API dan Demo Integrasi

Tambahkan dokumentasi OpenAPI pada mini project kelompok. Cakupan minimum adalah tiga endpoint utama dengan parameter, request body, dan seluruh status response yang mungkin terjadi. Sertakan skema error yang memuat kode error dan pengenal request. Jalankan client sederhana yang membaca dokumen, mengirim minimal dua request, dan memeriksa status serta skema response sebelum memakai data. Catat cara menjalankan server, melihat dokumentasi, dan menjalankan client pada README project.

### Cara Pengumpulan — Push ke Repository GitHub Kelas

| Kelas | Repository | Folder |
|:------|:-----------|:-------|
| SI-VA | `SI-VA-Backend` | `tugas/<nim>-<nama>/` |
| SI-VB | `SI-VB-Backend` | `tugas/<nim>-<nama>/` |

Langkah pengumpulan:

1. Buat branch menggunakan NIM Anda.
2. Perbarui mini project pada folder `tugas/<nim>-<nama>/`.
3. Jalankan `npm install`, lalu jalankan test dan typecheck sesuai README project.
4. Nyalakan server, jalankan client, dan catat keluaran pada README beserta alamat dokumentasi.
5. Commit dan push branch, lalu buat Pull Request.

Pastikan `node_modules/`, `.env`, dan file database `.db` tidak ikut di-*commit*.

## 23. Rubrik Tugas Dokumentasi API

| Kriteria | Bobot | 4 (Sangat Baik) | 3 (Baik) | 2 (Cukup) | 1 (Perlu Bimbingan) |
|:---------|:-----:|:----------------|:---------|:----------|:--------------------|
| Struktur dokumen | 15% | `info`, `servers`, `tags`, `paths`, dan `components` lengkap | Satu bagian belum lengkap | Beberapa bagian kosong | Dokumen tidak berstruktur |
| Deskripsi endpoint | 20% | Parameter, request body, dan seluruh status tercantum | Satu endpoint belum lengkap | Sebagian besar endpoint singkat | Endpoint hanya berupa daftar alamat |
| Skema request dan response | 20% | `required`, tipe, batas nilai, dan `$ref` dipakai tepat | `$ref` belum dipakai konsisten | Skema hanya berupa contoh | Tidak ada skema |
| Dokumentasi error | 15% | Status error, kode error, `details`, dan `requestId` tercantum | Kode error belum lengkap | Hanya status error yang ditulis | Error tidak didokumentasikan |
| Kesesuaian dan pengujian | 15% | Contoh dan response nyata sesuai skema; test dijalankan | Satu pemeriksaan belum ada | Test ada tetapi belum memeriksa skema | Tidak ada pemeriksaan |
| Demo integrasi client | 15% | Client memeriksa status dan skema; keluaran dicatat | Client hanya memanggil endpoint | Client belum memeriksa response | Tidak ada demo |

**Nilai akhir = Σ(bobot × skor) / 4 × 100**, dengan bobot berupa proporsi, misalnya 15% ditulis sebagai 0,15.

## 24. Persiapan menuju Pertemuan 15

Pertemuan berikutnya membahas **deployment dan finalisasi project**: build untuk lingkungan production, pengelolaan environment, database production, Git, dan pengantar Docker. Bawa dokumen API dan client yang dibuat hari ini, karena keduanya menjadi bagian dari finalisasi project. Pastikan README memuat alamat dokumentasi dan cara menjalankan client agar panitia dapat memeriksa hasil deployment tanpa bertanya terlebih dahulu.

## Lampiran: Kode Referensi

Kode lengkap tersedia pada [`code/pertemuan-14/`](../code/pertemuan-14/).

| File | Tujuan |
|:-----|:-------|
| `package.json` | Skrip `npm start`, `npm run client`, `npm test`, dan `npm run typecheck` |
| `app.ts` | Aplikasi Express tanpa `listen()` agar dapat diuji |
| `server.ts` | Server demonstrasi manual pada port `3014` |
| `src/docs/openapi.ts` | Dokumen OpenAPI 3.1 yang dipakai penampil, client, dan test |
| `src/docs/skema.ts` | Pemeriksa skema sederhana untuk contoh dan response |
| `src/docs/halaman.ts` | Pembentuk halaman HTML dari dokumen yang sama |
| `src/routes/docs.routes.ts` | Route `/openapi.json` dan `/docs` |
| `src/validation/buku.validation.ts` | Aturan masukan yang dijelaskan pada skema `BukuBaru` |
| `src/service/buku.service.ts` | Aturan bisnis dan pengosongan penyimpanan untuk test |
| `src/errors/app-error.ts` | Kode error yang tercantum pada `enum` skema `ResponsError` |
| `src/errors/error-handler.ts` | Pemetaan error menjadi bentuk response yang terdokumentasi |
| `src/middleware/request-context.middleware.ts` | Pembentukan `X-Request-Id` yang dicantumkan pada header dokumen |
| `src/controller/buku.controller.ts` | Handler yang menghasilkan response sesuai skema |
| `src/routes/buku.routes.ts` | Pemetaan endpoint buku |
| `client.ts` | Client yang memeriksa status dan skema sebelum memakai response |
| `tests/unit/dokumen.test.ts` | Test contoh skema, batas nilai, dan kelengkapan operasi |
| `tests/integration/integrasi.test.ts` | Test kesesuaian response nyata dengan dokumen |
| `tests/helpers.ts` | Server port `0`, `fetch`, dan pembantu assertion |
