# Business Rules
## Sistem Informasi Manajemen Kuliah Kerja Nyata (SIM-KKN) UNUSIA

| Informasi | Keterangan |
|---|---|
| Nama Dokumen | Business Rules |
| Nama Sistem | SIM-KKN UNUSIA |
| Versi | 1.0 - Draft |
| Status | Draft |
| Tanggal | 27 November 2026 |
| Penyusun | Tim Pengembang |

---

## 1. Pendahuluan

### 1.1 Tujuan

Dokumen Business Rules menjelaskan aturan bisnis yang menjadi dasar operasional Sistem Informasi Manajemen Kuliah Kerja Nyata (SIM-KKN) Universitas Nahdlatul Ulama Indonesia (UNUSIA).

Aturan bisnis digunakan untuk memastikan bahwa setiap proses dalam sistem berjalan secara konsisten, terstruktur, dan sesuai dengan kewenangan pengguna.

Dokumen ini juga menjadi acuan dalam menentukan validasi data, pembatasan akses, alur persetujuan, serta ketentuan pengelolaan kegiatan KKN.

### 1.2 Ruang Lingkup

Aturan bisnis mencakup:
- Pengelolaan pengguna dan hak akses.
- Pengelolaan periode dan jenis KKN.
- Pengelolaan data mahasiswa dan dosen.
- Pengelolaan peserta KKN.
- Pembentukan kelompok.
- Penempatan lokasi dan penetapan DPL.
- Pengelolaan program kerja.
- Kehadiran dan logbook.
- Monitoring kegiatan.
- Pengumpulan laporan.
- Penilaian dan evaluasi.
- Pengarsipan data kegiatan.

### 1.3 Keterangan Status Aturan

Setiap aturan memiliki status sebagai berikut:

| Status | Keterangan |
|---|---|
| Dasar Rancangan | Telah sesuai dengan keputusan awal proyek atau batasan ruang lingkup yang disepakati. |
| Usulan | Rekomendasi aturan yang perlu dipertimbangkan dan disetujui pihak terkait. |
| Perlu Validasi | Belum memiliki dasar kebijakan yang cukup dan harus dikonfirmasi kepada LPPM. |

---

## 2. Aturan Pengguna dan Hak Akses

| ID | Aturan Bisnis | Status |
|---|---|---|
| BR-001 | Sistem memiliki tiga peran utama, yaitu Admin/LPPM, DPL, dan Mahasiswa. | Dasar Rancangan |
| BR-002 | Setiap pengguna harus memiliki akun untuk mengakses sistem. | Dasar Rancangan |
| BR-003 | Hak akses pengguna ditentukan berdasarkan peran atau Role-Based Access Control (RBAC). | Dasar Rancangan |
| BR-004 | Admin/LPPM memiliki kewenangan pengelolaan utama terhadap data dan proses penyelenggaraan KKN. | Dasar Rancangan |
| BR-005 | DPL hanya dapat mengakses data kelompok dan mahasiswa yang menjadi tanggung jawab pembimbingannya, kecuali diberikan kewenangan tambahan. | Usulan |
| BR-006 | Mahasiswa hanya dapat mengakses data dan aktivitas yang berkaitan dengan kepesertaannya. | Dasar Rancangan |
| BR-007 | Pengguna tidak diperbolehkan mengakses atau mengubah data di luar kewenangan yang diberikan. | Dasar Rancangan |
| BR-008 | Pembuatan, perubahan, penonaktifan, dan pengaturan akun dilakukan melalui mekanisme administrasi yang ditetapkan. | Usulan |

---

## 3. Aturan Periode dan Jenis KKN

| ID | Aturan Bisnis | Status |
|---|---|---|
| BR-009 | Setiap pelaksanaan KKN harus terhubung dengan periode KKN yang telah dibuat oleh Admin/LPPM. | Dasar Rancangan |
| BR-010 | Setiap periode KKN memiliki informasi identitas, waktu pelaksanaan, dan status periode. | Usulan |
| BR-011 | Sistem dapat mengelola lebih dari satu jenis atau skema KKN. | Dasar Rancangan |
| BR-012 | Setiap jenis KKN dapat memiliki konfigurasi kegiatan, dokumen, dan ketentuan yang berbeda sesuai kebijakan pengelola. | Usulan |
| BR-013 | Perubahan informasi periode yang sudah berjalan harus dilakukan oleh pengguna yang memiliki kewenangan. | Usulan |
| BR-014 | Periode KKN yang telah selesai dapat diarsipkan tanpa menghilangkan riwayat kegiatan dan data peserta. | Usulan |
| BR-015 | Peserta, kelompok, dan aktivitas harus memiliki keterkaitan dengan periode KKN yang sesuai. | Usulan |

---

## 4. Aturan Data Mahasiswa dan Dosen

| ID | Aturan Bisnis | Status |
|---|---|---|
| BR-016 | Data awal mahasiswa dan dosen diperoleh melalui pengelolaan data oleh Admin/LPPM. | Dasar Rancangan |
| BR-017 | Admin/LPPM dapat memasukkan data peserta melalui mekanisme impor file Excel atau CSV. | Dasar Rancangan |
| BR-018 | Sistem harus melakukan validasi struktur dan isi file sebelum data diimpor. | Dasar Rancangan |
| BR-019 | Data yang tidak memenuhi ketentuan validasi harus ditampilkan sebagai data bermasalah dan tidak boleh langsung dimasukkan sebagai data valid. | Usulan |
| BR-020 | Sistem perlu memeriksa kemungkinan data mahasiswa ganda berdasarkan identitas unik, seperti NIM. | Usulan |
| BR-021 | Sistem tidak menyediakan pendaftaran mandiri KKN oleh mahasiswa. | Dasar Rancangan |
| BR-022 | Perubahan data identitas peserta hanya dapat dilakukan melalui mekanisme yang memiliki kewenangan. | Usulan |
| BR-023 | Data mahasiswa dan dosen harus dapat ditelusuri keterkaitannya dengan periode KKN. | Usulan |

---

## 5. Aturan Kepesertaan dan Pembentukan Kelompok

| ID | Aturan Bisnis | Status |
|---|---|---|
| BR-024 | Mahasiswa hanya dapat menjadi peserta KKN apabila telah dimasukkan ke dalam data kepesertaan oleh Admin/LPPM. | Dasar Rancangan |
| BR-025 | Setiap kepesertaan mahasiswa harus terhubung dengan periode dan jenis KKN. | Usulan |
| BR-026 | Mahasiswa peserta KKN dapat dikelompokkan berdasarkan ketentuan yang ditetapkan Admin/LPPM. | Dasar Rancangan |
| BR-027 | Pembentukan kelompok dilakukan oleh Admin/LPPM atau pengguna yang diberi kewenangan. | Dasar Rancangan |
| BR-028 | Setiap kelompok memiliki identitas kelompok yang unik dalam periode KKN terkait. | Usulan |
| BR-029 | Setiap anggota kelompok harus tercatat dalam data kepesertaan yang valid. | Usulan |
| BR-030 | Sistem harus mencegah seorang mahasiswa terdaftar sebagai anggota pada dua kelompok aktif dalam periode dan skema KKN yang sama, kecuali terdapat kebijakan khusus. | Usulan |
| BR-031 | Perubahan anggota kelompok harus tercatat dan dapat ditelusuri. | Usulan |
| BR-032 | Penentuan jumlah anggota dalam satu kelompok mengikuti ketentuan yang ditetapkan LPPM. | Perlu Validasi |
| BR-033 | Penetapan ketua kelompok mengikuti mekanisme yang ditetapkan LPPM. | Perlu Validasi |

---

## 6. Aturan Lokasi Penempatan dan DPL

| ID | Aturan Bisnis | Status |
|---|---|---|
| BR-034 | Lokasi penempatan KKN harus tercatat dalam sistem sebelum dikaitkan dengan kelompok. | Usulan |
| BR-035 | Setiap penempatan kelompok harus memiliki informasi lokasi yang jelas. | Usulan |
| BR-036 | Setiap kelompok harus memiliki DPL yang ditetapkan melalui pengelolaan Admin/LPPM. | Usulan |
| BR-037 | Penetapan DPL harus memiliki keterkaitan dengan kelompok yang dibimbing. | Dasar Rancangan |
| BR-038 | DPL hanya dapat mengakses kelompok yang ditugaskan kepadanya, sesuai hak akses. | Usulan |
| BR-039 | Perubahan penempatan lokasi atau DPL harus dilakukan oleh pengguna yang memiliki kewenangan. | Usulan |
| BR-040 | Jumlah kelompok yang dapat dibimbing oleh seorang DPL mengikuti kebijakan LPPM. | Perlu Validasi |
| BR-041 | Ketentuan apakah satu kelompok dapat memiliki lebih dari satu DPL mengikuti kebijakan LPPM. | Perlu Validasi |

---

## 7. Aturan Program Kerja

| ID | Aturan Bisnis | Status |
|---|---|---|
| BR-042 | Setiap kelompok dapat menyusun program kerja sebagai rencana pelaksanaan kegiatan KKN. | Dasar Rancangan |
| BR-043 | Program kerja harus memiliki informasi dasar seperti nama kegiatan, deskripsi, tujuan, dan rencana waktu pelaksanaan. | Usulan |
| BR-044 | Program kerja harus terhubung dengan kelompok dan periode KKN yang sesuai. | Usulan |
| BR-045 | Program kerja dapat diperiksa dan diberikan catatan oleh DPL. | Usulan |
| BR-046 | Status pemeriksaan program kerja harus dapat diketahui oleh kelompok pengaju. | Usulan |
| BR-047 | Ketentuan apakah program kerja harus disetujui DPL sebelum pelaksanaan ditentukan oleh LPPM. | Perlu Validasi |

---

## 8. Aturan Kehadiran

| ID | Aturan Bisnis | Status |
|---|---|---|
| BR-048 | Data kehadiran mahasiswa harus terhubung dengan identitas mahasiswa dan periode KKN. | Dasar Rancangan |
| BR-049 | Setiap catatan kehadiran harus memiliki informasi tanggal dan status kehadiran. | Usulan |
| BR-050 | Sistem harus mencegah pencatatan kehadiran ganda untuk mahasiswa pada tanggal dan sesi yang sama, sesuai konfigurasi kehadiran. | Usulan |
| BR-051 | Data kehadiran harus dapat dilihat oleh DPL dan Admin/LPPM sesuai hak akses. | Dasar Rancangan |
| BR-052 | Mekanisme pengisian kehadiran dapat dikonfigurasi sesuai kebutuhan pelaksanaan KKN. | Usulan |
| BR-053 | Penggunaan QR Code, GPS, foto, atau metode verifikasi lainnya harus ditentukan setelah validasi kebutuhan dan kondisi lapangan. | Perlu Validasi |
| BR-054 | Perubahan catatan kehadiran harus memiliki alasan dan riwayat perubahan. | Usulan |
| BR-055 | Ketentuan izin, sakit, alpa, dan kategori kehadiran lainnya mengikuti kebijakan LPPM. | Perlu Validasi |

---

## 9. Aturan Logbook dan Dokumentasi

| ID | Aturan Bisnis | Status |
|---|---|---|
| BR-056 | Mahasiswa harus dapat mencatat aktivitas kegiatan KKN melalui logbook. | Dasar Rancangan |
| BR-057 | Setiap catatan logbook harus terhubung dengan mahasiswa, kelompok, dan waktu pelaksanaan. | Usulan |
| BR-058 | Catatan logbook harus memiliki deskripsi aktivitas yang jelas. | Usulan |
| BR-059 | Mahasiswa dapat melampirkan dokumentasi kegiatan apabila fitur tersebut diaktifkan. | Usulan |
| BR-060 | DPL dapat memeriksa logbook mahasiswa yang berada dalam kelompok bimbingannya. | Dasar Rancangan |
| BR-061 | DPL dapat memberikan catatan atau umpan balik terhadap logbook. | Usulan |
| BR-062 | Perubahan logbook yang sudah diperiksa perlu memiliki riwayat perubahan. | Usulan |
| BR-063 | Frekuensi dan batas waktu pengisian logbook mengikuti ketentuan yang ditetapkan LPPM. | Perlu Validasi |
| BR-064 | Apakah logbook diisi secara individu atau berdasarkan aktivitas kelompok harus ditentukan oleh LPPM. | Perlu Validasi |

---

## 10. Aturan Monitoring

| ID | Aturan Bisnis | Status |
|---|---|---|
| BR-065 | Kegiatan monitoring digunakan untuk mencatat perkembangan pelaksanaan KKN. | Dasar Rancangan |
| BR-066 | DPL dapat mencatat hasil monitoring terhadap kelompok yang dibimbingnya. | Usulan |
| BR-067 | Catatan monitoring harus memiliki informasi waktu, kelompok, pembimbing, dan hasil pengamatan. | Usulan |
| BR-068 | Admin/LPPM dapat melihat rekapitulasi monitoring sesuai kewenangannya. | Dasar Rancangan |
| BR-069 | Permasalahan atau kendala yang ditemukan selama kegiatan dapat dicatat sebagai bagian dari monitoring. | Usulan |
| BR-070 | Frekuensi monitoring dan format laporan monitoring mengikuti ketentuan LPPM. | Perlu Validasi |

---

## 11. Aturan Laporan Kegiatan

| ID | Aturan Bisnis | Status |
|---|---|---|
| BR-071 | Mahasiswa atau kelompok harus dapat mengirimkan laporan kegiatan melalui sistem. | Dasar Rancangan |
| BR-072 | Setiap laporan harus terhubung dengan periode dan kelompok atau mahasiswa yang bersangkutan. | Usulan |
| BR-073 | Laporan harus memiliki informasi identitas, jenis laporan, waktu pengumpulan, dan dokumen yang dikirimkan. | Usulan |
| BR-074 | DPL dapat memeriksa laporan yang menjadi tanggung jawab pembimbingannya. | Dasar Rancangan |
| BR-075 | Status pemeriksaan laporan dapat berupa menunggu pemeriksaan, perlu revisi, atau diterima. | Usulan |
| BR-076 | Laporan yang memerlukan revisi dapat dikirimkan kembali setelah diperbaiki oleh mahasiswa atau kelompok. | Usulan |
| BR-077 | Format, jenis, dan batas waktu pengumpulan laporan mengikuti ketentuan LPPM. | Perlu Validasi |
| BR-078 | Ketentuan laporan individu, kelompok, atau keduanya mengikuti kebijakan LPPM. | Perlu Validasi |

---

## 12. Aturan Penilaian dan Evaluasi

| ID | Aturan Bisnis | Status |
|---|---|---|
| BR-079 | Penilaian KKN harus dilakukan oleh pengguna yang memiliki kewenangan penilaian. | Dasar Rancangan |
| BR-080 | DPL dapat memberikan penilaian terhadap mahasiswa atau kelompok bimbingannya sesuai komponen yang ditentukan. | Usulan |
| BR-081 | Setiap komponen penilaian harus memiliki identitas dan bobot atau metode perhitungan yang jelas apabila menggunakan perhitungan berbobot. | Usulan |
| BR-082 | Total bobot penilaian harus memenuhi ketentuan yang ditetapkan oleh LPPM apabila sistem menggunakan bobot persentase. | Usulan |
| BR-083 | Sistem harus menyimpan hasil penilaian dan identitas pengguna yang memberikan penilaian. | Usulan |
| BR-084 | Perubahan nilai setelah disimpan harus dibatasi berdasarkan kewenangan dan memiliki riwayat perubahan. | Usulan |
| BR-085 | Mahasiswa hanya dapat melihat hasil penilaian yang telah dipublikasikan atau dibuka aksesnya. | Usulan |
| BR-086 | Komponen, bobot, skala, dan mekanisme penilaian akhir harus mengikuti kebijakan akademik UNUSIA. | Perlu Validasi |

---

## 13. Aturan Pengumuman dan Notifikasi

| ID | Aturan Bisnis | Status |
|---|---|---|
| BR-087 | Admin/LPPM dapat menyampaikan pengumuman kepada pengguna yang menjadi sasaran informasi. | Usulan |
| BR-088 | Pengumuman dapat ditujukan kepada seluruh pengguna atau kelompok pengguna tertentu. | Usulan |
| BR-089 | Notifikasi harus berkaitan dengan aktivitas atau informasi yang relevan bagi pengguna. | Usulan |
| BR-090 | Sistem perlu menyimpan riwayat pengumuman dan notifikasi sesuai kebutuhan administrasi. | Usulan |
| BR-091 | Penggunaan notifikasi melalui email atau layanan eksternal mengikuti ketersediaan integrasi dan kebijakan pengelola. | Perlu Validasi |

---

## 14. Aturan Pelaporan, Ekspor, dan Arsip

| ID | Aturan Bisnis | Status |
|---|---|---|
| BR-092 | Admin/LPPM dapat melihat rekapitulasi data kegiatan KKN sesuai kewenangannya. | Dasar Rancangan |
| BR-093 | Data laporan dan rekapitulasi harus dapat difilter berdasarkan periode, jenis KKN, kelompok, atau parameter lain yang relevan. | Usulan |
| BR-094 | Sistem dapat menyediakan fasilitas ekspor data untuk kebutuhan administrasi dan evaluasi. | Dasar Rancangan |
| BR-095 | Data kegiatan yang telah selesai dapat disimpan sebagai arsip historis. | Usulan |
| BR-096 | Pengarsipan tidak boleh menghilangkan keterkaitan data peserta, kelompok, lokasi, aktivitas, dan penilaian. | Usulan |
| BR-097 | Penghapusan data historis harus dibatasi dan mengikuti kebijakan retensi data yang berlaku. | Perlu Validasi |

---

## 15. Aturan Audit dan Keamanan Data

| ID | Aturan Bisnis | Status |
|---|---|---|
| BR-098 | Aktivitas penting yang mengubah data harus dapat ditelusuri melalui riwayat aktivitas sistem. | Dasar Rancangan |
| BR-099 | Setiap perubahan data penting perlu menyimpan informasi pengguna, waktu, dan jenis perubahan. | Usulan |
| BR-100 | Pengguna tidak boleh mengubah data yang bukan menjadi kewenangannya. | Dasar Rancangan |
| BR-101 | Data pribadi mahasiswa dan dosen hanya boleh diakses sesuai kebutuhan dan kewenangan. | Dasar Rancangan |
| BR-102 | Sistem harus melakukan validasi terhadap data yang diterima untuk mengurangi kesalahan dan penyalahgunaan. | Dasar Rancangan |
| BR-103 | Pengelolaan dan penyimpanan dokumen harus memperhatikan keamanan serta pembatasan akses. | Dasar Rancangan |

---

## 16. Aturan yang Memerlukan Keputusan LPPM

Beberapa ketentuan tidak boleh ditetapkan sepihak oleh tim pengembang karena berhubungan langsung dengan kebijakan operasional dan akademik.

| ID | Topik | Keputusan yang Diperlukan |
|---|---|---|
| BR-V01 | Pembentukan kelompok | Jumlah anggota dan mekanisme pembagian kelompok. |
| BR-V02 | Ketua kelompok | Mekanisme pemilihan atau penunjukan ketua kelompok. |
| BR-V03 | DPL | Batas jumlah kelompok atau mahasiswa yang dibimbing setiap DPL. |
| BR-V04 | Lokasi KKN | Mekanisme penentuan dan perubahan lokasi penempatan. |
| BR-V05 | Program kerja | Apakah program kerja memerlukan persetujuan DPL. |
| BR-V06 | Kehadiran | Metode pencatatan, jadwal, kategori kehadiran, dan verifikasi. |
| BR-V07 | Logbook | Frekuensi pengisian, batas waktu, dan mekanisme individu atau kelompok. |
| BR-V08 | Monitoring | Jadwal, frekuensi, dan format monitoring DPL. |
| BR-V09 | Laporan | Jenis laporan, format dokumen, dan batas waktu pengumpulan. |
| BR-V10 | Penilaian | Komponen, bobot, skala, dan mekanisme penetapan nilai akhir. |
| BR-V11 | Publikasi nilai | Waktu dan mekanisme pembukaan hasil penilaian kepada mahasiswa. |
| BR-V12 | Arsip | Masa penyimpanan dan ketentuan penghapusan data historis. |

---

## 17. Keterkaitan dengan Dokumen Lain

Business Rules menjadi dasar untuk menyusun dan memvalidasi beberapa dokumen lainnya:

| Dokumen | Hubungan |
|---|---|
| Stakeholder Requirements | Mengidentifikasi pihak yang berkepentingan terhadap aturan bisnis. |
| Functional Requirements | Menurunkan aturan bisnis menjadi kebutuhan fitur sistem. |
| Non-Functional Requirements | Memastikan aturan keamanan, kinerja, dan keandalan sistem terpenuhi. |
| User Requirements | Memastikan aturan mendukung kebutuhan masing-masing pengguna. |
| Business Process | Menggambarkan penerapan aturan dalam alur kegiatan KKN. |
| Use Case Description | Menjelaskan interaksi pengguna berdasarkan aturan bisnis. |
| Data Requirements | Menentukan data yang diperlukan untuk menjalankan aturan. |

---

## 18. Status dan Pengendalian Perubahan

Dokumen Business Rules ini berstatus **Draft**.

Aturan yang telah menjadi dasar rancangan proyek dapat digunakan untuk menyusun kebutuhan dan rancangan awal sistem. Sementara itu, aturan berstatus Usulan dan Perlu Validasi tidak boleh dianggap sebagai kebijakan resmi UNUSIA sebelum mendapatkan persetujuan pihak terkait.

Setiap perubahan aturan bisnis harus:
1. Memiliki alasan perubahan yang jelas.
2. Diperiksa dampaknya terhadap kebutuhan fungsional.
3. Diperiksa dampaknya terhadap proses bisnis dan hak akses.
4. Didokumentasikan dalam riwayat perubahan.
5. Mendapatkan persetujuan pihak yang berwenang apabila berkaitan dengan kebijakan LPPM atau akademik.

**Akhir Dokumen Business Rules SIM-KKN UNUSIA.**