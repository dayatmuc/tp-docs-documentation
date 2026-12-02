# Functional Requirements — TP Docs (By System)

Dokumen ini memuat kebutuhan fungsional terperinci untuk TP Docs versi **By System**. Ringkasan dan konteks produk tersedia pada [PRD](./PRD.md), sedangkan alur setiap aktor tersedia pada [Use Case User Induk](../02-Use-Case/Organization-Owner.md), [Use Case Karyawan](../02-Use-Case/Employee.md), dan [Use Case Administrator](../02-Use-Case/Admin.md).

## 1. Kebutuhan Fungsional

| ID    | Kebutuhan Fungsional                                                                                                                                                                                       | Referensi Use Case         |
| ----- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------- |
| FR-01 | Sistem menyediakan registrasi, autentikasi, verifikasi email, MFA, pemulihan password, dan pengelolaan profil                                                                                              | UI-01, UI-02, UI-03, UI-09 |
| FR-02 | Sistem mengelola organisasi, keanggotaan, link undangan berbasis email, registrasi penerima bila belum memiliki akun, kursi, dan penugasan dokumen                                                         | UI-08, UK-01, UK-02        |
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

## Kebutuhan workspace AI Version B

| ID | Kebutuhan | Use case |
| --- | --- | --- |
| FR-AI-01 | Panel mengambil field tersimpan terbaru dan sumber terindeks sesuai izin, untuk bagian aktif atau seluruh draft. | UI-AI-01, UK-AI-01 |
| FR-AI-02 | Composer mendukung satu atau beberapa PDF, DOCX, XLSX, CSV, dan gambar yang didukung sebagai cakupan usulan. | UI-AI-01, UK-AI-01 |
| FR-AI-03 | Ekstraksi menjaga referensi ke dokumen asal. | UI-AI-01, UK-AI-01 |
| FR-AI-04 | Pemetaan memakai field yang dapat diedit dalam skema Local File. | UI-AI-01, UK-AI-01 |
| FR-AI-05 | Satu permintaan dapat mengusulkan autofill untuk beberapa bagian. | UI-AI-01, UK-AI-01 |
| FR-AI-06 | Usulan mencakup nilai tunggal, narasi, data keuangan, baris tabel, dan entitas berulang. | UI-AI-01, UK-AI-01 |
| FR-AI-07 | Autofill mengisi field kosong atau baris baru di form sebagai perubahan belum tersimpan. Pengguna dapat menyesuaikan atau menolak isian, lalu menyimpan perubahan yang dipilih. | UI-AI-01, UK-AI-01 |
| FR-AI-08 | Pengguna dapat bertanya, memberi instruksi atau menambah informasi. AI dapat menjawab atau bertanya balik. | UI-AI-01, UK-AI-01 |
| FR-AI-09 | AI menunjukkan data yang kosong atau butuh konfirmasi berdasarkan kondisi draft. | UI-AI-01, UK-AI-01 |
| FR-AI-10 | Tampilkan konflik antarsumber, perbedaan dengan form, dan perubahan terbaru. Penggantian nilai terisi memerlukan konfirmasi. | UI-AI-01, UK-AI-01 |
| FR-AI-11 | Tab Sumber menampilkan dokumen, status pemrosesan, dan usulan terkait. | UI-AI-01, UK-AI-01 |
| FR-AI-12 | Tampilkan nama sumber serta halaman, sheet, atau baris bila tersedia dan diizinkan. | UI-AI-01, UK-AI-01 |
| FR-AI-13 | Seluruh field yang dapat diedit tetap mendukung pengisian manual, termasuk setelah autofill. | UI-AI-01, UK-AI-01 |
| FR-AI-14 | Riwayat pribadi tetap tersedia saat pindah bagian atau membuka kembali panel. | UI-AI-01, UK-AI-01 |
| FR-AI-15 | Kegagalan upload, parsing, ekstraksi, pemetaan atau AI tidak menghambat edit manual. | UI-AI-01, UK-AI-01 |
| FR-AI-16 | Bagian 11 menjelaskan kekurangan dari validasi resmi. Pengguna memulai generate sendiri melalui alur yang berlaku. | UI-AI-01, UK-AI-01 |

Aktor: [UI-AI-01](../02-Use-Case/Organization-Owner.md#ui-ai-01-menggunakan-tp-docs-ai) dan [UK-AI-01](../02-Use-Case/Employee.md#uk-ai-01-menggunakan-tp-docs-ai).
