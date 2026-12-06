# Auth Screen Inventory — TP Docs (By System)

> **Dokumen baru — 6 Desember 2026.** Inventaris layar, copy, komponen, dan status untuk alur autentikasi pengguna reguler pada milestone **prototipe frontend dengan mock adapter** (keputusan AUTH-K1 s/d AUTH-K6, [PRD §11](../01-Requirements/PRD.md#11-keputusan-autentikasi-dan-onboarding-6-desember-2026)). Layar ini tidak membuktikan autentikasi produksi; penegakan keamanan tetap di backend (follow-up). Alur dan aturan bisnisnya dijelaskan di [01-Authentication.md](./01-Authentication.md).

## 1. Prinsip Komposisi

| Aspek | Ketentuan |
| --- | --- |
| Template | `AuthLayout` (`components/templates/auth-layout.tsx`) dirender sekali oleh `app/(auth)/layout.tsx` bersama `AuthAdapterProvider`. Halaman hanya merender organisme kartu dan tidak merender `<main>` sendiri. |
| Atomic Design | Token → atom → molekul → organisme → template → halaman. Organisme hanya menerima props dan callback; halaman mengintegrasikan hook dari `features/auth`. Komponen tidak mengimpor `@/features/*` atau `@/lib/api`. |
| Token visual | Token semantik Chocolate di `apps/web/src/app/globals.css` (`--primary`, `--secondary`, `--muted-foreground`, `--success`, `--warning`, `--error`, `--info`, `--border`, `--ring`, `--radius-*`, `--text-*`). Tidak ada warna hardcode, tema auth baru, atau nilai arbitrary. |
| Tipografi dan ikon | Geist Sans (`next/font`, `--font-sans`) dan ikon `lucide-react`. |
| Copy | Seluruh string berasal dari `AUTH_COPY` (`features/auth/shared/auth.copy.ts`). Selalu “Karyawan”, tidak pernah “Employee”. Penambahan copy diminta ke pemilik Lane 0. |
| Routes | `AUTH_ROUTES` (`features/auth/shared/auth.routes.ts`); tidak ada route MFA di dalamnya. |
| Status hasil | Dipetakan dari `AuthResult` melalui `getAuthErrorMessage` / `toAuthErrorState`, sehingga pesan selalu generik dan tidak membedakan keberadaan akun. |

## 2. Kepemilikan Komponen

| Komponen | Level | Status | Pemilik | Dipakai oleh |
| --- | --- | --- | --- | --- |
| `AuthLayout` | Template | Ada, diperluas (slot `notice`) | Lane 0 (shared) | Seluruh route `(auth)` |
| `AuthCard` | Organisme | Ada, diperluas (`progress`, `focusKey`) | Lane 0 (shared) | Semua kartu auth |
| `AuthForm` | Organisme | Ada, diperluas (`fields: auto / email-only / password-only`, `onChangeEmail`, visibilitas kata sandi) | Lane 0 (shared) | `/register` email, `/login`, `/forgot-password` |
| `AuthStepProgress` | Molekul | Baru | Lane 0 (shared) | `/register`, `/verify-email`, undangan akun baru |
| `AuthVerification` | Organisme | Baru | Lane 0 (shared) | `/verify-email` (publik dan undangan) |
| `AuthProfileForm` | Organisme | Baru | Lane 0 (shared) | `/register?step=profile`, undangan akun baru |
| `AuthOutcome` | Organisme | Baru | Lane 0 (shared) | Selesai, instruksi pemulihan, reset berhasil, hasil undangan, tautan bermasalah, status akses pribadi |
| `RegistrationWorkspace` | Organisme | Baru, unik | Lane 2 | `/register?step=workspace` |
| `RecoveryPasswordForm` | Organisme | Baru, unik | Lane 3 | `/reset-password` |
| `InvitationAcceptance` | Organisme | Baru, unik | Lane 3 | `/invitations/[token]` |
| Molekul/atom yang dipakai ulang | Molekul/Atom | Ada | — | `FormField`, `PasswordInput`, `AuthFooter`, `Alert`, `BackLink`, `ValidationMessage`, `StatusIndicator`, `ChoiceSelect`; `Button`, `Input`, `Label`, `Checkbox`, `Typography`, `Progress`, `Spinner`, `Skeleton`, `IconButton` |

Tidak ada atom, template, tema, atau social login baru. Komponen unik Lane 2 dan Lane 3 mengikuti spesifikasi lane dan diverifikasi saat integrasi.

## 3. Inventaris Layar

| Route / langkah | Copy utama | Field dan aksi | Status | Komposisi |
| --- | --- | --- | --- | --- |
| `/register` (langkah `email`) | “Mulai bersama TP Docs.” / “Masukkan email untuk membuat akun Anda.” / “Lanjutkan” / “Sudah memiliki akun? Masuk” | Email (`autocomplete=email`); tautan ke `/login` | Kosong, email tidak valid, memproses, diterima (respons umum), `failure` jaringan, `throttled` + hitung mundur | `AuthForm mode="sign-up" fields="email-only"`, `AuthStepProgress`, `AuthFooter` |
| `/verify-email` | “Periksa email Anda.” / “Kirim ulang email” / “Ubah email” | Email tujuan, instruksi 30 menit, kirim ulang, ubah email (tidak ada untuk undangan), lanjutkan | `pending`, `validating`, `verified`, `expired`, `invalid`, `used`, `error`; kirim ulang `sending` / `sent` / cooldown 60 detik / gagal; “Tautan tidak valid atau telah kedaluwarsa.”; “Mulai ulang pendaftaran” | `AuthVerification` |
| `/register?step=profile` | “Mari berkenalan.” / “Nama lengkap” / “Kata sandi” / “Konfirmasi kata sandi” / “Saya menyetujui Ketentuan Layanan dan Kebijakan Privasi” | Nama lengkap, kata sandi + tampil/sembunyikan, konfirmasi, petunjuk “Minimal 12 karakter.”, kotak persetujuan tidak dicentang, “Kembali” | Kosong, galat per field (nama 2–100, kata sandi 12–128, konfirmasi tidak cocok, persetujuan wajib), dokumen kebijakan belum tersedia, menyimpan, gagal simpan | `AuthProfileForm`, `AuthStepProgress` |
| `/register?step=workspace` | “Pilih ruang kerja Anda.” / “Untuk perusahaan” / “Kelola dokumentasi transfer pricing perusahaan dan bekerja bersama tim Anda.” / “Untuk individu” / “Gunakan TP Docs secara mandiri tanpa harus memiliki perusahaan.” / “Nama perusahaan” | Pilihan perusahaan atau individu (keyboard); **Nama perusahaan saja** saat perusahaan dipilih; catatan “Data perusahaan lainnya dapat dilengkapi nanti.”; “Kembali” | Belum memilih (“Pilih salah satu ruang kerja.”), nama perusahaan tidak valid (2–120), menyiapkan ruang kerja, gagal + coba lagi (idempoten) | `RegistrationWorkspace` (Lane 2), `ChoiceSelect`, `FormField` |
| `/register?step=success` | “Akun Anda siap!” / “Selamat datang di TP Docs. Mulai kelola dokumentasi Anda dengan lebih mudah.” / “Ruang kerja pribadi” | Ringkasan perusahaan + peran “Pemilik organisasi”, atau ruang kerja pribadi; “Lanjutkan” | Memuat tujuan, tujuan perusahaan diblokir proxy pada mock (dilaporkan, tanpa cookie palsu) | `AuthOutcome tone="success"` |
| `/workspace/access-status` (baru) | “Ruang kerja pribadi Anda siap.” | Nama ruang kerja; “Dokumen: belum tersedia”; “Langganan dan tagihan: belum tersedia” | Memuat, sesi mock tidak ada, `failure` | `AuthOutcome` di route `(portal)`; Lane 2 |
| `/login` (email) | “Selamat datang kembali.” / “Lanjutkan” | Email (`autocomplete=username`); tautan daftar | Kosong, email tidak valid (lokal saja, tanpa panggilan adapter) | `AuthForm mode="sign-in" fields="email-only"` |
| `/login` (password) | “Masukkan kata sandi.” / “Masuk” / “Lupa kata sandi?” | Email tampil baca-saja + “Ubah email”, kata sandi + tampil/sembunyikan, tautan lupa kata sandi | Memproses, “Email atau kata sandi tidak sesuai.”, “Terlalu banyak percobaan. Coba lagi nanti.” + hitung mundur, `failure`, lanjut registrasi/undangan | `AuthForm fields="password-only"` |
| `/forgot-password` | “Lupa kata sandi?” / “Kirim tautan pemulihan” / “Jika email terdaftar, tautan pemulihan akan dikirim.” | Email; “Kembali ke masuk” | Email tidak valid, memproses, diterima + cooldown 60 detik, `throttled`, `failure` | `AuthForm mode="reset-request"`, `AuthOutcome tone="info"` |
| `/reset-password` | “Buat kata sandi baru.” / “Kata sandi berhasil diperbarui.” / “Kembali ke masuk” | Petunjuk email akun (tersamar), kata sandi baru, konfirmasi, “Minta tautan baru” | Memeriksa tautan, `expired` / `invalid` / `used`, galat kebijakan, menyimpan, berhasil (tanpa login otomatis) | `RecoveryPasswordForm` (Lane 3), `AuthOutcome` |
| `/invitations/[token]` | “Undangan bergabung sebagai Karyawan” / “Buat akun” / “Terima undangan” / “Tolak undangan” / “Ganti akun” | Organisasi, pengundang, email tersamar, peran Karyawan, masa berlaku; Buat akun, Masuk, Terima, Tolak, Ganti akun | Memeriksa undangan, `expired` / `used` / `cancelled` / `invalid`, perlu masuk, `emailMismatch`, kursi penuh, paket tidak aktif, sudah tergabung organisasi lain, diterima, ditolak | `InvitationAcceptance` (Lane 3) memakai ulang `AuthVerification`, `AuthProfileForm`, `AuthOutcome`, `AuthForm` |
| `/mfa/setup`, `/mfa/challenge` | — | Placeholder lama, **tidak diubah** | Tidak ditautkan dari navigasi reguler; hanya terbingkai oleh layout `(auth)` | Tidak ada pekerjaan MFA pada milestone ini |

### 3.1 Copy galat dan umum

| Kunci `AUTH_COPY` | Teks |
| --- | --- |
| `errors.credentials` | Email atau kata sandi tidak sesuai. |
| `errors.throttled` | Terlalu banyak percobaan. Coba lagi nanti. |
| `errors.link` | Tautan tidak valid atau telah kedaluwarsa. |
| `errors.generic` | Terjadi kesalahan. Silakan coba lagi. |
| `common.back` | Kembali |
| `invitation.seatLimit` | Kursi organisasi sudah penuh. Hubungi pemilik organisasi. |
| `invitation.planInactive` | Paket organisasi sedang tidak aktif. Hubungi pemilik organisasi. |
| `invitation.alreadyMember` | Akun Anda sudah tergabung dengan organisasi lain. |
| `invitation.mismatchTitle` | Akun tidak sesuai dengan undangan. |
| `common.prototypeNotice` | Mode prototipe: autentikasi disimulasikan dan belum terhubung ke server. |

## 4. Matriks Validasi

| Field | Aturan klien (`auth.schemas.ts`) | Pesan |
| --- | --- | --- |
| Email | Wajib, format email | “Email wajib diisi.” / “Masukkan alamat email yang valid.” |
| Email undangan | Terkunci | “Email undangan tidak dapat diubah.” |
| Nama lengkap | 2–100 karakter | “Nama lengkap minimal 2 karakter.” / “Nama lengkap maksimal 100 karakter.” |
| Kata sandi | 12–128 karakter | “Kata sandi minimal 12 karakter.” / “Kata sandi maksimal 128 karakter.” |
| Konfirmasi | Wajib, sama dengan kata sandi | “Konfirmasi kata sandi tidak cocok.” |
| Persetujuan | Wajib dicentang, tidak dicentang default | “Anda perlu menyetujui Ketentuan Layanan dan Kebijakan Privasi.” |
| Ruang kerja | Wajib memilih | “Pilih salah satu ruang kerja.” |
| Nama perusahaan | 2–120 karakter; field perusahaan lain dibuang | “Nama perusahaan minimal 2 karakter.” / “Nama perusahaan maksimal 120 karakter.” |

Validasi klien membantu pengguna; validasi otoritatif tetap di backend (follow-up).

## 5. Perilaku Lintas Layar

- **Fokus dan pengumuman:** saat langkah berubah fokus pindah ke judul kartu (`AuthCard focusKey`); saat submit gagal fokus pindah ke galat pertama; status dan galat diumumkan melalui live region; progres memakai `nav[aria-label]` dan `aria-current="step"`.
- **Status sibuk:** tombol submit nonaktif dan berlabel proses; submit ganda memakai ulang permintaan yang sedang berjalan.
- **Data:** field nonrahasia dipertahankan saat kembali atau dimuat ulang di tab yang sama; kata sandi tidak pernah dipersistenkan.
- **Guard langkah:** akses langsung lewat URL dijepit ke langkah terjauh yang diizinkan draft; profil tidak tersedia sebelum verifikasi.
- **Redirect:** `?next=` hanya path lokal yang lolos `sanitizeLocalPath`; `/admin`, `/mfa`, `/api`, `/_next`, URL eksternal, dan `//` ditolak.
- **Responsif dan aksesibilitas:** layout 320 px, tablet, desktop, dan zoom; email atau nama panjang tetap terbungkus; navigasi keyboard pada pilihan ruang kerja; autocomplete password manager; tempel (paste) diizinkan; kontras melalui token.
- **Pratinjau mock:** di `next dev`, `?authScenario=` (`default`, `network-failure`, `throttled`, `invalid-credentials`, `profile-validation`, `completion-failure-once`, `email-mismatch`, `seat-limit`, `access-denied`, `slow`) dan `?authSession=` (`anonymous`, `organization-owner`, `karyawan`, `personal`, `invited-account`) memilih fixture. Fixture ini bukan logika keamanan.

## 6. Batasan Milestone

- Mock tidak mengeluarkan cookie, sehingga route portal yang dilindungi `proxy.ts` (`/dashboard`, `/organization/*`, `/subscription`) mengalihkan ke `/login?next=…`. Tujuan perusahaan dibuktikan pada tingkat route/screenshot, tanpa cookie palsu atau perubahan proxy.
- URL dan versi dokumen kebijakan belum tersedia (`AUTH_POLICIES` = `null`).
- Belum ada email, hashing, rate limiting, atau persistensi undangan nyata.

## 7. Referensi

- [Authentication Business Flow](./01-Authentication.md)
- [Use Case User Induk](../02-Use-Case/Organization-Owner.md), [Karyawan](../02-Use-Case/Employee.md), [Pengguna Individu](../02-Use-Case/Individual.md)
- [Functional Requirements](../01-Requirements/Functional-Requirements.md): `FR-AUTH-01` sampai `FR-AUTH-10`, `FR-IND-01` sampai `FR-IND-04`
- [Non-Functional Requirements](../01-Requirements/Non-Functional-Requirements.md): `NFR-AUTH-01` sampai `NFR-AUTH-06`
- [System Architecture](../05-Architecture/System-Architecture.md): Atomic Design di `apps/web`
