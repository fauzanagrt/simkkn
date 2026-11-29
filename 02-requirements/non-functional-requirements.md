# Kebutuhan Non-Fungsional (Non-Functional Requirements)
## Sistem Informasi Manajemen Kuliah Kerja Nyata (SIM-KKN) UNUSIA

### 1. Pendahuluan

Dokumen ini menjelaskan kebutuhan non-fungsional SIM-KKN UNUSIA yang berkaitan dengan kualitas, keamanan, performa, keandalan, kemudahan penggunaan, dan aspek teknis lainnya.

Kebutuhan non-fungsional digunakan sebagai standar kualitas yang harus diperhatikan selama proses perancangan, pengembangan, pengujian, dan pemeliharaan sistem.

Setiap kebutuhan diberikan identitas unik agar dapat ditelusuri dan diuji.

### 2. Keterangan Prioritas

| Kode | Prioritas | Keterangan |
|---|---|---|
| M | Must Have | Wajib dipenuhi pada implementasi awal. |
| S | Should Have | Penting dan direncanakan untuk dipenuhi. |
| C | Could Have | Dapat dipenuhi pada pengembangan lanjutan. |

### 3. Kebutuhan Non-Fungsional

## 3.1 Keamanan (Security)

Sistem harus melindungi data pengguna dan informasi kegiatan KKN dari akses maupun perubahan yang tidak sah.

| ID | Kebutuhan | Prioritas |
|---|---|---|
| NFR-SEC-001 | Sistem harus mewajibkan autentikasi sebelum pengguna mengakses fitur yang memerlukan login. | M |
| NFR-SEC-002 | Sistem harus menerapkan otorisasi berdasarkan peran dan kewenangan pengguna. | M |
| NFR-SEC-003 | Kata sandi pengguna harus disimpan menggunakan algoritma hashing yang aman, bukan dalam bentuk teks biasa. | M |
| NFR-SEC-004 | Sistem harus melakukan validasi terhadap seluruh input yang diterima. | M |
| NFR-SEC-005 | Sistem harus membatasi akses terhadap data mahasiswa dan dosen sesuai kewenangan pengguna. | M |
| NFR-SEC-006 | Sistem harus memvalidasi jenis dan ukuran file yang diunggah. | M |
| NFR-SEC-007 | Sistem harus mencegah akses tidak sah terhadap dokumen dan file yang bersifat terbatas. | M |
| NFR-SEC-008 | Sistem harus melindungi komunikasi data melalui HTTPS ketika diterapkan pada lingkungan produksi. | M |
| NFR-SEC-009 | Sistem harus menerapkan pengelolaan sesi pengguna yang aman. | M |
| NFR-SEC-010 | Sistem harus menyediakan pencatatan aktivitas penting untuk kebutuhan audit. | S |

**Kriteria penerimaan:**

- Pengguna yang belum login tidak dapat mengakses halaman terlindungi.
- Pengguna tidak dapat mengakses data di luar kewenangannya.
- Kata sandi tidak tersimpan sebagai teks biasa.
- File dengan format atau ukuran yang tidak diizinkan ditolak.
- Data sensitif tidak ditampilkan kepada pengguna yang tidak berwenang.

## 3.2 Performa (Performance)

Sistem harus memberikan respons yang wajar terhadap permintaan pengguna dan mampu memproses aktivitas utama secara efisien.

| ID | Kebutuhan | Prioritas |
|---|---|---|
| NFR-PER-001 | Sistem harus memberikan respons terhadap operasi umum dengan waktu yang wajar. | M |
| NFR-PER-002 | Sistem harus dapat menampilkan data menggunakan mekanisme pagination untuk daftar dengan jumlah data besar. | M |
| NFR-PER-003 | Sistem harus mengoptimalkan pengambilan data dari database. | M |
| NFR-PER-004 | Sistem harus dapat memproses impor data secara terstruktur dan memberikan informasi hasil pemrosesan. | M |
| NFR-PER-005 | Sistem harus menghindari pemuatan data yang tidak diperlukan oleh halaman pengguna. | S |
| NFR-PER-006 | Sistem harus mampu menangani permintaan pengguna secara bersamaan sesuai kapasitas infrastruktur yang ditentukan. | M |

**Target pengukuran awal:**

| Parameter | Target Awal |
|---|---|
| Respons API untuk operasi umum | Maksimal 2 detik pada kondisi pengujian yang ditentukan. |
| Pemuatan halaman utama | Maksimal 3 detik pada kondisi pengujian yang ditentukan. |
| Pagination | Tersedia pada daftar data yang berpotensi besar. |
| Impor data | Hasil proses dan kesalahan dapat diketahui pengguna. |

Target di atas merupakan sasaran awal, bukan jaminan performa pada semua kondisi. Pengujian harus mencatat lingkungan, ukuran data, jumlah pengguna bersamaan, dan persentil waktu respons.

## 3.3 Skalabilitas (Scalability)

Sistem harus dirancang agar kapasitas dan fungsi dapat dikembangkan seiring bertambahnya jumlah pengguna dan kebutuhan pengelolaan KKN.

| ID | Kebutuhan | Prioritas |
|---|---|---|
| NFR-SCA-001 | Sistem harus menggunakan struktur layanan yang modular sesuai tanggung jawab masing-masing layanan. | M |
| NFR-SCA-002 | Sistem harus memungkinkan pengembangan fitur baru tanpa mengharuskan perubahan besar pada seluruh layanan. | M |
| NFR-SCA-003 | Sistem harus memungkinkan peningkatan kapasitas layanan ketika kebutuhan pengguna bertambah. | S |
| NFR-SCA-004 | Komunikasi antarlayanan harus menggunakan kontrak API yang terdokumentasi. | M |
| NFR-SCA-005 | Sistem harus menghindari ketergantungan langsung antarlayanan yang tidak diperlukan. | M |

**Kriteria penerimaan:**

- Tanggung jawab layanan dapat diidentifikasi dengan jelas.
- Perubahan pada satu layanan tidak selalu mengharuskan perubahan pada layanan lainnya.
- Komunikasi antarlayanan menggunakan antarmuka yang terdokumentasi.

## 3.4 Keandalan dan Ketersediaan (Reliability and Availability)

Sistem harus mampu menjalankan fungsi utamanya secara konsisten dan menangani kegagalan dengan baik.

| ID | Kebutuhan | Prioritas |
|---|---|---|
| NFR-REL-001 | Sistem harus memberikan informasi yang jelas ketika terjadi kegagalan proses. | M |
| NFR-REL-002 | Sistem harus menjaga konsistensi data ketika terjadi kegagalan penyimpanan. | M |
| NFR-REL-003 | Sistem harus mencegah penyimpanan data ganda akibat pengiriman permintaan yang berulang pada proses yang sama. | M |
| NFR-REL-004 | Sistem harus menyediakan mekanisme pencadangan database. | M |
| NFR-REL-005 | Sistem harus menyediakan prosedur pemulihan data dari cadangan. | M |
| NFR-REL-006 | Sistem harus mencatat kesalahan penting untuk membantu proses penelusuran masalah. | M |
| NFR-REL-007 | Sistem harus mengelola kegagalan komunikasi antarlayanan dengan mekanisme penanganan yang sesuai. | S |

**Kriteria penerimaan:**

- Kegagalan proses tidak menyebabkan data tersimpan dalam kondisi tidak konsisten.
- Kesalahan dapat ditelusuri melalui log sistem.
- Backup dapat dibuat dan proses pemulihannya dapat diuji.
- Pengiriman permintaan berulang tidak menyebabkan duplikasi yang tidak diinginkan.

## 3.5 Kemudahan Penggunaan (Usability)

Sistem harus mudah dipahami dan digunakan oleh Admin/LPPM, DPL, serta mahasiswa dengan tingkat kemampuan teknis yang berbeda.

| ID | Kebutuhan | Prioritas |
|---|---|---|
| NFR-USA-001 | Sistem harus menyediakan antarmuka yang konsisten pada seluruh modul. | M |
| NFR-USA-002 | Navigasi sistem harus disesuaikan dengan peran pengguna. | M |
| NFR-USA-003 | Sistem harus menampilkan pesan keberhasilan dan kegagalan yang mudah dipahami. | M |
| NFR-USA-004 | Formulir harus menyediakan label dan petunjuk pengisian yang jelas. | M |
| NFR-USA-005 | Sistem harus menyediakan konfirmasi sebelum menjalankan tindakan penting yang berisiko mengubah atau menghapus data. | M |
| NFR-USA-006 | Sistem harus menggunakan bahasa Indonesia sebagai bahasa utama antarmuka. | M |
| NFR-USA-007 | Sistem harus menyediakan tampilan yang responsif pada berbagai ukuran layar. | M |
| NFR-USA-008 | Sistem harus menyediakan informasi status proses yang sedang berlangsung. | S |

**Kriteria penerimaan:**

- Menu yang ditampilkan sesuai dengan peran pengguna.
- Formulir memiliki label dan validasi yang jelas.
- Pengguna memperoleh umpan balik setelah melakukan tindakan.
- Antarmuka dapat digunakan pada desktop, tablet, dan smartphone.

## 3.6 Kompatibilitas (Compatibility)

Sistem harus dapat diakses melalui peramban modern pada berbagai perangkat.

| ID | Kebutuhan | Prioritas |
|---|---|---|
| NFR-COM-001 | Sistem harus mendukung peramban modern seperti Google Chrome, Mozilla Firefox, dan Microsoft Edge. | M |
| NFR-COM-002 | Sistem harus dapat diakses melalui perangkat desktop dan smartphone. | M |
| NFR-COM-003 | Tampilan sistem harus menyesuaikan resolusi dan ukuran layar. | M |
| NFR-COM-004 | Sistem harus menggunakan format pertukaran data yang umum digunakan, seperti JSON untuk API. | M |

**Kriteria penerimaan:**

- Halaman utama dan fitur inti dapat digunakan pada peramban yang ditentukan.
- Elemen antarmuka tidak mengalami kerusakan tata letak pada ukuran layar yang diuji.
- Komunikasi API menggunakan format data yang konsisten.

## 3.7 Kemudahan Pemeliharaan (Maintainability)

Sistem harus memiliki struktur kode dan dokumentasi yang mempermudah proses pemeliharaan serta pengembangan.

| ID | Kebutuhan | Prioritas |
|---|---|---|
| NFR-MAI-001 | Setiap layanan harus memiliki tanggung jawab yang terdokumentasi. | M |
| NFR-MAI-002 | Kode program harus mengikuti standar penulisan yang disepakati tim. | M |
| NFR-MAI-003 | Sistem harus memiliki dokumentasi API. | M |
| NFR-MAI-004 | Sistem harus memisahkan konfigurasi lingkungan dari kode sumber. | M |
| NFR-MAI-005 | Sistem harus memiliki pengujian terhadap fungsi-fungsi penting. | M |
| NFR-MAI-006 | Perubahan kode harus dikelola menggunakan version control. | M |
| NFR-MAI-007 | Sistem harus menyediakan dokumentasi proses instalasi dan konfigurasi lingkungan pengembangan. | M |

**Kriteria penerimaan:**

- Struktur proyek dapat dipahami oleh anggota tim.
- Dokumentasi API tersedia untuk layanan yang dikembangkan.
- Konfigurasi rahasia tidak ditulis langsung dalam kode sumber.
- Perubahan kode dapat ditelusuri melalui version control.

## 3.8 Integritas Data (Data Integrity)

Sistem harus menjaga keakuratan, konsistensi, dan keterkaitan data yang disimpan.

| ID | Kebutuhan | Prioritas |
|---|---|---|
| NFR-DAT-001 | Database harus menerapkan constraint untuk menjaga validitas data. | M |
| NFR-DAT-002 | Sistem harus menerapkan validasi terhadap data yang dimasukkan pengguna. | M |
| NFR-DAT-003 | Sistem harus menjaga hubungan antarentitas sesuai aturan data yang ditetapkan. | M |
| NFR-DAT-004 | Sistem harus mencegah duplikasi data berdasarkan identitas unik yang ditentukan. | M |
| NFR-DAT-005 | Perubahan data penting harus dapat ditelusuri apabila diwajibkan oleh kebijakan audit. | S |
| NFR-DAT-006 | Sistem harus mempertahankan keterkaitan data historis dengan periode KKN. | M |

**Kriteria penerimaan:**

- Data yang tidak memenuhi aturan validasi ditolak.
- Relasi data mengikuti aturan integritas database.
- Data historis tetap dapat ditelusuri.
- Identitas unik tidak boleh memiliki duplikasi yang tidak diizinkan.

## 3.9 Privasi dan Perlindungan Data

Sistem harus memperhatikan perlindungan informasi pribadi pengguna dan data kegiatan KKN.

| ID | Kebutuhan | Prioritas |
|---|---|---|
| NFR-PRI-001 | Sistem hanya boleh mengumpulkan data yang diperlukan untuk operasional KKN. | M |
| NFR-PRI-002 | Sistem harus membatasi tampilan data pribadi berdasarkan kewenangan pengguna. | M |
| NFR-PRI-003 | Sistem harus menyediakan pengelolaan dokumen pribadi secara terbatas. | M |
| NFR-PRI-004 | Data pribadi tidak boleh ditampilkan dalam laporan publik tanpa dasar dan kewenangan yang sesuai. | M |
| NFR-PRI-005 | Pengelolaan dan penyimpanan data harus memperhatikan ketentuan perlindungan data pribadi yang berlaku. | M |

**Kriteria penerimaan:**

- Data pribadi hanya dapat diakses oleh pihak yang berwenang.
- Dokumen pribadi tidak dapat diakses secara bebas melalui tautan publik.
- Data yang diekspor mengikuti pembatasan hak akses.

## 3.10 Observabilitas dan Logging

Sistem harus menyediakan informasi teknis yang membantu tim pengembang dalam memantau kondisi layanan dan menemukan kesalahan.

| ID | Kebutuhan | Prioritas |
|---|---|---|
| NFR-OBS-001 | Setiap layanan harus mencatat kesalahan yang terjadi. | M |
| NFR-OBS-002 | Log harus memuat informasi waktu dan konteks kesalahan yang relevan. | M |
| NFR-OBS-003 | Sistem harus menyediakan identitas korelasi permintaan untuk membantu penelusuran proses antarlayanan. | S |
| NFR-OBS-004 | Sistem harus dapat memantau status layanan utama. | S |
| NFR-OBS-005 | Informasi sensitif seperti kata sandi dan token tidak boleh ditulis ke dalam log. | M |

### 4. Target Kualitas Sistem

Target berikut merupakan sasaran awal yang akan digunakan sebagai acuan pengujian.

| Aspek | Target Awal | Metode Pengujian |
|---|---|---|
| Respons API | Maksimal 2 detik untuk operasi umum pada kondisi uji yang ditentukan. | Performance Testing |
| Pemuatan halaman | Maksimal 3 detik pada kondisi uji yang ditentukan. | Performance Testing |
| Keamanan autentikasi | Seluruh endpoint terlindungi harus memvalidasi autentikasi dan otorisasi. | Security Testing |
| Kompatibilitas | Berfungsi pada Chrome, Firefox, dan Edge versi yang ditentukan. | Compatibility Testing |
| Responsivitas | Dapat digunakan pada desktop dan smartphone. | UI Testing |
| Backup | Backup database dapat dibuat dan dipulihkan. | Recovery Testing |
| Integritas data | Seluruh constraint dan validasi utama berfungsi. | Integration Testing |

Target performa perlu diuji dengan kondisi perangkat, konfigurasi server, ukuran dataset, dan jumlah pengguna bersamaan yang terdokumentasi. Target ketersediaan produksi, RTO, dan RPO akan ditentukan setelah lingkungan deployment diketahui.

### 5. Lingkungan Pengembangan dan Pengujian

Pada tahap awal, pengembangan dilakukan menggunakan lingkungan lokal (localhost).

Lingkungan tersebut digunakan untuk:

1. Mengembangkan frontend dan backend.
2. Menjalankan database PostgreSQL.
3. Menguji komunikasi antarlayanan.
4. Melakukan pengujian fungsional dan integrasi.
5. Memeriksa keamanan dan validasi data.
6. Melakukan pengujian performa awal.

Lingkungan produksi akan ditentukan pada tahap perencanaan deployment.

### 6. Validasi Kebutuhan Non-Fungsional

Setiap kebutuhan non-fungsional harus dapat diverifikasi melalui metode pengujian yang sesuai.

Metode pengujian meliputi:

- Performance Testing.
- Security Testing.
- Usability Testing.
- Compatibility Testing.
- Integration Testing.
- Recovery Testing.
- Data Integrity Testing.

Kebutuhan yang belum memiliki target pengukuran pasti akan diperbarui setelah kapasitas infrastruktur dan kebutuhan operasional diketahui.

### 7. Status Dokumen

Dokumen ini merupakan rancangan awal kebutuhan non-fungsional SIM-KKN UNUSIA.

Target kualitas, kapasitas pengguna, tingkat ketersediaan, serta standar keamanan perlu ditinjau dan disepakati oleh tim pengembang bersama pihak terkait sebelum menjadi baseline final.