# Pertemuan 15 — Deployment dan Finalisasi Project

| | |
|:--|:--|
| **Minggu** | 15 |
| **Tanggal** | Senin, 21 Desember 2026 (SI-VA) / Selasa, 22 Desember 2026 (SI-VB) |
| **CPMK** | CPMK118 |
| **Model Pembelajaran** | Case Based Learning / Project Based Learning |
| **Stack** | Node.js 22.12+, Express.js 5, TypeScript, Docker |

> **Catatan penting:** Pada Pertemuan 14, Anda menyusun dokumen OpenAPI dan client yang membaca kontrak tersebut. Aplikasi masih dijalankan pada satu komputer dengan `node server.ts`. Pada pertemuan ini, aplikasi disiapkan untuk lingkungan yang tidak sepenuhnya Anda kendalikan. Platform menentukan port, menyediakan environment variable, dan dapat menghentikan proses kapan saja. Karena itu, kesalahan konfigurasi perlu ditemukan sebelum trafik dialihkan ke instance baru. Fokus pembelajaran adalah memastikan aplikasi dapat dijalankan, diperiksa, dan dihentikan dengan prosedur yang konsisten.

---

## Daftar Isi

- [Pertemuan 15 — Deployment dan Finalisasi Project](#pertemuan-15--deployment-dan-finalisasi-project)
  - [Daftar Isi](#daftar-isi)
  - [1. Keterkaitan Pertemuan dengan RPS OBE](#1-keterkaitan-pertemuan-dengan-rps-obe)
  - [2. Capaian Pembelajaran Pertemuan](#2-capaian-pembelajaran-pertemuan)
  - [3. Pemantik Kasus: Aplikasi yang Hanya Teruji pada Lingkungan Pengembangan Lokal](#3-pemantik-kasus-aplikasi-yang-hanya-teruji-pada-lingkungan-pengembangan-lokal)
  - [4. Perbedaan Lingkungan Pengembangan dan Production](#4-perbedaan-lingkungan-pengembangan-dan-production)
  - [5. Build TypeScript untuk Production](#5-build-typescript-untuk-production)
  - [6. Konfigurasi Environment yang Divalidasi](#6-konfigurasi-environment-yang-divalidasi)
  - [7. Variabel Environment dan Pengelolaan Rahasia](#7-variabel-environment-dan-pengelolaan-rahasia)
  - [8. Database Production](#8-database-production)
    - [8.1 Menguji Konfigurasi dengan Layanan Free Tier](#81-menguji-konfigurasi-dengan-layanan-free-tier)
  - [9. Menjalankan Proses di Lingkungan Production](#9-menjalankan-proses-di-lingkungan-production)
  - [10. Liveness, Readiness, dan Pemeriksaan Kesehatan](#10-liveness-readiness-dan-pemeriksaan-kesehatan)
  - [11. Graceful Shutdown](#11-graceful-shutdown)
  - [12. Logging Production dan Korelasi Request](#12-logging-production-dan-korelasi-request)
  - [13. Artefak Build, `.gitignore`, dan `.dockerignore`](#13-artefak-build-gitignore-dan-dockerignore)
  - [14. Git sebagai Bagian Finalisasi Project](#14-git-sebagai-bagian-finalisasi-project)
  - [15. Pengantar Docker: Image dan Container](#15-pengantar-docker-image-dan-container)
  - [16. Dockerfile Multi-Stage untuk Aplikasi Node.js](#16-dockerfile-multi-stage-untuk-aplikasi-nodejs)
  - [17. Preflight Check sebelum Deploy](#17-preflight-check-sebelum-deploy)
  - [18. Aktivitas Kelompok](#18-aktivitas-kelompok)
  - [19. Latihan Individu](#19-latihan-individu)
  - [20. Pemanfaatan AI sebagai Coding Assistant](#20-pemanfaatan-ai-sebagai-coding-assistant)
  - [21. Kuis Formatif](#21-kuis-formatif)
  - [22. Output Pembelajaran — Tugas Finalisasi dan Deployment](#22-output-pembelajaran--tugas-finalisasi-dan-deployment)
    - [Cara Pengumpulan — Push ke Repository GitHub Kelas](#cara-pengumpulan--push-ke-repository-github-kelas)
  - [23. Rubrik Tugas Finalisasi Project](#23-rubrik-tugas-finalisasi-project)
  - [24. Persiapan menuju Pertemuan 16](#24-persiapan-menuju-pertemuan-16)
  - [Lampiran: Kode Referensi](#lampiran-kode-referensi)

---

## 1. Keterkaitan Pertemuan dengan RPS OBE

Pertemuan 15 menutup CPMK118 pada fase **Quality dan Delivery**. Pada Minggu 13, aplikasi diperiksa melalui test. Pada Minggu 14, perilakunya dijelaskan melalui dokumentasi. Pada pertemuan ini, aplikasi disiapkan untuk deployment. Ketiga tahap tersebut saling berkaitan: test memeriksa perilaku aplikasi, dokumentasi menjelaskan cara penggunaannya, sedangkan deployment memastikan aplikasi dapat dijalankan pada lingkungan yang dituju. Pengujian konfigurasi dapat dilakukan secara lokal dengan Docker atau melalui application host dan database yang menyediakan free tier, misalnya Render, Railway, dan Supabase sesuai fungsi layanannya.

```mermaid
timeline
    title Posisi Pertemuan 15 dalam Peta 16 Minggu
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
        Minggu 14 : Dokumentasi API dan integrasi client
        Minggu 15 : Deployment dan finalisasi project (pertemuan ini)
        Minggu 16 : UAS Final Project
```

## 2. Capaian Pembelajaran Pertemuan

| No. | Kemampuan | Indikator |
| :-: | --------- | --------- |
| 1 | Membedakan lingkungan pengembangan dan production | Mahasiswa menyebut perbedaan port, variabel lingkungan, dan cara proses dijalankan |
| 2 | Menyusun build TypeScript untuk production | Mahasiswa menghasilkan `dist/` dan menjalankan `node dist/server.js` tanpa transpilasi ulang |
| 3 | Memvalidasi konfigurasi environment | Mahasiswa menolak nilai yang salah sebelum server membuka port |
| 4 | Mengelola variabel sensitif | Mahasiswa memisahkan `.env` dari repositori dan menyediakan `.env.example` |
| 5 | Menyediakan endpoint kesehatan | Mahasiswa membedakan liveness dan readiness beserta status yang dipakai |
| 6 | Menerapkan graceful shutdown | Mahasiswa menangani `SIGTERM` dan menutup server dengan batas waktu |
| 7 | Menyusun image Docker | Mahasiswa menulis Dockerfile multi-stage dan menjelaskan alasan tiap tahap |
| 8 | Menjalankan pemeriksaan sebelum deploy | Mahasiswa memakai skrip preflight dan menafsirkan keluarannya |

## 3. Pemantik Kasus: Aplikasi yang Hanya Teruji pada Lingkungan Pengembangan Lokal

Seorang mahasiswa mengirim mini project dengan README yang hanya memuat perintah `node server.ts`. Ketika penguji menjalankannya pada lingkungan yang berbeda, muncul tiga masalah. Node.js pada lingkungan tersebut tidak mendukung `--experimental-strip-types`, sehingga sintaks TypeScript ditolak. Port `3015` juga sudah digunakan oleh aplikasi lain, tetapi server berhenti tanpa pesan yang jelas. Setelah port diganti, masalah berikutnya terlihat: nilai `DATABASE_URL` ditulis langsung pada kode dan mengarah ke berkas yang hanya tersedia pada lingkungan pengembangan mahasiswa.

Kode aplikasinya mungkin sudah benar ketika dijalankan pada lingkungan pengembangan. Namun, project tersebut belum memiliki prosedur yang cukup untuk dijalankan pada lingkungan lain. Kasus ini menunjukkan tiga kebutuhan deployment: hasil build harus dapat dijalankan tanpa alat pengembangan, konfigurasi harus dibaca dari luar kode, dan pemeriksaan awal harus dapat menjelaskan penyebab kegagalan.

Diskusikan: kegagalan mana yang seharusnya ditemukan sebelum project dikirim? Jika satu nilai konfigurasi salah, apakah lebih baik aplikasi berhenti saat start atau berjalan dengan nilai bawaan? Siapa yang bertanggung jawab memastikan README memuat cara menjalankan yang benar?

## 4. Perbedaan Lingkungan Pengembangan dan Production

Lingkungan pengembangan mengutamakan kecepatan perubahan. Pada tahap ini, mahasiswa masih sering mengubah kode dan menjalankan test secara lokal. Lingkungan production memiliki kebutuhan yang berbeda: aplikasi harus menunjukkan perilaku yang dapat diprediksi. Perbedaan tujuan tersebut memengaruhi perintah yang dijalankan, sumber konfigurasi, dan cara aplikasi menangani error.

| Aspek | Pengembangan | Production |
|:------|:-------------|:-----------|
| Sumber kode | `server.ts` langsung | `dist/server.js` hasil build |
| Port | Tetap `3015`, ditetapkan pada lingkungan pengembangan | Ditentukan platform lewat `PORT` |
| Variabel | `.env` lokal, boleh berubah | Diberikan platform, diperiksa saat start |
| Alat pengembangan | Seluruh `devDependencies` tersedia | Hanya dependency produksi |
| Pesan error | Boleh memuat detail internal | Tidak membocorkan jejak internal |
| Penghentian proses | `Ctrl+C` pada terminal | `SIGTERM` dari orchestrator |
| Data | Berkas lokal, boleh dikosongkan | Database dengan cadangan |

Praktikum ini tetap memakai penyimpanan di memori agar perhatian mahasiswa tertuju pada proses deployment. Akibatnya, data akan hilang ketika proses dihentikan. Batasan tersebut perlu dicantumkan pada README agar pembaca memahami tujuan contoh ini: mempraktikkan kesiapan deployment, bukan membangun aplikasi production dengan penyimpanan data permanen.

```mermaid
flowchart LR
    A[Kode TypeScript] --> B[Build]
    B --> C[dist/]
    C --> D[Image atau proses production]
    E[.env lokal] -. tidak ikut .-> D
    F[Variabel platform] --> D
    D --> G[Health dan readiness]
```

## 5. Build TypeScript untuk Production

Node.js 22 dapat menjalankan berkas TypeScript melalui `--experimental-strip-types`. `Flag` tersebut masih bersifat eksperimental dan belum tentu tersedia pada platform deployment. Karena itu, proses production menggunakan JavaScript hasil kompilasi. Pemeriksaan tipe dipisahkan dari proses build agar kedua kebutuhan tersebut dapat dijalankan dan dikonfigurasi secara terpisah.

`tsconfig.json` dipakai untuk pemeriksaan tipe dengan `noEmit: true`, sedangkan `tsconfig.build.json` mewarisi berkas pertama dan menyalakan keluaran:

```json
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "noEmit": false,
    "allowImportingTsExtensions": true,
    "rewriteRelativeImportExtensions": true,
    "outDir": "dist",
    "rootDir": "."
  },
  "include": ["app.ts", "server.ts", "src/**/*.ts"]
}
```

Kode sumber memakai impor ber-ekstensi `.ts`, misalnya `import { app } from "./app.ts"`. Opsi `rewriteRelativeImportExtensions` mengubah ekstensi tersebut menjadi `.js` pada hasil kompilasi, sehingga `dist/server.js` dapat memuat `dist/app.js` tanpa penyesuaian manual. Tanpa opsi itu, hasil build akan mencari berkas `.ts` yang tidak disalin ke `dist/`.

```bash
npm run build   # hapus dist/ lalu tsc -p tsconfig.build.json
npm start       # node dist/server.js
```

Skrip `build` menghapus `dist/` melalui `node -e` dan `node:fs`, bukan perintah `rm -rf`, agar perintah yang sama berjalan pada PowerShell, Bash, dan pipeline tanpa perbedaan sintaksis.

Perintah build menghapus `dist/` lebih dahulu untuk mencegah berkas lama tertinggal dari kompilasi sebelumnya. Jika berkas lama dibiarkan, import yang sudah dihapus masih dapat ditemukan. Kondisi itu dapat menyembunyikan masalah pada source code.

`rootDir` diarahkan ke akar project, bukan ke `src/`, karena `app.ts` dan `server.ts` berada di akar. Akibatnya struktur keluaran memuat `dist/src/`, dan impor dari `dist/app.js` menuju `./src/...` tetap konsisten sehingga kode sumber tidak perlu dipindahkan hanya untuk mendapatkan keluaran yang lebih rata.

## 6. Konfigurasi Environment yang Divalidasi

Konfigurasi dibaca sekali, diperiksa seluruhnya, lalu dibekukan dengan `Object.freeze`. Dengan pola ini, nilai yang sudah dipakai oleh bagian lain tidak berubah di tengah proses. Kesalahan konfigurasi juga ditemukan sebelum server membuka port.

```typescript
export const bacaKonfigurasi = (env: NodeJS.ProcessEnv): Konfigurasi => {
  const masalah: string[] = [];
  const lingkungan = bacaLingkungan(env, masalah);
  const port = bacaPort(env, masalah);
  const logLevel = bacaTingkatLog(env, masalah);
  // ...
  if (masalah.length > 0) throw new KonfigurasiError(masalah);
  return Object.freeze({ lingkungan, port, versi, namaAplikasi, logLevel, databaseUrl });
};
```

Perhatikan tiga keputusan pada fungsi ini. Pertama, parameter `env` diterima secara eksplisit, bukan dibaca langsung dari `process.env`. Dengan cara tersebut, test dapat memanggil `bacaKonfigurasi({ PORT: "70000" })` tanpa mengubah environment proses secara global.

Kedua, seluruh masalah dicatat dalam satu daftar. Jika aplikasi hanya menampilkan satu error setiap kali dijalankan, penguji harus memperbaiki konfigurasi secara bertahap dan menjalankan ulang proses beberapa kali. `KonfigurasiError` membawa `masalah: string[]` agar semua temuan dapat diperbaiki dalam satu siklus pemeriksaan.

Ketiga, nilai `NODE_ENV` yang tidak dikenal ditolak. Salah tulis seperti `NODE_ENV=prod` tidak boleh diam-diam dianggap sebagai `development`, karena pemeriksaan khusus production dapat terlewati.

```mermaid
flowchart TD
    A[process.env] --> B[bacaKonfigurasi]
    B --> C{Nilai valid?}
    C -- tidak --> D[KonfigurasiError berisi daftar masalah]
    D --> E[Proses berhenti sebelum listen]
    C -- ya --> F[Object.freeze konfigurasi]
    F --> G[Server, route, dan preflight memakai nilai yang sama]
```

Konfigurasi dimuat melalui `ambilKonfigurasi()`. Skrip preflight memanggil fungsi tersebut agar dapat menangkap `KonfigurasiError` dan menampilkannya sebagai laporan. Server juga memanggil fungsi yang sama sebelum `app.listen`. Jika konfigurasi dibaca ketika module dimuat, error muncul sebelum blok `try` pada skrip preflight sempat menangkapnya.

## 7. Variabel Environment dan Pengelolaan Rahasia

Berkas `.env.example` mendokumentasikan variabel yang dibutuhkan tanpa memuat nilai rahasia, sedangkan berkas `.env` yang berisi nilai sebenarnya tidak pernah masuk repositori.

```bash
NODE_ENV=development
PORT=3015
APP_VERSION=1.0.0
LOG_LEVEL=info
DATABASE_URL=file:./data/dev.db
```

```gitignore
node_modules/
dist/
.env
*.log
```

Gunakan aturan pengelolaan berikut:

1. Perbarui `.env.example` setiap kali menambahkan environment variable. Pembaca yang menyalin berkas tersebut menjadi `.env` akan memperoleh daftar konfigurasi yang lengkap.
2. Terima nilai rahasia dari platform. Jangan menuliskannya pada kode, README, atau berkas contoh. Sebelum dicetak, samarkan nilai sensitif melalui fungsi `samarkanDatabaseUrl`. Fungsi tersebut mengganti bagian akun pada URL dengan `***` agar password tidak muncul pada log pipeline.

```typescript
export const samarkanDatabaseUrl = (nilai: string): string => {
  if (nilai === "") return "(belum diisi)";
  const pola = /^(?<skema>[a-z]+:\/\/)(?<akun>[^@/]+@)?(?<sisa>.*)$/i;
  const cocok = pola.exec(nilai);
  if (cocok?.groups === undefined) return nilai;
  const akun = cocok.groups.akun === undefined ? "" : "***@";
  return `${cocok.groups.skema}${akun}${cocok.groups.sisa}`;
};
```

Penyamaran hanya diterapkan pada keluaran. Aplikasi tetap memakai nilai asli untuk membuat koneksi, sedangkan laporan preflight menampilkan bentuk yang aman untuk dibagikan pada tiket atau catatan rapat.

## 8. Database Production

Mini project pada pertemuan sebelumnya memakai penyimpanan di memori atau berkas lokal. Pada production, platform memberikan alamat database melalui `DATABASE_URL`, misalnya `postgres://pengguna:kata_sandi@host:5432/nama_basis_data`. Aplikasi baru dapat membuat koneksi setelah environment variable tersebut tersedia.

Contoh pada pertemuan ini belum membuka koneksi database. Meskipun demikian, `DATABASE_URL` tetap diwajibkan ketika `NODE_ENV=production`. Pemeriksaan ini memastikan instance yang belum memiliki konfigurasi penting tidak menerima trafik. Pada project yang sudah memakai database, pemeriksaan tersebut dapat dilanjutkan dengan ping koneksi pada endpoint readiness.

| Kebutuhan | Cara pengembangan | Cara production |
|:----------|:------------------|:----------------|
| Alamat database | Berkas lokal | `DATABASE_URL` dari platform |
| Skema | Dibuat manual | Migrasi dijalankan sebelum rilis |
| Cadangan | Tidak ada | Dijadwalkan oleh layanan database |
| Rahasia | Ditulis pada `.env` | Disimpan pada secret manager |

Jalankan migrasi sebagai langkah tersendiri, tidak di dalam `npm start`. Beberapa instance dapat aktif secara bersamaan. Jika setiap instance menjalankan migrasi, perubahan skema yang sama dapat diproses lebih dari sekali. Pola yang umum adalah menjalankan migrasi satu kali pada tahap rilis, kemudian menyalakan instance baru setelah skema siap.

### 8.1 Menguji Konfigurasi dengan Layanan Free Tier

Layanan yang menyediakan free tier dapat dipakai untuk menguji konfigurasi deployment tanpa langsung menggunakan infrastruktur berbayar. Gunakan layanan tersebut hanya untuk data latihan dan periksa ketentuan paketnya karena batas penyimpanan, waktu aktif, kuota request, dan masa berlaku dapat berubah.

[Supabase](https://supabase.com/) dapat digunakan sebagai layanan PostgreSQL untuk project yang membutuhkan database production atau database uji jarak jauh. Supabase bukan tempat untuk menjalankan proses Node.js secara terus-menerus. Karena itu, arsitektur pengujian biasanya memisahkan database pada Supabase dari aplikasi backend yang dijalankan pada application host atau container host yang mendukung Node.js.

Alur konfigurasi yang perlu dipahami:

1. Buat project database dan ambil connection string dari dashboard layanan.
2. Simpan connection string sebagai secret `DATABASE_URL` pada platform atau pada `.env` lokal yang tidak di-*commit*.
3. Tetapkan `NODE_ENV=production` dan gunakan `PORT` yang diberikan application host. Jangan mengunci port platform pada kode.
4. Jalankan migration production sesuai ORM yang digunakan, misalnya `prisma migrate deploy`.
5. Jalankan `npm run preflight`, `npm run build`, dan test endpoint `/health` serta `/ready`.
6. Periksa log, status response, dan kemampuan aplikasi membaca data dari database.

Untuk menguji aplikasi secara gratis, gunakan application host atau container host yang menyediakan free tier atau trial sesuai kebijakan terbaru penyedia layanan. Supabase dapat tetap digunakan sebagai database, sedangkan Docker dapat dipakai untuk memastikan image yang dikirim ke host memiliki konfigurasi yang sama dengan pengujian lokal. Jangan menaruh `DATABASE_URL`, password, atau token pada Dockerfile, README, dan repository.

Contoh layanan application host yang dapat dijadikan referensi:

| Layanan | Kegunaan untuk latihan | Hal yang perlu diperhatikan |
|:--------|:-----------------------|:-----------------------------|
| [Render](https://render.com/docs/free) | Menjalankan backend sebagai free web service dari repository Git | Free service dapat dihentikan sementara setelah tidak menerima trafik dan memiliki batas jam penggunaan |
| [Railway](https://docs.railway.com/pricing/free-plan) | Menjalankan service atau container dengan free plan dan trial untuk akun baru | Kuota penggunaan dan kredit trial terbatas; service dapat berhenti setelah kuota habis |

Layanan tersebut hanya menjadi referensi untuk menguji konfigurasi deployment. Sebelum digunakan, baca kembali dokumentasi dan kebijakan terbaru penyedia layanan. Pastikan application membaca `PORT` dari environment, menyediakan `/health`, menyimpan secret pada konfigurasi platform, dan menggunakan database yang sesuai. Free tier tidak dimaksudkan untuk data penting atau layanan production tanpa pengamanan dan pemantauan yang memadai.

## 9. Menjalankan Proses di Lingkungan Production

Perintah `npm start` menjalankan `node dist/server.js`. Pada praktikum, satu instance sudah cukup. Pada layanan nyata, platform atau process manager biasanya mengelola proses tersebut. Komponen itu dapat menyalakan ulang proses yang berhenti dan mengirimkan signal penghentian ketika instance diganti.

Sebelum menyalakan proses, lakukan beberapa pemeriksaan. Pastikan `dist/server.js` tersedia melalui `npm run preflight` ketika `NODE_ENV=production`. Pastikan port dibaca dari `PORT`, bukan ditulis tetap pada kode. Jalankan proses tanpa hak istimewa penuh, terutama di dalam container. Terakhir, tulis log ke `stdout` dan `stderr` agar platform dapat mengumpulkan kedua aliran tersebut.

Penyimpanan log di dalam container sering menimbulkan masalah. Berkas tersebut dapat hilang ketika container diganti. Sebaliknya, platform mengumpulkan `stdout` dan `stderr`, sehingga log dapat dicari berdasarkan waktu maupun `requestId`.

## 10. Liveness, Readiness, dan Pemeriksaan Kesehatan

Kedua endpoint kesehatan menjawab pertanyaan yang berbeda. Karena itu, keduanya perlu dipisahkan.

| Endpoint | Pertanyaan yang dijawab | Tindakan platform | Ketergantungan |
|:---------|:------------------------|:------------------|:---------------|
| `/health` | Apakah proses masih hidup? | Nyalakan ulang jika gagal | Tidak boleh bergantung database |
| `/ready` | Apakah instance siap menerima trafik? | Hentikan pengiriman trafik sementara | Boleh memeriksa konfigurasi dan dependency |

```typescript
healthRoutes.get("/ready", (request, response) => {
  const kesiapan = susunKesiapan(bacaKonfigurasi(), mulaiPada);
  response.status(kesiapan.status === "siap" ? 200 : 503).json({
    success: kesiapan.status === "siap",
    data: kesiapan,
    requestId: (request as RequestBerId).requestId ?? "-",
  });
});
```

Readiness mengembalikan status `503` untuk memberi tahu load balancer bahwa instance tersedia, tetapi belum siap menerima trafik. Proses tetap hidup dan dapat kembali menerima trafik setelah pemeriksaan berhasil. Liveness sebaiknya tidak memeriksa database. Jika database sedang lambat, pemeriksaan semacam itu dapat memicu restart berulang, meskipun proses aplikasi masih berjalan dengan baik.

```mermaid
sequenceDiagram
    participant P as Platform
    participant A as Instance baru
    participant L as Load balancer
    P->>A: GET /health
    A-->>P: 200 status up
    P->>A: GET /ready
    A-->>P: 503 belum siap
    Note over A: konfigurasi dan penyimpanan diperiksa
    P->>A: GET /ready
    A-->>P: 200 siap
    P->>L: daftarkan instance
    L->>A: trafik dialihkan
```

Fungsi penyusun data readiness dipisahkan dari route agar dapat diuji tanpa HTTP. `susunKesiapan` juga menerima waktu sekarang sebagai parameter opsional. Dengan demikian, test dapat memeriksa perhitungan uptime tanpa menunggu waktu berlalu.

## 11. Graceful Shutdown

Ketika platform mengganti instance, proses menerima `SIGTERM`. Tanpa penanganan khusus, proses dapat langsung berhenti dan memutus request yang sedang diproses. Penanganan signal memberi kesempatan kepada server untuk menutup koneksi baru, menyelesaikan request yang masih berjalan, lalu keluar dengan exit code yang sesuai.

```typescript
const tutupServer = (sinyal: NodeJS.Signals): void => {
  const paksa = setTimeout(() => process.exit(1), BATAS_TUTUP_MS);
  paksa.unref();

  server.close((galat) => {
    clearTimeout(paksa);
    if (galat !== undefined && galat !== null) process.exit(1);
    process.exit(0);
  });
};

process.on("SIGTERM", tutupServer);
process.on("SIGINT", tutupServer);
```

Perhatikan dua bagian pada pola ini:

1. `server.close()` berhenti menerima koneksi baru, tetapi menunggu koneksi aktif selesai.
2. Timer paksa memberi batas waktu untuk koneksi yang tidak selesai. `paksa.unref()` memastikan timer tidak menahan event loop setelah semua koneksi selesai. Tanpa batas waktu, platform pada akhirnya dapat mengirim `SIGKILL`.

Nilai `10_000` milidetik memberi waktu bagi proses untuk menyelesaikan penutupan. Platform umumnya memiliki tenggang sekitar 30 detik sebelum mengirim `SIGKILL`, sehingga masih tersedia waktu untuk menulis log penutupan. Pada layanan dengan request berdurasi panjang, sesuaikan batas tersebut dengan durasi request terlama yang masih dapat diterima.

```mermaid
flowchart LR
    A[SIGTERM] --> B[catat sinyal]
    B --> C[server.close]
    C --> D{request aktif selesai?}
    D -- ya --> E[exit 0]
    D -- tidak --> F[timer batas habis]
    F --> G[exit 1]
```

## 12. Logging Production dan Korelasi Request

Log production ditulis sebagai satu baris JSON agar dapat diurai oleh log collector. Setiap baris memuat waktu, tingkat, pesan, dan `requestId`.

```typescript
process.stderr.write(`${JSON.stringify({
  waktu: new Date().toISOString(),
  tingkat: muatan.statusCode >= 500 ? "error" : "warn",
  pesan: muatan.message,
  requestId,
  statusCode: muatan.statusCode,
  code: muatan.code,
})}\n`);
```

Jelaskan keputusan berikut:

- Status `5xx` dicatat sebagai `error`, sedangkan `4xx` dicatat sebagai `warn`. Error dari client tidak selalu menunjukkan kegagalan sistem, tetapi jumlahnya tetap perlu dipantau.
- `requestId` berasal dari middleware yang juga mengirim header `X-Request-Id`. Dengan nilai tersebut, tim dapat menemukan baris log yang berkaitan dengan satu request.
- Detail internal tidak dikirim ke client. Error yang tidak dikenali dikirim sebagai `INTERNAL` dengan pesan umum, sedangkan detailnya tetap tersedia pada log.

Nilai rahasia juga tidak boleh ditulis pada log. Karena itu, samarkan `DATABASE_URL` sebelum mencetaknya dan jangan mencatat body request secara utuh.

## 13. Artefak Build, `.gitignore`, dan `.dockerignore`

Repositori dan image tidak boleh memuat tiga kategori berkas berikut: dependency hasil pemasangan, hasil build, dan berkas lingkungan.

| Berkas atau folder | Alasan tidak disertakan |
|:-------------------|:------------------------|
| `node_modules/` | Dapat dipasang ulang dari lockfile; ukurannya besar |
| `dist/` | Dihasilkan dari sumber; versi lama dapat menyesatkan |
| `.env` | Memuat nilai rahasia |
| `*.log` | Berisi jejak runtime, bukan sumber |
| `tests/`, `coverage/` | Tidak diperlukan saat menjalankan aplikasi |

`.dockerignore` memakai daftar serupa dengan tambahan `.git`. Tanpa berkas ini, perintah `docker build` mengirim seluruh isi folder sebagai build context, termasuk `node_modules` dari lingkungan pengembangan. Dependency yang dibuat untuk sistem operasi tersebut dapat ikut masuk ke image.

Sertakan `package-lock.json` karena lockfile membuat `npm ci` memasang versi yang sama dengan versi yang diuji. Dengan demikian, perbedaan versi dependency tidak menjadi penyebab error yang sulit dilacak.

## 14. Git sebagai Bagian Finalisasi Project

Deployment yang dapat diulang memerlukan riwayat perubahan yang jelas. Sebelum rilis akhir, periksa beberapa hal berikut pada repositori:

1. `README.md` memuat cara memasang dependency, menjalankan test, membangun, dan menyalakan server.
2. `.env.example` mencantumkan seluruh variabel yang dibutuhkan.
3. Tidak ada nilai rahasia pada riwayat commit. Jika pernah terlanjur dikirim, nilai itu harus diganti, bukan sekadar dihapus pada commit berikutnya.
4. Riwayat commit menjelaskan perubahan, misalnya `tambah endpoint kesehatan` atau `perbaiki validasi stok`, sedangkan tag rilis seperti `v1.0.0` menandai versi yang diserahkan.

Pemeriksaan nilai rahasia dapat dilakukan sebelum push:

```bash
git status
git diff --cached
git log --oneline -- .env
```

Perintah ketiga mencari riwayat berkas `.env`. Jika keluaran kosong, berkas itu belum pernah masuk repositori. Pemeriksaan ini tidak menggantikan pemindai rahasia otomatis, tetapi cukup untuk kebutuhan project mata kuliah.

## 15. Pengantar Docker: Image dan Container

Docker mengemas aplikasi beserta dependency-nya menjadi **image**. Ketika image dijalankan, Docker membuat **container** dengan berkas dan prosesnya sendiri. Container dapat menulis berkas tanpa mengubah image. Container baru dari image yang sama akan dimulai dari keadaan awal.

| Istilah | Arti | Padanan pada Node.js |
|:--------|:-----|:---------------------|
| Image | Cetak biru berisi berkas dan perintah | `node_modules` + `dist` + `package.json` |
| Container | Proses yang berjalan dari image | `node dist/server.js` |
| Dockerfile | Resep pembentukan image | Daftar perintah build |
| Registry | Tempat menyimpan image | Penyimpanan image tim |
| Volume | Penyimpanan di luar container | Folder data yang bertahan |

Docker tidak menggantikan pengelolaan konfigurasi. Environment variable tetap diberikan dari luar melalui `-e` atau berkas Compose, dan secret tetap tidak ditulis pada Dockerfile. Docker membantu menyediakan lingkungan yang konsisten, termasuk versi Node.js, dependency, dan struktur berkas.

## 16. Dockerfile Multi-Stage untuk Aplikasi Node.js

Dockerfile pada praktikum memakai dua tahap. Tahap `build` memasang seluruh dependency dan mengompilasi TypeScript. Setelah itu, `devDependencies` dibuang. Tahap `runtime` hanya menyalin berkas yang dibutuhkan untuk menjalankan aplikasi.

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY tsconfig.json tsconfig.build.json ./
COPY app.ts server.ts ./
COPY src ./src
RUN npm run build && npm prune --omit=dev

FROM node:22-alpine AS runtime
WORKDIR /app
ENV NODE_ENV=production
COPY --from=build /app/node_modules ./node_modules
COPY --from=build /app/dist ./dist
USER node
CMD ["node", "dist/server.js"]
```

Setiap baris pada Dockerfile memiliki tujuan:

- `npm ci` dipakai, bukan `npm install`, karena `ci` memasang persis mengikuti lockfile dan gagal jika lockfile tidak sesuai `package.json`.
- `npm prune --omit=dev` membuang compiler dan tipe dari image akhir. TypeScript tidak dibutuhkan saat menjalankan JavaScript hasil build.
- `USER node` menjalankan proses tanpa hak istimewa. Jika aplikasi disusupi, penyerang tidak langsung mendapat hak root di dalam container.
- `HEALTHCHECK` memakai `/health`, bukan `/ready`, agar container tidak dianggap gagal hanya karena dependency eksternal sedang tidak tersedia.

```bash
docker build -t prak-backend-15 .
docker run --rm -e NODE_ENV=production \
  -e DATABASE_URL=file:/data/app.db -p 3015:3015 prak-backend-15
```

Perintah tersebut membangun image dari Dockerfile, lalu menjalankan container dengan konfigurasi production. Opsi `--rm` menghapus container setelah proses berhenti, sedangkan `-p 3015:3015` meneruskan port container ke port pada host. Image dapat diperiksa dengan `docker image ls`, dan container yang sedang berjalan dapat diperiksa dengan `docker ps`.

Jika Docker belum tersedia, pasang Docker terlebih dahulu agar image dapat diuji. Pada macOS dan Windows, gunakan [Docker Desktop](https://docs.docker.com/desktop/), sedangkan pada Linux gunakan [Docker Engine](https://docs.docker.com/engine/install/) dan [Docker Compose Plugin](https://docs.docker.com/compose/install/linux/). Setelah instalasi selesai, pastikan Docker daemon aktif, lalu verifikasi pemasangan:

```bash
docker --version
docker compose version
docker run --rm hello-world
```

Setelah perintah verifikasi berhasil, ulangi `docker build` dan `docker run` pada contoh ini. Pengujian image perlu mencakup pemeriksaan bahwa container dapat dimulai, endpoint `/health` dapat diakses, dan proses berhenti dengan benar ketika menerima `SIGTERM`.

## 17. Preflight Check sebelum Deploy

Skrip preflight memeriksa tiga hal sebelum proses production dinyalakan: versi Node.js, konfigurasi environment, dan keberadaan hasil build. Keluaran JSON membuat hasil pemeriksaan dapat dibaca oleh mahasiswa dan diurai oleh pipeline.

```bash
npm run preflight
```

```json
{
  "node": "24.22.1",
  "envLokal": false,
  "lingkungan": "development",
  "port": 3015,
  "versi": "1.0.0",
  "logLevel": "info",
  "databaseUrl": "file:./data/dev.db",
  "buildSiap": true,
  "masalah": []
}
```

Ketika `NODE_ENV=production` tanpa `DATABASE_URL`, skrip menampilkan daftar masalah dan mengembalikan exit code `1`:

```json
{
  "lingkungan": "(tidak valid)",
  "buildSiap": false,
  "masalah": ["DATABASE_URL wajib diisi ketika NODE_ENV=production"]
}
```

Exit code menjadi bagian dari kontrak pipeline. Langkah deploy berikutnya hanya dijalankan jika preflight mengembalikan `0`. Dengan aturan ini, instance yang konfigurasinya salah tidak menerima trafik.

```mermaid
flowchart LR
    A[git push] --> B[CI: npm ci]
    B --> C[npm test]
    C --> D[npm run build]
    D --> E[npm run preflight]
    E -- exit 0 --> F[Deploy]
    E -- exit 1 --> G[Pipeline berhenti]
```

## 18. Aktivitas Kelompok

Siapkan mini project kelompok agar dapat dijalankan pada lingkungan production. Kerjakan berurutan:

1. Tambahkan `tsconfig.build.json`, lalu pastikan `npm run build` menghasilkan `dist/server.js`.
2. Ganti seluruh nilai konfigurasi yang ditulis tetap dengan pembacaan environment. Laporkan seluruh kesalahan konfigurasi dalam satu error.
3. Tambahkan `/health` dan `/ready` dengan status yang berbeda sesuai hasil pemeriksaan.
4. Tambahkan penanganan `SIGTERM` dengan batas waktu, lalu buktikan request yang sedang berjalan tidak terputus.
5. Tulis `.env.example`, `.gitignore`, dan `.dockerignore`, lalu susun Dockerfile multi-stage beserta berkas Compose untuk satu layanan.
6. Tulis skrip preflight yang mengembalikan exit code `1` saat konfigurasi production tidak lengkap.

Tukarkan hasil dengan kelompok lain, minta mereka menjalankan project hanya berdasarkan README dan `.env.example`, lalu catat setiap langkah yang menimbulkan pertanyaan karena bagian itu menandakan dokumentasi yang belum lengkap.

## 19. Latihan Individu

1. Jalankan `npm run preflight` tanpa `NODE_ENV`, ulangi dengan `NODE_ENV=production`, lalu bandingkan keluaran dan exit code keduanya.
2. Hapus `dist/` dan jalankan `NODE_ENV=production npm run preflight`, lalu jelaskan mengapa hasilnya gagal.
3. Ubah `PORT` menjadi `70000` dan amati pesan yang dihasilkan. Kembalikan nilainya setelah selesai.
4. Kirim `SIGTERM` ke `node dist/server.js` ketika sebuah request sedang diproses, lalu periksa log penutupan.
5. Tambahkan satu variabel baru, misalnya `CORS_ORIGIN`, pada `bacaKonfigurasi`, `.env.example`, dan README praktikum.
6. Jalankan `docker build` pada mesin dengan Docker aktif, catat ukuran image sebelum serta sesudah `npm prune --omit=dev`, lalu ubah `BATAS_TUTUP_MS` menjadi `1` dan jelaskan risiko yang muncul pada layanan dengan request lambat.

## 20. Pemanfaatan AI sebagai Coding Assistant

**Gunakan AI untuk:**

- Memeriksa apakah setiap variabel pada `.env.example` benar-benar dibaca kode, lalu menyarankan pemeriksaan tambahan pada skrip preflight misalnya pemeriksaan versi Node.js.
- Menjelaskan perbedaan `npm ci` dan `npm install` beserta akibatnya pada hasil build.

**Jangan gunakan AI untuk:**

- Menghasilkan Dockerfile tanpa memahami alasan setiap baris, terutama `USER` dan `HEALTHCHECK`.
- Meminta nilai rahasia atau menempelkan `.env` yang berisi kata sandi ke dalam percakapan, termasuk menerima saran penghapusan pemeriksaan konfigurasi agar pipeline lebih cepat.

**Etika di kelas:**

1. Cantumkan penggunaan AI pada refleksi tugas, jelaskan bagian yang diubah, dan uji setiap saran dengan `npm run preflight`, `npm test`, serta `npm run build` sebelum diserahkan.
2. Anda tetap bertanggung jawab atas keamanan nilai rahasia dan kebenaran perintah deployment.

## 21. Kuis Formatif

1. Mengapa proses production menjalankan `dist/server.js`, bukan `server.ts`?
2. Apa fungsi `rewriteRelativeImportExtensions` pada `tsconfig.build.json`?
3. Mengapa seluruh masalah konfigurasi dicatat, bukan dilempar satu per satu?
4. Apa perbedaan liveness dan readiness beserta tindakan platform pada masing-masing?
5. Mengapa readiness mengembalikan `503`, bukan menutup proses?
6. Apa yang terjadi jika `SIGTERM` diterima tanpa penanganan?
7. Mengapa `npm ci` dipakai pada Dockerfile, bukan `npm install`?
8. Apa manfaat `USER node` pada tahap runtime?
9. Mengapa exit code preflight penting bagi pipeline?
10. Mengapa `DATABASE_URL` disamarkan sebelum dicetak?

## 22. Output Pembelajaran — Tugas Finalisasi dan Deployment

Finalisasi mini project kelompok agar dapat dijalankan pada lingkungan production dengan cakupan minimum berikut:

1. Build TypeScript menghasilkan `dist/server.js` dan dapat dijalankan dengan `npm start`.
2. Konfigurasi dibaca dari environment, divalidasi, dan seluruh masalah dilaporkan sekaligus.
3. Endpoint `/health` dan `/ready` tersedia dengan status yang sesuai.
4. `SIGTERM` ditangani dengan batas waktu penutupan.
5. `.env.example`, `.gitignore`, dan `.dockerignore` tersedia dan konsisten, serta Dockerfile multi-stage beserta `compose.yaml` disertakan.
6. Skrip preflight mengembalikan exit code yang benar dan README memuat cara memasang, menguji, membangun, serta menjalankan project, termasuk daftar variabel environment.

Sertakan catatan hasil pengujian: keluaran `npm test`, `npm run build`, `npm run preflight`, dan bukti penanganan `SIGTERM`. Jika Docker digunakan, sertakan pula hasil `docker build`, `docker run`, pemeriksaan endpoint `/health`, dan pemeriksaan `docker compose config`.

### Cara Pengumpulan — Push ke Repository GitHub Kelas

| Kelas | Repository | Folder |
|:------|:-----------|:-------|
| SI-VA | `SI-VA-Backend` | `tugas/<nim>-<nama>/` |
| SI-VB | `SI-VB-Backend` | `tugas/<nim>-<nama>/` |

Langkah pengumpulan:

1. Buat branch menggunakan NIM Anda, lalu perbarui mini project pada folder `tugas/<nim>-<nama>/`.
2. Jalankan `npm install`, `npm test`, `npm run typecheck`, dan `npm run build`.
3. Jalankan `npm run preflight` pada `NODE_ENV=development` dan `NODE_ENV=production`, lalu catat keluarannya pada README.
4. Nyalakan server dari `dist/`, kirim `SIGTERM`, catat log penutupan, lalu commit dan push branch untuk membuat Pull Request.

Pastikan `node_modules/`, `dist/`, `.env`, dan berkas database tidak ikut di-*commit*. Periksa `git status` sebelum push.

## 23. Rubrik Tugas Finalisasi Project

| Kriteria | Bobot | 4 (Sangat Baik) | 3 (Baik) | 2 (Cukup) | 1 (Perlu Bimbingan) |
|:---------|:-----:|:----------------|:---------|:----------|:--------------------|
| Build dan struktur project | 15% | `dist/server.js` berjalan; sumber dan hasil build terpisah rapi | Build berjalan dengan satu penyesuaian manual | Build berhasil tetapi hasilnya belum dapat dijalankan | Build tidak berhasil |
| Konfigurasi environment | 20% | Seluruh variabel divalidasi; semua masalah dilaporkan sekaligus | Sebagian variabel belum divalidasi | Nilai masih ditulis tetap pada kode | Konfigurasi tidak dibaca dari environment |
| Endpoint kesehatan | 15% | Liveness dan readiness dipisahkan beserta status yang tepat | Keduanya ada tetapi belum dibedakan | Hanya satu endpoint | Tidak ada endpoint kesehatan |
| Graceful shutdown | 15% | `SIGTERM` ditangani dengan batas waktu dan log | Sinyal ditangani tanpa batas waktu | Server ditutup tanpa menunggu request | Tidak ditangani |
| Docker dan berkas pendukung | 15% | Dockerfile multi-stage, Compose, dan berkas ignore konsisten | Dockerfile ada, satu berkas pendukung belum lengkap | Dockerfile sederhana tanpa tahap terpisah | Tidak ada Dockerfile |
| Preflight, dokumentasi, dan bukti | 20% | Exit code benar; README lengkap; bukti pengujian dicatat | Dokumentasi kurang satu bagian | README singkat tanpa bukti | Tidak ada dokumentasi atau bukti |

**Nilai akhir = Σ(bobot × skor) / 4 × 100**, dengan bobot berupa proporsi, misalnya 15% ditulis sebagai 0,15.

## 24. Persiapan menuju Pertemuan 16

Pertemuan 16 adalah **UAS Final Project**. Penilaian dilakukan melalui repository yang Anda serahkan: source code, dokumentasi, pengujian, konfigurasi, dan bukti yang dapat diperiksa. Tidak ada demonstrasi di kelas. Siapkan:

1. Mini project yang berjalan dari `dist/` dengan `npm start`, beserta dokumen OpenAPI dan client dari Pertemuan 14.
2. Test suite yang lulus beserta keluarannya.
3. README yang memuat cara menjalankan, daftar endpoint, dan variabel environment.
4. Catatan keputusan teknis: alasan pemilihan struktur, penanganan error, dan cara konfigurasi divalidasi.

Latih pemeriksaan pada clone baru agar README dapat diikuti tanpa penjelasan lisan. Siapkan satu alur utama yang terdokumentasi, misalnya membuat data, membacanya kembali, lalu memperlihatkan bentuk error ketika masukan tidak valid.

## Lampiran: Kode Referensi

Kode lengkap tersedia pada [`code/pertemuan-15/`](../code/pertemuan-15/).

| File | Tujuan |
|:-----|:-------|
| `package.json` | Skrip `build`, `start`, `start:dev`, `preflight`, `test`, dan `typecheck` |
| `tsconfig.json` | Pemeriksaan tipe tanpa keluaran |
| `tsconfig.build.json` | Kompilasi ke `dist/` dengan penulisan ulang ekstensi impor |
| `app.ts` | Aplikasi Express tanpa `listen()` agar dapat diuji |
| `server.ts` | Port dari environment, penanganan `SIGTERM`, dan batas penutupan |
| `src/config/env.ts` | Pembacaan, validasi, pembekuan konfigurasi, dan penyamaran URL |
| `src/config/jenis.ts` | Tipe lingkungan dan tingkat log |
| `src/health/kesiapan.ts` | Penyusunan data liveness dan readiness |
| `src/errors/app-error.ts` | Kode error yang stabil antara pengembangan dan production |
| `src/errors/error-handler.ts` | Bentuk response error dan log JSON |
| `src/middleware/request-context.middleware.ts` | `X-Request-Id` untuk korelasi log |
| `src/middleware/not-found.middleware.ts` | Penerusan 404 ke error handler |
| `src/validation/buku.validation.ts` | Validasi body dan query tanpa konversi paksa |
| `src/service/buku.service.ts` | Aturan bisnis dengan penyimpanan di memori |
| `src/controller/buku.controller.ts` | Handler yang memakai konfigurasi tervalidasi |
| `src/routes/health.routes.ts` | Endpoint `/health` dan `/ready` |
| `src/routes/buku.routes.ts` | Pemetaan endpoint buku |
| `scripts/preflight.ts` | Pemeriksaan Node.js, konfigurasi, dan hasil build |
| `Dockerfile` | Build multi-stage dan runtime tanpa devDependency |
| `compose.yaml` | Contoh layanan tunggal dengan healthcheck |
| `.env.example` | Daftar variabel environment |
| `tests/unit/konfigurasi.test.ts` | Test validasi konfigurasi dan penyamaran URL |
| `tests/unit/kesiapan.test.ts` | Test uptime dan status kesiapan |
| `tests/integration/deploy.test.ts` | Test endpoint kesehatan, alur buku, dan bentuk error |
| `tests/helpers.ts` | Server port `0`, `fetch`, dan pembantu assertion |
