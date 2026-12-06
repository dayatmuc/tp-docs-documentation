# API Contract — TP Docs By System

## 1. Tujuan dan Cakupan

Dokumen ini mendefinisikan REST API TP Docs untuk:

- publik dan autentikasi;
- User Induk;
- Karyawan;
- Administrator;
- organisasi dan membership;
- subscription, billing, payment, refund, dan withdrawal;
- Local File, transaksi, FAR, benchmarking, AI, dan document generation;
- webhook dan internal service.

Prefix MVP:

```text
/api
```

URL versioning belum digunakan. Breaking change memerlukan strategi versioning tersendiri.

## 2. Prinsip Kontrak

1. Browser hanya memanggil NestJS.
2. Frontend tidak memanggil database, payment provider, Resend, FastAPI privat, atau provider AI eksternal secara langsung.
3. Backend tidak mempercayai `organizationId`, role, harga, status, atau ownership dari frontend tanpa validasi.
4. Semua mutation sensitif menggunakan audit log.
5. Payment, refund, document generation, dan webhook menggunakan idempotency.
6. File privat diunggah dan di-stream melalui NestJS setelah validasi tenant dan hak akses; browser tidak mengakses PostgreSQL langsung.
7. Response tidak memuat password hash, secret, token provider, atau data finansial mentah.
8. Resource tenant lain dikembalikan sebagai `404` atau `403` sesuai kebijakan anti-enumeration.
9. Tanggal menggunakan ISO-8601 UTC.

## 3. Authentication dan Header

### 3.1 Header Umum

| Header | Wajib | Fungsi |
| --- | --- | --- |
| `Authorization: Bearer <token>` | Ya untuk endpoint terlindungi | Access token/session |
| `Content-Type: application/json` | Mutation JSON | Format payload |
| `Idempotency-Key` | Checkout, payment, refund, AI, dan document generation | Mencegah operasi ganda |
| `X-Correlation-Id` | Opsional dari aplikasi pemanggil | Trace request; server membuat jika kosong |
| `If-Match` | Update optimistic | Version/ETag resource |
| `Accept-Language` | Opsional | Locale pesan aman |

Aplikasi pemanggil tidak boleh menggunakan header role atau tenant sebagai sumber otorisasi.

> **Keputusan sesi (AUTH-K5, 6 Desember 2026):** autentikasi browser memakai **cookie sesi same-origin** (Secure, HttpOnly, SameSite eksplisit, perlindungan CSRF/origin pada mutation) dan endpoint sesi kanonis `GET /api/auth/me`. Token sesi tidak disimpan di `localStorage`. Baris `Authorization: Bearer` di atas berlaku untuk pemanggil non-browser bila diputuskan kemudian. **Belum diimplementasikan:** `AuthModule` NestJS masih kosong dan tidak ada handler `/auth/me`; web (`apps/web/src/lib/auth.ts`) sudah memanggil `/api/auth/me`.

### 3.2 Authentication Assurance

- User Induk: MFA wajib — **ditunda** ke roadmap MFA pengguna reguler (AUTH-K3).
- Karyawan: MFA opsional pada versi awal — **ditunda** (AUTH-K3).
- Pengguna individu: tanpa MFA pada milestone ini.
- Administrator: MFA wajib dan re-authentication untuk tindakan berisiko tinggi — **tidak berubah**. Endpoint login reguler tidak boleh menerbitkan assurance Administrator.

## 4. Response Convention

### 4.1 Success

```json
{
  "data": {},
  "meta": {
    "correlationId": "cor_...",
    "timestamp": "2026-11-20T10:00:00Z"
  }
}
```

### 4.2 Collection

```json
{
  "data": [],
  "pagination": {
    "page": 1,
    "pageSize": 25,
    "total": 120,
    "totalPages": 5
  },
  "meta": {
    "correlationId": "cor_..."
  }
}
```

### 4.3 Error

```json
{
  "error": {
    "code": "ASSIGNMENT_ACCESS_DENIED",
    "message": "Anda tidak memiliki akses ke resource ini.",
    "details": [],
    "correlationId": "cor_..."
  }
}
```

Error tidak mengungkap secret, stack trace, query, provider response mentah, atau keberadaan tenant lain.

## 5. Query Convention

| Parameter | Default | Keterangan |
| --- | --- | --- |
| `page` | 1 | Nomor halaman |
| `pageSize` | 25 | Maksimum sesuai kebijakan endpoint |
| `sort` | Endpoint-specific | Field allowlist |
| `order` | `desc` | `asc` atau `desc` |
| `search` | kosong | Pencarian yang telah disanitasi |
| `status` | kosong | Filter enum |
| `from`, `to` | kosong | Rentang tanggal ISO |
| `include` | kosong | Relasi allowlist, bukan arbitrary ORM include |

## 6. Matriks Akses Ringkas

| Kemampuan | User Induk | Karyawan | Administrator |
| --- | --- | --- | --- |
| Profil pribadi | Akun sendiri | Akun sendiri | Akun Administrator sendiri |
| Profil organisasi | Kelola | Baca sesuai kebutuhan dokumen | Metadata operasional; tidak mengubah kepemilikan |
| Anggota organisasi | Kelola | Tidak | Tidak mengundang, menghapus, atau menugaskan anggota |
| Local File | Buatan sendiri, dibagikan Karyawan, atau diambil alih | Buatan sendiri atau ditugaskan aktif; dapat membuat dan generate | Tidak otomatis dapat membaca isi dokumen |
| Langganan dan kuota | Kelola paket dan lihat kuota agregat | Lihat kuota dokumen agregat; tidak mengelola paket | Kelola katalog dan koreksi terotorisasi |
| Pembayaran dan refund | Kelola dan ajukan | Tidak | Proses operasional dengan audit dan approval |
| Enterprise/Custom | Mengajukan dan memutuskan quotation | Tidak | Meninjau, membuat quotation, dan mengaktifkan setelah pembayaran |
| Pengaturan platform | Tidak | Tidak | Sesuai kewenangan Administrator |

Pengguna individu (konteks `personal`, baru): profil pribadi akun sendiri dan status akses ruang kerja pribadi saja. Tidak ada akses ke profil organisasi, anggota, Local File, langganan, pembayaran, atau Enterprise/Custom; endpoint organisasi menolak konteks pribadi.

## 7. Public dan System Endpoints

| Method | Endpoint | Auth | Fungsi |
| --- | --- | --- | --- |
| GET | `/api/health/live` | Tidak | Liveness aplikasi |
| GET | `/api/health/ready` | Internal/monitor | Readiness dependency utama |
| GET | `/api/public/plans` | Tidak | Paket PUBLISHED untuk katalog; Free dan Enterprise/Custom tampil dengan tindakan berbeda, DRAFT/INACTIVE tidak tampil |
| GET | `/api/public/maintenance` | Tidak | Status maintenance publik |
| GET | `/api/public/config` | Tidak | Konfigurasi publik aman |

## 8. Authentication dan Identity

| Method | Endpoint | Auth | Fungsi |
| --- | --- | --- | --- |
| POST | `/api/auth/register` | Tidak | Registrasi User Induk dan perusahaan. **Superseded** oleh registrasi bertahap §8.2; tidak boleh tersisa sebagai jalan pintas yang melewati verifikasi atau aturan ruang kerja |
| POST | `/api/auth/verify-email` | Token | Verifikasi email |
| POST | `/api/auth/resend-verification` | Tidak | Kirim ulang verifikasi |
| POST | `/api/auth/login` | Tidak | Login tahap password |
| POST | `/api/auth/mfa/challenge` | Partial | Verifikasi MFA login |
| POST | `/api/auth/mfa/setup` | Ya | Membuat MFA method |
| POST | `/api/auth/mfa/verify-setup` | Ya | Mengaktifkan MFA |
| POST | `/api/auth/mfa/recovery` | Partial | Login dengan recovery code |
| GET | `/api/auth/mfa/methods` | Ya | Daftar MFA method milik sendiri |
| DELETE | `/api/auth/mfa/methods/{methodId}` | Re-auth | Cabut MFA method |
| POST | `/api/auth/forgot-password` | Tidak | Meminta reset password |
| POST | `/api/auth/reset-password` | Token | Membuat password baru |
| POST | `/api/auth/change-password` | Re-auth | Mengubah password |
| POST | `/api/auth/refresh` | Refresh token | Rotasi session |
| POST | `/api/auth/logout` | Ya | Cabut sesi saat ini |
| POST | `/api/auth/logout-all` | Re-auth | Cabut seluruh sesi sendiri |
| GET | `/api/auth/sessions` | Ya | Daftar sesi sendiri |
| DELETE | `/api/auth/sessions/{sessionId}` | Ya | Cabut sesi tertentu |

Status: seluruh endpoint §8 adalah **kontrak masa depan**; belum ada yang diimplementasikan. Endpoint `/api/auth/mfa/*` tetap berlaku untuk Administrator; penggunaan oleh pengguna reguler ditunda (AUTH-K3). Tidak ada endpoint pemeriksaan keberadaan email.

### 8.1 Login Response

```ts
type LoginResponse =
  | { status: 'MFA_REQUIRED'; challengeId: string; expiresAt: string }
  | { status: 'AUTHENTICATED'; accessToken: string; expiresAt: string; user: SafeUser };
```

Untuk browser, keputusan cookie sesi (§3.1) menggantikan `accessToken` pada body; respons memuat sesi aman dan `nextAction`. `MFA_REQUIRED` hanya berlaku untuk Administrator pada milestone ini.

### 8.2 Onboarding Progresif dan Ruang Kerja (diusulkan, ditunda)

Revisi V2 ([PRD §11.4](../01-Requirements/PRD.md#114-revisi-v2-6-desember-2026)): urutan `email → profile → workspace → success` (invitee `profile → success`), verifikasi email terpisah dari langkah, dan tanpa endpoint status akses pribadi. Semua endpoint di bawah tetap usulan; backend belum dibangun dan selisih engine database (PostgreSQL di dokumen vs Prisma MySQL di kode) tetap terbuka.

Kategori: **Current MVP** = UI memanggil method `AuthApiAdapter` yang dilayani mock adapter frontend; **Deferred** = endpoint di bawah dibangun pada follow-up backend dan dipasang sebagai adapter nyata tanpa mengubah halaman.

| Method adapter (Lane 0) | Endpoint usulan | Auth | Kontrak |
| --- | --- | --- | --- |
| `beginRegistration` | `POST /api/auth/registration-sessions` | Tidak | `{email}` atau `{invitationToken}` → respons diterima yang seragam + cookie sesi registrasi terbatas; tanpa penanda keberadaan akun |
| `getRegistration` | `GET /api/auth/registration-session` | Cookie registrasi | Draft aman dan langkah terjauh yang diizinkan milik sesi sendiri |
| `updateRegistration` | `PATCH /api/auth/registration-session` | Cookie registrasi | Ubah email (membatalkan bukti verifikasi lama dan mengirim tautan baru di latar belakang), nama, atau pilihan ruang kerja; email undangan terkunci |
| `verifyEmail` | `POST /api/auth/verify-email` | Token | Landing mandiri tautan email (V2): menandai email terverifikasi untuk draft yang belum selesai maupun akun yang sudah selesai, tanpa mengulang registrasi; tidak bergantung pada draft di perangkat yang sama. Token hash, 30 menit, sekali pakai, terikat generasi email, anti-replay. Memuat tautan GET tidak boleh mengubah state. *(Revisi pertama: bukti yang membuka langkah profil; superseded.)* |
| `resendVerification` | `POST /api/auth/resend-verification` | Cookie registrasi atau sesi | Respons seragam; cooldown 60 detik; tidak memblokir alur |
| `saveProfile` | `PUT /api/auth/registration-session/profile` | Cookie registrasi (V2: tanpa syarat verifikasi; invitee memakai bukti undangan) | Nama, password, konfirmasi, persetujuan dan versi kebijakan; password langsung di-hash, tidak disimpan sebagai draft |
| `completeRegistration` | `POST /api/auth/registration-session/complete` | Cookie registrasi (V2: tanpa syarat verifikasi; `emailVerified` dapat `false` di hasil) | `Idempotency-Key`; satu transaksi; perusahaan → organisasi + membership `OWNER` (nama saja); individu → `personal_workspaces`; undangan → akun tanpa ruang kerja |
| `login` | `POST /api/auth/login` | Tidak | Tahap password; kerja hash setara untuk email tidak dikenal; pesan gagal tunggal |
| `getSession` | `GET /api/auth/me` | Cookie sesi | Sesi aman: user, konteks, `nextAction`, status onboarding |
| `requestPasswordReset` | `POST /api/auth/forgot-password` | Tidak | Respons seragam; cooldown |
| `validatePasswordReset` | `POST /api/auth/reset-password/validate` | Token | Menukar token dengan kapabilitas reset terbatas tanpa detail identitas selain petunjuk email tersamar |
| `resetPassword` | `POST /api/auth/reset-password` | Kapabilitas reset | Konsumsi atomik, ganti hash, cabut sesi, notifikasi; tanpa login otomatis |
| `resolveInvitation` | `GET /api/invitations/{token}` | Tidak | Ringkasan aman (organisasi, pengundang, email tersamar, peran Karyawan, expiry); tanpa penanda keberadaan akun |
| `acceptInvitation` | `POST /api/invitations/{token}/accept` | Cookie sesi | Email akun harus cocok dengan email undangan (undangan valid menjadi bukti alamat untuk akun baru, V2); pemeriksaan kursi, paket, satu organisasi aktif; membership atomik dan idempoten |
| `rejectInvitation` | `POST /api/invitations/{token}/reject` | Cookie sesi | Status `Rejected` tanpa membership |
| ~~`getPersonalAccessStatus`~~ | ~~`GET /api/workspaces/personal/access-status`~~ | — | **Superseded oleh AUTH-V2-3**: method dihapus dari kontrak V2; pengguna individu diarahkan ke `/dashboard` dan kemampuan pribadi tetap `false` melalui sesi |
| — | `POST /api/auth/context` | Cookie sesi | Memilih ruang kerja pribadi milik sendiri atau membership aktif; tidak pernah mempercayai klaim konteks dari klien |

### 8.3 Pemetaan Hasil

Format respons auth dan galat final ditetapkan bersama follow-up backend. Saat ini ada selisih yang tetap terbuka: dokumen ini menetapkan respons ber-envelope (`data`/`error`) dan `/api/me`, sedangkan `apps/web/src/lib/api.ts` dan filter exception API memakai JSON langsung serta web memanggil `/api/auth/me`. `GET /api/auth/me` adalah tampilan sesi; `GET /api/me` (§9) tetap profil pengguna.

| `AuthResult.status` frontend | HTTP usulan | Kode galat usulan |
| --- | --- | --- |
| `success` | 200 / 201 / 202 | — |
| `validation` | 422 | `VALIDATION_FAILED` |
| `failure` | 500 / 502 / 503 | — |
| `throttled` (`retryAfterSeconds`) | 429 + `Retry-After` | `AUTH_RATE_LIMITED` |
| `expired` | 410 | `AUTH_TOKEN_EXPIRED`, `INVITATION_EXPIRED` |
| `invalid` (`token`/`credentials`/`cancelled`/`state`) | 400 / 401 / 409 | `AUTH_TOKEN_INVALID`, `AUTH_INVALID_CREDENTIALS`, `INVITATION_CANCELLED`, `AUTH_STATE_CONFLICT` |
| `used` | 409 / 410 | `AUTH_TOKEN_USED`, `INVITATION_USED` |
| `emailMismatch` | 403 | `INVITATION_EMAIL_MISMATCH` |
| `accessDenied` (`authenticationRequired`/`verificationRequired`/`seatLimit`/`planInactive`/`alreadyMember`/`forbidden`; sejak V2 `verificationRequired` hanya untuk entitlement terlindungi yang ditetapkan backend, **bukan** gerbang universal registrasi atau login) | 401 / 403 / 409 | `AUTH_REQUIRED`, `AUTH_EMAIL_NOT_VERIFIED`, `SEAT_LIMIT_REACHED`, `PLAN_INACTIVE`, `MEMBERSHIP_ALREADY_ACTIVE`, `TENANT_ACCESS_DENIED` |

## 9. Profil Pengguna

| Method | Endpoint | Auth | Fungsi |
| --- | --- | --- | --- |
| GET | `/api/me` | Ya | Profil dan role efektif |
| PATCH | `/api/me` | Ya | Update nama, telepon, jabatan, locale |
| POST | `/api/me/email-change` | Re-auth | Memulai perubahan email |
| POST | `/api/me/email-change/verify` | Token | Verifikasi email baru |
| POST | `/api/me/avatar` | Ya | Upload avatar melalui NestJS dan validasi file |
| DELETE | `/api/me/avatar` | Ya | Hapus avatar |
| GET | `/api/me/notifications` | Ya | Notifikasi sendiri |
| PATCH | `/api/me/notifications/{notificationId}/read` | Ya | Tandai dibaca |
| POST | `/api/me/notifications/read-all` | Ya | Tandai semua dibaca |
| GET | `/api/me/audit-events` | Ya | Aktivitas akun sendiri yang diizinkan |
| POST | `/api/me/export` | Re-auth | Meminta ekspor data pribadi |
| POST | `/api/me/delete-request` | Re-auth | Meminta penghapusan akun sesuai aturan |

## 10. Organization dan Membership

| Method | Endpoint | Auth | Fungsi |
| --- | --- | --- | --- |
| GET | `/api/organizations` | Ya | Organisasi yang dapat diakses |
| GET | `/api/organizations/{organizationId}` | Member | Detail organisasi |
| PATCH | `/api/organizations/{organizationId}` | Owner | Update profil dasar |
| GET | `/api/organizations/{organizationId}/profile` | Member | Profil lengkap |
| PUT | `/api/organizations/{organizationId}/profile` | Owner | Simpan profil |
| GET | `/api/organizations/{organizationId}/members` | Owner | Daftar anggota |
| GET | `/api/organizations/{organizationId}/members/{membershipId}` | Owner | Detail membership |
| DELETE | `/api/organizations/{organizationId}/members/{membershipId}` | Owner | Hapus Karyawan |
| GET | `/api/organizations/{organizationId}/invitations` | Owner | Undangan tertunda |
| POST | `/api/organizations/{organizationId}/invitations` | Owner | Kirim undangan Karyawan |
| POST | `/api/organizations/{organizationId}/invitations/{invitationId}/resend` | Owner | Kirim ulang |
| DELETE | `/api/organizations/{organizationId}/invitations/{invitationId}` | Owner | Batalkan undangan |
| GET | `/api/invitations/{token}` | Tidak | Validasi metadata undangan aman |
| POST | `/api/invitations/{token}/accept` | Ya | Terima undangan |
| POST | `/api/invitations/{token}/reject` | Ya | Tolak undangan |
| GET | `/api/organizations/{organizationId}/seats` | Owner | Kursi terpakai/tersedia |
| GET | `/api/organizations/{organizationId}/document-assignments` | Owner | Semua penugasan |
| POST | `/api/organizations/{organizationId}/document-assignments` | Owner | Tugaskan dokumen |
| DELETE | `/api/organizations/{organizationId}/document-assignments/{assignmentId}` | Owner | Cabut penugasan |

Penugasan oleh User Induk berlaku pada Local File buatannya. Karyawan dengan penugasan aktif dapat membaca, mengubah, dan men-generate dokumen tersebut. Dokumen buatan Karyawan dimulai privat; hanya pembuat dapat memberi atau mencabut akses lihat/ubah User Induk selama membership aktif. User Induk tidak dapat menugaskan dokumen buatan Karyawan kepada anggota lain. Ketika membership pembuat dicabut, sistem mengalihkan akses kepada User Induk dengan audit. Pemeriksaan akses ini berlaku untuk metadata, isi, versi, preview, unduhan, dan daftar; kuota organisasi hanya menampilkan agregat tanpa metadata dokumen privat.

## 11. Plans, Subscription, Quota, dan Billing

### Diskon Event Opsional

| Method | Endpoint | Auth | Fungsi |
| --- | --- | --- | --- |
| GET | /api/discounts/active | Pengguna | Estimasi harga normal atau promo untuk produk |
| GET | /api/admin/discount-campaigns | Admin | Daftar dan penggunaan event |
| POST | /api/admin/discount-campaigns | Admin | Buat draft |
| PATCH | /api/admin/discount-campaigns/{campaignId} | Admin | Ubah draft dan target |
| POST | /api/admin/discount-campaigns/{campaignId}/activate | Admin + re-auth | Aktifkan |
| POST | /api/admin/discount-campaigns/{campaignId}/deactivate | Admin + re-auth | Nonaktifkan |

Checkout dan quotation memakai endpoint yang ada. Backend mengembalikan originalAmountMinor, discountAmountMinor bila ada, totalAmountMinor, currency, dan discountCampaignId opsional. Nominal browser diabaikan. Xendit menerima total snapshot; retry memakai snapshot sama; refund memakai nilai dibayar.


### 11.1 Plans dan Subscription

| Method | Endpoint | Auth | Fungsi |
| --- | --- | --- | --- |
| GET | `/api/plans` | Ya | Paket PUBLISHED; hanya paket reguler berbayar non-custom dapat checkout mandiri |
| GET | `/api/plans/{planCode}` | Ya | Detail paket berdasarkan kode teks unik dinamis |
| GET | `/api/organizations/{organizationId}/subscription` | Owner | Paket dan masa aktif |
| POST | `/api/organizations/{organizationId}/subscription/checkout` | Owner | Validasi paket PUBLISHED non-custom, harga berlaku, kuota dan fitur; bekukan harga lalu buat checkout Xendit |
| POST | `/api/organizations/{organizationId}/subscription/upgrade` | Owner | Upgrade paket |
| POST | `/api/organizations/{organizationId}/subscription/cancel` | Owner | Batalkan renewal sesuai kebijakan |
| GET | `/api/organizations/{organizationId}/quotas` | Owner/Member aktif | Kuota dokumen agregat untuk keduanya; rincian kursi dan billing hanya Owner |
| GET | `/api/organizations/{organizationId}/quota-ledger` | Owner | Histori perubahan kuota; entri dokumen privat hanya menampilkan pemakaian agregat tanpa ID atau metadata dokumen |
| POST | `/api/organizations/{organizationId}/addons/documents/checkout` | Owner | Beli dokumen tambahan |
| POST | `/api/organizations/{organizationId}/addons/seats/checkout` | Owner | Beli kursi tambahan |
| GET | `/api/organizations/{organizationId}/addons` | Owner | Daftar add-on |

### 11.2 Payment dan Refund

| Method | Endpoint | Auth | Fungsi |
| --- | --- | --- | --- |
| GET | `/api/organizations/{organizationId}/payments` | Owner | Riwayat pembayaran organisasi |
| GET | `/api/organizations/{organizationId}/payments/{paymentId}` | Owner/payer | Detail payment aman |
| GET | `/api/organizations/{organizationId}/payments/{paymentId}/sessions` | Owner/payer | Histori hosted checkout session dan expiry |
| POST | `/api/organizations/{organizationId}/payments/{paymentId}/retry` | Owner/payer | Buat attempt baru bila diizinkan |
| GET | `/api/organizations/{organizationId}/refunds` | Owner/payer | Daftar refund |
| POST | `/api/organizations/{organizationId}/refunds` | Owner/payer | Ajukan refund |
| GET | `/api/organizations/{organizationId}/refunds/{refundId}` | Owner/payer | Status refund |
| POST | `/api/organizations/{organizationId}/refunds/{refundId}/evidence` | Owner/payer | Upload bukti melalui NestJS setelah validasi refund dan file |
| DELETE | `/api/organizations/{organizationId}/refunds/{refundId}` | Requester | Batalkan sebelum review bila diizinkan |

### 11.2.1 Hosted Checkout Response

```ts
type HostedCheckoutResponse = {
  paymentId: string;
  sessionId: string;
  status: 'PENDING';
  paymentUrl: string;
  expiresAt: string;
};
```

`paymentUrl` hanya URL checkout hosted. Return ke halaman sukses tidak mengubah status menjadi `PAID`; frontend melakukan polling detail payment sampai verified webhook atau rekonsiliasi memperbarui status.

### 11.3 Enterprise/Custom

| Method | Endpoint | Auth | Fungsi |
| --- | --- | --- | --- |
| POST | `/api/organizations/{organizationId}/custom-plan-requests` | Owner | Ajukan Enterprise/Custom |
| GET | `/api/organizations/{organizationId}/custom-plan-requests` | Owner | Daftar pengajuan |
| GET | `/api/organizations/{organizationId}/custom-plan-requests/{requestId}` | Owner | Detail/status |
| PATCH | `/api/organizations/{organizationId}/custom-plan-requests/{requestId}` | Owner | Perbaiki saat revision requested |
| POST | `/api/organizations/{organizationId}/custom-plan-requests/{requestId}/resubmit` | Owner | Kirim ulang |
| POST | `/api/organizations/{organizationId}/custom-plan-requests/{requestId}/accept-quotation` | Owner | Terima quotation |
| POST | `/api/organizations/{organizationId}/custom-plan-requests/{requestId}/reject-quotation` | Owner | Tolak quotation |
| POST | `/api/organizations/{organizationId}/custom-plan-requests/{requestId}/payments` | Owner | Bayar quotation |

## 12. File Management

| Method | Endpoint | Auth | Fungsi |
| --- | --- | --- | --- |
| POST | `/api/files` | Ya | Upload `multipart/form-data`, maksimum 50 MB |
| GET | `/api/files/{fileId}` | Resource permission | Metadata dan scan status |
| GET | `/api/files/{fileId}/content` | Resource permission | Stream konten; mendukung HTTP Range dan `206` untuk PDF |
| DELETE | `/api/files/{fileId}` | Resource owner | Hapus logical sesuai aturan |
| GET | `/api/files/{fileId}/processing-status` | Resource permission | Scan/extraction status |

Upload memakai field file serta metadata `purpose`, organization context, dan target resource. Backend mengautentikasi pengguna, memvalidasi role, tenant, assignment Local File jika berlaku, MIME, ekstensi, ukuran maksimal 50 MB, checksum, dan malware scan, lalu menyimpan konten sebagai chunk `bytea` 1 MiB di PostgreSQL tanpa memuat seluruh file ke memori. File baru berstatus lengkap setelah seluruh chunk dan checksum tervalidasi. Preview dan download melalui NestJS mengulang pemeriksaan akses pada setiap request; akses file dicatat pada audit log. Respons konten mengirim `Content-Type`, `Content-Length`, `Content-Disposition`, dan checksum sebagai `ETag`.

## 13. Local File Core

| Method | Endpoint | Auth | Fungsi |
| --- | --- | --- | --- |
| GET | `/api/organizations/{organizationId}/local-files` | Member | Daftar sesuai permission |
| POST | `/api/organizations/{organizationId}/local-files` | Owner/Member aktif | Buat Local File dan pakai kuota organisasi setelah transaksi berhasil; buatan Karyawan dimulai privat |
| GET | `/api/local-files/{localFileId}` | Resource access | Detail dan progress sesuai pembuat, penugasan, berbagi, atau pengambilalihan |
| PATCH | `/api/local-files/{localFileId}` | Resource write | Update metadata |
| DELETE | `/api/local-files/{localFileId}` | Resource owner | Hapus sesuai retensi |
| POST | `/api/local-files/{localFileId}/duplicate` | Resource owner | Duplikasi sebagai Local File baru dengan kuota dan akses awal sesuai pembuat baru |
| GET | `/api/local-files/{localFileId}/owner-sharing` | Creator/Shared owner | Status berbagi dengan User Induk |
| PUT | `/api/local-files/{localFileId}/owner-sharing` | Employee creator aktif | Beri atau cabut akses lihat/ubah User Induk; perubahan diaudit dan langsung berlaku |
| GET | `/api/local-files/{localFileId}/sections` | Assigned | Progress section |
| GET | `/api/local-files/{localFileId}/collaborators` | Resource access | Pembuat, penerima berbagi, dan Karyawan dengan penugasan aktif pada dokumen |
| PATCH | `/api/local-files/{localFileId}/sections/{sectionCode}` | Assigned | Update status section |
| POST | `/api/local-files/{localFileId}/validate` | Assigned | Validasi kelengkapan |
| GET | `/api/local-files/{localFileId}/history` | Assigned | Histori perubahan |
| GET | `/api/local-files/{localFileId}/audit-events` | Resource owner | Audit dokumen sesuai akses pembuat atau pengambilalihan |

Respons detail dan daftar bagian memuat status tiap bagian, `updatedBy`, `updatedAt`, dan versi/ETag bagian. Bagian 01–10 dapat dibaca dan disimpan dalam urutan bebas oleh pembuat, penerima berbagi, atau Karyawan dengan penugasan aktif. Setiap mutation mengirim `If-Match` dari versi bagian terakhir; versi lama menghasilkan `409` tanpa menimpa perubahan baru. Bagian 11 dapat dibaca kapan saja; validasi kelengkapan hanya mengunci tindakan generate.

Endpoint data bagian pada seksi berikutnya mengembalikan ETag bagian yang sama pada respons baca dan respons simpan. Dengan demikian, formulir yang dibuka oleh dua pengguna dapat membandingkan versi saat menyimpan tanpa bergantung pada versi seluruh Local File.

## 14. Profil Perusahaan, Kepemilikan, dan Bisnis

| Method | Endpoint | Auth | Fungsi |
| --- | --- | --- | --- |
| GET | `/api/local-files/{id}/company-profile` | Assigned | Profil perusahaan |
| PUT | `/api/local-files/{id}/company-profile` | Assigned | Profil perusahaan |
| GET | `/api/local-files/{id}/shareholders` | Assigned | Daftar pemegang saham |
| POST | `/api/local-files/{id}/shareholders` | Assigned | Tambah pemegang saham |
| PATCH | `/api/local-files/{id}/shareholders/{shareholderId}` | Assigned | Ubah pemegang saham |
| DELETE | `/api/local-files/{id}/shareholders/{shareholderId}` | Assigned | Hapus pemegang saham |
| GET | `/api/local-files/{id}/management` | Assigned | Daftar komisaris dan direksi |
| POST | `/api/local-files/{id}/management` | Assigned | Tambah komisaris atau direksi |
| PATCH | `/api/local-files/{id}/management/{managementId}` | Assigned | Ubah data pengurus |
| DELETE | `/api/local-files/{id}/management/{managementId}` | Assigned | Hapus data pengurus |
| GET | `/api/local-files/{id}/business-profile` | Assigned | Uraian bisnis dan strategi |
| PUT | `/api/local-files/{id}/business-profile` | Assigned | Uraian bisnis dan strategi |
| GET | `/api/local-files/{id}/business-process-steps` | Assigned | Langkah proses |
| POST | `/api/local-files/{id}/business-process-steps` | Assigned | Langkah proses |
| PATCH | `/api/local-files/{id}/business-process-steps/{stepId}` | Assigned | Ubah langkah proses bisnis |
| DELETE | `/api/local-files/{id}/business-process-steps/{stepId}` | Assigned | Hapus langkah proses bisnis |
| POST | `/api/local-files/{id}/business-process-steps/reorder` | Assigned | Ubah urutan |
| GET | `/api/local-files/{id}/financial-summary` | Assigned | Ringkasan keuangan |
| PUT | `/api/local-files/{id}/financial-summary` | Assigned | Ringkasan keuangan |
| GET | `/api/local-files/{id}/affiliates` | Assigned | Pihak afiliasi |
| POST | `/api/local-files/{id}/affiliates` | Assigned | Pihak afiliasi |
| PATCH | `/api/local-files/{id}/affiliates/{affiliateId}` | Assigned | Ubah pihak afiliasi |
| DELETE | `/api/local-files/{id}/affiliates/{affiliateId}` | Assigned | Hapus pihak afiliasi |
| GET | `/api/local-files/{id}/competitors` | Assigned | Pesaing utama |
| POST | `/api/local-files/{id}/competitors` | Assigned | Pesaing utama |
| PATCH | `/api/local-files/{id}/competitors/{competitorId}` | Assigned | Ubah pesaing utama |
| DELETE | `/api/local-files/{id}/competitors/{competitorId}` | Assigned | Hapus pesaing utama |
| GET | `/api/local-files/{id}/industry-overview` | Assigned | Gambaran industri |
| PUT | `/api/local-files/{id}/industry-overview` | Assigned | Gambaran industri |
| POST | `/api/local-files/{id}/industry-overview/files` | Assigned | Kaitkan file Word/PDF |
| DELETE | `/api/local-files/{id}/industry-overview/files/{fileId}` | Assigned | Lepas file |
| GET | `/api/local-files/{id}/non-financial-events` | Assigned | Kejadian nonkeuangan |
| POST | `/api/local-files/{id}/non-financial-events` | Assigned | Kejadian nonkeuangan |
| PATCH | `/api/local-files/{id}/non-financial-events/{eventId}` | Assigned | Ubah kejadian nonkeuangan |
| DELETE | `/api/local-files/{id}/non-financial-events/{eventId}` | Assigned | Hapus kejadian nonkeuangan |

## 15. Transaksi dan Import

| Method | Endpoint | Auth | Fungsi |
| --- | --- | --- | --- |
| GET | `/api/local-files/{id}/transaction-template` | Assigned | Download template |
| GET | `/api/local-files/{id}/transaction-tsv-template` | Assigned | Format TSV |
| POST | `/api/local-files/{id}/transaction-imports` | Assigned | Mulai import Excel/TSV |
| GET | `/api/local-files/{id}/transaction-imports/{importId}` | Assigned | Status import |
| GET | `/api/local-files/{id}/transaction-imports/{importId}/errors` | Assigned | Error baris |
| POST | `/api/local-files/{id}/transaction-imports/{importId}/commit` | Assigned | Commit hasil valid |
| DELETE | `/api/local-files/{id}/transaction-imports/{importId}` | Assigned | Batalkan import |
| GET | `/api/local-files/{id}/affiliate-transactions` | Assigned | Daftar transaksi afiliasi |
| POST | `/api/local-files/{id}/affiliate-transactions` | Assigned | Tambah transaksi afiliasi |
| PATCH | `/api/local-files/{id}/affiliate-transactions/{transactionId}` | Assigned | Ubah transaksi afiliasi |
| DELETE | `/api/local-files/{id}/affiliate-transactions/{transactionId}` | Assigned | Hapus transaksi afiliasi |
| GET | `/api/local-files/{id}/independent-transactions` | Assigned | Daftar transaksi independen |
| POST | `/api/local-files/{id}/independent-transactions` | Assigned | Tambah transaksi independen |
| PATCH | `/api/local-files/{id}/independent-transactions/{transactionId}` | Assigned | Ubah transaksi independen |
| DELETE | `/api/local-files/{id}/independent-transactions/{transactionId}` | Assigned | Hapus transaksi independen |
| GET | `/api/local-files/{id}/transaction-summary` | Assigned | Summary auto-generated |
| POST | `/api/local-files/{id}/transaction-summary/recalculate` | Assigned | Hitung ulang |

## 16. FAR dan Metode TP

| Method | Endpoint | Auth | Fungsi |
| --- | --- | --- | --- |
| GET | `/api/local-files/{id}/far-analysis` | Assigned | Root FAR |
| PUT | `/api/local-files/{id}/far-analysis` | Assigned | Root FAR |
| GET | `/api/local-files/{id}/far/functions` | Assigned | Fungsi |
| POST | `/api/local-files/{id}/far/functions` | Assigned | Fungsi |
| PATCH | `/api/local-files/{id}/far/functions/{functionId}` | Assigned | Ubah fungsi yang dilakukan |
| DELETE | `/api/local-files/{id}/far/functions/{functionId}` | Assigned | Hapus fungsi yang dilakukan |
| GET | `/api/local-files/{id}/far/assets` | Assigned | Aset |
| POST | `/api/local-files/{id}/far/assets` | Assigned | Aset |
| PATCH | `/api/local-files/{id}/far/assets/{assetId}` | Assigned | Ubah struktur dan nilai aset |
| DELETE | `/api/local-files/{id}/far/assets/{assetId}` | Assigned | Hapus data aset |
| GET | `/api/local-files/{id}/far/risks` | Assigned | Risiko |
| POST | `/api/local-files/{id}/far/risks` | Assigned | Risiko |
| PATCH | `/api/local-files/{id}/far/risks/{riskId}` | Assigned | Ubah risiko yang ditanggung |
| DELETE | `/api/local-files/{id}/far/risks/{riskId}` | Assigned | Hapus risiko yang ditanggung |
| GET | `/api/local-files/{id}/tp-method-selection` | Assigned | Metode terpilih, tested party, PLI, alasan |
| PUT | `/api/local-files/{id}/tp-method-selection` | Assigned | Metode terpilih, tested party, PLI, alasan |
| GET | `/api/local-files/{id}/tp-method-evaluations` | Assigned | Evaluasi metode |
| POST | `/api/local-files/{id}/tp-method-evaluations` | Assigned | Evaluasi metode |
| PATCH | `/api/local-files/{id}/tp-method-evaluations/{evaluationId}` | Assigned | Ubah evaluasi metode TP |
| DELETE | `/api/local-files/{id}/tp-method-evaluations/{evaluationId}` | Assigned | Hapus evaluasi metode TP |

## 17. Benchmarking dan Pustaka Pembanding

| Method | Endpoint | Auth | Fungsi |
| --- | --- | --- | --- |
| GET | `/api/local-files/{id}/benchmarking` | Assigned | Root benchmarking |
| PUT | `/api/local-files/{id}/benchmarking` | Assigned | Root benchmarking |
| POST | `/api/local-files/{id}/benchmarking/files` | Assigned | Upload/tautkan PDF |
| GET | `/api/local-files/{id}/benchmark-search-steps` | Assigned | Langkah pencarian |
| POST | `/api/local-files/{id}/benchmark-search-steps` | Assigned | Langkah pencarian |
| PATCH | `/api/local-files/{id}/benchmark-search-steps/{stepId}` | Assigned | Ubah langkah pencarian pembanding |
| DELETE | `/api/local-files/{id}/benchmark-search-steps/{stepId}` | Assigned | Hapus langkah pencarian pembanding |
| GET | `/api/local-files/{id}/benchmark-search-results` | Assigned | Hasil perusahaan |
| POST | `/api/local-files/{id}/benchmark-search-results` | Assigned | Hasil perusahaan |
| PATCH | `/api/local-files/{id}/benchmark-search-results/{resultId}` | Assigned | Ubah hasil perusahaan pembanding |
| DELETE | `/api/local-files/{id}/benchmark-search-results/{resultId}` | Assigned | Hapus hasil perusahaan pembanding |
| GET | `/api/local-files/{id}/pli-selection` | Assigned | Pilih satu PLI |
| PUT | `/api/local-files/{id}/pli-selection` | Assigned | Pilih satu PLI |
| GET | `/api/local-files/{id}/comparables` | Assigned | Pembanding final |
| POST | `/api/local-files/{id}/comparables` | Assigned | Pembanding final |
| PATCH | `/api/local-files/{id}/comparables/{comparableId}` | Assigned | Ubah pembanding final |
| DELETE | `/api/local-files/{id}/comparables/{comparableId}` | Assigned | Hapus pembanding final |
| GET | `/api/local-files/{id}/interquartile-range` | Assigned | Min/Q1/median/Q2/Q3/max |
| POST | `/api/local-files/{id}/interquartile-range/recalculate` | Assigned | Hitung ulang |
| GET | `/api/organizations/{organizationId}/comparison-library` | Member | Pustaka read-only |
| POST | `/api/organizations/{organizationId}/comparison-library/{comparableId}/create-local-file` | Owner | Buat dokumen baru |

## 18. AI Business Process Generation

| Method | Endpoint | Auth | Fungsi |
| --- | --- | --- | --- |
| POST | `/api/local-files/{localFileId}/ai/business-process` | Assigned | Membuat generation |
| GET | `/api/ai-generations/{generationId}` | Tenant owner | Polling status/result |
| POST | `/api/ai-generations/{generationId}/accept` | Assigned | Terima hasil ke draft |
| POST | `/api/ai-generations/{generationId}/expire` | Assigned/System | Tandai tidak digunakan |
| GET | `/api/local-files/{localFileId}/ai-generations` | Assigned | Histori generation |

### 18.1 Create AI Generation

```ts
type CreateBusinessProcessGenerationRequest = {
  description: string;
  processSteps?: Array<{
    id: string;
    sequence: number;
    activity: string;
    actorOrDepartment?: string;
    description?: string;
  }>;
};
```

Response `202 Accepted` mengembalikan `generationId`, `status: QUEUED`, dan polling URL.

## 19. Review, Validation, dan Document Generation

| Method | Endpoint | Auth | Fungsi |
| --- | --- | --- | --- |
| GET | `/api/local-files/{id}/review-summary` | Assigned | Preview ringkasan |
| GET | `/api/local-files/{id}/warnings` | Assigned | Warning rentang/data |
| POST | `/api/local-files/{id}/warnings/recalculate` | Assigned | Hitung ulang |
| POST | `/api/local-files/{id}/generations` | Resource write | Buat job DOCX/PDF setelah validasi final; Karyawan pembuat/ditugaskan dapat menjalankan |
| GET | `/api/document-generations/{generationId}` | Resource access | Status generation |
| GET | `/api/local-files/{id}/document-versions` | Resource access | Histori version |
| GET | `/api/local-files/{id}/document-versions/compare?fromVersionId={a}&toVersionId={b}` | Resource access | Diff baca saja dari dua snapshot hasil generate milik Local File yang sama; ringkasan bagian berubah dan nilai sebelum/sesudah |
| GET | `/api/document-versions/{versionId}` | Resource permission | Metadata version |
| GET | `/api/document-versions/{versionId}/download?format=docx\|pdf` | Resource permission | Stream DOCX/PDF setelah validasi paket dan akses |
| POST | `/api/document-versions/{versionId}/clone` | Resource access + kuota | Clone sebagai dokumen baru dengan privasi awal sesuai pembuat baru |

Respons perbandingan memuat `fromVersionId`, `toVersionId`, `changedSections`, serta daftar perubahan per bagian (`path`, `before`, `after`, `changeType`). Nilai sensitif hanya dikirim kepada pengguna yang berhak membaca kedua versi. `400` untuk dua ID sama atau versi dari Local File berbeda; `404` untuk versi yang tidak ada atau tidak boleh diakses; `422` bila snapshot/schema tidak dapat dibandingkan. Hasil perbandingan tidak disimpan sebagai versi baru dan tidak memodifikasi dokumen. Pagination pada daftar History Versi menggunakan urutan `version_number DESC` dan cursor stabil.

`Resource access` berarti pembuat dengan membership aktif, Karyawan dengan penugasan aktif pada dokumen buatan User Induk, User Induk pada dokumen buatannya atau yang dibagikan Karyawan, serta User Induk penerima pengambilalihan. `Resource write` memiliki cakupan yang sama untuk pengisian dan generate; `Resource owner` berarti pembuat aktif atau User Induk setelah pengambilalihan. Hak berbagi User Induk tidak mencakup tindakan meneruskan penugasan dokumen buatan Karyawan. Backend memeriksa hak ini pada setiap request, termasuk resource file dan versi.

## 20. Administrator — Dashboard dan Operasional

| Method | Endpoint | Auth | Fungsi |
| --- | --- | --- | --- |
| GET | `/api/admin/dashboard` | Admin | Statistik agregat |
| GET | `/api/admin/dashboard/users` | Admin | Statistik pengguna |
| GET | `/api/admin/dashboard/organizations` | Admin | Statistik organisasi |
| GET | `/api/admin/dashboard/subscriptions` | Admin | Distribusi/status paket |
| GET | `/api/admin/dashboard/payments` | Admin | Status dan pendapatan agregat |
| GET | `/api/admin/reports/operational` | Admin | Laporan operasional |
| POST | `/api/admin/reports/operational/export` | Admin + re-auth | Ekspor aman |
| GET | `/api/admin/system/status` | Admin | Status aplikasi/integrasi |
| GET | `/api/admin/integrations` | Admin | Status integration |
| POST | `/api/admin/maintenance/enable` | Admin + re-auth | Aktifkan maintenance |
| POST | `/api/admin/maintenance/disable` | Admin + re-auth | Nonaktifkan |
| GET | `/api/admin/maintenance` | Admin | Status/pemberitahuan |
| PATCH | `/api/admin/settings/upload-policy` | Admin + re-auth | Tipe/ukuran upload |
| GET | `/api/admin/settings/notification-templates/{templateCode}` | Admin | Template notifikasi |
| PATCH | `/api/admin/settings/notification-templates/{templateCode}` | Admin | Template notifikasi |
| GET | `/api/admin/settings/history` | Admin | Histori perubahan |

## 21. Administrator — Plans, Billing, dan Accounts

| Method | Endpoint | Auth | Fungsi |
| --- | --- | --- | --- |
| GET | `/api/admin/plans` | Admin | Daftar paket |
| POST | `/api/admin/plans` | Admin | Buat paket DRAFT dengan kode dan nama unik, fitur, kuota, serta harga awal |
| GET | `/api/admin/plans/{planId}` | Admin | Detail paket |
| PATCH | `/api/admin/plans/{planId}` | Admin | Ubah paket melalui konfigurasi terversi |
| POST | `/api/admin/plans/{planId}/activate` | Admin + re-auth | Validasi lalu terbitkan versi paket; baru muncul di katalog pengguna |
| POST | `/api/admin/plans/{planId}/deactivate` | Admin + re-auth | Nonaktifkan checkout baru tanpa menghapus langganan lama |
| GET | `/api/admin/plans/{planId}/quotas` | Admin | Kuota dokumen/kursi |
| PATCH | `/api/admin/plans/{planId}/quotas` | Admin | Kuota dokumen/kursi |
| GET | `/api/admin/payments` | Admin | Payment operasional |
| GET | `/api/admin/payments/{paymentId}` | Admin | Metadata payment |
| GET | `/api/admin/refunds` | Admin | Queue refund |
| GET | `/api/admin/refunds/{refundId}` | Admin | Detail refund |
| POST | `/api/admin/refunds/{refundId}/review` | Admin | Mulai review |
| POST | `/api/admin/refunds/{refundId}/approve` | Admin + second approval | Setujui |
| POST | `/api/admin/refunds/{refundId}/reject` | Admin + reason | Tolak |
| POST | `/api/admin/refunds/{refundId}/process` | Admin + idempotency | Proses provider |
| GET | `/api/admin/withdrawals` | Admin | Daftar settlement/withdrawal |
| POST | `/api/admin/withdrawals` | Admin + dual approval | Ajukan pencairan bila didukung |
| GET | `/api/admin/withdrawals/{withdrawalId}` | Admin | Status payout, ETA, dan failure code aman |
| GET | `/api/admin/payment-disputes` | Admin | Daftar dispute dan tenggat tindakan |
| GET | `/api/admin/payment-disputes/{disputeId}` | Admin | Detail dispute serta evidence requirement |
| POST | `/api/admin/payment-disputes/{disputeId}/evidences` | Admin + re-auth | Upload evidence privat melalui NestJS |
| POST | `/api/admin/payment-disputes/{disputeId}/submit-evidence` | Admin + re-auth | Kirim evidence sesuai ketentuan provider |
| POST | `/api/admin/payment-disputes/{disputeId}/accept` | Admin + dual approval | Terima dispute bila kebijakan mengizinkan |
| GET | `/api/admin/users` | Admin | Daftar metadata pengguna |
| GET | `/api/admin/users/{userId}` | Admin | Detail status/membership |
| POST | `/api/admin/users/{userId}/send-password-reset` | Admin | Kirim reset link |
| POST | `/api/admin/users/{userId}/reset-mfa` | Admin + verified identity | Reset MFA |
| POST | `/api/admin/users/{userId}/suspend` | Admin + reason | Suspend |
| POST | `/api/admin/users/{userId}/reactivate` | Admin + reason | Reaktivasi |
| POST | `/api/admin/users/{userId}/revoke-sessions` | Admin + re-auth | Cabut sesi |
| GET | `/api/admin/organizations` | Admin | Daftar metadata organisasi |
| GET | `/api/admin/organizations/{organizationId}` | Admin | Detail operasional tanpa isi dokumen |

## 22. Administrator — Enterprise/Custom

| Method | Endpoint | Auth | Fungsi |
| --- | --- | --- | --- |
| GET | `/api/admin/custom-plan-requests` | Admin | Queue pengajuan |
| GET | `/api/admin/custom-plan-requests/{requestId}` | Admin | Detail metadata |
| POST | `/api/admin/custom-plan-requests/{requestId}/start-review` | Admin | Under Review |
| POST | `/api/admin/custom-plan-requests/{requestId}/request-revision` | Admin | Minta revisi |
| POST | `/api/admin/custom-plan-requests/{requestId}/quotations` | Admin | Buat quotation |
| POST | `/api/admin/custom-plan-requests/{requestId}/approve` | Admin | Setujui pengajuan |
| POST | `/api/admin/custom-plan-requests/{requestId}/reject` | Admin | Tolak |
| POST | `/api/admin/custom-plan-requests/{requestId}/activate` | Admin + paid | Aktivasi kontrak |

## 23. Administrator — Security, Files, Backup, dan Audit

| Method | Endpoint | Auth | Fungsi |
| --- | --- | --- | --- |
| GET | `/api/admin/audit-logs` | Admin | Audit terfilter |
| GET | `/api/admin/security/suspicious-logins` | Admin | Login mencurigakan |
| POST | `/api/admin/security/sessions/{sessionId}/revoke` | Admin | Cabut sesi |
| GET | `/api/admin/files/quarantine` | Admin | File dikarantina |
| DELETE | `/api/admin/files/quarantine/{fileId}` | Admin + re-auth | Hapus file berbahaya |
| POST | `/api/admin/files/quarantine/{fileId}/release` | Dual approval | Lepaskan setelah pemeriksaan |
| GET | `/api/admin/backups` | Admin | Status backup |
| POST | `/api/admin/backups/restore-tests` | Admin + approval | Uji restore non-production |
| GET | `/api/admin/retention` | Admin | Data dalam retensi |
| GET | `/api/admin/deletion-jobs` | Admin | Status penghapusan |
| GET | `/api/admin/integration-events` | Admin | Kegagalan integrasi |
| POST | `/api/admin/integration-events/{eventId}/retry` | Admin | Retry aman/idempotent |

## 24. Webhook Endpoints

| Method | Endpoint | Verifikasi | Fungsi |
| --- | --- | --- | --- |
| POST | `/api/webhooks/payments/xendit` | Verification token/signature dan provider ID | Payment, refund, dispute, atau payout event |
| POST | `/api/webhooks/email/resend` | Signature provider | Delivery/bounce/complaint |
| POST | `/api/webhooks/file-processing` | Internal signature bila digunakan | Scan/processing callback |
| POST | `/api/webhooks/malware-scanner` | Service credential | Hasil scan |

Aturan:

- Simpan event ID provider.
- Verifikasi sebelum parsing bisnis.
- Gunakan database lock/idempotency.
- Kembalikan 2xx untuk event duplikat yang telah sukses.
- Jangan log payload rahasia.
- Webhook tidak menggunakan session browser.

## 25. Internal Worker

Endpoint berikut tidak dipublikasikan ke internet:

| Method | Endpoint | Caller | Fungsi |
| --- | --- | --- | --- |
| POST | `/internal/documents/convert-pdf` | Document Worker bila service terpisah | Convert DOCX |
| POST | `/internal/files/scan` | File Worker | Malware scan |
| POST | `/internal/notifications/send` | Worker internal bila service dipisah | Kirim email |

Komunikasi memakai private network dan service credential. Browser tidak menerima URL internal.

### Kontrak privat Worker–FastAPI

| Method dan path | Input | Hasil |
| --- | --- | --- |
| POST /internal/ai/parse | Body biner yang di-stream oleh worker dari file yang lolos validasi dan scan, MIME, job ID dan correlation ID | Potongan berurutan, locator halaman, sheet atau baris, dan status halaman OCR |
| POST /internal/ai/process | Job ID, correlation ID, task, versi skema serta input berizin. Ekstraksi memakai seluruh potongan dalam jendela terurut. Chat memakai konteks hasil retrieval. | Output sesuai task dan metadata model, provider, serta usage. Kandidat ekstraksi menyertakan chunk_id dan kutipan. |

Worker memanggil FastAPI melalui HTTPS privat dan kredensial layanan yang dikelola di secret manager. FastAPI mendokumentasikan schema request/response melalui OpenAPI privat dan Pydantic. Cek ukuran, tipe upload, anggaran konteks dan output sebelum pemrosesan. Terapkan batas waktu pada kedua sisi. HTTP 422 menandakan input atau output tidak valid, 429 menandakan batas penggunaan dan dapat menyertakan Retry-After, sedangkan timeout atau kegagalan sementara dipetakan ke status job aman. Worker mengatur retry dengan job ID yang sama dan mencegah persistence ganda. FastAPI menjalankan fallback setelah retry untuk 429 atau timeout sesuai rute gratis dan otorisasi kelas data. Task yang didukung ialah ocr_vision, classify, extract_section, chat, narrative, dan business_process_phases. Worker mencegah retry jendela yang sukses. Browser mengakses status melalui REST NestJS.

## 26. HTTP Status

| HTTP | Penggunaan |
| --- | --- |
| 200 | Read/update sukses |
| 201 | Resource dibuat |
| 202 | Job asynchronous diterima |
| 204 | Delete/action tanpa body |
| 400 | Payload tidak dapat diproses |
| 401 | Tidak terautentikasi |
| 403 | Tidak memiliki permission |
| 404 | Resource tidak ditemukan/tidak boleh dienumerasi |
| 409 | State/version/idempotency conflict |
| 410 | Token/resource kedaluwarsa |
| 413 | File terlalu besar |
| 415 | Media type tidak didukung |
| 422 | Validasi domain |
| 429 | Rate limit |
| 500 | Internal safe error |
| 502/503 | Dependency tidak tersedia |

## 27. Error Codes Utama

### 27.1 Identity dan Tenant

- `AUTH_INVALID_CREDENTIALS`
- `AUTH_MFA_REQUIRED`
- `AUTH_MFA_INVALID`
- `AUTH_SESSION_EXPIRED`
- `ACCOUNT_SUSPENDED`
- `TENANT_ACCESS_DENIED`
- `DOCUMENT_ASSIGNMENT_REQUIRED`
- Usulan onboarding (§8.3): `AUTH_RATE_LIMITED`, `AUTH_TOKEN_EXPIRED`, `AUTH_TOKEN_INVALID`, `AUTH_TOKEN_USED`, `AUTH_STATE_CONFLICT`, `AUTH_REQUIRED`, `AUTH_EMAIL_NOT_VERIFIED`, `INVITATION_EXPIRED`, `INVITATION_CANCELLED`, `INVITATION_USED`, `INVITATION_EMAIL_MISMATCH`, `SEAT_LIMIT_REACHED`, `PLAN_INACTIVE`, `MEMBERSHIP_ALREADY_ACTIVE`

### 27.2 Billing

- `PAYMENT_NOT_FOUND`
- `PAYMENT_AMOUNT_MISMATCH`
- `PAYMENT_NOT_PAID`
- `PAYMENT_ALREADY_PROCESSED`
- `PAYMENT_SESSION_EXPIRED`
- `PAYMENT_PROVIDER_MISMATCH`
- `PAYMENT_WEBHOOK_INVALID`
- `REFUND_NOT_ELIGIBLE`
- `REFUND_ALREADY_PROCESSED`
- `DISPUTE_ACTION_REQUIRED`
- `DISPUTE_EVIDENCE_INVALID`
- `PAYOUT_DISABLED`
- `PAYOUT_DESTINATION_NOT_ALLOWED`
- `QUOTATION_EXPIRED`

### 27.3 Local File dan Generation

- `LOCAL_FILE_NOT_READY`
- `DOCUMENT_QUOTA_EXHAUSTED`
- `DOCUMENT_GENERATION_FAILED`
- `DOCUMENT_VERSION_NOT_FOUND`
- `AI_TIMEOUT`
- `AI_RATE_LIMITED`
- `AI_OUTPUT_INVALID`
- `AI_MODEL_UNAVAILABLE`
- `AI_CAPACITY_FULL`


- `DOCUMENT_ASSIGNMENT_ACCESS_DENIED`
- `DOCUMENT_ASSIGNMENT_REVOKED`
- `DOCUMENT_SNAPSHOT_INVALID`
- `DOCUMENT_TEMPLATE_INVALID`
- `FILE_SCAN_PENDING`
- `FILE_QUARANTINED`

## 28. Rate Limiting

| Endpoint group | Kebijakan awal |
| --- | --- |
| Login/reset/MFA | Ketat per IP dan account hash |
| Upload intent | Per user/organization |
| AI generation | Per paket dan organisasi |
| Payment creation | Per request dan idempotency key |
| Document generation | Per Local File dan idempotency key |
| Report export | Per Administrator |
| Webhook | Provider-aware; jangan memblokir retry sah |

Nilai aktual disimpan sebagai konfigurasi dan ditentukan melalui pengujian.

Kontrak awal autentikasi (AUTH-K5, ditegakkan backend kelak): login 5 kegagalan per 15 menit per email dan IP dengan penundaan progresif dan batas IP yang lebih besar; cooldown kirim ulang verifikasi dan pemulihan 60 detik. Batas wajib terdistribusi lintas replika, tidak mengungkap keberadaan akun melalui `429`, dan tidak mengunci akun hanya karena pihak lain memasukkan emailnya. UI prototipe hanya menampilkan status `throttled` dari mock.

## 29. Audit Requirements

Mutation berikut wajib mencatat audit:

- perubahan akun, MFA, sesi, role, dan status;
- organisasi, membership, invitation, dan document assignment;
- paket, kuota, payment, refund, dan withdrawal;
- Local File, upload, import, generate, download, dan delete;
- pengajuan Enterprise/Custom, quotation, pembayaran, dan aktivasi;
- perubahan status dokumen, warning, serta penerimaan hasil AI;
- tindakan Administrator;
- onboarding (usulan): registrasi diminta, verifikasi dikirim/berhasil/gagal/kedaluwarsa, profil dan persetujuan tersimpan, ruang kerja dibuat, registrasi selesai, login berhasil/gagal/dibatasi, reset diminta/gagal/selesai, undangan diterima/ditolak/ditolak sistem, dan pemilihan konteks.

Audit tidak menyimpan password, token, isi lengkap dokumen, NPWP lengkap, data finansial mentah, atau provider secret.

## 30. Contract Testing dan Acceptance

- Seluruh endpoint terlindungi menolak token invalid.
- Tenant A tidak dapat mengakses resource tenant B.
- Karyawan tanpa hak sebagai pembuat atau penerima document assignment aktif ditolak.
- Harga checkout tidak dapat dimanipulasi frontend.
- Webhook duplikat idempotent.
- AI/document generation retry tidak menggandakan job atau kuota.
- Penugasan dokumen yang dicabut langsung menutup akses Karyawan.
- User Induk dan Karyawan yang ditugaskan dapat menyimpan bagian berbeda secara paralel tanpa mengikuti urutan nomor.
- Penyimpanan berbasis versi lama pada bagian yang sama menghasilkan `409` tanpa menimpa data terbaru.
- Bagian Review & Generate dapat dibuka saat draft belum lengkap; User Induk, Karyawan pembuat, atau Karyawan ditugaskan dapat memulai generate setelah validasi berhasil.
- Pembuatan dokumen oleh Karyawan memakai kuota organisasi tanpa membuka rincian billing; daftar `Dibuat oleh saya` dan `Ditugaskan kepada saya` dipisahkan.
- Semua endpoint resource memeriksa ulang membership, pembuat, penugasan, status berbagi, dan pengambilalihan. Pencabutan akses menutup preview, versi, serta unduhan. Konflik identitas dengan dokumen privat tidak mengungkap judul, entitas, pembuat, atau keberadaannya kepada pengguna yang tidak berhak.
- Local File yang tidak lengkap gagal memasuki proses generate.
- Dokumen yang dihasilkan menggunakan snapshot dan template version yang sama.
- Admin tidak dapat menetapkan password pengguna.
- Response tidak mengandung secret atau stack trace.
- OpenAPI generated contract sesuai tabel endpoint ini.
- Integration test memverifikasi status code dan error code utama.

## 31. Referensi

- [System Architecture](./System-Architecture.md)
- [Technology Stack](./Technology-Stack.md)
- [AI Processing Architecture](./AI-Processing-Architecture.md)
- [Document Generation Architecture](./Document-Generation-Architecture.md)
- [ERD](../04-Database/ERD.dbml)
- [Functional Requirements](../01-Requirements/Functional-Requirements.md)

## API workspace AI Version B

Semua path di bawah berada di bawah `/api/local-files/{localFileId}/ai-workspace`. Otorisasi terbatas pada User Induk dan Karyawan yang berhak mengubah draft, dengan pembatasan pemilik thread dan hak tiap sumber. Konsultan tidak termasuk.

| Method | Path | Fungsi |
| --- | --- | --- |
| GET / POST | `/threads` | Daftar percakapan pribadi atau buat percakapan baru |
| GET | `/threads/{threadId}/messages` | Ambil riwayat pribadi secara bertahap |
| POST | `/threads/{threadId}/messages` | Kirim teks, cakupan konteks, dan ID sumber privat yang sudah diunggah, lalu terima `202`, `messageId` dan status |
| GET / POST | `/threads/{threadId}/sources` | Lihat daftar/status sumber, klasifikasi, cakupan parsing, dan status ekstraksi per bagian, atau unggah lampiran melalui NestJS |
| POST | `/threads/{threadId}/sources/{sourceId}/section-extractions` | Mulai atau lanjutkan ekstraksi untuk bagian yang dipilih dan versi sumber aktif. Terima 202 dan ID pekerjaan. |
| GET | `/threads/{threadId}/messages/{messageId}` | Lihat status, jawaban atau pertanyaan lanjutan, serta usulan autofill dan sumber yang diizinkan |
| POST | `/threads/{threadId}/proposals/apply` | Terapkan item terpilih dalam satu transaksi |
| POST | `/threads/{threadId}/proposals/reject` | Tandai item pending yang dipilih sebagai ditolak tanpa mengubah form |

Konteks pesan menyebut `scope` berupa `SECTION` atau `LOCAL_FILE` serta `sectionCode` saat memilih SECTION. Pesan boleh berisi teks atau referensi lampiran. Permintaan mengisi bagian memulai tugas extract_section untuk sumber dan bagian yang diizinkan. Gunakan Idempotency-Key juga pada permintaan ekstraksi. Status bagian memakai QUEUED, PROCESSING, READY, PARTIAL, FAILED, atau STALE. Hasil PARTIAL dapat membawa kandidat valid dari jendela yang berhasil beserta bagian yang perlu ditinjau. Hasil usulan memuat ID item, kode bagian, target field atau baris sesuai skema, nilai saat ini, nilai usulan, versi dasar bagian, status verifikasi, konflik dan locator dari bukti yang telah divalidasi serta diizinkan. Kandidat UNVERIFIED dan SUGGESTION_ONLY hanya tampil untuk peninjauan. Nilai finansial dan aturan field diverifikasi di backend. Status pemrosesan menyatakan antre, diproses, selesai, atau gagal dengan kode aman. Bila indeks belum siap, tampilkan status sumber dan gunakan konteks yang telah siap. Kuota habis dipetakan ke AI_RATE_LIMITED, dan kegagalan provider ke AI_PROVIDER_UNAVAILABLE. Edit manual tetap tersedia.

Frontend memakai kandidat VERIFIED yang bebas konflik untuk langsung mengisi field kosong atau baris baru sebagai perubahan belum tersimpan. Kandidat VERIFIED yang konflik dapat dipilih pengguna. Hasil UNVERIFIED dan SUGGESTION_ONLY tidak diterapkan melalui endpoint apply. Keputusan pengguna dapat dicatat lewat jalur pengisian manual. Isian yang sudah terisi, termasuk edit manual yang belum tersimpan, memerlukan konfirmasi sebelum diganti. Keluarkan hasil AI yang belum ditinjau dari autosave. Setelah pengguna meninjau form, apply menerima ID item terpilih, nilai edit opsional, konfirmasi penggantian untuk tiap item yang menimpa nilai terisi, serta versi yang ditinjau untuk seluruh bagian terpilih. Gunakan `Idempotency-Key` untuk pengiriman dan apply. Terapkan satu kali terhadap item pending, kembalikan versi bagian baru dan progres resmi. Bila satu versi dasar atau yang ditinjau tidak sesuai, kembalikan `409` dengan kode bagian yang konflik tanpa perubahan. Nilai atau target invalid mengembalikan kesalahan validasi editor tanpa perubahan. Akses yang telah dicabut dan ID sumber atau thread milik pihak lain mengikuti aturan penolakan resource yang berlaku.

Lihat [data workspace AI](../04-Database/Data-Dictionary.md#data-workspace-ai-version-b).

