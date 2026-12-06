# PRODUCT REQUIREMENTS DOCUMENT (PRD)

## TP Docs — Transfer Pricing Documentation System (By System)

## 1. Document Information

| Informasi          | Nilai                                                     |
| ------------------ | --------------------------------------------------------- |
| Nama proyek        | TP Docs — Transfer Pricing Documentation System           |
| Varian produk      | 01 — By System                                            |
| Versi dokumen      | 1.0                                                       |
| Tanggal dokumen    | 19 November 2026                                          |
| Penulis            | Hidayat Nur Hakim                                         |
| Reviewer           | M Nur Kusumo Ferby Prihartoro dan Mohamad Budhi Kurniawan |
| Approver           | [Nama Approver]                                           |
| Status persetujuan | Draft — Belum Direview                                    |
| Revisi             | 6 Desember 2026 — autentikasi dan onboarding progresif (lihat [§11](#11-keputusan-autentikasi-dan-onboarding-6-desember-2026)); revisi V2 di hari yang sama ([§11.4](#114-revisi-v2-6-desember-2026)) |

Dokumen ini menjadi dokumen induk tingkat produk. Rincian kebutuhan dan use case dipelihara secara modular pada dokumen yang ditautkan dalam PRD ini.

## 2. Product Overview

### 2.1 Latar Belakang

Penyusunan dokumentasi transfer pricing, khususnya **Local File**, membutuhkan pengumpulan data perusahaan, transaksi afiliasi, analisis fungsi-aset-risiko (FAR), pemilihan metode transfer pricing, data pembanding, serta penyusunan dokumen yang konsisten. Proses manual berisiko menimbulkan duplikasi pekerjaan, ketidakkonsistenan data, kesalahan perhitungan, dan kebocoran informasi keuangan maupun perpajakan.

### 2.2 Permasalahan yang Diselesaikan

TP Docs dirancang untuk mengatasi permasalahan berikut:

- Data Local File tersebar pada banyak dokumen dan format.
- Proses penyusunan membutuhkan input berulang dan sulit dilacak.
- Kolaborasi tim berisiko menggunakan akun bersama atau hak akses yang terlalu luas.
- Analisis FAR, transaksi, metode TP, dan pembanding belum berada dalam satu alur terstruktur.
- Pembuatan dan pembaruan dokumen membutuhkan waktu serta pemeriksaan manual yang besar.
- Data perpajakan dan keuangan memerlukan kontrol akses, audit, serta perlindungan yang memadai.

### 2.3 Gambaran Umum Produk

TP Docs adalah aplikasi **Software as a Service (SaaS) multi-tenant berbasis web** untuk membantu perusahaan menyusun draft Local File secara mandiri. Sistem menyediakan pengisian data terstruktur, kolaborasi berbasis peran, pengolahan transaksi dan pembanding, analisis FAR, pemilihan metode TP, preview, serta generate dokumen.

TP Docs merupakan alat bantu penyusunan dan bukan konsultan pajak. Sistem tidak memberikan opini hukum atau pajak, tidak menjamin kepatuhan, dan tidak mengirimkan dokumen langsung kepada Direktorat Jenderal Pajak.

## 3. Product Objectives

Tujuan pengembangan TP Docs adalah:

- Menstandarkan pengumpulan dan pengelolaan data Local File.
- Mengurangi pekerjaan manual, input berulang, dan ketidakkonsistenan data.
- Mengintegrasikan analisis transaksi afiliasi, FAR, metode TP, PLI, dan pembanding.
- Mendukung kolaborasi User Induk dan Karyawan tanpa berbagi akun.
- Menghasilkan draft Local File yang dapat ditinjau dan diekspor oleh pengguna.
- Menyediakan riwayat dokumen, duplikasi, pustaka pembanding, dan audit aktivitas.
- Mendukung model bisnis langganan, kuota dokumen, kursi pengguna, serta add-on.
- Menjaga kerahasiaan, integritas, dan ketersediaan data perusahaan.

Manfaat yang diharapkan adalah proses penyusunan yang lebih cepat, konsisten, dapat ditelusuri, aman, dan mudah dikelola oleh perusahaan.

## 4. Product Scope

### 4.1 In Scope

- Registrasi progresif berbasis email (Email → Profil → Ruang kerja → Selesai) dengan verifikasi email melalui tautan yang tidak memblokir registrasi (V2), login dua langkah, dan pemulihan akun. MFA Administrator tetap wajib; MFA pengguna reguler ditunda ke roadmap ([§11](#11-keputusan-autentikasi-dan-onboarding-6-desember-2026)).
- Pilihan ruang kerja saat registrasi publik: perusahaan (hanya nama perusahaan) atau individu (konteks pribadi minimal; setelah selesai diarahkan ke `/dashboard` tanpa hak dokumen atau penagihan, V2).
- Profil pengguna, perusahaan, keanggotaan, undangan, dan penugasan dokumen.
- Paket langganan, pembayaran, refund, kuota dokumen, kursi, dan add-on.
- Pengisian profil perusahaan dan data kepemilikan serta manajemen.
- Pengisian gambaran industri, transaksi afiliasi, dan transaksi independen.
- Impor dan validasi data melalui Excel, TSV, PDF benchmarking, dan TP Catalyst.
- Analisis FAR, pemilihan metode TP, evaluasi metode, PLI, dan rentang kewajaran.
- Pengelolaan data pembanding dan pustaka pembanding.
- Preview, warning, generate, ekspor, history, dan duplikasi dokumen.
- Settings informasi pribadi.
- Portal Administrator untuk operasional, maintenance, keamanan, billing, backup, retensi, dan laporan agregat.
- Isolasi tenant, audit log, backup, ekspor, retensi, dan penghapusan data.

### 4.2 Out of Scope

- Penyusunan Master File dan Country-by-Country Report.
- Review atau konsultasi oleh konsultan pajak.
- Opini hukum, opini pajak, atau jaminan kepatuhan.
- Pelaporan atau pengiriman dokumen secara langsung kepada DJP.
- Pemeriksaan, keberatan, banding, dan sengketa pajak.
- Fungsi ERP, pembukuan, atau penyusunan laporan keuangan.
- Penyediaan database pembanding komersial atau berlisensi.
- Verifikasi mutlak terhadap kebenaran seluruh data pengguna.
- Tanda tangan elektronik dan pengesahan dokumen final.
- Dokumen, langganan, dan penagihan untuk ruang kerja pribadi pada milestone ini; cakupan tersebut memerlukan persetujuan terpisah.
- Implementasi MFA dalam bentuk apa pun pada milestone autentikasi 6 Desember 2026; route `/mfa/*` tetap placeholder.

### 4.3 Asumsi

- Versi awal berfokus pada Local File.
- Pengguna memiliki hak untuk menggunakan seluruh data dan file yang diunggah.
- Dokumen hasil sistem tetap berstatus draft sampai ditinjau pengguna.
- Satu akun menggunakan identitas pribadi dan tidak boleh dibagikan.
- Administrator wajib menggunakan MFA. MFA User Induk (sebelumnya wajib) dan MFA Karyawan (sebelumnya opsional) ditunda ke roadmap berdasarkan keputusan AUTH-K3; persyaratan ini dicatat, bukan dihapus.
- Integrasi email, pembayaran, malware scanning, dan AI menggunakan layanan eksternal; seluruh file permanen disimpan di PostgreSQL.
- Ketersediaan fitur mengikuti paket dan status langganan organisasi.

### 4.4 Batasan Sistem

- Sistem membantu penyusunan, tetapi keputusan metode TP dan interpretasi hasil tetap menjadi tanggung jawab pengguna.
- Sistem tidak bertindak sebagai konsultan atau wakil pajak.
- Kualitas keluaran bergantung pada kelengkapan dan kebenaran data masukan.
- Administrator tidak otomatis dapat membaca isi dokumen pelanggan.
- Karyawan hanya dapat mengakses organisasi sesuai membership dan dokumen buatannya atau yang penugasannya aktif.
- Paket Enterprise/Custom dapat bergantung pada kontrak dan kemampuan infrastruktur yang tersedia.

## 5. User Roles & Responsibilities

| Aktor             | Tanggung jawab utama                                                                                                                                                       |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **User Induk**    | Mendaftarkan perusahaan, mengelola profil, langganan, pembayaran, kuota, anggota, dokumen buatannya dan penugasan; melihat dokumen buatan Karyawan hanya jika dibagikan atau diambil alih setelah membership pembuat dicabut. |
| **Karyawan**      | Menerima undangan, melihat kuota organisasi, membuat dan men-generate Local File sendiri, memilih berbagi dengan User Induk, serta mengerjakan dokumen yang ditugaskan tanpa mengelola anggota maupun pembayaran. |
| **Administrator** | Memelihara platform, konfigurasi, paket, billing, akun, keamanan, integrasi, backup, retensi, insiden, dan laporan operasional tanpa mengambil alih pekerjaan perusahaan.  |
| **Pengguna individu** (baru) | Mendaftar tanpa perusahaan, memiliki satu konteks pribadi minimal, dan setelah registrasi diarahkan ke `/dashboard` (V2). Tidak memiliki organisasi, membership, peran perusahaan, dokumen, atau hak berbayar. |

Detail aktivitas aktor tersedia pada:

- [Use Case User Induk](../02-Use-Case/Organization-Owner.md)
- [Use Case Karyawan](../02-Use-Case/Employee.md)
- [Use Case Administrator](../02-Use-Case/Admin.md)
- [Use Case Pengguna Individu](../02-Use-Case/Individual.md)

## 6. Product Features Overview

| Modul                           | Ringkasan                                                                                                                                                 |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Authentication & Identity**   | Registrasi progresif (email → profil → ruang kerja → selesai; verifikasi email lewat tautan di latar belakang), login dua langkah, pemulihan password, sesi, profil pribadi, dan ruang kerja pribadi minimal. MFA Administrator tetap; MFA pengguna reguler ditunda. |
| **Organization & Membership**   | Profil perusahaan, User Induk, Karyawan, link undangan berbasis email, registrasi penerima bila diperlukan, kursi, dan penugasan dokumen.                 |
| **Document Management**         | Membuat, menyimpan, membuka, memperbarui, menduplikasi, menelusuri history, dan mengelola status dokumen.                                                 |
| **Local File Wizard**           | Pengisian terstruktur untuk profil perusahaan, kepemilikan, manajemen, uraian proses bisnis, visual AI opsional, industri, transaksi, dan data pendukung. |
| **FAR Analysis**                | Pengelolaan fungsi, aset, risiko, pihak yang dianalisis, metode terpilih, indikator laba, dan evaluasi metode TP.                                         |
| **Benchmarking**                | Upload benchmarking, strategi pencarian, pemilihan PLI, pembanding final, dan rentang interkuartil.                                                       |
| **Document Generation**         | Preview ringkasan, warning di luar rentang, generate draft, serta ekspor dokumen sesuai paket.                                                            |
| **Subscription & Billing**      | Paket Free, Basic, Professional, Enterprise/Custom, pembayaran, refund, kuota dokumen, kursi, dan add-on.                                                 |
| **Comparison Library**          | Penyajian data pembanding tersimpan dan rentang kuartil tanpa membuka file sumber yang tidak diizinkan.                                                   |
| **Administration & Operations** | Dashboard operasional, maintenance mode, pengaturan dasar, langganan, akun, Enterprise/Custom, keamanan, integrasi, backup, retensi, dan laporan agregat. |

### 6.1 Komposisi Local File

Local File merupakan dokumen pendukung penerapan prinsip kewajaran dan kelaziman usaha atas transaksi yang dipengaruhi hubungan istimewa. TP Docs menyusun draft Local File ke dalam lima kelompok informasi:

1. Identitas, kegiatan, dan strategi usaha Wajib Pajak.
2. Transaksi afiliasi dan transaksi independen.
3. Analisis FAR, kesebandingan, metode transfer pricing, dan penerapannya.
4. Informasi keuangan.
5. Peristiwa, kejadian, atau fakta nonkeuangan yang memengaruhi pembentukan harga atau tingkat laba.

Uraian proses bisnis merupakan bagian wajib dari penjelasan kegiatan dan aspek operasional perusahaan. Skema Proses Bisnis — Generated by AI hanya merupakan visual pendukung opsional. Local File tetap dapat diselesaikan tanpa skema AI selama uraian dan data wajib lainnya lengkap. Jika digunakan, hasil AI berstatus draft sampai ditinjau dan diterima User Induk.

Kategori visual `Input`, `Process`, `Control`, dan `Output` merupakan klasifikasi internal TP Docs dan bukan kategori resmi Local File. TP Docs tetap merupakan alat bantu penyusunan draft dan tidak menjamin kepatuhan perpajakan.

Dasar rujukan: [PMK 172 Tahun 2023 — Pasal 30 dan Lampiran E](https://www.jdih.kemenkeu.go.id/api/download/b0b74668-cf4d-456b-bb23-be5e1aeac2cb/2023pmkeuangan172.pdf).

## 7. Requirements Summary

### 7.1 Functional Requirements

Kebutuhan fungsional mencakup identitas dan autentikasi, organisasi dan anggota, langganan dan kuota, pengisian Local File, impor transaksi, analisis FAR, pembanding, preview dan generate dokumen, history, settings, notifikasi, audit, ekspor, penghapusan data, serta operasional Administrator.

Detail kebutuhan fungsional tersedia pada [Functional Requirements](./Functional-Requirements.md).

### 7.2 Non-Functional Requirements

Kebutuhan nonfungsional mencakup performa, ketersediaan, backup, pemulihan, keamanan data, isolasi tenant, kontrol akses, enkripsi, keamanan file, audit log, retensi, lokasi data, respons insiden, kompatibilitas, dan aksesibilitas.

Detail kebutuhan nonfungsional tersedia pada [Non-Functional Requirements](./Non-Functional-Requirements.md).

### 7.3 Use Case

- [Use Case User Induk](../02-Use-Case/Organization-Owner.md)
- [Use Case Karyawan](../02-Use-Case/Employee.md)
- [Use Case Administrator](../02-Use-Case/Admin.md)
- [Use Case Pengguna Individu](../02-Use-Case/Individual.md)
- [Inventaris Layar Autentikasi](../03-Business-Flow/08-Auth-Screen-Inventory.md)
- [Diagram use case User Induk](../02-Use-Case/Organization-Owner.md), [Karyawan](../02-Use-Case/Employee.md), dan [Administrator](../02-Use-Case/Admin.md)

## 8. Business Rules

### Aturan promosi

Diskon event bersifat opsional. Administrator dapat mengaktifkan promosi untuk paket, add-on, dan quotation; Tanpa event yang cocok, harga normal berlaku. Total pembayaran dibekukan dan refund mengacu pada jumlah yang dibayar.


Diskon event bersifat opsional. Tanpa event aktif yang sesuai, harga katalog atau quotation normal berlaku. Administrator menentukan sasaran, nilai, periode, dan batas penggunaan; satu transaksi hanya menerima potongan terbesar yang memenuhi syarat. Harga akhir dibekukan saat checkout atau quotation diterbitkan dan refund mengacu pada nilai yang dibayar.

1. Setiap dokumen, data, histori perubahan, dan hasil generate dimiliki oleh organisasi yang membuatnya.
2. User Induk mengelola anggota, langganan, kuota, dan dokumen buatannya; dokumen privat buatan Karyawan hanya menambah angka pemakaian kuota agregat tanpa menampilkan metadata atau isi kepada User Induk.
3. Karyawan aktif dapat membuat Local File privat dengan kuota organisasi, mengakses dokumen buatannya atau yang ditugaskan, dan men-generate setelah validasi; ia tidak dapat mengelola paket, pembayaran, atau anggota. Pembuat dapat memberi atau mencabut akses lihat/ubah User Induk. Jika membership pembuat dicabut, User Induk mengambil alih dokumen dengan jejak audit.
4. Administrator tidak boleh mengubah isi Local File, memilih metode TP, menugaskan dokumen, atau menyamar sebagai pengguna.
5. Administrator tidak dapat membaca atau mengubah isi Local File dan tidak memiliki akses dukungan langsung ke data dokumen pelanggan.
6. Free/Trial menyediakan satu dokumen selama masa akun dan satu pengguna.
7. Basic menyediakan lima dokumen dan satu User Induk untuk periode 12 bulan sejak paket diaktifkan.
8. Professional menyediakan sepuluh dokumen dan tiga pengguna total untuk periode 12 bulan sejak paket diaktifkan, yaitu satu User Induk dan maksimal dua Karyawan.
9. Kursi tambahan dan add-on dokumen hanya berlaku sampai akhir periode paket yang sedang berjalan, kecuali kontrak menyatakan lain.
10. Kuota dokumen berkurang setelah dokumen baru berhasil dibuat, bukan ketika pengguna membuka formulir.
11. Sistem menggunakan kuota paket sebelum menggunakan kuota add-on.
12. Akun Karyawan tetap menjadi akun pribadi; akses fitur berbayar mengikuti masa aktif langganan organisasi.
13. User Induk mengundang calon Karyawan melalui link unik yang terikat pada email tujuan; calon Karyawan yang belum memiliki akun wajib registrasi sebelum menerima undangan. Sejak V2, kapabilitas undangan yang valid dan terikat email menjadi bukti alamat, sehingga tidak ada langkah verifikasi email terpisah (AUTH-V2-2).
14. Dokumen yang sudah dibuat tetap menjadi milik perusahaan ketika Karyawan dikeluarkan atau langganan berakhir.
15. Generate Local File hanya dapat dilakukan jika data wajib dan validasi minimum telah dipenuhi serta kuota dan paket mengizinkan.
16. Hasil generate berstatus draft dan wajib ditinjau oleh pengguna sebelum digunakan.
17. Data organisasi harus terisolasi dari organisasi lain pada UI, API, storage, cache, pencarian, dan background job.
18. Tindakan berisiko tinggi Administrator membutuhkan autentikasi ulang, alasan, tiket, audit log, dan persetujuan Administrator kedua.
19. Penghapusan data perusahaan hanya dapat diminta User Induk setelah autentikasi ulang dan mengikuti kebijakan retensi.
20. Registrasi publik mengisi email, lalu profil, kata sandi, dan persetujuan Ketentuan Layanan serta Kebijakan Privasi, tanpa menunggu verifikasi email. Tautan verifikasi dikirim di latar belakang, dan email dapat tetap belum terverifikasi setelah registrasi selesai. Respons publik tidak mengungkap apakah email sudah terdaftar. *(Kebijakan revisi pertama “verifikasi sebelum profil” superseded oleh AUTH-V2-1.)*
21. Registrasi perusahaan hanya mewajibkan nama perusahaan. NPWP, alamat, dan telepon perusahaan dilengkapi setelah registrasi (CR-AUTH-01).
22. Pengguna individu memperoleh ruang kerja pribadi tanpa organisasi atau membership dan tidak memperoleh paket berbayar, kuota, atau akses dokumen.
23. Penerima undangan tidak memilih atau membuat ruang kerja perusahaan maupun pribadi; peran selalu Karyawan dengan izin yang ditetapkan.
24. Penyelesaian registrasi tidak memberi paket, kuota, atau fitur berbayar. Aturan Free/Trial, pembayaran terverifikasi, dan kursi pada aturan 6–13 tetap berlaku.

## 9. Success & Acceptance Criteria

### 9.1 Indikator Keberhasilan

- Pengguna dapat menyelesaikan alur penyusunan draft Local File melalui tahapan terstruktur.
- Data yang sama dapat digunakan kembali tanpa input berulang yang tidak diperlukan.
- Kolaborasi perusahaan berjalan menggunakan akun pribadi dan hak akses terkontrol.
- Dokumen dapat dibuat, ditinjau, diekspor, dilacak, dan diduplikasi sesuai paket.
- Penggunaan kuota, kursi, dan masa aktif langganan tercatat secara konsisten.
- Platform memenuhi target performa, ketersediaan, keamanan, backup, dan retensi yang ditetapkan.

### 9.2 Acceptance Criteria

Sistem dapat diterima apabila:

- Seluruh kebutuhan fungsional prioritas telah lulus pengujian.
- Seluruh use case User Induk, Karyawan, dan Administrator memiliki hasil yang sesuai hak aksesnya.
- Pengguna tidak dapat mengakses data organisasi lain melalui UI, API, URL file, cache, atau background job.
- Karyawan hanya dapat membuka dokumen buatannya atau yang penugasannya aktif. User Induk tidak dapat membuka dokumen privat buatan Karyawan selama membership pembuat aktif.
- Administrator tidak dapat membaca atau mengubah isi dokumen pelanggan.
- MFA wajib diterapkan kepada Administrator. Kriteria MFA wajib User Induk ditunda bersama MFA pengguna reguler (AUTH-K3) dan kembali berlaku saat roadmap MFA dijadwalkan.
- Alur registrasi empat langkah, landing verifikasi tautan email, login, undangan, dan pemulihan memenuhi status, copy, ikon, dan tata letak terbagi pada [Inventaris Layar Autentikasi](../03-Business-Flow/08-Auth-Screen-Inventory.md). Pada milestone prototipe, penerimaan dibuktikan dengan mock adapter dan tidak dinyatakan sebagai autentikasi produksi.
- Perhitungan kuota, kursi, add-on, dan masa aktif menghasilkan nilai yang benar.
- Generate dokumen hanya berlangsung setelah validasi dan tidak mengurangi kuota apabila proses pembuatan dokumen gagal.
- File berbahaya dikarantina dan tidak dapat diproses.
- Audit aktivitas sensitif tersedia dan tidak memuat password, token, NPWP lengkap, atau isi dokumen.
- Backup dapat dipulihkan sesuai target RPO dan RTO.
- Tautan internal menuju dokumen requirements dan use case dapat diakses.
- Tidak terdapat defect kritis terbuka pada saat persetujuan rilis.

## 10. Risks, Dependencies & Open Questions

### 10.1 Risks

| Risiko                                       | Dampak                                       | Mitigasi awal                                                            |
| -------------------------------------------- | -------------------------------------------- | ------------------------------------------------------------------------ |
| Data pengguna tidak lengkap atau tidak benar | Draft dan analisis menjadi tidak akurat      | Validasi, warning, checklist, dan tanggung jawab peninjauan pengguna     |
| Akses lintas tenant                          | Kebocoran data rahasia perusahaan            | Tenant isolation, RBAC, automated test, audit, dan monitoring            |
| Kegagalan generate dokumen                   | Dokumen terlambat atau kuota salah           | Job queue, idempotency, status progres, retry, dan rekonsiliasi kuota    |
| Kegagalan integrasi eksternal                | Email, pembayaran, AI, atau upload terganggu | Retry terkontrol, circuit breaker, monitoring, dan fallback operasional  |
| Perubahan regulasi transfer pricing          | Struktur dokumen tidak lagi sesuai kebutuhan | Konfigurasi template, versioning, dan review berkala                     |
| Penyalahgunaan akses Administrator           | Akses data pelanggan tanpa kewenangan        | MFA, least privilege, dual approval, akses berbatas waktu, dan audit log |
| Prototipe mock dianggap autentikasi nyata    | Klaim keamanan yang belum ada                | Banner prototipe, label status pada dokumen, dan follow-up backend terpisah |
| Dokumen database PostgreSQL, kode Prisma saat ini MySQL | Skema dan migration tidak sesuai dokumen | Selisih dicatat terbuka; tidak ada perubahan engine sebagai bagian dari autentikasi |

### 10.2 Dependencies

- Layanan email transaksional.
- Payment gateway.
- PostgreSQL terkelola, termasuk penyimpanan file biner dan layanan backup.
- Malware scanner.
- Layanan AI untuk fitur yang memerlukannya.
- Infrastruktur cloud, database, cache, dan background job.
- Template dokumen Local File yang telah disetujui.
- Kebijakan paket, harga, kuota, retensi, dan lokasi data.
- Ketersediaan data pembanding yang sah dari pengguna atau sumber berlisensi.

### 10.3 Open Questions Autentikasi

- URL dan versi Ketentuan Layanan serta Kebijakan Privasi yang otoritatif belum tersedia; UI memakai input yang dapat dikonfigurasi dan tidak mengarang teks atau tautan hukum.
- Panjang maksimum password dan algoritma hash final backend.
- Produk, harga, dan hak dokumen untuk ruang kerja pribadi (cakupan masa depan).

## 11. Keputusan Autentikasi dan Onboarding (6 Desember 2026)

### 11.1 Log Keputusan

| ID | Keputusan | Dampak dokumen |
| --- | --- | --- |
| AUTH-K1 | Registrasi perusahaan hanya meminta **nama perusahaan**. NPWP, alamat, dan telepon dipindahkan ke pelengkapan profil perusahaan setelah registrasi dan dicatat secara eksplisit (CR-AUTH-01). | [01-Authentication §7](../03-Business-Flow/01-Authentication.md), [UI-01](../02-Use-Case/Organization-Owner.md), [Data Dictionary §4](../04-Database/Data-Dictionary.md) |
| AUTH-K2 | Ruang kerja individu **minimal**: `PersonalWorkspace` tanpa organisasi atau membership, landing hanya status akses (*landing superseded oleh AUTH-V2-3: `/dashboard`*), tanpa hak berbayar atau dokumen. Dokumen dan penagihan pribadi lengkap adalah cakupan masa depan terpisah. | [Use Case Individu](../02-Use-Case/Individual.md), [ERD](../04-Database/ERD.dbml) |
| AUTH-K3 | MFA **tidak diimplementasikan sekarang** pada lane mana pun. Route `/mfa/*` tetap placeholder, tidak ditautkan dari navigasi reguler, tidak dihapus. Persyaratan MFA Administrator tidak berubah. | [01-Authentication §4–§5](../03-Business-Flow/01-Authentication.md), [NFR](./Non-Functional-Requirements.md) |
| AUTH-K4 | Cakupan **hanya UI frontend** di atas mock adapter yang mengikuti kontrak Lane 0. Backend (Prisma, modul auth/workspace NestJS, sesi, hashing, rate limiting, email, guard) ditunda dan dicatat sebagai follow-up. | [01-Authentication §5.3](../03-Business-Flow/01-Authentication.md#53-deferred-security-enhancements-follow-up-backend-belum-dijadwalkan) |
| AUTH-K5 | Konstanta kontrak: password minimal 12, tautan verifikasi/reset 30 menit, cooldown kirim ulang 60 detik, undangan 7 hari, sesi cookie dan `/auth/me`. Ditegakkan backend kelak. | [API Contract §8](../05-Architecture/API-Contract.md) |
| AUTH-K6 | Lane dokumentasi PRD berjalan paralel dengan lane UI. | — |

### 11.2 Disposisi Persyaratan

Kategori: **Current MVP** (UI mock sekarang), **Deferred security enhancements** (wajib untuk produksi, implementasi ditunda), **Unchanged existing requirements**, **New individual-user requirements**.

| Persyaratan lama atau tambahan | Disposisi | Kategori | Jejak |
| --- | --- | --- | --- |
| FR-01 registrasi, verifikasi, login, MFA, pemulihan, profil | Diperbarui: bertahap berbasis email, MFA reguler ditunda | Current MVP + Deferred | FR-01, FR-AUTH-01 s/d FR-AUTH-10 |
| Data pribadi dan password sebelum verifikasi | Revisi pertama: verifikasi lebih dulu. **V2: verifikasi tidak memblokir** (superseded) | Current MVP | FR-AUTH-01, FR-AUTH-03, AUTH-V2-1 |
| Data perusahaan (nama, NPWP, alamat, telepon) saat registrasi | Diperbarui: hanya nama; sisanya dipindahkan | Current MVP | CR-AUTH-01, FR-AUTH-05 |
| Cabang publik “email sudah digunakan” | Diperbarui: respons umum | Current MVP | FR-AUTH-02 |
| Hashing password, tidak ada plaintext | Tetap | Deferred (backend) | NFR §1.2 |
| MFA wajib User Induk dan opsional Karyawan | Ditunda ke roadmap | Deferred | NFR §1.2, AUTH-K3 |
| MFA, kontrol risiko, autentikasi ulang, dual approval Administrator | Tetap tanpa perubahan | Unchanged | UA-01, [07-Administrator-Flow](../03-Business-Flow/07-Administrator-Flow.md) |
| Sesi aman, timeout 30 menit, logout, pencabutan | Tetap | Deferred (backend) | NFR §1.2, NFR-AUTH-05 |
| Rate limiting, penguncian sementara, notifikasi keamanan | Tetap; UI hanya menampilkan `throttled` | Deferred (backend) | NFR §1.2, FR-AUTH-08 |
| Pemulihan generik, token sekali pakai | Tetap | Current MVP (UI) + Deferred (token) | FR-AUTH-09 |
| Audit login/logout/reset/kegagalan tanpa data sensitif | Tetap, ditambah event onboarding | Deferred (backend) | API Contract §29 |
| Undangan terikat email, terima/tolak eksplisit, status tidak valid | Tetap | Current MVP (UI) + Deferred (penegakan) | FR-02, FR-AUTH-10 |
| Pemeriksaan “email tujuan sudah punya akun” | Diperbarui: pilihan penerima | Current MVP | UK-01.2 |
| Kursi, paket multi-pengguna, satu organisasi per Karyawan | Tetap | Unchanged (penegakan backend) | [05-Membership-Organization §10](../03-Business-Flow/05-Membership-Organization.md#10-aturan-bisnis) |
| Free/Trial, aktivasi berbayar setelah pembayaran terverifikasi | Tetap; prototipe tidak memberi hak apa pun | Unchanged | Aturan 6–13, 24 |
| Ruang kerja pribadi | Baru, minimal; V2: tujuan `/dashboard`, tanpa halaman status akses | New individual-user | FR-IND-01 s/d FR-IND-04, UP-01 s/d UP-03 (UP-04 superseded) |
| Persetujuan Ketentuan Layanan dan Kebijakan Privasi | Baru; URL/versi belum tersedia | Current MVP (UI) + Deferred (bukti versi) | FR-AUTH-04 |
| Navigasi kembali, data tersimpan, progres langkah aksesibel | Baru | Current MVP | FR-AUTH-06, NFR-AUTH-01 s/d NFR-AUTH-03 |

### 11.3 Roadmap dan Follow-up yang Ditunda

1. **Backend autentikasi (former Lane 1, belum dijadwalkan):** skema Prisma dan migration (status verifikasi dan onboarding, sesi registrasi, token, consent, sesi, invitation, `PersonalWorkspace`), modul NestJS, hashing, email transaksional, cookie sesi, CSRF, `/auth/me`, rate limiting dan lockout terdistribusi, resolver hak akses, transaksi penerimaan undangan, dan pengujian backend. Adapter nyata dipasang melalui batas adapter Lane 0.
2. **MFA pengguna reguler:** authenticator, QR, OTP, recovery code, dan gerbang login; termasuk evaluasi ulang MFA wajib User Induk.
3. **Ruang kerja pribadi penuh:** dokumen, langganan, penagihan, kuota, dan isolasi pribadi. Memerlukan persetujuan cakupan dan model tenant tersendiri ([Use Case Individu §4](../02-Use-Case/Individual.md#4-di-luar-cakupan-dan-roadmap)).
4. **Pelengkapan profil perusahaan** pasca-registrasi untuk NPWP, alamat, dan telepon (CR-AUTH-01).
5. **Pengingat verifikasi email di dalam aplikasi** dan kebijakan produksi untuk sesi reguler yang belum terverifikasi (V2). Tidak ada banner portal pada milestone ini.

### 11.4 Revisi V2 (6 Desember 2026)

V2 menggantikan sebagian keputusan §11.1 untuk redesign autentikasi. Kebijakan yang digantikan dicatat di [01-Authentication §7.4](../03-Business-Flow/01-Authentication.md#74-kebijakan-yang-digantikan-v2-6-desember-2026), tidak dihapus.

| ID | Keputusan | Menggantikan / mempertahankan | Dampak dokumen |
| --- | --- | --- | --- |
| AUTH-V2-1 | Registrasi publik **Email → Profil → Ruang kerja → Selesai** tanpa menunggu verifikasi. Mock mengirim tautan verifikasi di latar belakang; `emailVerified` dapat `false` setelah selesai, dan setiap akun publik tidak ditandai terverifikasi. `/verify-email` hanya landing tautan email dengan status validasi, berhasil, kedaluwarsa, tidak valid, terpakai, dan galat, plus Lanjutkan. Verifikasi terlambat tidak mengulang registrasi yang sudah selesai. Pengingat dalam aplikasi ditunda; tidak ada banner portal. | Menggantikan kebijakan “verifikasi sebelum profil” dan `verificationRequired` sebagai gerbang registrasi/login | [01-Authentication §2.1](../03-Business-Flow/01-Authentication.md#21-registrasi-progresif-dan-pilihan-ruang-kerja), FR-AUTH-01, FR-AUTH-03, FR-AUTH-11 |
| AUTH-V2-2 | Kapabilitas undangan yang valid dan terikat email menjadi **bukti alamat** untuk akun Karyawan baru; profil, kata sandi, dan persetujuan berlanjut tanpa langkah verifikasi terpisah. Penerimaan eksplisit, ketidakcocokan email, validitas, replay, kursi, paket, dan izin yang ditetapkan tetap berlaku. Tanpa pemilihan peran atau pembuatan ruang kerja. | Menggantikan urutan invitee `verification → profile` | [UK-01](../02-Use-Case/Employee.md), FR-AUTH-10 |
| AUTH-V2-3 | Pengguna individu diarahkan ke **`/dashboard`** setelah selesai. Tidak ada `/workspace/access-status`, `app/(personal)`, atau landing pribadi pengganti. Konteks pribadi tetap terpisah, tanpa organisasi atau membership dan tanpa hak dokumen atau penagihan baru. | Menggantikan landing status akses pada AUTH-K2; bagian lain AUTH-K2 tetap | [Use Case Individu](../02-Use-Case/Individual.md), FR-IND-02 |
| AUTH-V2-4 | Tata letak terbagi: panel merek kiri pada desktop (disembunyikan di mobile) dan formulir kanan dengan ikon Lucide di atas setiap judul; copy dan ikon persis seperti pada inventaris layar. | Baru | [08-Auth-Screen-Inventory](../03-Business-Flow/08-Auth-Screen-Inventory.md), NFR-AUTH-07 |
| AUTH-V2-5 | Arsitektur frontend: folder route hanya `page.tsx` (halaman server metadata tipis); logika client di `features/auth/*-client.tsx`; seluruh organisme presentasi auth di `components/organisms/auth/`; adapter, hook, skema, dan copy bersama memiliki satu pemilik di `features/auth/shared/`. | Baru | [System Architecture §8.2](../05-Architecture/System-Architecture.md), NFR-AUTH-07 |
| AUTH-V2-6 | Tetap: hanya nama perusahaan (AUTH-K1), MFA tidak dibangun dan placeholder `/mfa/*` tidak disentuh (AUTH-K3), cakupan frontend mock (AUTH-K4), konstanta kontrak dan cookie + `/auth/me` (AUTH-K5), serta seluruh keamanan Administrator. | Mempertahankan | [01-Authentication §4](../03-Business-Flow/01-Authentication.md#4-flow-autentikasi-administrator) |

## Persetujuan Dokumen

| Peran           | Nama                          | Status          |
| --------------- | ----------------------------- | --------------- |
| Penulis         | Hidayat Nur Hakim             | Draft           |
| Reviewer Produk | [Nama Reviewer Produk]        | Belum Direview  |
| Reviewer Tim TP | M Nur Kusumo Ferby Prihartoro | Belum Direview  |
| Reviewer Tim IT | Mohamad Budhi Kurniawan       | Belum Direview  |
| Approver        | [Nama Approver]               | Belum Disetujui |

## Workspace Local File dengan TP Docs AI

**Version A** adalah editor saat ini dengan pengisian manual dan fitur AI khusus, termasuk diagram proses bisnis. **Version B** menambahkan percakapan dua arah serta usulan autofill lintas bagian pada editor yang sama untuk evaluasi manajemen. User Induk dan Karyawan dengan hak ubah dapat memakai panel. Riwayat chat, lampiran chat, dan saran yang belum diterapkan bersifat pribadi per pengguna dan Local File. Version B memakai ekstraksi berbasis skema bagian untuk autofill dan RAG untuk chat. FastAPI membaca sumber yang tervalidasi, mengklasifikasikan dokumen, serta mengirim kandidat berbukti untuk diperiksa NestJS. Field baru yang disimpan serta lampiran yang telah divalidasi dan diindeks tersedia untuk jawaban berikutnya sesuai izin. Kandidat terverifikasi dan bebas konflik langsung tampil di field kosong atau baris baru sebagai perubahan belum tersimpan. Pengguna meninjau dan menyimpan setelah validasi.

Acuan penerimaan: [FR-AI-01 sampai FR-AI-16](./Functional-Requirements.md#kebutuhan-workspace-ai-version-b) dan [alur Version B](../03-Business-Flow/04-AI-Content-Generation.md#alur-workspace-ai-version-b).
