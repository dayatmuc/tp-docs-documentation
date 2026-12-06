# Data Dictionary — TP Docs (By System)

## 1. Tujuan

Dokumen ini menjelaskan model data PostgreSQL TP Docs berdasarkan PRD, use case User Induk, Karyawan, Administrator, business flow, serta arsitektur sistem. ERD fisik-logis tersedia pada [ERD.dbml](./ERD.dbml), sedangkan pola query dan pencegahan N+1 dijelaskan pada [Query-Optimization.md](./Query-Optimization.md).

TP Docs merupakan SaaS multi-tenant. `organization_id` merupakan batas tenant utama dan wajib berasal dari konteks autentikasi backend, bukan dipercaya dari request frontend.

> **Status implementasi (revisi 6 Desember 2026).** Kamus data ini menjelaskan model **yang dituju**, bukan skema yang sudah dimigrasi. Baseline kode saat ini adalah Prisma **MySQL** (`apps/api/prisma/schema.prisma`, migration `20261203000000_init_mysql`) dengan User, Organization, Membership, File, dan AuditLog dasar; dokumen ini memakai PostgreSQL. Selisih ini tetap terbuka dan **tidak** diselesaikan oleh pekerjaan autentikasi. Tabel onboarding dan ruang kerja pribadi pada §3.3 dan §4.1 berstatus **diusulkan/ditunda**; milestone saat ini hanya UI di atas mock adapter.

## 2. Konvensi Umum

| Ketentuan | Keputusan |
| --- | --- |
| Database | PostgreSQL |
| Primary key | UUID |
| Penamaan | `snake_case`, nama tabel jamak |
| Waktu | `timestamptz` dalam UTC; ditampilkan sesuai timezone pengguna |
| Nilai uang | `bigint amount_minor` untuk billing; `numeric(20,2)` untuk data Local File |
| Data fleksibel | `jsonb` hanya untuk manifest, snapshot immutable, metadata aman, dan ketentuan custom |
| Soft delete | `deleted_at` untuk akun, organisasi, dan file yang memerlukan retensi |
| File biner | PostgreSQL `bytea` pada `file_blob_chunks`; tabel `files` hanya menyimpan metadata dan status konten |
| Secret/token | Hanya hash atau ciphertext; token asli dan password asli tidak disimpan |
| Tenant filter | Seluruh tabel data pelanggan harus difilter dengan `organization_id` |
| Audit | Aktivitas sensitif dicatat pada `audit_logs` tanpa isi dokumen mentah |

## 3. Identity dan Authentication

### 3.1 `users`

Identitas akun pribadi User Induk, Karyawan, dan Administrator.

| Kolom utama | Fungsi |
| --- | --- |
| `id` | Identitas akun |
| `email` | Email login unik dan telah dinormalisasi |
| `full_name`, `phone` | Informasi pribadi |
| `status` | `PENDING_VERIFICATION`, `ACTIVE`, `SUSPENDED`, atau `DEACTIVATED` |
| `email_verified_at` | Waktu verifikasi email. Sejak V2 boleh `NULL` setelah registrasi publik selesai; diisi saat tautan verifikasi dikonsumsi, termasuk verifikasi terlambat. Untuk Karyawan baru dapat diisi dari bukti undangan valid yang terikat email. *(Revisi pertama: akun reguler hanya dibuat setelah email terverifikasi; superseded oleh AUTH-V2-1.)* |
| `locale`, `timezone` | Preferensi penyajian |
| `deleted_at` | Soft delete akun |

### 3.2 Tabel autentikasi

| Tabel | Fungsi | Relasi penting |
| --- | --- | --- |
| `user_passwords` | Hash password adaptif dan metadata algoritma | Satu-ke-satu dengan `users` |
| `platform_user_roles` | Penetapan role internal `ADMINISTRATOR`, pemberi akses, dan pencabutan | Banyak-ke-satu ke `users`; terpisah dari membership perusahaan |
| `mfa_methods` | Metode MFA terenkripsi, verifikasi, dan pencabutan | Banyak-ke-satu ke `users` |
| `user_sessions` | Refresh token hash, perangkat tersamar, expiry, dan revoke | Banyak-ke-satu ke `users` |
| `auth_tokens` | Token hash verifikasi email dan reset password; masa berlaku kontrak 30 menit, sekali pakai | Banyak-ke-satu ke `users`; token verifikasi registrasi kelak terikat pada `registration_sessions` |

Password, token asli, kode MFA, dan secret mentah tidak boleh ditulis pada log.

Role Administrator tidak disimpan pada `memberships`. Administrator merupakan role platform internal dan tidak otomatis menjadi anggota organisasi pelanggan atau memperoleh akses ke Local File.

`mfa_methods` dipertahankan: MFA Administrator tetap wajib, sedangkan MFA pengguna reguler ditunda ke roadmap (AUTH-K3).

### 3.3 Onboarding progresif (diusulkan/ditunda)

| Tabel | Fungsi | Constraint utama |
| --- | --- | --- |
| `registration_sessions` | Sesi registrasi terbatas: mode `PUBLIC`/`INVITATION`, state `EMAIL_PENDING` → `PROFILE_READY` → `COMPLETED` (atau `EXPIRED`) dengan `EMAIL_VERIFIED` bukan lagi prasyarat profil (V2), email ternormalisasi, generasi verifikasi, `email_verified_at` draft yang independen dari state, undangan terikat, draft nonrahasia (nama, jenis ruang kerja, nama perusahaan), user hasil, versi, dan expiry | `session_token_hash` unik; perubahan email menaikkan `verification_generation`; email undangan tidak dapat diubah; password tidak pernah disimpan sebagai draft |
| `policy_consents` | Bukti persetujuan Ketentuan Layanan dan Kebijakan Privasi per versi dan waktu | Satu baris per persetujuan; versi dokumen belum tersedia |

Langkah kontrak frontend V2 (`RegistrationStep`) `email`, `profile`, `workspace`, `success` (invitee: `profile`, `success`) dipetakan ke state di atas oleh backend kelak. Langkah `verification` revisi pertama superseded; status verifikasi email terpisah dari langkah, dan `verificationRequired` bukan gerbang universal registrasi atau login. Pembatalan bukti saat email diubah, masa berlaku token, dan perlindungan replay tetap persyaratan keamanan backend. Konstanta kontrak: password minimal 12 karakter, tautan verifikasi dan reset 30 menit, cooldown kirim ulang 60 detik, undangan 7 hari.

### 3.4 Akun, konteks, membership, dan role platform

| Konsep | Sumber | Keterangan |
| --- | --- | --- |
| Akun | `users` | Identitas pribadi; satu email satu akun |
| Role platform | `platform_user_roles` | Hanya `ADMINISTRATOR`; terpisah dari membership |
| Membership | `memberships` | `OWNER` atau `EMPLOYEE` dalam satu organisasi |
| Konteks aktif | Diturunkan server | `organization` (dari membership aktif), `personal` (dari `personal_workspaces`), atau `none` (misalnya akun undangan sebelum menerima). Kontrak frontend: `AuthContext` di `packages/contracts/src/auth.ts` |

Konteks pribadi tidak membuat organisasi atau membership dan tidak memakai peran `OWNER`/`EMPLOYEE`. Konteks tidak pernah dipercaya dari klien.

## 4. Organization dan Membership

| Tabel | Fungsi | Constraint utama |
| --- | --- | --- |
| `organizations` | Tenant perusahaan pemilik langganan dan Local File | `slug` unik |
| `organization_profiles` | NPWP terenkripsi, bidang usaha, alamat, telepon, negara, dan lokasi data. NPWP, alamat, dan telepon **tidak diisi saat registrasi** dan dilengkapi kemudian (CR-AUTH-01) | Satu-ke-satu dengan organisasi; kolom tersebut nullable |
| `memberships` | Hubungan akun dengan organisasi sebagai `OWNER` atau `EMPLOYEE` | Unik per `organization_id + user_id` |
| `invitations` | Undangan email, token hash, status, expiry, dan pengirim | Token unik; status mengikuti business flow |
| `document_assignments` | Penugasan Local File kepada membership Karyawan | Unik per dokumen dan membership |
| `local_file_owner_sharing_events` | Riwayat berbagi, pencabutan berbagi, dan pengambilalihan akses dokumen buatan Karyawan | Append-only per dokumen dan waktu |

Aturan yang perlu ditegakkan melalui service dan transaction:

- Satu organisasi memiliki tepat satu membership `OWNER` aktif.
- Satu akun Karyawan hanya memiliki satu membership organisasi aktif pada MVP.
- Membership dan assignment harus mempunyai `organization_id` yang sama dengan Local File.
- Undangan hanya dapat diterima akun dengan email tujuan.
- Penghapusan Karyawan mencabut membership, assignment, dan session organisasi tanpa menghapus histori dokumen.
- Registrasi perusahaan membuat `organizations.legal_name` dari nama perusahaan dan satu membership `OWNER` dalam satu transaksi; penerimaan undangan tidak membuat organisasi atau ruang kerja.

### 4.1 Ruang kerja pribadi (diusulkan/ditunda)

| Tabel | Fungsi | Constraint utama |
| --- | --- | --- |
| `personal_workspaces` | Ruang kerja pribadi minimal milik satu user (AUTH-K2). Sejak V2 tujuan pengguna individu adalah `/dashboard`; tidak ada data atau endpoint status akses pribadi | `owner_user_id` unik; tanpa `organization_id`; tanpa membership, langganan, kuota, atau dokumen |

Pemetaan migrasi kelak: tabel bersifat aditif; akun lama tidak dibuatkan ruang kerja pribadi secara otomatis; status verifikasi hanya di-backfill dari bukti tepercaya; data organisasi, membership, dan audit lama tidak diubah. Dokumen dan penagihan pribadi memerlukan model tenant ruang kerja terpisah dan bukan bagian dari migrasi ini.

## 5. Subscription, Quota, dan Billing

### Diskon Event Opsional

`discount_campaigns` menyimpan nama, status draft/aktif/nonaktif, jenis persentase atau nominal, nilai, mata uang untuk nominal tetap, rentang waktu, batas pemakaian opsional, dan Admin pembuat. `discount_campaign_targets` menentukan jenis produk dan ID produk opsional; jenis yang didukung ialah paket, add-on dokumen, add-on kursi, Enterprise/Custom. `discount_redemptions` mencatat penggunaan tepat satu kali per payment berstatus berhasil. Pembelian yang belum berhasil memakai reservasi sementara dengan TTL pada checkout; reservasi kedaluwarsa dilepas.

`payments.original_amount_minor`, `discount_amount_minor`, `amount_minor`, dan `discount_campaign_id` membekukan harga sebelum potongan, potongan, total dibayar, dan event. Kolom sepadan pada `quotations` membekukan Enterprise/Custom saat quotation diterbitkan. Tanpa promo, referensi event kosong dan potongan nol. Migration menerapkan nilai nonnegatif, `total = original - discount`, `starts_at < ends_at`, persentase 0–100, dan batas penggunaan positif.


### 5.1 Katalog dan langganan

| Tabel | Fungsi |
| --- | --- |
| `plans` | Katalog paket dinamis; empat paket bawaan adalah data awal, bukan batas kode |
| `plan_prices` | Riwayat harga per mata uang dan periode berlaku |
| `subscriptions` | Paket organisasi, status, periode, kuota, versi dan snapshot entitlement saat aktivasi, serta ketentuan custom |
| `subscription_document_addons` | Kuota dokumen tambahan dan pemakaiannya sampai akhir periode |
| `subscription_seat_addons` | Kursi tambahan prorata sampai akhir periode |
| `quota_ledger` | Ledger immutable untuk grant, consume, release, adjustment, dan expiry kuota |

Saldo kuota tidak ditentukan hanya dari counter yang dapat diubah bebas. `quota_ledger` menjadi rekam jejak, sedangkan nilai pada subscription/add-on dapat digunakan sebagai read model yang diperbarui secara atomik.

`plans.code` adalah teks unik dan tidak dibatasi enum. `FREE`, `BASIC`, `PROFESSIONAL`, dan `ENTERPRISE_CUSTOM` merupakan data awal. `plans.name` juga unik; `customer_segment`, fitur Local File, Pustaka Pembanding, multi-pengguna, periode, kuota dasar, serta izin add-on membentuk konfigurasi katalog. `publication_status` bernilai `DRAFT`, `PUBLISHED`, atau `INACTIVE`. Paket baru dimulai sebagai DRAFT. Paket PUBLISHED tampil di katalog; hanya paket reguler berbayar non-custom dengan harga berlaku yang memakai checkout mandiri. FREE memakai aktivasi gratis dan ENTERPRISE_CUSTOM tetap melalui quotation.

Admin hanya dapat menerbitkan paket berbayar bila kode dan nama unik, harga IDR positif, kuota dokumen valid, dan kuota kursi minimal satu termasuk User Induk. Aturan `allows_multi_user` harus sesuai kuota kursi; Free bawaan tetap Rp0 dan satu kursi. `plan_prices` menyimpan riwayat harga efektif; harga lama tidak ditimpa. `subscriptions.plan_version`, `entitlement_snapshot`, `document_quota`, dan `seat_quota` membekukan hak saat aktivasi. Perubahan katalog berikutnya tidak mengubah langganan aktif maupun snapshot harga pada payment lama. Paket INACTIVE tidak menerima checkout baru, tetapi relasi langganan lama tetap ada.

### 5.2 Pembayaran dan refund

| Tabel | Fungsi | Constraint utama |
| --- | --- | --- |
| `payments` | Transaksi paket, upgrade, add-on, dan custom plan | `idempotency_key` serta provider payment ID unik |
| `payment_webhook_events` | Deduplication dan audit webhook payment gateway | Unik per provider dan event ID |
| `refunds` | Pengajuan, review, keputusan, proses provider, dan penyesuaian akses | Terhubung ke payment dan organisasi |
| `refund_approvals` | Persetujuan Administrator individual | Satu keputusan per admin dan refund |
| `withdrawals` | Pencairan dana oleh Administrator dan approval kedua | Idempotency key unik |

Nilai billing disimpan sebagai unit minor, misalnya rupiah dalam bilangan bulat. Penyesuaian akses refund hanya boleh dilakukan sekali dengan memeriksa `access_adjusted_at` dalam transaction.

### 5.3 Enterprise/Custom

| Tabel | Fungsi |
| --- | --- |
| `custom_plan_requests` | Form kebutuhan, tiket, status, kontak, entitas, pengguna, dokumen, SSO, region, dan dukungan |
| `custom_plan_request_history` | Histori transisi status serta pelaku perubahan |
| `quotations` | Harga, masa, kuota, kursi, ketentuan, serta keputusan User Induk |
| `quotation_items` | Rincian item quotation terurut |

Status pengajuan: `SUBMITTED`, `UNDER_REVIEW`, `REVISION_REQUESTED`, `QUOTED`, `AWAITING_PAYMENT`, `ACTIVE`, `REJECTED`, dan `CLOSED`.

## 6. File Management

### `files`

Metadata file privat untuk upload Excel/PDF, bukti refund, benchmarking, template, DOCX, PDF, dan gambar tervalidasi.

| Kolom utama | Fungsi |
| --- | --- |
| `organization_id` | Tenant pemilik; dapat kosong hanya untuk aset platform seperti template internal |
| `chunk_count` | Jumlah chunk 1 MiB; maksimum 50 chunk untuk batas 50 MB |
| `content_status` | `UPLOADING`, `COMPLETE`, `CORRUPTED`, atau `DELETED` |
| `checksum_sha256` | Verifikasi integritas; tidak digunakan untuk deduplikasi lintas organisasi |
| `scan_status` | `PENDING`, `CLEAN`, `INFECTED`, `FAILED`, atau `QUARANTINED` |
| `deleted_at` | Retensi dan penghapusan terjadwal |

Isi file disimpan pada `file_blob_chunks` menggunakan `bytea`, bukan Base64. Setiap baris menyimpan `file_id`, `chunk_index`, `content`, dan `size_bytes`; pasangan `(file_id, chunk_index)` menjadi primary key. File hanya dapat digunakan setelah seluruh chunk lengkap, checksum cocok, dan status malware scan memenuhi kebijakan. Unduhan selalu di-stream oleh NestJS setelah otorisasi.

Upload yang terputus tetap berstatus `UPLOADING` dan dibersihkan oleh job terjadwal; sistem tidak boleh menandainya sebagai file lengkap. Penghapusan permanen menghapus metadata dan seluruh chunk dalam satu transaksi. Batas `size_bytes <= 50 MB`, `chunk_count <= 50`, ukuran tiap chunk maksimal 1 MiB, serta konsistensi total byte ditegakkan oleh service dan migration constraint.

## 7. Local File Inti

### 7.1 Dokumen dan progress

| Tabel | Fungsi |
| --- | --- |
| `local_files` | Aggregate root Local File: tenant, tahun pajak, status, versi, metode, dan editor terakhir |
| `local_file_owner_sharing_events` | Bukti perubahan akses User Induk pada dokumen buatan Karyawan |
| `local_file_section_progress` | Status serta validasi setiap bagian wizard |
| `local_file_company_profiles` | Identitas entitas untuk tahun pajak dan dokumen tertentu |
| `document_assignments` | Hak Karyawan terhadap dokumen tertentu |

Status Local File: `DRAFT`, `IN_PROGRESS`, `READY_TO_GENERATE`, `GENERATING`, `GENERATED`, dan `ARCHIVED`.

`local_files.identity_hash` menyimpan hash identitas ternormalisasi untuk mencegah duplikasi entitas, tahun pajak, jenis dokumen, dan nama dokumen pada organisasi yang sama. `duplicated_from_local_file_id` mencatat sumber ketika dokumen dibuat melalui aktivitas Duplikasi.

`local_files.created_by_user_id` menentukan pembuat. Dokumen buatan Karyawan dimulai dengan `owner_shared = false`; pembuat aktif dapat mengubahnya menjadi `true` untuk memberi hak lihat/ubah User Induk dan kembali `false` untuk mencabutnya. `taken_over_by_user_id` dan `taken_over_at` hanya terisi saat membership pembuat dicabut; setelah itu User Induk mendapat akses permanen dan pembuat kehilangan akses organisasi. Perubahan dicatat sebagai event `SHARED`, `REVOKED`, atau `TAKEN_OVER` dengan aktor, alasan bila perlu, dan waktu. Event tidak ditimpa.

Constraint lintas tabel di application layer memastikan pembuat Karyawan aktif, User Induk penerima berada pada organisasi yang sama, serta pengambilalihan hanya sesudah membership pembuat dicabut. Perubahan membership, status berbagi/pengambilalihan, dan event audit disimpan dalam satu transaksi. Semua query dokumen, versi, snapshot, file biner, dan hasil generate menerapkan pemeriksaan akses sebelum membaca konten. Query kuota serta quota ledger User Induk menghitung dokumen privat tanpa mengungkap ID atau metadata dokumen tersebut. Penolakan identitas duplikat memakai pesan generik agar identitas dokumen privat tidak bocor.

### 7.2 Kepemilikan dan manajemen

| Tabel | Fungsi |
| --- | --- |
| `shareholders` | Nama pemegang saham, nilai nominal, persentase, dan urutan |
| `company_managements` | Komisaris/direksi, jabatan, nama pengurus, dan urutan |

Validasi aplikasi memastikan total kepemilikan sesuai kebijakan dan nilai persentase berada pada rentang yang sah.

### 7.3 Bisnis, strategi, dan skema AI

| Tabel | Fungsi |
| --- | --- |
| `business_profiles` | Uraian usaha, produk, strategi, dan uraian proses bisnis wajib |
| `business_process_steps` | Daftar langkah opsional yang diurutkan pengguna |
| `ai_generations` | Provider, model, prompt/schema version, status, idempotency, latency, dan error aman |
| `ai_generation_phases` | Fase tervalidasi, kategori, hubungan fase berikutnya, dan traceability ke langkah input |

Generation AI yang belum diterima tidak menjadi skema aktif. `accepted_at` dan status `ACCEPTED` menunjukkan hasil yang boleh digunakan pada draft Local File.

`business_profiles.value_chain_description` menyimpan rantai nilai secara eksplisit sehingga tidak tercampur dengan uraian umum perusahaan.

### 7.4 Keuangan, afiliasi, pesaing, dan industri

| Tabel | Fungsi |
| --- | --- |
| `financial_summaries` | Ringkasan keuangan per tahun dan mata uang |
| `affiliates` | Perusahaan afiliasi, aktivitas/peran, dan bentuk hubungan |
| `competitors` | Pesaing utama dan negara/domisili |
| `industry_overviews` | File sumber, deskripsi teks, ruang lingkup industri, impor/pasokan, dan prospek |
| `file_extractions` | Job ekstraksi Word/PDF, hasil sementara terenkripsi, expiry, dan error aman |

### 7.5 Transaksi

| Tabel | Fungsi |
| --- | --- |
| `affiliate_transactions` | Jenis transaksi, lawan transaksi, uraian, metode TP, dan nilai |
| `independent_transactions` | Jenis transaksi, lawan transaksi, dan nilai independen |
| `transaction_summaries` | Ringkasan hasil agregasi yang dapat diregenerasi |
| `transaction_imports` | Satu proses upload Excel atau paste TSV, status validasi, jumlah baris, dan idempotency |
| `transaction_import_errors` | Error per baris/kolom tanpa menyimpan nilai sensitif mentah |
| `non_financial_events` | Kejadian nonkeuangan yang relevan serta dampaknya pada harga atau laba |

`transaction_summaries` merupakan read model, bukan sumber transaksi. Perubahan transaksi harus meregenerasi summary secara atomik atau melalui job yang idempotent.

### 7.6 Analisis FAR dan metode TP

| Tabel | Fungsi |
| --- | --- |
| `far_analyses` | Induk analisis FAR per Local File |
| `far_functions` | Fungsi dan deskripsi pelaksanaan |
| `far_assets` | Kategori aset, nilai buku bersih, dan keterangan |
| `far_risks` | Risiko dan deskripsi penanganan |
| `tp_method_selections` | Metode terpilih, tested party, PLI, dan alasan |
| `tp_method_evaluations` | Evaluasi tiap metode TP, status, dan alasan |

### 7.7 Benchmarking

| Tabel | Fungsi |
| --- | --- |
| `benchmarking_analyses` | Induk benchmarking, file sumber, strategi, dan status |
| `benchmark_search_steps` | Langkah pencarian serta jumlah hasil |
| `benchmark_search_results` | Kandidat perusahaan dan alasan seleksi/eksklusi |
| `pli_selections` | PLI tunggal yang dipilih dan formulanya |
| `comparables` | Pembanding, negara, COGS, GP, OP, PLI, dan status final |
| `interquartile_ranges` | Minimum, Q1, median, Q3, dan maksimum |
| `review_warnings` | Warning seperti hasil di luar rentang wajar |

Pemilihan PLI bersifat saling eksklusif pada versi awal sehingga hanya satu record `pli_selections` per analisis.

Q2 tidak disimpan sebagai kolom terpisah karena Q2 secara statistik sama dengan median. Antarmuka dan dokumen dapat menampilkan label “Median/Q2” dari kolom `median` tanpa menduplikasi nilai.

## 8. Document Generation

| Tabel | Fungsi |
| --- | --- |
| `document_templates` | Versi template master DOCX, manifest, checksum, dan status rilis |
| `document_generations` | Job, template terpilih, status, progress, idempotency, dan error aman |
| `document_generation_attempts` | Histori setiap percobaan dan retry pada satu generation |
| `document_snapshots` | Snapshot immutable `LocalFileDocumentViewModel` yang digunakan worker |
| `document_versions` | Hasil DOCX/PDF immutable dan nomor versi dokumen |

Perbandingan History Versi menggunakan dua baris `document_versions` dari `local_file_id` yang sama dan dua `document_snapshots.snapshot_data` immutable melalui `generation_id`. Diff dihitung saat diminta, bukan disimpan sebagai tabel versi perbandingan. `schema_version` menentukan pemetaan saat struktur snapshot berubah; perubahan yang tidak dapat dipetakan ditandai tidak tersedia, bukan diperkirakan. Draft dan percobaan generate yang gagal tidak menjadi sisi perbandingan.

DOCX merupakan sumber utama. PDF, jika diizinkan paket, selalu berasal dari DOCX tervalidasi pada generation dan snapshot yang sama.

`document_generations.review_confirmed_at` membuktikan konfirmasi final User Induk. `warning_acknowledged_at` diisi ketika pengguna memilih melanjutkan walaupun terdapat warning rentang kewajaran. `include_pdf` merekam format tambahan yang diminta dan telah diizinkan paket.

## 9. Operasional Platform

| Tabel | Fungsi |
| --- | --- |
| `notifications` | Notifikasi dalam aplikasi dan status baca |
| `email_deliveries` | Pengiriman Resend, retry, idempotency, dan error aman |
| `audit_logs` | Aktivitas pengguna, admin, sistem, dan akses sensitif |
| `platform_settings` | Pengaturan dasar platform yang diubah Administrator |
| `maintenance_events` | Aktivasi/nonaktif maintenance mode dan pemberitahuan |
| `integration_events` | Event teknis email, storage, malware scanner, payment, dan AI |
| `idempotency_keys` | Pencegahan duplikasi request lintas modul |

Audit log tidak menyimpan password, token, NPWP lengkap, uraian dokumen, atau data finansial mentah.

## 10. Relasi Aggregate Utama

```mermaid
flowchart LR
    USER[Users] --> MEMBER[Memberships]
    ORG[Organizations] --> MEMBER
    ORG --> SUB[Subscriptions]
    SUB --> PAY[Payments]
    PAY --> REFUND[Refunds]
    ORG --> LF[Local Files]
    LF --> ASSIGN[Document Assignments]
    MEMBER --> ASSIGN
    LF --> FAR[FAR Analysis]
    LF --> BENCH[Benchmarking Analysis]
    LF --> AIGEN[AI Generations]
    LF --> DOCGEN[Document Generations]
    DOCGEN --> SNAP[Document Snapshots]
    DOCGEN --> VERSION[Document Versions]
```

## 11. Integritas dan Constraint yang Memerlukan Migration SQL

DBML menggambarkan struktur utama. Constraint berikut sebaiknya ditambahkan melalui migration PostgreSQL karena membutuhkan partial index, check constraint, atau trigger terkontrol:

- Unique partial index untuk satu subscription aktif per organisasi.
- Unique partial index untuk satu `OWNER` aktif per organisasi.
- Unique partial index untuk mencegah satu Karyawan mempunyai lebih dari satu membership aktif pada MVP.
- Check `ownership_percentage BETWEEN 0 AND 100`.
- Check `completion_percent BETWEEN 0 AND 100`.
- Check nilai uang dan kuota tidak negatif.
- Check `start_at < end_at`, `valid_from < valid_until`, dan tanggal expiry yang sesuai.
- Check `q1 <= median AND median <= q3`, serta minimum/maksimum mengapit rentang.
- Trigger atau service invariant agar `organization_id` child sama dengan aggregate parent.
- Row Level Security sebagai defense-in-depth setelah pola transaksi dan koneksi Prisma divalidasi.

Contoh partial index yang direncanakan:

```sql
CREATE UNIQUE INDEX uq_active_subscription_per_org
ON subscriptions (organization_id)
WHERE status IN ('ACTIVE', 'PAST_DUE');

CREATE UNIQUE INDEX uq_active_owner_per_org
ON memberships (organization_id)
WHERE role = 'OWNER' AND status = 'ACTIVE';
```

## 12. Retensi dan Penghapusan

- Berakhirnya langganan tidak langsung menghapus Local File; organisasi masuk masa pemulihan sesuai NFR.
- Penghapusan akun Karyawan tidak menghapus data organisasi atau audit history.
- File dan data produksi dihapus melalui proses terjadwal setelah masa retensi.
- Backup mengikuti siklus maksimal yang ditetapkan NFR.
- Record yang diperlukan untuk bukti transaksi, refund, audit, dan kepatuhan mengikuti kebijakan retensi legal yang divalidasi sebelum production.

## 13. Traceability terhadap Business Flow

### 13.1 `03-Local-File-Management.md`

| Tahap business flow | Tabel sumber utama | Status |
| --- | --- | --- |
| Buat/buka dokumen, identitas, tahun pajak, status, duplikasi | `local_files`, `quota_ledger` | Tercakup |
| Progress, draft, validasi antarbagian | `local_file_section_progress`, `local_files`, `audit_logs` | Tercakup |
| Profil perusahaan | `local_file_company_profiles` | Tercakup |
| Pemegang saham | `shareholders` | Tercakup |
| Komisaris dan direksi | `company_managements` | Tercakup |
| Bisnis, produk, rantai nilai, strategi, uraian proses | `business_profiles`, `business_process_steps` | Tercakup |
| Generation dan fase AI accepted | `ai_generations`, `ai_generation_phases` | Tercakup |
| Ringkasan laporan keuangan | `financial_summaries` | Tercakup |
| Pihak afiliasi dan pesaing | `affiliates`, `competitors` | Tercakup |
| Gambaran industri teks/Word/PDF | `industry_overviews`, `files`, `file_extractions` | Tercakup |
| Upload Excel atau paste TSV dan error baris | `transaction_imports`, `transaction_import_errors`, `files` | Tercakup |
| Transaksi afiliasi dan independen | `affiliate_transactions`, `independent_transactions` | Tercakup |
| Summary transaksi otomatis | `transaction_summaries` | Tercakup sebagai read model |
| Kejadian nonkeuangan relevan | `non_financial_events` | Tercakup |
| FAR: fungsi, aset, dan risiko | `far_analyses`, `far_functions`, `far_assets`, `far_risks` | Tercakup |
| Pemilihan serta evaluasi metode TP | `tp_method_selections`, `tp_method_evaluations` | Tercakup |
| File dan strategi benchmarking | `benchmarking_analyses`, `files` | Tercakup |
| Langkah dan hasil pencarian | `benchmark_search_steps`, `benchmark_search_results` | Tercakup |
| PLI tunggal | `pli_selections` | Tercakup |
| Pembanding final | `comparables` | Tercakup |
| Rentang minimum, Q1, median/Q2, Q3, maksimum | `interquartile_ranges` | Tercakup; Q2 memakai kolom `median` |
| Warning hasil analisis | `review_warnings` | Tercakup |

### 13.2 `02-Document-Generation.md`

| Tahap business flow | Tabel sumber utama | Status |
| --- | --- | --- |
| Pemeriksaan kelengkapan bagian | `local_file_section_progress`, seluruh aggregate Local File | Tercakup |
| Status Ready to Generate | `local_files.status` | Tercakup |
| Preview entitas, tahun, karakteristik, metode, transaksi, pembanding | Query projection dari tabel Local File | Derived; tidak memerlukan tabel duplikat |
| Warning dan keputusan melanjutkan | `review_warnings`, `document_generations.warning_acknowledged_at` | Tercakup |
| Konfirmasi final generate | `document_generations.review_confirmed_at` | Tercakup |
| Validasi format terhadap paket | `plans`, `subscriptions`, `document_generations.include_pdf` | Tercakup |
| Snapshot immutable | `document_snapshots` | Tercakup |
| Template aktif dan versinya | `document_templates` | Tercakup |
| Job, progress, status, idempotency | `document_generations` | Tercakup |
| Retry dan error per percobaan | `document_generation_attempts` | Tercakup |
| Hasil DOCX/PDF | `document_versions`, `files` | Tercakup |
| History nama, tahun, status, versi, waktu | `local_files`, `document_versions` | Tercakup |
| Buka dan download | `document_versions`, `files`, `file_blob_chunks`; konten di-stream melalui API terautentikasi | Tercakup tanpa akses database langsung dari browser |
| Duplikasi dokumen dan sumbernya | `local_files.duplicated_from_local_file_id`, `quota_ledger` | Tercakup |
| Audit aktivitas sensitif | `audit_logs` | Tercakup |

### 13.3 Aktivitas yang Tidak Memerlukan Tabel Terpisah

Tidak setiap kotak pada business flow harus menjadi tabel. Aktivitas berikut merupakan proses atau data turunan:

- Validasi field dan keputusan “valid/tidak” dijalankan service; error aktif dapat disimpan pada `local_file_section_progress.validation_errors`.
- Preview ringkasan dibentuk melalui projection dari sumber data, sehingga tidak dibuat tabel preview yang dapat menjadi tidak sinkron.
- Konten file dibaca dengan query terpisah berdasarkan urutan `chunk_index` dan di-stream oleh API; query daftar dokumen tidak boleh mengambil `file_blob_chunks`.
- Pilihan upgrade ketika kuota habis berasal dari `plans`, `subscriptions`, add-on, dan `quota_ledger`.
- Render tabel Word dilakukan dari `document_snapshots`, bukan query per placeholder.
- Status pada UI berasal dari status Local File atau generation dan tidak membutuhkan tabel UI tersendiri.

## 14. Keputusan yang Masih Perlu Divalidasi

| Keputusan | Status |
| --- | --- |
| Versi PostgreSQL production | Pending infrastructure decision |
| Implementasi Row Level Security | Wajib proof of concept dengan Prisma transaction context |
| Kebijakan partisi `audit_logs` dan event | Diterapkan setelah volume terukur |
| Retensi billing dan audit legal | Pending legal validation |
| Formula upgrade, prorata, dan refund | Pending business validation |
| Mata uang selain IDR | Pending payment-provider validation |
| Selisih engine: dokumen PostgreSQL vs kode Prisma MySQL | Terbuka; tidak diubah oleh pekerjaan autentikasi |
| Skema `registration_sessions`, `policy_consents`, `personal_workspaces` | Diusulkan; ditunda ke follow-up backend |
| Kebijakan sesi dan entitlement untuk akun reguler yang belum terverifikasi (V2) | Ditunda ke follow-up backend; pengingat verifikasi dalam aplikasi juga ditunda |
| URL dan versi Ketentuan Layanan / Kebijakan Privasi | Menunggu input legal |
| Model tenant untuk dokumen dan penagihan pribadi | Cakupan masa depan terpisah |

## Data workspace AI Version B

| Tabel | Fungsi |
| --- | --- |
| `ai_workspace_threads` | Percakapan pribadi dengan organisasi, Local File, dan pengguna pemilik |
| `ai_workspace_messages` | Pesan pengguna atau AI, cakupan, hubungan balasan, serta status pemrosesan |
| `ai_workspace_sources` | Sumber per thread dengan file, ekstraksi aktif, cakupan parsing, jenis dokumen, confidence, dan status indeks |
| `ai_workspace_section_extractions` | Status ekstraksi per sumber, versi ekstraksi, bagian, dan versi skema. Catat jendela sukses atau parsial untuk retry idempoten. |
| `ai_workspace_source_chunks` | Potongan ekstraksi per sumber dan versi, locator terenkripsi, serta hasil indeks pencarian teks PostgreSQL |
| `ai_workspace_proposal_items` | Item per pesan AI dengan lokasi target, versi dasar bagian, alternatif nilai, status verifikasi dan status penerapan |
| `ai_workspace_proposal_sources` | Bukti item dengan ID chunk, kutipan terenkripsi, dan locator yang telah diverifikasi |
| `ai_workspace_applied_changes` | Provenance per item, versi bagian hasilnya, serta rujukan terenkripsi yang mendukung nilai terpilih. Nilai yang disunting pengguna hanya mencantumkan sumber jika dukungannya dapat diverifikasi. |

Relasi di [ERD](./ERD.dbml) mengikuti thread → pesan/sumber → usulan → perubahan yang diterapkan. Backend dan constraint rancangan memastikan pesan, sumber dan bagian berada pada thread atau Local File dan tenant yang sama. `local_file_section_progress.version` digunakan bersama oleh edit manual dan apply. Versi awal dapat dibaca pada setiap bagian, termasuk bagian yang belum terisi. Apply menaikkan versi setiap bagian yang berubah sekali per batch dan mencatat perubahan di transaksi yang sama. Unique per item menjaga satu penerapan; retry batch mengikuti `idempotency_keys`.

Lampiran chat memakai purpose privat AI pada `files`. Cek akses berdasar thread dan pemilik, termasuk pada unduhan, preview, ekstraksi serta provenance. Penanda pada data yang telah diterapkan tidak membuka akses ke isi, nama, ID, atau tautan sumber privat. Catatan penerapan tetap mengikuti retensi yang disepakati. Saat sumber dihapus sesuai retensi, bersihkan locator dan referensi yang tunduk pada penghapusan sambil mempertahankan isi form dan penanda umum. `ai_generations` tetap dipakai oleh diagram proses bisnis. Lihat [arsitektur Version B](../05-Architecture/AI-Processing-Architecture.md#arsitektur-workspace-ai-version-b).

FastAPI mengembalikan potongan hasil parsing lewat kontrak privat. Worker NestJS memvalidasi dan mengindeks potongan secara idempoten memakai kunci sumber, ekstraksi, dan nomor urut. Publikasikan status READY hanya setelah semua potongan ekstraksi tersimpan. Indeks GIN untuk search_vector didefinisikan pada rancangan migrasi SQL. Token indeks memuat turunan teks sensitif dan mendapat pembatasan tenant, izin sumber, enkripsi penyimpanan, serta retensi yang sama. Cari hanya potongan dari ekstraksi aktif dan sumber READY yang masih dapat diakses. Sumber berubah menjadi STALE saat perlu indeks ulang. Sumber terhapus, kedaluwarsa atau dicabut keluar dari hasil pencarian segera. Field form tetap dibaca dari draft tersimpan terbaru.

Pencarian teks memakai sumber READY untuk chat. Ekstraksi autofill membaca semua chunk dari versi aktif dalam urutan sumber, dengan status per bagian QUEUED, PROCESSING, READY, PARTIAL, FAILED, atau STALE. Sumber yang sebagian halaman gagal dapat memiliki indeks READY untuk potongan yang berhasil, dengan cakupan parsing eksplisit dan status bagian PARTIAL sampai cakupan yang diperlukan lengkap. Klasifikasi berlaku hanya bila classified_extraction_id sama dengan ekstraksi aktif. Worker memastikan chunk, bukti, versi dan bagian berada pada sumber serta tenant yang diizinkan. Persistensikan bukti valid saja dan tandai kandidat yang gagal sebagai UNVERIFIED. Saat sumber atau versinya berubah, hentikan akses terhadap kandidat lama. Hapus bukti dan potongan sesuai retensi sumber.
