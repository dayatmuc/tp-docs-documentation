# Use Case Pengguna Individu — TP Docs (By System)

> **Dokumen baru — 6 Desember 2026 (keputusan AUTH-K2 dan AUTH-K4, [PRD §11](../01-Requirements/PRD.md#11-keputusan-autentikasi-dan-onboarding-6-desember-2026)).** Diperbarui V2 (AUTH-V2-1, AUTH-V2-3, [PRD §11.4](../01-Requirements/PRD.md#114-revisi-v2-6-desember-2026)): setelah registrasi atau login pengguna individu diarahkan ke **`/dashboard`**; halaman status akses `/workspace/access-status` (UP-04 lama) **superseded** dan tidak dibangun, serta tidak ada `app/(personal)`. Verifikasi email tidak memblokir registrasi. Pengguna individu tidak memperoleh organisasi, membership, paket berbayar, kuota, atau akses dokumen. Milestone saat ini adalah UI di atas mock adapter; `PersonalWorkspace` hanya representasi kontrak/mock dan belum memiliki tabel atau migration.

## 1. Definisi Aktor Pengguna Individu

**Pengguna individu** adalah pemilik akun pribadi yang memilih **Untuk individu** saat registrasi publik (“Gunakan TP Docs secara mandiri tanpa harus memiliki perusahaan.”). Ia memiliki tepat satu ruang kerja pribadi minimal bernama **Ruang kerja pribadi**.

| Aspek | Ketentuan |
| --- | --- |
| Konteks | `AuthContext { kind: 'personal', personalWorkspaceId, workspaceName }` |
| Peran perusahaan | Tidak ada (`AuthUser.role = null`); bukan `ORGANIZATION_OWNER` maupun `EMPLOYEE` |
| Organisasi dan membership | Tidak ada; tidak dibuat organisasi tiruan atau membership pribadi |
| Hak akses | `documents: false`, `billing: false`, `paidFeatures: false` |
| Tujuan setelah registrasi/login | `/dashboard` (V2). Tujuan ini tidak memberi hak dokumen, penagihan, atau fitur berbayar. Sebelumnya `/workspace/access-status` (`personalAccessStatus`), superseded |
| MFA | Tidak ada pada milestone ini |

Pengguna individu bukan Karyawan. Jika di kemudian hari ia menerima undangan Karyawan, alur UK-01 berlaku dan aturan satu organisasi aktif per Karyawan tetap ditegakkan backend. Hubungan konteks pribadi dengan membership organisasi pada akun yang sama adalah keputusan follow-up backend.

## 2. Daftar Use Case — Pengguna Individu

```mermaid
flowchart TB
    A([Pengguna individu])
    UP01(["UP-01<br/>Registrasi Individu"])
    UP02(["UP-02<br/>Login"])
    UP03(["UP-03<br/>Lupa Password"])
    A --> UP01
    A --> UP02
    A --> UP03

    UP011["UP-01.1<br/>Input Email"]
    UP012["UP-01.2<br/>Memverifikasi Email melalui Tautan<br/>latar belakang, tidak memblokir"]
    UP013["UP-01.3<br/>Profil, Kata Sandi &amp; Persetujuan"]
    UP014["UP-01.4<br/>Memilih Untuk individu"]
    UP015["UP-01.5<br/>Akun Anda siap!<br/>Lanjutkan ke /dashboard"]
    UP01E1["UP-01.E1<br/>Tautan tidak valid atau kedaluwarsa"]
    UP01E2["UP-01.E2<br/>Penyelesaian gagal, coba lagi"]
    UP01 -. "&lt;&lt;include&gt;&gt;" .-> UP011
    UP01 -. "&lt;&lt;extend&gt;&gt;" .-> UP012
    UP01 -. "&lt;&lt;include&gt;&gt;" .-> UP013
    UP01 -. "&lt;&lt;include&gt;&gt;" .-> UP014
    UP01 -. "&lt;&lt;include&gt;&gt;" .-> UP015
    UP012 -. "&lt;&lt;extend&gt;&gt;" .-> UP01E1
    UP014 -. "&lt;&lt;extend&gt;&gt;" .-> UP01E2
```

| ID | Tingkat / Induk | Use Case | Deskripsi / Aktivitas | Kategori | Kebutuhan |
| --- | --- | --- | --- | --- | --- |
| **UP-01** | **`[AKTOR DIRECT]`** | **Registrasi Individu** | Registrasi bertahap yang berakhir dengan ruang kerja pribadi | New individual (Current MVP) | FR-AUTH-01, FR-IND-01 |
| UP-01.1 | └── _sub dari UP-01_ | Input Email | “Mulai bersama TP Docs.”; respons umum yang sama untuk semua email | Current MVP | FR-AUTH-02 |
| UP-01.2 | └── _extend dari UP-01_ | Memverifikasi Email melalui Tautan | Tautan 30 menit dikirim di latar belakang; dibuka kapan saja di `/verify-email` (“Email berhasil diverifikasi.”) tanpa memblokir atau mengulang registrasi. *Sebelumnya layar “Periksa email Anda.” wajib (superseded).* | Current MVP + Deferred (email nyata) | FR-AUTH-03, FR-AUTH-11 |
| UP-01.3 | └── _sub dari UP-01_ | Profil, Kata Sandi, dan Persetujuan | “Mari berkenalan.”; nama lengkap, kata sandi minimal 12, konfirmasi, persetujuan wajib | Current MVP | FR-AUTH-04 |
| UP-01.4 | └── _sub dari UP-01_ | Memilih Untuk individu | “Pilih ruang kerja Anda.” → “Untuk individu”; tanpa nama perusahaan | New individual | FR-AUTH-05, FR-IND-01 |
| UP-01.5 | └── _sub dari UP-01_ | Akun Siap | “Akun Anda siap!” dengan ringkasan “Ruang kerja pribadi” dan pemberitahuan “Tautan verifikasi telah dikirim ke email Anda.”; **Lanjutkan** ke `/dashboard` | New individual | FR-IND-02 |
| UP-01.E1 | └── _extend dari UP-01.2_ | Tautan Tidak Valid | “Tautan tidak valid atau telah kedaluwarsa.” untuk tautan kedaluwarsa, tidak valid, atau terpakai | Current MVP | FR-AUTH-11 |
| UP-01.E2 | └── _extend dari UP-01.4_ | Penyelesaian Gagal | “Terjadi kesalahan. Silakan coba lagi.”; coba lagi tanpa duplikasi (idempotency key) | Current MVP | FR-AUTH-06 |
| **UP-02** | **`[AKTOR DIRECT]`** | **Login** | Login dua langkah §2.2 [01-Authentication](../03-Business-Flow/01-Authentication.md); tujuan `/dashboard` | Current MVP | FR-AUTH-07, FR-IND-02 |
| **UP-03** | **`[AKTOR DIRECT]`** | **Lupa Password** | Pemulihan §2.3; kembali ke masuk | Current MVP + Deferred | FR-AUTH-09 |

### 2.1 Use case yang digantikan V2

| ID | Use Case lama (revisi pertama) | Status V2 |
| --- | --- | --- |
| UP-04 | Melihat Status Akses Ruang Kerja Pribadi (“Ruang kerja pribadi Anda siap.”; dokumen dan langganan belum tersedia) di `/workspace/access-status` | **Superseded** oleh AUTH-V2-3: tujuan `/dashboard`; tidak ada halaman status akses |
| UP-04.1 | Melihat Nama Ruang Kerja dari `getPersonalAccessStatus()` | **Superseded**; metode adapter dihapus dari kontrak V2 |
| UP-04.2 | Melihat Hak yang Belum Tersedia | **Superseded** sebagai layar; aturan tanpa hak dokumen, penagihan, dan fitur berbayar tetap berlaku (FR-IND-03) |

## 3. Batas Kewenangan

1. Use case berhenti saat **Lanjutkan** ke `/dashboard`. Tujuan itu tidak memberi hak apa pun. Tidak ada pembuatan Local File, upload, AI, generate, checkout, langganan, kuota, atau add-on untuk konteks pribadi.
2. Konteks pribadi tidak dapat membuka route atau endpoint organisasi (`/organization/*`, `/subscription`, `/api/organizations/**`). Penegakan ini adalah persyaratan backend (NFR-AUTH-06); prototipe tidak membuktikannya.
3. Konteks pribadi tidak membuat atau menggantikan organisasi, membership, peran `OWNER`/`EMPLOYEE`, atau kursi.
4. Administrator tidak memperoleh akses tambahan atas akun pribadi; aturan Administrator tetap seperti [Use Case Administrator](./Admin.md).
5. Mock tidak mengeluarkan cookie, sehingga `proxy.ts` dapat mengalihkan `/dashboard` ke `/login?next=…`. Arah tujuan dibuktikan pada tingkat href/navigasi; tidak ada cookie palsu atau bypass proxy, dan hal ini bukan kontrol akses.

## 4. Di Luar Cakupan dan Roadmap

| Item | Status |
| --- | --- |
| Tabel `personal_workspaces` dan migration | Diusulkan, ditunda ke follow-up backend ([ERD](../04-Database/ERD.dbml), [Data Dictionary](../04-Database/Data-Dictionary.md)) |
| Dokumen Local File pribadi | Cakupan masa depan terpisah; memerlukan model tenant ruang kerja dan migrasi kepemilikan file, kuota, AI, dan audit |
| Langganan, harga, dan penagihan pribadi | Cakupan masa depan terpisah; memerlukan keputusan produk dan harga |
| Pemilihan konteks pribadi/organisasi untuk akun yang sama | Keputusan follow-up backend |
| MFA pengguna individu | Roadmap MFA pengguna reguler |

## 5. Referensi

- [PRD §11](../01-Requirements/PRD.md#11-keputusan-autentikasi-dan-onboarding-6-desember-2026) dan [§11.4 Revisi V2](../01-Requirements/PRD.md#114-revisi-v2-6-desember-2026)
- [Functional Requirements](../01-Requirements/Functional-Requirements.md): `FR-AUTH-01` s/d `FR-AUTH-11`, `FR-IND-01` s/d `FR-IND-04`
- [Non-Functional Requirements](../01-Requirements/Non-Functional-Requirements.md): `NFR-AUTH-06`
- [Authentication Business Flow](../03-Business-Flow/01-Authentication.md)
- [Inventaris Layar Autentikasi](../03-Business-Flow/08-Auth-Screen-Inventory.md)
- [Membership and Organization](../03-Business-Flow/05-Membership-Organization.md)
