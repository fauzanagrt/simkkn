# Architecture Overview
## Sistem Informasi Manajemen Kuliah Kerja Nyata (SIM-KKN) UNUSIA

| Informasi | Keterangan |
|---|---|
| Nama Dokumen | Architecture Overview |
| Nama Sistem | SIM-KKN UNUSIA |
| Versi | 1.0 |
| Status | Draft |
| Tanggal Penyusunan | 27 November 2026 |
| Institusi | Universitas Nahdlatul Ulama Indonesia (UNUSIA) |

---

## 1. Pendahuluan

### 1.1 Tujuan

Dokumen Architecture Overview menjelaskan gambaran umum arsitektur teknologi yang direncanakan untuk membangun Sistem Informasi Manajemen Kuliah Kerja Nyata (SIM-KKN) UNUSIA.

Dokumen ini menjadi dasar dalam menentukan struktur aplikasi, pembagian tanggung jawab antara frontend dan backend, komunikasi antar-layanan, pengelolaan basis data, serta kebutuhan infrastruktur sistem.

Arsitektur dirancang menggunakan pendekatan Microservices untuk mendukung pemisahan tanggung jawab, modularitas, dan pengembangan sistem secara bertahap.

### 1.2 Ruang Lingkup

Pembahasan arsitektur mencakup:

1. Arsitektur sistem secara keseluruhan.
2. Teknologi frontend.
3. Teknologi backend.
4. Pendekatan Microservices.
5. API Gateway.
6. Pengelolaan basis data.
7. Komunikasi antar-layanan.
8. Pengelolaan file dan dokumen.
9. Keamanan sistem.
10. Lingkungan pengembangan dan deployment.

### 1.3 Status Perancangan

Arsitektur dalam dokumen ini merupakan rancangan awal berdasarkan kebutuhan sistem yang telah diidentifikasi.

Beberapa keputusan teknis masih terbuka dan akan ditentukan setelah kebutuhan fungsional, kebutuhan nonfungsional, serta kapasitas pengembangan tim dianalisis lebih lanjut.

---

## 2. Prinsip Arsitektur

Pengembangan SIM-KKN UNUSIA menggunakan prinsip berikut.

### 2.1 Modularity

Sistem dibagi menjadi beberapa bagian berdasarkan tanggung jawab dan fungsi bisnis.

Setiap bagian harus memiliki batas tanggung jawab yang jelas agar pengembangan dan pemeliharaan lebih mudah dilakukan.

### 2.2 Separation of Concerns

Frontend, backend, dan database memiliki tanggung jawab yang berbeda.

- Frontend bertanggung jawab terhadap tampilan dan interaksi pengguna.
- Backend bertanggung jawab terhadap logika bisnis dan pengolahan data.
- Database bertanggung jawab terhadap penyimpanan dan integritas data.

### 2.3 Service Independence

Setiap layanan memiliki tanggung jawab bisnis tertentu dan dapat dikembangkan secara terpisah.

Komunikasi antar-layanan dilakukan melalui antarmuka yang telah ditentukan, bukan dengan mengakses database layanan lain secara langsung.

### 2.4 Scalability

Arsitektur harus memungkinkan layanan tertentu dikembangkan atau ditingkatkan kapasitasnya tanpa harus mengubah keseluruhan sistem.

### 2.5 Maintainability

Struktur kode, dokumentasi API, standar pengembangan, dan pembagian layanan harus dibuat konsisten agar sistem mudah dipelihara.

### 2.6 Security by Design

Keamanan harus dipertimbangkan sejak tahap perancangan, termasuk autentikasi, otorisasi, validasi data, pengamanan API, dan perlindungan dokumen.

---

## 3. Gambaran Umum Arsitektur

SIM-KKN UNUSIA dirancang menggunakan arsitektur berbasis Microservices dengan Next.js sebagai frontend dan Node.js sebagai teknologi backend.

Secara umum, sistem terdiri dari beberapa lapisan:

1. Presentation Layer
2. API Gateway Layer
3. Application/Service Layer
4. Data Layer
5. File Storage Layer

### 3.1 Presentation Layer

Presentation Layer merupakan bagian aplikasi yang berinteraksi langsung dengan pengguna.

Teknologi yang direncanakan:

- Next.js
- JavaScript atau TypeScript
- HTML
- CSS
- Komponen antarmuka responsif

Pengguna sistem:

- Admin/LPPM
- Dosen Pembimbing Lapangan
- Mahasiswa

Frontend menyediakan antarmuka sesuai dengan hak akses dan kebutuhan masing-masing pengguna.

### 3.2 API Gateway Layer

API Gateway menjadi pintu masuk komunikasi antara frontend dan layanan backend.

Tanggung jawab yang direncanakan:

- Menerima permintaan dari frontend.
- Mengarahkan permintaan ke layanan backend yang sesuai.
- Menangani validasi autentikasi pada tingkat gateway jika diperlukan.
- Mengelola kebijakan akses API.
- Menyediakan jalur komunikasi yang konsisten bagi frontend.

API Gateway tidak boleh menjadi tempat penumpukan seluruh logika bisnis aplikasi.

### 3.3 Application/Service Layer

Lapisan ini berisi layanan backend yang menangani fungsi bisnis SIM-KKN.

Setiap layanan dibentuk berdasarkan domain atau kelompok tanggung jawab bisnis.

Kandidat layanan awal:

- Identity Service
- Academic Data Service
- KKN Management Service
- Placement Service
- Activity Service
- Monitoring Service
- Reporting and Assessment Service
- Notification Service

Daftar tersebut masih berupa kandidat. Pembagian final akan mempertimbangkan kompleksitas, hubungan antar-fungsi, dan kemampuan tim.

### 3.4 Data Layer

Data Layer digunakan untuk menyimpan dan mengelola informasi aplikasi.

Teknologi basis data yang direncanakan:

- PostgreSQL

Data yang dikelola meliputi:

- Data pengguna.
- Data mahasiswa dan dosen.
- Data periode dan jenis KKN.
- Data kelompok dan penempatan.
- Data aktivitas.
- Data laporan.
- Data penilaian.
- Data notifikasi.
- Data audit.

Dalam pendekatan Microservices, setiap layanan bertanggung jawab atas data yang menjadi miliknya.

Layanan lain tidak diperbolehkan mengakses database internal layanan tersebut secara langsung. Pertukaran data dilakukan melalui API atau mekanisme komunikasi yang disepakati.

### 3.5 File Storage Layer

File Storage Layer digunakan untuk menyimpan file pendukung, seperti:

- Foto kegiatan.
- Dokumen laporan.
- Dokumen administrasi.
- Bukti kehadiran.
- Lampiran program kerja.

File disimpan pada media penyimpanan terpisah dari database utama.

Database PostgreSQL menyimpan metadata dan referensi lokasi file.

Jenis teknologi penyimpanan file belum ditentukan.

---

## 4. Diagram Arsitektur Sistem

Diagram berikut menggambarkan rancangan konseptual arsitektur SIM-KKN UNUSIA.

```mermaid
flowchart TB
    A[Admin / LPPM]
    B[Dosen Pembimbing Lapangan]
    C[Mahasiswa]

    A --> FE
    B --> FE
    C --> FE

    subgraph FRONTEND["Presentation Layer"]
        FE["Next.js Frontend"]
    end

    subgraph GATEWAY["API Gateway Layer"]
        GW["API Gateway"]
    end

    subgraph BACKEND["Application / Microservices Layer"]
        IS["Identity Service"]
        ADS["Academic Data Service"]
        KMS["KKN Management Service"]
        PS["Placement Service"]
        AS["Activity Service"]
        MS["Monitoring Service"]
        RS["Reporting & Assessment Service"]
        NS["Notification Service"]
    end

    subgraph DATA["Data Layer"]
        DB[("PostgreSQL")]
    end

    subgraph STORAGE["File Storage Layer"]
        FS["File Storage"]
    end

    FE --> GW

    GW --> IS
    GW --> ADS
    GW --> KMS
    GW --> PS
    GW --> AS
    GW --> MS
    GW --> RS
    GW --> NS

    IS --> DB
    ADS --> DB
    KMS --> DB
    PS --> DB
    AS --> DB
    MS --> DB
    RS --> DB
    NS --> DB

    AS --> FS
    MS --> FS
    RS --> FS
```

Catatan:

Diagram di atas merupakan gambaran konseptual. Penggunaan satu instance PostgreSQL untuk beberapa layanan pada tahap awal dapat dipertimbangkan, tetapi setiap layanan tetap harus memiliki batas kepemilikan data yang jelas.

Dalam implementasi Microservices yang lebih matang, pemisahan database atau schema per layanan dapat diterapkan sesuai kebutuhan.

---

## 5. Rancangan Teknologi

### 5.1 Frontend

Teknologi frontend yang digunakan:

| Teknologi | Fungsi |
|---|---|
| Next.js | Framework frontend |
| TypeScript/JavaScript | Bahasa pemrograman |
| HTML | Struktur halaman |
| CSS | Pengaturan tampilan |
| REST API Client | Komunikasi dengan backend |

Frontend dirancang sebagai aplikasi web responsif yang dapat digunakan melalui desktop maupun perangkat mobile.

### 5.2 Backend

Teknologi backend yang direncanakan:

| Teknologi | Fungsi |
|---|---|
| Node.js | Runtime backend |
| Backend Framework | Belum ditentukan |
| REST API | Komunikasi antar-komponen |
| JSON | Format pertukaran data |

Framework backend akan ditentukan setelah tim membandingkan kebutuhan pengembangan, kemudahan pemeliharaan, dokumentasi, dan kemampuan anggota tim.

### 5.3 Database

| Teknologi | Fungsi |
|---|---|
| PostgreSQL | Relational Database Management System |
| SQL | Pengelolaan data |
| Database Migration | Pengelolaan perubahan struktur database |

PostgreSQL digunakan untuk menyimpan data terstruktur dan menjaga integritas hubungan antar-entitas.

### 5.4 API Communication

Komunikasi frontend dan backend direncanakan menggunakan REST API dengan format JSON.

Standar API akan mencakup:

- Penamaan endpoint.
- HTTP method.
- Format request dan response.
- HTTP status code.
- Validasi input.
- Penanganan kesalahan.
- Autentikasi dan otorisasi.
- Dokumentasi endpoint.

### 5.5 Version Control

Pengembangan kode sumber menggunakan Git dan GitHub sebagai media kolaborasi tim.

Standar pengelolaan repository, branch, commit, dan pull request akan dibahas pada dokumentasi standar pengembangan.

---

## 6. Pendekatan Microservices

### 6.1 Konsep

Microservices merupakan pendekatan arsitektur yang membagi aplikasi menjadi beberapa layanan kecil berdasarkan tanggung jawab bisnis.

Setiap layanan memiliki fungsi yang terdefinisi dan berkomunikasi dengan layanan lain melalui antarmuka yang disepakati.

Pendekatan ini digunakan agar sistem SIM-KKN dapat dikembangkan secara modular.

### 6.2 Kandidat Layanan

| Layanan | Tanggung Jawab |
|---|---|
| Identity Service | Autentikasi, akun, dan hak akses |
| Academic Data Service | Data mahasiswa dan dosen |
| KKN Management Service | Periode, jenis KKN, dan kepesertaan |
| Placement Service | Kelompok, lokasi, dan penugasan DPL |
| Activity Service | Program kerja, kehadiran, dan logbook |
| Monitoring Service | Monitoring dan verifikasi kegiatan |
| Reporting and Assessment Service | Laporan dan penilaian |
| Notification Service | Pengelolaan notifikasi |

Pembagian layanan di atas belum bersifat final.

Layanan dengan kompleksitas rendah dapat digabungkan apabila pemisahan justru menambah beban komunikasi dan pemeliharaan.

### 6.3 Independensi Layanan

Setiap layanan harus memiliki:

- Tanggung jawab bisnis yang jelas.
- API yang terdokumentasi.
- Validasi terhadap data yang dikelolanya.
- Pengelolaan kesalahan.
- Batas kepemilikan data.
- Pengujian yang sesuai.

### 6.4 Pengelolaan Database

Pada tahap pengembangan awal, tim dapat menggunakan satu server PostgreSQL dengan pemisahan schema atau database berdasarkan layanan.

Pemilihan pendekatan tersebut perlu memperhatikan:

- Kemudahan pengembangan lokal.
- Batas kepemilikan data.
- Kebutuhan transaksi.
- Pengelolaan migrasi.
- Kemudahan backup dan pemulihan.

Penggunaan satu server database tidak berarti semua layanan bebas mengakses seluruh tabel.

---

## 7. Pola Komunikasi Sistem

Komunikasi sistem direncanakan menggunakan dua pendekatan.

### 7.1 Synchronous Communication

Komunikasi synchronous menggunakan request dan response.

Contoh:

- Frontend meminta data profil mahasiswa.
- Frontend meminta daftar kelompok.
- Frontend mengirim data logbook.
- Frontend meminta hasil penilaian.

REST API menjadi mekanisme komunikasi utama pada tahap awal.

### 7.2 Asynchronous Communication

Komunikasi asynchronous dapat digunakan ketika suatu proses tidak harus diselesaikan dalam satu request.

Contoh kemungkinan penggunaan:

- Pengiriman notifikasi.
- Pemrosesan impor data dalam jumlah besar.
- Pembuatan laporan berukuran besar.
- Pemrosesan dokumen.

Message broker belum menjadi kebutuhan yang diputuskan.

Apabila proses asynchronous masih dapat dikelola dengan mekanisme sederhana, tim tidak perlu menambahkan message broker pada tahap awal.

---

## 8. Keamanan Arsitektur

Keamanan dirancang pada seluruh lapisan sistem.

### 8.1 Autentikasi

Sistem harus memastikan bahwa pengguna yang mengakses aplikasi telah melalui proses autentikasi.

### 8.2 Otorisasi

Hak akses ditentukan berdasarkan peran pengguna.

Admin/LPPM, DPL, dan Mahasiswa memiliki batas kewenangan yang berbeda.

### 8.3 Validasi Data

Setiap data yang diterima backend harus melalui proses validasi.

Frontend tidak boleh dianggap sebagai satu-satunya lapisan keamanan.

### 8.4 Keamanan API

API harus memiliki mekanisme perlindungan terhadap akses tidak sah, penyalahgunaan endpoint, dan permintaan yang tidak valid.

### 8.5 Perlindungan File

File yang diunggah harus diperiksa berdasarkan format, ukuran, hak akses, dan kebutuhan keamanan lainnya.

### 8.6 Audit

Aktivitas penting yang berhubungan dengan perubahan data dan pengelolaan sistem harus dapat ditelusuri.

---

## 9. Lingkungan Pengembangan dan Deployment

### 9.1 Development Environment

Pada tahap awal, sistem dikembangkan menggunakan lingkungan lokal atau localhost.

Komponen pengembangan:

- Next.js frontend.
- Node.js backend services.
- PostgreSQL database.
- Git dan GitHub.

Setiap anggota tim dapat menjalankan bagian sistem yang menjadi tanggung jawabnya sesuai kebutuhan.

### 9.2 Deployment Environment

Lingkungan deployment belum ditetapkan.

Sebelum sistem digunakan secara resmi, diperlukan analisis terhadap:

- Infrastruktur server.
- Domain dan konfigurasi jaringan.
- Kebutuhan keamanan.
- Kapasitas pengguna.
- Backup.
- Monitoring.
- Pengelolaan file.
- Biaya operasional.

### 9.3 Containerization

Penggunaan Docker atau teknologi container lainnya belum ditetapkan sebagai kebutuhan wajib.

Tim dapat memulai pengembangan lokal dengan instalasi komponen secara langsung, kemudian mengevaluasi kebutuhan containerisasi pada tahap berikutnya.

---

## 10. Risiko Arsitektur

| ID | Risiko | Dampak | Mitigasi Awal |
|---|---|---|---|
| AR-001 | Pembagian layanan terlalu banyak | Kompleksitas meningkat | Evaluasi batas layanan berdasarkan kebutuhan bisnis |
| AR-002 | Ketergantungan antar-layanan terlalu tinggi | Gangguan dapat menyebar | Tentukan kontrak API dan batas tanggung jawab |
| AR-003 | Akses database lintas layanan | Integritas data terganggu | Terapkan kepemilikan data |
| AR-004 | Kapasitas server terbatas | Kinerja menurun | Lakukan pengujian dan evaluasi kapasitas |
| AR-005 | Belum ada standar API | Integrasi sulit | Tetapkan standar API |
| AR-006 | Keamanan tidak konsisten | Risiko akses tidak sah | Terapkan standar autentikasi dan otorisasi |
| AR-007 | Kompleksitas deployment | Pemeliharaan sulit | Mulai dari deployment sederhana |
| AR-008 | Perubahan kebutuhan LPPM | Perancangan harus disesuaikan | Validasi kebutuhan secara bertahap |

---

## 11. Keputusan Arsitektur yang Belum Final

| ID | Keputusan | Status |
|---|---|---|
| AD-001 | Frontend menggunakan Next.js | Ditetapkan sementara |
| AD-002 | Backend menggunakan Node.js | Ditetapkan sementara |
| AD-003 | Database menggunakan PostgreSQL | Ditetapkan sementara |
| AD-004 | Menggunakan pendekatan Microservices | Arah arsitektur disepakati |
| AD-005 | Framework backend | Belum ditentukan |
| AD-006 | API Gateway | Perlu menentukan implementasi |
| AD-007 | Pemisahan database layanan | Belum ditentukan |
| AD-008 | Message broker | Belum ditentukan |
| AD-009 | File storage | Belum ditentukan |
| AD-010 | Hosting dan deployment | Belum ditentukan |
| AD-011 | Containerization | Belum ditentukan |

---

## 12. Kesimpulan

Arsitektur SIM-KKN UNUSIA dirancang menggunakan pendekatan Microservices dengan Next.js sebagai frontend, Node.js sebagai teknologi backend, dan PostgreSQL sebagai basis data.

Arsitektur ini bertujuan membangun sistem yang modular, terstruktur, mudah dikembangkan, serta dapat disesuaikan dengan kebutuhan pengelolaan KKN di lingkungan UNUSIA.

Rancangan ini masih bersifat konseptual. Keputusan implementasi lebih lanjut akan dilakukan berdasarkan hasil analisis kebutuhan, evaluasi kemampuan tim, dan validasi bersama pihak LPPM UNUSIA.