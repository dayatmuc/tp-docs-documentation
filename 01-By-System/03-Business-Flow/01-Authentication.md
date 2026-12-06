# Authentication Business Flow — TP Docs (By System)

> **Status revisi — 6 Desember 2026 (keputusan AUTH-K1 s/d AUTH-K6, lihat [PRD §11](../01-Requirements/PRD.md#11-keputusan-autentikasi-dan-onboarding-6-desember-2026)).** Alur pengguna reguler (User Induk, Karyawan, dan pengguna individu) diganti dengan onboarding progresif berbasis email. Milestone saat ini adalah **prototipe frontend dengan mock adapter**: belum ada akun nyata, email, hashing, sesi cookie, rate limiting, atau penegakan keamanan di backend. Seluruh aturan keamanan di bawah tetap menjadi persyaratan rilis produksi dan **tidak boleh dianggap sudah diterapkan**. Alur Administrator pada §4 tidak berubah.

## 1. Tujuan dan Cakupan

Dokumen ini menjelaskan flow autentikasi untuk **User Induk**, **Karyawan**, **pengguna individu**, dan **Administrator**, meliputi registrasi, verifikasi email, login, undangan, lupa password, pengelolaan sesi, serta logout. Inventaris layar, copy, dan status UI dirinci pada [08-Auth-Screen-Inventory.md](./08-Auth-Screen-Inventory.md).

User Induk, Karyawan, dan pengguna individu memakai mekanisme akun yang sama. Perbedaannya:

| Aspek | User Induk | Karyawan | Pengguna individu | Administrator |
| --- | --- | --- | --- | --- |
| Sumber akun | Registrasi publik, memilih **Untuk perusahaan** | Registrasi melalui link undangan, atau akun yang sudah ada | Registrasi publik, memilih **Untuk individu** | Dibuat melalui proses internal platform |
| Data organisasi saat registrasi | **Hanya nama perusahaan** (berubah dari nama, NPWP, alamat, telepon; lihat §7) | Tidak membuat organisasi atau ruang kerja | Tidak membuat organisasi; ruang kerja pribadi minimal | Tidak berlaku |
| Verifikasi email | Wajib sebelum profil | Wajib sebelum profil (akun baru) | Wajib sebelum profil | Wajib sebelum akun digunakan |
| MFA | **Ditunda** (sebelumnya wajib) | **Ditunda** (sebelumnya opsional) | Tidak ada pada milestone ini | **Wajib — tidak berubah** |
| Tujuan setelah registrasi/login | Pemilihan paket atau status akses organisasi | Konteks undangan atau status akses organisasi | Status akses ruang kerja pribadi | Dashboard operasional Administrator |
| Lupa password mandiri | Ya | Ya | Ya | Ya |

### 1.1 Kategori status persyaratan

Setiap bagian autentikasi memakai empat kategori berikut:

| Kategori | Arti |
| --- | --- |
| **Current MVP** | Perilaku yang diwujudkan sekarang sebagai UI frontend di atas mock adapter yang mengikuti kontrak Lane 0. Hasil mock tidak membuktikan keamanan. |
| **Deferred security enhancements** | Persyaratan keamanan yang tetap berlaku untuk produksi, tetapi implementasi backend-nya ditunda ke follow-up backend (lihat §5.3). |
| **Unchanged existing requirements** | Persyaratan lama yang tetap berlaku tanpa perubahan, termasuk seluruh kontrol Administrator. |
| **New individual-user requirements** | Persyaratan baru untuk pengguna individu dan ruang kerja pribadi minimal. |

### 1.2 Kontrak frontend yang digunakan

UI tidak memanggil backend secara langsung. Halaman memanggil hook di `apps/web/src/features/auth/shared/` (`useRegistrationSession`, `useAuthActions`, `useAuthSession`) yang memakai `AuthApiAdapter` dari `packages/contracts/src/auth.ts` melalui `getAuthAdapter()` / `AuthAdapterProvider`. Implementasi default adalah `createMockAuthAdapter()`; backend nyata kelak dipasang dengan mengganti adapter tanpa mengubah halaman.

| Konstanta `AUTH_CONFIG` | Nilai | Status |
| --- | --- | --- |
| `passwordMinLength` / `passwordMaxLength` | 12 / 128 karakter | Validasi klien sekarang; maksimum dan algoritma hash backend masih terbuka |
| `verificationTtlMinutes`, `resetTtlMinutes` | 30 menit | Ditampilkan di copy; masa berlaku ditegakkan backend kelak |
| `resendCooldownSeconds` | 60 detik | Cooldown UI dari mock; pembatasan nyata di backend kelak |
| `invitationTtlDays` | 7 hari | Kontrak backend kelak |
| `loginFailureLimit` / `loginFailureWindowMinutes` | 5 kegagalan / 15 menit | **Hanya kontrak**; UI menampilkan status `throttled` dari adapter, tanpa penghitung atau lockout di klien |
| `sessionMode`, `sessionEndpoint` | `cookie`, `/auth/me` | Pilihan kontrak; belum ada cookie atau handler `/auth/me` |

Hasil adapter (`AuthResult`) dibedakan menjadi `success`, `validation`, `failure` (`network`/`unknown`), `throttled` (`retryAfterSeconds`), `expired`, `invalid` (`token`/`credentials`/`cancelled`/`state`), `used`, `emailMismatch`, dan `accessDenied` (`authenticationRequired`, `verificationRequired`, `seatLimit`, `planInactive`, `alreadyMember`, `forbidden`). Hasil registrasi, login, dan pemulihan publik **tidak memuat penanda keberadaan akun**.

## 2. Flow Autentikasi Pengguna Reguler (User Induk dan Pengguna Individu)

### 2.1 Registrasi Progresif dan Pilihan Ruang Kerja

Urutan langkah publik: **email → verifikasi → profil, password, dan persetujuan → ruang kerja (perusahaan dengan nama saja, atau individu) → selesai**.

```mermaid
flowchart TD
    R_START([Mulai bersama TP Docs.]) --> R_EMAIL[Input email]
    R_EMAIL --> R_FORMAT{"Format email valid?"}
    R_FORMAT -- "Tidak" --> R_EMAIL_ERR[Pesan validasi pada field]
    R_EMAIL_ERR --> R_EMAIL
    R_FORMAT -- "Ya" --> R_BEGIN[Mulai sesi registrasi]
    R_BEGIN --> R_BEGIN_RES{"Hasil permintaan?"}
    R_BEGIN_RES -- "throttled" --> R_COOLDOWN[Terlalu banyak percobaan dan hitung mundur]
    R_COOLDOWN --> R_EMAIL
    R_BEGIN_RES -- "failure" --> R_GENERIC[Terjadi kesalahan; coba lagi]
    R_GENERIC --> R_EMAIL
    R_BEGIN_RES -- "Diterima, respons umum yang sama untuk semua email" --> R_CHECK[Periksa email Anda.]

    R_CHECK --> R_INBOX{"Tindakan pengguna?"}
    R_INBOX -- "Kirim ulang email" --> R_RESEND{"Cooldown 60 detik selesai?"}
    R_RESEND -- "Belum" --> R_CHECK
    R_RESEND -- "Ya" --> R_CHECK
    R_INBOX -- "Ubah email" --> R_EMAIL
    R_INBOX -- "Buka tautan" --> R_TOKEN{"Status tautan?"}
    R_TOKEN -- "expired / invalid / used" --> R_LINK_ERR[Tautan tidak valid atau telah kedaluwarsa]
    R_LINK_ERR --> R_CHECK
    R_TOKEN -- "Valid" --> R_VERIFIED[Email berhasil diverifikasi]

    R_VERIFIED --> R_PROFILE[Mari berkenalan: nama lengkap, kata sandi, konfirmasi, persetujuan]
    R_PROFILE --> R_PROFILE_OK{"Valid? Kata sandi minimal 12 dan persetujuan dicentang"}
    R_PROFILE_OK -- "Tidak" --> R_PROFILE_ERR[Pesan per field; kata sandi tidak disimpan]
    R_PROFILE_ERR --> R_PROFILE
    R_PROFILE_OK -- "Ya" --> R_WS[Pilih ruang kerja Anda.]

    R_WS --> R_WS_KIND{"Pilihan?"}
    R_WS_KIND -- "Belum dipilih" --> R_WS_ERR[Pilih salah satu ruang kerja]
    R_WS_ERR --> R_WS
    R_WS_KIND -- "Untuk perusahaan" --> R_COMPANY[Input nama perusahaan saja]
    R_WS_KIND -- "Untuk individu" --> R_PERSONAL[Ruang kerja pribadi tanpa organisasi dan membership]
    R_COMPANY --> R_COMPLETE[Selesaikan registrasi dengan idempotency key]
    R_PERSONAL --> R_COMPLETE
    R_COMPLETE --> R_COMPLETE_RES{"Berhasil?"}
    R_COMPLETE_RES -- "Tidak" --> R_RETRY[Pesan umum; coba lagi tanpa duplikasi]
    R_RETRY --> R_WS
    R_COMPLETE_RES -- "Ya" --> R_DONE([Akun Anda siap!])
    R_DONE --> R_NEXT{"Tindakan berikutnya dari server"}
    R_NEXT -- "Perusahaan: selectPlan" --> R_PLAN[Halaman langganan / status akses organisasi]
    R_NEXT -- "Individu: personalAccessStatus" --> R_PSTATUS[Ruang kerja pribadi Anda siap.]
```

Aturan langkah:

1. **Email.** Validasi format lokal (`EmailSchema`). Permintaan yang diterima selalu menghasilkan respons dan layar yang sama, baik email sudah terdaftar maupun belum. Arahan untuk pemilik akun yang sudah ada (masuk atau pemulihan) hanya dikirim secara privat ke kotak masuk, bukan ditampilkan di layar. Diagram lama yang bercabang “Email sudah digunakan?” di layar publik sudah tidak berlaku.
2. **Verifikasi.** Layar menampilkan email tujuan, masa berlaku tautan 30 menit, **Kirim ulang email** dengan cooldown 60 detik, dan **Ubah email**. Mengubah email membatalkan verifikasi sebelumnya dan kembali ke langkah verifikasi. Tautan `expired`, `invalid`, atau `used` tidak memajukan langkah.
3. **Profil.** Hanya tersedia setelah email terverifikasi (*verify gate*; akses langsung ke URL dijepit ke langkah yang diizinkan draft). Field: nama lengkap (2–100 karakter), kata sandi (12–128), konfirmasi, dan persetujuan wajib **Saya menyetujui Ketentuan Layanan dan Kebijakan Privasi** yang tidak dicentang secara default. URL dan versi dokumen kebijakan adalah input yang masih harus diberikan (§7.3).
4. **Ruang kerja.** **Untuk perusahaan** hanya meminta **Nama perusahaan** (2–120 karakter); field tambahan seperti NPWP atau alamat dibuang oleh skema. **Untuk individu** membuat konteks pribadi tanpa organisasi, membership, atau peran perusahaan. Invitee tidak pernah melihat langkah ini.
5. **Selesai.** Ringkasan menampilkan perusahaan dan peran Pemilik organisasi, atau **Ruang kerja pribadi**. Tujuan berikutnya berasal dari `AuthNextAction` dan diubah menjadi path lokal aman oleh `resolveAuthNextAction`. Registrasi tidak memberi paket berbayar, kuota, atau hak dokumen apa pun.

Navigasi kembali mempertahankan data nonrahasia (email, nama, pilihan ruang kerja). Kembali dari profil mengarah ke langkah email agar email dapat diubah. Kata sandi hanya berada di state komponen halaman dan satu panggilan `saveProfile`; kata sandi tidak disimpan di hook, adapter, `sessionStorage`, URL, atau telemetry. Draft mock tersimpan di `sessionStorage` tab yang sama dan hilang saat tab ditutup. Perilaku ini khusus prototipe dan bukan keamanan lintas tab atau server.

### 2.2 Login Dua Langkah, Sesi, dan Logout

```mermaid
flowchart TD
    L_START([Selamat datang kembali.]) --> L_EMAIL[Input email lalu Lanjutkan]
    L_EMAIL --> L_FORMAT{"Format email valid? Pemeriksaan lokal saja"}
    L_FORMAT -- "Tidak" --> L_EMAIL
    L_FORMAT -- "Ya, tanpa memeriksa keberadaan akun" --> L_PASSWORD[Masukkan kata sandi.]
    L_PASSWORD --> L_ACTION{"Tindakan?"}
    L_ACTION -- "Ubah email" --> L_EMAIL
    L_ACTION -- "Lupa kata sandi?" --> L_RECOVERY[Flow pemulihan §2.3]
    L_ACTION -- "Masuk" --> L_SUBMIT[Kirim email dan kata sandi]
    L_SUBMIT --> L_RESULT{"Hasil adapter?"}
    L_RESULT -- "invalid credentials, termasuk email tidak dikenal" --> L_FAIL[Email atau kata sandi tidak sesuai.]
    L_FAIL --> L_PASSWORD
    L_RESULT -- "throttled" --> L_THROTTLE[Terlalu banyak percobaan. Coba lagi nanti. dan hitung mundur]
    L_THROTTLE --> L_PASSWORD
    L_RESULT -- "failure" --> L_ERR[Terjadi kesalahan. Silakan coba lagi.]
    L_ERR --> L_PASSWORD
    L_RESULT -- "success" --> L_NEXT{"nextAction"}
    L_NEXT -- "continueRegistration" --> L_CONT[Lanjutkan langkah registrasi yang belum selesai]
    L_NEXT -- "invitation" --> L_INV[Kembali ke konteks undangan]
    L_NEXT -- "dashboard / akses organisasi / akses pribadi / redirect aman" --> L_DEST([Tujuan lokal aman])
```

- **Current MVP:** email dan kata sandi berada di dua layar; layar kata sandi menampilkan email beserta **Ubah email**, tombol tampil/sembunyikan, dan tautan **Lupa kata sandi?**. Mengubah email mengosongkan kata sandi. Login mock dengan email valid dan kata sandi tidak kosong berhasil sebagai pemilik organisasi kecuali skenario uji memilih `invalid-credentials`, `throttled`, atau `network-failure`. Parameter `?next=` hanya diterima melalui `sanitizeLocalPath`, yang menolak URL eksternal, `//`, skema, backslash, serta `/admin`, `/mfa`, `/api`, dan `/_next`.
- **Deferred security enhancements:** pemeriksaan kredensial dengan kerja hash setara untuk email tidak dikenal, rate limiting terdistribusi 5 kegagalan per 15 menit per email dan IP, penundaan progresif, notifikasi keamanan, rotasi sesi cookie HttpOnly, timeout idle 30 menit, logout serta pencabutan sesi, dan audit log. Tidak ada endpoint pemeriksaan keberadaan email.
- **Unchanged existing requirements:** akun yang belum terverifikasi tidak memperoleh akses portal; sesi tidak aktif 30 menit berakhir; logout mencabut sesi; kegagalan berulang dibatasi dan dicatat.
- Akun Administrator tidak memperoleh sesi `/admin` melalui flow reguler; Administrator tetap memakai §4.

### 2.3 Lupa Password dan Reset

```mermaid
flowchart TD
    F_START([Lupa kata sandi?]) --> F_EMAIL[Input email]
    F_EMAIL --> F_FORMAT{"Format valid?"}
    F_FORMAT -- "Tidak" --> F_EMAIL
    F_FORMAT -- "Ya" --> F_SEND[Kirim tautan pemulihan]
    F_SEND --> F_RES{"Hasil?"}
    F_RES -- "throttled / cooldown" --> F_WAIT[Terlalu banyak percobaan dan hitung mundur]
    F_WAIT --> F_EMAIL
    F_RES -- "failure" --> F_ERR[Terjadi kesalahan. Silakan coba lagi.]
    F_ERR --> F_EMAIL
    F_RES -- "Diterima" --> F_ACK[Jika email terdaftar, tautan pemulihan akan dikirim.]
    F_ACK --> F_OPEN[Membuka tautan reset]
    F_OPEN --> F_VALID{"Validasi token"}
    F_VALID -- "expired / invalid / used" --> F_BAD[Tautan tidak valid atau telah kedaluwarsa dan Minta tautan baru]
    F_BAD --> F_EMAIL
    F_VALID -- "Valid" --> F_NEW[Buat kata sandi baru.]
    F_NEW --> F_POLICY{"Minimal 12 karakter dan konfirmasi cocok?"}
    F_POLICY -- "Tidak" --> F_NEW
    F_POLICY -- "Ya" --> F_SAVE[Simpan kata sandi]
    F_SAVE --> F_SAVE_RES{"Hasil?"}
    F_SAVE_RES -- "used / expired" --> F_BAD
    F_SAVE_RES -- "Berhasil" --> F_OK[Kata sandi berhasil diperbarui.]
    F_OK --> F_LOGIN([Kembali ke masuk; tanpa login otomatis])
```

- **Current MVP:** respons permintaan selalu sama; sukses memulai cooldown kirim ulang 60 detik. Token mock `mock-reset-valid` hanya dapat dipakai sekali, kemudian bernilai `used`.
- **Deferred security enhancements:** pembuatan token acak dengan masa berlaku 30 menit, penyimpanan hash token, konsumsi atomik, penggantian hash password, pencabutan seluruh sesi, notifikasi perubahan password, pengiriman email, rate limiting, dan audit.
- **Unchanged existing requirements:** respons tidak mengungkap keberadaan akun; tautan sekali pakai dan berbatas waktu; perubahan password mencabut sesi lain; Administrator tidak dapat melihat atau menetapkan password.

## 3. Flow Autentikasi Karyawan

### 3.1 Undangan untuk Akun Baru atau Akun yang Sudah Ada

```mermaid
flowchart TD
    I_START([Membuka link undangan]) --> I_RESOLVE{"Validasi undangan"}
    I_RESOLVE -- "expired / used / cancelled / invalid" --> I_INVALID[Tautan tidak valid atau telah kedaluwarsa; minta undangan baru ke pemilik organisasi]
    I_INVALID --> I_END_NO([Tanpa membership])
    I_RESOLVE -- "Valid" --> I_SUMMARY[Undangan bergabung sebagai Karyawan: organisasi, pengundang, email tersamar, peran Karyawan, masa berlaku]
    I_SUMMARY --> I_CHOICE{"Pilihan penerima"}
    I_CHOICE -- "Buat akun" --> I_VERIFY[Verifikasi email tujuan undangan; email terkunci]
    I_VERIFY --> I_VERIFY_OK{"Tautan verifikasi valid?"}
    I_VERIFY_OK -- "Tidak" --> I_VERIFY
    I_VERIFY_OK -- "Ya" --> I_PROFILE[Profil, kata sandi, dan persetujuan; tanpa pilihan ruang kerja]
    I_PROFILE --> I_DECIDE
    I_CHOICE -- "Masuk" --> I_LOGIN[Login dua langkah §2.2 dengan konteks undangan]
    I_LOGIN --> I_DECIDE{"Terima undangan atau Tolak undangan"}
    I_DECIDE -- "Tolak" --> I_REJECT[Undangan ditolak; tanpa membership]
    I_DECIDE -- "Terima" --> I_ACCEPT{"Hasil penerimaan"}
    I_ACCEPT -- "emailMismatch" --> I_SWITCH[Akun tidak sesuai dengan undangan; Ganti akun]
    I_SWITCH --> I_CHOICE
    I_ACCEPT -- "authenticationRequired" --> I_LOGIN
    I_ACCEPT -- "seatLimit / planInactive / alreadyMember" --> I_BLOCK[Pesan konflik kursi, paket, atau organisasi lain]
    I_BLOCK --> I_END_NO
    I_ACCEPT -- "expired / used / cancelled" --> I_INVALID
    I_ACCEPT -- "success" --> I_JOINED[Undangan diterima; bergabung sebagai Karyawan dengan izin yang ditetapkan]
    I_JOINED --> I_STATUS([Status akses organisasi])
```

- **Current MVP:** tidak ada pemeriksaan keberadaan akun; penerima memilih sendiri **Buat akun** atau **Masuk**. Akun baru memakai mode registrasi `invitation` dengan urutan `verification → profile → success`; email terkunci pada email undangan dan tidak dapat diubah. Invitee **tidak pernah** memilih ruang kerja perusahaan atau pribadi dan tidak membuat organisasi. Tidak ada pemilih peran; peran selalu Karyawan dengan izin yang ditetapkan pengundang. Fixture mock: `mock-invite-valid`, `mock-invite-seat-limit`, `mock-invite-plan-inactive`, `mock-invite-expired`, `mock-invite-used`, `mock-invite-cancelled`; email undangan `karyawan.undangan@contoh.com`.
- **Deferred security enhancements:** hash token undangan, masa berlaku 7 hari, pemeriksaan ulang saat penerimaan (status `Pending`, organisasi dan paket aktif, kursi, satu organisasi aktif per Karyawan), transaksi atomik konsumsi undangan dan membership, idempotensi pada percobaan ulang atau race, penyimpanan konteks undangan di server melewati verifikasi, reset, dan login, serta audit.
- **Unchanged existing requirements:** link undangan terikat pada email tujuan; tidak ada membership sebelum penerimaan eksplisit; penolakan dicatat `Rejected`; seat dan aturan paket Professional/Enterprise tetap berlaku ([05-Membership-Organization.md](./05-Membership-Organization.md)). **Penegakan membership tetap merupakan persyaratan backend.**

### 3.2 Login, Lupa Password, Sesi, dan Logout Karyawan

Karyawan memakai login dua langkah §2.2 dan pemulihan §2.3 tanpa perbedaan. Setelah login, `nextAction` mengarah ke konteks undangan bila ada, atau ke status akses organisasi. Cabang MFA Karyawan opsional pada diagram lama **ditunda** (§5.3) dan tidak ditampilkan di UI; data `mfaEnabled` yang ada tidak dihapus.

## 4. Flow Autentikasi Administrator

> **Unchanged existing requirements.** Bagian ini tidak berubah oleh revisi 6 Desember 2026. Penundaan MFA pengguna reguler tidak mengurangi MFA wajib, pemeriksaan risiko, autentikasi ulang, atau kontrol sesi Administrator.

### 4.1 Login Administrator, MFA, dan Pemeriksaan Keamanan

```mermaid
flowchart TD
    UA_START([Portal Administrator]) --> UA_INPUT[Input email dan password Administrator]
    UA_INPUT --> UA_SUBMIT[Kirim kredensial login]
    UA_SUBMIT --> UA_VALID{"Kredensial valid dan akun aktif?"}

    UA_VALID -- "Tidak" --> UA_FAILED[Catat hasil login gagal]
    UA_FAILED --> UA_RISK{"Terindikasi brute force atau aktivitas mencurigakan?"}
    UA_RISK -- "Ya" --> UA_BLOCK[Blokir sementara, cabut sesi berisiko, dan kirim notifikasi keamanan]
    UA_BLOCK --> UA_END_BLOCK([Akses ditolak])
    UA_RISK -- "Tidak" --> UA_FORGOT{"Administrator memilih lupa password?"}
    UA_FORGOT -- "Tidak" --> UA_INPUT
    UA_FORGOT -- "Ya" --> UA_RESET[Masuk ke flow lupa password Administrator]

    UA_VALID -- "Ya" --> UA_MFA[Input kode MFA wajib]
    UA_MFA --> UA_MFA_VALID{"Kode MFA valid dan belum kedaluwarsa?"}
    UA_MFA_VALID -- "Tidak" --> UA_MFA_RETRY[Catat kegagalan dan minta kode MFA kembali]
    UA_MFA_RETRY --> UA_MFA
    UA_MFA_VALID -- "Ya" --> UA_DEVICE[Validasi perangkat, IP, lokasi, dan kebijakan sesi]
    UA_DEVICE --> UA_DEVICE_RISK{"Perangkat atau lokasi berisiko?"}
    UA_DEVICE_RISK -- "Ya" --> UA_BLOCK
    UA_DEVICE_RISK -- "Tidak" --> UA_LOG[Catat waktu, hasil login, perangkat, dan IP]
    UA_LOG --> UA_SESSION[Buat sesi Administrator]
    UA_SESSION --> UA_DASHBOARD[Masuk ke Dashboard Operasional]

    UA_DASHBOARD --> UA_STATE{"Kondisi sesi?"}
    UA_STATE -- "Aktif" --> UA_DASHBOARD
    UA_STATE -- "Tidak aktif 30 menit" --> UA_TIMEOUT[Akhiri sesi otomatis]
    UA_STATE -- "Logout" --> UA_LOGOUT[Cabut sesi dan token Administrator]
    UA_TIMEOUT --> UA_LOGIN_AGAIN([Harus login dan MFA kembali])
    UA_LOGOUT --> UA_END([Selesai])

    classDef terminal fill:#1f6fd1,color:#fff,stroke:#1556a8,stroke-width:2px;
    classDef process fill:#438fe6,color:#fff,stroke:#2875c7,stroke-width:1.5px;
    classDef decision fill:#1761cf,color:#fff,stroke:#104ba3,stroke-width:2px;
    class UA_START,UA_END_BLOCK,UA_LOGIN_AGAIN,UA_END terminal;
    class UA_INPUT,UA_SUBMIT,UA_FAILED,UA_BLOCK,UA_RESET,UA_MFA,UA_MFA_RETRY,UA_DEVICE,UA_LOG,UA_SESSION,UA_DASHBOARD,UA_TIMEOUT,UA_LOGOUT process;
    class UA_VALID,UA_RISK,UA_FORGOT,UA_MFA_VALID,UA_DEVICE_RISK,UA_STATE decision;
```

### 4.2 Lupa Password Administrator

```mermaid
flowchart TD
    UAF_START([Pilih Lupa Password]) --> UAF_EMAIL[Input email Administrator]
    UAF_EMAIL --> UAF_VALIDATE[Validasi akun Administrator secara internal]
    UAF_VALIDATE --> UAF_EXISTS{"Akun valid dan aktif?"}
    UAF_EXISTS -- "Tidak" --> UAF_GENERIC[Tampilkan respons umum tanpa mengungkap status akun]
    UAF_GENERIC --> UAF_END_GENERIC([Selesai])
    UAF_EXISTS -- "Ya" --> UAF_SEND[Kirim link reset sekali pakai dan berbatas waktu]
    UAF_SEND --> UAF_OPEN[Administrator membuka link]
    UAF_OPEN --> UAF_TOKEN{"Token valid, belum digunakan, dan belum kedaluwarsa?"}
    UAF_TOKEN -- "Tidak" --> UAF_INVALID[Tampilkan link tidak valid atau kedaluwarsa]
    UAF_INVALID --> UAF_START
    UAF_TOKEN -- "Ya" --> UAF_NEW[Input password baru dan konfirmasi]
    UAF_NEW --> UAF_POLICY{"Password valid dan sesuai konfirmasi?"}
    UAF_POLICY -- "Tidak" --> UAF_NEW
    UAF_POLICY -- "Ya" --> UAF_SAVE[Simpan password baru dan tandai token telah digunakan]
    UAF_SAVE --> UAF_REVOKE[Cabut seluruh sesi Administrator yang aktif]
    UAF_REVOKE --> UAF_NOTIFY[Kirim notifikasi keamanan dan catat audit log]
    UAF_NOTIFY --> UAF_LOGIN([Kembali ke login dan MFA wajib])

    classDef terminal fill:#1f6fd1,color:#fff,stroke:#1556a8,stroke-width:2px;
    classDef process fill:#438fe6,color:#fff,stroke:#2875c7,stroke-width:1.5px;
    classDef decision fill:#1761cf,color:#fff,stroke:#104ba3,stroke-width:2px;
    class UAF_START,UAF_END_GENERIC,UAF_LOGIN terminal;
    class UAF_EMAIL,UAF_VALIDATE,UAF_GENERIC,UAF_SEND,UAF_OPEN,UAF_INVALID,UAF_NEW,UAF_SAVE,UAF_REVOKE,UAF_NOTIFY process;
    class UAF_EXISTS,UAF_TOKEN,UAF_POLICY decision;
```

## 5. Aturan Autentikasi Bersama

### 5.1 Unchanged existing requirements

1. Password tidak pernah disimpan dalam bentuk asli; hashing adaptif (Argon2id, bcrypt, atau setara).
2. Respons registrasi, login, dan lupa password tidak boleh mengungkap apakah suatu email terdaftar.
3. Link verifikasi dan reset password hanya dapat digunakan oleh penerima, memiliki masa berlaku terbatas, dan tidak dapat digunakan ulang.
4. Perubahan password mencabut sesi lain yang masih aktif.
5. Sesi yang tidak aktif selama 30 menit berakhir otomatis.
6. Percobaan login gagal berulang dikenai rate limiting dan penguncian sementara tanpa mengunci akun hanya karena pihak lain memasukkan emailnya.
7. Login, logout, reset password, kegagalan autentikasi, dan pemblokiran dicatat pada audit log tanpa menyimpan password atau token asli.
8. Link undangan Karyawan tetap terikat pada email tujuan ketika penerima harus melakukan registrasi atau login.
9. Administrator tidak dapat melihat atau menetapkan password User Induk, Karyawan, maupun pengguna individu.
10. **MFA wajib untuk Administrator**, beserta autentikasi ulang, kontrol risiko, dan persetujuan Administrator kedua untuk tindakan berisiko tinggi (§4, [07-Administrator-Flow.md](./07-Administrator-Flow.md)).

### 5.2 Current MVP (prototipe frontend dengan mock adapter)

1. Registrasi bertahap email → verifikasi → profil → ruang kerja → selesai; invitee memakai verifikasi → profil → selesai.
2. Respons publik seragam; mock tidak memiliki logika pencarian keberadaan email.
3. Status UI: kosong, validasi field, memproses (tombol nonaktif dan submit ganda memakai permintaan yang sama), berhasil, `failure`, `throttled` dengan hitung mundur, `expired`, `invalid`, `used`, `emailMismatch`, dan `accessDenied`.
4. Kata sandi tidak dipersistenkan; token mentah tidak disimpan; draft nonrahasia bertahan saat kembali atau dimuat ulang di tab yang sama.
5. Banner prototipe: “Mode prototipe: autentikasi disimulasikan dan belum terhubung ke server.”
6. Mock tidak mengeluarkan cookie. `proxy.ts` tetap menganggap pengguna belum masuk pada `/dashboard`, `/organization/*`, dan `/subscription`, sehingga tujuan perusahaan tidak dapat didemokan ujung-ke-ujung. `/workspace/access-status` tidak dilindungi proxy dan menampilkan sesi mock saja. Tidak ada cookie palsu atau bypass guard.
7. Route `/mfa/setup` dan `/mfa/challenge` tetap placeholder tanpa perubahan dan tidak ditautkan dari navigasi reguler.

### 5.3 Deferred security enhancements (follow-up backend, belum dijadwalkan)

1. Skema Prisma dan migration: status verifikasi dan onboarding user, sesi registrasi, token, consent, sesi, invitation, dan `PersonalWorkspace`.
2. Modul NestJS auth/users/organizations/workspaces: hashing password, pengiriman email transaksional, siklus token verifikasi dan reset (hash, 30 menit, sekali pakai, konsumsi atomik), cookie sesi HttpOnly/Secure/SameSite, CSRF, `GET /auth/me`, rotasi dan pencabutan sesi.
3. Rate limiting dan lockout terdistribusi (login 5 kegagalan per 15 menit per email dan IP; batas begin, resend, dan recovery), respons `429` generik dengan `Retry-After`.
4. Penerimaan undangan transaksional dengan pemeriksaan kursi dan paket, idempotensi, resolver tujuan dan hak akses di server, serta audit seluruh event onboarding.
5. Adapter API nyata dipasang melalui batas adapter Lane 0.
6. **MFA pengguna reguler** (setup authenticator, QR, OTP, recovery code, gerbang login User Induk, MFA opsional Karyawan) dipindahkan ke roadmap dan tidak dikerjakan pada lane mana pun di milestone ini. Struktur data MFA yang ada tidak dihapus.

### 5.4 New individual-user requirements

1. Pengguna individu memiliki satu ruang kerja pribadi minimal (`AuthContext.kind = 'personal'`) tanpa organisasi, membership, atau `role` perusahaan (`AuthUser.role = null`).
2. Tujuan setelah registrasi atau login adalah `/workspace/access-status` yang hanya menampilkan status akses. Kemampuan `documents`, `billing`, dan `paidFeatures` bernilai `false`.
3. Endpoint organisasi menolak konteks pribadi; konteks pribadi tidak boleh dipakai sebagai pengganti `EMPLOYEE` atau `ORGANIZATION_OWNER`.
4. Dokumen pribadi, langganan pribadi, dan penagihan pribadi adalah cakupan masa depan terpisah ([Use Case Individu](../02-Use-Case/Individual.md)).

## 6. Status dan Hasil Akhir

| Proses | Status / Hasil |
| --- | --- |
| Langkah registrasi (kontrak) | `email` → `verification` → `profile` → `workspace` → `success`; invitee: `verification` → `profile` → `success` |
| Registrasi User Induk | Akun aktif dengan konteks organisasi `ORGANIZATION_OWNER`; tindakan berikutnya pemilihan paket. Pada milestone ini hanya mock |
| Registrasi pengguna individu | Akun aktif dengan konteks pribadi; tindakan berikutnya status akses pribadi; tanpa hak berbayar. Pada milestone ini hanya mock |
| Registrasi Karyawan melalui undangan | Akun aktif dengan konteks `none` → membership aktif hanya setelah undangan diterima |
| Undangan Karyawan | `Pending`, `Used`, `Rejected`, `Expired`, atau `Cancelled` ([05 §9.1](./05-Membership-Organization.md#91-status-invitation)) |
| Login berhasil | Sesi aktif sesuai konteks dan hak akses; pada milestone ini sesi mock tanpa cookie |
| Login gagal atau dibatasi | Pesan umum `Email atau kata sandi tidak sesuai.` atau `Terlalu banyak percobaan. Coba lagi nanti.` |
| Reset password | Token digunakan satu kali, password diperbarui, sesi lama dicabut (backend kelak); UI kembali ke halaman masuk |
| Session timeout | Sesi berakhir dan pengguna harus login kembali (backend kelak) |

## 7. Jejak Perubahan Persyaratan

### 7.1 Registrasi User Induk (CR-AUTH-01)

| Sebelum (versi 1.0, 19 November 2026) | Sesudah (6 Desember 2026) | Rujukan |
| --- | --- | --- |
| Satu form: nama lengkap, email, password, konfirmasi, lalu nama perusahaan, **NPWP, alamat, dan nomor telepon** wajib | Email → verifikasi → profil → ruang kerja. **Hanya nama perusahaan** yang wajib saat registrasi | AUTH-K1; [UI-01](../02-Use-Case/Organization-Owner.md) |
| NPWP, alamat, dan telepon perusahaan dikumpulkan saat registrasi | **Dipindahkan** ke pelengkapan profil perusahaan setelah registrasi (Settings/profil organisasi, UI-04.01 untuk data dokumen); kolom tetap ada dan opsional di `organization_profiles` | AUTH-K1; [Data Dictionary §4](../04-Database/Data-Dictionary.md) |
| Validasi format NPWP saat registrasi | Dipindahkan bersama field NPWP ke pelengkapan profil perusahaan | AUTH-K1 |
| Cabang publik “Email sudah digunakan?” mengarahkan ke login | Respons umum yang sama; arahan privat via email | Aturan §5.1 butir 2 |
| Akun dan perusahaan dibuat `Pending Verification` sebelum verifikasi | Verifikasi lebih dulu; akun dan konteks dibuat saat langkah selesai | AUTH-K4 |
| MFA wajib didaftarkan sebelum akun siap | Ditunda ke roadmap | AUTH-K3 |

### 7.2 Login, undangan, dan pemulihan

| Sebelum | Sesudah | Rujukan |
| --- | --- | --- |
| Email dan password dalam satu layar, lalu MFA | Dua langkah email → password; MFA reguler ditunda | AUTH-K3; UI-02 |
| Sistem memeriksa “Email tujuan sudah memiliki akun?” | Penerima memilih Buat akun atau Masuk; tanpa pemeriksaan keberadaan akun | UK-01.2 |
| Akun undangan baru mengisi nama dan password sebelum verifikasi | Verifikasi email tujuan lebih dulu, lalu profil | UK-01.2.E1 |
| MFA Karyawan opsional saat menerima undangan atau login | Ditunda | AUTH-K3 |
| Reset kembali ke “login dan MFA” | Reset kembali ke halaman masuk tanpa login otomatis | UI-03 |

### 7.3 Input yang belum tersedia

- URL dan versi **Ketentuan Layanan** serta **Kebijakan Privasi** (`AUTH_POLICIES` bernilai `null`). UI menampilkan “Dokumen Ketentuan Layanan dan Kebijakan Privasi belum tersedia.” Teks hukum dan tautan tidak boleh dikarang.
- Panjang maksimum password dan algoritma hash final di backend.
- Lingkungan backend, email, database, dan Redis untuk follow-up.

## 8. Referensi

- [Use Case User Induk](../02-Use-Case/Organization-Owner.md): `UI-01`, `UI-02`, dan `UI-03`.
- [Use Case Karyawan](../02-Use-Case/Employee.md): `UK-01` dan `UK-02`.
- [Use Case Pengguna Individu](../02-Use-Case/Individual.md): `UP-01` sampai `UP-04`.
- [Use Case Administrator](../02-Use-Case/Admin.md): `UA-01`.
- [Inventaris Layar Autentikasi](./08-Auth-Screen-Inventory.md).
- [Functional Requirements](../01-Requirements/Functional-Requirements.md): `FR-01`, `FR-02`, `FR-AUTH-01` sampai `FR-AUTH-10`, `FR-IND-01` sampai `FR-IND-04`.
- [Non-Functional Requirements](../01-Requirements/Non-Functional-Requirements.md): keamanan akun, MFA per aktor, sesi, rate limiting, password, audit log, dan `NFR-AUTH-01` sampai `NFR-AUTH-06`.
- [API Contract §8](../05-Architecture/API-Contract.md): kontrak autentikasi masa depan.
