# Auth Screen Inventory — TP Docs (By System)

> **Revisi V2 — 6 Desember 2026 (AUTH-V2-1 s/d AUTH-V2-6, [PRD §11.4](../01-Requirements/PRD.md#114-revisi-v2-6-desember-2026)).** Inventaris layar, copy, ikon, komponen, dan status untuk alur autentikasi pengguna reguler pada milestone **prototipe frontend dengan mock adapter**. V2 mengubah inventaris revisi pertama:
> - verifikasi email dikeluarkan dari urutan registrasi;
> - `/workspace/access-status` dihapus;
> - tata letak menjadi terbagi merek/formulir dengan ikon Lucide di atas judul;
> - struktur file dipindah ke `page.tsx` → `features/auth/*-client.tsx` → `components/organisms/auth/`.
>
> Layar ini tidak membuktikan autentikasi produksi; penegakan keamanan tetap di backend (follow-up). Alur dan aturan bisnisnya dijelaskan di [01-Authentication.md](./01-Authentication.md). Nama prop dan tipe yang persis mengikuti handoff Lane A V2.

## 1. Prinsip Komposisi

| Aspek | Ketentuan |
| --- | --- |
| Route | Setiap folder route auth **hanya berisi `page.tsx`**: halaman server tipis dengan `metadata` yang merender satu client. Polanya sama dengan `app/(portal)/settings/security/page.tsx` → `features/settings/security-settings-client.tsx`. Tidak ada `*-screen.tsx`, `register-flow.tsx`, atau helper client di `app/`. Pengecualian yang sudah ada: `app/(auth)/layout.tsx` dan placeholder `mfa/{setup,challenge}/page.tsx` yang tidak disentuh. |
| Client | Logika client per route di `features/auth/*-client.tsx` (§2). Client memanggil hook bersama dan meneruskan props ke organisme. Client tidak membuat konstanta copy, skema, adapter, atau state machine paralel. |
| Shared | `features/auth/shared/` adalah satu-satunya pemilik adapter (`auth.adapter.ts`, `auth-adapter-context.ts`, mock), hook (`use-registration-session.ts`, `use-auth-actions.ts`, `use-auth-session.ts`), controller, skema (`auth.schemas.ts`), copy (`auth.copy.ts`), konfigurasi (`auth.config.ts`), dan route (`auth.routes.ts`). |
| Layout | `app/(auth)/layout.tsx` memasang `AuthAdapterProvider`, organisme `AuthBrandPanel`, dan slot template `AuthLayout` (layout saja). Client tidak merender `<main>` atau `AuthLayout` lagi. |
| Atomic Design | Token → atom → molekul → organisme → template → halaman. Seluruh organisme presentasi auth berada di `components/organisms/auth/` dan hanya menerima props dan callback. Komponen tidak mengimpor `@/features/*` atau `@/lib/api`. |
| Token visual | Hanya token semantik Chocolate di `apps/web/src/app/globals.css` (misalnya `bg-primary`/`text-primary-foreground` untuk panel merek, `bg-background`/`text-foreground` untuk formulir, `--muted-foreground`, `--success`, `--warning`, `--error`, `--info`, `--border`, `--ring`, `--radius-*`). Tidak ada warna hardcode, gradien, tema auth baru, atau nilai arbitrary. |
| Tipografi dan ikon | Geist Sans (`next/font`, `--font-sans`) dan ikon `lucide-react`. Ikon dekoratif memakai `aria-hidden`; makna disampaikan teks. |
| Copy | Seluruh string berasal dari `AUTH_COPY`. Selalu “Karyawan” di UI; identifier kontrak internal `EMPLOYEE` tetap. Penambahan copy diminta ke pemilik Lane A. |
| Routes | `AUTH_ROUTES` tanpa `personalAccessStatus`. `registrationStepPath` tidak pernah mengarahkan langkah registrasi ke `/verify-email`. |
| Status hasil | Dipetakan dari `AuthResult` melalui `getAuthErrorMessage`, sehingga pesan selalu generik dan tidak membedakan keberadaan akun. |

## 2. Route, Client, dan Kepemilikan

| Route (`app/(auth)/…/page.tsx`) | Client (`features/auth/`) | Pemilik |
| --- | --- | --- |
| `register/page.tsx` | `register-client.tsx` | Lane B |
| `login/page.tsx` | `login-client.tsx` | Lane C |
| `verify-email/page.tsx` | `verify-email-client.tsx` | Lane C |
| `forgot-password/page.tsx` | `forgot-password-client.tsx` | Lane C |
| `reset-password/page.tsx` | `reset-password-client.tsx` | Lane C |
| `invitations/[token]/page.tsx` (menerima `params`) | `invitation-client.tsx` | Lane C |
| `layout.tsx` | — | Lane A |
| `mfa/setup`, `mfa/challenge` | — | Tidak disentuh |

| Komponen (`components/…`) | Level | Pemilik |
| --- | --- | --- |
| `templates/auth-layout.tsx` (`AuthLayout`, slot terbagi) | Template | Lane A |
| `molecules/auth-step-progress.tsx` (`AuthStepProgress`, empat langkah) | Molekul | Lane A |
| `organisms/auth/auth-brand-panel.tsx` (`AuthBrandPanel`) | Organisme | Lane A |
| `organisms/auth/auth-card.tsx` (`AuthCard`: ikon header, judul, deskripsi, progres, isi, footer, status) | Organisme | Lane A |
| `organisms/auth/auth-form.tsx` (`AuthForm`: email-only, password-only, reset-request) | Organisme | Lane A |
| `organisms/auth/auth-profile-form.tsx` (`AuthProfileForm`) | Organisme | Lane A |
| `organisms/auth/auth-verification.tsx` (`AuthVerification`, mode landing) | Organisme | Lane A |
| `organisms/auth/auth-outcome.tsx` (`AuthOutcome`) | Organisme | Lane A |
| `organisms/auth/registration-workspace.tsx` (`RegistrationWorkspace`, dua kartu pilihan) | Organisme | Lane A |
| `organisms/auth/recovery-password-form.tsx` (`RecoveryPasswordForm`) | Organisme | Lane A |
| `organisms/auth/invitation-acceptance.tsx` (`InvitationAcceptance`) | Organisme | Lane A |
| Atom/molekul yang dipakai ulang | Atom/Molekul | `Button`, `Input`, `Label`, `Checkbox`, `Typography`, `Progress`, `Spinner`, `Skeleton`, `IconButton`; `FormField`, `PasswordInput`, `AuthFooter`, `BackLink`, `Alert`, `ValidationMessage`, `StatusIndicator` |

`ChoiceSelect` adalah dropdown ringkas dan **tidak** dipakai untuk pilihan ruang kerja. `RegistrationWorkspace` memakai radio native semantik dengan atom yang ada. Tidak ada atom, template, tema, atau social login baru. Lane B dan C hanya mengintegrasikan presentasi yang dibekukan Lane A.

## 3. Tata Letak Terbagi

| Area | Desktop (≥ `md`) | Mobile (< `md`) |
| --- | --- | --- |
| Kiri: `AuthBrandPanel` | Kolom seimbang dengan token panel merek: “TP Docs” dengan tanda FileText (wordmark yang ada bila ditemukan), tagline “Dokumentasi transfer pricing, lebih sederhana.”, dan tiga manfaat: FileText “Dokumen lebih terarah”, UsersRound “Kolaborasi dalam satu ruang kerja”, FolderCheck “Kelola pekerjaan dengan lebih rapi”. Tanpa klaim keamanan yang belum diterapkan | **Disembunyikan**; tanda “TP Docs” ringkas di atas formulir |
| Kanan: formulir | Area lega `max-w-md`, satu permukaan (tanpa kartu di dalam kartu), ikon Lucide di atas judul, deskripsi, progres bila ada, isi, dan footer | Lebar penuh dengan padding; dapat digulir tanpa terpotong |

## 4. Inventaris Layar

| Route / langkah | Ikon header | Copy utama | Field dan aksi | Status | Komposisi |
| --- | --- | --- | --- | --- | --- |
| `/register` — Email | Mail | “Mulai bersama TP Docs.” / “Masukkan email untuk membuat akun Anda.” / “Lanjutkan” / “Sudah memiliki akun? Masuk” | Email (`autocomplete=email`); tautan ke `/login` | Kosong, email tidak valid, memproses, diterima (respons umum, langsung ke profil), `failure` jaringan, `throttled` + hitung mundur | `AuthCard` + `AuthForm` email-only + `AuthStepProgress` + `AuthFooter` |
| `/register` — Profil | UserRound | “Mari berkenalan.” / “Nama lengkap” / “Kata sandi” / “Konfirmasi kata sandi” / “Saya menyetujui Ketentuan Layanan dan Kebijakan Privasi” | Nama lengkap, kata sandi + tampil/sembunyikan, konfirmasi, petunjuk minimal 12 karakter, persetujuan tidak dicentang, “Kembali” (ke email untuk mengubahnya) | Kosong, galat per field, dokumen kebijakan belum tersedia, menyimpan, gagal simpan. **Tanpa** prasyarat verifikasi | `AuthProfileForm` + `AuthStepProgress` |
| `/register` — Ruang kerja | Building2; kartu pilihan Building2 dan UserRound | “Pilih ruang kerja Anda.” / “Untuk perusahaan” / “Kelola dokumentasi transfer pricing perusahaan dan bekerja bersama tim Anda.” / “Untuk individu” / “Gunakan TP Docs secara mandiri tanpa harus memiliki perusahaan.” / “Nama perusahaan” | Dua kartu pilihan yang dapat dioperasikan keyboard; **Nama perusahaan saja** hanya saat perusahaan dipilih; “Kembali” | Belum memilih, nama perusahaan tidak valid (2–120), memproses, gagal + coba lagi (idempoten) | `RegistrationWorkspace` + `AuthStepProgress` |
| `/register` — Selesai | CircleCheck | “Akun Anda siap!” / “Selamat datang di TP Docs. Mulai kelola dokumentasi Anda dengan lebih mudah.” / “Lanjutkan”; pemberitahuan tenang “Tautan verifikasi telah dikirim ke email Anda.” | Ringkasan perusahaan + peran Pemilik organisasi, atau ruang kerja pribadi; “Lanjutkan” ke `nextAction` (individu: `/dashboard`) | Memuat tujuan; pada mock, `/dashboard` dan tujuan perusahaan dapat dialihkan proxy ke `/login?next=…` (dilaporkan, tanpa cookie palsu) | `AuthOutcome` |
| `/verify-email` (landing tautan email) | MailCheck / CircleCheck / CircleAlert | “Email berhasil diverifikasi.” / “Alamat email Anda berhasil diverifikasi.” / “Gunakan tautan di email untuk memverifikasi alamat email Anda.” / “Tautan tidak valid atau telah kedaluwarsa.” | Lanjutkan; kirim ulang atau masuk bila didukung | `validating`, `verified`, `expired`, `invalid`, `used`, `error`. Tidak ada instruksi untuk memverifikasi sebelum profil; registrasi selesai tidak diulang | `AuthVerification` (mode landing) |
| `/login` — Email | LogIn | “Selamat datang kembali.” / “Lanjutkan” | Email (`autocomplete=username`); tautan daftar | Kosong, email tidak valid (lokal saja, tanpa panggilan adapter) | `AuthCard` + `AuthForm` email-only |
| `/login` — Kata sandi | LockKeyhole | “Masukkan kata sandi.” / “Ubah email” / “Masuk” / “Lupa kata sandi?” | Email baca-saja + “Ubah email”, kata sandi + tampil/sembunyikan, tautan lupa kata sandi | Memproses, “Email atau kata sandi tidak sesuai.”, “Terlalu banyak percobaan. Coba lagi nanti.” + hitung mundur, `failure`, lanjut registrasi/undangan | `AuthCard` + `AuthForm` password-only |
| `/forgot-password` — Permintaan / terkirim | KeyRound / Mail | “Lupa kata sandi?” / “Kirim tautan pemulihan” / “Jika email terdaftar, tautan pemulihan akan dikirim.” / “Kembali ke masuk” | Email | Email tidak valid, memproses, diterima + cooldown 60 detik, `throttled`, `failure` | `AuthForm` reset-request, `AuthOutcome` |
| `/reset-password` — Validasi / formulir / berhasil | KeyRound / LockKeyhole / CircleCheck | “Buat kata sandi baru.” / “Kata sandi berhasil diperbarui.” / “Kembali ke masuk” | Petunjuk email tersamar, kata sandi baru, konfirmasi, minta tautan baru | Memeriksa tautan, `expired`/`invalid`/`used`, galat kebijakan, menyimpan, berhasil (tanpa login otomatis) | `RecoveryPasswordForm`, `AuthOutcome` |
| `/invitations/[token]` — Konteks / profil / hasil | UsersRound / UserRound / CircleCheck atau CircleAlert | “Undangan bergabung sebagai Karyawan” / “Buat akun” / “Masuk” / “Terima undangan” / “Tolak undangan” / “Ganti akun” | Organisasi, pengundang, email tersamar, peran Karyawan, masa berlaku. Buat akun (profil langsung, tanpa langkah verifikasi), Masuk, Terima, Tolak, Ganti akun | Memeriksa undangan, `expired`/`used`/`cancelled`/`invalid`, perlu masuk, `emailMismatch`, kursi penuh, paket tidak aktif, sudah tergabung organisasi lain, diterima, ditolak | `InvitationAcceptance` dengan `AuthProfileForm`, `AuthForm`, dan `AuthOutcome` |
| `/mfa/setup`, `/mfa/challenge` | — | — | Placeholder lama, **tidak diubah** | Tidak ditautkan dari navigasi reguler | Tidak ada pekerjaan MFA |

Dihapus oleh V2 (superseded, lihat [01-Authentication §7.4](./01-Authentication.md#74-kebijakan-yang-digantikan-v2-6-desember-2026)): langkah “Periksa email Anda.” di `/verify-email` sebagai bagian registrasi, dan route `/workspace/access-status` beserta copy “Ruang kerja pribadi Anda siap.”. Tidak ada `app/(personal)`.

### 4.1 Copy galat dan umum

| Copy | Teks |
| --- | --- |
| Kredensial | Email atau kata sandi tidak sesuai. |
| Dibatasi | Terlalu banyak percobaan. Coba lagi nanti. |
| Tautan | Tautan tidak valid atau telah kedaluwarsa. |
| Umum | Terjadi kesalahan. Silakan coba lagi. |
| Kembali | Kembali |
| Pemberitahuan pengiriman | Tautan verifikasi telah dikirim ke email Anda. |
| Prototipe | Mode prototipe: autentikasi disimulasikan dan belum terhubung ke server. |

Kunci `AUTH_COPY` yang persis mengikuti handoff Lane A.

## 5. Matriks Validasi

| Field | Aturan klien (`auth.schemas.ts`) | Pesan |
| --- | --- | --- |
| Email | Wajib, format email | “Email wajib diisi.” / “Masukkan alamat email yang valid.” |
| Email undangan | Terkunci pada email undangan | “Email undangan tidak dapat diubah.” |
| Nama lengkap | 2–100 karakter | “Nama lengkap minimal 2 karakter.” / “Nama lengkap maksimal 100 karakter.” |
| Kata sandi | 12–128 karakter | “Kata sandi minimal 12 karakter.” / “Kata sandi maksimal 128 karakter.” |
| Konfirmasi | Wajib, sama dengan kata sandi | “Konfirmasi kata sandi tidak cocok.” |
| Persetujuan | Wajib dicentang, tidak dicentang default | “Anda perlu menyetujui Ketentuan Layanan dan Kebijakan Privasi.” |
| Ruang kerja | Wajib memilih | “Pilih salah satu ruang kerja.” |
| Nama perusahaan | 2–120 karakter; field perusahaan lain dibuang | “Nama perusahaan minimal 2 karakter.” / “Nama perusahaan maksimal 120 karakter.” |

Validasi klien membantu pengguna; validasi otoritatif tetap di backend (follow-up).

## 6. Perilaku Lintas Layar

- **Progres registrasi:** empat label Email / Profil / Ruang kerja / Selesai, dengan `aria-current="step"` dan teks hitungan; tanpa item verifikasi. Invitee: profil → selesai.
- **Fokus dan pengumuman:** saat langkah berubah, fokus pindah ke judul. Saat submit gagal, ringkasan galat tingkat formulir ditampilkan dan fokus pindah ke field tidak valid pertama. Status dan hitung mundur diumumkan melalui live region.
- **Status sibuk:** aksi ganda ditekan tanpa menyembunyikan nilai; submit ganda memakai ulang permintaan yang sedang berjalan.
- **Data:** field nonrahasia dipertahankan saat kembali atau dimuat ulang di tab yang sama; kata sandi tidak pernah dipersistenkan.
- **Guard langkah:** akses langsung lewat URL dijepit ke langkah terjauh yang diizinkan draft. Tidak ada gerbang verifikasi.
- **Redirect:** `?next=` hanya path lokal yang lolos `sanitizeLocalPath`; `/admin`, `/mfa`, `/api`, `/_next`, URL eksternal, dan `//` ditolak.
- **Responsif dan aksesibilitas:** 320 px, tablet, desktop, dan zoom. Panel kiri disembunyikan pada mobile. Email atau nama panjang terbungkus. Kartu ruang kerja dapat dioperasikan dengan keyboard. Autocomplete password manager dan paste didukung. Kontras melalui token.
- **Pratinjau mock:** di `next dev`, parameter skenario dan sesi pratinjau dari `createPreviewAuthAdapter` memilih fixture sesuai handoff Lane A. Fixture ini bukan logika keamanan.

## 7. Batasan Milestone

- Mock tidak mengeluarkan cookie, sehingga route portal yang dilindungi `proxy.ts` (`/dashboard`, `/organization/*`, `/subscription`) mengalihkan ke `/login?next=…`. **Lanjutkan** ke `/dashboard` dibuktikan pada tingkat href/navigasi, tanpa cookie palsu atau perubahan proxy.
- URL dan versi dokumen kebijakan belum tersedia (`AUTH_POLICIES` = `null`).
- Belum ada email, hashing, rate limiting, atau persistensi undangan nyata. Tidak ada banner atau pengingat verifikasi di portal.

## 8. Referensi

- [Authentication Business Flow](./01-Authentication.md)
- [Use Case User Induk](../02-Use-Case/Organization-Owner.md), [Karyawan](../02-Use-Case/Employee.md), [Pengguna Individu](../02-Use-Case/Individual.md)
- [Functional Requirements](../01-Requirements/Functional-Requirements.md): `FR-AUTH-01` sampai `FR-AUTH-11`, `FR-IND-01` sampai `FR-IND-04`
- [Non-Functional Requirements](../01-Requirements/Non-Functional-Requirements.md): `NFR-AUTH-01` sampai `NFR-AUTH-07`
- [System Architecture §8.2](../05-Architecture/System-Architecture.md): batas adapter dan struktur file auth
