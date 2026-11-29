# Data Requirements
## Sistem Informasi Manajemen Kuliah Kerja Nyata (SIM-KKN) UNUSIA

| Informasi | Keterangan |
|---|---|
| Nama Dokumen | Data Requirements |
| Nama Sistem | SIM-KKN UNUSIA |
| Versi | 1.0 |
| Status | Draft |
| Tanggal Penyusunan | 27 November 2026 |
| Institusi | Universitas Nahdlatul Ulama Indonesia (UNUSIA) |

---

## 1. Pendahuluan

### 1.1 Tujuan

Dokumen Data Requirements disusun untuk mengidentifikasi kebutuhan data yang akan digunakan dalam Sistem Informasi Manajemen Kuliah Kerja Nyata (SIM-KKN) UNUSIA.

Dokumen ini menjadi dasar dalam proses analisis data, perancangan basis data, integrasi antar-layanan, serta pengelolaan informasi yang dibutuhkan oleh Admin/LPPM, Dosen Pembimbing Lapangan (DPL), dan Mahasiswa.

### 1.2 Ruang Lingkup

Kebutuhan data dalam sistem mencakup:

1. Data pengguna dan hak akses.
2. Data mahasiswa dan dosen.
3. Data periode dan jenis KKN.
4. Data peserta KKN.
5. Data kelompok dan anggota kelompok.
6. Data lokasi penempatan KKN.
7. Data penugasan DPL.
8. Data program kerja.
9. Data kehadiran.
10. Data logbook kegiatan.
11. Data monitoring dan evaluasi.
12. Data laporan KKN.
13. Data penilaian.
14. Data pengumuman dan dokumen.
15. Data notifikasi.
16. Data riwayat aktivitas sistem.

### 1.3 Prinsip Pengelolaan Data

Pengelolaan data SIM-KKN UNUSIA dirancang berdasarkan prinsip berikut:

- **Konsistensi:** Data yang sama harus memiliki identitas dan nilai yang konsisten di seluruh bagian sistem.
- **Integritas:** Hubungan antar-data harus dijaga agar tidak menghasilkan data yang tidak valid.
- **Keamanan:** Data hanya dapat diakses oleh pengguna yang memiliki hak akses.
- **Keterlacakan:** Perubahan data penting harus dapat ditelusuri melalui riwayat aktivitas.
- **Historis:** Data periode KKN sebelumnya tetap dapat disimpan dan diakses sesuai kewenangan.
- **Minimisasi data:** Sistem hanya mengumpulkan data yang benar-benar dibutuhkan untuk operasional KKN.

---

## 2. Klasifikasi Data

Data dalam SIM-KKN UNUSIA dikelompokkan menjadi beberapa kategori.

| Kategori | Deskripsi | Contoh |
|---|---|---|
| Data Master | Data utama yang menjadi referensi sistem | Pengguna, mahasiswa, dosen |
| Data Referensi | Data konfigurasi yang digunakan dalam proses KKN | Periode, jenis KKN, status |
| Data Transaksi | Data yang terbentuk dari aktivitas operasional | Kehadiran, logbook, penilaian |
| Data Dokumen | Berkas pendukung aktivitas KKN | Laporan, foto, dokumen kegiatan |
| Data Sistem | Data yang dihasilkan dari aktivitas aplikasi | Audit log, notifikasi, riwayat impor |

---

## 3. Identifikasi Entitas Data

Bagian ini mengidentifikasi entitas utama yang diperkirakan dibutuhkan oleh sistem. Daftar ini merupakan model konseptual awal dan belum menjadi struktur tabel basis data final.

### 3.1 Data Pengguna dan Hak Akses

**Entitas: User**

Digunakan untuk menyimpan informasi akun pengguna yang dapat mengakses sistem.

Atribut konseptual:

- User ID
- Nama pengguna
- Email
- Password hash
- Status akun
- Waktu pembuatan akun
- Waktu pembaruan akun

**Entitas: Role**

Digunakan untuk menentukan peran dan hak akses pengguna.

Atribut konseptual:

- Role ID
- Nama role
- Deskripsi role

Peran utama yang direncanakan:

- Admin/LPPM
- DPL
- Mahasiswa

Satu pengguna dapat memiliki satu atau lebih peran apabila kebutuhan operasional mengharuskannya. Kebijakan ini perlu dikonfirmasi.

### 3.2 Data Mahasiswa

**Entitas: Student**

Digunakan untuk menyimpan informasi identitas mahasiswa yang menjadi peserta KKN.

Atribut konseptual:

- Student ID
- NIM
- Nama lengkap
- Email
- Nomor telepon
- Fakultas
- Program studi
- Angkatan
- Status mahasiswa

Sumber data: Diimpor oleh Admin/LPPM melalui berkas Excel atau CSV.

Catatan: Mahasiswa tidak melakukan pendaftaran mandiri melalui sistem. Data peserta berasal dari pengelolaan Admin/LPPM.

### 3.3 Data Dosen

**Entitas: Lecturer**

Digunakan untuk menyimpan informasi dosen yang dapat ditugaskan sebagai Dosen Pembimbing Lapangan.

Atribut konseptual:

- Lecturer ID
- NIDN/NIDK atau identitas dosen yang berlaku
- Nama lengkap
- Email
- Nomor telepon
- Program studi
- Status dosen

Sumber data: Dikelola atau diimpor oleh Admin/LPPM.

### 3.4 Data Periode KKN

**Entitas: KKNPeriod**

Digunakan untuk menyimpan informasi pelaksanaan KKN dalam periode tertentu.

Atribut konseptual:

- Period ID
- Nama periode
- Tahun akademik
- Tanggal mulai
- Tanggal selesai
- Status periode
- Deskripsi

Satu periode dapat memiliki banyak peserta, kelompok, lokasi, dan aktivitas KKN.

### 3.5 Data Jenis KKN

**Entitas: KKNType**

Digunakan untuk mengelola berbagai skema atau jenis pelaksanaan KKN.

Atribut konseptual:

- KKN Type ID
- Nama jenis KKN
- Deskripsi
- Status

Jenis KKN dirancang agar dapat dikonfigurasi oleh Admin/LPPM sesuai kebijakan universitas.

### 3.6 Data Peserta KKN

**Entitas: Participant**

Digunakan untuk menghubungkan mahasiswa dengan periode dan jenis KKN tertentu.

Atribut konseptual:

- Participant ID
- Student ID
- Period ID
- KKN Type ID
- Status kepesertaan
- Tanggal penetapan

Entitas ini diperlukan agar riwayat keikutsertaan mahasiswa pada periode KKN yang berbeda tetap dapat disimpan.

### 3.7 Data Kelompok

**Entitas: KKNGroup**

Digunakan untuk menyimpan informasi kelompok peserta KKN.

Atribut konseptual:

- Group ID
- Period ID
- Nama atau nomor kelompok
- Ketua kelompok
- Status kelompok
- Keterangan

**Entitas: GroupMember**

Digunakan untuk menghubungkan peserta dengan kelompok KKN.

Atribut konseptual:

- Group Member ID
- Group ID
- Participant ID
- Status keanggotaan
- Tanggal bergabung

Hubungan ini memungkinkan satu kelompok memiliki banyak anggota dan riwayat keanggotaan dapat dikelola.

### 3.8 Data Lokasi KKN

**Entitas: Location**

Digunakan untuk menyimpan informasi lokasi pelaksanaan KKN.

Atribut konseptual:

- Location ID
- Nama lokasi
- Provinsi
- Kabupaten/Kota
- Kecamatan
- Desa/Kelurahan
- Alamat lengkap
- Koordinat lokasi (opsional)
- Keterangan
- Status lokasi

Informasi lokasi dapat disesuaikan dengan wilayah penempatan yang digunakan oleh LPPM.

### 3.9 Data Penugasan

**Entitas: Assignment**

Digunakan untuk mencatat penempatan kelompok, lokasi, dan DPL dalam periode KKN.

Atribut konseptual:

- Assignment ID
- Group ID
- Location ID
- Lecturer ID
- Period ID
- Tanggal penugasan
- Status penugasan

Aturan jumlah DPL untuk setiap kelompok dan kemungkinan penugasan lebih dari satu DPL masih perlu dikonfirmasi.

### 3.10 Data Program Kerja

**Entitas: WorkProgram**

Digunakan untuk menyimpan rencana program kerja yang disusun oleh kelompok KKN.

Atribut konseptual:

- Work Program ID
- Group ID
- Nama program
- Deskripsi
- Tujuan
- Sasaran
- Waktu pelaksanaan
- Status program
- Tanggal pengajuan

**Entitas: WorkProgramActivity (opsional)**

Dapat digunakan apabila program kerja memiliki beberapa tahapan atau aktivitas pelaksanaan.

Atribut konseptual:

- Activity ID
- Work Program ID
- Nama aktivitas
- Deskripsi
- Jadwal
- Status pelaksanaan

### 3.11 Data Kehadiran

**Entitas: Attendance**

Digunakan untuk mencatat kehadiran peserta KKN.

Atribut konseptual:

- Attendance ID
- Participant ID
- Tanggal kehadiran
- Waktu kehadiran
- Status kehadiran
- Keterangan
- Bukti kehadiran (opsional)

Metode pencatatan kehadiran, seperti QR Code, lokasi GPS, foto, atau input manual, belum ditentukan.

Apabila sistem menggunakan sesi kehadiran yang dijadwalkan, dapat ditambahkan entitas AttendanceSession untuk menyimpan informasi kegiatan atau jadwal kehadiran.

### 3.12 Data Logbook

**Entitas: Logbook**

Digunakan untuk mencatat aktivitas harian atau berkala peserta KKN.

Atribut konseptual:

- Logbook ID
- Participant ID atau Group ID
- Tanggal kegiatan
- Judul kegiatan
- Deskripsi kegiatan
- Hasil kegiatan
- Dokumentasi kegiatan
- Status verifikasi
- Catatan DPL
- Waktu pengiriman

Penentuan apakah logbook dikelola secara individu atau per kelompok masih membutuhkan konfirmasi LPPM.

### 3.13 Data Monitoring

**Entitas: Monitoring**

Digunakan untuk mencatat kegiatan pemantauan dan evaluasi yang dilakukan oleh DPL atau pihak berwenang.

Atribut konseptual:

- Monitoring ID
- Assignment ID
- Tanggal monitoring
- Catatan monitoring
- Hasil evaluasi
- Rekomendasi
- Dokumentasi
- Petugas monitoring

### 3.14 Data Laporan

**Entitas: Report**

Digunakan untuk menyimpan informasi laporan kegiatan KKN.

Atribut konseptual:

- Report ID
- Group ID
- Jenis laporan
- Judul laporan
- Deskripsi
- File laporan
- Tanggal pengumpulan
- Status pemeriksaan
- Catatan pemeriksa

**Entitas: ReportReview (opsional)**

Digunakan untuk menyimpan riwayat pemeriksaan dan revisi laporan.

Atribut konseptual:

- Review ID
- Report ID
- Reviewer ID
- Catatan pemeriksaan
- Status pemeriksaan
- Waktu pemeriksaan

### 3.15 Data Penilaian

**Entitas: Assessment**

Digunakan untuk menyimpan hasil penilaian peserta atau kelompok KKN.

Atribut konseptual:

- Assessment ID
- Participant ID atau Group ID
- Lecturer ID
- Period ID
- Nilai
- Catatan penilaian
- Status finalisasi
- Waktu penilaian

Komponen penilaian, bobot, rentang nilai, dan mekanisme pengesahan nilai harus ditentukan berdasarkan kebijakan resmi universitas.

### 3.16 Data Pengumuman

**Entitas: Announcement**

Digunakan untuk menyimpan informasi atau pengumuman resmi terkait kegiatan KKN.

Atribut konseptual:

- Announcement ID
- Judul
- Isi pengumuman
- Pembuat
- Target penerima
- Tanggal publikasi
- Status publikasi

### 3.17 Data Dokumen

**Entitas: Document**

Digunakan untuk menyimpan metadata dokumen yang diunggah atau dibagikan melalui sistem.

Atribut konseptual:

- Document ID
- Nama dokumen
- Jenis dokumen
- Lokasi penyimpanan file
- Ukuran file
- Format file
- Pengunggah
- Waktu unggah
- Keterangan

### 3.18 Data Notifikasi

**Entitas: Notification**

Digunakan untuk menyimpan informasi notifikasi yang ditujukan kepada pengguna.

Atribut konseptual:

- Notification ID
- User ID
- Judul notifikasi
- Isi notifikasi
- Jenis notifikasi
- Status dibaca
- Waktu pembuatan

### 3.19 Data Riwayat Impor

**Entitas: ImportBatch**

Digunakan untuk mencatat proses impor data mahasiswa dan dosen dari Excel atau CSV.

Atribut konseptual:

- Import Batch ID
- Nama file
- Jenis data
- Pengunggah
- Waktu impor
- Jumlah data diproses
- Jumlah data berhasil
- Jumlah data gagal
- Status impor

**Entitas: ImportError**

Digunakan untuk menyimpan detail kesalahan pada setiap baris data yang gagal diimpor.

Atribut konseptual:

- Import Error ID
- Import Batch ID
- Nomor baris
- Kolom bermasalah
- Nilai yang bermasalah
- Deskripsi kesalahan

### 3.20 Data Audit

**Entitas: AuditLog**

Digunakan untuk mencatat aktivitas penting pengguna di dalam sistem.

Atribut konseptual:

- Audit Log ID
- User ID
- Jenis aktivitas
- Modul terkait
- Identitas data terkait
- Waktu aktivitas
- Informasi perubahan yang relevan
- Alamat IP atau informasi teknis lain yang diperlukan

Audit log tidak boleh digunakan untuk menyimpan password atau informasi autentikasi rahasia.

---

## 4. Hubungan Antar-Entitas

Hubungan konseptual antar-entitas direncanakan sebagai berikut:

1. User memiliki satu atau lebih Role sesuai kebijakan hak akses.
2. Student dapat memiliki akun User.
3. Lecturer dapat memiliki akun User.
4. KKNPeriod memiliki banyak Participant.
5. KKNType dapat digunakan oleh banyak Participant.
6. Student dapat memiliki riwayat Participant pada periode KKN yang berbeda.
7. Participant dapat menjadi anggota Group melalui GroupMember.
8. KKNGroup dapat memiliki banyak GroupMember.
9. KKNGroup dapat memiliki penugasan Assignment.
10. Assignment menghubungkan Group, Location, Lecturer, dan KKNPeriod.
11. KKNGroup dapat memiliki banyak WorkProgram.
12. Participant dapat memiliki banyak Attendance.
13. Participant atau Group dapat memiliki banyak Logbook, bergantung pada kebijakan pencatatan.
14. Assignment dapat memiliki banyak Monitoring.
15. Group dapat mengumpulkan banyak Report.
16. Participant atau Group dapat memiliki data Assessment sesuai kebijakan penilaian.
17. User dapat menerima banyak Notification.
18. User dapat memiliki banyak AuditLog.
19. ImportBatch dapat memiliki banyak ImportError.

Hubungan tersebut merupakan rancangan awal dan dapat berubah setelah proses validasi kebutuhan.

---

## 5. Sumber Data dan Pengelolaan

| Data | Sumber Data | Pengelola Utama |
|---|---|---|
| Data mahasiswa | Excel/CSV atau sumber resmi kampus | Admin/LPPM |
| Data dosen | Excel/CSV atau sumber resmi kampus | Admin/LPPM |
| Data pengguna | Pengelolaan akun sistem | Admin |
| Data periode KKN | Kebijakan pelaksanaan KKN | Admin/LPPM |
| Jenis KKN | Kebijakan LPPM | Admin/LPPM |
| Data peserta | Hasil penetapan peserta | Admin/LPPM |
| Data kelompok | Pengelolaan kelompok KKN | Admin/LPPM |
| Data lokasi | Informasi lokasi penempatan | Admin/LPPM |
| Data penugasan DPL | Penetapan pembimbing | Admin/LPPM |
| Program kerja | Pengajuan kelompok | Mahasiswa |
| Kehadiran | Aktivitas peserta | Mahasiswa/DPL |
| Logbook | Aktivitas peserta | Mahasiswa |
| Monitoring | Kegiatan pembimbingan | DPL |
| Laporan | Hasil kegiatan KKN | Mahasiswa |
| Penilaian | Hasil evaluasi KKN | DPL |
| Pengumuman | Informasi resmi KKN | Admin/LPPM |
| Audit log | Aktivitas aplikasi | Sistem |

---

## 6. Ketentuan Pengelolaan Data

### 6.1 Identitas Data

Setiap entitas utama harus memiliki identitas unik atau primary identifier.

Identitas mahasiswa menggunakan NIM sebagai atribut bisnis yang harus unik, sedangkan identitas internal sistem dapat menggunakan ID tersendiri.

Identitas dosen dapat menggunakan NIDN/NIDK atau identitas resmi lain yang tersedia.

### 6.2 Waktu Pembuatan dan Pembaruan

Data yang memerlukan pelacakan perubahan sebaiknya memiliki atribut:

- created_at
- updated_at

Untuk data yang memerlukan informasi penghapusan logis, dapat digunakan atribut deleted_at atau mekanisme status aktif/nonaktif.

### 6.3 Data Historis

Data KKN dari periode sebelumnya harus tetap dapat diakses sesuai kewenangan.

Penghapusan data peserta, kelompok, penugasan, penilaian, dan laporan tidak boleh menyebabkan hilangnya riwayat kegiatan KKN yang telah selesai.

### 6.4 Integritas Data

Sistem harus menerapkan aturan integritas, antara lain:

- NIM tidak boleh terduplikasi.
- Identitas dosen harus dapat dibedakan secara konsisten.
- Peserta harus terhubung dengan periode KKN yang valid.
- Anggota kelompok harus berasal dari peserta yang telah ditetapkan.
- Penugasan DPL harus mengacu pada dosen yang valid.
- Penilaian harus mengacu pada peserta atau kelompok yang benar.
- Data transaksi tidak boleh kehilangan referensi terhadap data induknya.

### 6.5 Pengelolaan File

File seperti foto kegiatan, dokumen laporan, dan bukti pendukung disimpan pada media penyimpanan file terpisah dari basis data utama.

PostgreSQL menyimpan metadata file, seperti:

- Nama file.
- Jenis file.
- Ukuran file.
- Lokasi atau storage key.
- Pemilik file.
- Waktu unggah.

File harus memiliki pembatasan format dan ukuran serta diperiksa sebelum digunakan oleh sistem.

### 6.6 Pengelolaan Impor Excel/CSV

Sistem harus mendukung proses impor data dengan ketentuan:

1. Admin/LPPM mengunggah file.
2. Sistem memeriksa format dan struktur kolom.
3. Sistem memvalidasi data wajib.
4. Sistem memeriksa kemungkinan duplikasi.
5. Sistem menampilkan ringkasan data sebelum atau sesudah proses impor sesuai rancangan antarmuka.
6. Sistem mencatat jumlah data berhasil dan gagal.
7. Sistem menyediakan informasi kesalahan agar dapat diperbaiki.
8. Sistem mencatat riwayat impor.

Strategi pembaruan data yang sudah ada, seperti melewati data duplikat atau memperbarui data berdasarkan NIM, harus ditentukan secara eksplisit sebelum implementasi.

---

## 7. Keamanan dan Hak Akses Data

Pengelolaan data harus menerapkan pembatasan berdasarkan peran pengguna.

| Jenis Data | Admin/LPPM | DPL | Mahasiswa |
|---|---|---|---|
| Data pengguna | Kelola | Data akun sendiri | Data akun sendiri |
| Data mahasiswa | Kelola | Sesuai penugasan | Data sendiri |
| Data dosen | Kelola | Data sendiri | Informasi terbatas |
| Periode dan jenis KKN | Kelola | Lihat | Lihat |
| Kelompok | Kelola | Kelompok bimbingan | Kelompok sendiri |
| Lokasi | Kelola | Lokasi bimbingan | Lokasi sendiri |
| Program kerja | Lihat/Kelola | Tinjau | Kelompok sendiri |
| Kehadiran | Lihat/Kelola | Pantau | Catat data sendiri |
| Logbook | Lihat/Kelola sesuai kewenangan | Tinjau | Kelola data sendiri |
| Monitoring | Lihat/Kelola | Kelola penugasan sendiri | Lihat informasi yang relevan |
| Laporan | Lihat/Kelola | Tinjau | Kelompok sendiri |
| Penilaian | Kelola sesuai kewenangan | Input nilai | Lihat nilai sendiri jika dipublikasikan |
| Pengumuman | Kelola | Lihat | Lihat |
| Audit log | Akses terbatas | Tidak tersedia secara umum | Tidak tersedia |

Hak akses tersebut merupakan usulan awal. Kewenangan final harus disesuaikan dengan struktur organisasi dan kebijakan LPPM.

---

## 8. Kebutuhan Penyimpanan dan Retensi

Sistem harus mempertimbangkan:

1. Penyimpanan data aktif dan historis berdasarkan periode KKN.
2. Pencadangan basis data secara berkala.
3. Pemulihan data apabila terjadi kegagalan sistem.
4. Pengamanan file dan dokumen yang diunggah.
5. Pembatasan akses terhadap data pribadi.
6. Kebijakan retensi dan penghapusan data sesuai ketentuan universitas.

Durasi penyimpanan data belum ditetapkan dan harus dikonfirmasi kepada pihak universitas.

---

## 9. Asumsi dan Hal yang Perlu Divalidasi

### 9.1 Asumsi Sementara

1. Data mahasiswa dan dosen tersedia dalam format Excel atau CSV.
2. Admin/LPPM bertanggung jawab mengelola data peserta.
3. Mahasiswa tidak melakukan pendaftaran mandiri.
4. Sistem mendukung lebih dari satu periode KKN.
5. Sistem mendukung berbagai jenis atau skema KKN.
6. Setiap kelompok memiliki lokasi penempatan.
7. Setiap kelompok memiliki DPL yang ditetapkan oleh LPPM.
8. Aktivitas KKN dapat didokumentasikan melalui logbook dan laporan.
9. Data historis tetap disimpan setelah periode KKN selesai.

### 9.2 Pertanyaan Terbuka

| ID | Pertanyaan | Alasan |
|---|---|---|
| DQ-001 | Kolom apa saja yang tersedia pada data mahasiswa resmi kampus? | Menentukan format impor |
| DQ-002 | Apakah data dosen tersedia dalam format yang dapat diimpor? | Menentukan pengelolaan dosen |
| DQ-003 | Apakah mahasiswa dapat mengikuti KKN lebih dari satu kali? | Menentukan aturan kepesertaan |
| DQ-004 | Berapa jumlah anggota dalam satu kelompok? | Menentukan aturan kelompok |
| DQ-005 | Apakah satu kelompok hanya memiliki satu DPL? | Menentukan hubungan penugasan |
| DQ-006 | Apakah lokasi KKN memiliki struktur wilayah tertentu? | Menentukan atribut lokasi |
| DQ-007 | Apakah kehadiran dicatat individu atau kelompok? | Menentukan struktur data kehadiran |
| DQ-008 | Apakah logbook dibuat individu atau per kelompok? | Menentukan kepemilikan logbook |
| DQ-009 | Apa saja jenis laporan yang wajib dikumpulkan? | Menentukan kategori laporan |
| DQ-010 | Bagaimana komponen dan bobot penilaian KKN? | Menentukan struktur penilaian |
| DQ-011 | Apakah foto dan dokumen memiliki batas ukuran tertentu? | Menentukan kebutuhan penyimpanan |
| DQ-012 | Berapa lama data KKN harus disimpan? | Menentukan retensi data |
| DQ-013 | Apakah terdapat integrasi dengan sistem akademik kampus? | Menentukan sumber data |
| DQ-014 | Apakah terdapat data keuangan kelompok yang harus dikelola? | Menentukan kebutuhan tambahan |

---

## 10. Kesimpulan

Kebutuhan data SIM-KKN UNUSIA mencakup data master, data referensi, data transaksi, dokumen, dan data sistem.

Entitas yang telah diidentifikasi menjadi dasar awal dalam penyusunan model data konseptual dan perancangan ERD.

Namun, struktur data final belum dapat ditetapkan sebelum dilakukan validasi terhadap alur kerja, format data, kebijakan penilaian, serta kebutuhan operasional LPPM UNUSIA.

Dokumen ini akan diperbarui berdasarkan hasil wawancara dan analisis lebih lanjut.  