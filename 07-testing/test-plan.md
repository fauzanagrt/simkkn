# Test Plan

## 1. Tujuan
Menentukan pendekatan pengujian untuk memastikan fitur SIM-KKN berjalan sesuai kebutuhan yang terdokumentasi.

## 2. Jenis Pengujian
- Unit testing: menguji fungsi atau komponen secara terisolasi.
- Integration testing: menguji komunikasi antarservice dan database.
- API testing: menguji endpoint, validasi, autentikasi, dan respons.
- System testing: menguji alur sistem secara menyeluruh.
- User acceptance testing (UAT): memvalidasi sistem bersama perwakilan pengguna.
- Security testing dasar: memeriksa autentikasi, otorisasi, dan validasi input.

## 3. Skenario Pengujian Awal

| ID | Skenario | Hasil yang diharapkan |
|---|---|---|
| TC-001 | Login dengan akun valid | Pengguna masuk ke dashboard sesuai peran |
| TC-002 | Login dengan password salah | Akses ditolak dan pesan aman ditampilkan |
| TC-003 | Admin mengimpor file valid | Pratinjau dan hasil impor tampil |
| TC-004 | Admin mengimpor file dengan header salah | Sistem menolak atau menandai kesalahan |
| TC-005 | File impor mengandung NIM duplikat | Duplikasi terdeteksi dan dilaporkan |
| TC-006 | Admin membuat kelompok | Kelompok tersimpan |
| TC-007 | Mahasiswa mencoba membuka data kelompok lain | Akses ditolak jika tidak berwenang |
| TC-008 | Mahasiswa mengirim logbook | Logbook tersimpan |
| TC-009 | DPL memeriksa logbook bimbingan | Review tersimpan |
| TC-010 | DPL mencoba mengakses kelompok yang bukan bimbingannya | Akses ditolak |
| TC-011 | Mahasiswa mengunggah laporan | Status pengumpulan diperbarui |
| TC-012 | DPL mengisi penilaian | Nilai tersimpan sesuai aturan |

## 4. Format Hasil Pengujian
| Test ID | Tanggal | Penguji | Hasil aktual | Status (Pass/Fail) | Catatan |
|---|---|---|---|---|---|
| TC-XXX | | | | | |

## 5. Kriteria Kelulusan
- Seluruh skenario kritis lulus.
- Tidak ada akses lintas peran yang tidak sah.
- Validasi data impor berjalan sesuai aturan.
- Alur utama dapat diselesaikan tanpa kesalahan kritis.
- Temuan UAT dicatat dan ditindaklanjuti.
