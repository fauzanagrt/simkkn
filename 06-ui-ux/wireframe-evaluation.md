
# Wireframe Evaluation

## 1. Tujuan Evaluasi

Evaluasi dilakukan untuk memastikan bahwa rancangan wireframe SIM-KKN UNUSIA:
- Memenuhi kebutuhan fungsional sistem.
- Sesuai dengan hak akses setiap pengguna.
- Memiliki alur navigasi yang jelas.
- Memiliki konsistensi UI/UX.
- Mendukung proses bisnis KKN.
- Siap dikembangkan menjadi high-fidelity UI.

## 2. Cakupan Evaluasi Tahap 1

| ID | Halaman | Status |
|---|---|---|
| WF-001 | Login | Perlu penyempurnaan |
| WF-002 | Dashboard Admin/LPPM | Perlu penyempurnaan |
| WF-003 | Dashboard DPL | Perlu penyempurnaan |
| WF-004 | Dashboard Mahasiswa | Perlu penyempurnaan |
| WF-005 | Manajemen Periode KKN | Perlu penyempurnaan |
| WF-006 | Manajemen Jenis KKN | Perlu penyempurnaan |

## 3. Temuan Evaluasi

### WF-001 — Login
- Perjelas mekanisme autentikasi berdasarkan role.
- Tambahkan validasi dan penanganan kesalahan.
- Tambahkan alur reset password.
- Evaluasi kebutuhan SSO.

### WF-002 — Dashboard Admin/LPPM
- Tambahkan daftar tugas dan perhatian.
- Perjelas sumber data statistik.
- Tambahkan filter periode.

### WF-003 — Dashboard DPL
- Tambahkan antrean tugas pembimbingan.
- Batasi data berdasarkan kelompok bimbingan.
- Tampilkan tenggat dan jadwal monitoring.

### WF-004 — Dashboard Mahasiswa
- Definisikan perhitungan progres.
- Tambahkan daftar tugas dan tenggat.
- Batasi data berdasarkan kepesertaan mahasiswa.

### WF-005 — Manajemen Periode KKN
- Definisikan siklus hidup periode.
- Validasi rentang tanggal.
- Batasi perubahan periode yang telah berjalan.
- Tentukan dukungan periode bersamaan.

### WF-006 — Manajemen Jenis KKN
- Tambahkan kode jenis KKN.
- Perjelas relasi jenis KKN dan periode.
- Evaluasi konfigurasi khusus setiap jenis KKN.

## 4. Status Validasi

Seluruh temuan pada tahap ini masih merupakan rekomendasi desain awal dan memerlukan validasi dengan pihak LPPM UNUSIA.

## 5. Kesimpulan

Enam wireframe tahap pertama telah dievaluasi.
Seluruh halaman memiliki fungsi utama yang sudah tergambarkan,
tetapi belum dinyatakan final dan masih membutuhkan penyempurnaan.


# Tahap 2 — Evaluasi Manajemen Data dan Penempatan KKN

## Cakupan Evaluasi

| ID | Halaman | Status |
|---|---|---|
| WF-007 | Import Data Mahasiswa dan Dosen | Perlu penyempurnaan |
| WF-008 | Manajemen Data Mahasiswa | Perlu penyempurnaan |
| WF-009 | Manajemen Data Dosen | Perlu penyempurnaan |
| WF-010 | Manajemen Peserta KKN | Perlu penyempurnaan |
| WF-011 | Manajemen Kelompok KKN | Perlu penyempurnaan |
| WF-012 | Manajemen Lokasi dan Penempatan | Perlu penyempurnaan |

## Temuan Utama

### WF-007 — Import Data
- Tambahkan validasi file dan kolom.
- Tambahkan preview data.
- Tambahkan deteksi duplikasi.
- Tambahkan laporan hasil import.
- Hindari penimpaan data otomatis.

### WF-008 — Data Mahasiswa
- Pisahkan master mahasiswa dari kepesertaan KKN.
- Tambahkan riwayat kepesertaan.
- Batasi perubahan identitas akademik.
- Tambahkan audit log.

### WF-009 — Data Dosen
- Pisahkan master dosen dari penugasan DPL.
- Tambahkan riwayat penugasan.
- Tampilkan periode dan kelompok bimbingan.
- Batasi penghapusan data dosen yang telah digunakan.

### WF-010 — Peserta KKN
- Hubungkan peserta dengan periode KKN.
- Tambahkan verifikasi kelayakan.
- Cegah peserta ganda.
- Tambahkan riwayat pembatalan.

### WF-011 — Kelompok KKN
- Validasi anggota kelompok.
- Validasi ketua kelompok.
- Hubungkan penugasan DPL dengan periode.
- Tambahkan riwayat perubahan anggota.
- Jadikan pembagian otomatis sebagai fitur opsional.

### WF-012 — Lokasi dan Penempatan
- Pisahkan master lokasi dan transaksi penempatan.
- Tambahkan kode lokasi.
- Hubungkan penempatan dengan periode.
- Validasi kuota lokasi.
- Tambahkan riwayat perpindahan.

## Temuan Lintas Modul

1. Master mahasiswa berbeda dengan peserta KKN.
2. Master dosen berbeda dengan penugasan DPL.
3. Peserta harus terhubung dengan periode KKN.
4. Anggota kelompok harus merupakan peserta pada periode terkait.
5. Penempatan harus menghubungkan kelompok, lokasi, dan periode.
6. Perubahan data penting harus dapat ditelusuri.

## Kesimpulan

Tahap 2 telah dievaluasi secara konseptual.
Seluruh enam wireframe masih memerlukan penyempurnaan,
khususnya pada integritas data dan hubungan antarentitas.

Seluruh temuan masih memerlukan validasi dengan LPPM UNUSIA.


# Tahap 3 — Evaluasi Modul Operasional KKN

## Cakupan Evaluasi

| ID | Halaman | Status |
|---|---|---|
| WF-013 | Manajemen Program Kerja | Perlu penyempurnaan |
| WF-014 | Manajemen Kehadiran | Perlu penyempurnaan |
| WF-015 | Manajemen Logbook | Perlu penyempurnaan |
| WF-016 | Monitoring Kegiatan | Perlu penyempurnaan |
| WF-017 | Manajemen Laporan | Perlu penyempurnaan |
| WF-018 | Penilaian KKN | Perlu penyempurnaan |

## Temuan Utama

### WF-013 — Program Kerja
- Pisahkan rencana dan realisasi.
- Tambahkan indikator keberhasilan.
- Tambahkan target dan hasil kegiatan.
- Simpan dokumentasi dan riwayat revisi.

### WF-014 — Kehadiran
- Tentukan jenis kegiatan presensi.
- Tambahkan waktu dan pencatat.
- Tentukan metode presensi.
- Tambahkan mekanisme koreksi.

### WF-015 — Logbook
- Hubungkan logbook dengan mahasiswa.
- Dukung hubungan dengan program kerja.
- Tambahkan catatan pemeriksaan DPL.
- Simpan riwayat revisi.

### WF-016 — Monitoring
- Tambahkan catatan hasil monitoring.
- Tambahkan temuan dan rekomendasi.
- Tambahkan tindak lanjut.
- Batasi akses berdasarkan kelompok bimbingan.

### WF-017 — Laporan
- Tentukan jenis dan kepemilikan laporan.
- Tambahkan versi dokumen.
- Tambahkan periode pengumpulan.
- Perjelas alur persetujuan.

### WF-018 — Penilaian
- Konfigurasikan komponen dan bobot.
- Validasi total bobot.
- Batasi kewenangan input nilai.
- Tambahkan proses finalisasi.
- Simpan riwayat perubahan nilai.

## Temuan Lintas Modul

1. Program kerja berbeda dengan realisasi kegiatan.
2. Kehadiran dan logbook merupakan data yang berbeda.
3. Logbook menjadi salah satu sumber monitoring.
4. Monitoring membutuhkan catatan dan tindak lanjut.
5. Laporan memiliki versi dan riwayat pemeriksaan.
6. Penilaian harus menggunakan komponen yang terdefinisi.
7. Finalisasi nilai harus memiliki kontrol akses.

## Kesimpulan

Enam wireframe pada Tahap 3 telah dievaluasi secara konseptual.
Seluruhnya memerlukan penyempurnaan sebelum dinyatakan final.

Temuan dan rekomendasi masih perlu divalidasi dengan LPPM UNUSIA.


## Tahap 4 — Evaluasi WF-019 sampai WF-024

### WF-019 — Manajemen Pengumuman KKN
Status: Perlu penyempurnaan.

Temuan:
- Perlu informasi judul, isi, kategori, prioritas, dan periode publikasi.
- Perlu pengaturan target penerima berdasarkan peran, periode, atau kelompok.
- Perlu status draf, terjadwal, diterbitkan, dan diarsipkan.
- Perlu riwayat perubahan pengumuman.
- Perlu pembatasan kewenangan publikasi.
- Publikasi pengumuman dapat memicu notifikasi sistem.

### WF-020 — Manajemen Dokumen KKN
Status: Perlu penyempurnaan.

Temuan:
- Perlu metadata dokumen yang lengkap.
- Perlu pengaturan akses berdasarkan peran dan periode.
- Perlu validasi format dan ukuran file.
- Perlu riwayat versi dokumen.
- Penyimpanan metadata dipisahkan dari penyimpanan fisik file.
- Dokumen tidak boleh otomatis dapat diakses secara publik.

### WF-021 — Rekapitulasi KKN
Status: Perlu penyempurnaan.

Temuan:
- Perlu filter periode, jenis KKN, lokasi, dan kelompok.
- Perlu definisi sumber data dan rumus setiap indikator.
- Perlu informasi data yang belum lengkap.
- Perlu waktu pembaruan data.
- Perlu fitur ekspor sesuai hak akses pengguna.
- Angka pada mockup hanya contoh visual.

### WF-022 — Manajemen Arsip KKN
Status: Perlu penyempurnaan.

Temuan:
- Perlu definisi data yang masuk ke arsip.
- Perlu pencarian dan filter arsip.
- Data arsip tidak otomatis dihapus.
- Perlu pembatasan perubahan data historis.
- Perlu pencatatan aktivitas pengarsipan.
- Kebijakan retensi harus dikonfirmasi kepada kampus.

### WF-023 — Profil dan Pengaturan Akun
Status: Perlu penyempurnaan.

Temuan:
- Perlu pemisahan informasi yang dapat dan tidak dapat diubah pengguna.
- Perlu fitur perubahan kata sandi.
- Perlu pengelolaan sesi akun.
- Profil pengguna dibedakan dari manajemen akun oleh Admin/LPPM.
- Perubahan informasi sensitif harus melalui validasi.

### WF-024 — Notifikasi Sistem
Status: Perlu penyempurnaan.

Temuan:
- Perlu status sudah dibaca dan belum dibaca.
- Perlu tautan menuju halaman terkait.
- Perlu kategori dan filter notifikasi.
- Notifikasi harus sesuai hak akses pengguna.
- Perlu pencegahan notifikasi ganda.
- Kanal in-app dibedakan dari email atau WhatsApp.

## Hubungan Antarwireframe Tahap 4

- WF-019 dapat menghasilkan notifikasi pada WF-024.
- WF-020 dapat digunakan oleh pengumuman, program kerja, dan laporan.
- WF-021 mengambil data dari modul pelaksanaan KKN.
- WF-022 menyimpan catatan historis dari periode yang telah selesai.
- WF-023 berkaitan dengan kontrol akses seluruh modul.
- WF-024 menerima pemicu dari aktivitas berbagai modul.

## Status Evaluasi Keseluruhan

- Total wireframe: 24.
- Telah dievaluasi secara konseptual: 24.
- Belum dievaluasi: 0.
- Status seluruh wireframe: Perlu penyempurnaan.
- Evaluasi belum merupakan hasil pengujian pengguna.
- Seluruh asumsi proses harus divalidasi bersama LPPM.
