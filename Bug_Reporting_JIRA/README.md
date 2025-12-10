# Pelaporan Bug - Dokumentasi JIRA

## Gambaran Umum
Folder ini berisi laporan bug yang komprehensif untuk dokumentasi pengujian perangkat lunak, diformat untuk sistem pelacakan masalah JIRA. Semua bug telah diidentifikasi, didokumentasikan, dan dikategorikan berdasarkan tingkat keparahan.

## Ringkasan Bug

### Total Bug yang Diidentifikasi: 9

#### Keparahan Kritis (3 bug)
- [#PQEFN-1] Kerentanan Stored XSS ditemukan pada kolom First Name di halaman Registrasi
- [#PQEFN-2] Kerentanan Reflected XSS ditemukan pada search bar
- [#PQEFN-3] Tidak ada perlindungan brute force pada halaman Login

#### Keparahan Tinggi (1 bug)
- [#PQEFN-4] Aplikasi tidak menangani URL kategori yang tidak valid dengan baik

#### Keparahan Sedang (5 bug)
- [#PQEFN-5] Pesan error validasi password untuk missing uppercase menyesatkan
- [#PQEFN-6] Pesan error validasi password untuk missing special character menyesatkan
- [#PQEFN-7] Tombol Register tidak dinonaktifkan sebelum kolom diisi
- [#PQEFN-8] Pesan error yang menyesatkan tentang lampiran file kosong
- [#PQEFN-9] Status filter hilang saat refresh halaman

## Rincian Kerentanan Keamanan

### Masalah Keamanan Kritis (3)
1. **Stored XSS di Form Registrasi (PQEFN-1)**
   - Risiko: Pencurian sesi, pencurian cookie, injeksi skrip berbahaya
   - Dampak: Mempengaruhi semua pengguna yang melihat profil yang terkompromi
   - Link: https://erlina-qa-portfolio.atlassian.net/browse/PQEFN-1

2. **Reflected XSS di Search Bar (PQEFN-2)**
   - Risiko: Serangan phishing, pencurian cookie melalui link berbahaya
   - Dampak: Dapat dieksploitasi melalui URL yang dibagikan
   - Link: https://erlina-qa-portfolio.atlassian.net/browse/PQEFN-2

3. **Tidak Ada Perlindungan Brute Force (PQEFN-3)**
   - Risiko: Percobaan menebak password tanpa batas
   - Dampak: Kompromi akun melalui serangan otomatis
   - Link: https://erlina-qa-portfolio.atlassian.net/browse/PQEFN-3

## Detail Bug per Tingkat Keparahan

### Bug Tingkat Kritis (3)

| ID Bug | Fitur | Masalah | Dampak Keamanan | Link JIRA |
|--------|-------|---------|-----------------|-----------|
| **SEC-004** | Registrasi | Stored XSS pada field Nama Depan | Risiko pencurian sesi dan injeksi skrip berbahaya | [PQEFN-1](https://erlina-qa-portfolio.atlassian.net/browse/PQEFN-1) |
| **SEC-006** | Pencarian | Reflected XSS pada bilah pencarian | Dapat digunakan untuk phishing dan pencurian cookie | [PQEFN-2](https://erlina-qa-portfolio.atlassian.net/browse/PQEFN-2) |
| **SEC-007** | Login | Tidak ada proteksi brute force | Password dapat ditebak dengan percobaan tanpa batas | [PQEFN-3](https://erlina-qa-portfolio.atlassian.net/browse/PQEFN-3) |

### Bug Tingkat Tinggi (1)

| ID Bug | Fitur | Masalah | Dampak | Link JIRA |
|--------|-------|---------|--------|-----------|
| **CAT-ST-007** | Kategori | Aplikasi tidak menangani URL kategori yang tidak valid dengan benar. Seharusnya menampilkan 404, bukan network error | Penanganan error yang buruk berdampak pada pengalaman pengguna dan SEO | [PQEFN-4](https://erlina-qa-portfolio.atlassian.net/browse/PQEFN-4) |

### Bug Tingkat Sedang (5)

| ID Bug | Fitur | Masalah | Dampak | Link JIRA |
|--------|-------|---------|--------|-----------|
| **REG-007** | Registrasi | Validasi password: pesan error untuk huruf kapital yang hilang membingungkan | Pengalaman pengguna yang buruk dan pesan error yang membingungkan | [PQEFN-5](https://erlina-qa-portfolio.atlassian.net/browse/PQEFN-5) |
| **REG-008** | Registrasi | Validasi password: pesan error untuk karakter khusus yang hilang tidak informatif | Pengguna tidak memahami persyaratan password | [PQEFN-6](https://erlina-qa-portfolio.atlassian.net/browse/PQEFN-6) |
| **REG-012** | Registrasi | Tombol Register tidak dinonaktifkan sebelum field diisi | Pengalaman pengguna yang buruk; banyak error muncul sekaligus | [PQEFN-7](https://erlina-qa-portfolio.atlassian.net/browse/PQEFN-7) |
| **CNT-001** | Kontak | Pesan error yang menyesatkan tentang lampiran file kosong | Kebingungan pengguna; mencegah pengiriman pesan | [PQEFN-8](https://erlina-qa-portfolio.atlassian.net/browse/PQEFN-8) |
| **CAT-ST-008** | Kategori | Status filter hilang saat refresh halaman | Pengalaman pengguna yang buruk; pengguna harus memilih ulang filter | [PQEFN-9](https://erlina-qa-portfolio.atlassian.net/browse/PQEFN-9) |

## Struktur File
```
Bug_Reporting_JIRA/
├── [#PQEFN-1] Kerentanan Stored XSS dite...pdf
├── [#PQEFN-2] Kerentanan Reflected XSS di...pdf
├── [#PQEFN-3] Tidak ada perlindungan brut...pdf
├── [#PQEFN-4] Aplikasi tidak menangani UR...pdf
├── [#PQEFN-5] Pesan error validasi passwo...pdf
├── [#PQEFN-6] Pesan error validasi passwo...pdf
├── [#PQEFN-7] Tombol Register tidak dinon...pdf
├── [#PQEFN-8] Pesan error yang menyesatka...pdf
└── [#PQEFN-9] Status filter hilang saat r...pdf
```

## Kategori Bug

### Bug Keamanan (3)
- Kerentanan XSS (Stored dan Reflected)
- Keamanan autentikasi (Brute force)

### Bug Penanganan Error (1)
- Invalid URL handling

### Bug Pengalaman Pengguna (5)
- Form validation issues
- Error message clarity
- State management
- File attachment handling

## Format Dokumen

Setiap laporan bug berisi:
- Bug ID: Identifier unik (PQEFN-1 sampai PQEFN-9)
- Judul: Deskripsi jelas tentang masalah
- Prioritas: Highest/High/Medium
- Tipe: Bug
- Status: To Do
- Label: Tag kategorisasi (security, xss, validation, user-experience, dll.)
- Deskripsi: Penjelasan detail tentang masalah
- Langkah Reproduksi: Panduan langkah demi langkah
- Hasil yang Diharapkan: Apa yang seharusnya terjadi
- Hasil Aktual: Apa yang sebenarnya terjadi
- Dampak: Implikasi bisnis dan keamanan
- Lampiran: Screenshot dan bukti

## Detail Pengujian

- Proyek: Proyek_QA_Erlina Febiola Nainggolan
- Pelapor: Erlina Febiola Nainggolan
- Dibuat: Desember 2025
- Status: Semua bug saat ini dalam status "To Do"

## Tindakan yang Direkomendasikan

### Prioritas Segera (Kritis)
1. Perbaiki semua kerentanan XSS (PQEFN-1, PQEFN-2)
2. Implementasikan perlindungan brute force (PQEFN-3)

### Prioritas Tinggi
3. Perbaiki penanganan error URL tidak valid (PQEFN-4)

### Prioritas Sedang
4. Tingkatkan validasi form dan pesan error (PQEFN-5, PQEFN-6, PQEFN-7)
5. Perbaiki penanganan lampiran file (PQEFN-8)
6. Implementasikan penyimpanan state filter (PQEFN-9)

## Catatan

- Semua bug didokumentasikan dalam format bilingual (Bahasa Indonesia dan Inggris)
- Setiap laporan mencakup screenshot untuk referensi visual
- Bug keamanan memerlukan perhatian segera karena potensi kompromi data pengguna
- Bug UX harus ditangani untuk meningkatkan kepuasan pengguna dan tingkat konversi

## Kontak

QA Engineer: Erlina Febiola Nainggolan  
Proyek JIRA: Proyek_QA_Erlina Febiola Nainggolan  
Link Portfolio: https://erlina-qa-portfolio.atlassian.net  
Tanggal Dokumentasi: Desember 2025

---

Dokumentasi ini merupakan bagian dari proses pengujian perangkat lunak dan jaminan kualitas yang komprehensif.