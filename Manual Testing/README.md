# Dokumentasi Test Case

Folder ini berisi dokumentasi lengkap untuk 127 test case yang dibuat untuk situs web e-commerce (practicesoftwaretesting.com).

## Daftar File

- `Test_Case_Link.pdf` - File PDF berisi link ke Google Spreadsheet dengan semua 127 test case

## Cara Mengakses Test Case

1. Buka file `Test_Case_Link.pdf` di folder ini
2. Klik link Google Spreadsheet yang tersedia di PDF
3. Anda akan diarahkan ke dokumentasi test case lengkap dalam format Google Spreadsheet

## Gambaran Umum

Dokumentasi test case ini mencakup pengujian komprehensif berbagai fitur situs web e-commerce, dari registrasi pengguna, login, manajemen akun, katalog produk, hingga pengujian keamanan.

## Struktur Test Case

Setiap test case didokumentasikan dengan struktur berikut:

| Kolom | Deskripsi |
|-------|-----------|
| **TC ID** | Identifier unik untuk setiap test case (contoh: REG-001, LGN-002) |
| **Judul Test Case** | Judul singkat yang menjelaskan test case |
| **Prioritas** | Tingkat kepentingan (High, Medium, Low) |
| **Tipe** | Jenis pengujian (Functional, Validation, UI, Negative, dll.) |
| **Pra-kondisi** | Kondisi awal yang harus dipenuhi sebelum eksekusi test |
| **Langkah Test** | Langkah detail yang harus dilakukan |
| **Data Test** | Data spesifik yang digunakan untuk pengujian |
| **Hasil yang Diharapkan** | Outcome yang diharapkan |
| **Hasil Aktual** | Outcome aktual ketika test dieksekusi |
| **Status** | PASS atau FAIL |
| **Catatan** | Catatan atau penjelasan tambahan |
| **Severity** | Tingkat keparahan bug (jika ada: Critical, High, Medium, Low) |
| **Dampak Severity** | Dampak bug pada sistem |
| **Link JIRA** | Link ke laporan bug di JIRA (jika tersedia) |

## Kategori Test Case

### Ringkasan Test Case per Fitur

| No | Fitur | Test Case Positif | Test Case Negatif | Total |
|----|-------|-------------------|-------------------|-------|
| 1 | Registrasi Customer | 3 | 9 | 12 |
| 2 | Login | 8 | 6 | 14 |
| 3 | Halaman My Account | 11 | 1 | 12 |
| 4 | Fitur Home - Katalog Produk | 11 | - | 11 |
| 5 | Fitur Kategori - Hand Tools | 13 | - | 13 |
| 6 | Fitur Kategori - Power Tools | 17 | 1 | 18 |
| 7 | Fitur Kategori - Special Tools | 5 | 6 | 11 |
| 8 | Fitur Kategori - Rentals | 3 | - | 3 |
| 9 | Halaman Detail Produk (PDP) - Rentals | 10 | - | 10 |
| 10 | Fitur Contact | 5 | 6 | 11 |
| 11 | Pengujian Negatif Keamanan | - | 12 | 12 |
| **Total** | | **86** | **41** | **127** |

### Detail Test Case per Fitur

#### 1. Registrasi Customer (12 Test Case)

Pengujian fitur registrasi pengguna baru termasuk:

**Test Case Positif (3):**
- REG-001: Verifikasi tampilan halaman registrasi
- REG-002: Registrasi dengan semua kolom valid
- REG-003: Validasi indikator kekuatan password

**Test Case Negatif (9):**
- REG-004: Registrasi tanpa mengisi kolom yang diperlukan
- REG-005: Validasi format email tidak valid
- REG-006: Validasi panjang password kurang dari 8 karakter
- REG-007: Validasi password tanpa huruf kapital (GAGAL)
- REG-008: Validasi password tanpa karakter khusus (GAGAL)
- REG-009: Validasi indikator kekuatan password
- REG-010: Validasi format tanggal lahir tidak valid
- REG-011: Validasi nomor telepon non-numerik
- REG-012: Validasi tombol "Register" sebelum kolom diisi (GAGAL)

#### 2. Login (14 Test Case)
Pengujian fitur login dengan berbagai skenario kredensial valid dan tidak valid.

#### 3. Halaman My Account (12 Test Case)
Pengujian fungsionalitas halaman akun pengguna termasuk navigasi menu, edit profil, lihat favorit, lihat invoice, dan lihat pesan.

#### 4. Fitur Home - Katalog Produk (11 Test Case)
Pengujian katalog produk di halaman utama termasuk tampilan produk, fungsi pencarian, filtering dan sorting, serta pagination.

#### 5. Fitur Kategori - Hand Tools (13 Test Case)
Pengujian kategori Hand Tools dengan berbagai skenario browse dan filter.

#### 6. Fitur Kategori - Power Tools (18 Test Case)
Pengujian kategori Power Tools termasuk 1 test case negatif.

#### 7. Fitur Kategori - Special Tools (11 Test Case)
Pengujian kategori Special Tools dengan 5 test case positif dan 6 test case negatif.

#### 8. Fitur Kategori - Rentals (3 Test Case)
Pengujian kategori Rentals untuk produk rental.

#### 9. Halaman Detail Produk (PDP) - Rentals (10 Test Case)
Pengujian halaman detail produk untuk kategori Rentals termasuk tampilan informasi produk, fungsi tambah ke keranjang, spesifikasi produk, dan produk terkait.

#### 10. Fitur Contact (11 Test Case)
Pengujian form kontak dengan 5 test case positif dan 6 test case negatif.

#### 11. Pengujian Negatif Keamanan (12 Test Case)
Pengujian keamanan aplikasi termasuk pengujian SQL Injection, pengujian XSS, pengujian autentikasi, pengujian otorisasi, dan pengujian validasi input.

## Hasil Pengujian

| Metrik | Jumlah | Persentase |
|--------|--------|------------|
| **Total Test Case** | 127 | 100% |
| **Status PASS** | 118 | 92.9% |
| **Status FAIL** | 9 | 7.1% |

Dari 127 test case yang dieksekusi, 118 test case berhasil dan 9 test case gagal karena bug yang ditemukan.

**Rincian Hasil Pengujian:**
- Test Case Positif: 86 test case - memverifikasi fitur bekerja sesuai harapan
- Test Case Negatif: 41 test case - memverifikasi penanganan error dan validasi input

## Bug yang Ditemukan

Dari 127 test case yang dieksekusi, ditemukan 9 bug dengan berbagai tingkat keparahan.

### Laporan Ringkasan Bug

#### Bug Keparahan Kritis (3)

| Bug ID | Fitur | Masalah | Dampak Keamanan |
|--------|-------|---------|-----------------|
| **SEC-004** | Registrasi | Stored XSS di kolom First Name | Risiko pencurian sesi dan injeksi skrip berbahaya |
| **SEC-006** | Pencarian | Reflected XSS di search bar | Dapat digunakan untuk phishing dan pencurian cookie |
| **SEC-007** | Login | Tidak ada perlindungan brute force | Password dapat ditebak dengan percobaan tanpa batas |

#### Bug Keparahan Tinggi (1)

| Bug ID | Fitur | Masalah | Dampak |
|--------|-------|---------|--------|
| **CAT-ST-007** | Kategori | Aplikasi tidak menangani URL kategori tidak valid dengan baik. Seharusnya menampilkan 404, bukan network error | Penanganan error buruk berdampak pada pengalaman pengguna dan SEO |

#### Bug Keparahan Sedang (5)

| Bug ID | Fitur | Masalah | Dampak |
|--------|-------|---------|--------|
| **REG-007** | Registrasi | Validasi password: pesan error missing uppercase menyesatkan | Pengalaman pengguna buruk dan pesan error membingungkan |
| **REG-008** | Registrasi | Validasi password: pesan error missing special character tidak informatif | Pengguna tidak memahami persyaratan password |
| **REG-012** | Registrasi | Tombol Register tidak dinonaktifkan sebelum kolom diisi | Pengalaman pengguna buruk; beberapa error muncul sekaligus |
| **CNT-001** | Contact | Pesan error menyesatkan tentang lampiran file kosong | Kebingungan pengguna; mencegah pengiriman pesan |
| **CAT-ST-008** | Kategori | Status filter hilang saat refresh halaman | Pengalaman pengguna buruk; pengguna harus memilih ulang filter |

### Detail Bug Kritis

#### 1. SEC-004: Stored XSS di Kolom First Name
- **Keparahan**: Kritis
- **Fitur**: Registrasi
- **Masalah**: Kolom First Name rentan terhadap serangan Stored XSS
- **Dampak Keamanan**: Penyerang dapat menyuntikkan skrip berbahaya yang dieksekusi ketika pengguna lain melihat profil, menyebabkan pencurian sesi dan potensi kompromi akun

#### 2. SEC-006: Reflected XSS di Search Bar
- **Keparahan**: Kritis
- **Fitur**: Pencarian
- **Masalah**: Search bar mencerminkan input pengguna yang tidak disanitasi, memungkinkan serangan XSS
- **Dampak Keamanan**: Dapat dieksploitasi untuk serangan phishing dan pencurian cookie/sesi pengguna

#### 3. SEC-007: Tidak Ada Perlindungan Brute Force
- **Keparahan**: Kritis
- **Fitur**: Login
- **Masalah**: Sistem mengizinkan percobaan login tanpa batas tanpa rate limiting
- **Dampak Keamanan**: Penyerang dapat melakukan serangan brute force untuk menebak password

### Detail Bug Keparahan Sedang

#### 1. REG-007: Validasi Password - Missing Uppercase
- **Keparahan**: Sedang
- **Masalah**: Pesan error tidak akurat dan menyesatkan
- **Diharapkan**: "Password harus berisi minimal 1 huruf kapital"
- **Aktual**: "Password can not include invalid characters"
- **Dampak**: Pengalaman pengguna buruk karena pesan error membingungkan

#### 2. REG-008: Validasi Password - Missing Special Character
- **Keparahan**: Sedang
- **Masalah**: Pesan error tidak informatif
- **Diharapkan**: "Password harus berisi minimal 1 karakter khusus"
- **Aktual**: "Password can not include invalid characters"
- **Dampak**: Pengguna tidak memahami apa yang salah dengan password mereka

#### 3. REG-012: Tombol Register Tidak Dinonaktifkan
- **Keparahan**: Sedang
- **Masalah**: Tombol register dapat diklik sebelum kolom yang diperlukan diisi
- **Diharapkan**: Tombol register harus dinonaktifkan sampai semua kolom yang diperlukan diisi
- **Aktual**: Tombol dapat diklik dan beberapa error muncul bersamaan
- **Dampak**: Pengalaman pengguna buruk; pengguna dapat submit form kosong

## Metodologi Pengujian

**Desain Test Case**
- Berdasarkan requirement dan user story
- Menggunakan teknik Equivalence Partitioning dan Boundary Value Analysis
- Mencakup skenario positif dan negatif

**Eksekusi Test**
- Pengujian manual tanpa alat otomasi
- Pengujian dilakukan pada environment: https://practicesoftwaretesting.com
- Browser yang digunakan: Chrome/Firefox
- Dokumentasi dengan screenshot untuk setiap bug

**Pelaporan Bug**
- Setiap bug didokumentasikan di JIRA/Atlassian
- Mencakup: langkah reproduksi, expected vs actual result, severity, screenshot
- Link laporan bug disertakan di kolom test case

## Klasifikasi Keparahan

| Level | Deskripsi | Contoh |
|-------|-----------|--------|
| **Critical** | Crash sistem, kehilangan data, pelanggaran keamanan | SQL Injection berhasil |
| **High** | Fitur utama tidak berfungsi | Login gagal dengan kredensial valid |
| **Medium** | Fitur bekerja tetapi ada masalah UX/validasi | Pesan error tidak jelas |
| **Low** | Typo, alignment, warna salah | Typo label |

## Cara Menggunakan Dokumentasi Ini

1. Buka file `Test_Case_Link.pdf` di folder ini
2. Klik link Google Spreadsheet yang tersedia
3. Pilih sheet fitur yang ingin diuji
4. Ikuti langkah-langkah di kolom "Langkah Test"
5. Gunakan data test yang tercantum di kolom "Data Test"
6. Dokumentasikan hasil:
   - Catat hasil di kolom "Hasil Aktual"
   - Tandai PASS atau FAIL di kolom "Status"
   - Tambahkan screenshot jika bug ditemukan
7. Laporkan bug: Jika FAIL, dokumentasikan di JIRA dan tambahkan link

## Tools yang Digunakan

- Google Spreadsheet untuk dokumentasi test case
- Browser DevTools untuk inspeksi elemen dan debugging
- JIRA/Atlassian untuk bug tracking dan manajemen proyek
- Screenshot tools untuk dokumentasi visual bug
- Postman untuk pengujian API (jika diperlukan)

## Kesimpulan

Dari 127 test case yang dieksekusi, 92.9% berhasil dan 7.1% gagal. Sebagian besar fitur berfungsi dengan baik, namun ditemukan 9 bug yang perlu diperbaiki, terutama terkait kerentanan keamanan, validasi, dan pesan error yang tidak informatif.

## Rekomendasi

1. **Prioritas Kritis**: Perbaiki semua kerentanan keamanan (XSS dan perlindungan brute force) segera
2. Tingkatkan pesan error agar lebih spesifik dan ramah pengguna
3. Tingkatkan validasi password dengan menampilkan persyaratan password dengan jelas
4. Implementasikan manajemen state tombol untuk menonaktifkan tombol submit sampai form valid
5. Implementasikan penanganan error yang tepat untuk URL tidak valid (halaman 404)
6. Tambahkan manajemen sesi dan rate limiting untuk percobaan login
7. Sanitasi semua input pengguna untuk mencegah serangan XSS
8. Pertimbangkan otomasi untuk regression testing di masa depan
9. Lakukan penetration testing untuk mengidentifikasi kerentanan keamanan tambahan

## Catatan

- Dokumentasi test case lengkap dipelihara di Google Spreadsheet untuk kolaborasi mudah dan update real-time
- Link akses disediakan di file PDF untuk keamanan dan kontrol versi
- Semua test case diorganisir berdasarkan fitur di sheet terpisah dalam spreadsheet

---

**Dibuat oleh**: Erlina Febiola Nainggolan  
**Periode Pengujian**: Desember 2025  
**Terakhir Diperbarui**: 6 Desember 2025  
**Environment**: https://practicesoftwaretesting.com