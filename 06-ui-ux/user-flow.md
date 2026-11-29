
# User Flow SIM-KKN UNUSIA

## 1. Informasi Dokumen

| Atribut | Keterangan |
|---|---|
| Nama Sistem | Sistem Informasi Manajemen KKN UNUSIA |
| Nama Dokumen | User Flow |
| Versi | 1.0 |
| Status | Draft |
| Modul | UI/UX Design |
| Institusi | Universitas Nahdlatul Ulama Indonesia |

---

## 2. Tujuan

Dokumen User Flow menjelaskan perjalanan pengguna ketika berinteraksi dengan Sistem Informasi Manajemen KKN (SIM-KKN) UNUSIA.

Dokumen ini menjadi acuan awal dalam merancang struktur navigasi, halaman, komponen antarmuka, dan interaksi pengguna.

User Flow disusun berdasarkan tiga aktor utama:

1. Admin/LPPM.
2. Dosen Pembimbing Lapangan (DPL).
3. Mahasiswa peserta KKN.

---

## 3. Prinsip Perancangan User Flow

Perancangan alur pengguna memperhatikan prinsip berikut:

- Navigasi mudah dipahami.
- Setiap pengguna hanya melihat fitur sesuai hak aksesnya.
- Proses utama dapat dilakukan dengan langkah yang efisien.
- Sistem memberikan informasi ketika proses berhasil atau gagal.
- Data penting harus ditampilkan secara jelas.
- Tampilan harus responsif untuk desktop, tablet, dan perangkat mobile.
- Pengguna dapat mengetahui posisi mereka di dalam sistem.

---

## 4. Alur Umum Penggunaan Sistem

Seluruh pengguna mengikuti alur umum berikut:

1. Pengguna membuka halaman SIM-KKN.
2. Sistem menampilkan halaman login.
3. Pengguna memasukkan email dan password.
4. Sistem memvalidasi kredensial.
5. Sistem memeriksa status akun dan hak akses.
6. Jika valid, pengguna diarahkan ke dashboard berdasarkan role.
7. Pengguna mengakses fitur sesuai kewenangannya.
8. Pengguna melakukan logout setelah selesai.

### Kondisi Alternatif

- Jika email atau password salah, sistem menampilkan pesan kesalahan.
- Jika akun tidak aktif, akses ditolak.
- Jika sesi berakhir, pengguna diarahkan kembali ke halaman login.
- Jika pengguna tidak memiliki izin, sistem menampilkan halaman akses ditolak.

---

## 5. User Flow Admin/LPPM

### 5.1 Dashboard Admin

Tujuan:
Memberikan gambaran umum pelaksanaan KKN dan akses ke seluruh fungsi administrasi.

Alur:

1. Admin login.
2. Sistem menampilkan Dashboard Admin.
3. Admin melihat ringkasan:
   - Periode KKN aktif.
   - Jumlah peserta.
   - Jumlah kelompok.
   - Jumlah DPL.
   - Jumlah lokasi penempatan.
   - Status laporan.
   - Ringkasan aktivitas.
4. Admin memilih menu yang ingin dikelola.

### 5.2 Pengelolaan Periode dan Jenis KKN

Alur:

1. Admin membuka menu Periode KKN.
2. Sistem menampilkan daftar periode.
3. Admin memilih tambah atau ubah periode.
4. Admin mengisi informasi periode.
5. Sistem memvalidasi data.
6. Admin menyimpan perubahan.
7. Sistem menampilkan notifikasi hasil penyimpanan.

### 5.3 Import Data Mahasiswa dan Dosen

Alur:

1. Admin membuka menu Data Akademik.
2. Admin memilih Data Mahasiswa atau Data Dosen.
3. Admin membuka fitur Import.
4. Sistem menyediakan template Excel/CSV.
5. Admin mengunduh template.
6. Admin mengisi data sesuai format.
7. Admin mengunggah file.
8. Sistem memvalidasi format dan isi data.
9. Sistem menampilkan pratinjau hasil validasi.
10. Admin memeriksa data.
11. Admin mengonfirmasi proses import.
12. Sistem menyimpan data.
13. Sistem menampilkan ringkasan hasil import.

### 5.4 Pengelolaan Peserta KKN

Alur:

1. Admin membuka menu Peserta KKN.
2. Sistem menampilkan daftar mahasiswa.
3. Admin memilih periode dan jenis KKN.
4. Admin memilih mahasiswa yang akan ditetapkan sebagai peserta.
5. Sistem memeriksa kelayakan data berdasarkan aturan yang berlaku.
6. Admin mengonfirmasi penetapan peserta.
7. Sistem menyimpan data peserta.
8. Sistem menampilkan hasil penetapan.

Catatan:
Penetapan peserta dilakukan oleh Admin/LPPM. Mahasiswa tidak melakukan pendaftaran mandiri melalui sistem.

### 5.5 Pengelolaan Kelompok

Alur:

1. Admin membuka menu Kelompok KKN.
2. Sistem menampilkan kelompok berdasarkan periode.
3. Admin membuat kelompok baru.
4. Admin mengisi nama atau kode kelompok.
5. Admin memilih anggota dari daftar peserta.
6. Admin menentukan ketua kelompok.
7. Sistem memvalidasi keanggotaan.
8. Admin menyimpan kelompok.
9. Sistem menampilkan detail kelompok.

### 5.6 Pengelolaan Lokasi dan DPL

Alur:

1. Admin membuka menu Penempatan.
2. Admin memilih periode KKN.
3. Admin memilih kelompok.
4. Admin menentukan lokasi KKN.
5. Admin menentukan DPL.
6. Sistem memeriksa kelengkapan penempatan.
7. Admin menyimpan penempatan.
8. Sistem memperbarui informasi kelompok.

### 5.7 Pengelolaan Pengumuman dan Dokumen

Alur:

1. Admin membuka menu Informasi.
2. Admin memilih Pengumuman atau Dokumen.
3. Admin mengisi judul dan isi informasi.
4. Jika dokumen, Admin mengunggah file.
5. Admin menentukan periode atau sasaran informasi.
6. Admin menerbitkan informasi.
7. Sistem menampilkan informasi kepada pengguna yang berhak.

### 5.8 Monitoring Administrasi dan Laporan

Alur:

1. Admin membuka menu Monitoring atau Laporan.
2. Admin memilih periode KKN.
3. Sistem menampilkan status kegiatan dan laporan.
4. Admin memeriksa progres setiap kelompok.
5. Admin membuka detail jika diperlukan.
6. Admin melakukan tindak lanjut sesuai kewenangan.
7. Sistem memperbarui status informasi.

### 5.9 Dashboard, Rekapitulasi, dan Arsip

Alur:

1. Admin membuka menu Rekapitulasi.
2. Admin memilih periode KKN.
3. Sistem menampilkan statistik dan data pelaksanaan.
4. Admin memilih jenis laporan.
5. Admin mengekspor data jika diperlukan.
6. Setelah periode selesai, Admin mengelola arsip.
7. Sistem menyimpan informasi historis.

---

## 6. User Flow DPL

### 6.1 Dashboard DPL

Tujuan:
Memberikan informasi mengenai mahasiswa dan kelompok yang menjadi tanggung jawab DPL.

Alur:

1. DPL login.
2. Sistem menampilkan Dashboard DPL.
3. DPL melihat:
   - Daftar kelompok bimbingan.
   - Jumlah mahasiswa bimbingan.
   - Lokasi KKN.
   - Progres program kerja.
   - Aktivitas logbook.
   - Status laporan.
   - Informasi monitoring.
4. DPL memilih kelompok yang ingin diperiksa.

### 6.2 Melihat Detail Kelompok

Alur:

1. DPL membuka menu Kelompok Bimbingan.
2. Sistem menampilkan daftar kelompok.
3. DPL memilih salah satu kelompok.
4. Sistem menampilkan informasi kelompok.
5. DPL melihat anggota, lokasi, program kerja, dan aktivitas.

### 6.3 Monitoring Kegiatan

Alur:

1. DPL membuka menu Monitoring.
2. DPL memilih kelompok.
3. Sistem menampilkan aktivitas kelompok.
4. DPL memeriksa program kerja dan logbook.
5. DPL memberikan catatan atau rekomendasi.
6. DPL menyimpan hasil monitoring.
7. Sistem memperbarui riwayat monitoring.

### 6.4 Pemeriksaan Logbook

Alur:

1. DPL membuka menu Logbook.
2. DPL memilih mahasiswa atau kelompok.
3. Sistem menampilkan daftar logbook.
4. DPL membuka detail aktivitas.
5. DPL memberikan tanggapan atau catatan.
6. DPL menyimpan hasil pemeriksaan.
7. Sistem memperbarui status pemeriksaan.

### 6.5 Pemeriksaan Laporan

Alur:

1. DPL membuka menu Laporan.
2. Sistem menampilkan laporan yang perlu diperiksa.
3. DPL membuka dokumen laporan.
4. DPL memeriksa isi laporan.
5. DPL memberikan catatan revisi atau persetujuan.
6. Sistem menyimpan hasil pemeriksaan.

### 6.6 Penilaian Mahasiswa

Alur:

1. DPL membuka menu Penilaian.
2. DPL memilih periode dan kelompok.
3. Sistem menampilkan daftar mahasiswa bimbingan.
4. DPL memilih mahasiswa.
5. DPL mengisi komponen penilaian sesuai ketentuan.
6. Sistem memvalidasi nilai.
7. DPL menyimpan penilaian.
8. Sistem menampilkan hasil penilaian.

Catatan:
Komponen, bobot, mekanisme pengesahan, dan publikasi nilai harus mengikuti kebijakan LPPM.

---

## 7. User Flow Mahasiswa

### 7.1 Dashboard Mahasiswa

Tujuan:
Memberikan informasi mengenai pelaksanaan KKN yang sedang diikuti mahasiswa.

Alur:

1. Mahasiswa login.
2. Sistem menampilkan Dashboard Mahasiswa.
3. Mahasiswa melihat:
   - Informasi periode KKN.
   - Jenis KKN.
   - Informasi kelompok.
   - Nama ketua kelompok.
   - Nama DPL.
   - Lokasi KKN.
   - Pengumuman terbaru.
   - Progres kegiatan.
   - Status logbook dan laporan.
4. Mahasiswa memilih fitur yang diperlukan.

### 7.2 Melihat Informasi KKN

Alur:

1. Mahasiswa membuka menu Informasi KKN.
2. Sistem menampilkan detail periode.
3. Mahasiswa melihat jadwal dan informasi kegiatan.
4. Mahasiswa membuka pengumuman atau dokumen.
5. Mahasiswa mengunduh dokumen jika tersedia.

### 7.3 Melihat Kelompok dan Penempatan

Alur:

1. Mahasiswa membuka menu Kelompok Saya.
2. Sistem menampilkan informasi kelompok.
3. Mahasiswa melihat anggota kelompok.
4. Mahasiswa melihat lokasi KKN.
5. Mahasiswa melihat informasi DPL.

### 7.4 Mengelola Program Kerja

Alur:

1. Mahasiswa membuka menu Program Kerja.
2. Sistem menampilkan program kerja kelompok.
3. Mahasiswa membuat atau memperbarui usulan program kerja.
4. Mahasiswa mengisi informasi kegiatan.
5. Mahasiswa menyimpan atau mengirim usulan.
6. DPL memeriksa usulan sesuai kewenangannya.
7. Sistem memperbarui status program kerja.

### 7.5 Mencatat Kehadiran

Alur:

1. Mahasiswa membuka menu Kehadiran.
2. Sistem menampilkan jadwal atau sesi kehadiran.
3. Mahasiswa melakukan pencatatan kehadiran sesuai metode yang ditetapkan.
4. Sistem memvalidasi permintaan.
5. Sistem menyimpan catatan kehadiran.
6. Mahasiswa melihat status kehadiran.

Catatan:
Metode kehadiran, misalnya QR Code, lokasi GPS, atau metode manual, belum ditetapkan.

### 7.6 Mengisi Logbook

Alur:

1. Mahasiswa membuka menu Logbook.
2. Mahasiswa memilih tambah aktivitas.
3. Mahasiswa mengisi tanggal kegiatan.
4. Mahasiswa mengisi judul dan deskripsi aktivitas.
5. Mahasiswa melampirkan dokumentasi jika diperlukan.
6. Mahasiswa menyimpan logbook.
7. Sistem menyimpan catatan aktivitas.
8. DPL dapat memeriksa logbook.

### 7.7 Mengumpulkan Laporan

Alur:

1. Mahasiswa membuka menu Laporan.
2. Mahasiswa memilih jenis laporan.
3. Mahasiswa mengunggah dokumen.
4. Sistem memvalidasi format dan ukuran file.
5. Mahasiswa mengirim laporan.
6. Sistem menyimpan laporan.
7. DPL melakukan pemeriksaan.
8. Mahasiswa melihat status pemeriksaan.

### 7.8 Melihat Penilaian

Alur:

1. Mahasiswa membuka menu Nilai.
2. Sistem memeriksa apakah nilai telah dipublikasikan.
3. Jika sudah, sistem menampilkan hasil penilaian.
4. Jika belum, sistem menampilkan status bahwa nilai belum tersedia.

---

## 8. Ringkasan Navigasi Berdasarkan Role

### Admin/LPPM

- Dashboard
- Periode KKN
- Jenis KKN
- Data Mahasiswa
- Data Dosen
- Peserta KKN
- Kelompok KKN
- Lokasi KKN
- Penempatan DPL
- Pengumuman
- Dokumen
- Monitoring
- Laporan
- Rekapitulasi
- Arsip
- Pengaturan Akun

### DPL

- Dashboard
- Kelompok Bimbingan
- Program Kerja
- Kehadiran
- Logbook
- Monitoring
- Laporan
- Penilaian
- Pengumuman
- Profil Akun

### Mahasiswa

- Dashboard
- Informasi KKN
- Kelompok Saya
- Program Kerja
- Kehadiran
- Logbook
- Laporan
- Nilai
- Pengumuman
- Profil Akun

---

## 9. Prinsip Navigasi dan Pengalaman Pengguna

1. Setiap role memiliki dashboard tersendiri.
2. Sidebar menampilkan menu sesuai hak akses.
3. Informasi penting ditampilkan di bagian atas dashboard.
4. Tabel data menyediakan pencarian, filter, dan pagination jika diperlukan.
5. Formulir memberikan validasi sebelum data disimpan.
6. Proses penting menyediakan konfirmasi.
7. Status data menggunakan label yang konsisten.
8. Tampilan mobile mengutamakan akses informasi dan aktivitas utama.

---

## 10. Asumsi dan Hal yang Perlu Divalidasi

| ID | Pertanyaan | Status |
|---|---|---|
| UF-001 | Apakah mahasiswa dapat mengubah data profil? | Perlu validasi |
| UF-002 | Apakah DPL dapat menyetujui program kerja? | Perlu validasi |
| UF-003 | Apakah kehadiran menggunakan QR Code atau GPS? | Belum ditentukan |
| UF-004 | Apakah logbook memerlukan persetujuan DPL? | Perlu validasi |
| UF-005 | Apakah laporan dikumpulkan individu atau kelompok? | Perlu validasi |
| UF-006 | Apakah mahasiswa dapat melihat nilai secara langsung? | Perlu validasi |
| UF-007 | Apakah mahasiswa menerima notifikasi otomatis? | Perlu validasi |
| UF-008 | Apakah DPL dapat mengubah nilai setelah disimpan? | Perlu validasi |

---

## 11. Kesimpulan

User Flow SIM-KKN UNUSIA dirancang untuk memetakan interaksi Admin/LPPM, DPL, dan Mahasiswa terhadap fitur sistem.

Dokumen ini menjadi dasar penyusunan wireframe dan prototype UI/UX.

Seluruh alur masih berstatus rancangan awal dan harus divalidasi melalui diskusi dengan pihak LPPM sebelum ditetapkan sebagai alur operasional resmi.
