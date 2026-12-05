# Pertemuan 16 — UAS: Final Project Individual

| | |
|:--|:--|
| **Minggu** | 16 |
| **Tanggal** | Senin, 28 Desember 2026 (SI-VA) / Selasa, 29 Desember 2026 (SI-VB) |
| **CPMK** | CPMK118 |
| **Model Pembelajaran** | Project Based Learning |
| **Stack** | Node.js 22.12+, Express.js 5, TypeScript, database; Docker jika digunakan |

> **Catatan penting:** Pertemuan 16 adalah **Ujian Akhir Semester (UAS)** dalam bentuk final project individual. Tidak ada demonstrasi atau presentasi di kelas. Penilaian dilakukan berdasarkan isi repository GitHub yang diserahkan: source code, dokumentasi, konfigurasi, dan bukti pengujian. Gunakan materi ini untuk memeriksa bahwa seluruh bagian tersebut sesuai dengan kriteria UAS sebelum batas pengumpulan.

---

## Daftar Isi

- [Pertemuan 16 — UAS: Final Project Individual](#pertemuan-16--uas-final-project-individual)
  - [Daftar Isi](#daftar-isi)
  - [1. Keterkaitan Pertemuan dengan RPS OBE](#1-keterkaitan-pertemuan-dengan-rps-obe)
  - [2. Capaian Pembelajaran Pertemuan](#2-capaian-pembelajaran-pertemuan)
  - [3. Pemantik Kasus: Pemeriksaan Final Project UAS](#3-pemantik-kasus-pemeriksaan-final-project-uas)
  - [4. Ruang Lingkup UAS](#4-ruang-lingkup-uas)
  - [5. Kriteria Kelayakan Final Project](#5-kriteria-kelayakan-final-project)
  - [6. Bukti yang Harus Disiapkan](#6-bukti-yang-harus-disiapkan)
  - [7. Alur Pemeriksaan Sebelum Pengumpulan](#7-alur-pemeriksaan-sebelum-pengumpulan)
  - [8. Skenario Verifikasi Mandiri](#8-skenario-verifikasi-mandiri)
  - [9. Menyiapkan Data dan Lingkungan Pengujian](#9-menyiapkan-data-dan-lingkungan-pengujian)
  - [10. Mendokumentasikan Arsitektur Aplikasi](#10-mendokumentasikan-arsitektur-aplikasi)
  - [11. Memeriksa Kontrak API](#11-memeriksa-kontrak-api)
  - [12. Memeriksa Penerapan Keamanan](#12-memeriksa-penerapan-keamanan)
  - [13. Meninjau Keandalan](#13-meninjau-keandalan)
  - [14. Eksperimen Deployment (Opsional)](#14-eksperimen-deployment-opsional)
  - [15. Verifikasi Kasus Negatif](#15-verifikasi-kasus-negatif)
  - [16. Menilai Keputusan Teknis](#16-menilai-keputusan-teknis)
  - [17. Evaluasi Hasil Project](#17-evaluasi-hasil-project)
  - [18. Pemeriksaan Mandiri Final Project](#18-pemeriksaan-mandiri-final-project)
  - [19. Pemanfaatan AI dalam Final Project](#19-pemanfaatan-ai-dalam-final-project)
  - [20. Final Project UAS Individual](#20-final-project-uas-individual)
    - [Cara Pengumpulan — Push ke Repository GitHub Kelas](#cara-pengumpulan--push-ke-repository-github-kelas)
  - [21. Rubrik UAS](#21-rubrik-uas)
  - [22. Refleksi Akhir dan Arah Lanjutan](#22-refleksi-akhir-dan-arah-lanjutan)
  - [Lampiran: Berkas Pendukung](#lampiran-berkas-pendukung)

---

## 1. Keterkaitan Pertemuan dengan RPS OBE

Pertemuan 16 menutup **CPMK118**, yaitu fase **Quality dan Delivery** pada minggu 13 sampai 16. Fase ini mencakup test suite, dokumentasi API, persiapan deployment, dan pengumpulan final project. Pada UAS, seluruh aspek tersebut dinilai melalui bukti yang tersedia di repository: kode dan konfigurasi, hasil pengujian, dokumentasi API, serta petunjuk menjalankan aplikasi.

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

Nilai UAS tidak hanya ditentukan oleh jumlah fitur. Penilaian mengikuti kriteria dan bobot pada rubrik, termasuk fungsi aplikasi, kualitas kode, pengujian, keamanan, konfigurasi, dan dokumentasi. Deployment online dan Docker bersifat opsional. Fitur yang diserahkan perlu dapat dijalankan serta didukung bukti yang sesuai dengan implementasinya.

## 2. Capaian Pembelajaran Pertemuan

| No. | Kemampuan | Indikator |
| :-: | --------- | --------- |
| 1 | Menjalankan final project secara mandiri | Aplikasi berjalan dari hasil build pada lingkungan pengujian |
| 2 | Mendokumentasikan arsitektur aplikasi | README dan kode menjelaskan pembagian route, controller, service, dan lapisan data |
| 3 | Mendokumentasikan kontrak API | Dokumen API mencantumkan method, path, status, dan bentuk response utama |
| 4 | Menyediakan bukti pengujian | Test suite dapat dijalankan dan hasilnya dicatat pada repository |
| 5 | Menerapkan keamanan | Kode dan dokumentasi menjelaskan validasi, autentikasi, otorisasi, dan pengelolaan rahasia |
| 6 | Menjelaskan konfigurasi dan cara menjalankan aplikasi | README menjelaskan environment variable, perintah build, dan perintah start; deployment online dan Docker opsional |
| 7 | Menangani kasus negatif | Test mencakup respons error untuk masukan salah atau keadaan yang tidak tersedia |
| 8 | Mendokumentasikan keputusan teknis | README menghubungkan keputusan teknis dengan alasan dan konsekuensinya |

## 3. Pemantik Kasus: Pemeriksaan Final Project UAS

Sebuah final project telah diserahkan, tetapi instruksi README tidak cukup untuk menjalankan aplikasi pada lingkungan baru. Berkas `.env` hanya tersedia di komputer pengembang, dependency belum tercatat dengan benar, dan data uji tidak dapat disiapkan ulang. Akibatnya, pemeriksa tidak dapat menjalankan aplikasi atau memastikan hasil pengujiannya.

Kasus ini menggambarkan aspek yang dinilai pada UAS: project harus dapat diperiksa berdasarkan isi repository, bukan berdasarkan konfigurasi yang hanya ada di komputer pengembang. README perlu menjelaskan prasyarat, konfigurasi, perintah menjalankan, dan pengujian. Data uji perlu dapat dibuat ulang tanpa bergantung pada data lokal.

Pertanyaan pemantik: bukti apa di repository yang diperlukan untuk menjalankan dan menilai project? Bagaimana data uji disiapkan ulang? Bagian mana yang berisiko tidak berjalan pada lingkungan baru, dan informasi apa yang perlu ditulis pada README untuk mengatasi risiko tersebut?

## 4. Ruang Lingkup UAS

UAS menilai final project backend yang dikerjakan setiap mahasiswa secara individual. Mahasiswa bebas menentukan nama dan domain project, misalnya sistem inventaris, perpustakaan, atau reservasi. Mini project Pertemuan 8 merupakan latihan penerapan fondasi Pertemuan 1 sampai 7; mahasiswa boleh melanjutkannya atau memilih use case lain. Materi Pertemuan 9 sampai 15—authentication, authorization, keamanan, error handling, logging, testing, dan dokumentasi API—diterapkan pada project yang dipilih. Deployment online dan Docker menjadi eksperimen opsional. Topik yang sama boleh digunakan oleh beberapa mahasiswa, tetapi implementasi, dokumentasi, dan bukti pengujian harus dikerjakan masing-masing.

| Komponen | Isi | Bukti pada repository |
|:---------|:----|:------------------|
| Aplikasi berjalan | Endpoint utama, alur data, penanganan error | Repository dan hasil pengujian |
| Arsitektur | Struktur folder, pembagian tanggung jawab, alur request | README dan kode |
| API | Kontrak endpoint, status code, bentuk response | Dokumentasi API |
| Pengujian | Test unit dan integrasi, kasus positif dan negatif | Test dan ringkasan hasil |
| Keamanan | Validasi, autentikasi, otorisasi, rahasia | Kode, konfigurasi, dan README |
| Eksperimen deployment (opsional) | Deployment online atau Docker jika dipilih | Petunjuk dan batasan platform pada README jika dilakukan |
| Dokumentasi | README, dokumen OpenAPI, petunjuk menjalankan | Berkas pada repository |
| Refleksi | Keputusan teknis, kendala, rencana perbaikan | README atau catatan retrospektif yang ditautkan |

Setiap mahasiswa mengerjakan dan menyerahkan satu final project secara individual. Nilai ditetapkan berdasarkan kriteria pada bagian 5 dan rubrik pada bagian 21, dengan bukti yang tersedia pada repository yang diserahkan sesuai jadwal.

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
| 7 | Pemeriksaan tipe lulus | `npm run typecheck` selesai tanpa error |
| 8 | Konfigurasi berasal dari environment | Tidak ada nilai rahasia pada kode |
| 9 | Dokumentasi tersedia | README memuat petunjuk menjalankan; dokumen API sesuai dengan implementasi |
| 10 | Eksperimen deployment (opsional) | Jika dilakukan, README menjelaskan platform dan batasan layanan yang digunakan |

Kriteria 1 sampai 9 merupakan persyaratan kelayakan UAS. Kriteria 10 bersifat opsional: deployment online, Dockerfile, dan `compose.yaml` bukan syarat kelulusan maupun penilaian wajib. Aplikasi tetap harus dapat dipasang, dibangun, dan dijalankan dari hasil build pada lingkungan lokal sesuai README. Contoh konfigurasi boleh disimpan pada `.env.example`, tetapi nilai rahasia yang sebenarnya tidak boleh dimasukkan ke repository.

## 6. Bukti yang Harus Disiapkan

Bukti pada repository harus berasal dari project yang dinilai dan dapat diperiksa ulang. Sertakan instruksi dan ringkasan hasil di README; jangan mengganti test atau konfigurasi yang dapat dijalankan dengan tangkapan layar atau klaim tanpa sumber.

1. Perintah yang digunakan dan ringkasan keluaran `npm test`, `npm run typecheck`, serta `npm run build`.
2. Petunjuk menjalankan hasil build, konfigurasi environment yang diperlukan, dan hasil pemeriksaan endpoint utama.
3. Contoh request dan response untuk alur utama serta kasus negatif, misalnya melalui test integrasi, `requests.http`, atau koleksi Postman.
4. README dan dokumen API yang sesuai dengan source code. Riwayat commit dapat diperiksa langsung dari repository dan tidak perlu dilampirkan sebagai tangkapan layar.

Simpan bukti berbentuk teks di repository, atau tuliskan ringkasan dan tautannya pada bagian "Hasil Pengujian" di README. Jangan memasukkan `.env`, kredensial, data pengguna, atau keluaran yang memuat nilai rahasia.

## 7. Alur Pemeriksaan Sebelum Pengumpulan

Gunakan urutan pemeriksaan berikut sebelum melakukan push final. Urutan ini membantu memastikan bahwa kode, pengujian, dokumentasi, dan konfigurasi berada dalam keadaan konsisten.

```mermaid
flowchart LR
    A[Clone ke direktori bersih] --> B[Ikuti README dan siapkan environment]
    B --> C[Pasang dependency]
    C --> D[Jalankan typecheck, test, dan build]
    D --> E[Jalankan hasil build dan verifikasi endpoint]
    E --> F[Periksa dokumentasi dan berkas yang dilacak Git]
    F --> G[Push ke repository kelas]
```

README menjelaskan masalah yang diselesaikan, pengguna yang dilayani, batasan project, konfigurasi, dan cara menjalankan aplikasi. Test mencakup alur utama serta penanganan masukan yang salah. Ringkasan hasil tersebut membantu pemeriksa menghubungkan kriteria UAS dengan kode yang diserahkan.

Clone repository ke direktori sementara atau gunakan lingkungan baru agar pemeriksaan tidak bergantung pada konfigurasi lokal. Ikuti instruksi README, periksa endpoint utama dan kasus negatif, lalu pastikan hasil build dapat dijalankan sebelum melakukan push. Pemeriksaan ini merupakan persiapan mandiri, bukan sesi demonstrasi.

## 8. Skenario Verifikasi Mandiri

Skenario verifikasi disusun sebagai satu alur yang berkesinambungan, bukan request yang tidak saling berkaitan. Test perlu memeriksa data dari request, validasi, service, dan penyimpanan hingga kembali sebagai response. Contoh berikut menggunakan resource perpustakaan; sesuaikan nama endpoint dan aturan dengan domain project Anda.

Contoh alur untuk resource `buku`:

1. Jalankan pemeriksaan kesehatan yang ditentukan untuk platform target. Jika project menyediakan `GET /health` dan `GET /ready`, catat status kedua endpoint.
2. Kirim `POST` untuk membuat satu data dan periksa status `201` serta `id` yang dihasilkan.
3. Ambil data melalui `GET` berdasarkan `id` dan pastikan nilainya sesuai dengan request.
4. Restart aplikasi, lalu ambil data yang dibuat untuk memeriksa bahwa data tetap tersimpan.
5. Perbarui sebagian data melalui `PATCH` atau `PUT`, lalu ambil kembali data untuk memeriksa perubahan.
6. Hapus data melalui `DELETE` dan periksa status serta bentuk response yang ditetapkan kontrak API.

Simpan request dan hasil pemeriksaannya pada test atau dokumentasi repository. Status `201` menyatakan resource baru dibuat, sedangkan `200` menyatakan request berhasil dan memiliki response. Gunakan status sesuai semantik HTTP dan kontrak API project.

## 9. Menyiapkan Data dan Lingkungan Pengujian

Lingkungan pengujian perlu dapat disiapkan ulang berdasarkan instruksi repository. Periksa dengan clone baru atau direktori sementara—jangan menghapus dependency atau database dari project kerja tanpa memastikan data tersebut dapat dibuat kembali.

```bash
npm ci
npm run typecheck
npm test
npm run build
npm start
```

Sebelum menjalankan aplikasi, salin `.env.example` menjadi `.env` menggunakan perintah yang sesuai dengan shell, lalu isi nilai lokal yang diperlukan. Pada PowerShell, gunakan `Copy-Item .env.example .env`; pada shell Bash, gunakan `cp .env.example .env`. Jangan memakai nilai rahasia production pada lingkungan pengujian. Pastikan project menyediakan script `typecheck`, `test`, `build`, dan `start` pada `package.json`.

Siapkan data uji melalui seed atau request yang didokumentasikan agar pemeriksaan dapat diulang. Gunakan database terpisah untuk pengujian. Jika database menggunakan Docker volume, ikuti instruksi reset yang disediakan project dan pastikan volume tersebut hanya berisi data uji yang dapat dibuat ulang.

## 10. Mendokumentasikan Arsitektur Aplikasi

Dokumentasikan arsitektur sebagai alur tanggung jawab, bukan sekadar daftar folder. Dengan cara ini, pemeriksa dapat mengetahui alasan pemisahan kode dan konsekuensi ketika salah satu bagian berubah.

```mermaid
flowchart TD
    A[Request HTTP] --> B[Route]
    B --> C[Middleware dan validasi]
    C --> D[Controller]
    D --> E[Service]
    E --> F[Database]
    F --> E
    E --> D
    D --> G[Response]
    C -. error .-> H[Error handler]
    D -. error .-> H
    E -. error .-> H
    H --> G
```

Route menentukan alamat dan method. Middleware menangani kebutuhan lintas endpoint seperti autentikasi, validasi, dan penanda request. Controller menerjemahkan request menjadi panggilan service, sedangkan service memuat aturan bisnis dan akses data. Detail penempatan validasi dapat berbeda antarproject; dokumentasikan dan uji alur yang benar-benar digunakan.

Controller tidak memuat query database, sedangkan service tidak membaca `request` atau menulis `response`. Ketika aturan berubah, misalnya batas stok, perubahan dapat dilakukan pada service dan validation. Jika lapisan bercampur, perubahan kecil dapat menuntut penyuntingan di banyak tempat dan meningkatkan risiko regresi.

## 11. Memeriksa Kontrak API

Kontrak API menjelaskan layanan yang disediakan server kepada client. Penjelasan dimulai dari sumber data, dilanjutkan dengan aturan masukan, lalu diakhiri dengan bentuk keluaran dan kemungkinan kegagalan.

| Bagian | Pertanyaan yang dijawab | Contoh |
|:-------|:------------------------|:-------|
| Path dan method | Operasi apa yang tersedia? | `POST /api/buku` |
| Request body | Field apa yang wajib? | `judul`, `penulis` |
| Validasi | Batas nilai apa yang berlaku? | `stok` bilangan bulat non-negatif |
| Response sukses | Bentuk data apa yang diterima? | `success`, `data`, `requestId` |
| Response error | Status dan kode apa yang mungkin? | `400 VALIDATION_ERROR` |

Dokumen OpenAPI menjadi rujukan kontrak API jika digunakan oleh project. Pastikan status dan bentuk response pada dokumen selaras dengan kode dan test; dokumentasi yang tidak sesuai implementasi tidak dapat dipakai untuk memeriksa project.

## 12. Memeriksa Penerapan Keamanan

Keamanan dijelaskan melalui tiga lapisan: masukan, identitas, dan rahasia. Setiap lapisan memiliki alasan teknis serta konsekuensi jika tidak diterapkan.

Validasi masukan mencegah data yang tidak sesuai aturan mencapai service, karena pemeriksaan tipe dilakukan sebelum konversi sehingga nilai seperti `stok: "abc"` ditolak sebagai `400` dan tidak berubah menjadi `NaN`. Akibatnya, pesan error menyebut field yang salah dan client dapat memperbaikinya.

Autentikasi memastikan identitas pemanggil, sedangkan otorisasi memastikan identitas tersebut berhak melakukan operasi pada resource. Jika pemeriksaan ditempatkan pada middleware, pastikan setiap route yang memerlukan perlindungan memasang middleware tersebut. Test untuk akses tanpa token dan role yang tidak sesuai membantu mendeteksi route yang belum terlindungi.

Rahasia, seperti kata sandi database dan kunci token, dibaca dari environment dan tidak ditulis pada kode maupun repositori. Samarkan nilai sensitif sebelum mencetak log agar tidak tersebar melalui berkas keluaran. Praktik ini mengurangi risiko kredensial masuk ke repository; jika rahasia pernah ter-commit, hapus dari penggunaan dan rotasi nilainya.

## 13. Meninjau Keandalan

Keandalan berarti aplikasi tetap memberi respons yang dapat ditafsirkan ketika terjadi kegagalan. Tinjau error handler terpusat, logging terstruktur, dan endpoint kesehatan yang diterapkan project.

Error handler terpusat membantu menjaga bentuk response error tetap konsisten. Dokumentasikan field yang benar-benar digunakan project—misalnya `success`, `code`, dan `statusCode`—agar client dapat memproses kegagalan tanpa menebak formatnya.

Logging terstruktur menulis satu baris JSON per kejadian lengkap dengan `requestId`, dan pengenal itu juga dikirim pada header `X-Request-Id` sehingga laporan pengguna dapat dicocokkan dengan baris log yang tepat. Dengan begitu, penelusuran masalah tidak bergantung pada waktu kejadian saja.

Endpoint `/health` umumnya memeriksa apakah proses aplikasi masih berjalan, sedangkan `/ready` memeriksa apakah instance siap menerima request, termasuk ketersediaan dependency yang diperlukan. Pemisahan pemeriksaan ini membantu platform membedakan proses yang perlu dimulai ulang dari instance yang sementara tidak siap menerima trafik. Jelaskan kebijakan health check yang diterapkan project pada README.

## 14. Eksperimen Deployment (Opsional)

Praktik deployment dengan Docker belum menjadi materi wajib perkuliahan. Karena itu, deployment online dan penggunaan Docker bersifat opsional: Anda tidak wajib memiliki URL publik, membuat `Dockerfile`, atau menulis `compose.yaml`. Pastikan aplikasi dapat dipasang, dibangun, dan dijalankan secara lokal dari hasil build; petunjuk tersebut tetap wajib dicantumkan pada README.

Jika ingin bereksperimen, berikut beberapa referensi layanan dengan free tier. Free tier cocok untuk pembelajaran dan pengujian, bukan untuk aplikasi production:

- [Render — panduan deployment pertama](https://render.com/docs/your-first-deploy) untuk mencoba menjalankan API Node.js/Express sebagai Web Service. Baca juga [batasan Free instance](https://render.com/docs/free): layanan dapat berhenti sementara setelah tidak menerima trafik selama 15 menit, waktu mulai kembali dapat sekitar satu menit, dan filesystem bersifat sementara.
- [Supabase — halaman harga](https://supabase.com/pricing) untuk mencoba PostgreSQL terkelola sebagai database bagi API. Periksa juga [kebijakan jeda project Free](https://supabase.com/docs/guides/platform/free-project-pausing); project dengan aktivitas rendah dapat dijeda setelah periode tidak aktif.

Batas, kuota, dan ketentuan free tier dapat berubah. Periksa ketentuan terbaru sebelum mendaftar, jangan menyimpan data penting atau rahasia pada layanan eksperimen, dan jangan memasukkan kredensial deployment ke repository. Eksperimen ini tidak memengaruhi penilaian UAS.

## 15. Verifikasi Kasus Negatif

Kasus negatif menguji respons aplikasi terhadap masukan tidak valid atau keadaan yang tidak tersedia. Tabel berikut merupakan contoh untuk API perpustakaan; pilih dan sesuaikan test dengan aturan bisnis serta kontrak API project.

| Kasus | Request | Response yang diharapkan |
|:------|:--------|:-------------------------|
| Field wajib kosong | `POST` tanpa `judul` | `400 VALIDATION_ERROR` dengan `details` |
| Id bukan bilangan | `GET /api/buku/abc` | `400 VALIDATION_ERROR` |
| Resource tidak ada | `GET /api/buku/999999` | `404 NOT_FOUND` |
| Data duplikat | `POST` judul dan penulis sama | `409 CONFLICT` |
| Endpoint asing | `GET /tidak-ada` | `404 NOT_FOUND` dan `requestId` |

Dokumentasikan alasan pemilihan status pada kontrak API atau keterangan test. Status `409` dapat digunakan ketika request valid tetapi bertentangan dengan keadaan data, sedangkan `400` digunakan ketika masukan tidak memenuhi aturan. Ikuti kontrak API yang diterapkan project secara konsisten.

## 16. Menilai Keputusan Teknis

README perlu menjelaskan hubungan antara keputusan, alasan, dan konsekuensi. Penjelasan singkat yang memuat ketiga unsur tersebut lebih berguna daripada uraian panjang yang tidak berkaitan langsung dengan kode.

| Pertanyaan | Arah jawaban |
|:-----------|:-------------|
| Mengapa memilih struktur berlapis? | Perubahan terisolasi, pengujian lebih mudah, tanggung jawab jelas |
| Mengapa status ini, bukan status lain? | Semantik HTTP dan tindakan yang diharapkan dari client |
| Bagaimana mencegah duplikasi data? | Pemeriksaan service dan constraint database |
| Apa yang terjadi jika database tidak tersedia? | Jelaskan pengaruhnya terhadap readiness, response API, dan log sesuai implementasi |
| Mengapa rahasia tidak ditulis pada kode? | Repositori dapat dibagikan, kredensial dapat diputar tanpa ubah kode |
| Bagian mana yang paling rapuh? | Sebutkan batas yang diketahui beserta rencana perbaikan |

Catat satu batasan project beserta rencana perbaikan yang masuk akal. Pastikan catatan tersebut sesuai dengan keadaan kode dan tidak menyatakan bahwa project bebas dari masalah tanpa bukti.

## 17. Evaluasi Hasil Project

Evaluasi dilakukan sebelum push final untuk memastikan seluruh persyaratan telah terpenuhi. Tujuannya adalah mencatat perbaikan yang masih diperlukan sebelum repository dinilai.

1. Bandingkan project dengan kriteria kelayakan pada bagian 5, lalu catat kriteria yang belum terpenuhi beserta tindakan perbaikannya.
2. Tandai bagian kode yang paling sering diubah selama pengembangan.
3. Sebutkan satu keputusan teknis yang akan diambil berbeda jika project diulang, lalu catat refleksinya di README atau dokumen yang ditautkan.

Letakkan retrospektif pada bagian README atau dokumen singkat yang ditautkan dari README. Catatan ini merupakan bagian dari penjelasan project, bukan berkas tambahan yang harus dibuat dengan nama tertentu.

## 18. Pemeriksaan Mandiri Final Project

Lakukan pemeriksaan final project pada clone baru atau direktori sementara. Ikuti instruksi README tanpa mengandalkan konfigurasi dari direktori kerja lama, lalu catat langkah yang belum jelas atau gagal.

1. Siapkan project berdasarkan README dan `.env.example` tanpa mengandalkan konfigurasi dari direktori kerja lama.
2. Catat perintah yang dijalankan dan masalah yang ditemukan.
3. Perbaiki dokumentasi atau kode, lalu ulangi pemeriksaan sebelum push final.

Catat temuan dan perbaikannya pada README jika relevan. Penilaian tetap mengacu pada kriteria UAS dan rubrik.

## 19. Pemanfaatan AI dalam Final Project

**Gunakan AI untuk:**

- Memeriksa apakah README final project menjelaskan seluruh langkah menjalankan dan menguji aplikasi.
- Membantu merumuskan penjelasan arsitektur project dengan tetap memastikan isinya sesuai kode.

**Jangan gunakan AI untuk:**

- Membuat klaim pada README final project yang tidak sesuai dengan implementasi atau menyembunyikan batasan aplikasi.
- Meminta model menuliskan hasil pengujian yang tidak pernah dijalankan.

**Etika di kelas:**

1. Cantumkan penggunaan AI pada dokumentasi final project, jelaskan bagian yang dibantu, dan uji setiap saran sebelum digunakan.
2. Anda bertanggung jawab atas keakuratan seluruh pernyataan pada README dan repository.

## 20. Final Project UAS Individual

Tentukan nama project dan domain/use case yang ingin Anda tangani. Anda boleh melanjutkan mini project Pertemuan 8 atau memilih use case baru; mini project tersebut bukan topik wajib. Gunakan fondasi Pertemuan 1 sampai 7 untuk membangun aplikasi backend, lalu terapkan materi Pertemuan 9 sampai 15 sesuai kebutuhan project. Jika melanjutkan mini project yang Anda kerjakan sendiri, kembangkan implementasinya; jangan menyalin laporan atau source code mahasiswa lain. Topik serupa boleh dipilih mahasiswa lain, tetapi implementasi, dokumentasi, dan pengujian harus dikerjakan secara individual. Serahkan aplikasi backend yang berfungsi, source code, dan bukti yang dapat diperiksa—README atau template saja tidak memenuhi cakupan tugas.

Pastikan project memenuhi kriteria kelayakan pada bagian 5. Cakupan minimum yang diserahkan:

1. Source code aplikasi backend final project yang dikembangkan mahasiswa secara individual, termasuk route, controller, service, validation, konfigurasi, dan lapisan data yang digunakan.
2. Aplikasi dapat dijalankan dari hasil build dengan `npm start` dan menyediakan sedikitnya tiga endpoint utama yang mencakup operasi baca serta tulis.
3. Database menyimpan data secara permanen, dengan validasi, autentikasi, dan otorisasi sesuai kebutuhan project.
4. Error handler terpusat dan log dengan `requestId` tersedia, disertai test unit serta integrasi yang lulus.
5. Dokumen OpenAPI dan README lengkap, termasuk petunjuk konfigurasi, menjalankan, dan menguji aplikasi.
6. Konfigurasi Docker (`Dockerfile` dan `compose.yaml`) bersifat opsional dan hanya disertakan jika Anda memilih menggunakannya.
7. README memuat retrospektif singkat berisi keputusan teknis, batasan, dan rencana perbaikan.

Pastikan seluruh bukti yang disebutkan dapat ditelusuri ke file, test, atau commit pada repository yang diserahkan.

### Cara Pengumpulan — Push ke Repository GitHub Kelas

| Kelas | Repository | Folder |
|:------|:-----------|:-------|
| SI-VA | [PBWFEND/SI-VA-Backend](https://github.com/PBWFEND/SI-VA-Backend) | `UAS/` |
| SI-VB | [PBWFEND/SI-VB-Backend](https://github.com/PBWFEND/SI-VB-Backend) | `UAS/` |

Contoh struktur folder pengumpulan dan kerangka README tersedia pada file [TEMPLATE-PENGUMPULAN-UAS.md](./TEMPLATE-PENGUMPULAN-UAS.md). Gunakan file tersebut sebagai panduan, lalu sesuaikan dengan struktur dan teknologi project Anda.

Langkah pengumpulan:

1. Buka repository kelas sesuai kelas Anda dan gunakan branch bernama NIM yang sudah tersedia. Jangan membuat branch baru. Ganti `<nim>` dengan NIM Anda:

   ```bash
   git fetch origin
   git switch <nim>
   ```


2. Buat folder `UAS/` pada root repository dan salin isi project ke dalamnya. Pastikan `README.md` project berada langsung di folder tersebut.
3. Dari folder project, jalankan pemeriksaan tipe, test suite, dan build. Setelah build berhasil, jalankan aplikasi dan verifikasi endpoint sesuai kontrak API.
4. Catat hasil yang benar-benar diperoleh dan tautan dokumen API pada README. Gunakan skrip daftar periksa jika endpoint project sesuai; jika tidak, jalankan test atau request yang setara.
5. Periksa perubahan dengan `git status`, lalu tambahkan hanya folder tugas Anda, commit, dan push branch.

Jalankan perintah pengujian setelah berpindah ke folder `UAS/`:

```bash
cd UAS
npm ci
npm run typecheck
npm test
npm run build
npm start
```

Biarkan server berjalan saat memeriksa endpoint dari terminal atau client lain. Setelah pemeriksaan selesai, hentikan server dengan `Ctrl+C`.

Periksa perubahan dari root repository kelas, lalu push kembali ke branch NIM yang sama. Ganti `<nim>` dengan NIM Anda sebelum menjalankan perintah:

```bash
git add UAS
git commit -m "submit UAS <nim>"
git push origin <nim>
```

Pastikan `node_modules/`, `dist/`, `.env`, dan berkas database tidak ikut di-*commit*.

## 21. Rubrik UAS

| Kriteria | Bobot | 4 (Sangat Baik) | 3 (Baik) | 2 (Cukup) | 1 (Perlu Bimbingan) |
|:---------|:-----:|:----------------|:---------|:----------|:--------------------|
| Aplikasi berjalan | 20% (8% nilai akhir) | Build dan alur utama berjalan mengikuti README tanpa perubahan manual | Berjalan setelah satu penyesuaian kecil yang terdokumentasi | Sebagian alur berjalan | Aplikasi tidak dapat dijalankan |
| Arsitektur dan kode | 15% (6% nilai akhir) | Tanggung jawab lapisan jelas dan konsisten dengan dokumentasi | Struktur dapat diikuti dengan satu bagian belum jelas | Beberapa tanggung jawab bercampur | Struktur tidak dapat diikuti |
| Kontrak API dan dokumentasi | 15% (6% nilai akhir) | Kontrak lengkap dan sesuai implementasi | Satu bagian kontrak belum lengkap | Dokumentasi singkat | Tidak ada dokumentasi |
| Pengujian | 15% (6% nilai akhir) | Test lulus; kasus positif dan negatif tercakup | Test lulus dengan cakupan terbatas | Test ada tetapi belum stabil | Tidak ada test |
| Keamanan | 15% (6% nilai akhir) | Validasi, autentikasi, otorisasi, dan rahasia ditangani | Satu lapisan belum lengkap | Keamanan terbatas pada validasi | Tidak ada penerapan keamanan |
| Konfigurasi dan petunjuk menjalankan | 10% (4% nilai akhir) | Prasyarat, environment, penyiapan database, build, dan perintah start dijelaskan lengkap serta dapat diikuti | Satu bagian belum lengkap tetapi terdokumentasi | Beberapa instruksi tidak dapat diikuti | Tidak ada petunjuk menjalankan aplikasi |
| Keputusan teknis dan retrospektif | 10% (4% nilai akhir) | Keputusan, alasan, konsekuensi, batasan, dan perbaikan dijelaskan | Sebagian besar unsur dijelaskan | Catatan masih umum | Tidak ada catatan keputusan |

Bobot di luar tanda kurung merupakan proporsi dari nilai UAS dan berjumlah 100%. Angka dalam tanda kurung menunjukkan kontribusi setiap kriteria terhadap nilai akhir mata kuliah setelah bobot UAS 40% diterapkan; jumlah kontribusi tersebut adalah 40%. Deployment online dan Docker tidak menjadi bagian penilaian wajib; bobot konfigurasi menilai kelengkapan petunjuk menyiapkan dependency, environment, database, build, dan menjalankan aplikasi secara lokal.

**Total bobot UAS = 40%** dari nilai akhir mata kuliah, sesuai pedoman akademik. Untuk menghitung rumus berikut, gunakan bobot rubrik sebagai angka persentase (misalnya `20` untuk `20%`).

- **Nilai UAS pada skala 0–100** = `Σ(bobot kriteria UAS × skor) / 4`.
- **Kontribusi UAS terhadap nilai akhir (maksimal 40 poin)** = `nilai UAS × 0,40`.
- **Nilai akhir mata kuliah** = `kontribusi komponen lain (maksimal 60 poin) + kontribusi UAS`.

Contoh: jika nilai UAS adalah 85, kontribusinya pada nilai akhir mata kuliah adalah `85 × 0,40 = 34` poin.

## 22. Refleksi Akhir dan Arah Lanjutan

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
