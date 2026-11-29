# Use Case Description
## Sistem Informasi Manajemen Kuliah Kerja Nyata (SIM-KKN) UNUSIA

| Informasi | Keterangan |
|---|---|
| Nama Dokumen | Use Case Description |
| Nama Sistem | SIM-KKN UNUSIA |
| Versi | 1.0 - Draft |
| Status | Draft |
| Tanggal | 27 November 2026 |
| Penyusun | Tim Pengembang |

---

## 1. Pendahuluan

### 1.1 Tujuan

Dokumen Use Case Description menjelaskan interaksi antara aktor dan Sistem Informasi Manajemen Kuliah Kerja Nyata (SIM-KKN) Universitas Nahdlatul Ulama Indonesia (UNUSIA).

Dokumen ini digunakan untuk:
- Mengidentifikasi aktivitas yang dapat dilakukan setiap aktor.
- Menjelaskan tujuan setiap aktivitas dalam sistem.
- Menentukan prasyarat dan kondisi akhir setiap proses.
- Menjelaskan alur utama dan alur alternatif.
- Menjadi dasar penyusunan diagram use case, activity diagram, dan sequence diagram.
- Membantu tim pengembang memahami kebutuhan sistem berdasarkan interaksi pengguna.

### 1.2 Ruang Lingkup

Use case dalam dokumen ini mencakup tiga aktor utama:

1. Admin/LPPM.
2. Dosen Pembimbing Lapangan (DPL).
3. Mahasiswa.

Fitur yang dibahas meliputi autentikasi, pengelolaan data, kepesertaan, kelompok, penempatan, program kerja, kehadiran, logbook, monitoring, laporan, penilaian, pengumuman, dan arsip.

---

## 2. Identifikasi Aktor

| ID Aktor | Aktor | Deskripsi |
|---|---|---|
| ACT-01 | Admin/LPPM | Pengguna yang bertanggung jawab mengelola administrasi dan keseluruhan penyelenggaraan KKN. |
| ACT-02 | DPL | Dosen yang bertugas membimbing, memantau, dan mengevaluasi mahasiswa peserta KKN. |
| ACT-03 | Mahasiswa | Pengguna yang terdaftar sebagai peserta KKN dan melaksanakan kegiatan sesuai ketentuan. |

### 2.1 Admin/LPPM

Admin/LPPM memiliki akses pengelolaan utama terhadap sistem, termasuk:
- Mengelola periode dan jenis KKN.
- Mengelola data mahasiswa dan dosen.
- Mengimpor data peserta.
- Mengelola kelompok dan anggota.
- Mengelola lokasi penempatan.
- Menetapkan DPL.
- Mengelola pengumuman dan dokumen.
- Memantau keseluruhan kegiatan.
- Mengelola laporan, rekapitulasi, dan arsip.

### 2.2 DPL

DPL memiliki akses sesuai penugasan pembimbingan, termasuk:
- Melihat kelompok bimbingan.
- Melihat data mahasiswa bimbingan.
- Memeriksa program kerja.
- Memantau kehadiran.
- Memeriksa logbook.
- Memberikan catatan pembimbingan.
- Melakukan monitoring.
- Memeriksa laporan.
- Memberikan penilaian sesuai kewenangan.

### 2.3 Mahasiswa

Mahasiswa memiliki akses terhadap aktivitas KKN yang berkaitan dengan kepesertaannya, termasuk:
- Melihat informasi KKN.
- Melihat kelompok dan DPL.
- Melihat lokasi penempatan.
- Mengakses pengumuman dan dokumen.
- Mengajukan program kerja.
- Mencatat kehadiran.
- Mengisi logbook.
- Mengirim laporan.
- Melihat catatan pembimbing dan hasil penilaian yang dipublikasikan.

---

## 3. Daftar Use Case

Daftar use case berikut merupakan rancangan awal interaksi pengguna dengan sistem.

| ID | Nama Use Case | Aktor Utama |
|---|---|---|
| UC-01 | Login ke Sistem | Admin/LPPM, DPL, Mahasiswa |
| UC-02 | Mengelola Periode dan Jenis KKN | Admin/LPPM |
| UC-03 | Mengimpor Data Mahasiswa dan Dosen | Admin/LPPM |
| UC-04 | Mengelola Kepesertaan KKN | Admin/LPPM |
| UC-05 | Mengelola Kelompok KKN | Admin/LPPM |
| UC-06 | Mengelola Lokasi dan Penetapan DPL | Admin/LPPM |
| UC-07 | Mengelola Pengumuman dan Dokumen | Admin/LPPM |
| UC-08 | Mengelola Program Kerja | Mahasiswa, DPL |
| UC-09 | Mencatat Kehadiran | Mahasiswa |
| UC-10 | Mengelola Logbook Kegiatan | Mahasiswa, DPL |
| UC-11 | Melakukan Monitoring KKN | DPL |
| UC-12 | Mengelola Laporan Kegiatan | Mahasiswa, DPL |
| UC-13 | Melakukan Penilaian KKN | DPL, Admin/LPPM |
| UC-14 | Melihat Dashboard dan Rekapitulasi | Admin/LPPM, DPL, Mahasiswa |
| UC-15 | Mengelola Arsip KKN | Admin/LPPM |

---

# 4. Deskripsi Detail Use Case

## UC-01 — Login ke Sistem

| Elemen | Deskripsi |
|---|---|
| ID | UC-01 |
| Nama | Login ke Sistem |
| Aktor | Admin/LPPM, DPL, Mahasiswa |
| Tujuan | Memberikan akses kepada pengguna sesuai akun dan hak aksesnya. |
| Prioritas | Must |
| Pemicu | Pengguna membuka halaman login. |

### Prasyarat
- Pengguna telah memiliki akun.
- Akun pengguna telah terdaftar dan aktif.
- Sistem dapat diakses.

### Alur Utama
1. Pengguna membuka halaman login.
2. Sistem menampilkan formulir login.
3. Pengguna memasukkan identitas akun dan kata sandi.
4. Pengguna menekan tombol masuk.
5. Sistem memvalidasi informasi login.
6. Sistem memeriksa status akun dan peran pengguna.
7. Sistem membuat sesi autentikasi.
8. Sistem mengarahkan pengguna ke dashboard sesuai perannya.

### Alur Alternatif
- A1: Jika identitas akun atau kata sandi salah, sistem menampilkan pesan kesalahan.
- A2: Jika akun tidak aktif, sistem menolak akses.
- A3: Jika terjadi gangguan sistem, pengguna mendapatkan informasi bahwa proses login gagal.

### Kondisi Akhir
- Pengguna berhasil masuk dan memperoleh akses sesuai perannya.
- Jika autentikasi gagal, pengguna tetap berada di halaman login.

---

## UC-02 — Mengelola Periode dan Jenis KKN

| Elemen | Deskripsi |
|---|---|
| ID | UC-02 |
| Nama | Mengelola Periode dan Jenis KKN |
| Aktor | Admin/LPPM |
| Tujuan | Mengatur periode dan jenis pelaksanaan KKN. |
| Prioritas | Must |
| Pemicu | Admin/LPPM membuka menu pengelolaan KKN. |

### Prasyarat
- Admin/LPPM telah login.
- Admin/LPPM memiliki hak pengelolaan periode.

### Alur Utama
1. Admin/LPPM membuka menu periode KKN.
2. Sistem menampilkan daftar periode yang tersedia.
3. Admin/LPPM memilih untuk menambahkan atau mengubah periode.
4. Sistem menampilkan formulir pengelolaan periode.
5. Admin/LPPM mengisi informasi periode.
6. Admin/LPPM menentukan jenis atau skema KKN.
7. Admin/LPPM menyimpan perubahan.
8. Sistem memvalidasi data.
9. Sistem menyimpan informasi periode dan jenis KKN.
10. Sistem menampilkan informasi bahwa proses berhasil.

### Alur Alternatif
- A1: Jika terdapat data wajib yang belum diisi, sistem menampilkan validasi.
- A2: Jika periode memiliki data yang tidak sesuai, sistem menolak penyimpanan.
- A3: Jika periode sudah memiliki data kegiatan, perubahan tertentu dapat dibatasi sesuai kewenangan.

### Kondisi Akhir
- Informasi periode dan jenis KKN tersimpan.
- Periode dapat digunakan untuk proses pengelolaan peserta.

---

## UC-03 — Mengimpor Data Mahasiswa dan Dosen

| Elemen | Deskripsi |
|---|---|
| ID | UC-03 |
| Nama | Mengimpor Data Mahasiswa dan Dosen |
| Aktor | Admin/LPPM |
| Tujuan | Memasukkan data mahasiswa dan dosen ke dalam sistem melalui file Excel atau CSV. |
| Prioritas | Must |
| Pemicu | Admin/LPPM membuka fitur impor data. |

### Prasyarat
- Admin/LPPM telah login.
- File data tersedia.
- Periode KKN telah disiapkan apabila proses impor sekaligus berkaitan dengan kepesertaan.

### Alur Utama
1. Admin/LPPM membuka menu impor data.
2. Sistem menampilkan jenis data yang dapat diimpor.
3. Admin/LPPM memilih jenis data.
4. Admin/LPPM mengunggah file Excel atau CSV.
5. Sistem memeriksa format file.
6. Sistem membaca struktur kolom dan isi data.
7. Sistem memvalidasi kelengkapan data.
8. Sistem memeriksa kemungkinan duplikasi.
9. Sistem menampilkan hasil validasi.
10. Admin/LPPM meninjau hasil validasi.
11. Admin/LPPM mengonfirmasi proses impor.
12. Sistem menyimpan data yang valid.
13. Sistem menampilkan ringkasan hasil impor.

### Alur Alternatif
- A1: Jika format file tidak didukung, sistem menampilkan pesan kesalahan.
- A2: Jika struktur kolom tidak sesuai, sistem menampilkan informasi kolom yang perlu diperbaiki.
- A3: Jika terdapat data tidak valid, sistem menampilkan daftar baris bermasalah.
- A4: Jika terdapat data duplikat, sistem memberikan peringatan.
- A5: Jika proses impor gagal, sistem memberikan informasi kegagalan tanpa menganggap data telah berhasil disimpan.

### Kondisi Akhir
- Data yang berhasil divalidasi tersimpan.
- Data yang bermasalah dapat diperbaiki dan diimpor kembali.
- Riwayat proses impor tersedia apabila fitur audit impor diterapkan.

### Catatan
Impor data merupakan mekanisme pengelolaan data peserta, bukan pendaftaran mandiri mahasiswa.

---

## UC-04 — Mengelola Kepesertaan KKN

| Elemen | Deskripsi |
|---|---|
| ID | UC-04 |
| Nama | Mengelola Kepesertaan KKN |
| Aktor | Admin/LPPM |
| Tujuan | Menetapkan dan mengelola mahasiswa yang mengikuti periode KKN tertentu. |
| Prioritas | Must |
| Pemicu | Admin/LPPM membuka menu peserta KKN. |

### Prasyarat
- Admin/LPPM telah login.
- Data mahasiswa tersedia.
- Periode KKN telah dibuat.

### Alur Utama
1. Admin/LPPM memilih periode KKN.
2. Sistem menampilkan daftar mahasiswa yang tersedia.
3. Admin/LPPM memilih mahasiswa yang akan ditetapkan sebagai peserta.
4. Sistem memeriksa kelengkapan data mahasiswa.
5. Sistem memeriksa kemungkinan kepesertaan ganda.
6. Admin/LPPM mengonfirmasi penetapan peserta.
7. Sistem menyimpan data kepesertaan.
8. Sistem menampilkan daftar peserta KKN.

### Alur Alternatif
- A1: Jika data mahasiswa belum lengkap, sistem memberikan peringatan.
- A2: Jika mahasiswa telah terdaftar pada kepesertaan aktif yang bertentangan, sistem menolak atau meminta konfirmasi sesuai aturan.
- A3: Jika periode tidak aktif, sistem membatasi perubahan sesuai kebijakan.

### Kondisi Akhir
- Mahasiswa tercatat sebagai peserta pada periode KKN terkait.
- Data kepesertaan tersedia untuk pembentukan kelompok.

---

## UC-05 — Mengelola Kelompok KKN

| Elemen | Deskripsi |
|---|---|
| ID | UC-05 |
| Nama | Mengelola Kelompok KKN |
| Aktor | Admin/LPPM |
| Tujuan | Membentuk kelompok dan mengatur keanggotaan peserta KKN. |
| Prioritas | Must |
| Pemicu | Admin/LPPM membuka menu kelompok. |

### Prasyarat
- Admin/LPPM telah login.
- Periode KKN tersedia.
- Peserta KKN telah ditetapkan.

### Alur Utama
1. Admin/LPPM membuka menu kelompok.
2. Sistem menampilkan daftar kelompok.
3. Admin/LPPM membuat kelompok baru.
4. Admin/LPPM memasukkan identitas kelompok.
5. Admin/LPPM memilih anggota dari daftar peserta.
6. Sistem memvalidasi status kepesertaan setiap anggota.
7. Sistem memeriksa kemungkinan keanggotaan ganda.
8. Admin/LPPM menentukan ketua kelompok apabila diperlukan.
9. Admin/LPPM menyimpan kelompok.
10. Sistem menyimpan informasi kelompok dan anggota.
11. Sistem menampilkan kelompok yang berhasil dibuat.

### Alur Alternatif
- A1: Jika mahasiswa bukan peserta pada periode tersebut, sistem menolak penambahan anggota.
- A2: Jika mahasiswa telah menjadi anggota kelompok aktif lain pada periode yang sama, sistem memberikan peringatan atau menolak penambahan sesuai aturan.
- A3: Jika jumlah anggota melampaui ketentuan, sistem memberikan peringatan.
- A4: Jika data kelompok belum lengkap, sistem meminta Admin/LPPM melengkapinya.

### Kondisi Akhir
- Kelompok KKN terbentuk.
- Data anggota kelompok tersimpan.

---

## UC-06 — Mengelola Lokasi dan Penetapan DPL

| Elemen | Deskripsi |
|---|---|
| ID | UC-06 |
| Nama | Mengelola Lokasi dan Penetapan DPL |
| Aktor | Admin/LPPM |
| Tujuan | Mengelola lokasi penempatan dan menetapkan DPL untuk kelompok KKN. |
| Prioritas | Must |
| Pemicu | Admin/LPPM membuka menu penempatan. |

### Prasyarat
- Admin/LPPM telah login.
- Kelompok KKN telah tersedia.
- Data dosen tersedia.

### Alur Utama
1. Admin/LPPM membuka menu penempatan.
2. Sistem menampilkan daftar kelompok.
3. Admin/LPPM memilih kelompok yang akan ditempatkan.
4. Admin/LPPM memilih atau memasukkan informasi lokasi.
5. Admin/LPPM memilih dosen pembimbing.
6. Sistem memvalidasi data kelompok, lokasi, dan dosen.
7. Admin/LPPM mengonfirmasi penempatan.
8. Sistem menyimpan hubungan kelompok, lokasi, dan DPL.
9. Sistem menampilkan informasi penempatan.

### Alur Alternatif
- A1: Jika data dosen tidak tersedia, sistem meminta Admin/LPPM melengkapi data dosen.
- A2: Jika lokasi belum terdaftar, Admin/LPPM dapat menambahkan lokasi terlebih dahulu.
- A3: Jika dosen telah mencapai batas penugasan yang dikonfigurasi, sistem memberikan peringatan.
- A4: Jika terjadi perubahan DPL, sistem menyimpan perubahan sesuai mekanisme pengelolaan.

### Kondisi Akhir
- Kelompok memiliki informasi lokasi dan DPL.
- Mahasiswa serta DPL dapat melihat informasi sesuai hak akses.

---

## UC-07 — Mengelola Pengumuman dan Dokumen

| Elemen | Deskripsi |
|---|---|
| ID | UC-07 |
| Nama | Mengelola Pengumuman dan Dokumen |
| Aktor Utama | Admin/LPPM |
| Aktor Pendukung | DPL, Mahasiswa |
| Tujuan | Menyampaikan informasi dan menyediakan dokumen resmi KKN. |
| Prioritas | Should |
| Pemicu | Admin/LPPM membuka menu pengumuman atau dokumen. |

### Prasyarat
- Admin/LPPM telah login.
- Admin/LPPM memiliki kewenangan pengelolaan informasi.

### Alur Utama
1. Admin/LPPM membuka menu pengumuman.
2. Admin/LPPM memilih membuat pengumuman atau mengunggah dokumen.
3. Sistem menampilkan formulir.
4. Admin/LPPM memasukkan judul dan isi informasi.
5. Admin/LPPM menentukan sasaran penerima.
6. Admin/LPPM melampirkan dokumen jika diperlukan.
7. Admin/LPPM menyimpan atau menerbitkan informasi.
8. Sistem menyimpan informasi.
9. Pengguna yang menjadi sasaran dapat mengakses informasi.

### Alur Alternatif
- A1: Jika informasi wajib belum lengkap, sistem menolak penerbitan.
- A2: Jika file tidak sesuai ketentuan, sistem menolak unggahan.
- A3: Jika pengumuman disimpan sebagai draf, informasi belum ditampilkan kepada penerima.

### Kondisi Akhir
- Pengumuman dan dokumen tersimpan.
- Pengguna yang berhak dapat mengakses informasi.

---

## UC-08 — Mengelola Program Kerja

| Elemen | Deskripsi |
|---|---|
| ID | UC-08 |
| Nama | Mengelola Program Kerja |
| Aktor Utama | Mahasiswa |
| Aktor Pendukung | DPL |
| Tujuan | Mengajukan dan memeriksa rencana kegiatan KKN. |
| Prioritas | Must |
| Pemicu | Mahasiswa membuka menu program kerja. |

### Prasyarat
- Mahasiswa telah login.
- Mahasiswa telah terdaftar sebagai peserta KKN.
- Mahasiswa telah tergabung dalam kelompok.
- Kelompok memiliki DPL apabila proses pembimbingan telah ditetapkan.

### Alur Utama
1. Mahasiswa membuka menu program kerja.
2. Sistem menampilkan informasi kelompok.
3. Mahasiswa membuat program kerja.
4. Mahasiswa mengisi nama, deskripsi, tujuan, dan rencana pelaksanaan kegiatan.
5. Mahasiswa menyimpan dan mengirim program kerja.
6. Sistem menyimpan pengajuan.
7. DPL membuka daftar program kerja kelompok bimbingan.
8. DPL memeriksa program kerja.
9. DPL memberikan catatan atau status pemeriksaan.
10. Sistem menyimpan hasil pemeriksaan.
11. Mahasiswa melihat hasil pemeriksaan.

### Alur Alternatif
- A1: Jika informasi program kerja belum lengkap, sistem meminta mahasiswa melengkapi data.
- A2: Jika DPL memberikan catatan revisi, mahasiswa dapat memperbaiki dan mengirim kembali.
- A3: Jika program kerja diterima, status diperbarui sesuai mekanisme yang ditetapkan.

### Kondisi Akhir
- Program kerja tersimpan.
- Status pemeriksaan dan catatan DPL dapat ditelusuri.

---

## UC-09 — Mencatat Kehadiran

| Elemen | Deskripsi |
|---|---|
| ID | UC-09 |
| Nama | Mencatat Kehadiran |
| Aktor Utama | Mahasiswa |
| Aktor Pendukung | DPL, Admin/LPPM |
| Tujuan | Mencatat kehadiran mahasiswa dalam kegiatan KKN. |
| Prioritas | Must |
| Pemicu | Mahasiswa membuka fitur kehadiran. |

### Prasyarat
- Mahasiswa telah login.
- Mahasiswa merupakan peserta KKN aktif.
- Mekanisme pencatatan kehadiran tersedia.

### Alur Utama
1. Mahasiswa membuka fitur kehadiran.
2. Sistem menampilkan informasi jadwal atau sesi kehadiran.
3. Mahasiswa melakukan pencatatan sesuai metode yang disediakan.
4. Sistem memvalidasi data kehadiran.
5. Sistem memeriksa kemungkinan pencatatan ganda.
6. Sistem menyimpan data kehadiran.
7. Sistem menampilkan status pencatatan kepada mahasiswa.

### Alur Alternatif
- A1: Jika waktu pencatatan tidak sesuai, sistem menolak atau memberikan peringatan sesuai konfigurasi.
- A2: Jika data kehadiran telah tercatat, sistem mencegah pencatatan ganda.
- A3: Jika verifikasi lokasi atau metode lain gagal, sistem menampilkan informasi kegagalan.
- A4: Jika mahasiswa tidak hadir, pencatatan izin atau keterangan mengikuti kebijakan LPPM.

### Kondisi Akhir
- Catatan kehadiran tersimpan.
- Data dapat dilihat oleh DPL dan Admin/LPPM sesuai hak akses.

---

## UC-10 — Mengelola Logbook Kegiatan

| Elemen | Deskripsi |
|---|---|
| ID | UC-10 |
| Nama | Mengelola Logbook Kegiatan |
| Aktor Utama | Mahasiswa |
| Aktor Pendukung | DPL |
| Tujuan | Mencatat dan memeriksa aktivitas mahasiswa selama KKN. |
| Prioritas | Must |
| Pemicu | Mahasiswa membuka menu logbook. |

### Prasyarat
- Mahasiswa telah login.
- Mahasiswa telah terdaftar sebagai peserta KKN.
- Mahasiswa telah tergabung dalam kelompok.

### Alur Utama
1. Mahasiswa membuka menu logbook.
2. Sistem menampilkan daftar catatan kegiatan.
3. Mahasiswa membuat catatan baru.
4. Mahasiswa mengisi tanggal dan deskripsi kegiatan.
5. Mahasiswa menambahkan dokumentasi jika diperlukan.
6. Mahasiswa mengirim catatan.
7. Sistem memvalidasi dan menyimpan logbook.
8. DPL membuka logbook mahasiswa bimbingannya.
9. DPL memeriksa catatan kegiatan.
10. DPL memberikan komentar atau umpan balik.
11. Sistem menyimpan hasil pemeriksaan.
12. Mahasiswa melihat catatan DPL.

### Alur Alternatif
- A1: Jika data wajib belum lengkap, sistem menampilkan validasi.
- A2: Jika file dokumentasi tidak memenuhi ketentuan, sistem menolak unggahan.
- A3: Jika DPL meminta perbaikan, mahasiswa memperbarui catatan sesuai kewenangan.
- A4: Jika logbook telah diperiksa, perubahan lanjutan mengikuti aturan penguncian atau revisi yang ditetapkan.

### Kondisi Akhir
- Catatan logbook tersimpan.
- Umpan balik DPL terdokumentasi.
- Riwayat aktivitas dapat ditinjau.

---

## UC-11 — Melakukan Monitoring KKN

| Elemen | Deskripsi |
|---|---|
| ID | UC-11 |
| Nama | Melakukan Monitoring KKN |
| Aktor Utama | DPL |
| Aktor Pendukung | Admin/LPPM |
| Tujuan | Memantau dan mencatat perkembangan pelaksanaan KKN. |
| Prioritas | Must |
| Pemicu | DPL membuka menu monitoring. |

### Prasyarat
- DPL telah login.
- DPL memiliki kelompok bimbingan.
- Data kegiatan kelompok tersedia.

### Alur Utama
1. DPL membuka menu monitoring.
2. Sistem menampilkan kelompok bimbingan.
3. DPL memilih kelompok yang akan dimonitor.
4. Sistem menampilkan informasi program kerja, kehadiran, dan logbook.
5. DPL melakukan monitoring.
6. DPL mencatat hasil pengamatan.
7. DPL mencatat kendala atau rekomendasi jika ditemukan.
8. DPL menyimpan hasil monitoring.
9. Sistem menyimpan catatan monitoring.
10. Admin/LPPM dapat melihat rekapitulasi monitoring sesuai kewenangan.

### Alur Alternatif
- A1: Jika data kelompok tidak ditemukan, sistem menampilkan informasi bahwa kelompok tidak tersedia.
- A2: Jika informasi monitoring belum lengkap, sistem meminta DPL melengkapi data.
- A3: Jika ditemukan kendala, DPL dapat mencatatnya sebagai bagian dari hasil monitoring.

### Kondisi Akhir
- Catatan monitoring tersimpan.
- Perkembangan kelompok dapat dipantau.

---

## UC-12 — Mengelola Laporan Kegiatan

| Elemen | Deskripsi |
|---|---|
| ID | UC-12 |
| Nama | Mengelola Laporan Kegiatan |
| Aktor Utama | Mahasiswa |
| Aktor Pendukung | DPL, Admin/LPPM |
| Tujuan | Mengirim, memeriksa, dan mengelola laporan hasil pelaksanaan KKN. |
| Prioritas | Must |
| Pemicu | Mahasiswa membuka menu laporan. |

### Prasyarat
- Mahasiswa telah login.
- Mahasiswa terdaftar sebagai peserta KKN.
- Jenis laporan dan ketentuan pengumpulan telah tersedia.

### Alur Utama
1. Mahasiswa membuka menu laporan.
2. Sistem menampilkan jenis laporan yang harus dikumpulkan.
3. Mahasiswa memilih jenis laporan.
4. Mahasiswa mengunggah dokumen.
5. Sistem memvalidasi format dan kelengkapan dasar berkas.
6. Mahasiswa mengirim laporan.
7. Sistem menyimpan laporan dan waktu pengumpulan.
8. DPL membuka laporan kelompok bimbingannya.
9. DPL memeriksa laporan.
10. DPL memberikan status dan catatan pemeriksaan.
11. Sistem menyimpan hasil pemeriksaan.
12. Mahasiswa melihat status laporan.

### Alur Alternatif
- A1: Jika format file tidak sesuai, sistem menolak unggahan.
- A2: Jika laporan perlu diperbaiki, sistem menampilkan catatan revisi.
- A3: Mahasiswa memperbaiki dan mengirim ulang laporan.
- A4: Jika laporan diterima, status diperbarui menjadi diterima sesuai alur yang ditetapkan.

### Kondisi Akhir
- Laporan tersimpan.
- Status pemeriksaan dapat diketahui.
- Riwayat pengumpulan dan revisi tersedia sesuai fitur yang diterapkan.

---

## UC-13 — Melakukan Penilaian KKN

| Elemen | Deskripsi |
|---|---|
| ID | UC-13 |
| Nama | Melakukan Penilaian KKN |
| Aktor Utama | DPL |
| Aktor Pendukung | Admin/LPPM, Mahasiswa |
| Tujuan | Mencatat hasil evaluasi dan penilaian mahasiswa KKN. |
| Prioritas | Must |
| Pemicu | DPL membuka menu penilaian. |

### Prasyarat
- DPL telah login.
- DPL memiliki penugasan kelompok.
- Komponen dan ketentuan penilaian telah dikonfigurasi.
- Data yang diperlukan untuk penilaian tersedia.

### Alur Utama
1. DPL membuka menu penilaian.
2. Sistem menampilkan kelompok dan mahasiswa bimbingan.
3. DPL memilih mahasiswa atau kelompok yang akan dinilai.
4. Sistem menampilkan komponen penilaian.
5. DPL memasukkan nilai sesuai komponen.
6. Sistem memvalidasi kelengkapan dan rentang nilai.
7. DPL menyimpan penilaian.
8. Sistem menyimpan hasil penilaian.
9. Admin/LPPM melakukan pemeriksaan atau rekapitulasi apabila diperlukan.
10. Hasil penilaian dipublikasikan sesuai kewenangan.
11. Mahasiswa melihat nilai yang telah dipublikasikan.

### Alur Alternatif
- A1: Jika komponen penilaian belum lengkap, sistem meminta DPL melengkapinya.
- A2: Jika nilai berada di luar rentang yang ditentukan, sistem menolak penyimpanan.
- A3: Jika nilai perlu diubah setelah disimpan, perubahan harus mengikuti mekanisme kewenangan dan pencatatan riwayat.
- A4: Jika nilai belum dipublikasikan, mahasiswa belum dapat melihat hasilnya.

### Kondisi Akhir
- Nilai tersimpan.
- Hasil penilaian dapat direkapitulasi.
- Mahasiswa dapat melihat nilai setelah dipublikasikan.

### Catatan
Komponen, bobot, skala, dan mekanisme penilaian akhir masih menunggu validasi LPPM.

---

## UC-14 — Melihat Dashboard dan Rekapitulasi

| Elemen | Deskripsi |
|---|---|
| ID | UC-14 |
| Nama | Melihat Dashboard dan Rekapitulasi |
| Aktor | Admin/LPPM, DPL, Mahasiswa |
| Tujuan | Menampilkan informasi dan ringkasan kegiatan sesuai peran pengguna. |
| Prioritas | Must |
| Pemicu | Pengguna berhasil login atau membuka menu dashboard. |

### Prasyarat
- Pengguna telah login.
- Data yang akan ditampilkan tersedia.

### Alur Utama
1. Pengguna membuka dashboard.
2. Sistem mengidentifikasi peran pengguna.
3. Sistem mengambil data sesuai kewenangan pengguna.
4. Sistem menyajikan informasi dalam bentuk ringkasan.
5. Pengguna memilih informasi lebih lanjut apabila tersedia.

### Perbedaan Informasi Berdasarkan Peran

**Admin/LPPM:**
- Jumlah peserta KKN.
- Jumlah kelompok.
- Jumlah DPL.
- Distribusi lokasi penempatan.
- Rekapitulasi kehadiran.
- Status laporan.
- Ringkasan penilaian.

**DPL:**
- Daftar kelompok bimbingan.
- Jumlah mahasiswa bimbingan.
- Ringkasan kehadiran.
- Aktivitas logbook.
- Status program kerja dan laporan.
- Catatan monitoring.

**Mahasiswa:**
- Informasi periode dan jenis KKN.
- Informasi kelompok dan DPL.
- Informasi lokasi penempatan.
- Status program kerja.
- Ringkasan kehadiran.
- Status logbook dan laporan.
- Pengumuman.

### Alur Alternatif
- A1: Jika data belum tersedia, sistem menampilkan informasi kosong.
- A2: Jika pengguna tidak memiliki akses terhadap data tertentu, sistem tidak menampilkan informasi tersebut.

### Kondisi Akhir
- Pengguna memperoleh informasi yang sesuai dengan perannya.

---

## UC-15 — Mengelola Arsip KKN

| Elemen | Deskripsi |
|---|---|
| ID | UC-15 |
| Nama | Mengelola Arsip KKN |
| Aktor | Admin/LPPM |
| Tujuan | Menyimpan dan mengakses kembali data historis penyelenggaraan KKN. |
| Prioritas | Should |
| Pemicu | Admin/LPPM membuka menu arsip. |

### Prasyarat
- Admin/LPPM telah login.
- Data periode KKN tersedia.
- Periode telah memenuhi ketentuan untuk diarsipkan.

### Alur Utama
1. Admin/LPPM membuka menu arsip.
2. Sistem menampilkan daftar periode KKN.
3. Admin/LPPM memilih periode yang telah selesai.
4. Sistem menampilkan ringkasan data periode.
5. Admin/LPPM memeriksa kelengkapan data.
6. Admin/LPPM menjalankan proses pengarsipan jika diizinkan.
7. Sistem menyimpan status arsip.
8. Sistem mempertahankan keterkaitan data historis.
9. Admin/LPPM dapat mencari dan melihat arsip sesuai kewenangan.

### Alur Alternatif
- A1: Jika periode belum memenuhi syarat pengarsipan, sistem memberikan peringatan.
- A2: Jika data belum lengkap, sistem meminta pemeriksaan lebih lanjut.
- A3: Jika pengguna tidak memiliki hak akses, sistem menolak tindakan.

### Kondisi Akhir
- Data periode tersimpan sebagai arsip.
- Data historis dapat diakses kembali sesuai kewenangan.

---

## 5. Hubungan Antar Use Case

Beberapa use case memiliki keterkaitan atau ketergantungan proses.

| Use Case | Keterkaitan |
|---|---|
| UC-01 Login | Menjadi prasyarat untuk seluruh aktivitas pengguna. |
| UC-02 Periode dan Jenis KKN | Menjadi dasar pengelolaan kepesertaan. |
| UC-03 Impor Data | Menyediakan data mahasiswa dan dosen. |
| UC-04 Kepesertaan | Menjadi dasar pembentukan kelompok. |
| UC-05 Kelompok | Menjadi dasar penempatan dan pembimbingan. |
| UC-06 Penempatan dan DPL | Menentukan hubungan kelompok, lokasi, dan pembimbing. |
| UC-08 Program Kerja | Menjadi salah satu sumber informasi monitoring. |
| UC-09 Kehadiran | Menyediakan data untuk monitoring dan evaluasi. |
| UC-10 Logbook | Menyediakan catatan aktivitas untuk monitoring. |
| UC-11 Monitoring | Menggunakan data aktivitas dan perkembangan kelompok. |
| UC-12 Laporan | Menjadi salah satu bahan evaluasi. |
| UC-13 Penilaian | Menghasilkan data evaluasi peserta. |
| UC-14 Dashboard | Menyajikan ringkasan data dari beberapa proses. |
| UC-15 Arsip | Menyimpan data periode yang telah selesai. |

---

## 6. Matriks Aktor dan Use Case

Keterangan:
- ✓ = Aktor terlibat dalam use case.
- – = Tidak terlibat secara langsung.

| Use Case | Admin/LPPM | DPL | Mahasiswa |
|---|:---:|:---:|:---:|
| UC-01 Login | ✓ | ✓ | ✓ |
| UC-02 Periode dan Jenis KKN | ✓ | – | – |
| UC-03 Impor Data | ✓ | – | – |
| UC-04 Kepesertaan | ✓ | – | – |
| UC-05 Kelompok | ✓ | – | – |
| UC-06 Lokasi dan DPL | ✓ | – | – |
| UC-07 Pengumuman dan Dokumen | ✓ | – | ✓* |
| UC-08 Program Kerja | – | ✓ | ✓ |
| UC-09 Kehadiran | – | ✓* | ✓ |
| UC-10 Logbook | – | ✓ | ✓ |
| UC-11 Monitoring | ✓* | ✓ | – |
| UC-12 Laporan | ✓* | ✓ | ✓ |
| UC-13 Penilaian | ✓* | ✓ | ✓* |
| UC-14 Dashboard | ✓ | ✓ | ✓ |
| UC-15 Arsip | ✓ | – | – |

Keterangan tambahan:
- ✓* = Keterlibatan terbatas, misalnya melihat data, melakukan rekapitulasi, atau mengakses informasi sesuai hak akses.
- Pada UC-07, mahasiswa dan DPL merupakan penerima informasi, bukan pengelola pengumuman utama.

---

## 7. Aturan Validasi dan Keamanan Use Case

Setiap use case harus memperhatikan ketentuan berikut:

1. Pengguna harus terautentikasi sebelum mengakses fitur yang memerlukan login.
2. Sistem harus memeriksa hak akses sebelum menjalankan tindakan.
3. Data yang dimasukkan pengguna harus divalidasi.
4. Pengguna tidak boleh mengakses data di luar kewenangannya.
5. Proses perubahan data penting harus dapat ditelusuri.
6. Proses unggah file harus memeriksa jenis, ukuran, dan keamanan file sesuai ketentuan sistem.
7. Kegagalan proses harus menghasilkan informasi yang dapat dipahami pengguna.
8. Proses penyimpanan data harus menjaga konsistensi dan mencegah duplikasi yang tidak diizinkan.

---

## 8. Asumsi dan Batasan

1. Sistem memiliki tiga aktor utama: Admin/LPPM, DPL, dan Mahasiswa.
2. Akun pengguna dibuat atau disediakan melalui mekanisme administrasi.
3. Mahasiswa tidak melakukan pendaftaran mandiri KKN melalui sistem.
4. Data peserta berasal dari pengelolaan Admin/LPPM.
5. DPL hanya mengakses data kelompok bimbingannya, kecuali diberikan kewenangan tambahan.
6. Mahasiswa hanya mengakses informasi yang berkaitan dengan kepesertaannya.
7. Proses persetujuan program kerja dan laporan masih memerlukan validasi.
8. Mekanisme kehadiran belum ditentukan.
9. Komponen penilaian belum ditetapkan secara resmi.
10. Pengelolaan arsip mengikuti kebijakan penyimpanan data yang berlaku.

---

## 9. Pertanyaan Terbuka

| ID | Pertanyaan | Pihak Terkait |
|---|---|---|
| Q-UC-001 | Apakah terdapat peran tambahan selain Admin/LPPM, DPL, dan Mahasiswa? | LPPM |
| Q-UC-002 | Apakah mahasiswa dapat mengubah sebagian data profil? | LPPM |
| Q-UC-003 | Apakah program kerja wajib mendapatkan persetujuan DPL? | LPPM dan DPL |
| Q-UC-004 | Apakah pencatatan kehadiran dilakukan setiap hari atau berdasarkan jadwal kegiatan? | LPPM |
| Q-UC-005 | Apakah logbook dibuat secara individu atau kelompok? | LPPM dan DPL |
| Q-UC-006 | Apakah laporan dikumpulkan secara individu, kelompok, atau keduanya? | LPPM |
| Q-UC-007 | Apakah DPL memiliki kewenangan untuk mengubah nilai setelah disimpan? | LPPM |
| Q-UC-008 | Apakah hasil penilaian harus disetujui Admin/LPPM sebelum dipublikasikan? | LPPM |
| Q-UC-009 | Apakah sistem membutuhkan fitur komunikasi langsung antara mahasiswa dan DPL? | LPPM |
| Q-UC-010 | Apakah setiap jenis KKN memiliki use case tambahan yang berbeda? | LPPM |

---

## 10. Kesimpulan

Dokumen Use Case Description mendefinisikan interaksi utama antara Admin/LPPM, DPL, dan Mahasiswa dengan SIM-KKN UNUSIA.

Lima belas use case yang telah diidentifikasi menjadi dasar untuk menyusun diagram use case dan diagram aktivitas. Deskripsi ini juga membantu memastikan bahwa fitur sistem dikembangkan berdasarkan kebutuhan masing-masing pengguna.

Dokumen ini masih berstatus Draft. Setiap proses yang berkaitan dengan kebijakan operasional KKN perlu divalidasi dengan pihak LPPM sebelum ditetapkan sebagai kebutuhan final.

**Akhir Dokumen Use Case Description SIM-KKN UNUSIA.**