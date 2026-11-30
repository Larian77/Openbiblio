# Rencana Implementasi Reengineering OpenBiblio EPL

## 1. Tujuan dan batas pekerjaan

Dokumen ini adalah rencana bertahap untuk merapikan dan memperkuat aplikasi tanpa menghentikan layanan perpustakaan. Hasil yang dituju ialah alur katalog, anggota, sirkulasi, OPAC, laporan, dan administrasi yang tetap berfungsi, lebih mudah diuji, dan lebih aman dipelihara. Perubahan perilaku bisnis harus disepakati melalui uji penerimaan sebelum diterapkan.

Rencana ini tidak menetapkan tanggal rilis, jumlah anggota tim, atau penggantian framework. Keputusan tersebut dibuat setelah inventarisasi dan pengukuran awal. Pembagian tugas, dependensi, dan bukti selesai ada di [REENGINEERING_TASK_DISTRIBUTION.md](REENGINEERING_TASK_DISTRIBUTION.md).

## 2. Kondisi awal yang terlihat di repositori

| Area | Titik awal | Implikasi |
| --- | --- | --- |
| Aplikasi | Halaman PHP berada di `admin/`, `catalog/`, `circ/`, `opac/`, `reports/`, dan `shared/`; logika domain dan akses data banyak berada di `classes/`. | Perubahan harus mengikuti alur antarmodul, bukan hanya per halaman. |
| Basis data | Skema instalasi ada di `install/0.8.1/sql/`; sebagian tabel memakai MyISAM dan akses data melewati `classes/Query.php` serta adapter `Query*`. | Strategi transaksi dan migrasi skema perlu dibuktikan sebelum mengubah operasi sirkulasi. |
| Autentikasi | Login staf di `shared/login.php`, login anggota di `opac/login.php`; keduanya memakai verifikasi hash kata sandi. | Perubahan sesi, otorisasi, dan reset sandi perlu diuji untuk dua jenis pengguna. |
| Dependensi | `lib/composer.json` mencantumkan PHPMailer; pustaka lain berada di `lib/`. | Inventaris versi, lisensi, dan cara pembaruan harus dibuat dahulu. |
| Dokumentasi | `README.md` hanya berisi judul; petunjuk instalasi ada di `install_instructions_english.html`. | Prosedur menjalankan, menguji, mencadangkan, dan memulihkan sistem perlu ditulis. |

Temuan di atas berasal dari pembacaan kode dan struktur repositori, bukan hasil audit keamanan atau pengujian lingkungan produksi. Baseline runtime, data, kinerja, dan kompatibilitas harus diukur pada tahap pertama.

## 3. Prinsip pelaksanaan

1. Pertahankan data dan perilaku yang sudah dipakai. Catat perilaku saat ini sebagai *characterization tests* sebelum mengubahnya.
2. Kerjakan irisan kecil yang dapat dirilis dan dibatalkan. Pisahkan perubahan skema, logika, dan antarmuka bila memungkinkan.
3. Gunakan data contoh yang dianonimkan untuk pengembangan dan pengujian. Jangan memasukkan kredensial atau data anggota ke repositori.
4. Tinjau keamanan pada setiap perubahan yang menyentuh input, query, unggahan, sesi, izin, dan keluaran HTML.
5. Tentukan versi PHP, database, dan pustaka yang didukung dari hasil uji, lalu tulis matriksnya. Jangan mengasumsikan seluruh versi lama tetap didukung.

## 4. Tahapan implementasi

### Fase 0 — Inventaris dan baseline

- **R01** Petakan alur utama dan dependensi antarmodul: katalog dan eksemplar (`catalog/`, `classes/Biblio*`), anggota (`circ/mbr_*`, `classes/Member*`), transaksi (`circ/`, `classes/CircQuery.php`), OPAC (`opac/`), laporan (`reports/`), serta pengaturan (`admin/`).
- **R02** Siapkan lingkungan lokal yang dapat diulang, database contoh, perintah pemeriksaan sintaks, dan panduan menjalankan aplikasi. Ukur versi PHP dan MariaDB/MySQL yang benar-benar dipakai.
- **R03** Catat baseline: alur kerja yang berhasil/gagal, struktur tabel dan relasi penting, volume data, waktu respons operasi utama, serta daftar masalah dan dependensi. Prioritaskan temuan berdasarkan dampak dan kemungkinan.

**Gerbang fase:** tim dapat memasang sistem dari instruksi tertulis dan menjalankan skenario utama pada data contoh; daftar perilaku saat ini serta risiko disetujui pemilik produk.

### Fase 1 — Pengaman perubahan

- **R04** Tambahkan pengujian untuk login staf/anggota, pencarian dan pengelolaan bibliografi/eksemplar, pendaftaran anggota, peminjaman, pengembalian, perpanjangan, reservasi, dan laporan penting. Mulai dari jalur normal dan kasus gagal yang berisiko terhadap data.
- **R05** Siapkan pemeriksaan otomatis minimal: lint PHP, pengujian, pemeriksaan format atau analisis statis yang cocok dengan versi PHP target, dan pemeriksaan dependensi. Buat data uji yang dapat dibangun ulang.
- **R06** Dokumentasikan pencadangan, pemulihan, dan uji pemulihan database serta berkas unggahan sebelum migrasi apa pun.

**Gerbang fase:** pengujian dasar berjalan konsisten; kegagalan sudah dicatat dan tidak disamarkan sebagai hasil lulus; pemulihan dari cadangan telah dicoba di lingkungan nonproduksi.

### Fase 2 — Keamanan dan fondasi data

- **R07** Audit lalu benahi secara bertahap validasi input, query dinamis, escaping keluaran, kontrol akses per halaman/aksi, sesi, CSRF, dan unggahan. Mulai dari jalur yang menerima input publik atau mengubah data. Setiap temuan perlu reproduksi dan uji regresi.
- **R08** Susun rencana migrasi skema dari `install/0.8.1/sql/`: inventaris tabel MyISAM, indeks, batasan, charset, dan ketergantungan pada advisory lock di `classes/Query.php`. Uji migrasi serta rollback pada salinan data. Jangan mengubah engine atau menambahkan transaksi secara massal tanpa membuktikan perilaku sirkulasi.
- **R09** Rapikan konfigurasi dan dependency: contoh konfigurasi tanpa rahasia, versi pustaka yang didukung, serta prosedur pembaruan yang dapat diulang.

**Gerbang fase:** isu prioritas tinggi yang terverifikasi tertutup, skema lama dan baru dapat dibandingkan, serta prosedur pemulihan lolos latihan.

### Fase 3 — Perapian alur bisnis per irisan

- **R10** Pisahkan tanggung jawab akses data, aturan bisnis, dan tampilan secara bertahap. Mulai dari satu alur sirkulasi yang telah terlindungi tes, lalu terapkan pola yang terbukti ke anggota, katalog, OPAC, dan laporan. Pertahankan kontrak input/output selama migrasi.
- **R11** Perbaiki pengalaman pengguna dan aksesibilitas pada alur yang dipilih berdasarkan masalah nyata: pesan validasi, navigasi, formulir, dan tampilan responsif. Sertakan pemeriksaan staf dan anggota.
- **R12** Tinjau query dan indeks berdasarkan pengukuran baseline. Optimasi hanya pada operasi yang terbukti lambat, dengan pembandingan sebelum/sesudah dan pemeriksaan kesetaraan hasil.

**Gerbang fase:** setiap irisan lulus pengujian otomatis dan uji penerimaan pengguna; perubahan kinerja dan perilaku tercatat; tidak ada kehilangan data pada skenario uji.

### Fase 4 — Rilis dan serah terima

- **R13** Lakukan uji integrasi lintas peran, uji migrasi pada salinan data representatif, pemeriksaan keamanan ulang, dan uji beban untuk alur kritis. Tetapkan kriteria go/no-go bersama pemilik produk.
- **R14** Siapkan runbook rilis: urutan backup, migrasi, deploy, smoke test, pemantauan, dan keputusan rollback. Rilis bertahap bila lingkungan memungkinkan; simpan bukti hasil dan catatan perubahan.
- **R15** Perbarui dokumentasi instalasi, operasi, arsitektur, dan cara menjalankan tes. Serahkan daftar masalah tersisa beserta pemilik dan prioritasnya.

**Gerbang fase:** pemilik produk menerima hasil uji; backup dan rollback telah dicoba; operator dapat menjalankan runbook tanpa pengetahuan lisan dari pengembang.

## 5. Kriteria penerimaan lintas fase

- Skenario yang disepakati untuk katalog, anggota, sirkulasi, OPAC, laporan, dan admin lulus pada lingkungan target.
- Data bibliografi, eksemplar, anggota, pinjaman, reservasi, dan histori tetap konsisten setelah migrasi dan rollback yang diuji.
- Tidak ada regresi keamanan prioritas tinggi yang terbuka saat rilis; hak akses staf dan anggota diuji terpisah.
- Hasil lint, pengujian, serta uji penerimaan dapat ditelusuri ke perubahan terkait.
- Runbook instalasi, backup, pemulihan, dan rilis sesuai dengan versi sistem yang dikirim.

## 6. Risiko dan keputusan yang harus dicatat

| Risiko | Mitigasi atau keputusan |
| --- | --- |
| Skema lama dan MyISAM membatasi jaminan transaksi. | Ukur alur tulis dan locking; uji konversi pada salinan data; siapkan rollback sebelum migrasi. |
| Perubahan autentikasi memutus akses staf atau anggota. | Uji kedua peran, reset sandi, dan sesi; siapkan akun uji serta prosedur pemulihan akses. |
| Data produksi berbeda dari data contoh. | Profilkan skema dan volume secara aman; uji migrasi pada salinan anonim yang representatif. |
| Pustaka lama atau runtime target tidak kompatibel. | Kunci matriks versi dari hasil uji dan naikkan versi secara bertahap. |
| Pengerjaan paralel saling bertabrakan pada `classes/` dan skema. | Tetapkan pemilik integrasi, antarmuka perubahan, dan urutan merge seperti pada dokumen distribusi. |

Keputusan yang belum diketahui—versi target, prioritas fitur, target kinerja, kapasitas tim, dan jendela rilis—dicatat pada akhir Fase 0 bersama penanggung jawab dan tanggal keputusan. Perkiraan durasi baru dibuat setelah baseline tersedia.
