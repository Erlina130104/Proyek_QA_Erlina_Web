# Portfolio QA Tester - Erlina Febiola Nainggolan

Halo, saya Erlina Febiola Nainggolan, seorang QA Tester dengan pengalaman dalam pengujian aplikasi web dan API. Dalam repositori ini, saya mendokumentasikan semua pekerjaan pengujian yang telah saya selesaikan.

## Tentang Portfolio Ini

Portfolio ini berisi dokumentasi lengkap pengujian yang saya lakukan pada sebuah website e-commerce (practicesoftwaretesting.com). Pengujian mencakup manual testing, API testing, test automation, security testing, dan regression testing.

Saya telah membuat dan mengeksekusi 127 test case dengan hasil 92,9% pass dan 7,1% fail. Dari pengujian ini, saya menemukan 9 bug yang perlu diperbaiki, termasuk 3 kerentanan keamanan kritis. Setelah bug dilaporkan, saya melakukan regression testing untuk memverifikasi perbaikan dengan hasil 2 dari 9 bugs berhasil diperbaiki.

## Struktur Folder

### Tes_Case_Link
Folder ini berisi link ke file Excel dengan 127 test case yang saya dokumentasikan dalam Google Spreadsheet. Test case mencakup semua fitur utama website:
- Customer Registration (12 test case)
- User Login (14 test case)
- My Account Page (12 test case)
- Home - Product Catalog Feature (11 test case)
- Categories Feature - Hand Tools (13 test case)
- Categories Feature - Power Tools (18 test case)
- Categories Feature - Special Tools (11 test case)
- Categories Feature - Rentals (3 test case)
- Sub-bagian: Product Detail Page - Rentals (10 test case)
- Contact Feature (11 test case)
- Security Negative Testing (12 test case)

Setiap test case memiliki dokumentasi lengkap meliputi TC ID, prioritas, tipe, pre-condition, test steps, test data, expected result, actual result, status (PASS/FAIL), catatan tambahan, severity, dan link JIRA untuk pelacakan bug.

### Manual_Testing
Folder ini berisi dokumentasi test case yang dieksekusi secara manual. Di dalamnya terdapat screenshot hasil pengujian, bug report, dan temuan kerentanan keamanan.

Strukturnya dibagi berdasarkan fitur:
- Categories Feature - Power Tools
- Categories Feature - Rentals
- Categories Feature - Special Tools
- Categories Feature - Hand Tools
- Contact Feature
- Customer Registration Feature
- Home_Product Catalog Feature
- Login Feature
- My Account Page
- Security Negative Test

### Bug_Reporting_JIRA
Folder ini berisi laporan bug lengkap yang saya buat dalam format JIRA. Setiap bug didokumentasikan dengan format standar industri yang mencakup:
- Bug ID dan nomor pelacakan
- Judul dan deskripsi yang jelas
- Level Priority/Severity
- Langkah-langkah reproduksi yang detail
- Expected vs Actual result
- Screenshot sebagai bukti
- Label dan kategori bug
- Analisis dampak keamanan

Total 9 laporan bug dalam format PDF:
- BW-1: Kerentanan Stored XSS pada field First Name (Registration)
- BW-2: Kerentanan Reflected XSS pada search bar
- BW-3: Tidak ada perlindungan brute force pada Login
- BW-4: Aplikasi tidak menangani URL kategori yang tidak valid dengan baik
- BW-5: Pesan error validasi password untuk uppercase yang hilang menyesatkan
- BW-6: Tombol Register tidak dinonaktifkan sebelum field diisi
- BW-7: Pesan error yang menyesatkan tentang lampiran file kosong
- BW-8: Status filter hilang saat halaman di-refresh
- BW-9: Pesan error validasi password untuk karakter spesial yang hilang tidak informatif

### Regression_Testing
Folder ini berisi dokumentasi regression testing yang dilakukan untuk memverifikasi perbaikan bug yang telah dilaporkan. Regression testing dilakukan menggunakan Google Forms sebagai tools dokumentasi.

Isi folder:
- Link Google Form Regression Testing
- Screenshot evidence untuk setiap bug yang ditest ulang (PQEFN-1 sampai PQEFN-9)
- Dokumentasi hasil regression testing dengan status FIXED/FAILED/PARTIAL
- Test results and findings untuk setiap bug verification

Hasil Regression Testing:
- Total bug yang ditest: 9 bugs
- Bug yang FIXED: 2 bugs (22.22%)
  - PQEFN-3: Brute force protection berhasil diimplementasikan
  - PQEFN-8: Field attachment sekarang bersifat optional
- Bug yang masih FAILED: 7 bugs (77.78%)
  - 2 Critical security bugs (XSS vulnerabilities)
  - 1 High severity bug (URL error handling)
  - 4 Medium severity bugs (validation & UX issues)

### tes_api
Dalam folder ini, saya mendokumentasikan pengujian API yang dilakukan dengan Postman. Pengujian mencakup beberapa endpoint penting:
- Login endpoint (POST)
- Get Products endpoint (GET)
- Add to Cart endpoint (POST)
- User Profile endpoint (GET)
- Negative test case

Dari hasil pengujian, semua endpoint berjalan sesuai ekspektasi dengan response time yang baik dan status code yang sesuai.

### tes_automation
Folder ini berisi skrip otomasi pengujian yang saya buat dengan Selenium. Beberapa skrip otomasi telah dibuat untuk menguji fitur utama:
- Otomasi Login
- Otomasi pencarian produk
- Otomasi filtering produk
- Otomasi add to cart

### CV_QA
Folder ini berisi CV saya dalam format PDF yang mencakup:
- Profil profesional
- Pengalaman kerja dan proyek
- Keterampilan teknis (Manual Testing, Automation, API Testing, Security Testing, Regression Testing)
- Tools yang dikuasai (Selenium, Postman, JIRA, Google Forms, Excel, dll)
- Sertifikasi dan pelatihan
- Informasi kontak

## Hasil Pengujian

### Initial Testing Results

| Metrik | Jumlah | Persentase |
|--------|--------|------------|
| Total Test Case | 127 | 100% |
| Status PASS | 118 | 92,9% |
| Status FAIL | 9 | 7,1% |

### Regression Testing Results

| Metrik | Jumlah | Persentase |
|--------|--------|------------|
| Total Bug Ditest | 9 | 100% |
| Bug FIXED | 2 | 22,22% |
| Bug FAILED | 7 | 77,78% |
| Bug PARTIAL | 0 | 0% |

### Rincian Test Case

| No | Fitur | Positif | Negatif | Total |
|----|-------|---------|---------|-------|
| 1 | Customer Registration | 3 | 9 | 12 |
| 2 | Login | 8 | 6 | 14 |
| 3 | My Account Page | 11 | 1 | 12 |
| 4 | Home - Product Catalog Feature | 11 | - | 11 |
| 5 | Categories Feature - Hand Tools | 13 | - | 13 |
| 6 | Categories Feature - Power Tools | 17 | 1 | 18 |
| 7 | Categories Feature - Special Tools | 5 | 6 | 11 |
| 8 | Categories Feature - Rentals | 3 | - | 3 |
| 9 | Product Detail Page - Rentals | 10 | - | 10 |
| 10 | Contact Feature | 5 | 6 | 11 |
| 11 | Security Negative Testing | - | 12 | 12 |

### Bug yang Ditemukan

#### Severity Kritis (3 bug)

**1. SEC-004: Stored XSS pada Form Registrasi**
- **Severity**: Kritis
- **Lokasi**: Field First Name pada halaman registrasi
- **Masalah**: Script berbahaya dapat disimpan di database dan dieksekusi saat data user ditampilkan
- **Reproduksi**: Input `<script>alert('XSS')</script>` pada field First Name
- **Dampak**: Risiko pencurian session, pencurian cookie, dan injeksi script berbahaya yang mengancam user lain
- **Laporan Bug**: BW-1 - Didokumentasikan dalam format JIRA
- **Status Regression**: FAILED - Bug masih dapat direproduksi

**2. SEC-006: Reflected XSS pada Search Bar**
- **Severity**: Kritis
- **Lokasi**: Search bar pada halaman Home
- **Masalah**: Input pencarian tidak disanitasi sehingga script dapat dieksekusi langsung
- **Reproduksi**: Cari dengan input `<script>alert('Hacked')</script>`
- **Dampak**: Dapat digunakan untuk phishing, pencurian cookie melalui link yang dibagikan
- **Laporan Bug**: BW-2 - Didokumentasikan dalam format JIRA
- **Status Regression**: FAILED - Bug masih dapat direproduksi

**3. SEC-007: Tidak Ada Perlindungan Brute Force**
- **Severity**: Kritis
- **Lokasi**: Halaman Login
- **Masalah**: Tidak ada pembatasan percobaan login atau CAPTCHA
- **Dampak**: Password dapat ditebak dengan percobaan tanpa batas (brute force attack)
- **Laporan Bug**: BW-3 - Didokumentasikan dalam format JIRA
- **Status Regression**: FIXED - Account lockout mechanism berhasil diimplementasikan

#### Severity Tinggi (1 bug)

**4. CAT-ST-007: Penanganan URL Kategori yang Tidak Valid**
- **Severity**: Tinggi
- **Lokasi**: Halaman Categories
- **Masalah**: Aplikasi menampilkan network error untuk URL kategori yang tidak valid alih-alih halaman 404
- **Dampak**: Penanganan error yang buruk berdampak pada pengalaman pengguna dan SEO
- **Laporan Bug**: BW-4 - Didokumentasikan dalam format JIRA
- **Status Regression**: FAILED - Tidak ada proper 404 error page

#### Severity Sedang (5 bug)

**5. REG-007: Validasi Password - Uppercase Hilang**
- **Severity**: Sedang
- **Masalah**: Pesan error tidak akurat dan menyesatkan
- **Expected**: "Password harus mengandung minimal 1 huruf besar"
- **Actual**: "Password can not include invalid characters"
- **Dampak**: Pengalaman pengguna yang buruk karena pesan error yang membingungkan
- **Laporan Bug**: BW-5 - Didokumentasikan dalam format JIRA
- **Status Regression**: FAILED - Pesan error masih tidak jelas

**6. REG-012: Tombol Register Tidak Dinonaktifkan**
- **Severity**: Sedang
- **Masalah**: Tombol Register dapat diklik sebelum field yang required diisi
- **Expected**: Tombol Register harus dinonaktifkan sampai semua field required terisi
- **Actual**: Tombol dapat diklik dan multiple error muncul bersamaan
- **Dampak**: Pengalaman pengguna yang buruk, user bisa submit form kosong
- **Laporan Bug**: BW-6 - Didokumentasikan dalam format JIRA
- **Status Regression**: FAILED - Tombol masih tidak disabled

**7. CNT-001: Pesan Error yang Menyesatkan**
- **Severity**: Sedang
- **Masalah**: Pesan error "Currently we only allow empty files" muncul bahkan ketika tidak ada file yang diupload
- **Expected**: Pesan berhasil dikirim atau error spesifik jika ada masalah
- **Actual**: Error yang tidak relevan muncul
- **Dampak**: User bingung dan tidak bisa mengirim pesan
- **Laporan Bug**: BW-7 - Didokumentasikan dalam format JIRA
- **Status Regression**: FIXED - Field attachment sekarang bersifat optional

**8. CAT-ST-008: Status Filter Hilang Saat Refresh Halaman**
- **Severity**: Sedang
- **Masalah**: Filter yang dipilih hilang ketika halaman di-refresh
- **Expected**: Status filter tersimpan dan tetap aktif setelah refresh
- **Actual**: Filter kembali ke default setelah refresh
- **Dampak**: User harus memilih ulang filter setiap kali refresh halaman
- **Laporan Bug**: BW-8 - Didokumentasikan dalam format JIRA
- **Status Regression**: FAILED - Filter state tidak persist

**9. REG-008: Validasi Password - Karakter Spesial Hilang**
- **Severity**: Sedang
- **Masalah**: Pesan error tidak informatif tentang karakter spesial yang diperlukan
- **Expected**: "Password harus mengandung minimal 1 karakter spesial"
- **Actual**: "Password can not include invalid characters"
- **Dampak**: User tidak tahu apa yang salah dengan password mereka
- **Laporan Bug**: BW-9 - Didokumentasikan dalam format JIRA
- **Status Regression**: FAILED - Pesan "invalid characters" masih misleading

## Metodologi Pengujian

**Desain Test Case**
- Dibuat berdasarkan requirements dan user stories
- Menggunakan teknik Equivalence Partitioning dan Boundary Value Analysis
- Mencakup skenario positif dan negatif
- Fokus pada user journey dan critical path

**Eksekusi Pengujian**
- Manual testing untuk functional dan UI testing
- Automation testing menggunakan Selenium untuk regression test
- API testing dengan Postman untuk validasi backend
- Security testing untuk menemukan kerentanan (XSS, SQL Injection, Authentication)

**Regression Testing**
- Memverifikasi perbaikan bug yang telah dilaporkan
- Mendokumentasikan status perbaikan (FIXED/FAILED/PARTIAL)
- Menggunakan Google Forms untuk dokumentasi regression testing
- Mengambil screenshot evidence untuk setiap bug verification
- Menulis detailed findings dan test results untuk setiap bug
- Memberikan rekomendasi prioritas untuk bug yang masih outstanding

**Pelaporan Bug**
- Bug didokumentasikan dalam format JIRA standar industri
- Dokumentasi lengkap: Bug ID, judul, deskripsi, priority/severity
- Langkah reproduksi yang detail dan developer-friendly
- Expected vs Actual result yang jelas
- Screenshot dan bukti visual untuk setiap bug
- Label dan kategori bug (functional, security, UI, validation)
- Analisis dampak keamanan untuk bug kritis

## Tools yang Digunakan

- **Google Spreadsheet** - Dokumentasi test case
- **Google Forms** - Regression testing documentation
- **Postman** - API testing dan dokumentasi
- **Selenium WebDriver** - Test automation
- **Browser DevTools** - Debugging dan inspection
- **JIRA/Atlassian** - Bug tracking, project management, dan dokumentasi issue
- **Screenshot Tools** - Dokumentasi bug visual
- **Git/GitHub** - Version control dan dokumentasi portfolio

## Keterampilan yang Ditunjukkan

### Manual Testing
- Functional Testing
- UI/UX Testing
- Negative Testing
- Validation Testing
- Exploratory Testing
- Regression Testing

### Automation Testing
- Selenium WebDriver
- Test Script Development
- Page Object Model
- Test Framework Setup

### API Testing
- REST API Testing
- Postman Collection Development
- Request/Response Validation
- API Status Code Validation
- Negative API Testing

### Security Testing
- XSS (Cross-Site Scripting) Testing
- SQL Injection Testing
- CSRF Protection Testing
- Authentication Testing
- Authorization Testing
- Brute Force Testing
- Input Validation Testing

### Dokumentasi
- Test Case Documentation
- Bug Reporting dengan JIRA
- Regression Testing Documentation
- Test Summary Report
- Severity Classification
- Test Plan Creation

## Klasifikasi Severity

| Level | Deskripsi | Contoh |
|-------|-----------|--------|
| Kritis | System crash, data loss, security breach yang mengancam keamanan user | Kerentanan XSS, SQL Injection, Tidak ada proteksi brute force |
| Tinggi | Fitur utama tidak berfungsi dengan baik atau penanganan error yang buruk | Login gagal dengan kredensial valid, halaman 404 tidak ditampilkan |
| Sedang | Fitur bekerja tetapi memiliki masalah UX, validasi, atau pesan error | Pesan error tidak jelas, state tombol yang tidak tepat |
| Rendah | Typo, alignment, warna yang salah, masalah UI minor | Typo pada label, spacing yang tidak konsisten |

## Website yang Diuji

**URL**: https://practicesoftwaretesting.com  
**Tipe**: Website E-commerce  
**Periode Pengujian**: Desember 2025  
**Browser**: Chrome, Firefox  
**Testing Environment**: Production

## Rekomendasi

Berdasarkan hasil pengujian dan regression testing, berikut adalah prioritas perbaikan yang direkomendasikan:

### Prioritas Kritis
1. Implementasikan sanitasi input untuk mencegah serangan XSS (PQEFN-1 dan PQEFN-2 masih FAILED)
2. Content Security Policy (CSP) perlu diterapkan
3. Tinjau dan perbaiki semua validasi input di seluruh aplikasi

### Prioritas Tinggi
4. Perbaiki penanganan error untuk URL yang tidak valid (PQEFN-4 masih FAILED)
5. Implementasikan proper 404 error page

### Prioritas Sedang
6. Perbaiki semua pesan error agar lebih informatif dan user-friendly (PQEFN-5 dan PQEFN-6 masih FAILED)
7. Implementasikan state management untuk filter (PQEFN-9 masih FAILED)
8. Nonaktifkan tombol submit sampai form valid (PQEFN-7 masih FAILED)
9. Perbaiki feedback validasi password dengan indikator real-time

### Progress yang Baik
- Brute force protection telah berhasil diimplementasikan (PQEFN-3 FIXED)
- Form attachment error telah diperbaiki (PQEFN-8 FIXED)

## Kontak

**Email**: erlinanainggolan130104@gmail.com  
**LinkedIn**: https://www.linkedin.com/in/erlina-febiola-nainggolan-293b11368/  
**GitHub**: https://github.com/Erlina130104  
**Portfolio JIRA**: https://erlina-qa-portfolio.atlassian.net

---

Terima kasih telah melihat portfolio saya. Dokumentasi ini dibuat untuk mendemonstrasikan kemampuan saya dalam Quality Assurance dan Software Testing, termasuk kemampuan melakukan regression testing untuk memverifikasi perbaikan bug.