# Pertemuan 16 — UAS: Final Project Individual

| | |
|:--|:--|
| **Minggu** | 16 |
| **Tanggal** | Senin, 28 Desember 2026 (SI-VA) / Selasa, 29 Desember 2026 (SI-VB) |
| **CPMK** | CPMK118 |
| **Model Pembelajaran** | Project Based Learning |
| **Stack** | Node.js 22+, Express.js 5, TypeScript, database, Docker |

> **Catatan penting:** Pertemuan 16 adalah **Ujian Akhir Semester (UAS)** dalam bentuk final project individual. Tidak ada demonstrasi atau presentasi di kelas. Penilaian dilakukan berdasarkan project, dokumentasi, dan bukti pengujian yang dikumpulkan melalui repository GitHub. Materi ini membantu Anda memeriksa kesiapan project sebelum melakukan push terakhir.

---

## Daftar Isi

- [Pertemuan 16 — UAS: Final Project Individual](#pertemuan-16--uas-final-project-individual)
  - [Daftar Isi](#daftar-isi)
  - [1. Keterkaitan Pertemuan dengan RPS OBE](#1-keterkaitan-pertemuan-dengan-rps-obe)
  - [2. Capaian Pembelajaran Pertemuan](#2-capaian-pembelajaran-pertemuan)
  - [3. Pemantik Kasus: Kesiapan Project pada Hari Pengumpulan](#3-pemantik-kasus-kesiapan-project-pada-hari-pengumpulan)
  - [4. Ruang Lingkup UAS](#4-ruang-lingkup-uas)
  - [5. Kriteria Kelayakan Final Project](#5-kriteria-kelayakan-final-project)
  - [6. Bukti yang Harus Disiapkan](#6-bukti-yang-harus-disiapkan)
  - [7. Alur Pemeriksaan Sebelum Pengumpulan](#7-alur-pemeriksaan-sebelum-pengumpulan)
  - [8. Skenario Verifikasi Mandiri](#8-skenario-verifikasi-mandiri)
  - [9. Menyiapkan Data dan Lingkungan Pengujian](#9-menyiapkan-data-dan-lingkungan-pengujian)
  - [10. Menjelaskan Arsitektur Aplikasi](#10-menjelaskan-arsitektur-aplikasi)
  - [11. Menjelaskan Kontrak API](#11-menjelaskan-kontrak-api)
  - [12. Menjelaskan Keamanan](#12-menjelaskan-keamanan)
  - [13. Menjelaskan Keandalan](#13-menjelaskan-keandalan)
  - [14. Menjelaskan Deployment](#14-menjelaskan-deployment)
  - [15. Verifikasi Kasus Negatif](#15-verifikasi-kasus-negatif)
  - [16. Menilai Keputusan Teknis](#16-menilai-keputusan-teknis)
  - [17. Evaluasi Hasil Project](#17-evaluasi-hasil-project)
  - [18. Aktivitas Persiapan Individual](#18-aktivitas-persiapan-individual)
  - [19. Latihan Individu](#19-latihan-individu)
  - [20. Pemanfaatan AI sebagai Coding Assistant](#20-pemanfaatan-ai-sebagai-coding-assistant)
  - [21. Kuis Formatif](#21-kuis-formatif)
  - [22. Output Pembelajaran — Final Project Individual](#22-output-pembelajaran--final-project-individual)
    - [Cara Pengumpulan — Push ke Repository GitHub Kelas](#cara-pengumpulan--push-ke-repository-github-kelas)
  - [23. Rubrik UAS](#23-rubrik-uas)
  - [24. Refleksi Akhir dan Arah Lanjutan](#24-refleksi-akhir-dan-arah-lanjutan)
  - [Lampiran: Berkas Pendukung](#lampiran-berkas-pendukung)

---

## 1. Keterkaitan Pertemuan dengan RPS OBE

Pertemuan 16 menutup **CPMK118**, yaitu fase **Quality dan Delivery** pada minggu 13 sampai 16. Tahapan ini dimulai dengan test suite, dilanjutkan dengan dokumentasi API, diterapkan pada deployment, lalu ditutup dengan pengumpulan final project. Setiap tahap menghasilkan bukti yang berbeda: test menghasilkan laporan kelulusan, dokumentasi menghasilkan kontrak, deployment menghasilkan konfigurasi yang dapat dijalankan, dan repository menunjukkan keputusan teknis pada project.

```mermaid
timeline
    title Posisi Pertemuan 16 dalam Peta 16 Minggu
    section API Core
        Minggu 4-5 : Express.js dan RESTful API
        Minggu 6-7 : Database, ORM, dan CRUD
        Minggu 8 : UTS Mini Project
    section Keamanan dan Keandalan
        Minggu 9 : Authentication
        Minggu 10 : JWT dan authorization
        Minggu 11 : Keamanan backend dan API
        Minggu 12 : Error handling, logging, konfigurasi
    section Quality dan Delivery
        Minggu 13 : Testing REST API
        Minggu 14 : Dokumentasi API dan integrasi client
        Minggu 15 : Deployment dan finalisasi project
        Minggu 16 : UAS final project individual (pertemuan ini)
```

Nilai UAS tidak ditentukan oleh jumlah fitur. Project dengan tiga endpoint yang dijelaskan secara tepat dapat dipertanggungjawabkan dengan lebih baik daripada project dengan dua puluh endpoint yang tidak disertai bukti pengujian, keamanan, dan penanganan error. Penilaian berfokus pada kedalaman pemahaman karena kemampuan tersebut dapat diterapkan ketika Anda mengembangkan sistem lain.

## 2. Capaian Pembelajaran Pertemuan

| No. | Kemampuan | Indikator |
| :-: | --------- | --------- |
| 1 | Menjalankan final project secara mandiri | Aplikasi berjalan dari hasil build pada lingkungan pengujian |
| 2 | Menjelaskan arsitektur aplikasi | Mahasiswa menunjukkan pembagian route, controller, service, dan lapisan data |
| 3 | Menjelaskan kontrak API | Mahasiswa menyebut method, path, status, dan bentuk response utama |
| 4 | Menunjukkan pengujian | Mahasiswa menjalankan test suite dan menafsirkan hasilnya |
| 5 | Menunjukkan penerapan keamanan | Mahasiswa menjelaskan validasi, autentikasi, otorisasi, dan pengelolaan rahasia |
| 6 | Menunjukkan kesiapan deployment | Mahasiswa menjelaskan build, environment variable, health check, dan penutupan proses |
| 7 | Menangani kasus negatif | Mahasiswa memperlihatkan respons error yang konsisten untuk masukan salah |
| 8 | Mendokumentasikan keputusan teknis | Mahasiswa menghubungkan keputusan teknis dengan alasan dan konsekuensinya dalam README |

## 3. Pemantik Kasus: Kesiapan Project pada Hari Pengumpulan

Seorang mahasiswa menyelesaikan final project, tetapi pemeriksaan pada lingkungan bersih menunjukkan bahwa server tidak dapat dinyalakan. Berkas `.env` masih berada pada lingkungan pengembangan lokal, dependency belum tercantum dengan benar, dan data contoh belum tersedia. Waktu yang seharusnya digunakan untuk memeriksa hasil project akhirnya digunakan untuk memperbaiki konfigurasi.

Kasus ini menunjukkan bahwa pengumpulan final project memerlukan kesiapan aplikasi dan dokumentasi. Aplikasi yang telah selesai tetapi tidak dapat dijalankan dari instruksi README tidak menyediakan bukti yang cukup untuk dinilai. Sebaliknya, aplikasi yang lebih sederhana dapat dinilai dengan baik jika berjalan stabil, disertai bukti pengujian, dan memiliki dokumentasi dengan alasan teknis yang jelas.

Diskusikan: bukti apa yang perlu disertakan dalam repository agar project dapat diperiksa? Mengapa data contoh perlu disiapkan sebelum pengumpulan? Bagian mana dari project yang paling berisiko gagal ketika dijalankan pada lingkungan baru?

## 4. Ruang Lingkup UAS

UAS menilai final project backend individual yang dikembangkan secara bertahap. Fondasi project dibangun melalui materi Pertemuan 1 sampai 7, diwujudkan sebagai mini project pada Pertemuan 8, lalu dilengkapi dengan authentication, authorization, keamanan, error handling, logging, testing, dokumentasi API, dan deployment pada Pertemuan 9 sampai 15.

| Komponen | Isi | Ditunjukkan pada |
|:---------|:----|:------------------|
| Aplikasi berjalan | Endpoint utama, alur data, penanganan error | Repository dan hasil pengujian |
| Arsitektur | Struktur folder, pembagian tanggung jawab, alur request | README dan kode |
| API | Kontrak endpoint, status code, bentuk response | Dokumentasi API |
| Pengujian | Test unit dan integrasi, kasus positif dan negatif | Bukti terminal |
| Keamanan | Validasi, autentikasi, otorisasi, rahasia | Penjelasan dan kode |
| Deployment | Build, environment variable, health check, Docker | Penjelasan dan berkas |
| Dokumentasi | README, dokumen OpenAPI, petunjuk menjalankan | Tautan repositori |
| Refleksi | Keputusan teknis, kendala, rencana perbaikan | README atau catatan retrospektif |

Setiap mahasiswa mengerjakan dan mengumpulkan satu final project secara individual. Tidak ada sesi demonstrasi atau presentasi di kelas. Nilai ditetapkan berdasarkan isi repository yang dikumpulkan sesuai jadwal.

## 5. Kriteria Kelayakan Final Project

Kriteria kelayakan disusun agar penilaian didasarkan pada bukti yang dapat diperiksa. Sebuah project dinyatakan memenuhi ketentuan jika seluruh butir wajib terpenuhi.

| No. | Kriteria | Bukti |
| :-: | -------- | ----- |
| 1 | Aplikasi berjalan dari hasil build | `npm run build` dan `npm start` berhasil |
| 2 | Endpoint utama dapat diakses | Minimal tiga endpoint dengan operasi baca dan tulis |
| 3 | Data tersimpan pada database | Operasi tulis bertahan setelah server dinyalakan ulang |
| 4 | Validasi masukan berjalan | Masukan salah menghasilkan `400` dengan penjelasan |
| 5 | Error ditangani terpusat | Bentuk response error konsisten |
| 6 | Test suite lulus | `npm test` selesai tanpa kegagalan |
| 7 | Konfigurasi berasal dari environment | Tidak ada nilai rahasia pada kode |
| 8 | Dokumentasi tersedia | README dan dokumen API dapat dibuka |

Butir 1 dan 7 sering dianggap sederhana, padahal keduanya menentukan apakah project dapat dijalankan pada lingkungan baru. Build yang berhasil menunjukkan bahwa kode tidak bergantung pada alat pengembangan. Konfigurasi environment menunjukkan bahwa project tidak membawa nilai rahasia di dalam repositori.

## 6. Bukti yang Harus Disiapkan

Bukti membantu memusatkan penilaian pada hasil yang dapat diperiksa. Sertakan keluaran pengujian dan instruksi yang relevan di dalam README, bukan hanya klaim bahwa pengujian pernah dijalankan.

1. Keluaran `npm test` dan `npm run typecheck` yang menunjukkan test lulus tanpa error tipe.
2. Keluaran `npm run build`, `npm start`, dan `npm run preflight` pada `NODE_ENV=production`.
3. Contoh request dan response untuk alur utama, misalnya berkas `requests.http` atau koleksi Postman.
4. Tangkapan layar `git log --oneline` yang menunjukkan riwayat pekerjaan beserta tautan dokumen OpenAPI dan halaman dokumentasi.

Bukti disimpan di dalam repository jika berbentuk teks, dan pada README jika berbentuk tautan. Berkas keluaran terminal sebaiknya ditempel pada bagian "Hasil Pengujian" di README agar dapat diperiksa bersama kode. Cara ini membantu Anda memeriksa ulang hasil pengujian sebelum melakukan push final.

## 7. Alur Pemeriksaan Sebelum Pengumpulan

Gunakan urutan pemeriksaan berikut sebelum melakukan push final. Urutan ini membantu memastikan bahwa kode, pengujian, dokumentasi, dan konfigurasi berada dalam keadaan konsisten.

```mermaid
flowchart LR
    A[Periksa README] --> B[Pasang dependency]
    B --> C[Jalankan test dan build]
    C --> D[Periksa kasus negatif]
    D --> E[Periksa konfigurasi]
    E --> F[Push repository]
```

README menjelaskan masalah yang diselesaikan, pengguna yang dilayani, batasan project, dan cara menjalankan aplikasi. Hasil pengujian memperlihatkan alur utama serta penanganan masukan yang salah. Bukti tersebut memperkuat isi repository dengan hasil yang dapat diperiksa.

Pemeriksaan pada salinan repository yang bersih diperlukan agar project tidak bergantung pada konfigurasi lokal. Periksa endpoint utama, kasus negatif, hasil build, dan instruksi pada README sebelum melakukan push.

## 8. Skenario Verifikasi Mandiri

Skenario verifikasi disusun sebagai satu alur yang berkesinambungan, bukan kumpulan request yang tidak berkaitan. Alur tersebut memeriksa perpindahan data dari request ke validasi, service, dan penyimpanan, lalu kembali kepada client sebagai response.

Contoh alur untuk domain perpustakaan:

1. Buka `/health` dan `/ready` untuk menunjukkan aplikasi siap, lalu tampilkan daftar resource awal.
2. Buat satu data baru melalui `POST` dan tunjukkan status `201` beserta `id` yang dihasilkan.
3. Ambil data tersebut melalui `GET` berdasarkan `id`.
4. Perbarui sebagian data melalui `PATCH` atau `PUT`, lalu tampilkan daftar terbaru untuk membuktikan perubahan tersimpan.
5. Hapus data melalui `DELETE` dan tunjukkan status yang sesuai.

Setiap langkah sebaiknya disertai satu kalimat yang menjelaskan alasan penggunaan status tersebut. Status `201` berarti resource baru terbentuk, sedangkan `200` berarti permintaan berhasil tanpa membuat resource. Perbedaan ini mengikuti semantik HTTP yang digunakan client untuk menentukan tindakan berikutnya.

## 9. Menyiapkan Data dan Lingkungan Pengujian

Lingkungan pengujian harus dapat disiapkan ulang dengan perintah yang sama setiap kali, karena penilaian tidak boleh bergantung pada konfigurasi lokal yang terbentuk secara bertahap.

```bash
npm ci
cp .env.example .env
npm run build
npm start
```

Data contoh dimasukkan melalui seed atau request yang tercatat pada berkas. Hindari memasukkan data secara manual saat pemeriksaan karena kesalahan ketik dapat menghasilkan response yang berbeda dari rencana. Jika data awal dibuat dengan skrip, sebutkan perintahnya pada README agar pemeriksa dapat mengulang.

Database pengujian perlu dipisahkan dari database pengembangan. Pemisahan mencegah data uji bercampur dengan data yang sudah disiapkan dan memudahkan pemulihan ketika pemeriksaan perlu diulang, sedangkan untuk project yang memakai Docker volume database dapat dihapus lalu dibuat kembali sebelum pengumpulan.

## 10. Menjelaskan Arsitektur Aplikasi

Arsitektur dijelaskan sebagai alur tanggung jawab, bukan sekadar daftar folder. Dengan cara ini, pemeriksa dapat mengetahui alasan pemisahan kode dan konsekuensi ketika salah satu bagian berubah.

```mermaid
flowchart TD
    A[Request HTTP] --> B[Route]
    B --> C[Middleware]
    C --> D[Controller]
    D --> E[Validation]
    E --> F[Service]
    F --> G[Database]
    G --> F
    F --> D
    D --> H[Response]
    D --> I[Error handler]
```

Route menentukan alamat dan method, middleware menangani hal lintas endpoint seperti autentikasi dan penanda request, controller menerjemahkan request menjadi panggilan service, sedangkan service memuat aturan bisnis, sehingga pemisahan ini memudahkan pengujian karena aturan bisnis dapat diuji tanpa HTTP.

Controller tidak memuat query database, sedangkan service tidak membaca `request` atau menulis `response`. Ketika aturan berubah, misalnya batas stok, perubahan dapat dilakukan pada service dan validation. Jika lapisan bercampur, perubahan kecil dapat menuntut penyuntingan di banyak tempat dan meningkatkan risiko regresi.

## 11. Menjelaskan Kontrak API

Kontrak API menjelaskan layanan yang disediakan server kepada client. Penjelasan dimulai dari sumber data, dilanjutkan dengan aturan masukan, lalu diakhiri dengan bentuk keluaran dan kemungkinan kegagalan.

| Bagian | Pertanyaan yang dijawab | Contoh |
|:-------|:------------------------|:-------|
| Path dan method | Operasi apa yang tersedia? | `POST /api/buku` |
| Request body | Field apa yang wajib? | `judul`, `penulis` |
| Validasi | Batas nilai apa yang berlaku? | `stok` bilangan bulat non-negatif |
| Response sukses | Bentuk data apa yang diterima? | `success`, `data`, `requestId` |
| Response error | Status dan kode apa yang mungkin? | `400 VALIDATION_ERROR` |

Dokumen OpenAPI menjadi rujukan tunggal untuk tabel tersebut. Status yang mungkin muncul harus sesuai dengan dokumen dan kode yang menerapkannya, bukan hanya dengan satu contoh response. Cara ini menunjukkan bahwa kontrak dipelihara dan tidak ditulis sekali lalu ditinggalkan.

## 12. Menjelaskan Keamanan

Keamanan dijelaskan melalui tiga lapisan: masukan, identitas, dan rahasia. Setiap lapisan memiliki alasan teknis serta konsekuensi jika tidak diterapkan.

Validasi masukan mencegah data yang tidak sesuai aturan mencapai service, karena pemeriksaan tipe dilakukan sebelum konversi sehingga nilai seperti `stok: "abc"` ditolak sebagai `400` dan tidak berubah menjadi `NaN`. Akibatnya, pesan error menyebut field yang salah dan client dapat memperbaikinya.

Autentikasi memastikan identitas pemanggil, sedangkan otorisasi memastikan identitas tersebut berhak atas resource. Pemeriksaan dilakukan pada middleware agar tidak bergantung pada kedisiplinan setiap controller, sehingga endpoint baru yang lupa memasang middleware dapat terdeteksi melalui test dan bukan melalui insiden.

Rahasia, seperti kata sandi database dan kunci token, dibaca dari environment dan tidak ditulis pada kode maupun repositori, sedangkan nilai sensitif disamarkan sebelum dicetak pada log agar tidak tersebar melalui berkas keluaran. Dengan begitu, repositori dapat dibagikan tanpa perlu mencabut kredensial dan log tetap aman disimpan untuk penelusuran.

## 13. Menjelaskan Keandalan

Keandalan berarti aplikasi tetap memberi respons yang dapat ditafsirkan ketika terjadi kegagalan, dengan tiga komponen yang biasanya ditunjukkan: error handler terpusat, logging terstruktur, dan endpoint kesehatan.

Error handler terpusat memastikan seluruh kegagalan memakai bentuk response yang sama, karena tanpa pemusatan setiap controller dapat mengirim bentuk berbeda dan client harus menebak cara membaca error. Dengan pemusatan, client cukup memeriksa `success`, `code`, dan `statusCode`.

Logging terstruktur menulis satu baris JSON per kejadian lengkap dengan `requestId`, dan pengenal itu juga dikirim pada header `X-Request-Id` sehingga laporan pengguna dapat dicocokkan dengan baris log yang tepat. Dengan begitu, penelusuran masalah tidak bergantung pada waktu kejadian saja.

Endpoint `/health` menjawab apakah proses hidup, sedangkan `/ready` menjawab apakah instance siap menerima trafik, sehingga pemisahan ini mencegah platform menyalakan ulang proses hanya karena database sedang lambat sekaligus mencegah trafik diarahkan ke instance yang belum siap.

## 14. Menjelaskan Deployment

Deployment menjelaskan bagaimana kode sampai ke lingkungan production dan tetap berperilaku sama, dimulai dari build, dilanjutkan dengan konfigurasi, lalu diakhiri dengan cara proses dihentikan.

Build mengubah TypeScript menjadi JavaScript di `dist/` sehingga proses production tidak bergantung pada alat pengembangan, dan akibatnya perintah `npm start` hanya membutuhkan Node.js beserta dependency produksi.

Environment variable memisahkan konfigurasi dari kode, karena nilai seperti `PORT` dan `DATABASE_URL` diberikan platform lalu diperiksa sebelum server membuka port. Akibatnya, instance dengan konfigurasi tidak lengkap berhenti lebih awal dan tidak menerima trafik.

Docker mengemas aplikasi beserta dependency ke dalam image, dan tahap build serta tahap runtime dipisahkan agar image akhir tidak memuat compiler. Dengan begitu, ukuran image lebih kecil dan proses berjalan sebagai pengguna tanpa hak istimewa.

Saat instance diganti, platform mengirim `SIGTERM`, lalu penanganan sinyal menutup koneksi baru, menyelesaikan request yang sedang berjalan, dan keluar dengan kode yang benar. Dengan begitu, pengguna tidak menerima koneksi terputus pada saat rilis.

## 15. Verifikasi Kasus Negatif

Kasus negatif menunjukkan bahwa aplikasi menangani keadaan yang tidak diharapkan. Sertakan hasil pengujian untuk satu atau dua kasus yang paling menjelaskan aturan bisnis.

| Kasus | Request | Response yang diharapkan |
|:------|:--------|:-------------------------|
| Field wajib kosong | `POST` tanpa `judul` | `400 VALIDATION_ERROR` dengan `details` |
| Id bukan bilangan | `GET /api/buku/abc` | `400 VALIDATION_ERROR` |
| Resource tidak ada | `GET /api/buku/999999` | `404 NOT_FOUND` |
| Data duplikat | `POST` judul dan penulis sama | `409 CONFLICT` |
| Endpoint asing | `GET /tidak-ada` | `404 NOT_FOUND` dan `requestId` |

Jelaskan alasan setiap status, bukan hanya membacakan hasil. Status `409` dipakai karena permintaan valid tetapi bertentangan dengan keadaan data, sedangkan `400` dipakai karena masukan tidak memenuhi aturan. Perbedaan ini memengaruhi tindakan client, karena `400` meminta perbaikan masukan sedangkan `409` meminta pemeriksaan data yang sudah ada.

## 16. Menilai Keputusan Teknis

README perlu menjelaskan hubungan antara keputusan, alasan, dan konsekuensi. Penjelasan singkat yang memuat ketiga unsur tersebut lebih berguna daripada uraian panjang yang tidak berkaitan langsung dengan kode.

| Pertanyaan | Arah jawaban |
|:-----------|:-------------|
| Mengapa memilih struktur berlapis? | Perubahan terisolasi, pengujian lebih mudah, tanggung jawab jelas |
| Mengapa status ini, bukan status lain? | Semantik HTTP dan tindakan yang diharapkan dari client |
| Bagaimana mencegah duplikasi data? | Pemeriksaan service dan constraint database |
| Apa yang terjadi jika database mati? | Readiness gagal, liveness tetap hidup, trafik dihentikan sementara |
| Mengapa rahasia tidak ditulis pada kode? | Repositori dapat dibagikan, kredensial dapat diputar tanpa ubah kode |
| Bagian mana yang paling rapuh? | Sebutkan batas yang diketahui beserta rencana perbaikan |

Catatan tentang kelemahan menunjukkan kejujuran dan kesadaran terhadap batas project. Sebutkan satu batasan beserta rencana perbaikan yang masuk akal daripada menyatakan bahwa project tidak memiliki masalah.

## 17. Evaluasi Hasil Project

Evaluasi dilakukan sebelum push final untuk memastikan seluruh persyaratan telah terpenuhi. Tujuannya adalah mencatat perbaikan yang masih diperlukan sebelum repository dinilai.

1. Bandingkan cakupan project dengan kriteria kelayakan pada bagian 5, lalu catat pertanyaan yang tidak dapat dijawab beserta jawaban yang seharusnya.
2. Tandai bagian kode yang paling sering diubah selama pengembangan.
3. Sebutkan satu keputusan teknis yang akan diambil berbeda jika project diulang, lalu simpan catatan pada repositori misalnya `CATATAN-RETROSPEKTIF.md`.

Retrospektif yang jujur membantu ketika project ini ditunjukkan pada portofolio, karena perekrut sering menanyakan alasan pemilihan teknologi dan cara menangani kendala; catatan tertulis menjaga jawaban tetap konsisten dengan riwayat pekerjaan.

## 18. Aktivitas Persiapan Individual

Lakukan pemeriksaan mandiri menggunakan salinan repository yang bersih. Jalankan project hanya berdasarkan instruksi pada README, lalu catat setiap langkah yang belum jelas atau gagal.

1. Hapus dependency lokal secara terukur atau gunakan lingkungan baru, lalu siapkan project berdasarkan README dan `.env.example`.
2. Catat waktu yang dibutuhkan pada setiap langkah dan himpun masalah yang ditemukan.
3. Perbaiki dokumentasi atau kode sebelum melakukan push final.

Hasil pemeriksaan ditulis sebagai daftar perbaikan dengan target waktu. Daftar ini lebih berguna daripada catatan umum karena setiap butir dapat diperiksa ulang sebelum pengumpulan.

## 19. Latihan Individu

1. Jalankan `npm test`, `npm run build`, dan `npm start` pada salinan repositori yang bersih, lalu jalankan `node --experimental-strip-types code/pertemuan-16/daftar-periksa-demo.ts http://localhost:3015` dan perbaiki butir yang gagal.
2. Catat waktu yang dibutuhkan untuk menyiapkan lingkungan dari nol, lalu latih penjelasan arsitektur selama tiga menit tanpa membaca catatan.
3. Siapkan dua kasus negatif dan jelaskan alasan status yang dipakai, lalu tuliskan tiga pertanyaan tersulit yang mungkin diajukan beserta jawabannya.
4. Periksa riwayat commit dan pastikan tidak ada berkas rahasia yang pernah masuk.

## 20. Pemanfaatan AI sebagai Coding Assistant

**Gunakan AI untuk:**

- Menyusun daftar pertanyaan teknis berdasarkan struktur project, lalu memeriksa apakah README memuat seluruh langkah menjalankan yang dibutuhkan.
- Membantu merumuskan penjelasan arsitektur yang lebih ringkas tanpa mengubah makna.

**Jangan gunakan AI untuk:**

- Membuat penjelasan pada README yang tidak sesuai dengan kode yang benar-benar dijalankan, termasuk menyembunyikan batasan project dengan klaim yang tidak dapat dibuktikan.
- Meminta model menuliskan hasil pengujian yang tidak pernah dijalankan.

**Etika di kelas:**

1. Cantumkan penggunaan AI pada refleksi, jelaskan bagian yang diubah, dan uji setiap saran sebelum dimasukkan ke dalam project.
2. Anda bertanggung jawab atas keakuratan seluruh pernyataan pada README dan repository.

## 21. Kuis Formatif

1. Mengapa pemeriksaan perlu memakai hasil build, bukan hanya berkas sumber?
2. Apa perbedaan bukti pengujian dan klaim pengujian?
3. Mengapa skenario verifikasi sebaiknya berkesinambungan, bukan kumpulan request terpisah?
4. Apa yang dijelaskan route, controller, dan service pada arsitektur berlapis?
5. Mengapa status `409` berbeda dari `400` bagi client?
6. Mengapa liveness tidak boleh bergantung pada database?
7. Bagaimana `SIGTERM` memengaruhi request yang sedang berjalan?
8. Mengapa rahasia harus dipisahkan dari repositori?
9. Mengapa dokumentasi perlu mencantumkan kelemahan project?
10. Apa manfaat retrospektif sebelum repository dikumpulkan?

## 22. Output Pembelajaran — Final Project Individual

Push final project individual ke repository GitHub kelas sesuai jadwal pengumpulan. Source code menggunakan mini project yang dibangun pada Pertemuan 8 sebagai basis, kemudian dikembangkan sesuai materi Pertemuan 9 sampai 15. Project harus menyertakan bukti pengujian serta dokumentasi. Cakupan minimum:

1. Source code aplikasi backend final project yang dikembangkan mahasiswa secara individual, termasuk route, controller, service, validation, konfigurasi, dan lapisan data yang digunakan.
2. Aplikasi berjalan dari `dist/` dengan `npm start` dan menyediakan minimal tiga endpoint utama dengan operasi baca serta tulis.
3. Database menyimpan data secara permanen, dengan validasi, autentikasi, dan otorisasi sesuai kebutuhan project.
4. Error handler terpusat dan log dengan `requestId` tersedia, disertai test unit serta integrasi yang lulus.
5. Dokumen OpenAPI dan README lengkap, termasuk Dockerfile serta `compose.yaml` jika project memakai container.
6. Catatan retrospektif berisi keputusan teknis dan rencana perbaikan.

Tidak ada demonstrasi atau presentasi di kelas. Penilaian dilakukan berdasarkan repository yang berhasil di-push sebelum batas waktu pengumpulan.

### Cara Pengumpulan — Push ke Repository GitHub Kelas

| Kelas | Repository | Folder |
|:------|:-----------|:-------|
| SI-VA | `SI-VA-Backend` | `uas/<nim>-<nama>/` |
| SI-VB | `SI-VB-Backend` | `uas/<nim>-<nama>/` |

Langkah pengumpulan:

1. Buat branch menggunakan NIM Anda, salin final project ke folder `uas/<nim>-<nama>/`, lalu jalankan `npm ci`, `npm test`, `npm run typecheck`, dan `npm run build`.
2. Jalankan aplikasi dari `dist/`, jalankan daftar periksa verifikasi, lalu tempel keluaran pengujian dan tautan dokumen API pada README.
3. Commit dan push branch sebelum batas waktu pengumpulan.

Pastikan `node_modules/`, `dist/`, `.env`, dan berkas database tidak ikut di-*commit*.

## 23. Rubrik UAS

| Kriteria | Bobot | 4 (Sangat Baik) | 3 (Baik) | 2 (Cukup) | 1 (Perlu Bimbingan) |
|:---------|:-----:|:----------------|:---------|:----------|:--------------------|
| Aplikasi berjalan | 20% | Seluruh alur utama berjalan dari hasil build tanpa perbaikan | Berjalan dengan satu penyesuaian kecil | Sebagian alur berjalan | Aplikasi tidak dapat dijalankan |
| Arsitektur dan kode | 20% | Tanggung jawab lapisan jelas; alasan keputusan dijelaskan | Struktur rapi dengan satu bagian belum jelas | Lapisan bercampur | Tidak ada struktur yang dapat dijelaskan |
| Kontrak API dan dokumentasi | 15% | Kontrak lengkap dan sesuai implementasi | Satu bagian kontrak belum lengkap | Dokumentasi singkat | Tidak ada dokumentasi |
| Pengujian | 15% | Test lulus; kasus positif dan negatif tercakup | Test lulus dengan cakupan terbatas | Test ada tetapi belum stabil | Tidak ada test |
| Keamanan | 15% | Validasi, autentikasi, otorisasi, dan rahasia ditangani | Satu lapisan belum lengkap | Keamanan terbatas pada validasi | Tidak ada penerapan keamanan |
| Dokumentasi dan keputusan teknis | 15% | Penjelasan runtut; keputusan disertai alasan dan konsekuensi | Penjelasan jelas dengan satu bagian lemah | Dokumentasi terbatas | Tidak dapat menjelaskan keputusan project |

**Nilai akhir = Σ(bobot × skor) / 4 × 100**, dengan bobot berupa proporsi, misalnya 20% ditulis sebagai 0,20.

## 24. Refleksi Akhir dan Arah Lanjutan

Enam belas minggu membentuk tahapan pembelajaran yang saling berkaitan. Minggu 1 sampai 3 membangun pemahaman tentang HTTP dan runtime, minggu 4 sampai 8 menyusun API dan database, minggu 9 sampai 12 menambahkan keamanan serta keandalan, dan minggu 13 sampai 16 membuktikan bahwa hasilnya dapat diuji, didokumentasikan, serta dijalankan di lingkungan production.

Kemampuan yang perlu dipertahankan adalah kebiasaan memeriksa alasan di balik setiap keputusan. Penguasaan sintaks perlu terus diperbarui ketika alat dan pustaka berubah. Ketika memilih status code, menyusun lapisan kode, atau menulis konfigurasi, ajukan tiga pertanyaan: masalah apa yang diselesaikan, mengapa cara tersebut dipilih, dan apa konsekuensinya jika terjadi perubahan.

Arah lanjutan yang dapat diambil setelah mata kuliah ini:

1. Mendalami pengujian kontrak dan pengujian beban.
2. Mempelajari observability: metrik, tracing, dan kumpulan log terpusat.
3. Menyusun pipeline CI/CD dengan pemeriksaan otomatis.
4. Menerapkan pola arsitektur untuk layanan yang lebih besar.
5. Meninjau keamanan aplikasi secara berkala dengan daftar periksa.

## Lampiran: Berkas Pendukung

| Berkas | Tujuan |
|:-------|:-------|
| [`code/pertemuan-16/daftar-periksa-demo.ts`](../code/pertemuan-16/daftar-periksa-demo.ts) | Memeriksa liveness, readiness, daftar resource, error 404, dan `requestId` sebelum pengumpulan |
| [`code/pertemuan-15/`](../code/pertemuan-15/) | Contoh project siap deploy yang dapat dipakai sebagai pembanding |
| [`pertemuan-14/14-Pertemuan-14.md`](../pertemuan-14/14-Pertemuan-14.md) | Acuan dokumentasi OpenAPI dan integrasi client |
| [`pertemuan-13/13-Pertemuan-13.md`](../pertemuan-13/13-Pertemuan-13.md) | Acuan test suite dan kasus negatif |
