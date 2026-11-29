# User Requirements
## Sistem Informasi Manajemen Kuliah Kerja Nyata (SIM-KKN) UNUSIA

| Informasi | Keterangan |
|---|---|
| Nama Dokumen | User Requirements |
| Nama Sistem | SIM-KKN UNUSIA |
| Versi | 1.0 - Draft |
| Status | Draft |
| Tanggal | 27 November 2026 |
| Penyusun | Tim Pengembang |

---

## 1. Pendahuluan

### 1.1 Tujuan Dokumen

Dokumen User Requirements menjelaskan kebutuhan dan harapan pengguna terhadap Sistem Informasi Manajemen Kuliah Kerja Nyata (SIM-KKN) Universitas Nahdlatul Ulama Indonesia (UNUSIA).

Dokumen ini menjadi dasar untuk memahami bagaimana setiap pengguna berinteraksi dengan sistem, aktivitas yang perlu didukung, serta hasil yang diharapkan dari penggunaan sistem.

### 1.2 Ruang Lingkup

Kebutuhan pengguna dalam dokumen ini mencakup tiga peran utama:

1. Admin/LPPM sebagai pengelola utama penyelenggaraan KKN.
2. Dosen Pembimbing Lapangan (DPL) sebagai pembimbing dan pengawas kegiatan mahasiswa.
3. Mahasiswa sebagai peserta yang melaksanakan kegiatan KKN.

Sistem dirancang untuk mendukung berbagai jenis atau skema KKN melalui pengaturan yang dapat disesuaikan oleh pihak pengelola.

**Catatan:** Sistem tidak menyediakan pendaftaran mandiri mahasiswa. Data peserta dimasukkan oleh Admin/LPPM melalui mekanisme impor data atau pengelolaan data yang ditentukan.

---

## 2. Identifikasi Pengguna

### 2.1 Admin/LPPM

Admin/LPPM merupakan pengguna yang memiliki tanggung jawab dalam pengelolaan administrasi dan operasional penyelenggaraan KKN.

Tanggung jawab utama:
- Mengelola periode dan jenis KKN.
- Mengelola data mahasiswa dan dosen.
- Mengimpor data peserta KKN.
- Membentuk kelompok peserta.
- Mengelola lokasi penempatan.
- Menentukan DPL untuk kelompok.
- Memantau keseluruhan kegiatan KKN.
- Mengelola laporan dan hasil evaluasi.
- Mengakses rekapitulasi dan arsip kegiatan.

### 2.2 Dosen Pembimbing Lapangan (DPL)

DPL merupakan dosen yang bertugas membimbing, mengarahkan, dan memantau pelaksanaan kegiatan KKN mahasiswa.

Tanggung jawab utama:
- Melihat kelompok dan mahasiswa yang dibimbing.
- Mengakses informasi lokasi penempatan.
- Melihat dan meninjau program kerja mahasiswa.
- Memantau kehadiran dan aktivitas mahasiswa.
- Memeriksa logbook kegiatan.
- Memberikan catatan dan arahan pembimbingan.
- Memeriksa laporan kegiatan.
- Memberikan penilaian sesuai ketentuan yang ditetapkan pengelola.

### 2.3 Mahasiswa

Mahasiswa merupakan peserta yang mengikuti kegiatan KKN dan menggunakan sistem untuk memperoleh informasi serta melaporkan aktivitas selama pelaksanaan kegiatan.

Tanggung jawab utama:
- Mengakses informasi kegiatan KKN.
- Melihat informasi kelompok dan DPL.
- Melihat lokasi penempatan.
- Mengakses pengumuman dan dokumen.
- Menyusun dan mengirim program kerja.
- Mengisi kehadiran sesuai mekanisme yang ditentukan.
- Mengisi logbook kegiatan.
- Mengunggah dokumentasi kegiatan.
- Menyusun dan mengirim laporan.
- Melihat catatan pembimbing dan hasil evaluasi sesuai hak akses.

---

## 3. Kebutuhan Pengguna Admin/LPPM

| ID | Kebutuhan Pengguna | Prioritas |
|---|---|---|
| UR-ADM-001 | Sebagai Admin/LPPM, saya ingin masuk ke sistem menggunakan akun resmi agar dapat mengakses fitur pengelolaan KKN. | Must |
| UR-ADM-002 | Sebagai Admin/LPPM, saya ingin mengelola periode KKN agar setiap pelaksanaan kegiatan memiliki periode administrasi yang jelas. | Must |
| UR-ADM-003 | Sebagai Admin/LPPM, saya ingin mengatur jenis atau skema KKN agar sistem dapat mendukung berbagai bentuk pelaksanaan KKN. | Must |
| UR-ADM-004 | Sebagai Admin/LPPM, saya ingin mengimpor data mahasiswa dan dosen melalui file Excel atau CSV agar proses pengelolaan data lebih efisien. | Must |
| UR-ADM-005 | Sebagai Admin/LPPM, saya ingin melihat hasil validasi data sebelum proses impor diselesaikan agar kesalahan data dapat diminimalkan. | Must |
| UR-ADM-006 | Sebagai Admin/LPPM, saya ingin mengelola data peserta KKN agar informasi peserta selalu terorganisasi. | Must |
| UR-ADM-007 | Sebagai Admin/LPPM, saya ingin membentuk kelompok KKN dan menentukan anggota kelompok agar pembagian peserta dapat dilakukan secara terstruktur. | Must |
| UR-ADM-008 | Sebagai Admin/LPPM, saya ingin menentukan ketua kelompok agar setiap kelompok memiliki koordinator mahasiswa. | Should |
| UR-ADM-009 | Sebagai Admin/LPPM, saya ingin mengelola lokasi dan mitra KKN agar informasi penempatan peserta terdokumentasi. | Must |
| UR-ADM-010 | Sebagai Admin/LPPM, saya ingin menetapkan DPL untuk kelompok tertentu agar setiap kelompok memiliki dosen pembimbing. | Must |
| UR-ADM-011 | Sebagai Admin/LPPM, saya ingin mengelola pengumuman dan dokumen KKN agar informasi resmi dapat disampaikan kepada pengguna. | Should |
| UR-ADM-012 | Sebagai Admin/LPPM, saya ingin melihat perkembangan seluruh kelompok agar pelaksanaan KKN dapat dipantau secara menyeluruh. | Must |
| UR-ADM-013 | Sebagai Admin/LPPM, saya ingin melihat rekapitulasi kehadiran dan logbook mahasiswa agar aktivitas peserta dapat dievaluasi. | Must |
| UR-ADM-014 | Sebagai Admin/LPPM, saya ingin mengakses laporan kegiatan dan hasil penilaian agar proses evaluasi dapat dilakukan secara terpusat. | Must |
| UR-ADM-015 | Sebagai Admin/LPPM, saya ingin menghasilkan laporan dan mengekspor data agar informasi kegiatan dapat digunakan untuk kebutuhan administrasi dan evaluasi. | Must |
| UR-ADM-016 | Sebagai Admin/LPPM, saya ingin mengakses arsip kegiatan KKN sebelumnya agar data historis dapat digunakan sebagai referensi. | Should |
| UR-ADM-017 | Sebagai Admin/LPPM, saya ingin melihat riwayat aktivitas penting dalam sistem agar perubahan data dapat ditelusuri. | Should |

### 3.1 Hasil yang Diharapkan

- Pengelolaan administrasi KKN terpusat.
- Pengurangan proses pencatatan manual.
- Data peserta, kelompok, dan pembimbing lebih terorganisasi.
- Pemantauan kegiatan dapat dilakukan dari satu sistem.
- Laporan dan rekapitulasi lebih mudah diperoleh.

---

## 4. Kebutuhan Pengguna DPL

| ID | Kebutuhan Pengguna | Prioritas |
|---|---|---|
| UR-DPL-001 | Sebagai DPL, saya ingin masuk ke sistem menggunakan akun yang telah diberikan agar dapat mengakses informasi kelompok bimbingan. | Must |
| UR-DPL-002 | Sebagai DPL, saya ingin melihat daftar kelompok dan mahasiswa yang menjadi tanggung jawab saya agar mengetahui peserta yang harus dibimbing. | Must |
| UR-DPL-003 | Sebagai DPL, saya ingin melihat informasi lokasi penempatan kelompok agar dapat mengetahui lokasi pelaksanaan kegiatan mahasiswa. | Must |
| UR-DPL-004 | Sebagai DPL, saya ingin melihat program kerja kelompok agar dapat memahami rencana kegiatan mahasiswa. | Must |
| UR-DPL-005 | Sebagai DPL, saya ingin memberikan catatan atau persetujuan terhadap program kerja agar mahasiswa memperoleh arahan sebelum melaksanakan kegiatan. | Should |
| UR-DPL-006 | Sebagai DPL, saya ingin melihat data kehadiran mahasiswa agar dapat memantau kedisiplinan peserta. | Must |
| UR-DPL-007 | Sebagai DPL, saya ingin memeriksa logbook mahasiswa agar dapat mengetahui aktivitas yang telah dilaksanakan. | Must |
| UR-DPL-008 | Sebagai DPL, saya ingin memberikan komentar atau catatan pada logbook agar mahasiswa memperoleh masukan terhadap kegiatan mereka. | Must |
| UR-DPL-009 | Sebagai DPL, saya ingin melihat dokumentasi kegiatan agar dapat mengetahui bukti pelaksanaan program kerja. | Should |
| UR-DPL-010 | Sebagai DPL, saya ingin melakukan monitoring terhadap kelompok bimbingan agar perkembangan kegiatan dapat dievaluasi. | Must |
| UR-DPL-011 | Sebagai DPL, saya ingin mencatat hasil monitoring agar perkembangan dan permasalahan kelompok terdokumentasi. | Should |
| UR-DPL-012 | Sebagai DPL, saya ingin memeriksa laporan kegiatan mahasiswa agar kualitas laporan dapat dievaluasi. | Must |
| UR-DPL-013 | Sebagai DPL, saya ingin memberikan penilaian terhadap mahasiswa berdasarkan komponen evaluasi yang ditentukan agar hasil penilaian dapat terdokumentasi. | Must |
| UR-DPL-014 | Sebagai DPL, saya ingin melihat riwayat aktivitas kelompok bimbingan agar dapat mengetahui perkembangan kegiatan dari waktu ke waktu. | Should |
| UR-DPL-015 | Sebagai DPL, saya ingin menerima pemberitahuan mengenai pengajuan atau aktivitas penting dari mahasiswa agar tindak lanjut pembimbingan dapat dilakukan tepat waktu. | Could |

### 4.1 Hasil yang Diharapkan

- Proses pembimbingan lebih terorganisasi.
- Aktivitas mahasiswa dapat dipantau secara berkala.
- Catatan monitoring terdokumentasi.
- Pemeriksaan logbook dan laporan lebih mudah dilakukan.
- Hasil evaluasi mahasiswa tersimpan secara terpusat.

---

## 5. Kebutuhan Pengguna Mahasiswa

| ID | Kebutuhan Pengguna | Prioritas |
|---|---|---|
| UR-MHS-001 | Sebagai mahasiswa, saya ingin masuk ke sistem menggunakan akun yang telah disediakan agar dapat mengakses layanan KKN. | Must |
| UR-MHS-002 | Sebagai mahasiswa, saya ingin melihat informasi profil dan status kepesertaan KKN agar dapat memastikan data saya sesuai. | Must |
| UR-MHS-003 | Sebagai mahasiswa, saya ingin melihat informasi kelompok dan anggota kelompok agar mengetahui rekan satu tim. | Must |
| UR-MHS-004 | Sebagai mahasiswa, saya ingin melihat informasi DPL agar mengetahui dosen yang bertanggung jawab membimbing kelompok saya. | Must |
| UR-MHS-005 | Sebagai mahasiswa, saya ingin melihat informasi lokasi penempatan dan mitra KKN agar mengetahui tempat pelaksanaan kegiatan. | Must |
| UR-MHS-006 | Sebagai mahasiswa, saya ingin membaca pengumuman dan mengakses dokumen KKN agar memperoleh informasi resmi mengenai pelaksanaan kegiatan. | Must |
| UR-MHS-007 | Sebagai mahasiswa, saya ingin menyusun dan mengirim program kerja kelompok agar rencana kegiatan dapat diperiksa oleh DPL. | Must |
| UR-MHS-008 | Sebagai mahasiswa, saya ingin melihat status pemeriksaan program kerja agar mengetahui apakah terdapat catatan atau revisi dari DPL. | Should |
| UR-MHS-009 | Sebagai mahasiswa, saya ingin mengisi kehadiran sesuai mekanisme yang ditentukan agar aktivitas kehadiran saya tercatat. | Must |
| UR-MHS-010 | Sebagai mahasiswa, saya ingin mengisi logbook kegiatan secara berkala agar aktivitas harian selama KKN terdokumentasi. | Must |
| UR-MHS-011 | Sebagai mahasiswa, saya ingin mengunggah dokumentasi kegiatan agar memiliki bukti pendukung pelaksanaan aktivitas KKN. | Should |
| UR-MHS-012 | Sebagai mahasiswa, saya ingin melihat catatan atau komentar DPL terhadap logbook agar dapat memperbaiki pencatatan kegiatan. | Must |
| UR-MHS-013 | Sebagai mahasiswa, saya ingin menyusun dan mengirim laporan kegiatan agar hasil pelaksanaan KKN dapat dinilai. | Must |
| UR-MHS-014 | Sebagai mahasiswa, saya ingin melihat status pemeriksaan laporan agar mengetahui apakah laporan perlu diperbaiki. | Should |
| UR-MHS-015 | Sebagai mahasiswa, saya ingin melihat informasi penilaian yang telah dipublikasikan agar mengetahui hasil evaluasi KKN. | Should |
| UR-MHS-016 | Sebagai mahasiswa, saya ingin menerima pemberitahuan mengenai pengumuman dan aktivitas penting agar tidak melewatkan informasi KKN. | Should |

### 5.1 Hasil yang Diharapkan

- Mahasiswa dapat memperoleh informasi KKN dengan mudah.
- Aktivitas dan kehadiran terdokumentasi.
- Pengumpulan program kerja dan laporan lebih terstruktur.
- Komunikasi dengan DPL lebih terorganisasi.
- Mahasiswa dapat mengetahui perkembangan pemeriksaan dan evaluasi.

---

## 6. Kebutuhan Umum Pengguna

Kebutuhan berikut berlaku untuk seluruh pengguna sistem sesuai hak akses masing-masing.

| ID | Kebutuhan Pengguna | Prioritas |
|---|---|---|
| UR-COM-001 | Sebagai pengguna, saya ingin masuk dan keluar dari sistem dengan aman agar akun saya tidak dapat diakses oleh pihak yang tidak berwenang. | Must |
| UR-COM-002 | Sebagai pengguna, saya ingin melihat tampilan sistem yang mudah dipahami agar dapat menggunakan fitur sesuai kebutuhan. | Must |
| UR-COM-003 | Sebagai pengguna, saya ingin mengakses sistem melalui komputer, laptop, maupun perangkat mobile agar dapat menggunakan sistem secara fleksibel. | Must |
| UR-COM-004 | Sebagai pengguna, saya ingin memperoleh informasi yang sesuai dengan peran dan kewenangan saya agar data yang ditampilkan tetap relevan. | Must |
| UR-COM-005 | Sebagai pengguna, saya ingin menerima informasi apabila proses yang saya lakukan berhasil atau gagal agar mengetahui status tindakan tersebut. | Must |
| UR-COM-006 | Sebagai pengguna, saya ingin data yang telah disimpan tetap tersedia ketika saya masuk kembali ke sistem agar pekerjaan tidak perlu diulang. | Must |

---

## 7. Batasan Hak Akses Pengguna

Sistem menerapkan pembatasan akses berdasarkan peran pengguna atau Role-Based Access Control (RBAC).

| Aktivitas | Admin/LPPM | DPL | Mahasiswa |
|---|---|---|---|
| Mengelola periode KKN | Ya | Tidak | Tidak |
| Mengelola jenis KKN | Ya | Tidak | Tidak |
| Mengimpor data peserta | Ya | Tidak | Tidak |
| Mengelola data peserta | Ya | Terbatas | Terbatas |
| Membentuk kelompok | Ya | Tidak | Tidak |
| Menetapkan DPL | Ya | Tidak | Tidak |
| Melihat informasi kelompok | Semua kelompok | Kelompok bimbingan | Kelompok sendiri |
| Melihat lokasi penempatan | Semua lokasi | Lokasi bimbingan | Lokasi kelompok |
| Mengelola program kerja | Mengawasi | Memeriksa | Mengajukan |
| Mengelola kehadiran | Melihat dan mengelola sesuai kewenangan | Melihat dan memantau | Mengisi |
| Mengelola logbook | Melihat dan mengelola sesuai kewenangan | Memeriksa dan memberi catatan | Mengisi |
| Melakukan monitoring | Melihat keseluruhan | Melakukan monitoring kelompok bimbingan | Melihat hasil yang relevan |
| Mengelola laporan | Melihat dan mengelola sesuai kewenangan | Memeriksa | Mengirim |
| Memberikan penilaian | Mengelola sesuai kewenangan | Menilai mahasiswa bimbingan | Melihat hasil yang dipublikasikan |
| Mengelola pengumuman | Ya | Sesuai kewenangan | Tidak |
| Melihat arsip KKN | Ya | Sesuai kewenangan | Sesuai kewenangan |

**Catatan:** Tabel di atas merupakan rancangan awal pembagian kewenangan. Hak akses final harus disesuaikan dengan kebijakan LPPM UNUSIA.

---

## 8. Asumsi dan Batasan

1. Pengguna sistem terdiri dari Admin/LPPM, DPL, dan Mahasiswa.
2. Akun pengguna disediakan atau dibuat melalui mekanisme administrasi sistem.
3. Mahasiswa tidak melakukan pendaftaran KKN secara mandiri melalui sistem.
4. Data awal mahasiswa dan dosen diperoleh dari Admin/LPPM melalui impor atau pengelolaan data.
5. Setiap mahasiswa hanya dapat mengakses informasi yang berkaitan dengan kepesertaannya.
6. DPL hanya dapat mengakses kelompok yang menjadi tanggung jawabnya.
7. Admin/LPPM memiliki kewenangan pengelolaan sesuai kebijakan yang ditetapkan.
8. Jenis KKN dan mekanisme pelaksanaannya dapat berbeda sehingga perlu didukung pengaturan yang fleksibel.
9. Mekanisme kehadiran, format laporan, dan komponen penilaian masih memerlukan validasi dari pihak LPPM.

---

## 9. Pertanyaan Terbuka untuk Validasi

Pertanyaan berikut perlu dibahas bersama pihak LPPM, DPL, atau pemangku kepentingan terkait sebelum kebutuhan ditetapkan sebagai kebutuhan final.

| ID | Pertanyaan | Pihak yang Dituju |
|---|---|---|
| Q-UR-001 | Apakah akun mahasiswa dan dosen dibuat langsung oleh Admin/LPPM atau menggunakan akun institusi yang sudah tersedia? | LPPM |
| Q-UR-002 | Apakah mahasiswa diperbolehkan memperbarui data profil tertentu secara mandiri? | LPPM |
| Q-UR-003 | Apakah DPL dapat mengubah data kelompok atau hanya melihat dan membimbing kelompok yang ditugaskan? | LPPM |
| Q-UR-004 | Apakah program kerja harus mendapatkan persetujuan DPL sebelum dilaksanakan? | LPPM dan DPL |
| Q-UR-005 | Apakah pengisian kehadiran dilakukan secara individu atau dapat diwakili oleh ketua kelompok? | LPPM |
| Q-UR-006 | Apakah kehadiran membutuhkan QR Code, GPS, foto, atau kombinasi beberapa metode? | LPPM |
| Q-UR-007 | Apakah logbook diisi secara individu atau berdasarkan aktivitas kelompok? | LPPM dan DPL |
| Q-UR-008 | Apakah laporan akhir wajib dikumpulkan secara individu, kelompok, atau keduanya? | LPPM |
| Q-UR-009 | Apakah DPL dapat mengembalikan laporan untuk direvisi sebelum memberikan penilaian? | LPPM dan DPL |
| Q-UR-010 | Komponen apa saja yang digunakan dalam penilaian akhir mahasiswa KKN? | LPPM |
| Q-UR-011 | Apakah mahasiswa dapat melihat nilai secara langsung atau menunggu publikasi resmi? | LPPM |
| Q-UR-012 | Apakah sistem perlu menyediakan fitur pelaporan kendala atau insiden selama pelaksanaan KKN? | LPPM dan DPL |
| Q-UR-013 | Apakah diperlukan fitur komunikasi langsung antara mahasiswa dan DPL di dalam sistem? | LPPM |
| Q-UR-014 | Apakah setiap jenis KKN memiliki alur, dokumen, dan mekanisme penilaian yang berbeda? | LPPM |

---

## 10. Keterkaitan dengan Dokumen Kebutuhan Fungsional

User Requirements menjadi dasar penurunan kebutuhan fungsional sistem.

| Kelompok Kebutuhan | Keterkaitan Functional Requirements |
|---|---|
| UR-ADM | Autentikasi, periode dan jenis KKN, data akademik, kelompok, penempatan, DPL, monitoring, laporan, arsip |
| UR-DPL | Autentikasi, kelompok, program kerja, kehadiran, logbook, monitoring, laporan, penilaian |
| UR-MHS | Autentikasi, informasi peserta, kelompok, lokasi, pengumuman, program kerja, kehadiran, logbook, laporan, penilaian |
| UR-COM | Autentikasi, kontrol akses, notifikasi, validasi, dan kompatibilitas antarmuka |

Pemetaan lebih rinci antara setiap UR dan FR akan dilakukan pada tahap penelusuran kebutuhan (*requirements traceability*).

---

## 11. Status Dokumen

Dokumen ini masih berstatus **Draft** dan menjadi dasar awal pengembangan kebutuhan pengguna SIM-KKN UNUSIA.

Kebutuhan yang tercantum di dalam dokumen belum seluruhnya merupakan kebijakan resmi UNUSIA. Setiap kebutuhan perlu dikonfirmasi melalui proses diskusi, wawancara, atau validasi dengan pihak terkait, khususnya LPPM dan perwakilan DPL serta mahasiswa.

Perubahan kebutuhan akan dicatat dan disesuaikan pada dokumen terkait agar konsistensi antara kebutuhan pengguna, kebutuhan fungsional, proses bisnis, dan rancangan sistem tetap terjaga.