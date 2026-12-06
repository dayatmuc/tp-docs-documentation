# Functional Requirements — TP Docs (By System)

Dokumen ini memuat kebutuhan fungsional terperinci untuk TP Docs versi **By System**. Ringkasan dan konteks produk tersedia pada [PRD](./PRD.md), sedangkan alur setiap aktor tersedia pada [Use Case User Induk](../02-Use-Case/Organization-Owner.md), [Use Case Karyawan](../02-Use-Case/Employee.md), [Use Case Administrator](../02-Use-Case/Admin.md), dan [Use Case Pengguna Individu](../02-Use-Case/Individual.md).

## 1. Kebutuhan Fungsional

| ID    | Kebutuhan Fungsional                                                                                                                                                                                       | Referensi Use Case         |
| ----- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------- |
| FR-01 | Sistem menyediakan registrasi progresif berbasis email (Email → Profil → Ruang kerja → Selesai) dengan verifikasi email melalui tautan yang tidak memblokir registrasi (V2), login dua langkah, pemulihan password, dan pengelolaan profil. MFA Administrator tetap; MFA pengguna reguler ditunda (AUTH-K3). Rincian: FR-AUTH-01 s/d FR-AUTH-11 | UI-01, UI-02, UI-03, UI-09, UP-01 |
| FR-02 | Sistem mengelola organisasi, keanggotaan, link undangan berbasis email, registrasi penerima bila belum memiliki akun (undangan valid menjadi bukti alamat, langsung profil, V2) tanpa pemilihan ruang kerja, kursi, dan penugasan dokumen | UI-08, UK-01, UK-02 |
| FR-03 | Sistem mengelola paket, periode 12 bulan sejak aktivasi, pembayaran, refund, kuota pengguna, kuota dokumen, dan add-on                                                                                     | UI-08, UA-05               |
| FR-04 | Sistem menyediakan pengisian data perusahaan dan konten Local File secara terstruktur, termasuk uraian proses bisnis wajib, daftar langkah opsional, serta visual Skema AI opsional                     | UI-04.01 s/d UI-04.07      |
| FR-05 | Sistem mendukung impor, validasi, pengolahan, dan summary transaksi                                                                                                                                        | UI-04.08                   |
| FR-06 | Sistem mendukung analisis FAR, pemilihan metode, dan evaluasi metode TP                                                                                                                                    | UI-04.09                   |
| FR-07 | Sistem mengelola data pembanding, PLI, pembanding final, dan rentang kewajaran                                                                                                                             | UI-05, UI-07               |
| FR-08 | Sistem menyediakan preview, warning, dan generate draft Local File bagi User Induk atau Karyawan aktif yang berhak mengakses dokumen setelah validasi final. | UI-04.11, UK-03, UK-04 |
| FR-09 | Sistem menyediakan history, duplikasi dokumen, pustaka pembanding, dan Settings                                                                                                                            | UI-06, UI-07, UI-09        |
| FR-10 | Sistem mengirim notifikasi dan mencatat aktivitas penting, ekspor, serta penghapusan data                                                                                                                  | UI-01, UI-08, UI-09, UK-01 |
| FR-11 | Sistem menyediakan portal dan dashboard operasional, maintenance mode, pengaturan dasar, billing, pengelolaan akun, pengajuan Enterprise/Custom, keamanan, integrasi, backup, dan audit bagi Administrator | UA-01 s/d UA-09            |
| FR-12 | Admin mengelola promosi opsional; User Induk melihat harga normal atau promo. Sistem memilih satu potongan terbesar yang memenuhi syarat, membekukan harga saat transaksi, dan mempertahankan harga transaksi lama. | UI-08.1, UI-08.6, UA-05.6 |
| FR-13 | User Induk, Karyawan pembuat, dan Karyawan yang ditugaskan mengisi bagian Local File dalam urutan bebas. Sistem mencatat pengubah dan versi bagian serta menolak penyimpanan yang akan menimpa perubahan lebih baru. | UI-04, UI-08.5, UK-03, UK-04 |
| FR-14 | Karyawan aktif dapat melihat kuota organisasi dan membuat Local File privat memakai kuota bersama. Pembuat dapat memberi atau mencabut akses lihat/ubah User Induk; daftar, versi, file, dan hasil privat tersembunyi dari User Induk kecuali angka kuota agregat. Pencabutan membership pembuat memindahkan akses kepada User Induk dengan audit. | UK-02, UK-04, UI-08.4, UI-08.7 |

FR-03, FR-10, FR-11, dan FR-14 tidak berubah oleh revisi autentikasi 6 Desember 2026.

## Kebutuhan autentikasi dan onboarding progresif

Revisi 6 Desember 2026 (keputusan AUTH-K1 s/d AUTH-K6, [PRD §11](./PRD.md#11-keputusan-autentikasi-dan-onboarding-6-desember-2026)), diperbarui oleh revisi V2 di hari yang sama (AUTH-V2-1 s/d AUTH-V2-6, [PRD §11.4](./PRD.md#114-revisi-v2-6-desember-2026)). Baris yang berubah menyebut teks yang digantikan. Kolom **Kategori** memakai: **Current MVP** (UI frontend di atas mock adapter, tanpa penegakan keamanan), **Deferred** (implementasi backend ditunda tetapi tetap wajib untuk produksi), **Unchanged**, dan **New individual** (pengguna individu). Alur: [01-Authentication.md](../03-Business-Flow/01-Authentication.md); layar dan copy: [08-Auth-Screen-Inventory.md](../03-Business-Flow/08-Auth-Screen-Inventory.md).

| ID | Kebutuhan | Kategori | Use case |
| --- | --- | --- | --- |
| FR-AUTH-01 | Registrasi publik berurutan **email → profil, kata sandi, dan persetujuan → ruang kerja → selesai**; invitee memakai profil → selesai. Verifikasi email bukan langkah dan bukan gerbang. Akses langsung ke langkah yang belum diizinkan dikembalikan ke langkah terjauh yang sah. *(V2, AUTH-V2-1; urutan revisi pertama dengan langkah verifikasi superseded.)* | Current MVP | UI-01, UP-01, UK-01 |
| FR-AUTH-02 | Mulai registrasi, langkah email login, dan permintaan pemulihan memberi respons yang sama untuk email terdaftar maupun tidak; tidak ada endpoint atau penanda keberadaan akun. | Current MVP + Deferred (penegakan waktu/status) | UI-01, UI-02, UI-03 |
| FR-AUTH-03 | Saat registrasi dimulai atau email diubah, tautan verifikasi (berlaku 30 menit) dikirim di latar belakang dan registrasi langsung berlanjut. Mengubah email membatalkan bukti verifikasi lama. Layar selesai boleh menampilkan “Tautan verifikasi telah dikirim ke email Anda.” `emailVerified` dapat tetap `false` setelah selesai; akun publik tidak ditandai terverifikasi tanpa bukti. *(V2; layar “Periksa email Anda.” yang memblokir superseded.)* | Current MVP + Deferred (token dan email) | UI-01.2 |
| FR-AUTH-04 | Profil meminta nama lengkap, kata sandi minimal 12 karakter, konfirmasi, dan persetujuan wajib Ketentuan Layanan serta Kebijakan Privasi yang tidak dicentang default. Versi dokumen yang disetujui direkam saat tersedia; URL/versi dapat dikonfigurasi dan belum tersedia. | Current MVP + Deferred (bukti consent) | UI-01.1, UK-01.2.E1, UP-01 |
| FR-AUTH-05 | Pilihan ruang kerja: **Untuk perusahaan** hanya meminta nama perusahaan (2–120 karakter) dan menjadikan pendaftar User Induk; **Untuk individu** membuat ruang kerja pribadi. NPWP, alamat, dan telepon dilengkapi setelah registrasi (CR-AUTH-01). | Current MVP | UI-01.1.5, UP-01 |
| FR-AUTH-06 | Navigasi kembali mempertahankan data nonrahasia; kata sandi tidak disimpan di URL, storage, state hook/adapter, telemetry, atau draft server. Submit ganda tidak membuat duplikasi (idempotency key pada penyelesaian). | Current MVP | UI-01, UP-01 |
| FR-AUTH-07 | Login dua langkah: email (validasi format lokal saja) lalu kata sandi dengan ubah email, tampil/sembunyikan, dan tautan lupa kata sandi. Kegagalan memakai satu pesan umum. Tujuan berikutnya berasal dari `nextAction` server dan hanya path lokal aman. | Current MVP | UI-02, UK-01.3, UP-02 |
| FR-AUTH-08 | UI menampilkan status `throttled` dengan hitung mundur dari hasil adapter. Pembatasan nyata 5 kegagalan per 15 menit dan batas resend/recovery ditegakkan backend. | Current MVP (UI) + Deferred | UI-02, UI-03 |
| FR-AUTH-09 | Pemulihan: email → instruksi umum → validasi token → kata sandi baru dan konfirmasi → berhasil → kembali ke masuk tanpa login otomatis; status kedaluwarsa, tidak valid, terpakai, dan cooldown ditangani. Siklus token, hash, pencabutan sesi, dan email adalah follow-up backend. | Current MVP + Deferred | UI-03, UP-03 |
| FR-AUTH-10 | Undangan: penerima memilih Buat akun atau Masuk. Kapabilitas undangan yang valid dan terikat email menjadi bukti alamat, sehingga akun baru langsung mengisi profil tanpa langkah verifikasi terpisah (AUTH-V2-2). Kondisi yang ditangani: tidak valid, kedaluwarsa, dibatalkan, terpakai, email tidak cocok (ganti akun), tolak, serta konflik kursi atau paket. Penerimaan eksplisit hanya dengan izin yang ditetapkan, tanpa pemilihan ruang kerja atau peran. Penegakan membership tetap di backend. | Current MVP + Deferred (penegakan) | UK-01 |
| FR-AUTH-11 | `/verify-email` adalah landing mandiri untuk tautan email dengan status memvalidasi, berhasil, kedaluwarsa, tidak valid, terpakai, dan galat, plus Lanjutkan. Verifikasi berlaku untuk registrasi yang belum maupun sudah selesai; verifikasi terlambat memperbarui status email tanpa mengulang registrasi atau membuat ulang ruang kerja. Halaman tidak bergantung pada draft di perangkat yang sama. Token, hash, sekali pakai, anti-replay, dan pengingat dalam aplikasi adalah follow-up backend. | Current MVP + Deferred | UI-01.2, UP-01 |

## Kebutuhan pengguna individu

| ID | Kebutuhan | Kategori | Use case |
| --- | --- | --- | --- |
| FR-IND-01 | Pengguna individu memiliki tepat satu ruang kerja pribadi minimal (`PersonalWorkspace`) tanpa organisasi, membership, atau peran perusahaan. | New individual | UP-01 |
| FR-IND-02 | Setelah registrasi atau login, pengguna individu diarahkan ke **`/dashboard`** (AUTH-V2-3). Tidak ada halaman `/workspace/access-status` atau route group pribadi. Tujuan ini tidak memberi hak dokumen atau penagihan. Pada mock, `proxy.ts` dapat mengalihkan `/dashboard` ke `/login?next=…` karena tidak ada cookie. *(Landing status akses revisi pertama superseded.)* | New individual (Current MVP) | UP-01, UP-02 |
| FR-IND-03 | Konteks pribadi tidak memperoleh paket, kuota, fitur berbayar, atau akses dokumen, dan ditolak oleh endpoint organisasi. | New individual + Deferred (penegakan backend) | UP-04 |
| FR-IND-04 | Penyimpanan fisik `PersonalWorkspace` (skema dan migration) serta dokumen dan penagihan pribadi adalah cakupan masa depan terpisah. | Deferred | — |

## Kebutuhan workspace AI Version B

| ID | Kebutuhan | Use case |
| --- | --- | --- |
| FR-AI-01 | Panel memahami konteks bagian aktif atau seluruh Local File sesuai izin dan meneruskan permintaan ke chat atau ekstraksi. | UI-AI-01, UK-AI-01 |
| FR-AI-02 | Composer mendukung satu atau beberapa PDF, DOCX, XLSX, CSV, dan gambar yang didukung sebagai cakupan usulan. | UI-AI-01, UK-AI-01 |
| FR-AI-03 | FastAPI membaca PDF dengan teks, DOCX, XLSX dan CSV dengan parser. OCR hanya menangani halaman tanpa lapisan teks. Sistem menyimpan klasifikasi dan locator sumber. | UI-AI-01, UK-AI-01 |
| FR-AI-04 | Klasifikasi dokumen menentukan skema bagian yang relevan. Ekstraksi membaca potongan sumber secara berurutan, dengan jendela sesuai batas token. | UI-AI-01, UK-AI-01 |
| FR-AI-05 | Satu sumber dapat menghasilkan kandidat lintas bagian. Pengguna dapat meminta isi bagian tertentu dari chat. | UI-AI-01, UK-AI-01 |
| FR-AI-06 | Skema berversi menjaga nilai tunggal, narasi, data keuangan, baris tabel dan entitas berulang. Setiap kandidat ekstraksi membawa ID chunk dan kutipan. | UI-AI-01, UK-AI-01 |
| FR-AI-07 | Kandidat yang terverifikasi dan bebas konflik mengisi field kosong atau baris baru sebagai perubahan belum tersimpan. Pengguna dapat meninjau, mengoreksi, menolak dan menyimpan hasil. | UI-AI-01, UK-AI-01 |
| FR-AI-08 | Chat memakai RAG atas potongan sumber, field resmi, kandidat berizin dan thread pribadi. AI menjawab atau bertanya balik sesuai konteks dan membedakan nilai resmi dari kandidat. | UI-AI-01, UK-AI-01 |
| FR-AI-09 | AI menjelaskan data kosong dan kesalahan berdasarkan validasi resmi atas draft tersimpan. | UI-AI-01, UK-AI-01 |
| FR-AI-10 | NestJS memverifikasi kutipan, angka dan aturan field. Perbedaan antarsumber tampil sebagai pilihan dan penggantian nilai terisi memerlukan konfirmasi. | UI-AI-01, UK-AI-01 |
| FR-AI-11 | Tab Sumber menampilkan klasifikasi, status pemrosesan per sumber dan bagian, dan hasil parsial yang sudah valid. | UI-AI-01, UK-AI-01 |
| FR-AI-12 | Tampilkan sumber dan locator yang terverifikasi dan diizinkan. Kandidat yang gagal verifikasi tetap di panel dan tidak mengisi form otomatis. | UI-AI-01, UK-AI-01 |
| FR-AI-13 | Seluruh field yang dapat diedit tetap mendukung pengisian manual, termasuk setelah autofill. | UI-AI-01, UK-AI-01 |
| FR-AI-14 | Riwayat pribadi tetap tersedia saat pindah bagian atau membuka kembali panel. | UI-AI-01, UK-AI-01 |
| FR-AI-15 | Saat sumber gagal atau kuota habis, tampilkan hasil parsial dan pertahankan edit manual. Fallback otomatis hanya memakai rute gratis terverifikasi dan berizin untuk kelas data tersebut. | UI-AI-01, UK-AI-01 |
| FR-AI-16 | Bagian 11 menjelaskan kekurangan dari validasi resmi. Pengguna memulai generate sendiri melalui alur yang berlaku. | UI-AI-01, UK-AI-01 |

Aktor: [UI-AI-01](../02-Use-Case/Organization-Owner.md#ui-ai-01-menggunakan-tp-docs-ai) dan [UK-AI-01](../02-Use-Case/Employee.md#uk-ai-01-menggunakan-tp-docs-ai).
