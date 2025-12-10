# Regression Testing - Practice Software Testing Website

## Deskripsi Proyek
Proyek ini merupakan regression testing untuk memverifikasi perbaikan bug yang telah dilaporkan sebelumnya pada website Practice Software Testing (https://practicesoftwaretesting.com/). Regression testing dilakukan untuk memastikan bahwa bug yang sudah dilaporkan telah diperbaiki dengan benar dan tidak menimbulkan bug baru di fitur lain.

## Tujuan Regression Testing
- Memverifikasi apakah bug yang dilaporkan sudah diperbaiki
- Memastikan perbaikan bug tidak menyebabkan masalah baru
- Mendokumentasikan status perbaikan setiap bug
- Memberikan feedback kepada development team tentang bug yang masih outstanding

## Informasi Testing

### Website yang Ditest
- URL: https://practicesoftwaretesting.com/
- Jenis Website: E-commerce (Tool Shop)
- Platform: Web Application

### Tanggal Testing
- Regression Test Cycle: 9-10 Desember 2025

### Tools yang Digunakan
- Google Forms untuk dokumentasi regression testing
- Browser untuk manual testing
- Screenshot tools untuk evidence
- JIRA untuk bug tracking

## Bug yang Ditest

Total 9 bug yang ditest ulang dengan kategori:

### Bug Keamanan Kritis (3 bugs)
1. **PQEFN-1**: Stored XSS pada field Nama Depan (Registrasi)
   - Severity: Critical
   - JIRA: https://erlina-qa-portfolio.atlassian.net/browse/PQEFN-1
   
2. **PQEFN-2**: Reflected XSS pada bilah pencarian
   - Severity: Critical
   - JIRA: https://erlina-qa-portfolio.atlassian.net/browse/PQEFN-2
   
3. **PQEFN-3**: Tidak ada proteksi brute force (Login)
   - Severity: Critical
   - JIRA: https://erlina-qa-portfolio.atlassian.net/browse/PQEFN-3

### Bug Tingkat Tinggi (1 bug)
4. **PQEFN-4**: Error handling URL kategori tidak valid
   - Severity: High
   - JIRA: https://erlina-qa-portfolio.atlassian.net/browse/PQEFN-4

### Bug Tingkat Sedang (5 bugs)
5. **PQEFN-5**: Validasi password - pesan error huruf kapital membingungkan
   - Severity: Medium
   - JIRA: https://erlina-qa-portfolio.atlassian.net/browse/PQEFN-5
   
6. **PQEFN-6**: Validasi password - pesan error karakter khusus tidak informatif
   - Severity: Medium
   - JIRA: https://erlina-qa-portfolio.atlassian.net/browse/PQEFN-6
   
7. **PQEFN-7**: Tombol Register tidak disabled sebelum field diisi
   - Severity: Medium
   - JIRA: https://erlina-qa-portfolio.atlassian.net/browse/PQEFN-7
   
8. **PQEFN-8**: Pesan error lampiran file kosong
   - Severity: Medium
   - JIRA: https://erlina-qa-portfolio.atlassian.net/browse/PQEFN-8
   
9. **PQEFN-9**: Status filter hilang saat refresh halaman
   - Severity: Medium
   - JIRA: https://erlina-qa-portfolio.atlassian.net/browse/PQEFN-9

## Hasil Regression Testing

### Summary
- Total Bug yang Ditest: 9
- Bug yang FIXED: 2 (22.22%)
- Bug yang masih FAILED: 7 (77.78%)
- Bug PARTIAL: 0 (0%)

### Bug yang Berhasil Diperbaiki (FIXED)
1. **PQEFN-3** - Brute force protection berhasil diimplementasikan dengan account lockout mechanism
2. **PQEFN-8** - Field attachment sekarang bersifat optional tanpa error message yang membingungkan

### Bug yang Masih Gagal (FAILED)
1. **PQEFN-1** - Stored XSS masih dapat direproduksi, payload masih ter-eksekusi
2. **PQEFN-2** - Reflected XSS masih dapat direproduksi, input tidak di-sanitasi
3. **PQEFN-4** - Error handling masih buruk, tidak ada proper 404 page
4. **PQEFN-5** - Pesan error validasi password masih tidak jelas
5. **PQEFN-6** - Pesan "invalid characters" masih misleading
6. **PQEFN-7** - Tombol Register masih tidak disabled saat form kosong
7. **PQEFN-9** - Filter state tidak persist setelah page refresh

## Metodologi Testing

### Langkah Regression Testing
1. Review bug report original dari initial testing
2. Akses fitur yang terkait dengan bug
3. Reproduksi bug dengan langkah yang sama seperti bug report original
4. Dokumentasikan hasil testing (FIXED/FAILED/PARTIAL)
5. Ambil screenshot sebagai evidence
6. Tulis detailed findings untuk setiap bug
7. Update status di Google Forms

### Kriteria Status Bug
- **FIXED**: Bug sudah tidak dapat direproduksi dengan cara yang sama
- **FAILED**: Bug masih dapat direproduksi dengan cara yang sama
- **PARTIAL**: Sebagian diperbaiki, masih ada issue
- **NOT TESTED**: Belum sempat ditest pada cycle ini

## Dokumentasi

### File yang Tersedia
- Link Google Form Regression Testing.pdf - Link akses form regression testing
- PQEFN-1_Regression_09Dec2025.png - Screenshot evidence bug 1
- PQEFN-2_Regression_09Dec2025.png - Screenshot evidence bug 2
- PQEFN-3_Regression_09Dec2025.png - Screenshot evidence bug 3
- PQEFN-4_Regression_09Dec2025.png - Screenshot evidence bug 4
- PQEFN-5_Regression_09Dec2025.png - Screenshot evidence bug 5
- PQEFN-6_Regression_09Dec2025.png - Screenshot evidence bug 6
- PQEFN-7_Regression_10Dec2025.png - Screenshot evidence bug 7
- PQEFN-8_Regression_10Dec2025_Part1.png - Screenshot evidence bug 8 (part 1)
- PQEFN-8_Regression_10Dec2025_Part2.png - Screenshot evidence bug 8 (part 2)
- PQEFN-9_Regression_10Dec2025_Before.png - Screenshot evidence bug 9 (before refresh)
- PQEFN-9_Regression_10Dec2025_After.png - Screenshot evidence bug 9 (after refresh)

### Link Google Form
Form regression testing dapat diakses di:
https://docs.google.com/forms/d/e/1FAIpQLSfWLEJFAGygZWgXbIcv4RfmQcw966esNX5eYVXri16_FlwJ8A/viewform

## Kesimpulan

Regression testing menunjukkan bahwa masih banyak bug yang belum diperbaiki, terutama bug keamanan kritis. Dari 9 bug yang ditest, hanya 2 bug yang berhasil diperbaiki dengan tingkat keberhasilan 22.22%. 

### Rekomendasi Prioritas
1. **URGENT** - Bug keamanan kritis (PQEFN-1 dan PQEFN-2) harus segera diperbaiki karena dapat dieksploitasi untuk session hijacking dan phishing attack
2. **HIGH** - Bug PQEFN-4 perlu diperbaiki untuk meningkatkan user experience dan SEO
3. **MEDIUM** - Bug validasi dan UX (PQEFN-5, 6, 7, 9) perlu diperbaiki untuk mengurangi friction dalam user journey

Diperlukan siklus development dan testing tambahan untuk mengatasi bug-bug yang masih outstanding, khususnya untuk bug keamanan yang dapat membahayakan user.

## Tester Information
- Nama: Erlina Febiola Nainggolan
- Email: erlinanainggolan130104@gmail.com
- Portfolio: https://github.com/Erlina130104/Proyek_QA_Web_Erlina-Febiola-Nainggolan