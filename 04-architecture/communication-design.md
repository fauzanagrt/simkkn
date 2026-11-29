# Communication Design
## Sistem Informasi Manajemen Kuliah Kerja Nyata (SIM-KKN) UNUSIA

| Informasi | Keterangan |
|---|---|
| Nama Dokumen | Communication Design |
| Nama Sistem | SIM-KKN UNUSIA |
| Versi | 1.0 |
| Status | Draft |
| Tanggal Penyusunan | 27 November 2026 |
| Institusi | Universitas Nahdlatul Ulama Indonesia (UNUSIA) |

---

## 1. Pendahuluan

### 1.1 Tujuan

Dokumen Communication Design menjelaskan rancangan komunikasi dan pertukaran data antara frontend, API Gateway, serta layanan backend dalam Sistem Informasi Manajemen Kuliah Kerja Nyata (SIM-KKN) UNUSIA.

Dokumen ini menjadi acuan dalam menentukan:

1. Mekanisme komunikasi frontend dan backend.
2. Mekanisme komunikasi antar-Microservices.
3. Standar REST API.
4. Format request dan response.
5. Standar HTTP status code.
6. Penanganan kesalahan komunikasi.
7. Autentikasi dan otorisasi API.
8. Kebutuhan komunikasi synchronous dan asynchronous.

### 1.2 Ruang Lingkup

Komunikasi sistem mencakup:

- Next.js Frontend dengan API Gateway.
- API Gateway dengan backend services.
- Komunikasi antar-backend services.
- Komunikasi dengan database.
- Komunikasi dengan file storage.
- Komunikasi layanan notifikasi.

### 1.3 Prinsip Komunikasi

Komunikasi sistem dirancang berdasarkan prinsip:

- **Consistency:** Format komunikasi harus konsisten.
- **Security:** Pertukaran informasi harus dilakukan secara aman.
- **Reliability:** Kegagalan komunikasi harus dapat ditangani.
- **Loose Coupling:** Layanan tidak bergantung pada implementasi internal layanan lain.
- **Documentation:** Endpoint dan kontrak komunikasi harus terdokumentasi.
- **Traceability:** Permintaan penting dapat ditelusuri melalui identitas request.

---

## 2. Gambaran Komunikasi Sistem

Komunikasi utama SIM-KKN UNUSIA direncanakan menggunakan REST API dengan format pertukaran data JSON.

Frontend tidak berkomunikasi langsung dengan database. Seluruh proses pengambilan dan perubahan data dilakukan melalui backend.

### 2.1 Komponen Komunikasi

| Komponen | Fungsi |
|---|---|
| Next.js Frontend | Mengirim permintaan dan menampilkan hasil |
| API Gateway | Menjadi pintu masuk komunikasi frontend |
| Backend Services | Memproses logika bisnis |
| PostgreSQL | Menyimpan data terstruktur |
| File Storage | Menyimpan dokumen dan file |
| Notification Service | Mengelola pemberitahuan pengguna |

### 2.2 Alur Komunikasi Umum

1. Pengguna melakukan tindakan melalui frontend.
2. Frontend mengirim request ke API Gateway.
3. API Gateway memeriksa permintaan dan mengarahkannya ke layanan yang sesuai.
4. Backend melakukan autentikasi, otorisasi, dan validasi sesuai tanggung jawabnya.
5. Backend mengakses data yang dimilikinya.
6. Backend mengirimkan response.
7. API Gateway meneruskan response ke frontend.
8. Frontend menampilkan hasil kepada pengguna.

---

## 3. Diagram Komunikasi Utama

```mermaid
sequenceDiagram
    actor User as Pengguna
    participant FE as Next.js Frontend
    participant GW as API Gateway
    participant BE as Backend Service
    participant DB as PostgreSQL

    User->>FE: Melakukan tindakan
    FE->>GW: Mengirim HTTP Request
    GW->>BE: Meneruskan Request
    BE->>BE: Validasi dan Proses Bisnis
    BE->>DB: Query Data
    DB-->>BE: Hasil Query
    BE-->>GW: HTTP Response
    GW-->>FE: Response JSON
    FE-->>User: Menampilkan hasil
```

Diagram tersebut merupakan pola komunikasi umum untuk permintaan yang memerlukan pengolahan data pada satu layanan backend.

---

## 4. Komunikasi Frontend dan Backend

### 4.1 Mekanisme

Frontend Next.js berkomunikasi dengan backend menggunakan HTTP atau HTTPS melalui REST API.

Pada tahap pengembangan lokal, komunikasi dapat menggunakan alamat localhost.

Contoh alamat pengembangan:

- Frontend: `http://localhost:3000`
- API Gateway: `http://localhost:4000`

Port tersebut merupakan contoh konfigurasi dan belum menjadi ketetapan implementasi.

### 4.2 HTTP Method

| Method | Fungsi | Contoh |
|---|---|---|
| GET | Mengambil data | Mendapatkan daftar peserta |
| POST | Membuat data | Menambahkan kelompok |
| PUT | Mengganti seluruh representasi data | Memperbarui data tertentu |
| PATCH | Memperbarui sebagian data | Mengubah status peserta |
| DELETE | Menghapus data | Menghapus data yang diizinkan |

Penggunaan method harus sesuai dengan tujuan operasi dan aturan bisnis.

### 4.3 Format Data

Pertukaran data utama menggunakan format JSON.

Contoh request:

```json
{
  "nim": "20260001",
  "periodId": "period-001",
  "kknTypeId": "type-001"
}
```

Contoh response berhasil:

```json
{
  "success": true,
  "message": "Data peserta berhasil disimpan",
  "data": {
    "participantId": "participant-001",
    "nim": "20260001",
    "status": "active"
  }
}
```

Format tersebut merupakan contoh ilustratif, bukan struktur API final.

---

## 5. Standar REST API

### 5.1 Penamaan Endpoint

Endpoint menggunakan pola penamaan berbasis resource.

Contoh:

| Fungsi | Endpoint |
|---|---|
| Login | `POST /api/v1/auth/login` |
| Profil pengguna | `GET /api/v1/users/me` |
| Daftar mahasiswa | `GET /api/v1/students` |
| Detail mahasiswa | `GET /api/v1/students/{id}` |
| Impor mahasiswa | `POST /api/v1/students/import` |
| Daftar periode KKN | `GET /api/v1/kkn-periods` |
| Membuat periode KKN | `POST /api/v1/kkn-periods` |
| Daftar peserta | `GET /api/v1/participants` |
| Daftar kelompok | `GET /api/v1/groups` |
| Membuat kelompok | `POST /api/v1/groups` |
| Daftar program kerja | `GET /api/v1/work-programs` |
| Membuat logbook | `POST /api/v1/logbooks` |
| Daftar laporan | `GET /api/v1/reports` |
| Penilaian peserta | `POST /api/v1/assessments` |

Endpoint di atas merupakan rancangan awal untuk menunjukkan pola penamaan. Penempatan endpoint pada service tertentu akan mengikuti pembagian tanggung jawab yang telah disepakati.

### 5.2 Versioning API

API direncanakan menggunakan versioning pada URL.

Contoh:

`/api/v1/students`

Penggunaan versi memungkinkan perubahan API dilakukan secara terkontrol apabila terdapat perubahan kontrak komunikasi.

### 5.3 Query Parameter

Query parameter digunakan untuk pencarian, filter, pengurutan, dan pagination.

Contoh:

`GET /api/v1/students?page=1&limit=20&search=Fauzan`

Parameter umum:

- page: Nomor halaman.
- limit: Jumlah data per halaman.
- search: Kata kunci pencarian.
- sortBy: Kolom pengurutan.
- sortOrder: Arah pengurutan.
- status: Filter berdasarkan status.
- periodId: Filter berdasarkan periode KKN.

Parameter harus divalidasi oleh backend.

---

## 6. Standar Response API

### 6.1 Response Berhasil

Response berhasil harus menggunakan struktur yang konsisten.

Contoh:

```json
{
  "success": true,
  "message": "Data berhasil diambil",
  "data": {
    "id": "student-001",
    "name": "Nama Mahasiswa"
  },
  "meta": null
}
```

### 6.2 Response Pagination

Untuk endpoint yang mengembalikan daftar data, response dapat menggunakan pagination.

Contoh:

```json
{
  "success": true,
  "message": "Data mahasiswa berhasil diambil",
  "data": [
    {
      "id": "student-001",
      "nim": "20260001",
      "name": "Nama Mahasiswa"
    }
  ],
  "meta": {
    "page": 1,
    "limit": 20,
    "totalItems": 100,
    "totalPages": 5
  }
}
```

### 6.3 Response Error

Contoh:

```json
{
  "success": false,
  "message": "Data yang dikirim tidak valid",
  "error": {
    "code": "VALIDATION_ERROR",
    "details": [
      {
        "field": "nim",
        "message": "NIM wajib diisi"
      }
    ]
  }
}
```

Informasi error tidak boleh membocorkan password, token, query sensitif, atau detail internal server kepada pengguna.

---

## 7. HTTP Status Code

| Status Code | Keterangan | Penggunaan |
|---|---|---|
| 200 | OK | Permintaan berhasil |
| 201 | Created | Data berhasil dibuat |
| 202 | Accepted | Proses diterima untuk diproses secara asynchronous |
| 204 | No Content | Permintaan berhasil tanpa response body |
| 400 | Bad Request | Permintaan tidak sesuai format |
| 401 | Unauthorized | Belum terautentikasi |
| 403 | Forbidden | Tidak memiliki hak akses |
| 404 | Not Found | Data atau resource tidak ditemukan |
| 409 | Conflict | Terjadi konflik data |
| 422 | Unprocessable Content | Data gagal memenuhi aturan validasi bisnis |
| 429 | Too Many Requests | Permintaan terlalu banyak |
| 500 | Internal Server Error | Kesalahan internal server |
| 502 | Bad Gateway | Gateway menerima response tidak valid dari layanan upstream |
| 503 | Service Unavailable | Layanan sementara tidak tersedia |
| 504 | Gateway Timeout | Layanan upstream tidak merespons tepat waktu |

Status code harus digunakan secara konsisten sesuai kondisi yang terjadi.

---

## 8. Komunikasi Antar-Microservices

### 8.1 Prinsip

Setiap layanan berkomunikasi melalui API atau mekanisme pertukaran pesan yang disepakati.

Layanan tidak boleh mengakses tabel database internal milik layanan lain secara langsung.

### 8.2 Contoh Komunikasi

**Academic Data Service dengan KKN Management Service**

Ketika Admin/LPPM menetapkan mahasiswa sebagai peserta KKN:

1. KKN Management Service menerima data identitas mahasiswa.
2. Layanan memeriksa identitas mahasiswa melalui Academic Data Service jika data tersebut belum tersedia atau belum tervalidasi.
3. KKN Management Service memeriksa aturan kepesertaan.
4. Data peserta disimpan oleh KKN Management Service.
5. Sistem memberikan response kepada frontend.

**Placement Service dengan KKN Management Service**

Ketika Admin/LPPM membuat kelompok:

1. Placement Service menerima daftar peserta.
2. Placement Service memverifikasi status kepesertaan melalui KKN Management Service.
3. Sistem memeriksa apakah peserta memenuhi aturan penempatan.
4. Data kelompok dan anggota disimpan oleh Placement Service.
5. Sistem memberikan hasil kepada frontend.

### 8.3 Timeout dan Retry

Setiap komunikasi antar-layanan harus memiliki batas waktu tunggu.

Jika terjadi kegagalan sementara, mekanisme retry dapat digunakan dengan batas percobaan yang jelas.

Retry tidak boleh dilakukan sembarangan terhadap operasi yang dapat menghasilkan duplikasi data.

Untuk operasi penting, diperlukan mekanisme idempotency atau pemeriksaan duplikasi yang sesuai.

### 8.4 Circuit Breaker

Circuit breaker dapat dipertimbangkan untuk layanan yang memiliki ketergantungan komunikasi tinggi.

Tujuannya membatasi permintaan berulang kepada layanan yang sedang mengalami gangguan.

Penerapan mekanisme ini dapat disesuaikan dengan kebutuhan dan kompleksitas implementasi.

---

## 9. Synchronous dan Asynchronous Communication

### 9.1 Synchronous Communication

Synchronous communication menggunakan pola request-response.

Karakteristik:

- Peminta menunggu hasil dari layanan tujuan.
- Cocok untuk kebutuhan yang memerlukan jawaban langsung.
- Lebih mudah diterapkan pada tahap pengembangan awal.

Contoh:

- Login pengguna.
- Mengambil data mahasiswa.
- Membuat kelompok.
- Mengambil data logbook.
- Menampilkan nilai.

### 9.2 Asynchronous Communication

Asynchronous communication memungkinkan suatu proses berjalan tanpa peminta harus menunggu seluruh proses selesai.

Contoh kebutuhan:

- Impor data dalam jumlah besar.
- Pengiriman notifikasi.
- Pembuatan laporan yang memerlukan waktu pemrosesan.
- Pemrosesan file.

Mekanisme yang dapat dipertimbangkan:

- Background job.
- Job queue.
- Message broker.

Penggunaan RabbitMQ, Kafka, atau teknologi sejenis belum ditetapkan.

### 9.3 Strategi Tahap Awal

Pada tahap awal, komunikasi REST API dapat digunakan sebagai mekanisme utama.

Proses asynchronous ditambahkan hanya apabila kebutuhan proses dan pengujian menunjukkan bahwa komunikasi synchronous tidak lagi sesuai.

---

## 10. Komunikasi dengan File Storage

File Storage digunakan untuk mengelola dokumen dan foto kegiatan KKN.

Alur umum:

1. Pengguna memilih file melalui frontend.
2. Frontend mengirim file ke backend.
3. Backend memvalidasi format dan ukuran file.
4. Backend menyimpan file pada media penyimpanan.
5. Backend menyimpan metadata file.
6. Backend mengembalikan informasi file kepada frontend.

File tidak harus disimpan sebagai binary di dalam tabel PostgreSQL.

Akses file harus mengikuti hak akses pengguna dan aturan keamanan sistem.

---

## 11. Autentikasi dan Otorisasi API

### 11.1 Autentikasi

API yang membutuhkan identitas pengguna harus menerapkan autentikasi.

Mekanisme autentikasi yang akan dipilih harus mempertimbangkan:

- Keamanan penyimpanan kredensial.
- Pengelolaan sesi.
- Masa berlaku token jika menggunakan token.
- Mekanisme logout.
- Perlindungan terhadap pencurian kredensial.

Teknik autentikasi final belum ditentukan.

### 11.2 Otorisasi

Setiap permintaan harus diperiksa berdasarkan peran dan konteks pengguna.

Contoh:

- Admin/LPPM dapat mengelola data periode dan peserta.
- DPL dapat mengakses kelompok bimbingannya.
- Mahasiswa hanya dapat mengakses informasi yang menjadi kewenangannya.

Otorisasi harus dilakukan di backend, bukan hanya dengan menyembunyikan tombol pada frontend.

### 11.3 Informasi Identitas

Identitas pengguna yang dikirim antar-layanan harus dapat diverifikasi.

Layanan tidak boleh mempercayai informasi role atau identitas hanya karena dikirimkan oleh frontend.

---

## 12. Observability dan Logging

Komunikasi sistem perlu dilengkapi mekanisme pencatatan dan pemantauan.

Informasi yang dapat dicatat:

- Request ID.
- Nama layanan.
- Endpoint.
- HTTP method.
- Status code.
- Waktu pemrosesan.
- Informasi error.
- Waktu kejadian.

Data sensitif seperti password, token autentikasi, dan informasi pribadi yang tidak diperlukan tidak boleh dicatat secara terbuka.

Request ID dapat digunakan untuk menelusuri satu proses komunikasi yang melibatkan beberapa layanan.

---

## 13. Contoh Alur Komunikasi Fitur

### 13.1 Login Pengguna

```mermaid
sequenceDiagram
    actor User as Pengguna
    participant FE as Next.js
    participant GW as API Gateway
    participant ID as Identity Service
    participant DB as PostgreSQL

    User->>FE: Memasukkan email dan password
    FE->>GW: POST /api/v1/auth/login
    GW->>ID: Meneruskan request login
    ID->>DB: Memeriksa akun
    DB-->>ID: Data akun
    ID->>ID: Verifikasi password
    ID-->>GW: Hasil autentikasi
    GW-->>FE: Response autentikasi
    FE-->>User: Menampilkan dashboard sesuai role
```

### 13.2 Impor Data Mahasiswa

```mermaid
sequenceDiagram
    actor Admin
    participant FE as Next.js
    participant GW as API Gateway
    participant AD as Academic Data Service
    participant DB as PostgreSQL

    Admin->>FE: Mengunggah file Excel/CSV
    FE->>GW: POST /api/v1/students/import
    GW->>AD: Meneruskan file
    AD->>AD: Validasi file dan data
    AD->>DB: Menyimpan data valid
    AD->>DB: Menyimpan hasil impor
    DB-->>AD: Konfirmasi penyimpanan
    AD-->>GW: Ringkasan impor
    GW-->>FE: Response hasil impor
    FE-->>Admin: Menampilkan jumlah berhasil dan gagal
```

### 13.3 Pengumpulan Logbook

```mermaid
sequenceDiagram
    actor Student as Mahasiswa
    participant FE as Next.js
    participant GW as API Gateway
    participant AC as Activity Service
    participant DB as PostgreSQL
    participant NO as Notification Service

    Student->>FE: Mengisi logbook
    FE->>GW: POST /api/v1/logbooks
    GW->>AC: Meneruskan request
    AC->>AC: Validasi kepesertaan dan data
    AC->>DB: Menyimpan logbook
    DB-->>AC: Konfirmasi
    AC-->>GW: Hasil penyimpanan
    GW-->>FE: Response berhasil
    AC-->>NO: Permintaan notifikasi
    FE-->>Student: Logbook berhasil dikirim
```

Diagram terakhir menggambarkan kemungkinan integrasi notifikasi. Pemanggilan Notification Service secara asynchronous perlu ditentukan lebih lanjut agar proses penyimpanan logbook tidak gagal hanya karena layanan notifikasi sedang mengalami gangguan.

---

## 14. Risiko Komunikasi

| ID | Risiko | Dampak | Mitigasi |
|---|---|---|---|
| CD-001 | Layanan tidak merespons | Proses pengguna terganggu | Timeout dan penanganan error |
| CD-002 | Format response berbeda | Frontend sulit diintegrasikan | Standar response API |
| CD-003 | Duplikasi request | Data ganda | Idempotency dan validasi |
| CD-004 | Akses tidak sah | Kebocoran data | Autentikasi dan otorisasi |
| CD-005 | Ketergantungan layanan berlebihan | Gangguan menyebar | Kurangi rantai komunikasi |
| CD-006 | Error tidak terlacak | Sulit melakukan debugging | Request ID dan logging |
| CD-007 | Proses asynchronous gagal | Pekerjaan tertunda | Retry dan pencatatan status pekerjaan |

---

## 15. Hal yang Perlu Divalidasi

| ID | Pertanyaan | Tujuan |
|---|---|---|
| CDQ-001 | Apakah seluruh komunikasi frontend harus melalui API Gateway? | Menentukan pola akses |
| CDQ-002 | Mekanisme autentikasi apa yang akan digunakan? | Menentukan keamanan API |
| CDQ-003 | Apakah proses impor data perlu berjalan di background? | Menentukan kebutuhan asynchronous |
| CDQ-004 | Apakah notifikasi memerlukan email atau WhatsApp? | Menentukan integrasi eksternal |
| CDQ-005 | Apakah sistem memerlukan real-time notification? | Menentukan kebutuhan komunikasi real-time |
| CDQ-006 | Bagaimana kebijakan timeout dan retry antar-layanan? | Menentukan reliabilitas |
| CDQ-007 | Apakah setiap layanan akan memiliki API versioning sendiri atau mengikuti versi gateway? | Menentukan standar integrasi |

---

## 16. Kesimpulan

Komunikasi SIM-KKN UNUSIA dirancang menggunakan REST API dengan format JSON sebagai mekanisme utama pertukaran data.

Frontend berkomunikasi melalui API Gateway, sedangkan layanan backend saling bertukar informasi berdasarkan batas tanggung jawab dan kepemilikan data.

Komunikasi asynchronous dapat diterapkan pada proses tertentu apabila diperlukan.

Standar komunikasi yang dijelaskan dalam dokumen ini menjadi dasar integrasi frontend dan backend serta akan disempurnakan berdasarkan hasil implementasi dan pengujian sistem.