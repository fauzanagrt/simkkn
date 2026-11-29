# Service Boundaries
## Sistem Informasi Manajemen Kuliah Kerja Nyata (SIM-KKN) UNUSIA

| Informasi | Keterangan |
|---|---|
| Nama Dokumen | Service Boundaries |
| Nama Sistem | SIM-KKN UNUSIA |
| Versi | 1.0 |
| Status | Draft |
| Tanggal Penyusunan | 27 November 2026 |
| Institusi | Universitas Nahdlatul Ulama Indonesia (UNUSIA) |

---

## 1. Pendahuluan

### 1.1 Tujuan

Dokumen Service Boundaries menjelaskan pembagian tanggung jawab, batas fungsional, kepemilikan data, serta hubungan antar-layanan dalam arsitektur Microservices SIM-KKN UNUSIA.

Dokumen ini digunakan sebagai acuan untuk:

1. Mengidentifikasi layanan backend yang dibutuhkan.
2. Menentukan tanggung jawab setiap layanan.
3. Menghindari duplikasi fungsi dan data.
4. Mengatur komunikasi antar-layanan.
5. Menentukan batas kepemilikan data.
6. Mempermudah pembagian pekerjaan pengembangan dalam tim.

### 1.2 Ruang Lingkup

Pembahasan mencakup:

- Identifikasi kandidat Microservices.
- Tanggung jawab setiap layanan.
- Kepemilikan data.
- Batasan akses antar-layanan.
- Hubungan dan ketergantungan layanan.
- Rekomendasi pembagian layanan pada tahap awal.

### 1.3 Prinsip Pembagian Layanan

Pembagian layanan menggunakan prinsip berikut:

- Setiap layanan memiliki tanggung jawab bisnis yang jelas.
- Setiap data memiliki layanan yang bertanggung jawab sebagai pemilik utama.
- Layanan tidak mengakses database internal layanan lain secara langsung.
- Komunikasi dilakukan melalui API atau mekanisme integrasi yang disepakati.
- Layanan tidak perlu dipisahkan apabila fungsi bisnisnya masih sangat erat.
- Pembagian layanan harus mempertimbangkan kemampuan dan kapasitas tim.

---

## 2. Identifikasi Layanan

Berdasarkan kebutuhan SIM-KKN UNUSIA, kandidat layanan backend diidentifikasi sebagai berikut.

| ID | Nama Layanan | Tanggung Jawab Utama |
|---|---|---|
| SVC-001 | Identity Service | Autentikasi dan pengelolaan akun |
| SVC-002 | Academic Data Service | Data mahasiswa dan dosen |
| SVC-003 | KKN Management Service | Periode, jenis KKN, dan kepesertaan |
| SVC-004 | Placement Service | Kelompok, lokasi, dan penugasan DPL |
| SVC-005 | Activity Service | Program kerja, kehadiran, dan logbook |
| SVC-006 | Monitoring Service | Pemantauan dan verifikasi kegiatan |
| SVC-007 | Reporting and Assessment Service | Laporan dan penilaian |
| SVC-008 | Notification Service | Pengelolaan notifikasi |

Daftar tersebut merupakan kandidat pembagian layanan. Pemisahan akhir akan mempertimbangkan kebutuhan bisnis, kompleksitas, dan beban pemeliharaan.

---

## 3. Detail Tanggung Jawab Layanan

### 3.1 Identity Service

**ID:** SVC-001

**Tujuan:**

Mengelola identitas pengguna, autentikasi, dan hak akses dalam SIM-KKN UNUSIA.

**Tanggung jawab:**

1. Mengelola akun pengguna.
2. Melakukan autentikasi pengguna.
3. Mengelola informasi kredensial.
4. Mengelola peran pengguna.
5. Mengelola status akun.
6. Menyediakan informasi identitas dan hak akses yang diperlukan layanan lain.

**Data yang dimiliki:**

- User
- Role
- UserRole
- Informasi autentikasi

**Batasan:**

- Tidak mengelola data akademik mahasiswa secara lengkap.
- Tidak mengelola data kegiatan KKN.
- Tidak menentukan penugasan DPL.
- Tidak mengelola penilaian mahasiswa.

**Konsumen layanan:**

- API Gateway
- Academic Data Service
- KKN Management Service
- Layanan backend lainnya yang membutuhkan identitas atau informasi otorisasi.

### 3.2 Academic Data Service

**ID:** SVC-002

**Tujuan:**

Mengelola data akademik dasar yang dibutuhkan untuk operasional KKN.

**Tanggung jawab:**

1. Mengelola data mahasiswa.
2. Mengelola data dosen.
3. Mengimpor data mahasiswa melalui Excel/CSV.
4. Mengimpor data dosen melalui Excel/CSV.
5. Melakukan validasi data akademik.
6. Memeriksa kemungkinan duplikasi data.
7. Menyediakan informasi mahasiswa dan dosen kepada layanan lain.

**Data yang dimiliki:**

- Student
- Lecturer
- ImportBatch
- ImportError

**Batasan:**

- Tidak mengelola autentikasi dan password pengguna.
- Tidak menentukan peserta KKN secara mandiri.
- Tidak mengelola kelompok KKN.
- Tidak mengelola nilai KKN.

**Konsumen layanan:**

- KKN Management Service
- Placement Service
- Activity Service
- Reporting and Assessment Service

**Catatan:**

Data mahasiswa dan dosen merupakan data referensi akademik. Pengelolaannya harus memperhatikan sumber data resmi yang disediakan universitas.

### 3.3 KKN Management Service

**ID:** SVC-003

**Tujuan:**

Mengelola konfigurasi pelaksanaan KKN dan penetapan kepesertaan mahasiswa.

**Tanggung jawab:**

1. Mengelola periode KKN.
2. Mengelola jenis atau skema KKN.
3. Mengelola data peserta KKN.
4. Menghubungkan mahasiswa dengan periode KKN.
5. Mengatur status kepesertaan.
6. Menyediakan informasi periode dan peserta.

**Data yang dimiliki:**

- KKNPeriod
- KKNType
- Participant

**Batasan:**

- Tidak mengelola data induk mahasiswa.
- Tidak mengelola akun dan autentikasi.
- Tidak menentukan lokasi penempatan.
- Tidak mengelola program kerja dan logbook.

**Konsumen layanan:**

- Placement Service
- Activity Service
- Reporting and Assessment Service
- Notification Service

### 3.4 Placement Service

**ID:** SVC-004

**Tujuan:**

Mengelola pembagian kelompok, lokasi pelaksanaan, dan penugasan Dosen Pembimbing Lapangan.

**Tanggung jawab:**

1. Mengelola kelompok KKN.
2. Mengelola anggota kelompok.
3. Menentukan ketua kelompok.
4. Mengelola lokasi KKN.
5. Mengelola penempatan kelompok.
6. Mengatur penugasan DPL.
7. Menyediakan informasi kelompok dan lokasi.

**Data yang dimiliki:**

- KKNGroup
- GroupMember
- Location
- Assignment

**Batasan:**

- Tidak mengelola data induk mahasiswa dan dosen.
- Tidak mengelola autentikasi.
- Tidak mengelola penilaian.
- Tidak mengelola isi logbook dan laporan.

**Konsumen layanan:**

- Activity Service
- Monitoring Service
- Reporting and Assessment Service
- Notification Service

### 3.5 Activity Service

**ID:** SVC-005

**Tujuan:**

Mengelola aktivitas operasional peserta selama pelaksanaan KKN.

**Tanggung jawab:**

1. Mengelola program kerja.
2. Mengelola aktivitas program kerja.
3. Mencatat kehadiran peserta.
4. Mengelola logbook kegiatan.
5. Mengelola dokumentasi aktivitas.
6. Menyediakan informasi perkembangan kegiatan.

**Data yang dimiliki:**

- WorkProgram
- WorkProgramActivity
- Attendance
- AttendanceSession (jika diperlukan)
- Logbook

**Batasan:**

- Tidak mengelola identitas akademik mahasiswa.
- Tidak menentukan penugasan DPL.
- Tidak mengelola hasil penilaian akhir.
- Tidak mengelola konfigurasi periode KKN.

**Konsumen layanan:**

- Monitoring Service
- Reporting and Assessment Service
- Notification Service

### 3.6 Monitoring Service

**ID:** SVC-006

**Tujuan:**

Mendukung kegiatan pemantauan, pemeriksaan, dan evaluasi pelaksanaan KKN oleh DPL.

**Tanggung jawab:**

1. Mencatat aktivitas monitoring.
2. Menyimpan catatan pembimbingan.
3. Memeriksa perkembangan kegiatan.
4. Memberikan rekomendasi perbaikan.
5. Memverifikasi aktivitas yang menjadi kewenangan DPL.
6. Menyediakan riwayat monitoring.

**Data yang dimiliki:**

- Monitoring
- Catatan monitoring
- Riwayat verifikasi

**Batasan:**

- Tidak mengelola data induk kelompok.
- Tidak mengelola isi program kerja.
- Tidak mengelola autentikasi.
- Tidak menetapkan nilai akhir KKN.

**Konsumen layanan:**

- Reporting and Assessment Service
- Notification Service
- KKN Management Service jika diperlukan untuk rekapitulasi.

**Catatan arsitektur:**

Monitoring Service dapat digabungkan dengan Activity Service pada tahap awal apabila jumlah proses monitoring masih sederhana.

Pemisahan menjadi layanan tersendiri dapat dilakukan apabila proses monitoring memiliki kompleksitas, aturan bisnis, atau kebutuhan pengembangan yang cukup besar.

### 3.7 Reporting and Assessment Service

**ID:** SVC-007

**Tujuan:**

Mengelola laporan pelaksanaan KKN, evaluasi, dan hasil penilaian peserta.

**Tanggung jawab:**

1. Mengelola pengumpulan laporan.
2. Mengelola pemeriksaan laporan.
3. Menyimpan riwayat revisi laporan.
4. Mengelola komponen penilaian.
5. Mencatat nilai peserta atau kelompok.
6. Mengelola finalisasi nilai.
7. Menghasilkan rekapitulasi hasil KKN.
8. Menyediakan data laporan dan penilaian.

**Data yang dimiliki:**

- Report
- ReportReview
- Assessment
- AssessmentComponent jika diperlukan

**Batasan:**

- Tidak mengelola data induk mahasiswa.
- Tidak mengelola penugasan DPL.
- Tidak mengelola program kerja.
- Tidak melakukan perubahan langsung terhadap data akademik.

**Konsumen layanan:**

- Notification Service
- API Gateway
- Layanan lain yang membutuhkan informasi laporan atau penilaian.

### 3.8 Notification Service

**ID:** SVC-008

**Tujuan:**

Mengelola pemberitahuan kepada pengguna berdasarkan aktivitas dan peristiwa yang terjadi dalam sistem.

**Tanggung jawab:**

1. Membuat notifikasi.
2. Menentukan penerima notifikasi.
3. Menyimpan riwayat notifikasi.
4. Mengelola status notifikasi telah dibaca.
5. Menyediakan notifikasi kepada frontend.
6. Mendukung kemungkinan integrasi email atau kanal eksternal.

**Data yang dimiliki:**

- Notification
- NotificationPreference jika diperlukan
- Riwayat pengiriman notifikasi

**Batasan:**

- Tidak menentukan aturan bisnis kegiatan KKN.
- Tidak mengubah data utama layanan lain.
- Tidak mengelola akun pengguna secara langsung.

**Konsumen layanan:**

Seluruh layanan yang membutuhkan mekanisme pemberitahuan.

---

## 4. Kepemilikan Data Antar-Layanan

Setiap layanan bertanggung jawab atas data yang dikelolanya.

| Data | Pemilik Utama | Layanan Lain yang Membutuhkan |
|---|---|---|
| User dan Role | Identity Service | Seluruh layanan |
| Student | Academic Data Service | KKN Management, Placement, Activity |
| Lecturer | Academic Data Service | Placement, Monitoring |
| KKNPeriod | KKN Management Service | Layanan terkait KKN |
| KKNType | KKN Management Service | KKN Management, Reporting |
| Participant | KKN Management Service | Placement, Activity, Reporting |
| KKNGroup | Placement Service | Activity, Monitoring, Reporting |
| GroupMember | Placement Service | Activity, Reporting |
| Location | Placement Service | Activity, Monitoring |
| Assignment | Placement Service | Monitoring, Reporting |
| WorkProgram | Activity Service | Monitoring, Reporting |
| Attendance | Activity Service | Monitoring, Reporting |
| Logbook | Activity Service | Monitoring, Reporting |
| Monitoring | Monitoring Service | Reporting |
| Report | Reporting and Assessment Service | Admin/LPPM, DPL |
| Assessment | Reporting and Assessment Service | Admin/LPPM, Mahasiswa |
| Notification | Notification Service | Pengguna sistem |

Data yang dibutuhkan layanan lain harus diperoleh melalui API atau mekanisme integrasi yang telah disepakati.

---

## 5. Hubungan Antar-Layanan

### 5.1 Identity Service dengan Layanan Lain

Layanan lain memerlukan informasi identitas pengguna dan hak akses untuk memproses permintaan.

Contoh:

- Mahasiswa hanya dapat mengakses data yang menjadi kewenangannya.
- DPL hanya dapat mengakses kelompok yang menjadi tanggung jawabnya.
- Admin/LPPM memiliki kewenangan pengelolaan sesuai kebijakan sistem.

### 5.2 Academic Data Service dengan KKN Management Service

KKN Management Service membutuhkan data mahasiswa dan dosen dari Academic Data Service untuk memastikan peserta dan penugasan mengacu pada identitas yang valid.

### 5.3 KKN Management Service dengan Placement Service

Placement Service membutuhkan informasi peserta dan periode KKN untuk membentuk kelompok dan melakukan penempatan.

### 5.4 Placement Service dengan Activity Service

Activity Service membutuhkan informasi kelompok, anggota, lokasi, dan penugasan untuk mengelola aktivitas KKN.

### 5.5 Activity Service dengan Monitoring Service

Monitoring Service membutuhkan data aktivitas untuk membantu DPL memantau program kerja, kehadiran, dan logbook.

### 5.6 Monitoring Service dengan Reporting and Assessment Service

Reporting and Assessment Service dapat membutuhkan hasil monitoring sebagai salah satu referensi evaluasi, apabila kebijakan penilaian universitas menggunakannya.

### 5.7 Layanan Bisnis dengan Notification Service

Layanan bisnis dapat mengirimkan permintaan notifikasi ketika terjadi peristiwa penting, misalnya:

- Peserta ditetapkan.
- Kelompok diumumkan.
- Program kerja perlu diperiksa.
- Logbook perlu diverifikasi.
- Laporan perlu direvisi.
- Nilai telah dipublikasikan.

---

## 6. Diagram Hubungan Antar-Layanan

Diagram berikut menggambarkan hubungan konseptual antar-layanan.

```mermaid
flowchart TB
    GW["API Gateway"]

    ID["Identity Service"]
    AD["Academic Data Service"]
    KM["KKN Management Service"]
    PL["Placement Service"]
    AC["Activity Service"]
    MO["Monitoring Service"]
    RA["Reporting & Assessment Service"]
    NO["Notification Service"]

    GW --> ID
    GW --> AD
    GW --> KM
    GW --> PL
    GW --> AC
    GW --> MO
    GW --> RA
    GW --> NO

    AD --> KM
    KM --> PL
    PL --> AC
    AC --> MO
    MO --> RA
    AC --> RA
    PL --> RA

    ID -. "Identitas dan hak akses" .-> AD
    ID -. "Identitas dan hak akses" .-> KM
    ID -. "Identitas dan hak akses" .-> PL
    ID -. "Identitas dan hak akses" .-> AC

    KM -. "Peristiwa bisnis" .-> NO
    PL -. "Peristiwa bisnis" .-> NO
    AC -. "Peristiwa bisnis" .-> NO
    MO -. "Peristiwa bisnis" .-> NO
    RA -. "Peristiwa bisnis" .-> NO
```

Catatan:

Diagram ini menunjukkan kebutuhan informasi dan ketergantungan bisnis secara konseptual. Diagram tersebut belum menentukan protokol, urutan request, ataupun implementasi teknis komunikasi antar-layanan.

---

## 7. Aturan Interaksi Antar-Layanan

Aturan interaksi direncanakan sebagai berikut:

1. Setiap layanan menyediakan API sesuai tanggung jawabnya.
2. Layanan tidak mengakses tabel internal layanan lain secara langsung.
3. Setiap permintaan antar-layanan harus melalui kontrak komunikasi yang terdokumentasi.
4. Data yang dikirimkan harus menggunakan format yang konsisten.
5. Kesalahan komunikasi harus ditangani dengan mekanisme yang sesuai.
6. Setiap layanan harus melakukan validasi terhadap permintaan yang diterimanya.
7. Informasi identitas pengguna harus diteruskan secara aman.
8. Perubahan data harus dilakukan oleh layanan pemilik data.
9. Operasi yang melibatkan beberapa layanan harus mempertimbangkan kemungkinan kegagalan sebagian proses.
10. Mekanisme asynchronous dapat ditambahkan apabila kebutuhan bisnis membutuhkannya.

---

## 8. Strategi Pembagian Layanan Tahap Awal

Tidak semua kandidat layanan harus langsung dipisahkan menjadi aplikasi backend tersendiri.

Untuk menghindari kompleksitas yang berlebihan, pembagian implementasi awal dapat mempertimbangkan pengelompokan berikut.

| Kelompok Implementasi | Fungsi |
|---|---|
| Identity | Akun, autentikasi, dan hak akses |
| Academic | Mahasiswa, dosen, dan impor data |
| KKN Core | Periode, jenis KKN, dan kepesertaan |
| Placement | Kelompok, lokasi, dan penugasan |
| Activity and Monitoring | Program kerja, kehadiran, logbook, monitoring |
| Reporting and Assessment | Laporan dan penilaian |
| Notification | Notifikasi |

Pengelompokan ini merupakan rekomendasi awal untuk mengurangi beban pengembangan.

Apabila suatu kelompok fungsi nantinya perlu dikembangkan secara independen, layanan tersebut dapat dipisahkan dengan mempertahankan kontrak API dan kepemilikan data yang jelas.

---

## 9. Risiko dan Pertimbangan

| ID | Risiko | Dampak | Mitigasi |
|---|---|---|---|
| SB-001 | Batas layanan tidak jelas | Fungsi saling tumpang tindih | Dokumentasikan tanggung jawab setiap layanan |
| SB-002 | Terlalu banyak layanan | Kompleksitas meningkat | Gabungkan fungsi yang masih berkaitan erat |
| SB-003 | Akses database lintas layanan | Ketergantungan tinggi | Terapkan kepemilikan data |
| SB-004 | Ketergantungan sinkron berlebihan | Kegagalan dapat merambat | Batasi rantai komunikasi dan tangani timeout |
| SB-005 | Perubahan kontrak API | Integrasi terganggu | Terapkan versioning dan dokumentasi API |
| SB-006 | Duplikasi data referensi | Informasi tidak konsisten | Tentukan sumber data utama dan strategi sinkronisasi |
| SB-007 | Pengujian integrasi sulit | Kualitas integrasi menurun | Sediakan pengujian kontrak dan integrasi |

---

## 10. Hal yang Perlu Divalidasi

| ID | Pertanyaan | Tujuan |
|---|---|---|
| SBQ-001 | Apakah monitoring memiliki proses dan aturan tersendiri? | Menentukan pemisahan Monitoring Service |
| SBQ-002 | Apakah notifikasi hanya tersedia di aplikasi atau juga melalui email/WhatsApp? | Menentukan cakupan Notification Service |
| SBQ-003 | Apakah penilaian dilakukan individu atau kelompok? | Menentukan tanggung jawab penilaian |
| SBQ-004 | Apakah laporan memiliki beberapa tahap pemeriksaan? | Menentukan kebutuhan Reporting Service |
| SBQ-005 | Apakah terdapat integrasi dengan sistem akademik? | Menentukan hubungan Academic Data Service |
| SBQ-006 | Berapa besar data yang diproses dalam satu periode KKN? | Mempertimbangkan kapasitas layanan |
| SBQ-007 | Apakah layanan perlu berjalan dan di-deploy secara independen sejak awal? | Menentukan strategi implementasi |

---

## 11. Kesimpulan

Pembagian layanan SIM-KKN UNUSIA dirancang berdasarkan tanggung jawab bisnis, mulai dari pengelolaan identitas, data akademik, kepesertaan, penempatan, aktivitas, monitoring, pelaporan, penilaian, hingga notifikasi.

Setiap layanan memiliki batas tanggung jawab dan kepemilikan data yang jelas untuk mengurangi ketergantungan langsung antar-komponen.

Daftar layanan yang disusun masih bersifat konseptual. Implementasi akhir perlu mempertimbangkan kompleksitas proses bisnis, kemampuan tim, kebutuhan integrasi, dan hasil validasi dengan pihak LPPM UNUSIA.