# Ruang Lingkup Proyek
## Sistem Informasi Manajemen Kuliah Kerja Nyata (SIM-KKN) UNUSIA

### 1. Pendahuluan

Dokumen ini menjelaskan ruang lingkup pengembangan Sistem Informasi Manajemen Kuliah Kerja Nyata (SIM-KKN) UNUSIA. Ruang lingkup digunakan sebagai batasan dan pedoman dalam menentukan fitur, fungsi, serta proses yang akan dikembangkan oleh tim.

Sistem dirancang untuk mendukung pengelolaan berbagai jenis atau skema KKN di lingkungan Universitas Nahdlatul Ulama Indonesia melalui konfigurasi periode dan jenis kegiatan.

Pengembangan dilakukan secara bertahap dengan memperhatikan kebutuhan pengguna, prioritas fitur, serta hasil validasi bersama pihak terkait.

### 2. Ruang Lingkup Sistem (In Scope)

Fitur dan fungsi yang termasuk dalam ruang lingkup awal pengembangan adalah sebagai berikut.

#### 2.1 Manajemen Pengguna dan Autentikasi

- Login dan logout pengguna.
- Pengelolaan akun Admin/LPPM, DPL, dan Mahasiswa.
- Pengaturan hak akses berdasarkan peran pengguna.
- Pengelolaan informasi profil pengguna.
- Pengelolaan status akun pengguna.

#### 2.2 Manajemen Periode dan Jenis KKN

- Membuat dan mengelola periode KKN.
- Menentukan jenis atau skema KKN.
- Mengatur informasi dan status pelaksanaan periode.
- Mengelola konfigurasi dasar setiap periode KKN.

#### 2.3 Manajemen Data Akademik dan Peserta

- Mengelola data mahasiswa dan dosen.
- Mengimpor data mahasiswa dan dosen melalui Excel atau CSV.
- Melakukan validasi data sebelum proses penyimpanan.
- Menampilkan pratinjau data hasil impor.
- Menampilkan informasi kesalahan apabila terdapat data yang tidak valid.
- Mendeteksi kemungkinan data duplikat.
- Mengelola data peserta yang mengikuti periode KKN.

Pendataan peserta dilakukan oleh Admin/LPPM. Sistem tidak menyediakan mekanisme pendaftaran mandiri mahasiswa.

#### 2.4 Manajemen Kelompok KKN

- Membuat kelompok KKN.
- Mengatur anggota setiap kelompok.
- Menentukan ketua kelompok.
- Melihat daftar anggota kelompok.
- Mengelola perubahan anggota kelompok sesuai kewenangan.

#### 2.5 Manajemen Lokasi dan Penempatan

- Mengelola data lokasi KKN.
- Mengelola informasi wilayah atau mitra lokasi.
- Menghubungkan kelompok dengan lokasi penempatan.
- Menampilkan informasi lokasi kelompok.

#### 2.6 Manajemen Dosen Pembimbing Lapangan

- Mengelola data DPL.
- Menugaskan DPL kepada kelompok KKN.
- Melihat daftar kelompok yang dibimbing oleh DPL.
- Mengelola perubahan penugasan sesuai kewenangan.

#### 2.7 Manajemen Program Kerja

- Mahasiswa mengelola usulan program kerja kelompok.
- Mahasiswa mengisi deskripsi dan tujuan program kerja.
- Mahasiswa mencatat status pelaksanaan program kerja.
- DPL memeriksa dan memberikan catatan terhadap program kerja.
- Menyimpan dokumentasi pelaksanaan program kerja.

#### 2.8 Manajemen Kehadiran

- Mahasiswa mengisi data kehadiran kegiatan KKN.
- Menyimpan waktu dan informasi kehadiran.
- Menampilkan riwayat kehadiran mahasiswa.
- DPL memeriksa informasi kehadiran mahasiswa bimbingan.

Mekanisme validasi kehadiran, seperti penggunaan QR Code, GPS, atau dokumentasi foto, masih memerlukan pembahasan lebih lanjut.

#### 2.9 Manajemen Logbook

- Mahasiswa mengisi catatan aktivitas harian.
- Mahasiswa menambahkan deskripsi kegiatan.
- Mahasiswa mengunggah dokumentasi pendukung.
- DPL melihat dan memeriksa logbook mahasiswa.
- DPL memberikan catatan atau umpan balik terhadap aktivitas mahasiswa.

#### 2.10 Monitoring dan Evaluasi

- DPL memantau perkembangan kegiatan mahasiswa.
- DPL melihat perkembangan program kerja.
- DPL memeriksa kehadiran dan logbook.
- DPL memberikan catatan pembimbingan.
- Sistem menyediakan informasi perkembangan kegiatan KKN.

#### 2.11 Manajemen Laporan

- Mahasiswa mengunggah laporan kegiatan.
- Mahasiswa mengunggah laporan akhir sesuai ketentuan.
- DPL memeriksa laporan mahasiswa atau kelompok.
- DPL memberikan catatan perbaikan.
- Sistem menyimpan riwayat pengumpulan laporan.

#### 2.12 Manajemen Penilaian

- DPL memasukkan hasil penilaian mahasiswa.
- Sistem mendukung pengelolaan komponen penilaian.
- Sistem menyimpan hasil evaluasi.
- Admin/LPPM dapat melihat rekapitulasi penilaian.

Bobot, komponen, mekanisme pengesahan, dan ketentuan nilai akhir perlu disesuaikan dengan kebijakan resmi UNUSIA.

#### 2.13 Pengumuman dan Dokumen

- Admin/LPPM mengelola pengumuman KKN.
- Pengguna melihat pengumuman sesuai hak akses.
- Admin/LPPM mengunggah dokumen pendukung.
- Pengguna mengakses dokumen sesuai kewenangannya.

#### 2.14 Dashboard dan Rekapitulasi

- Dashboard Admin/LPPM.
- Dashboard DPL.
- Dashboard Mahasiswa.
- Rekapitulasi jumlah peserta dan kelompok.
- Rekapitulasi penempatan dan penugasan DPL.
- Rekapitulasi aktivitas dan laporan.
- Ekspor data atau laporan sesuai kebutuhan.

#### 2.15 Pengarsipan Data

- Menyimpan data periode KKN yang telah selesai.
- Menampilkan riwayat pelaksanaan KKN.
- Menyediakan akses terhadap data historis sesuai hak akses.

### 3. Di Luar Ruang Lingkup Sistem (Out of Scope)

Fungsi berikut tidak termasuk dalam ruang lingkup awal pengembangan:

1. **Pendaftaran Mandiri Mahasiswa**

   Mahasiswa tidak melakukan pendaftaran KKN secara mandiri melalui sistem. Data peserta disediakan dan diimpor oleh Admin/LPPM.

2. **Seleksi dan Penerimaan Peserta**

   Sistem tidak menangani proses seleksi, penerimaan, atau penolakan calon peserta KKN.

3. **Pengelolaan Pembayaran KKN**

   Sistem tidak menangani pembayaran biaya KKN, tagihan, maupun transaksi keuangan universitas.

4. **Integrasi SIAKAD**

   Integrasi langsung dengan Sistem Informasi Akademik (SIAKAD) belum termasuk dalam pengembangan awal.

5. **Aplikasi Mobile Native**

   Pengembangan aplikasi Android atau iOS native tidak termasuk dalam ruang lingkup awal. Akses mahasiswa dan pengguna lainnya dilakukan melalui aplikasi web responsif.

6. **Pengelolaan Keuangan Universitas**

   Sistem tidak menggantikan aplikasi keuangan atau sistem akuntansi resmi universitas.

7. **Pengelolaan Seluruh Administrasi Akademik**

   Sistem hanya berfokus pada kebutuhan pengelolaan kegiatan KKN dan tidak dimaksudkan untuk menggantikan sistem akademik universitas secara keseluruhan.

### 4. Aktor dan Batasan Kewenangan

| Aktor | Tanggung Jawab Utama |
|---|---|
| Admin/LPPM | Mengelola konfigurasi KKN, data peserta, kelompok, lokasi, DPL, pengumuman, serta rekapitulasi. |
| DPL | Membimbing, memantau, memeriksa aktivitas, dan mengevaluasi mahasiswa bimbingan. |
| Mahasiswa | Melaksanakan aktivitas KKN, mengisi kehadiran dan logbook, serta mengumpulkan laporan. |

Rincian hak akses setiap aktor akan dijelaskan lebih lanjut dalam dokumen kebutuhan pengguna dan kebutuhan fungsional.

### 5. Batasan Teknis

Pengembangan sistem memiliki batasan teknis awal sebagai berikut:

| Komponen | Keputusan Awal |
|---|---|
| Platform | Web Application |
| Frontend | Next.js |
| Backend | Node.js |
| Arsitektur | Microservices |
| Database | PostgreSQL |
| Komunikasi API | REST API |
| Pengembangan Awal | Localhost |
| Framework Backend | Belum ditentukan |
| Message Broker | Belum ditentukan |
| Deployment Produksi | Belum ditentukan |

Pemilihan teknologi tambahan dan detail implementasi akan ditentukan setelah analisis kebutuhan dan desain arsitektur dilakukan.

### 6. Prioritas Pengembangan

Pengembangan sistem direncanakan secara bertahap berdasarkan prioritas berikut.

#### 6.1 Prioritas Utama (MVP)

1. Autentikasi dan hak akses pengguna.
2. Pengelolaan periode dan jenis KKN.
3. Impor dan pengelolaan data peserta.
4. Pengelolaan kelompok dan anggota.
5. Pengelolaan lokasi penempatan.
6. Penugasan DPL.
7. Pengisian kehadiran dan logbook.
8. Monitoring oleh DPL.
9. Pengumpulan laporan.
10. Pengelolaan penilaian dan rekapitulasi.

#### 6.2 Pengembangan Lanjutan

- Pengumuman dan notifikasi.
- Pengelolaan dokumen otomatis.
- Pengarsipan lanjutan.
- Audit aktivitas pengguna.
- Integrasi dengan sistem akademik.
- Dashboard analitik.
- Pengembangan mekanisme validasi kehadiran yang lebih lanjut.

Prioritas tersebut merupakan usulan awal tim dan dapat berubah setelah kebutuhan operasional divalidasi.

### 7. Asumsi dan Hal yang Memerlukan Validasi

Beberapa hal berikut masih menjadi asumsi dan perlu dikonfirmasi kepada pihak LPPM:

1. Apakah seluruh jenis KKN menggunakan alur administrasi yang sama?
2. Apakah pembagian kelompok dilakukan sepenuhnya oleh Admin/LPPM?
3. Apakah mahasiswa dapat mengajukan perubahan anggota kelompok?
4. Apakah satu kelompok dapat memiliki lebih dari satu DPL?
5. Apakah lokasi KKN harus terhubung dengan data mitra atau desa?
6. Apakah kehadiran wajib menggunakan validasi lokasi?
7. Apakah logbook diperiksa setiap hari atau berdasarkan periode tertentu?
8. Apakah laporan akhir dikumpulkan secara individu, kelompok, atau keduanya?
9. Bagaimana komponen dan bobot penilaian mahasiswa?
10. Apakah diperlukan integrasi dengan SIAKAD atau sistem kampus lainnya?

### 8. Pengendalian Perubahan Ruang Lingkup

Setiap penambahan, pengurangan, atau perubahan fitur harus mempertimbangkan:

- Kesesuaian dengan tujuan utama proyek.
- Kebutuhan pengguna dan pihak terkait.
- Dampak terhadap proses bisnis.
- Dampak terhadap desain arsitektur dan basis data.
- Waktu dan sumber daya pengembangan.
- Prioritas implementasi.

Perubahan ruang lingkup perlu didokumentasikan dan disepakati oleh tim sebelum diterapkan dalam pengembangan sistem.

### 9. Status Dokumen

Dokumen ini merupakan ruang lingkup awal pengembangan SIM-KKN UNUSIA. Batasan dan prioritas yang tercantum akan ditinjau kembali berdasarkan hasil analisis kebutuhan, wawancara, dan validasi bersama pihak LPPM.