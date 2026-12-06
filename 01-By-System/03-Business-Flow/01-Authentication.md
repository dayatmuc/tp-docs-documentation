# Authentication Business Flow — TP Docs (By System)

> **Status revisi — V2, 6 Desember 2026 (keputusan AUTH-V2-1 s/d AUTH-V2-6, [PRD §11.4](../01-Requirements/PRD.md#114-revisi-v2-6-desember-2026)).** V2 menggantikan sebagian keputusan revisi pertama di hari yang sama (AUTH-K1 s/d AUTH-K6, [PRD §11.1](../01-Requirements/PRD.md#111-log-keputusan)):
> - Registrasi publik **tidak lagi menunggu verifikasi email**. Urutannya **Email → Profil → Ruang kerja → Selesai**; tautan verifikasi dikirim di latar belakang.
> - Undangan Karyawan yang valid menjadi bukti alamat email.
> - Pengguna individu diarahkan ke `/dashboard`.
>
> Kebijakan lama “verifikasi sebelum profil” dicatat sebagai **superseded** di §7.4, bukan dihapus. Milestone saat ini tetap **prototipe frontend dengan mock adapter**: belum ada akun nyata, email, hashing, sesi cookie, rate limiting, atau penegakan keamanan di backend. Seluruh aturan keamanan di bawah tetap menjadi persyaratan rilis produksi dan **tidak boleh dianggap sudah diterapkan**. Alur Administrator pada §4 tidak berubah.

## 1. Tujuan dan Cakupan

Dokumen ini menjelaskan flow autentikasi untuk **User Induk**, **Karyawan**, **pengguna individu**, dan **Administrator**. Cakupannya meliputi registrasi, verifikasi email lewat tautan, login, undangan, lupa password, pengelolaan sesi, serta logout. Inventaris layar, copy, ikon, dan status UI dirinci pada [08-Auth-Screen-Inventory.md](./08-Auth-Screen-Inventory.md).

User Induk, Karyawan, dan pengguna individu memakai mekanisme akun yang sama. Perbedaannya:

| Aspek | User Induk | Karyawan | Pengguna individu | Administrator |
| --- | --- | --- | --- | --- |
| Sumber akun | Registrasi publik, memilih **Untuk perusahaan** | Registrasi melalui link undangan, atau akun yang sudah ada | Registrasi publik, memilih **Untuk individu** | Dibuat melalui proses internal platform |
| Data organisasi saat registrasi | **Hanya nama perusahaan** (berubah dari nama, NPWP, alamat, telepon; lihat §7.1) | Tidak membuat organisasi atau ruang kerja | Tidak membuat organisasi; konteks pribadi minimal | Tidak berlaku |
| Verifikasi email | Tautan dikirim di latar belakang; **tidak memblokir** registrasi (V2) | Undangan valid menjadi bukti alamat; tanpa langkah verifikasi terpisah (V2) | Sama dengan User Induk (V2) | Wajib sebelum akun digunakan (tidak berubah) |
| MFA | **Ditunda** (sebelumnya wajib) | **Ditunda** (sebelumnya opsional) | Tidak ada pada milestone ini | **Wajib — tidak berubah** |
| Tujuan setelah registrasi/login | Pemilihan paket atau status akses organisasi | Konteks undangan atau status akses organisasi | **`/dashboard`** (V2; tanpa hak dokumen atau penagihan) | Dashboard operasional Administrator |
| Lupa password mandiri | Ya | Ya | Ya | Ya |

### 1.1 Kategori status persyaratan

Setiap bagian autentikasi memakai empat kategori berikut:

| Kategori | Arti |
| --- | --- |
| **Current MVP** | Perilaku yang diwujudkan sekarang sebagai UI frontend di atas mock adapter yang mengikuti kontrak bersama (Lane A V2). Hasil mock tidak membuktikan keamanan. |
| **Deferred security enhancements** | Persyaratan keamanan yang tetap berlaku untuk produksi, tetapi implementasi backend-nya ditunda ke follow-up backend (lihat §5.3). |
| **Unchanged existing requirements** | Persyaratan lama yang tetap berlaku tanpa perubahan, termasuk seluruh kontrol Administrator. |
| **New individual-user requirements** | Persyaratan untuk pengguna individu dan konteks pribadi minimal. |

### 1.2 Kontrak frontend yang digunakan

UI tidak memanggil backend secara langsung. Struktur kode V2 (AUTH-V2-5):

- **Halaman route.** Setiap folder route auth hanya berisi `page.tsx`: halaman server tipis yang mengekspor `metadata` dan merender satu client. Contohnya `app/(auth)/register/page.tsx` → `RegisterClient` dari `features/auth/register-client.tsx`.
- **Client.** Logika client berada di `features/auth/*-client.tsx` (`register-client`, `login-client`, `verify-email-client`, `forgot-password-client`, `reset-password-client`, `invitation-client`).
- **Hook bersama.** Client memakai hook di `features/auth/shared/` (`useRegistrationSession`, `useAuthActions`, `useAuthSession`). Hook memanggil `AuthApiAdapter` dari `packages/contracts/src/auth.ts` melalui `getAuthAdapter()` / `AuthAdapterProvider`.
- **Adapter.** Implementasi default adalah mock adapter. Backend nyata kelak dipasang dengan mengganti adapter tanpa mengubah halaman.

| Konstanta `AUTH_CONFIG` | Nilai | Status |
| --- | --- | --- |
| `passwordMinLength` / `passwordMaxLength` | 12 / 128 karakter | Validasi klien sekarang; maksimum dan algoritma hash backend masih terbuka |
| `verificationTtlMinutes`, `resetTtlMinutes` | 30 menit | Ditampilkan di copy; masa berlaku ditegakkan backend kelak |
| `resendCooldownSeconds` | 60 detik | Cooldown UI dari mock; pembatasan nyata di backend kelak |
| `invitationTtlDays` | 7 hari | Kontrak backend kelak |
| `loginFailureLimit` / `loginFailureWindowMinutes` | 5 kegagalan / 15 menit | **Hanya kontrak**; UI menampilkan status `throttled` dari adapter, tanpa penghitung atau lockout di klien |
| `sessionMode`, `sessionEndpoint` | `cookie`, `/auth/me` | Pilihan kontrak; belum ada cookie atau handler `/auth/me` |

Hasil adapter (`AuthResult`) dibedakan menjadi:

- `success`, `validation`, dan `failure` (`network`/`unknown`).
- `throttled` (`retryAfterSeconds`).
- `expired`, `invalid` (`token`/`credentials`/`cancelled`/`state`), dan `used`.
- `emailMismatch`.
- `accessDenied` (`authenticationRequired`, `seatLimit`, `planInactive`, `alreadyMember`, `forbidden`, dan alasan lain yang ditetapkan handoff Lane A).

Sejak V2, `verificationRequired` **bukan lagi gerbang universal** untuk profil, ruang kerja, penyelesaian registrasi, atau tujuan login biasa. Status verifikasi email (`emailVerified`) terpisah dari langkah registrasi. Hasil registrasi, login, dan pemulihan publik **tidak memuat penanda keberadaan akun**.

## 2. Flow Autentikasi Pengguna Reguler (User Induk dan Pengguna Individu)

### 2.1 Registrasi Progresif dan Pilihan Ruang Kerja

Urutan langkah publik V2: **Email → Profil (nama, kata sandi, persetujuan) → Ruang kerja (perusahaan dengan nama saja, atau individu) → Selesai → Lanjutkan**. Verifikasi email tidak termasuk dalam urutan langkah atau indikator progres.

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
    R_BEGIN_RES -- "Diterima, respons umum yang sama untuk semua email" --> R_PROFILE[Mari berkenalan: nama lengkap, kata sandi, konfirmasi, persetujuan]
    R_BEGIN -. "Latar belakang: kirim tautan verifikasi" .-> R_MAIL[(Email verifikasi)]

    R_PROFILE --> R_PROFILE_OK{"Valid? Kata sandi minimal 12 dan persetujuan dicentang"}
    R_PROFILE_OK -- "Tidak" --> R_PROFILE_ERR[Pesan per field; kata sandi tidak disimpan]
    R_PROFILE_ERR --> R_PROFILE
    R_PROFILE_OK -- "Kembali / ubah email" --> R_EMAIL
    R_PROFILE_OK -- "Ya" --> R_WS[Pilih ruang kerja Anda.]

    R_WS --> R_WS_KIND{"Pilihan?"}
    R_WS_KIND -- "Belum dipilih" --> R_WS_ERR[Pilih salah satu ruang kerja]
    R_WS_ERR --> R_WS
    R_WS_KIND -- "Untuk perusahaan" --> R_COMPANY[Input nama perusahaan saja]
    R_WS_KIND -- "Untuk individu" --> R_PERSONAL[Konteks pribadi tanpa organisasi dan membership]
    R_COMPANY --> R_COMPLETE[Selesaikan registrasi dengan idempotency key]
    R_PERSONAL --> R_COMPLETE
    R_COMPLETE --> R_COMPLETE_RES{"Berhasil?"}
    R_COMPLETE_RES -- "Tidak" --> R_RETRY[Pesan umum; coba lagi tanpa duplikasi]
    R_RETRY --> R_WS
    R_COMPLETE_RES -- "Ya, emailVerified boleh masih false" --> R_DONE([Akun Anda siap!])
    R_DONE --> R_NEXT{"Lanjutkan: nextAction"}
    R_NEXT -- "Perusahaan: selectPlan / akses organisasi" --> R_PLAN[Halaman langganan atau status akses organisasi]
    R_NEXT -- "Individu" --> R_DASH["/dashboard tanpa hak dokumen atau penagihan"]
```

Aturan langkah:

1. **Email.** Validasi format lokal (`EmailSchema`). Permintaan yang diterima selalu menghasilkan respons dan layar yang sama, baik email sudah terdaftar maupun belum. Arahan untuk pemilik akun yang sudah ada (masuk atau pemulihan) hanya dikirim secara privat ke kotak masuk, bukan ditampilkan di layar. Mock mengirim tautan verifikasi **di latar belakang** dan langsung melanjutkan ke profil. Tidak ada layar blokir “periksa email”.
2. **Profil.** Field: nama lengkap (2–100 karakter), kata sandi (12–128), konfirmasi, dan persetujuan wajib **Saya menyetujui Ketentuan Layanan dan Kebijakan Privasi** yang tidak dicentang secara default. Profil tidak lagi menunggu verifikasi email. Mengubah email (kembali ke langkah email) membatalkan bukti verifikasi lama, mengirim tautan baru di latar belakang, lalu kembali ke profil tanpa gerbang tambahan. URL dan versi dokumen kebijakan adalah input yang masih harus diberikan (§7.3).
3. **Ruang kerja.** **Untuk perusahaan** hanya meminta **Nama perusahaan** (2–120 karakter); field tambahan seperti NPWP atau alamat dibuang oleh skema. **Untuk individu** membuat konteks pribadi tanpa organisasi, membership, atau peran perusahaan. Invitee tidak pernah melihat langkah ini.
4. **Selesai.** “Akun Anda siap!” menampilkan perusahaan dan peran Pemilik organisasi, atau ruang kerja pribadi. Pemberitahuan tenang “Tautan verifikasi telah dikirim ke email Anda.” boleh ditampilkan. `emailVerified` dapat tetap `false` setelah registrasi selesai, dan mock **tidak** menandai setiap akun publik terverifikasi. Tujuan berikutnya berasal dari `AuthNextAction` dan diubah menjadi path lokal aman oleh `resolveAuthNextAction`. Pengguna individu diarahkan ke `/dashboard`. Registrasi tidak memberi paket berbayar, kuota, atau hak dokumen apa pun.

Navigasi kembali mempertahankan data nonrahasia (email, nama, pilihan ruang kerja). Akses langsung ke URL langkah dijepit ke langkah terjauh yang diizinkan draft. Kata sandi hanya berada di state komponen client dan satu panggilan `saveProfile`; kata sandi tidak disimpan di hook, adapter, `sessionStorage`, URL, atau telemetry. Draft mock tersimpan di `sessionStorage` tab yang sama dan hilang saat tab ditutup. Draft lama yang masih bertanda langkah verifikasi dinormalisasi atau dibatalkan secara aman. Perilaku ini khusus prototipe dan bukan keamanan lintas tab atau server.

#### 2.1.1 Verifikasi Email melalui Tautan (landing mandiri)

`/verify-email` hanya menerima tautan yang dikirim lewat email. Halaman ini **bukan** langkah registrasi.

```mermaid
flowchart TD
    V_OPEN([Membuka tautan dari email]) --> V_VALIDATING[Memverifikasi tautan]
    V_VALIDATING --> V_RES{"Status token?"}
    V_RES -- "Valid" --> V_OK[Email berhasil diverifikasi. Alamat email Anda berhasil diverifikasi.]
    V_RES -- "expired / invalid / used" --> V_BAD[Tautan tidak valid atau telah kedaluwarsa.]
    V_RES -- "failure" --> V_ERR[Terjadi kesalahan. Silakan coba lagi.]
    V_OK --> V_NEXT{"Draft registrasi masih berjalan?"}
    V_NEXT -- "Ya" --> V_STEP[Lanjutkan ke langkah yang diizinkan draft]
    V_NEXT -- "Sudah selesai" --> V_DEST[Tujuan sesi; registrasi tidak diulang]
    V_NEXT -- "Tidak ada di perangkat ini" --> V_LOGIN[Masuk]
    V_BAD --> V_RETRY[Kirim ulang bila didukung, atau masuk]
    V_ERR --> V_RETRY
```

- **Current MVP:** status `validating`, `verified`, `expired`, `invalid`, `used`, dan `error`, dengan tombol **Lanjutkan**. Verifikasi yang terlambat memperbarui draft, akun, atau sesi mock tanpa mengembalikan registrasi yang sudah selesai ke awal dan tanpa membuat ulang ruang kerja. Halaman tidak bergantung pada draft di memori perangkat yang sama; token yang tidak dikenal menghasilkan status `invalid` secara jujur. Copy instruksi: “Gunakan tautan di email untuk memverifikasi alamat email Anda.” Tidak ada instruksi untuk memverifikasi sebelum melanjutkan profil.
- **Deferred security enhancements:** token acak dengan masa berlaku 30 menit, hash token, sekali pakai, terikat generasi email, pembatalan saat email diubah, perlindungan replay, dan konsumsi melalui POST eksplisit (bukan efek samping GET dari pemindai email). Pengingat verifikasi di dalam aplikasi adalah follow-up backend/portal. **Tidak ada banner portal** pada milestone ini.
- **Superseded:** layar “Periksa email Anda.” sebagai langkah wajib sebelum profil (§7.4).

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
    L_NEXT -- "dashboard / akses organisasi / redirect aman" --> L_DEST([Tujuan lokal aman])
```

- **Current MVP:** email dan kata sandi berada di dua layar. Layar kata sandi menampilkan email beserta **Ubah email**, tombol tampil/sembunyikan, dan tautan **Lupa kata sandi?**. Mengubah email mengosongkan kata sandi. Email yang belum terverifikasi tidak memblokir tujuan login biasa (V2). Login mock dengan email valid dan kata sandi tidak kosong berhasil, kecuali skenario uji memilih `invalid-credentials`, `throttled`, atau `network-failure`. Parameter `?next=` hanya diterima melalui `sanitizeLocalPath`, yang menolak URL eksternal, `//`, skema, backslash, serta `/admin`, `/mfa`, `/api`, dan `/_next`.
- **Deferred security enhancements:**
  - pemeriksaan kredensial dengan kerja hash setara untuk email tidak dikenal;
  - rate limiting terdistribusi 5 kegagalan per 15 menit per email dan IP, penundaan progresif, dan notifikasi keamanan;
  - rotasi sesi cookie HttpOnly, timeout idle 30 menit, logout, dan pencabutan sesi;
  - audit log;
  - kebijakan produksi yang mengizinkan sesi reguler belum terverifikasi sambil tetap menegakkan entitlement terlindungi.

  Tidak ada endpoint pemeriksaan keberadaan email.
- **Unchanged existing requirements:** sesi tidak aktif 30 menit berakhir; logout mencabut sesi; kegagalan berulang dibatasi dan dicatat.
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

- **Current MVP:** respons permintaan selalu sama, dan sukses memulai cooldown kirim ulang 60 detik. Token reset mock yang valid hanya dapat dipakai sekali, kemudian bernilai `used`. Perilaku ini tidak berubah di V2.
- **Deferred security enhancements:** pembuatan token acak dengan masa berlaku 30 menit, penyimpanan hash token, konsumsi atomik, penggantian hash password, pencabutan seluruh sesi, notifikasi perubahan password, pengiriman email, rate limiting, dan audit.
- **Unchanged existing requirements:** respons tidak mengungkap keberadaan akun; tautan sekali pakai dan berbatas waktu; perubahan password mencabut sesi lain; Administrator tidak dapat melihat atau menetapkan password.

## 3. Flow Autentikasi Karyawan

### 3.1 Undangan untuk Akun Baru atau Akun yang Sudah Ada

```mermaid
flowchart TD
    I_START([Membuka link undangan]) --> I_RESOLVE{"Kapabilitas undangan valid dan email terikat?"}
    I_RESOLVE -- "expired / used / cancelled / invalid" --> I_INVALID[Tautan tidak valid atau telah kedaluwarsa; minta undangan baru ke pemilik organisasi]
    I_INVALID --> I_END_NO([Tanpa membership])
    I_RESOLVE -- "Valid" --> I_SUMMARY[Undangan bergabung sebagai Karyawan: organisasi, pengundang, email tersamar, peran Karyawan, masa berlaku]
    I_SUMMARY --> I_CHOICE{"Pilihan penerima"}
    I_CHOICE -- "Buat akun" --> I_PROFILE[Profil, kata sandi, dan persetujuan; email terikat dan terkunci; tanpa langkah verifikasi terpisah dan tanpa ruang kerja]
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
    I_ACCEPT -- "success" --> I_JOINED[Undangan diterima; membership mock dari undangan dengan izin yang ditetapkan]
    I_JOINED --> I_STATUS([Tujuan organisasi yang ada])
```

- **Current MVP:**
  - Tidak ada pemeriksaan keberadaan akun; penerima memilih sendiri **Buat akun** atau **Masuk**.
  - **Undangan valid yang terikat pada email tujuan menjadi bukti alamat** (AUTH-V2-2). Akun baru memakai mode registrasi `invitation` dengan urutan **profil → selesai**, tanpa langkah verifikasi email terpisah. Email terkunci pada email undangan.
  - Sekadar membuka tautan yang sembarang, kedaluwarsa, dibatalkan, atau terpakai tidak membuktikan apa pun. Bukti undangan terpisah dari `emailVerified` registrasi publik.
  - Invitee **tidak pernah** memilih ruang kerja perusahaan atau pribadi dan tidak membuat organisasi.
  - Tidak ada pemilih peran; peran selalu Karyawan dengan izin yang ditetapkan pengundang.
  - Fixture dan skenario mock mengikuti handoff Lane A V2.
- **Deferred security enhancements:**
  - hash token undangan, masa berlaku 7 hari, dan pengikatan token ke email tujuan di backend;
  - pemeriksaan ulang saat penerimaan: status `Pending`, organisasi dan paket aktif, kursi, dan satu organisasi aktif per Karyawan;
  - transaksi atomik konsumsi undangan dan membership, dengan idempotensi pada percobaan ulang atau race;
  - penyimpanan konteks undangan di server melewati reset dan login;
  - audit.
- **Unchanged existing requirements:** link undangan terikat pada email tujuan; tidak ada membership sebelum penerimaan eksplisit; penolakan dicatat `Rejected`; pemeriksaan ketidakcocokan email, validitas, replay, kursi, paket, dan izin tetap berlaku ([05-Membership-Organization.md](./05-Membership-Organization.md)). **Penegakan membership tetap merupakan persyaratan backend.**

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
3. Link verifikasi dan reset password hanya dapat digunakan oleh penerima, memiliki masa berlaku terbatas, dan tidak dapat digunakan ulang. Mengubah email membatalkan bukti verifikasi lama.
4. Perubahan password mencabut sesi lain yang masih aktif.
5. Sesi yang tidak aktif selama 30 menit berakhir otomatis.
6. Percobaan login gagal berulang dikenai rate limiting dan penguncian sementara tanpa mengunci akun hanya karena pihak lain memasukkan emailnya.
7. Login, logout, reset password, kegagalan autentikasi, dan pemblokiran dicatat pada audit log tanpa menyimpan password atau token asli.
8. Link undangan Karyawan tetap terikat pada email tujuan ketika penerima harus melakukan registrasi atau login.
9. Administrator tidak dapat melihat atau menetapkan password User Induk, Karyawan, maupun pengguna individu.
10. **MFA wajib untuk Administrator**, beserta autentikasi ulang, kontrol risiko, dan persetujuan Administrator kedua untuk tindakan berisiko tinggi (§4, [07-Administrator-Flow.md](./07-Administrator-Flow.md)).

### 5.2 Current MVP (prototipe frontend dengan mock adapter)

1. Registrasi publik **Email → Profil → Ruang kerja → Selesai**. Invitee: **Profil → Selesai**. Verifikasi email tidak menjadi langkah atau gerbang.
2. Tautan verifikasi dikirim mock di latar belakang. `/verify-email` adalah landing mandiri untuk tautan email; verifikasi terlambat tidak mengulang registrasi yang sudah selesai.
3. Respons publik seragam; mock tidak memiliki logika pencarian keberadaan email.
4. Status UI:
   - kosong dan validasi field;
   - memproses (tombol nonaktif; submit ganda memakai permintaan yang sama) dan berhasil;
   - `failure` dan `throttled` dengan hitung mundur;
   - `expired`, `invalid`, dan `used`;
   - `emailMismatch` dan `accessDenied`.
5. Kata sandi tidak dipersistenkan; token mentah tidak disimpan; draft nonrahasia bertahan saat kembali atau dimuat ulang di tab yang sama.
6. Tata letak terbagi: panel merek di kiri pada desktop dan disembunyikan pada mobile; formulir di kanan dengan ikon Lucide di atas setiap judul ([08-Auth-Screen-Inventory.md](./08-Auth-Screen-Inventory.md)).
7. Mock tidak mengeluarkan cookie. `proxy.ts` tetap menganggap pengguna belum masuk pada `/dashboard`, `/organization/*`, dan `/subscription`, sehingga **Lanjutkan** ke `/dashboard` atau tujuan perusahaan dapat dialihkan ke `/login?next=…`. Intensi tujuan diuji pada tingkat href/navigasi; tidak ada cookie palsu atau bypass proxy.
8. Route `/mfa/setup` dan `/mfa/challenge` tetap placeholder tanpa perubahan dan tidak ditautkan dari navigasi reguler.
9. Tidak ada banner atau pengingat verifikasi di portal.

### 5.3 Deferred security enhancements (follow-up backend, belum dijadwalkan)

1. **Skema Prisma dan migration:** status verifikasi user, sesi registrasi, token, consent, sesi, invitation, dan konteks pribadi.
2. **Modul NestJS auth/users/organizations/workspaces:**
   - hashing password dan pengiriman email transaksional;
   - siklus token verifikasi dan reset: hash, 30 menit, sekali pakai, konsumsi atomik, generasi email, dan anti-replay;
   - cookie sesi HttpOnly/Secure/SameSite, CSRF, `GET /auth/me`, rotasi dan pencabutan sesi.
3. **Rate limiting dan lockout terdistribusi:** login 5 kegagalan per 15 menit per email dan IP, serta batas begin, resend, dan recovery. Respons `429` generik dengan `Retry-After`.
4. **Penerimaan undangan transaksional:** pengikatan token ke email, pemeriksaan kursi dan paket, idempotensi, resolver tujuan dan hak akses di server, serta audit seluruh event onboarding.
5. **Kebijakan sesi untuk akun belum terverifikasi:** produksi harus mengizinkan sesi reguler yang belum terverifikasi (V2) sambil tetap menegakkan entitlement terlindungi.
6. **Pengingat verifikasi di dalam aplikasi** (follow-up backend/portal).
7. **Adapter API nyata** dipasang melalui batas adapter bersama.
8. **MFA pengguna reguler** dipindahkan ke roadmap dan tidak dikerjakan pada lane mana pun di milestone ini: setup authenticator, QR, OTP, recovery code, gerbang login User Induk, dan MFA opsional Karyawan. Struktur data MFA yang ada tidak dihapus.

### 5.4 New individual-user requirements

1. Pengguna individu memiliki konteks pribadi minimal (`AuthContext.kind = 'personal'`) tanpa organisasi, membership, atau `role` perusahaan (`AuthUser.role = null`).
2. Tujuan setelah registrasi atau login adalah **`/dashboard`** (AUTH-V2-3). Tidak ada route `/workspace/access-status`, route group `app/(personal)`, atau landing pribadi pengganti. Tujuan `/dashboard` **tidak** memberi hak dokumen, penagihan, atau fitur berbayar.
3. Endpoint organisasi menolak konteks pribadi; konteks pribadi tidak boleh dipakai sebagai pengganti `EMPLOYEE` atau `ORGANIZATION_OWNER`.
4. Dokumen pribadi, langganan pribadi, dan penagihan pribadi adalah cakupan masa depan terpisah ([Use Case Individu](../02-Use-Case/Individual.md)).

## 6. Status dan Hasil Akhir

| Proses | Status / Hasil |
| --- | --- |
| Langkah registrasi (kontrak V2) | `email` → `profile` → `workspace` → `success`; invitee: `profile` → `success`. Verifikasi email adalah status terpisah, bukan langkah |
| Registrasi User Induk | Akun aktif dengan konteks organisasi `ORGANIZATION_OWNER`; `emailVerified` dapat `false`; tindakan berikutnya pemilihan paket. Pada milestone ini hanya mock |
| Registrasi pengguna individu | Akun aktif dengan konteks pribadi; `emailVerified` dapat `false`; tindakan berikutnya `/dashboard`; tanpa hak berbayar. Pada milestone ini hanya mock |
| Verifikasi email terlambat | `emailVerified` menjadi `true` pada draft, akun, atau sesi; langkah registrasi atau ruang kerja tidak diulang |
| Registrasi Karyawan melalui undangan | Undangan valid menjadi bukti alamat → akun dengan konteks `none` → membership aktif hanya setelah undangan diterima |
| Undangan Karyawan | `Pending`, `Used`, `Rejected`, `Expired`, atau `Cancelled` ([05 §9.1](./05-Membership-Organization.md#91-status-invitation)) |
| Login berhasil | Sesi aktif sesuai konteks dan hak akses; pada milestone ini sesi mock tanpa cookie |
| Login gagal atau dibatasi | Pesan umum `Email atau kata sandi tidak sesuai.` atau `Terlalu banyak percobaan. Coba lagi nanti.` |
| Reset password | Token digunakan satu kali, password diperbarui, sesi lama dicabut (backend kelak); UI kembali ke halaman masuk |
| Session timeout | Sesi berakhir dan pengguna harus login kembali (backend kelak) |

## 7. Jejak Perubahan Persyaratan

### 7.1 Registrasi User Induk (CR-AUTH-01)

| Sebelum (versi 1.0, 19 November 2026) | Sesudah (6 Desember 2026) | Rujukan |
| --- | --- | --- |
| Satu form: nama lengkap, email, password, konfirmasi, lalu nama perusahaan, **NPWP, alamat, dan nomor telepon** wajib | Email → profil → ruang kerja (V2). **Hanya nama perusahaan** yang wajib saat registrasi | AUTH-K1, AUTH-V2-1; [UI-01](../02-Use-Case/Organization-Owner.md) |
| NPWP, alamat, dan telepon perusahaan dikumpulkan saat registrasi | **Dipindahkan** ke pelengkapan profil perusahaan setelah registrasi; kolom tetap ada dan opsional di `organization_profiles` | AUTH-K1; [Data Dictionary §4](../04-Database/Data-Dictionary.md) |
| Validasi format NPWP saat registrasi | Dipindahkan bersama field NPWP ke pelengkapan profil perusahaan | AUTH-K1 |
| Cabang publik “Email sudah digunakan?” mengarahkan ke login | Respons umum yang sama; arahan privat via email | Aturan §5.1 butir 2 |
| Akun dan perusahaan dibuat `Pending Verification` sebelum verifikasi | Akun dan konteks dibuat saat langkah selesai; verifikasi email berjalan terpisah (V2) | AUTH-K4, AUTH-V2-1 |
| MFA wajib didaftarkan sebelum akun siap | Ditunda ke roadmap | AUTH-K3 |

### 7.2 Login, undangan, dan pemulihan

| Sebelum | Sesudah | Rujukan |
| --- | --- | --- |
| Email dan password dalam satu layar, lalu MFA | Dua langkah email → password; MFA reguler ditunda | AUTH-K3; UI-02 |
| Sistem memeriksa “Email tujuan sudah memiliki akun?” | Penerima memilih Buat akun atau Masuk; tanpa pemeriksaan keberadaan akun | UK-01.2 |
| Akun undangan baru mengisi nama dan password sebelum verifikasi | Revisi pertama: verifikasi dulu, lalu profil. **V2:** undangan valid menjadi bukti alamat; langsung profil | UK-01.2.E1, AUTH-V2-2 |
| MFA Karyawan opsional saat menerima undangan atau login | Ditunda | AUTH-K3 |
| Reset kembali ke “login dan MFA” | Reset kembali ke halaman masuk tanpa login otomatis | UI-03 |

### 7.3 Input yang belum tersedia

- URL dan versi **Ketentuan Layanan** serta **Kebijakan Privasi** (`AUTH_POLICIES` bernilai `null`). UI menampilkan “Dokumen Ketentuan Layanan dan Kebijakan Privasi belum tersedia.” Teks hukum dan tautan tidak boleh dikarang.
- Panjang maksimum password dan algoritma hash final di backend.
- Lingkungan backend, email, database, dan Redis untuk follow-up.

### 7.4 Kebijakan yang digantikan V2 (6 Desember 2026)

Ketentuan revisi pertama berikut **superseded** oleh V2. Ketentuan ini dicatat agar riwayatnya tidak hilang dan **tidak berlaku** untuk milestone ini.

| Kebijakan revisi pertama (AUTH-K, commit dokumen `10f2acd`) | Pengganti V2 | Rujukan |
| --- | --- | --- |
| Urutan publik `email → verification → profile → workspace → success`; profil hanya setelah email terverifikasi (*verify gate*) | `email → profile → workspace → success`; verifikasi di latar belakang, tidak memblokir | AUTH-V2-1; FR-AUTH-01, FR-AUTH-03 |
| Layar “Periksa email Anda.” dengan kirim ulang dan ubah email sebagai langkah wajib | Tidak ada layar blokir. Pemberitahuan tenang “Tautan verifikasi telah dikirim ke email Anda.” Ubah email dilakukan dari langkah email | AUTH-V2-1 |
| `verificationRequired` mencegah penyimpanan profil atau penyelesaian registrasi | Bukan lagi gerbang universal registrasi atau login | AUTH-V2-1; API Contract §8.3 |
| Aturan “akun yang belum terverifikasi tidak memperoleh akses portal” untuk pengguna reguler | Akun reguler belum terverifikasi dapat melanjutkan ke tujuan biasa. Kebijakan produksi untuk entitlement terlindungi ditunda ke backend | AUTH-V2-1; §5.3 butir 5 |
| Invitee akun baru: `verification → profile → success` | `profile → success`; undangan valid menjadi bukti alamat | AUTH-V2-2; UK-01.2.E1 |
| Pengguna individu diarahkan ke `/workspace/access-status` (`personalAccessStatus`) | Diarahkan ke `/dashboard`; tidak ada halaman status akses pribadi | AUTH-V2-3; FR-IND-02, UP-04 |
| Kartu terpusat di layout `(auth)` | Tata letak terbagi merek/formulir dengan ikon Lucide di atas judul | AUTH-V2-4 |
| Organisme auth tersebar di `organisms/` dan `organisms/shared/`; layar di halaman route | Route hanya `page.tsx` metadata; client di `features/auth/*-client.tsx`; presentasi di `organisms/auth/` | AUTH-V2-5 |

Ketentuan yang **tetap**: nama perusahaan saja (AUTH-K1), MFA tidak dibangun (AUTH-K3), frontend mock saja (AUTH-K4), konstanta kontrak (AUTH-K5), dan seluruh keamanan Administrator (AUTH-V2-6).

## 8. Referensi

- [Use Case User Induk](../02-Use-Case/Organization-Owner.md): `UI-01`, `UI-02`, dan `UI-03`.
- [Use Case Karyawan](../02-Use-Case/Employee.md): `UK-01` dan `UK-02`.
- [Use Case Pengguna Individu](../02-Use-Case/Individual.md): `UP-01` sampai `UP-03`.
- [Use Case Administrator](../02-Use-Case/Admin.md): `UA-01`.
- [Inventaris Layar Autentikasi](./08-Auth-Screen-Inventory.md).
- [Functional Requirements](../01-Requirements/Functional-Requirements.md): `FR-01`, `FR-02`, `FR-AUTH-01` sampai `FR-AUTH-11`, `FR-IND-01` sampai `FR-IND-04`.
- [Non-Functional Requirements](../01-Requirements/Non-Functional-Requirements.md): keamanan akun, MFA per aktor, sesi, rate limiting, password, audit log, dan `NFR-AUTH-01` sampai `NFR-AUTH-07`.
- [API Contract §8](../05-Architecture/API-Contract.md): kontrak autentikasi masa depan.
