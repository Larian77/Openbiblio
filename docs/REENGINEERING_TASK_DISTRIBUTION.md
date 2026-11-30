# Distribusi Tugas Reengineering OpenBiblio EPL

Dokumen ini menerjemahkan [rencana implementasi](REENGINEERING_IMPLEMENTATION_PLAN.md) menjadi paket kerja yang dapat diambil tim. Nama orang, kapasitas, dan tanggal belum diberikan; kolom **pemilik** menunjukkan peran penanggung jawab yang perlu diisi saat kickoff. Satu orang dapat memegang beberapa peran, tetapi setiap paket memiliki satu pemilik keputusan.

## 1. Peran dan aturan kerja

| Peran | Tanggung jawab utama |
| --- | --- |
| Koordinator teknis | Menetapkan urutan integrasi, menjaga keputusan arsitektur, menyelesaikan konflik antarmodul, dan meninjau perubahan berisiko. |
| Engineer backend/data | Memelihara query, aturan bisnis, skema, migrasi, dan konsistensi data. |
| Engineer aplikasi/UI | Memelihara halaman staf dan OPAC, formulir, keluaran, navigasi, serta aksesibilitas. |
| Engineer QA/keamanan | Menyusun skenario, mengotomasi tes, memverifikasi isu keamanan, dan menyimpan bukti hasil. |
| Operator/DevOps | Menyiapkan lingkungan, CI, backup, pemulihan, deploy, dan pemantauan. |
| Pemilik produk/perwakilan perpustakaan | Menetapkan prioritas dan perilaku yang diharapkan, menyediakan skenario nyata, serta menerima hasil. |

Penanggung jawab paket menyiapkan perubahan dan bukti uji. Reviewer berasal dari peran berbeda untuk perubahan skema, autentikasi, sirkulasi, atau kontrol akses. Pemilik produk menyetujui perubahan aturan peminjaman dan perubahan yang tampak oleh pengguna.

## 2. Paket kerja dan serah terima

| ID | Paket kerja dan area utama | Pemilik | Ketergantungan | Bukti selesai |
| --- | --- | --- | --- | --- |
| R01 | Peta alur dan kontrak antarmodul; `catalog/`, `circ/`, `opac/`, `reports/`, `admin/`, `classes/` | Koordinator teknis | — | Diagram/alur tertulis dan daftar operasi kritis ditinjau pemilik produk. |
| R02 | Lingkungan lokal dan petunjuk menjalankan; `install/`, `lib/`, konfigurasi | Operator/DevOps | — | Instalasi ulang dari nol berhasil pada data contoh. |
| R03 | Baseline fungsi, data, kinerja, dan risiko | QA/keamanan | R01, R02 | Hasil uji awal, inventaris skema, dan daftar temuan berprioritas. |
| R04 | Tes karakterisasi alur utama, termasuk transaksi dan autentikasi | QA/keamanan | R01, R02 | Skenario normal/gagal otomatis atau terdokumentasi dengan hasil awal. |
| R05 | CI untuk lint, tes, dan pemeriksaan dependensi | Operator/DevOps | R02, R04 | Pipeline berjalan pada perubahan dan menampilkan hasil yang dapat ditelusuri. |
| R06 | Prosedur backup serta restore database dan unggahan | Operator/DevOps | R02, R03 | Catatan latihan restore di lingkungan nonproduksi. |
| R07 | Perbaikan keamanan input, query, output, izin, sesi, CSRF, unggahan | QA/keamanan | R04, R05 | Temuan terverifikasi ditutup dengan tes regresi dan review kode. |
| R08 | Rancangan dan uji migrasi skema/engine/indeks | Backend/data | R03, R06 | Skrip migrasi, hasil validasi data, dan rollback yang diuji. |
| R09 | Konfigurasi dan pembaruan dependensi | Operator/DevOps | R02, R05 | Konfigurasi contoh aman, matriks versi, dan instalasi ulang berhasil. |
| R10 | Perapian layanan dan akses data per irisan | Backend/data | R04, R07, R08 sesuai irisan | Tes kontrak dan integrasi lulus, perilaku bisnis diterima. |
| R11 | Formulir, navigasi, responsif, dan aksesibilitas | Aplikasi/UI | R01, R04, R10 sesuai irisan | Uji pengguna staf/anggota dan pemeriksaan aksesibilitas tercatat. |
| R12 | Optimasi query dan indeks berbasis pengukuran | Backend/data | R03, R08 | Ukuran sebelum/sesudah dan kesetaraan hasil query. |
| R13 | Uji integrasi, migrasi, keamanan, dan beban pra-rilis | QA/keamanan | R07–R12 | Laporan uji dan rekomendasi go/no-go. |
| R14 | Runbook dan pelaksanaan rilis | Operator/DevOps | R06, R08, R13 | Backup, deploy, smoke test, pemantauan, dan rollback terlatih. |
| R15 | Dokumentasi akhir dan serah terima | Koordinator teknis | R13, R14 | Panduan mutakhir, keputusan teknis, dan daftar isu tersisa. |

Rentang dependensi `R07–R12` berarti seluruh paket dalam rentang tersebut. Paket yang bertanda “sesuai irisan” dapat dimulai saat irisan terkait memiliki tes dan kontrak yang stabil; tidak perlu menunggu seluruh modul selesai.

## 3. Urutan kolaborasi

1. **Kickoff:** pemilik produk menetapkan alur paling kritis dan kriteria penerimaan; koordinator mengisi nama pemilik tiap paket dan mencatat keputusan yang masih terbuka.
2. **Baseline paralel:** R01 dan R02 dapat berjalan bersama. R03 dan R04 dimulai setelah lingkungan dapat dijalankan. R05 dan R06 menyusul sesuai dependensi.
3. **Fondasi:** R07, R08, dan R09 dikerjakan dalam perubahan terpisah. Perubahan query atau skema yang bersinggungan harus direview bersama oleh backend/data, QA/keamanan, dan koordinator teknis.
4. **Irisan bisnis:** mulai dengan satu alur sirkulasi, lanjutkan ke anggota, katalog, OPAC, dan laporan menurut prioritas hasil R03. Untuk tiap irisan, backend/data (R10), aplikasi/UI (R11), dan QA/keamanan bekerja terhadap skenario penerimaan yang sama.
5. **Rilis:** R13 menghasilkan keputusan go/no-go; R14 dijalankan dengan runbook yang diuji; R15 menutup serah terima.

## 4. Aturan integrasi dan pelacakan

- Buat satu tiket per hasil kerja yang dapat direview. Gunakan ID `R01`–`R15`, modul, kriteria penerimaan, pemilik, reviewer, dan tautan bukti uji.
- Perubahan pada `classes/Query*`, `classes/CircQuery.php`, `install/0.8.1/sql/`, `shared/login.php`, atau `opac/login.php` memerlukan koordinasi sebelum implementasi karena berdampak lintas modul atau data.
- Gabungkan perubahan skema setelah backup/restore dan migrasi diuji; gabungkan perubahan alur bisnis setelah tes karakterisasi serta uji penerimaan terkait lulus.
- Laporkan setiap minggu: paket selesai, paket berjalan, risiko baru, keputusan yang dibutuhkan, dan bukti uji. Perbarui urutan kerja jika hasil baseline mengubah prioritas.

## 5. Definisi selesai untuk setiap paket

Paket dianggap selesai jika perubahan atau dokumen telah direview, kriteria penerimaan pada tiket terpenuhi, pengujian yang relevan lulus, risiko dan langkah rollback dicatat bila ada perubahan data/perilaku, serta dokumentasi yang terdampak diperbarui. Status “selesai” tidak diberikan hanya karena kode telah digabung.
