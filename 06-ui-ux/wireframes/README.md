
# Wireframe Documentation - SIM-KKN UNUSIA

## 1. Informasi Dokumen

| Atribut | Keterangan |
|---|---|
| Nama Sistem | Sistem Informasi Manajemen KKN UNUSIA |
| Dokumen | Wireframe Documentation |
| Versi | 1.0 |
| Status | Draft |
| Kategori | UI/UX Design |
| Institusi | Universitas Nahdlatul Ulama Indonesia |

---

## 2. Tujuan

Dokumen ini menjadi pedoman dalam merancang wireframe antarmuka SIM-KKN UNUSIA.

Wireframe merupakan rancangan awal tampilan sistem yang berfokus pada struktur halaman, tata letak komponen, navigasi, dan interaksi pengguna.

Wireframe dibuat sebelum tahap visual design dan implementasi frontend.

Tujuan penyusunan wireframe:

1. Menentukan struktur setiap halaman.
2. Memastikan navigasi sesuai dengan kebutuhan pengguna.
3. Mempermudah komunikasi antara anggota tim.
4. Mengurangi perubahan desain saat implementasi.
5. Memastikan kebutuhan setiap role terakomodasi.
6. Menjadi acuan pembuatan prototype dan frontend.

---

## 3. Cakupan Wireframe

Wireframe mencakup tiga kelompok pengguna utama:

### 3.1 Admin/LPPM

Halaman yang dirancang:

- Login.
- Dashboard Admin.
- Manajemen Periode KKN.
- Manajemen Jenis KKN.
- Data Mahasiswa.
- Data Dosen.
- Import Data Akademik.
- Manajemen Peserta KKN.
- Manajemen Kelompok.
- Manajemen Lokasi.
- Penempatan DPL.
- Pengumuman.
- Dokumen.
- Monitoring.
- Laporan.
- Rekapitulasi.
- Arsip.
- Pengaturan Akun.

### 3.2 Dosen Pembimbing Lapangan (DPL)

Halaman yang dirancang:

- Login.
- Dashboard DPL.
- Kelompok Bimbingan.
- Detail Kelompok.
- Program Kerja.
- Kehadiran.
- Logbook.
- Detail Logbook.
- Monitoring.
- Laporan.
- Pemeriksaan Laporan.
- Penilaian.
- Pengumuman.
- Profil Akun.

### 3.3 Mahasiswa

Halaman yang dirancang:

- Login.
- Dashboard Mahasiswa.
- Informasi KKN.
- Kelompok Saya.
- Detail Kelompok.
- Program Kerja.
- Kehadiran.
- Logbook.
- Form Tambah Logbook.
- Laporan.
- Upload Laporan.
- Nilai.
- Pengumuman.
- Profil Akun.

Catatan:
Daftar halaman merupakan cakupan rancangan awal. Halaman yang memiliki fungsi serupa dapat menggunakan komponen dan template yang sama.

---

## 4. Standar Layout

### 4.1 Desktop Layout

Layout desktop menggunakan pola dashboard dengan:

- Sidebar di sisi kiri.
- Header di bagian atas.
- Area konten utama.
- Breadcrumb untuk menunjukkan posisi halaman.
- Area notifikasi dan profil pengguna.

Struktur umum:

Sidebar | Header
        | Breadcrumb
        | Main Content
        | Footer (opsional)

### 4.2 Tablet Layout

Pada perangkat tablet:

- Sidebar dapat dibuat collapsible.
- Konten menyesuaikan lebar layar.
- Tabel dapat menggunakan horizontal scrolling.
- Formulir menyesuaikan ukuran perangkat.

### 4.3 Mobile Layout

Pada perangkat mobile:

- Sidebar berubah menjadi drawer atau navigasi mobile.
- Header dibuat lebih ringkas.
- Konten ditampilkan satu kolom.
- Formulir menggunakan lebar penuh.
- Tabel dapat diubah menjadi daftar atau kartu.
- Tombol aksi utama mudah dijangkau.

---

## 5. Struktur Dashboard

Setiap role memiliki dashboard yang berbeda.

### 5.1 Dashboard Admin

Komponen:

- Sidebar navigasi Admin.
- Header.
- Breadcrumb.
- Ringkasan jumlah peserta.
- Ringkasan jumlah kelompok.
- Ringkasan jumlah DPL.
- Ringkasan lokasi KKN.
- Statistik pelaksanaan.
- Aktivitas terbaru.
- Informasi periode aktif.

### 5.2 Dashboard DPL

Komponen:

- Sidebar navigasi DPL.
- Header.
- Ringkasan kelompok bimbingan.
- Jumlah mahasiswa bimbingan.
- Progres program kerja.
- Logbook yang perlu diperiksa.
- Laporan yang perlu diperiksa.
- Aktivitas monitoring terbaru.

### 5.3 Dashboard Mahasiswa

Komponen:

- Navigasi Mahasiswa.
- Header.
- Informasi periode KKN.
- Informasi kelompok.
- Nama DPL.
- Lokasi penempatan.
- Pengumuman terbaru.
- Ringkasan kehadiran.
- Ringkasan logbook.
- Status laporan.

---

## 6. Komponen UI yang Dibutuhkan

### 6.1 Navigation Components

- Sidebar.
- Header.
- Breadcrumb.
- Dropdown menu.
- Mobile navigation.
- User profile menu.

### 6.2 Data Components

- Data table.
- Search input.
- Filter.
- Pagination.
- Status badge.
- Statistic card.
- Empty state.
- Loading state.

### 6.3 Form Components

- Text input.
- Textarea.
- Select.
- Date picker.
- File upload.
- Checkbox.
- Radio button.
- Submit button.
- Cancel button.

### 6.4 Feedback Components

- Success notification.
- Error notification.
- Warning notification.
- Confirmation dialog.
- Loading indicator.
- Validation message.

### 6.5 Dashboard Components

- Statistic cards.
- Activity list.
- Progress indicator.
- Summary table.
- Chart visualization.
- Recent notification.

---

## 7. Standar Visual Design

Pada tahap wireframe, fokus utama adalah struktur dan fungsi, bukan estetika final.

Ketentuan:

- Menggunakan warna netral.
- Mengutamakan kontras dan keterbacaan.
- Menggunakan placeholder untuk gambar dan ikon.
- Menjaga konsistensi ukuran komponen.
- Menggunakan hierarki informasi yang jelas.
- Tidak menggunakan dekorasi berlebihan.
- Menampilkan aksi utama secara mudah ditemukan.

Warna dan identitas visual final akan ditentukan pada tahap UI Design.

---

## 8. Standar Responsivitas

Wireframe dirancang dengan pendekatan responsive design.

Ukuran viewport acuan:

| Perangkat | Lebar Acuan |
|---|---:|
| Mobile | 375 px |
| Mobile Large | 430 px |
| Tablet | 768 px |
| Laptop | 1366 px |
| Desktop | 1440 px |

Ukuran tersebut merupakan viewport pengujian awal, bukan batas perangkat yang didukung.

---

## 9. Standar Interaksi

Setiap wireframe perlu memperhatikan interaksi berikut:

1. Tombol memiliki tujuan yang jelas.
2. Formulir menampilkan validasi.
3. Tabel menyediakan aksi sesuai hak akses.
4. Menu navigasi menunjukkan halaman aktif.
5. Dialog konfirmasi digunakan untuk tindakan penting.
6. Status proses ditampilkan kepada pengguna.
7. Pengguna mendapatkan umpan balik setelah tindakan.
8. Halaman menyediakan kondisi loading, kosong, dan error.

---

## 10. Daftar Wireframe yang Direncanakan

| ID | Halaman | Role | Prioritas |
|---|---|---|---|
| WF-001 | Login | Semua | Must |
| WF-002 | Dashboard Admin | Admin | Must |
| WF-003 | Dashboard DPL | DPL | Must |
| WF-004 | Dashboard Mahasiswa | Mahasiswa | Must |
| WF-005 | Data Mahasiswa | Admin | Must |
| WF-006 | Data Dosen | Admin | Must |
| WF-007 | Import Data | Admin | Must |
| WF-008 | Peserta KKN | Admin | Must |
| WF-009 | Kelompok KKN | Admin | Must |
| WF-010 | Lokasi dan Penempatan | Admin | Must |
| WF-011 | Periode dan Jenis KKN | Admin | Must |
| WF-012 | Pengumuman dan Dokumen | Admin | Should |
| WF-013 | Kelompok Bimbingan | DPL | Must |
| WF-014 | Monitoring | DPL | Must |
| WF-015 | Pemeriksaan Logbook | DPL | Must |
| WF-016 | Pemeriksaan Laporan | DPL | Must |
| WF-017 | Penilaian | DPL | Must |
| WF-018 | Kelompok Saya | Mahasiswa | Must |
| WF-019 | Program Kerja | Mahasiswa | Must |
| WF-020 | Kehadiran | Mahasiswa | Must |
| WF-021 | Logbook | Mahasiswa | Must |
| WF-022 | Pengumpulan Laporan | Mahasiswa | Must |
| WF-023 | Nilai | Mahasiswa | Should |
| WF-024 | Rekapitulasi dan Arsip | Admin | Should |

---

## 11. Format Penamaan File

Setiap wireframe harus menggunakan nama file yang konsisten.

Contoh:

- WF-001-login.png
- WF-002-dashboard-admin.png
- WF-003-dashboard-dpl.png
- WF-004-dashboard-mahasiswa.png
- WF-005-data-mahasiswa.png

Format penamaan:

WF-[Nomor]-[Nama-Halaman].[ekstensi]

Wireframe dapat dibuat menggunakan Figma, Excalidraw, draw.io, atau perangkat desain lainnya.

---

## 12. Status Pengembangan Wireframe

| Tahap | Status |
|---|---|
| Analisis user flow | Draft selesai |
| Penentuan halaman | Draft selesai |
| Penentuan layout | Draft selesai |
| Penentuan komponen UI | Draft selesai |
| Pembuatan wireframe visual | Belum dimulai |
| Review bersama tim | Belum dimulai |
| Validasi stakeholder | Belum dimulai |

---

## 13. Catatan dan Validasi

Hal-hal berikut perlu dikonfirmasi sebelum desain final:

1. Identitas visual dan logo resmi UNUSIA.
2. Warna utama aplikasi.
3. Informasi yang boleh ditampilkan pada dashboard.
4. Hak akses masing-masing role.
5. Metode kehadiran.
6. Bentuk dan format laporan.
7. Komponen penilaian KKN.
8. Kebutuhan aksesibilitas pengguna.

---

## 14. Kesimpulan

Dokumen ini menjadi pedoman awal pembuatan wireframe SIM-KKN UNUSIA.

Wireframe akan dikembangkan berdasarkan kebutuhan fungsional, user requirements, use case, dan user flow yang telah disusun.

Seluruh rancangan perlu melalui review internal tim dan validasi pihak LPPM sebelum dijadikan acuan final pengembangan antarmuka.
