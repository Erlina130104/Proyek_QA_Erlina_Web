# Dokumentasi Test Case

Folder ini berisi dokumentasi lengkap untuk 127 test case yang dibuat untuk website e-commerce (practicesoftwaretesting.com).

## Daftar File

- `Test_Case_Link.pdf` - File PDF yang berisi link ke Google Spreadsheet dengan semua 127 test case

## Cara Mengakses Test Case

1. Buka file `Test_Case_Link.pdf` dalam folder ini
2. Klik link Google Spreadsheet yang disediakan dalam PDF
3. Anda akan diarahkan ke dokumentasi test case lengkap dalam format Google Spreadsheet

## Ringkasan

Dokumentasi test case ini mencakup pengujian komprehensif berbagai fitur website e-commerce, mulai dari registrasi user, login, manajemen akun, katalog produk, hingga security testing.

## Struktur Test Case

Setiap test case didokumentasikan dengan struktur sebagai berikut:

| Kolom | Deskripsi |
|-------|-----------|
| **TC ID** | Identifier unik untuk setiap test case (contoh: REG-001, LGN-002) |
| **Judul Test Case** | Judul singkat yang mendeskripsikan test case |
| **Prioritas** | Level kepentingan (High, Medium, Low) |
| **Tipe** | Jenis pengujian (Functional, Validation, UI, Negative, dll) |
| **Pre-condition** | Kondisi awal yang harus dipenuhi sebelum eksekusi test |
| **Test Steps** | Langkah-langkah detail yang harus dilakukan |
| **Test Data** | Data spesifik yang digunakan untuk pengujian |
| **Expected Result** | Hasil yang diharapkan |
| **Actual Result** | Hasil aktual saat test dieksekusi |
| **Status** | PASS atau FAIL |
| **Catatan** | Catatan atau penjelasan tambahan |
| **Severity** | Level severity bug (jika ada: Critical, High, Medium, Low) |
| **Dampak Severity** | Dampak bug terhadap sistem |
| **Link JIRA** | Link ke laporan bug di JIRA (jika tersedia) |

## Kategori Test Case

### Ringkasan Test Case per Fitur

| No | Fitur | Test Case Positif | Test Case Negatif | Total |
|----|-------|-------------------|-------------------|-------|
| 1 | Customer Registration | 3 | 9 | 12 |
| 2 | Login | 8 | 6 | 14 |
| 3 | My Account Page | 11 | 1 | 12 |
| 4 | Home - Product Catalog Feature | 11 | - | 11 |
| 5 | Categories Feature - Hand Tools | 13 | - | 13 |
| 6 | Categories Feature - Power Tools | 17 | 1 | 18 |
| 7 | Categories Feature - Special Tools | 5 | 6 | 11 |
| 8 | Categories Feature - Rentals | 3 | - | 3 |
| 9 | Product Detail Page (PDP) - Rentals | 10 | - | 10 |
| 10 | Contact Feature | 5 | 6 | 11 |
| 11 | Security Negative Testing | - | 12 | 12 |
| **Total** | | **86** | **41** | **127** |

### Detail Test Case per Fitur

#### 1. Customer Registration (12 Test Case)

Pengujian fitur registrasi user baru meliputi:

**Test Case Positif (3):**
- REG-001: Verifikasi tampilan halaman registrasi
- REG-002: Registrasi dengan semua field valid
- REG-003: Validasi indikator kekuatan password

**Test Case Negatif (9):**
- REG-004: Registrasi tanpa mengisi field yang required
- REG-005: Validasi format email yang tidak valid
- REG-006: Validasi panjang password kurang dari 8 karakter
- REG-007: Validasi password tanpa huruf besar (GAGAL)
- REG-008: Validasi password tanpa karakter spesial (GAGAL)
- REG-009: Validasi indikator kekuatan password
- REG-010: Validasi format tanggal lahir yang tidak valid
- REG-011: Validasi nomor telepon non-numerik
- REG-012: Validasi tombol "Register" sebelum field diisi (GAGAL)

#### 2. Login (14 Test Case)
Pengujian fitur login dengan berbagai skenario kredensial valid dan tidak valid.

#### 3. My Account Page (12 Test Case)
Pengujian halaman akun user meliputi navigasi menu, edit profile, lihat favorites, lihat invoices, dan lihat messages.

#### 4. Home - Product Catalog Feature (11 Test Case)
Pengujian katalog produk di homepage meliputi tampilan produk, fungsi search, filtering dan sorting, serta pagination.

#### 5. Categories Feature - Hand Tools (13 Test Case)
Pengujian kategori Hand Tools dengan berbagai skenario browse dan filter.

#### 6. Categories Feature - Power Tools (18 Test Case)
Pengujian kategori Power Tools termasuk 1 test case negatif.

#### 7. Categories Feature - Special Tools (11 Test Case)
Pengujian kategori Special Tools dengan 5 test case positif dan 6 test case negatif.

#### 8. Categories Feature - Rentals (3 Test Case)
Pengujian kategori Rentals untuk produk-produk rental.

#### 9. Product Detail Page (PDP) - Rentals (10 Test Case)
Pengujian halaman detail produk kategori Rentals meliputi tampilan informasi produk, fungsi add to cart, spesifikasi produk, dan related products.

#### 10. Contact Feature (11 Test Case)
Pengujian form kontak dengan 5 test case positif dan 6 test case negatif.

#### 11. Security Negative Testing (12 Test Case)
Pengujian keamanan aplikasi meliputi pengujian SQL Injection, pengujian XSS, pengujian authentication, pengujian authorization, dan pengujian validasi input.

## Hasil Pengujian

| Metrik | Jumlah | Persentase |
|--------|--------|------------|
| **Total Test Case** | 127 | 100% |
| **Status PASS** | 118 | 92,9% |
| **Status FAIL** | 9 | 7,1% |

Dari 127 test case yang dieksekusi, 118 test case berhasil (pass) dan 9 test case gagal (fail) karena ditemukan bug.

**Rincian Hasil Pengujian:**
- Test Case Positif: 86 test case - memverifikasi fitur bekerja sesuai ekspektasi
- Test Case Negatif: 41 test case - memverifikasi penanganan error dan validasi input

## Bug yang Ditemukan

Dari 127 test case yang dieksekusi, ditemukan 9 bug dengan berbagai level severity.

### Ringkasan Laporan Bug

#### Bug Severity Kritis (3)

| Bug ID | Fitur | Masalah | Dampak Keamanan |
|--------|-------|---------|-----------------|
| **SEC-004** | Registration | Stored XSS pada field First Name | Risiko pencurian session dan injeksi script berbahaya |
| **SEC-006** | Search | Reflected XSS pada search bar | Dapat digunakan untuk phishing dan pencurian cookie |
| **SEC-007** | Login | Tidak ada proteksi brute force | Password dapat ditebak dengan percobaan tanpa batas |

#### Bug Severity Tinggi (1)

| Bug ID | Fitur | Masalah | Dampak |
|--------|-------|---------|--------|
| **CAT-ST-007** | Categories | Aplikasi tidak menangani URL kategori tidak valid dengan baik. Seharusnya menampilkan 404, bukan network error | Penanganan error yang buruk berdampak pada user experience dan SEO |

#### Bug Severity Sedang (5)

| Bug ID | Fitur | Masalah | Dampak |
|--------|-------|---------|--------|
| **REG-007** | Registration | Validasi password: pesan error uppercase hilang menyesatkan | User experience buruk dan pesan error membingungkan |
| **REG-008** | Registration | Validasi password: pesan error karakter spesial tidak informatif | User tidak memahami requirement password |
| **REG-012** | Registration | Tombol Register tidak dinonaktifkan sebelum field diisi | User experience buruk; multiple error muncul bersamaan |
| **CNT-001** | Contact | Pesan error yang menyesatkan tentang lampiran file kosong | User bingung; mencegah pengiriman pesan |
| **CAT-ST-008** | Categories | Status filter hilang saat refresh halaman | User experience buruk; user harus pilih ulang filter |

### Detail Bug Kritis

#### 1. SEC-004: Stored XSS pada Field First Name
- **Severity**: Kritis
- **Fitur**: Registration
- **Masalah**: Field First Name rentan terhadap serangan Stored XSS
- **Dampak Keamanan**: Penyerang dapat menyuntikkan script berbahaya yang dieksekusi saat user lain melihat profil, menyebabkan pencurian session dan potensi kompromi akun

#### 2. SEC-006: Reflected XSS pada Search Bar
- **Severity**: Kritis
- **Fitur**: Search
- **Masalah**: Search bar merefleksikan input user yang tidak disanitasi, memungkinkan serangan XSS
- **Dampak Keamanan**: Dapat dieksploitasi untuk serangan phishing dan pencurian cookies/session user

#### 3. SEC-007: Tidak Ada Proteksi Brute Force
- **Severity**: Kritis
- **Fitur**: Login
- **Masalah**: Sistem mengizinkan percobaan login tanpa batas tanpa rate limiting
- **Dampak Keamanan**: Penyerang dapat melakukan brute force attack untuk menebak password

### Detail Bug Severity Sedang

#### 1. REG-007: Validasi Password - Uppercase Hilang
- **Severity**: Sedang
- **Masalah**: Pesan error tidak akurat dan menyesatkan
- **Expected**: "Password harus mengandung minimal 1 huruf besar"
- **Actual**: "Password can not include invalid characters"
- **Dampak**: User experience buruk karena pesan error membingungkan

#### 2. REG-008: Validasi Password - Karakter Spesial Hilang
- **Severity**: Sedang
- **Masalah**: Pesan error tidak informatif
- **Expected**: "Password harus mengandung minimal 1 karakter spesial"
- **Actual**: "Password can not include invalid characters"
- **Dampak**: User tidak memahami apa yang salah dengan password mereka

#### 3. REG-012: Tombol Register Tidak Dinonaktifkan
- **Severity**: Sedang
- **Masalah**: Tombol Register dapat diklik sebelum field required diisi
- **Expected**: Tombol Register harus dinonaktifkan sampai semua field required terisi
- **Actual**: Tombol dapat diklik dan multiple error muncul bersamaan
- **Dampak**: User experience buruk; user bisa submit form kosong

## Metodologi Pengujian

**Desain Test Case**
- Dibuat berdasarkan requirements dan user stories
- Menggunakan teknik Equivalence Partitioning dan Boundary Value Analysis
- Mencakup skenario positif dan negatif

**Eksekusi Test**
- Manual testing tanpa menggunakan tool automation
- Testing dilakukan pada environment: https://practicesoftwaretesting.com
- Browser yang digunakan: Chrome/Firefox
- Dokumentasi dengan screenshot untuk setiap bug

**Pelaporan Bug**
- Setiap bug didokumentasikan dalam JIRA/Atlassian
- Mencakup: langkah reproduksi, expected vs actual result, severity, screenshot
- Link laporan bug disertakan dalam kolom test case

## Klasifikasi Severity

| Level | Deskripsi | Contoh |
|-------|-----------|--------|
| **Kritis** | System crash, data loss, security breach | SQL Injection berhasil |
| **Tinggi** | Fitur utama tidak berfungsi | Login gagal dengan kredensial valid |
| **Sedang** | Fitur bekerja tetapi ada masalah UX/validasi | Pesan error tidak jelas |
| **Rendah** | Typo, alignment, warna salah | Typo pada label |

## Cara Menggunakan Dokumentasi Ini

1. Buka file `Test_Case_Link.pdf` dalam folder ini
2. Klik link Google Spreadsheet yang disediakan
3. Pilih sheet fitur yang ingin ditest
4. Ikuti langkah-langkah pada kolom "Test Steps"
5. Gunakan test data yang tertera pada kolom "Test Data"
6. Dokumentasikan hasil:
   - Catat hasil pada kolom "Actual Result"
   - Tandai PASS atau FAIL pada kolom "Status"
   - Tambahkan screenshot jika ditemukan bug
7. Laporkan bug: Jika FAIL, dokumentasikan di JIRA dan tambahkan link

## Rekomendasi

1. **Prioritas Kritis**: Perbaiki semua kerentanan keamanan (XSS dan proteksi brute force) segera
2. Tingkatkan pesan error agar lebih spesifik dan user-friendly
3. Perbaiki validasi password dengan menampilkan requirement password secara jelas
4. Implementasikan pengelolaan state tombol untuk menonaktifkan tombol submit sampai form valid
5. Implementasikan penanganan error yang tepat untuk URL yang tidak valid (halaman 404)
6. Tambahkan session management dan rate limiting untuk percobaan login
7. Sanitasi semua input user untuk mencegah serangan XSS
8. Pertimbangkan automation untuk regression testing di masa depan
9. Lakukan penetration testing untuk mengidentifikasi kerentanan keamanan tambahan

## Catatan

- Dokumentasi test case lengkap dipelihara dalam Google Spreadsheet untuk kolaborasi mudah dan update real-time
- Link akses disediakan dalam file PDF untuk keamanan dan kontrol versi
- Semua test case diorganisir berdasarkan fitur dalam sheet terpisah di dalam spreadsheet

---

**Dibuat oleh**: Erlina Febiola Nainggolan  
**Periode Testing**: Desember 2025  
**Terakhir Diperbarui**: 6 Desember 2025  
**Environment**: https://practicesoftwaretesting.com