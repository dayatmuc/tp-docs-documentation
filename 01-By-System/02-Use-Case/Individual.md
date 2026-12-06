# Use Case Pengguna Individu — TP Docs (By System)

> **Dokumen baru — 6 Desember 2026 (keputusan AUTH-K2 dan AUTH-K4, [PRD §11](../01-Requirements/PRD.md#11-keputusan-autentikasi-dan-onboarding-6-desember-2026)).** Use case ini berhenti pada **status akses**. Pengguna individu tidak memperoleh organisasi, membership, paket berbayar, kuota, atau akses dokumen. Milestone saat ini adalah UI di atas mock adapter; `PersonalWorkspace` hanya representasi kontrak/mock dan belum memiliki tabel atau migration.

## 1. Definisi Aktor Pengguna Individu

**Pengguna individu** adalah pemilik akun pribadi yang memilih **Untuk individu** saat registrasi publik (“Gunakan TP Docs secara mandiri tanpa harus memiliki perusahaan.”). Ia memiliki tepat satu ruang kerja pribadi minimal bernama **Ruang kerja pribadi**.

| Aspek | Ketentuan |
| --- | --- |
| Konteks | `AuthContext { kind: 'personal', personalWorkspaceId, workspaceName }` |
| Peran perusahaan | Tidak ada (`AuthUser.role = null`); bukan `ORGANIZATION_OWNER` maupun `EMPLOYEE` |
| Organisasi dan membership | Tidak ada; tidak dibuat organisasi tiruan atau membership pribadi |
| Hak akses | `documents: false`, `billing: false`, `paidFeatures: false` |
| Tujuan setelah registrasi/login | `/workspace/access-status` (`nextAction.type = 'personalAccessStatus'`) |
| MFA | Tidak ada pada milestone ini |

Pengguna individu bukan Karyawan. Jika di kemudian hari ia menerima undangan Karyawan, alur UK-01 berlaku dan aturan satu organisasi aktif per Karyawan tetap ditegakkan backend. Hubungan konteks pribadi dengan membership organisasi pada akun yang sama adalah keputusan follow-up backend.

## 2. Daftar Use Case — Pengguna Individu

```mermaid
flowchart TB
    A([Pengguna individu])
    UP01(["UP-01<br/>Registrasi Individu"])
    UP02(["UP-02<br/>Login"])
    UP03(["UP-03<br/>Lupa Password"])
    UP04(["UP-04<br/>Melihat Status Akses Ruang Kerja Pribadi"])
    A --> UP01
    A --> UP02
    A --> UP03
    A --> UP04

    UP011["UP-01.1<br/>Input Email"]
    UP012["UP-01.2<br/>Memverifikasi Email"]
    UP013["UP-01.3<br/>Profil, Kata Sandi & Persetujuan"]
    UP014["UP-01.4<br/>Memilih Untuk individu"]
    UP015["UP-01.5<br/>Akun Anda siap!"]
    UP01E1["UP-01.E1<br/>Tautan tidak valid atau kedaluwarsa"]
    UP01E2["UP-01.E2<br/>Penyelesaian gagal, coba lagi"]
    UP01 -. "&lt;&lt;include&gt;&gt;" .-> UP011
    UP01 -. "&lt;&lt;include&gt;&gt;" .-> UP012
    UP01 -. "&lt;&lt;include&gt;&gt;" .-> UP013
    UP01 -. "&lt;&lt;include&gt;&gt;" .-> UP014
    UP01 -. "&lt;&lt;include&gt;&gt;" .-> UP015
    UP012 -. "&lt;&lt;extend&gt;&gt;" .-> UP01E1
    UP014 -. "&lt;&lt;extend&gt;&gt;" .-> UP01E2

    UP041["UP-04.1<br/>Melihat Nama Ruang Kerja"]
    UP042["UP-04.2<br/>Melihat Dokumen dan Langganan Belum Tersedia"]
    UP04 -. "&lt;&lt;include&gt;&gt;" .-> UP041
    UP04 -. "&lt;&lt;include&gt;&gt;" .-> UP042
```

| ID | Tingkat / Induk | Use Case | Deskripsi / Aktivitas | Kategori | Kebutuhan |
| --- | --- | --- | --- | --- | --- |
| **UP-01** | **`[AKTOR DIRECT]`** | **Registrasi Individu** | Registrasi bertahap yang berakhir dengan ruang kerja pribadi | New individual (Current MVP) | FR-AUTH-01, FR-IND-01 |
| UP-01.1 | └── _sub dari UP-01_ | Input Email | “Mulai bersama TP Docs.”; respons umum yang sama untuk semua email | Current MVP | FR-AUTH-02 |
| UP-01.2 | └── _sub dari UP-01_ | Memverifikasi Email | “Periksa email Anda.”; kirim ulang (cooldown 60 detik), ubah email, tautan 30 menit | Current MVP + Deferred (email nyata) | FR-AUTH-03 |
| UP-01.3 | └── _sub dari UP-01_ | Profil, Kata Sandi, dan Persetujuan | “Mari berkenalan.”; nama lengkap, kata sandi minimal 12, konfirmasi, persetujuan wajib | Current MVP | FR-AUTH-04 |
| UP-01.4 | └── _sub dari UP-01_ | Memilih Untuk individu | “Pilih ruang kerja Anda.” → “Untuk individu”; tanpa nama perusahaan | New individual | FR-AUTH-05, FR-IND-01 |
| UP-01.5 | └── _sub dari UP-01_ | Akun Siap | “Akun Anda siap!” dengan ringkasan “Ruang kerja pribadi”; lanjut ke status akses | New individual | FR-IND-02 |
| UP-01.E1 | └── _extend dari UP-01.2_ | Tautan Tidak Valid | Tautan kedaluwarsa, tidak valid, atau terpakai; kirim ulang atau ubah email | Current MVP | FR-AUTH-03 |
| UP-01.E2 | └── _extend dari UP-01.4_ | Penyelesaian Gagal | “Terjadi kesalahan. Silakan coba lagi.”; coba lagi tanpa duplikasi (idempotency key) | Current MVP | FR-AUTH-06 |
| **UP-02** | **`[AKTOR DIRECT]`** | **Login** | Login dua langkah §2.2 [01-Authentication](../03-Business-Flow/01-Authentication.md); tujuan status akses pribadi | Current MVP | FR-AUTH-07, FR-IND-02 |
| **UP-03** | **`[AKTOR DIRECT]`** | **Lupa Password** | Pemulihan §2.3; kembali ke masuk | Current MVP + Deferred | FR-AUTH-09 |
| **UP-04** | **`[AKTOR DIRECT]`** | **Melihat Status Akses Ruang Kerja Pribadi** | “Ruang kerja pribadi Anda siap.”; “Dokumen: belum tersedia”; “Langganan dan tagihan: belum tersedia” | New individual | FR-IND-02, FR-IND-03 |
| UP-04.1 | └── _sub dari UP-04_ | Melihat Nama Ruang Kerja | Nama ruang kerja dari `getPersonalAccessStatus()` | New individual | FR-IND-02 |
| UP-04.2 | └── _sub dari UP-04_ | Melihat Hak yang Belum Tersedia | Kemampuan dokumen, penagihan, dan fitur berbayar bernilai `false` | New individual | FR-IND-03 |

## 3. Batas Kewenangan

1. Use case berhenti di UP-04. Tidak ada pembuatan Local File, upload, AI, generate, checkout, langganan, kuota, atau add-on untuk konteks pribadi.
2. Konteks pribadi tidak dapat membuka route atau endpoint organisasi (`/organization/*`, `/subscription`, `/api/organizations/**`). Penegakan ini adalah persyaratan backend (NFR-AUTH-06); prototipe tidak membuktikannya.
3. Konteks pribadi tidak membuat atau menggantikan organisasi, membership, peran `OWNER`/`EMPLOYEE`, atau kursi.
4. Administrator tidak memperoleh akses tambahan atas akun pribadi; aturan Administrator tetap seperti [Use Case Administrator](./Admin.md).
5. Route `/workspace/access-status` tidak dilindungi `proxy.ts` pada prototipe dan hanya menampilkan sesi mock. Hal ini bukan kontrol akses.

## 4. Di Luar Cakupan dan Roadmap

| Item | Status |
| --- | --- |
| Tabel `personal_workspaces` dan migration | Diusulkan, ditunda ke follow-up backend ([ERD](../04-Database/ERD.dbml), [Data Dictionary](../04-Database/Data-Dictionary.md)) |
| Dokumen Local File pribadi | Cakupan masa depan terpisah; memerlukan model tenant ruang kerja dan migrasi kepemilikan file, kuota, AI, dan audit |
| Langganan, harga, dan penagihan pribadi | Cakupan masa depan terpisah; memerlukan keputusan produk dan harga |
| Pemilihan konteks pribadi/organisasi untuk akun yang sama | Keputusan follow-up backend |
| MFA pengguna individu | Roadmap MFA pengguna reguler |

## 5. Referensi

- [PRD §11](../01-Requirements/PRD.md#11-keputusan-autentikasi-dan-onboarding-6-desember-2026)
- [Functional Requirements](../01-Requirements/Functional-Requirements.md): `FR-AUTH-01` s/d `FR-AUTH-09`, `FR-IND-01` s/d `FR-IND-04`
- [Non-Functional Requirements](../01-Requirements/Non-Functional-Requirements.md): `NFR-AUTH-06`
- [Authentication Business Flow](../03-Business-Flow/01-Authentication.md)
- [Inventaris Layar Autentikasi](../03-Business-Flow/08-Auth-Screen-Inventory.md)
- [Membership and Organization](../03-Business-Flow/05-Membership-Organization.md)
