# Kebutuhan Fungsional (Functional Requirements)
## Sistem Informasi Manajemen Kuliah Kerja Nyata (SIM-KKN) UNUSIA

### 1. Pendahuluan

Dokumen ini menjelaskan kebutuhan fungsional SIM-KKN UNUSIA, yaitu fungsi dan layanan yang harus disediakan oleh sistem untuk mendukung pengelolaan administrasi serta pelaksanaan kegiatan Kuliah Kerja Nyata.

Setiap kebutuhan fungsional diberikan identitas unik (Requirement ID) agar dapat ditelusuri selama proses analisis, perancangan, implementasi, dan pengujian sistem.

Kebutuhan dalam dokumen ini merupakan baseline awal yang disusun berdasarkan ruang lingkup proyek. Kebutuhan yang berkaitan dengan kebijakan operasional KKN masih harus divalidasi bersama pihak LPPM.

### 2. Keterangan Prioritas

| Kode | Prioritas | Keterangan |
|---|---|---|
| M | Must Have | Fungsi wajib untuk MVP. |
| S | Should Have | Fungsi penting untuk pengembangan lanjutan. |
| C | Could Have | Fungsi tambahan apabila sumber daya memungkinkan. |

### 3. Kebutuhan Fungsional

## 3.1 Modul Autentikasi dan Manajemen Pengguna

| ID | Kebutuhan Fungsional | Aktor | Prioritas |
|---|---|---|---|
| FR-001 | Sistem harus menyediakan fitur login menggunakan kredensial pengguna yang valid. | Semua pengguna | M |
| FR-002 | Sistem harus menyediakan fitur logout untuk mengakhiri sesi pengguna. | Semua pengguna | M |
| FR-003 | Sistem harus membatasi akses fitur berdasarkan peran pengguna. | Semua pengguna | M |
| FR-004 | Admin harus dapat membuat akun pengguna. | Admin/LPPM | M |
| FR-005 | Admin harus dapat melihat, mengubah, dan menonaktifkan akun pengguna. | Admin/LPPM | M |
| FR-006 | Pengguna harus dapat melihat dan mengubah informasi profil yang diizinkan. | Semua pengguna | S |
| FR-007 | Sistem harus dapat memeriksa status akun sebelum memberikan akses kepada pengguna. | Sistem | M |
| FR-008 | Sistem harus menyediakan mekanisme pemulihan kata sandi. | Semua pengguna | S |

**Kriteria penerimaan:**

- Pengguna dengan kredensial valid dapat masuk ke sistem.
- Pengguna dengan kredensial tidak valid ditolak.
- Pengguna tidak dapat mengakses fitur di luar hak aksesnya.
- Akun yang dinonaktifkan tidak dapat digunakan untuk login.

## 3.2 Modul Periode dan Jenis KKN

| ID | Kebutuhan Fungsional | Aktor | Prioritas |
|---|---|---|---|
| FR-009 | Admin harus dapat membuat periode KKN baru. | Admin/LPPM | M |
| FR-010 | Admin harus dapat mengubah informasi periode KKN. | Admin/LPPM | M |
| FR-011 | Admin harus dapat menentukan status periode KKN. | Admin/LPPM | M |
| FR-012 | Admin harus dapat membuat dan mengelola jenis atau skema KKN. | Admin/LPPM | M |
| FR-013 | Sistem harus dapat menampilkan daftar periode KKN beserta statusnya. | Semua pengguna sesuai hak akses | M |
| FR-014 | Sistem harus dapat menghubungkan peserta dengan periode KKN yang diikuti. | Admin/LPPM | M |

**Kriteria penerimaan:**

- Admin dapat membuat dan mengubah periode.
- Sistem memvalidasi informasi periode yang wajib diisi.
- Periode memiliki status yang dapat dibedakan.
- Data peserta dapat dikaitkan dengan periode yang sesuai.

## 3.3 Modul Data Akademik dan Impor Peserta

| ID | Kebutuhan Fungsional | Aktor | Prioritas |
|---|---|---|---|
| FR-015 | Admin harus dapat mengelola data mahasiswa. | Admin/LPPM | M |
| FR-016 | Admin harus dapat mengelola data dosen. | Admin/LPPM | M |
| FR-017 | Sistem harus menyediakan fasilitas impor data mahasiswa melalui Excel atau CSV. | Admin/LPPM | M |
| FR-018 | Sistem harus menyediakan fasilitas impor data dosen melalui Excel atau CSV. | Admin/LPPM | S |
| FR-019 | Sistem harus memvalidasi format dan kelengkapan data sebelum proses impor. | Sistem | M |
| FR-020 | Sistem harus menampilkan pratinjau data sebelum disimpan. | Admin/LPPM | M |
| FR-021 | Sistem harus menampilkan informasi kesalahan pada data yang tidak valid. | Sistem | M |
| FR-022 | Sistem harus mendeteksi kemungkinan data duplikat berdasarkan identitas yang ditentukan. | Sistem | M |
| FR-023 | Sistem harus menyimpan data hasil impor yang telah lolos validasi dan dikonfirmasi Admin. | Sistem | M |
| FR-024 | Sistem harus menyediakan laporan hasil impor, termasuk data berhasil dan gagal diproses. | Sistem | M |
| FR-025 | Admin harus dapat melihat daftar peserta berdasarkan periode KKN. | Admin/LPPM | M |
| FR-026 | Admin harus dapat mengubah status kepesertaan mahasiswa sesuai kewenangan. | Admin/LPPM | S |

**Kriteria penerimaan:**

- Sistem dapat membaca file Excel atau CSV sesuai format yang didukung.
- Sistem menolak file dengan format yang tidak didukung.
- Sistem menampilkan pratinjau sebelum data disimpan.
- Data tidak valid dapat diidentifikasi beserta alasan kesalahannya.
- Data duplikat dapat ditandai sebelum penyimpanan.
- Admin dapat mengetahui jumlah data yang berhasil dan gagal diimpor.

**Batasan:**

Sistem tidak menyediakan pendaftaran mandiri mahasiswa. Data peserta dimasukkan oleh Admin/LPPM melalui pengelolaan manual atau impor file.

## 3.4 Modul Kelompok KKN

| ID | Kebutuhan Fungsional | Aktor | Prioritas |
|---|---|---|---|
| FR-027 | Admin harus dapat membuat kelompok KKN. | Admin/LPPM | M |
| FR-028 | Admin harus dapat mengubah informasi kelompok. | Admin/LPPM | M |
| FR-029 | Admin harus dapat menambahkan mahasiswa ke dalam kelompok. | Admin/LPPM | M |
| FR-030 | Admin harus dapat menghapus atau memindahkan anggota kelompok sesuai kewenangan. | Admin/LPPM | M |
| FR-031 | Admin harus dapat menentukan ketua kelompok. | Admin/LPPM | M |
| FR-032 | Sistem harus dapat menampilkan daftar kelompok beserta anggotanya. | Semua pengguna sesuai hak akses | M |
| FR-033 | Sistem harus dapat mencegah mahasiswa terdaftar pada lebih dari satu kelompok aktif dalam periode yang sama, kecuali kebijakan mengizinkan. | Sistem | M |
| FR-034 | Sistem harus dapat menampilkan informasi kelompok kepada mahasiswa yang bersangkutan. | Mahasiswa | M |

**Kriteria penerimaan:**

- Admin dapat membuat kelompok dan mengelola anggotanya.
- Setiap anggota terhubung dengan kelompok dan periode yang sesuai.
- Sistem memberikan peringatan jika mahasiswa sudah tergabung dalam kelompok aktif lainnya pada periode yang sama.
- Ketua kelompok harus merupakan anggota kelompok tersebut.

## 3.5 Modul Lokasi dan Penempatan KKN

| ID | Kebutuhan Fungsional | Aktor | Prioritas |
|---|---|---|---|
| FR-035 | Admin harus dapat menambahkan data lokasi KKN. | Admin/LPPM | M |
| FR-036 | Admin harus dapat mengubah informasi lokasi KKN. | Admin/LPPM | M |
| FR-037 | Admin harus dapat menghubungkan kelompok dengan lokasi penempatan. | Admin/LPPM | M |
| FR-038 | Sistem harus dapat menampilkan informasi lokasi penempatan kelompok. | DPL, Mahasiswa, Admin | M |
| FR-039 | Sistem harus dapat menyimpan informasi mitra atau wilayah lokasi apabila diperlukan. | Admin/LPPM | S |

**Kriteria penerimaan:**

- Admin dapat menambahkan dan mengubah lokasi.
- Kelompok dapat dihubungkan dengan lokasi.
- Mahasiswa dan DPL dapat melihat lokasi sesuai hak aksesnya.

## 3.6 Modul Dosen Pembimbing Lapangan

| ID | Kebutuhan Fungsional | Aktor | Prioritas |
|---|---|---|---|
| FR-040 | Admin harus dapat menetapkan DPL untuk kelompok KKN. | Admin/LPPM | M |
| FR-041 | Admin harus dapat mengubah penugasan DPL. | Admin/LPPM | M |
| FR-042 | Sistem harus dapat menampilkan daftar kelompok yang dibimbing oleh DPL. | DPL | M |
| FR-043 | Sistem harus dapat menampilkan informasi DPL kepada mahasiswa. | Mahasiswa | M |
| FR-044 | Sistem harus dapat membatasi akses DPL hanya pada kelompok bimbingannya sesuai kewenangan. | Sistem | M |

**Kriteria penerimaan:**

- Admin dapat menetapkan DPL kepada kelompok.
- DPL dapat melihat daftar kelompok yang menjadi tanggung jawabnya.
- DPL tidak dapat mengakses data kelompok lain tanpa kewenangan.

## 3.7 Modul Program Kerja

| ID | Kebutuhan Fungsional | Aktor | Prioritas |
|---|---|---|---|
| FR-045 | Mahasiswa harus dapat mengajukan atau membuat usulan program kerja kelompok. | Mahasiswa | M |
| FR-046 | Mahasiswa harus dapat mengubah informasi program kerja sesuai status dan kewenangan. | Mahasiswa | M |
| FR-047 | Sistem harus dapat menyimpan deskripsi, tujuan, dan informasi pelaksanaan program kerja. | Sistem | M |
| FR-048 | DPL harus dapat melihat program kerja kelompok bimbingannya. | DPL | M |
| FR-049 | DPL harus dapat memberikan catatan atau umpan balik terhadap program kerja. | DPL | M |
| FR-050 | Sistem harus dapat menyimpan status perkembangan program kerja. | Sistem | M |
| FR-051 | Mahasiswa harus dapat mengunggah dokumentasi pelaksanaan program kerja. | Mahasiswa | S |

**Kriteria penerimaan:**

- Mahasiswa dapat membuat usulan program kerja.
- DPL dapat melihat dan memberikan catatan.
- Sistem dapat menampilkan status program kerja.

## 3.8 Modul Kehadiran

| ID | Kebutuhan Fungsional | Aktor | Prioritas |
|---|---|---|---|
| FR-052 | Mahasiswa harus dapat mengisi data kehadiran kegiatan KKN. | Mahasiswa | M |
| FR-053 | Sistem harus dapat menyimpan tanggal dan waktu kehadiran. | Sistem | M |
| FR-054 | Mahasiswa harus dapat melihat riwayat kehadirannya. | Mahasiswa | M |
| FR-055 | DPL harus dapat melihat data kehadiran mahasiswa bimbingannya. | DPL | M |
| FR-056 | Admin harus dapat melihat rekapitulasi kehadiran peserta. | Admin/LPPM | S |
| FR-057 | Sistem harus dapat menerapkan mekanisme validasi kehadiran sesuai kebijakan KKN. | Sistem | S |

**Kriteria penerimaan:**

- Mahasiswa dapat mengirim data kehadiran.
- Sistem menyimpan waktu dan identitas pengisi.
- Mahasiswa dapat melihat riwayat kehadiran.
- DPL dapat memeriksa kehadiran kelompok bimbingannya.

**Catatan:** Mekanisme QR Code, GPS, foto, dan validasi manual belum diputuskan.

## 3.9 Modul Logbook

| ID | Kebutuhan Fungsional | Aktor | Prioritas |
|---|---|---|---|
| FR-058 | Mahasiswa harus dapat membuat catatan aktivitas harian. | Mahasiswa | M |
| FR-059 | Mahasiswa harus dapat mengubah catatan sesuai ketentuan status pengajuan. | Mahasiswa | M |
| FR-060 | Mahasiswa harus dapat mengunggah dokumentasi aktivitas. | Mahasiswa | S |
| FR-061 | Sistem harus dapat menyimpan tanggal, isi, dan identitas pembuat logbook. | Sistem | M |
| FR-062 | DPL harus dapat melihat logbook mahasiswa bimbingannya. | DPL | M |
| FR-063 | DPL harus dapat memberikan catatan atau umpan balik terhadap logbook. | DPL | M |
| FR-064 | Sistem harus dapat menampilkan riwayat logbook mahasiswa. | Mahasiswa, DPL | M |

**Kriteria penerimaan:**

- Mahasiswa dapat membuat dan menyimpan logbook.
- Logbook memiliki identitas mahasiswa dan tanggal aktivitas.
- DPL dapat melihat logbook mahasiswa bimbingannya.
- Catatan DPL dapat disimpan dan ditampilkan kepada mahasiswa.

## 3.10 Modul Monitoring dan Evaluasi

| ID | Kebutuhan Fungsional | Aktor | Prioritas |
|---|---|---|---|
| FR-065 | DPL harus dapat melihat perkembangan kegiatan kelompok bimbingannya. | DPL | M |
| FR-066 | DPL harus dapat memantau kehadiran mahasiswa. | DPL | M |
| FR-067 | DPL harus dapat memantau pengisian logbook mahasiswa. | DPL | M |
| FR-068 | DPL harus dapat memberikan catatan hasil monitoring. | DPL | M |
| FR-069 | Sistem harus dapat menampilkan ringkasan perkembangan kegiatan KKN. | DPL, Admin | S |
| FR-070 | Admin harus dapat melihat ringkasan hasil monitoring seluruh kelompok. | Admin/LPPM | S |

**Kriteria penerimaan:**

- DPL hanya melihat data monitoring kelompok bimbingannya.
- Catatan monitoring tersimpan dan dapat ditinjau kembali.
- Admin dapat melihat ringkasan monitoring sesuai kewenangannya.

## 3.11 Modul Laporan Kegiatan

| ID | Kebutuhan Fungsional | Aktor | Prioritas |
|---|---|---|---|
| FR-071 | Mahasiswa harus dapat mengunggah laporan kegiatan KKN. | Mahasiswa | M |
| FR-072 | Mahasiswa harus dapat mengunggah laporan akhir sesuai ketentuan. | Mahasiswa | M |
| FR-073 | Sistem harus dapat menyimpan metadata dokumen laporan. | Sistem | M |
| FR-074 | DPL harus dapat melihat laporan mahasiswa atau kelompok bimbingannya. | DPL | M |
| FR-075 | DPL harus dapat memberikan catatan atau permintaan perbaikan laporan. | DPL | M |
| FR-076 | Sistem harus dapat menyimpan status pengumpulan dan pemeriksaan laporan. | Sistem | M |
| FR-077 | Mahasiswa harus dapat melihat status pemeriksaan laporan. | Mahasiswa | M |

**Kriteria penerimaan:**

- Mahasiswa dapat mengunggah dokumen dengan format dan ukuran yang diizinkan.
- Sistem menyimpan informasi pengunggah dan waktu pengumpulan.
- DPL dapat memeriksa laporan sesuai kewenangannya.
- Mahasiswa dapat melihat status pemeriksaan dan catatan perbaikan.

## 3.12 Modul Penilaian

| ID | Kebutuhan Fungsional | Aktor | Prioritas |
|---|---|---|---|
| FR-078 | DPL harus dapat memasukkan nilai mahasiswa sesuai komponen penilaian yang berlaku. | DPL | M |
| FR-079 | Sistem harus dapat menyimpan komponen dan bobot penilaian yang telah ditetapkan. | Admin/LPPM | S |
| FR-080 | Sistem harus dapat menghitung nilai akhir berdasarkan rumus yang telah disetujui. | Sistem | M |
| FR-081 | DPL harus dapat melihat dan meninjau nilai mahasiswa bimbingannya. | DPL | M |
| FR-082 | Admin harus dapat melihat rekapitulasi nilai peserta KKN. | Admin/LPPM | M |
| FR-083 | Sistem harus dapat membatasi perubahan nilai berdasarkan status dan kewenangan. | Sistem | M |

**Kriteria penerimaan:**

- DPL dapat memasukkan nilai sesuai kewenangannya.
- Sistem menghitung nilai berdasarkan komponen dan bobot yang berlaku.
- Nilai tidak dapat diubah oleh pengguna yang tidak berwenang.
- Admin dapat melihat rekapitulasi nilai.

**Catatan:** Rumus nilai akhir, bobot penilaian, mekanisme revisi, dan pengesahan nilai harus divalidasi oleh LPPM.

## 3.13 Modul Pengumuman dan Dokumen

| ID | Kebutuhan Fungsional | Aktor | Prioritas |
|---|---|---|---|
| FR-084 | Admin harus dapat membuat dan mengelola pengumuman. | Admin/LPPM | S |
| FR-085 | Sistem harus dapat menampilkan pengumuman kepada pengguna yang dituju. | Sistem | S |
| FR-086 | Admin harus dapat mengunggah dokumen pendukung kegiatan KKN. | Admin/LPPM | S |
| FR-087 | Pengguna harus dapat mengakses dokumen sesuai hak aksesnya. | Semua pengguna | S |

**Kriteria penerimaan:**

- Admin dapat membuat pengumuman.
- Pengumuman dapat ditampilkan sesuai sasaran penerima.
- Dokumen hanya dapat diakses oleh pengguna yang memiliki izin.

## 3.14 Modul Dashboard dan Rekapitulasi

| ID | Kebutuhan Fungsional | Aktor | Prioritas |
|---|---|---|---|
| FR-088 | Sistem harus menyediakan dashboard sesuai peran pengguna. | Semua pengguna | M |
| FR-089 | Dashboard Admin harus menampilkan ringkasan data periode, peserta, kelompok, dan DPL. | Admin/LPPM | M |
| FR-090 | Dashboard DPL harus menampilkan ringkasan kelompok dan aktivitas bimbingan. | DPL | M |
| FR-091 | Dashboard Mahasiswa harus menampilkan informasi kegiatan dan kewajiban KKN. | Mahasiswa | M |
| FR-092 | Admin harus dapat melihat rekapitulasi data peserta dan kelompok. | Admin/LPPM | M |
| FR-093 | Admin harus dapat mengekspor data rekapitulasi. | Admin/LPPM | S |
| FR-094 | Sistem harus dapat menampilkan ringkasan aktivitas dan status laporan. | Admin, DPL | S |

**Kriteria penerimaan:**

- Setiap pengguna memperoleh dashboard sesuai perannya.
- Informasi yang ditampilkan sesuai dengan hak akses.
- Admin dapat melihat rekapitulasi data.
- Ekspor data menghasilkan dokumen dengan isi yang sesuai dengan filter yang dipilih.

## 3.15 Modul Pengarsipan

| ID | Kebutuhan Fungsional | Aktor | Prioritas |
|---|---|---|---|
| FR-095 | Sistem harus dapat menyimpan data periode KKN yang telah selesai. | Sistem | S |
| FR-096 | Admin harus dapat melihat arsip periode KKN sebelumnya. | Admin/LPPM | S |
| FR-097 | Sistem harus dapat menampilkan riwayat kelompok, peserta, dan hasil kegiatan berdasarkan periode. | Admin/LPPM | S |
| FR-098 | Sistem harus membatasi akses arsip berdasarkan hak akses pengguna. | Sistem | S |

**Kriteria penerimaan:**

- Data periode yang selesai tetap dapat ditelusuri.
- Admin dapat melihat data historis.
- Data arsip tidak dapat diubah oleh pengguna yang tidak memiliki kewenangan.

## 3.16 Modul Notifikasi

| ID | Kebutuhan Fungsional | Aktor | Prioritas |
|---|---|---|---|
| FR-099 | Sistem dapat menghasilkan notifikasi ketika terdapat aktivitas penting. | Sistem | S |
| FR-100 | Pengguna dapat melihat notifikasi yang ditujukan kepadanya. | Semua pengguna | S |
| FR-101 | Sistem dapat memberikan notifikasi terkait catatan DPL, status laporan, atau pengumuman. | Sistem | S |

**Kriteria penerimaan:**

- Notifikasi dibuat berdasarkan peristiwa yang telah ditentukan.
- Pengguna hanya dapat melihat notifikasi miliknya atau yang ditujukan kepadanya.
- Informasi notifikasi mengarah pada aktivitas yang relevan.

## 3.17 Modul Audit Aktivitas

| ID | Kebutuhan Fungsional | Aktor | Prioritas |
|---|---|---|---|
| FR-102 | Sistem harus dapat mencatat aktivitas penting pengguna. | Sistem | S |
| FR-103 | Sistem harus menyimpan informasi pengguna, waktu, dan jenis aktivitas. | Sistem | S |
| FR-104 | Admin yang memiliki kewenangan harus dapat melihat riwayat audit. | Admin/LPPM | S |

**Kriteria penerimaan:**

- Aktivitas penting seperti perubahan data dan penilaian dapat dicatat.
- Catatan audit memuat identitas pelaku dan waktu aktivitas.
- Riwayat audit tidak dapat diubah melalui akses pengguna biasa.

### 4. Ketentuan Umum Kebutuhan Fungsional

Seluruh fungsi dalam dokumen ini harus mengikuti ketentuan berikut:

1. Setiap fungsi harus menerapkan autentikasi dan otorisasi sesuai peran pengguna.
2. Setiap data harus memiliki hubungan dengan periode KKN yang relevan apabila diperlukan.
3. Sistem harus melakukan validasi terhadap input pengguna.
4. Sistem harus memberikan informasi yang jelas ketika proses berhasil atau gagal.
5. Data penting harus disimpan secara konsisten.
6. Pengguna hanya dapat mengakses data sesuai kewenangannya.
7. Proses yang mengubah data penting harus mempertimbangkan pencatatan riwayat perubahan.
8. Dokumen yang diunggah harus mengikuti ketentuan format dan ukuran file.

### 5. Traceability dan Pengelolaan Perubahan

Setiap kebutuhan fungsional harus dapat ditelusuri ke:

- Tujuan pengembangan sistem.
- Kebutuhan stakeholder.
- Kebutuhan pengguna.
- Aturan bisnis.
- Use case.
- Test case.

Perubahan terhadap kebutuhan fungsional harus dicatat dengan memperhatikan ID kebutuhan agar dokumentasi, implementasi, dan pengujian tetap konsisten.

### 6. Status Validasi Kebutuhan

Seluruh kebutuhan fungsional dalam dokumen ini merupakan rancangan awal tim pengembang.

Status kebutuhan dibedakan sebagai berikut:

| Status | Keterangan |
|---|---|
| Draft | Kebutuhan telah dirumuskan tetapi belum divalidasi. |
| Proposed | Kebutuhan telah diajukan untuk ditinjau stakeholder. |
| Approved | Kebutuhan telah disetujui stakeholder berwenang. |
| Rejected | Kebutuhan tidak disetujui atau tidak termasuk ruang lingkup. |
| Revised | Kebutuhan mengalami perubahan berdasarkan hasil validasi. |

Pada tahap penyusunan awal, kebutuhan fungsional berstatus **Draft** sampai dilakukan validasi bersama pihak LPPM dan stakeholder terkait.