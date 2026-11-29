# Business Process Analysis
## Sistem Informasi Manajemen Kuliah Kerja Nyata (SIM-KKN) UNUSIA

| Informasi | Keterangan |
|---|---|
| Nama Dokumen | Business Process Analysis |
| Nama Sistem | SIM-KKN UNUSIA |
| Versi | 1.0 - Draft |
| Status | Draft |
| Tanggal | 27 November 2026 |
| Penyusun | Tim Pengembang |

---

## 1. Pendahuluan

### 1.1 Tujuan

Dokumen Business Process Analysis menjelaskan rancangan proses bisnis penyelenggaraan Kuliah Kerja Nyata (KKN) yang akan didukung oleh Sistem Informasi Manajemen KKN (SIM-KKN) Universitas Nahdlatul Ulama Indonesia (UNUSIA).

Dokumen ini bertujuan untuk:
- Mengidentifikasi aktivitas utama dalam penyelenggaraan KKN.
- Mengidentifikasi pihak yang terlibat dalam setiap proses.
- Menggambarkan hubungan aktivitas administrasi, pembimbingan, dan pelaksanaan kegiatan KKN.
- Mengidentifikasi proses yang dapat didukung atau diotomatisasi oleh sistem.
- Menjadi dasar penyusunan use case, kebutuhan data, dan rancangan arsitektur sistem.

### 1.2 Ruang Lingkup

Analisis proses bisnis mencakup:
1. Persiapan penyelenggaraan KKN.
2. Pengelolaan data mahasiswa dan dosen.
3. Pengelolaan peserta KKN.
4. Pembentukan kelompok.
5. Penetapan lokasi dan DPL.
6. Pengelolaan program kerja.
7. Pelaksanaan kegiatan KKN.
8. Pencatatan kehadiran dan logbook.
9. Monitoring dan pembimbingan.
10. Pengumpulan laporan.
11. Penilaian dan evaluasi.
12. Rekapitulasi dan pengarsipan.

### 1.3 Pendekatan Analisis

Analisis menggunakan pendekatan usulan proses bisnis atau To-Be Process.

Proses ini disusun berdasarkan kebutuhan awal sistem dan praktik umum pengelolaan kegiatan KKN. Alur aktual di lingkungan UNUSIA perlu dikonfirmasi kepada LPPM sebelum dokumen ditetapkan sebagai proses bisnis final.

---

## 2. Pihak yang Terlibat

| Aktor | Peran dalam Proses |
|---|---|
| Admin/LPPM | Mengelola administrasi, periode, peserta, kelompok, lokasi, DPL, monitoring keseluruhan, laporan, dan arsip. |
| DPL | Membimbing mahasiswa, memeriksa aktivitas, melakukan monitoring, memeriksa laporan, dan memberikan penilaian sesuai kewenangan. |
| Mahasiswa | Mengikuti kegiatan KKN, menyusun program kerja, mencatat kehadiran, mengisi logbook, dan mengumpulkan laporan. |

---

## 3. Gambaran Umum Proses Bisnis

Secara umum, proses penyelenggaraan KKN melalui beberapa tahapan utama:

1. Persiapan dan konfigurasi periode KKN.
2. Pengelolaan dan impor data peserta.
3. Pembentukan kelompok peserta.
4. Penempatan lokasi dan penetapan DPL.
5. Penyampaian informasi dan persiapan kegiatan.
6. Penyusunan program kerja.
7. Pelaksanaan kegiatan KKN.
8. Pencatatan kehadiran dan logbook.
9. Monitoring dan pembimbingan.
10. Pengumpulan laporan kegiatan.
11. Penilaian dan evaluasi.
12. Rekapitulasi dan pengarsipan.

Alur tersebut merupakan rancangan umum. Tahapan dapat disesuaikan dengan jenis atau skema KKN yang nantinya dikonfirmasi oleh LPPM.

---

## 4. Rincian Proses Bisnis

### 4.1 Persiapan Periode KKN

**Tujuan:** Menyiapkan informasi dan konfigurasi dasar penyelenggaraan KKN.

**Aktor utama:** Admin/LPPM.

**Alur proses:**
1. Admin/LPPM masuk ke sistem.
2. Admin/LPPM membuat periode KKN.
3. Admin/LPPM memasukkan informasi periode.
4. Admin/LPPM menentukan jenis atau skema KKN.
5. Admin/LPPM mengatur informasi dan ketentuan pelaksanaan sesuai kebutuhan.
6. Sistem menyimpan konfigurasi periode KKN.
7. Periode tersedia untuk proses pengelolaan peserta.

**Hasil proses:**
- Periode KKN terdaftar.
- Jenis atau skema KKN tersedia.
- Konfigurasi awal penyelenggaraan tersimpan.

### 4.2 Pengelolaan Data Mahasiswa dan Dosen

**Tujuan:** Menyediakan data dasar mahasiswa dan dosen yang akan digunakan dalam penyelenggaraan KKN.

**Aktor utama:** Admin/LPPM.

**Alur proses:**
1. Admin/LPPM menyiapkan file data mahasiswa dan dosen.
2. Admin/LPPM mengunggah file Excel atau CSV.
3. Sistem memeriksa format dan struktur file.
4. Sistem memvalidasi data, termasuk kelengkapan dan kemungkinan duplikasi.
5. Sistem menampilkan hasil validasi.
6. Admin/LPPM meninjau data yang valid dan bermasalah.
7. Admin/LPPM menyelesaikan proses impor.
8. Sistem menyimpan data yang berhasil diproses.
9. Sistem menampilkan ringkasan hasil impor.

**Alternatif proses:**
- Jika format file tidak sesuai, sistem menampilkan informasi kesalahan.
- Jika terdapat data tidak valid, sistem menampilkan baris dan alasan kesalahan.
- Jika terdapat data duplikat, sistem memberikan informasi agar Admin/LPPM dapat melakukan pemeriksaan.

**Hasil proses:**
- Data mahasiswa dan dosen tersedia.
- Data bermasalah dapat ditinjau dan diperbaiki.
- Riwayat impor dapat ditelusuri.

**Batasan:** Sistem tidak menyediakan pendaftaran mandiri mahasiswa sebagai peserta KKN.

### 4.3 Pengelolaan Kepesertaan KKN

**Tujuan:** Menetapkan mahasiswa yang menjadi peserta dalam suatu periode dan jenis KKN.

**Aktor utama:** Admin/LPPM.

**Alur proses:**
1. Admin/LPPM membuka periode KKN.
2. Admin/LPPM memilih data mahasiswa yang akan ditetapkan sebagai peserta.
3. Sistem memeriksa kelengkapan data mahasiswa.
4. Sistem memeriksa kemungkinan kepesertaan ganda.
5. Admin/LPPM mengonfirmasi data peserta.
6. Sistem menyimpan status kepesertaan.
7. Data peserta tersedia untuk pembentukan kelompok.

**Hasil proses:**
- Daftar peserta KKN tersedia.
- Status kepesertaan dapat dipantau.

### 4.4 Pembentukan Kelompok

**Tujuan:** Mengorganisasi mahasiswa peserta ke dalam kelompok KKN.

**Aktor utama:** Admin/LPPM.

**Alur proses:**
1. Admin/LPPM membuka daftar peserta pada periode KKN.
2. Admin/LPPM membuat kelompok baru.
3. Admin/LPPM memasukkan anggota kelompok.
4. Sistem memeriksa validitas kepesertaan setiap anggota.
5. Sistem memeriksa apakah mahasiswa telah menjadi anggota kelompok aktif lainnya pada periode yang sama.
6. Admin/LPPM menentukan ketua kelompok jika mekanisme tersebut digunakan.
7. Admin/LPPM menyimpan kelompok.
8. Sistem menampilkan informasi kelompok beserta anggotanya.

**Hasil proses:**
- Kelompok KKN terbentuk.
- Anggota kelompok tercatat.
- Informasi kelompok dapat diakses sesuai hak pengguna.

**Catatan:** Jumlah anggota dan mekanisme pembentukan kelompok menunggu ketentuan LPPM.

### 4.5 Penempatan Lokasi dan Penetapan DPL

**Tujuan:** Menentukan lokasi pelaksanaan KKN dan dosen pembimbing setiap kelompok.

**Aktor utama:** Admin/LPPM.

**Alur proses:**
1. Admin/LPPM membuka data kelompok.
2. Admin/LPPM memilih kelompok yang akan ditempatkan.
3. Admin/LPPM memilih lokasi atau mitra KKN.
4. Admin/LPPM menetapkan DPL.
5. Sistem memvalidasi data lokasi dan dosen.
6. Admin/LPPM mengonfirmasi penempatan.
7. Sistem menyimpan hubungan kelompok, lokasi, dan DPL.
8. Informasi penempatan tersedia bagi mahasiswa dan DPL sesuai hak akses.

**Hasil proses:**
- Setiap kelompok memiliki informasi penempatan.
- Hubungan kelompok dan DPL tercatat.
- Mahasiswa dapat mengetahui lokasi serta pembimbingnya.

### 4.6 Penyampaian Informasi dan Persiapan Kegiatan

**Tujuan:** Menyediakan informasi pelaksanaan KKN kepada peserta dan pembimbing.

**Aktor utama:** Admin/LPPM.

**Aktor pendukung:** DPL dan Mahasiswa.

**Alur proses:**
1. Admin/LPPM menyiapkan pengumuman dan dokumen.
2. Admin/LPPM menentukan sasaran penerima informasi.
3. Sistem menyimpan dan menampilkan pengumuman.
4. Mahasiswa dan DPL mengakses informasi sesuai hak akses.
5. Pengguna membaca informasi dan mengunduh dokumen yang tersedia.

**Hasil proses:**
- Informasi KKN tersedia secara terpusat.
- Dokumen pendukung dapat diakses oleh pengguna yang berhak.

### 4.7 Penyusunan Program Kerja

**Tujuan:** Mendokumentasikan rencana kegiatan yang akan dilaksanakan mahasiswa selama KKN.

**Aktor utama:** Mahasiswa.

**Aktor pendukung:** DPL.

**Alur proses:**
1. Mahasiswa membuka informasi kelompok.
2. Mahasiswa menyusun program kerja kelompok.
3. Mahasiswa memasukkan informasi kegiatan.
4. Mahasiswa mengirim program kerja melalui sistem.
5. Sistem menyimpan pengajuan program kerja.
6. DPL melihat program kerja kelompok bimbingannya.
7. DPL memberikan catatan atau persetujuan apabila mekanisme persetujuan diterapkan.
8. Mahasiswa melihat hasil pemeriksaan.
9. Mahasiswa melakukan revisi jika diperlukan.

**Hasil proses:**
- Program kerja terdokumentasi.
- Catatan pembimbing tersedia.
- Status pemeriksaan dapat dipantau.

**Catatan:** Apakah program kerja wajib mendapatkan persetujuan sebelum pelaksanaan harus dikonfirmasi kepada LPPM.

### 4.8 Pelaksanaan Kegiatan KKN

**Tujuan:** Mendukung dokumentasi aktivitas mahasiswa selama pelaksanaan KKN.

**Aktor utama:** Mahasiswa.

**Aktor pendukung:** DPL.

**Alur proses:**
1. Mahasiswa melaksanakan kegiatan sesuai program kerja.
2. Mahasiswa mencatat aktivitas yang telah dilakukan.
3. Mahasiswa mengunggah dokumentasi apabila diperlukan.
4. Sistem menyimpan catatan kegiatan.
5. DPL dapat melihat perkembangan kegiatan kelompok bimbingannya.

**Hasil proses:**
- Aktivitas KKN terdokumentasi.
- Dokumentasi kegiatan tersedia untuk proses monitoring.

### 4.9 Pencatatan Kehadiran

**Tujuan:** Mendokumentasikan kehadiran mahasiswa selama kegiatan KKN.

**Aktor utama:** Mahasiswa.

**Aktor pendukung:** DPL dan Admin/LPPM.

**Alur proses:**
1. Mahasiswa membuka fitur kehadiran.
2. Mahasiswa melakukan pencatatan kehadiran sesuai mekanisme yang ditetapkan.
3. Sistem memvalidasi waktu dan ketentuan pencatatan.
4. Sistem menyimpan catatan kehadiran.
5. DPL dapat melihat kehadiran mahasiswa dalam kelompok bimbingannya.
6. Admin/LPPM dapat melihat rekapitulasi kehadiran.

**Alur alternatif:**
- Jika data tidak memenuhi ketentuan, sistem menampilkan informasi kegagalan.
- Jika terjadi pencatatan ganda, sistem memberikan peringatan.
- Jika mahasiswa memiliki alasan ketidakhadiran, mekanisme pengajuan izin mengikuti ketentuan LPPM.

**Hasil proses:**
- Data kehadiran tersimpan.
- Rekapitulasi kehadiran dapat diakses sesuai kewenangan.

**Catatan:** Metode kehadiran, misalnya QR Code, GPS, atau metode lainnya, belum ditentukan.

### 4.10 Pengisian Logbook

**Tujuan:** Mencatat aktivitas dan perkembangan kegiatan mahasiswa secara berkala.

**Aktor utama:** Mahasiswa.

**Aktor pendukung:** DPL.

**Alur proses:**
1. Mahasiswa membuka fitur logbook.
2. Mahasiswa mengisi tanggal dan deskripsi aktivitas.
3. Mahasiswa menambahkan dokumentasi jika diperlukan.
4. Mahasiswa mengirim catatan logbook.
5. Sistem menyimpan data logbook.
6. DPL memeriksa catatan mahasiswa.
7. DPL memberikan komentar atau catatan jika diperlukan.
8. Mahasiswa melihat umpan balik dari DPL.

**Hasil proses:**
- Riwayat kegiatan mahasiswa tersimpan.
- Catatan pembimbing terdokumentasi.
- Perkembangan aktivitas dapat dipantau.

### 4.11 Monitoring Kegiatan KKN

**Tujuan:** Memantau pelaksanaan dan perkembangan kegiatan mahasiswa.

**Aktor utama:** DPL.

**Aktor pendukung:** Admin/LPPM dan Mahasiswa.

**Alur proses:**
1. DPL masuk ke sistem.
2. DPL memilih kelompok bimbingan.
3. DPL melihat informasi program kerja, kehadiran, dan logbook.
4. DPL melakukan monitoring sesuai jadwal atau kebutuhan.
5. DPL mencatat hasil monitoring.
6. DPL mencatat permasalahan atau kendala jika ditemukan.
7. Sistem menyimpan catatan monitoring.
8. Admin/LPPM melihat rekapitulasi monitoring.

**Hasil proses:**
- Catatan monitoring tersedia.
- Perkembangan kelompok dapat ditinjau.
- Kendala kegiatan dapat terdokumentasi.

### 4.12 Pengumpulan dan Pemeriksaan Laporan

**Tujuan:** Mendokumentasikan hasil pelaksanaan kegiatan KKN dalam bentuk laporan.

**Aktor utama:** Mahasiswa.

**Aktor pendukung:** DPL dan Admin/LPPM.

**Alur proses:**
1. Mahasiswa menyiapkan laporan sesuai ketentuan.
2. Mahasiswa mengunggah laporan melalui sistem.
3. Sistem memeriksa kelengkapan berkas dasar.
4. Sistem menyimpan laporan dan waktu pengumpulan.
5. DPL membuka laporan kelompok bimbingannya.
6. DPL memeriksa isi laporan.
7. DPL memberikan status pemeriksaan dan catatan.
8. Jika perlu revisi, mahasiswa memperbaiki dan mengirim ulang laporan.
9. Jika diterima, laporan dapat diteruskan ke tahap evaluasi atau pengarsipan.

**Hasil proses:**
- Laporan kegiatan tersimpan.
- Status pemeriksaan dapat diketahui.
- Riwayat revisi dapat ditelusuri apabila fitur tersebut diterapkan.

### 4.13 Penilaian dan Evaluasi

**Tujuan:** Mendokumentasikan hasil evaluasi kegiatan dan penilaian peserta KKN.

**Aktor utama:** DPL.

**Aktor pendukung:** Admin/LPPM dan Mahasiswa.

**Alur proses:**
1. DPL membuka data mahasiswa atau kelompok bimbingannya.
2. DPL mengakses komponen penilaian yang tersedia.
3. DPL memasukkan nilai sesuai ketentuan.
4. Sistem memvalidasi kelengkapan dan rentang nilai.
5. Sistem menyimpan hasil penilaian.
6. Admin/LPPM melakukan pemeriksaan atau rekapitulasi sesuai kewenangan.
7. Hasil penilaian dipublikasikan apabila telah dinyatakan siap.
8. Mahasiswa melihat hasil penilaian sesuai hak akses.

**Hasil proses:**
- Nilai mahasiswa terdokumentasi.
- Rekapitulasi evaluasi tersedia.
- Informasi hasil penilaian dapat diakses sesuai kebijakan.

**Catatan:** Komponen, bobot, dan mekanisme penetapan nilai akhir harus dikonfirmasi kepada LPPM.

### 4.14 Rekapitulasi dan Pengarsipan

**Tujuan:** Menyediakan ringkasan hasil pelaksanaan KKN dan menyimpan data historis.

**Aktor utama:** Admin/LPPM.

**Aktor pendukung:** DPL.

**Alur proses:**
1. Admin/LPPM membuka dashboard atau modul laporan.
2. Admin/LPPM memilih periode dan jenis KKN.
3. Sistem mengambil data peserta, kelompok, kehadiran, aktivitas, laporan, dan penilaian.
4. Sistem menampilkan rekapitulasi.
5. Admin/LPPM mengekspor laporan apabila diperlukan.
6. Setelah periode selesai, data dapat diarsipkan.
7. Sistem mempertahankan hubungan data historis untuk kebutuhan peninjauan kembali.

**Hasil proses:**
- Rekapitulasi penyelenggaraan KKN tersedia.
- Laporan dapat digunakan untuk kebutuhan administrasi dan evaluasi.
- Data historis tersimpan.

---

## 5. Ringkasan Alur Proses Bisnis

| No. | Tahapan | Aktor Utama | Output |
|---|---|---|---|
| 1 | Persiapan periode | Admin/LPPM | Periode KKN |
| 2 | Impor data | Admin/LPPM | Data mahasiswa dan dosen |
| 3 | Penetapan peserta | Admin/LPPM | Daftar peserta |
| 4 | Pembentukan kelompok | Admin/LPPM | Kelompok KKN |
| 5 | Penempatan dan penetapan DPL | Admin/LPPM | Data penempatan dan pembimbing |
| 6 | Penyampaian informasi | Admin/LPPM | Pengumuman dan dokumen |
| 7 | Penyusunan program kerja | Mahasiswa dan DPL | Program kerja |
| 8 | Pelaksanaan kegiatan | Mahasiswa | Aktivitas KKN |
| 9 | Pencatatan kehadiran | Mahasiswa | Data kehadiran |
| 10 | Pengisian logbook | Mahasiswa | Catatan kegiatan |
| 11 | Monitoring | DPL | Catatan monitoring |
| 12 | Pengumpulan laporan | Mahasiswa dan DPL | Laporan kegiatan |
| 13 | Penilaian | DPL dan Admin/LPPM | Hasil evaluasi |
| 14 | Rekapitulasi dan arsip | Admin/LPPM | Laporan akhir dan arsip |

---

## 6. Identifikasi Proses yang Didukung Sistem

| Proses | Dukungan Sistem |
|---|---|
| Persiapan periode | Form pengelolaan periode dan jenis KKN |
| Impor data | Unggah Excel/CSV dan validasi data |
| Kepesertaan | Pengelolaan daftar peserta |
| Pembentukan kelompok | Modul pengelolaan kelompok |
| Penempatan | Pengelolaan lokasi dan penetapan DPL |
| Informasi kegiatan | Pengumuman dan dokumen |
| Program kerja | Pengajuan dan pemeriksaan program kerja |
| Kehadiran | Form pencatatan dan rekapitulasi |
| Logbook | Pencatatan aktivitas dan dokumentasi |
| Monitoring | Modul monitoring DPL |
| Laporan | Unggah, pemeriksaan, dan revisi laporan |
| Penilaian | Modul penilaian dan evaluasi |
| Rekapitulasi | Dashboard dan ekspor laporan |
| Arsip | Penyimpanan data historis |

---

## 7. Permasalahan yang Ingin Diatasi

Berikut merupakan permasalahan awal yang menjadi dasar pengembangan sistem dan masih perlu dibuktikan melalui analisis proses aktual di UNUSIA.

| ID | Potensi Permasalahan | Solusi yang Diusulkan |
|---|---|---|
| BP-001 | Data peserta tersebar dalam beberapa dokumen. | Pengelolaan data terpusat. |
| BP-002 | Pengelolaan kelompok dan penempatan berpotensi dilakukan secara manual. | Modul pengelolaan kelompok dan lokasi. |
| BP-003 | Informasi kegiatan sulit dipantau jika hanya disampaikan melalui beberapa media. | Pengumuman terpusat. |
| BP-004 | Pencatatan kehadiran dan aktivitas berpotensi tidak terdokumentasi secara konsisten. | Modul kehadiran dan logbook. |
| BP-005 | DPL membutuhkan informasi perkembangan mahasiswa bimbingan. | Dashboard monitoring DPL. |
| BP-006 | Pengumpulan dan pemeriksaan laporan membutuhkan pengelolaan dokumen yang terstruktur. | Modul pengumpulan dan pemeriksaan laporan. |
| BP-007 | Rekapitulasi kegiatan membutuhkan penggabungan data dari berbagai sumber. | Dashboard, laporan, dan ekspor data. |
| BP-008 | Data kegiatan periode sebelumnya perlu dipertahankan sebagai referensi. | Fitur arsip historis. |

---

## 8. Asumsi dan Batasan Analisis

1. Proses yang dijelaskan merupakan rancangan To-Be dan belum menjadi SOP resmi UNUSIA.
2. Admin/LPPM menjadi pengelola utama data dan konfigurasi penyelenggaraan KKN.
3. Data mahasiswa dan dosen tersedia melalui mekanisme pengelolaan atau impor.
4. Mahasiswa tidak melakukan pendaftaran mandiri melalui sistem.
5. DPL memperoleh akses berdasarkan penugasan pembimbingan.
6. Mahasiswa mengisi data aktivitas dan dokumen sesuai ketentuan pelaksanaan.
7. Setiap jenis KKN dapat memiliki perbedaan alur atau ketentuan.
8. Mekanisme kehadiran, monitoring, laporan, dan penilaian masih memerlukan validasi.
9. Integrasi dengan sistem akademik UNUSIA belum termasuk ruang lingkup awal.

---

## 9. Pertanyaan untuk Validasi Proses Bisnis

| ID | Pertanyaan | Pihak Terkait |
|---|---|---|
| Q-BP-001 | Bagaimana alur penyelenggaraan KKN yang saat ini berjalan di UNUSIA? | LPPM |
| Q-BP-002 | Bagaimana mahasiswa ditetapkan menjadi peserta KKN? | LPPM |
| Q-BP-003 | Dari mana sumber data mahasiswa dan dosen diperoleh? | LPPM |
| Q-BP-004 | Bagaimana mekanisme pembentukan kelompok? | LPPM |
| Q-BP-005 | Bagaimana penentuan lokasi dan mitra KKN? | LPPM |
| Q-BP-006 | Bagaimana proses penetapan DPL? | LPPM |
| Q-BP-007 | Apakah program kerja harus diperiksa atau disetujui sebelum dilaksanakan? | LPPM dan DPL |
| Q-BP-008 | Bagaimana mekanisme pencatatan kehadiran mahasiswa? | LPPM dan DPL |
| Q-BP-009 | Bagaimana mekanisme pengisian dan pemeriksaan logbook? | LPPM dan DPL |
| Q-BP-010 | Seberapa sering monitoring dilakukan oleh DPL? | LPPM dan DPL |
| Q-BP-011 | Apa saja jenis laporan yang harus dikumpulkan mahasiswa? | LPPM |
| Q-BP-012 | Bagaimana mekanisme penilaian akhir peserta KKN? | LPPM dan DPL |
| Q-BP-013 | Apakah setiap jenis KKN memiliki alur pelaksanaan yang berbeda? | LPPM |
| Q-BP-014 | Dokumen apa saja yang harus dihasilkan pada setiap tahapan KKN? | LPPM |

---

## 10. Kesimpulan

Rancangan proses bisnis SIM-KKN UNUSIA mencakup keseluruhan tahapan pengelolaan kegiatan KKN, mulai dari persiapan administrasi hingga pengarsipan hasil kegiatan.

Sistem diharapkan dapat mengintegrasikan pengelolaan data peserta, kelompok, lokasi, pembimbingan, aktivitas, laporan, dan penilaian dalam satu platform.

Dokumen ini menjadi dasar untuk menyusun use case dan kebutuhan data sistem. Seluruh proses yang masih berstatus asumsi perlu divalidasi dengan pihak LPPM agar rancangan sistem sesuai dengan kebutuhan dan kebijakan universitas.

**Akhir Dokumen Business Process Analysis SIM-KKN UNUSIA.**