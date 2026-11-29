# Deskripsi Proyek
## Sistem Informasi Manajemen Kuliah Kerja Nyata (SIM-KKN) UNUSIA

### 1. Informasi Proyek

| Komponen | Keterangan |
|---|---|
| Nama Sistem | Sistem Informasi Manajemen Kuliah Kerja Nyata (SIM-KKN) UNUSIA |
| Institusi | Universitas Nahdlatul Ulama Indonesia (UNUSIA) |
| Jenis Sistem | Sistem Informasi Berbasis Web |
| Tujuan Utama | Mendukung pengelolaan dan pelaksanaan kegiatan Kuliah Kerja Nyata (KKN) |
| Pengguna Utama | Admin/LPPM, Dosen Pembimbing Lapangan (DPL), dan Mahasiswa |
| Frontend | Next.js |
| Backend | Node.js |
| Arsitektur | Microservices |
| Database | PostgreSQL |
| Lingkungan Pengembangan Awal | Localhost |

### 2. Latar Belakang

Kuliah Kerja Nyata (KKN) merupakan salah satu bentuk kegiatan pengabdian kepada masyarakat yang melibatkan mahasiswa dalam penerapan ilmu pengetahuan dan keterampilan secara langsung di lingkungan masyarakat.

Pelaksanaan KKN membutuhkan pengelolaan berbagai informasi dan aktivitas, mulai dari pengelolaan periode kegiatan, pendataan peserta, pembentukan kelompok, penentuan lokasi, penugasan Dosen Pembimbing Lapangan (DPL), hingga pemantauan kegiatan dan pengumpulan laporan.

Proses pengelolaan tersebut melibatkan beberapa pihak dengan kebutuhan dan tanggung jawab yang berbeda. Oleh karena itu, diperlukan sebuah sistem informasi yang dapat membantu mengintegrasikan pengelolaan data dan aktivitas KKN dalam satu platform.

SIM-KKN UNUSIA dirancang sebagai sistem informasi berbasis web yang mendukung pengelolaan administrasi dan pelaksanaan kegiatan KKN secara terstruktur, terpusat, dan terdokumentasi.

Sistem ini diharapkan dapat membantu pihak pengelola KKN dalam mengelola data peserta dan kegiatan, membantu DPL dalam melakukan pembimbingan dan pemantauan, serta memberikan fasilitas kepada mahasiswa untuk menjalankan dan melaporkan aktivitas KKN.

### 3. Deskripsi Sistem

SIM-KKN UNUSIA merupakan sistem informasi manajemen berbasis web yang dirancang untuk mendukung seluruh tahapan utama pengelolaan kegiatan KKN di lingkungan Universitas Nahdlatul Ulama Indonesia.

Sistem dirancang untuk mendukung berbagai jenis atau skema KKN melalui pengaturan periode dan jenis kegiatan yang dapat dikelola oleh Admin/LPPM.

Secara umum, sistem menyediakan tiga kelompok hak akses utama:

1. **Admin/LPPM**
   - Mengelola periode dan jenis KKN.
   - Mengimpor dan mengelola data peserta.
   - Mengelola kelompok dan anggota.
   - Mengelola lokasi penempatan.
   - Menentukan DPL dan pembagian tugas.
   - Memantau keseluruhan pelaksanaan KKN.
   - Mengelola laporan dan rekapitulasi kegiatan.

2. **Dosen Pembimbing Lapangan (DPL)**
   - Melihat kelompok dan mahasiswa yang dibimbing.
   - Memantau aktivitas mahasiswa.
   - Memeriksa kehadiran dan logbook.
   - Memberikan catatan atau evaluasi.
   - Memeriksa laporan akhir.
   - Memberikan penilaian sesuai ketentuan yang ditetapkan.

3. **Mahasiswa**
   - Melihat informasi periode dan penempatan KKN.
   - Melihat kelompok dan informasi DPL.
   - Mengakses pengumuman dan dokumen kegiatan.
   - Mengisi kehadiran dan logbook.
   - Mengelola serta melaporkan program kerja.
   - Mengunggah laporan kegiatan dan laporan akhir.

Pendataan peserta dilakukan oleh Admin/LPPM melalui proses impor data menggunakan file Excel atau CSV. Sistem tidak menyediakan fitur pendaftaran mandiri mahasiswa dalam ruang lingkup awal pengembangan.

### 4. Tujuan Pengembangan

Pengembangan SIM-KKN UNUSIA memiliki tujuan sebagai berikut:

1. Menyediakan platform terpusat untuk pengelolaan administrasi kegiatan KKN.
2. Mempermudah pengelolaan data mahasiswa, dosen, kelompok, lokasi, dan penugasan DPL.
3. Mendukung dokumentasi aktivitas KKN melalui fitur kehadiran, logbook, program kerja, dan laporan.
4. Mempermudah DPL dalam melakukan pembimbingan dan pemantauan mahasiswa.
5. Mendukung proses evaluasi dan penilaian kegiatan KKN.
6. Mengurangi ketergantungan pada pengelolaan data yang tersebar di berbagai dokumen.
7. Menyediakan informasi dan rekapitulasi kegiatan yang lebih terstruktur.
8. Membangun sistem dengan arsitektur modular agar pengembangan dan pemeliharaan dapat dilakukan secara bertahap.

### 5. Ruang Lingkup Umum Sistem

Ruang lingkup umum pengembangan sistem meliputi:

- Pengelolaan akun dan hak akses pengguna.
- Pengelolaan periode dan jenis KKN.
- Pengelolaan data mahasiswa dan dosen.
- Impor data peserta melalui Excel atau CSV.
- Pengelolaan kelompok dan anggota KKN.
- Pengelolaan lokasi penempatan.
- Penugasan DPL.
- Pengelolaan program kerja.
- Pengelolaan kehadiran dan logbook.
- Pemantauan dan evaluasi kegiatan.
- Pengumpulan laporan kegiatan.
- Pengelolaan penilaian.
- Pengumuman dan distribusi dokumen.
- Dashboard dan rekapitulasi data.
- Pengarsipan data kegiatan KKN.

Rincian kebutuhan setiap fitur akan dijelaskan lebih lanjut pada dokumen kebutuhan fungsional dan analisis sistem.

### 6. Pendekatan Pengembangan

Sistem direncanakan menggunakan pendekatan arsitektur Microservices. Pendekatan ini memungkinkan fungsi-fungsi utama sistem dikelompokkan ke dalam layanan yang memiliki tanggung jawab masing-masing.

Teknologi yang direncanakan meliputi:

- **Frontend:** Next.js.
- **Backend:** Node.js.
- **Database:** PostgreSQL.
- **Arsitektur:** Microservices.
- **Komunikasi layanan:** REST API sebagai pendekatan awal.

Pemilihan framework backend, pembagian layanan final, mekanisme komunikasi antarlayanan, dan strategi deployment akan ditetapkan setelah analisis kebutuhan dan batas tanggung jawab setiap layanan selesai dilakukan.

### 7. Status dan Batasan Informasi

Dokumen ini merupakan deskripsi awal proyek yang disusun berdasarkan kebutuhan dan ruang lingkup pengembangan yang telah diidentifikasi.

Beberapa aspek proses operasional KKN di lingkungan UNUSIA masih memerlukan validasi lebih lanjut dengan pihak LPPM. Oleh karena itu, alur bisnis, kebijakan penilaian, format dokumen, serta ketentuan pelaksanaan KKN yang belum dikonfirmasi tidak dianggap sebagai kebijakan resmi universitas.

Dokumen ini akan diperbarui berdasarkan hasil wawancara, observasi, dan validasi kebutuhan bersama pihak terkait.