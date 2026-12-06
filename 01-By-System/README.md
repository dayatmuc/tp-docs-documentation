# TP Docs — By System

Varian ini mendokumentasikan TP Docs sebagai SaaS untuk menyusun draft Local File secara mandiri. User Induk dan Karyawan mengisi serta mengelola dokumen sesuai hak aksesnya; Administrator mengelola operasional platform. Tidak ada layanan review atau penyusunan oleh Konsultan dalam varian ini.

## Peta folder

| Folder | Maksud dan isi |
| --- | --- |
| [01-Requirements](./01-Requirements/) | Menjelaskan kebutuhan produk: [PRD](./01-Requirements/PRD.md) berisi tujuan, cakupan, aktor, dan aturan bisnis; dokumen fungsional dan nonfungsional merinci kemampuan serta kualitas sistem. |
| [02-Use-Case](./02-Use-Case/) | Menjelaskan aktivitas dan batas kewenangan [User Induk](./02-Use-Case/Organization-Owner.md), [Karyawan](./02-Use-Case/Employee.md), [Pengguna Individu](./02-Use-Case/Individual.md), dan [Administrator](./02-Use-Case/Admin.md). |
| [03-Business-Flow](./03-Business-Flow/) | Menunjukkan urutan kerja dan keputusan dari autentikasi, pengisian Local File, AI, pembuatan dokumen, keanggotaan, langganan, hingga operasional Admin. Mulai dari [overview](./03-Business-Flow/00-Business-Flow-Overview.md). Layar, copy, dan status autentikasi ada di [Auth Screen Inventory](./03-Business-Flow/08-Auth-Screen-Inventory.md). |
| [04-Database](./04-Database/) | Mendefinisikan tabel dan relasi pada [ERD](./04-Database/ERD.dbml), arti data pada [Data Dictionary](./04-Database/Data-Dictionary.md), serta pedoman query dan pencegahan N+1. |
| [05-Architecture](./05-Architecture/) | Menjelaskan susunan komponen, pilihan teknologi, kontrak API, pemrosesan AI, dan cara data Local File dirender menjadi dokumen. Mulai dari [System Architecture](./05-Architecture/System-Architecture.md). |
| [06-Security-Audit](./06-Security-Audit/) | Berisi materi dan alat bantu audit keamanan untuk menilai autentikasi, isolasi data, integrasi, deployment, serta temuan. Folder ini bukan alur penggunaan pelanggan. |

Urutan baca yang disarankan: PRD → Use Case → Business Flow → Database dan Architecture.

## Revisi autentikasi dan onboarding (6 Desember 2026)

Milestone saat ini adalah **prototipe UI frontend dengan mock adapter**, bukan autentikasi produksi. Keputusan, disposisi persyaratan, dan roadmap ada di [PRD §11](./01-Requirements/PRD.md#11-keputusan-autentikasi-dan-onboarding-6-desember-2026). Bagian autentikasi memakai empat kategori: **Current MVP**, **Deferred security enhancements**, **Unchanged existing requirements**, dan **New individual-user requirements**.

**Revisi V2 (hari yang sama, [PRD §11.4](./01-Requirements/PRD.md#114-revisi-v2-6-desember-2026)):**
- Registrasi publik **Email → Profil → Ruang kerja → Selesai**, dengan verifikasi email lewat tautan di latar belakang yang tidak memblokir.
- Undangan valid menjadi bukti alamat Karyawan.
- Pengguna individu diarahkan ke `/dashboard`, tanpa halaman status akses.
- Tata letak terbagi merek/formulir dengan ikon Lucide.
- Struktur kode `page.tsx` → `features/auth/*-client.tsx` → `components/organisms/auth/`.

Kebijakan yang digantikan dicatat di [01-Authentication §7.4](./03-Business-Flow/01-Authentication.md#74-kebijakan-yang-digantikan-v2-6-desember-2026). Keamanan Administrator tidak berubah; backend dan pengingat verifikasi dalam aplikasi tetap ditunda.

| Topik | Dokumen |
| --- | --- |
| Alur registrasi, landing verifikasi, login, undangan, pemulihan, dan jejak perubahan (CR-AUTH-01, §7.4 V2) | [01-Authentication.md](./03-Business-Flow/01-Authentication.md) |
| Inventaris layar, tata letak terbagi, copy, ikon, komponen, dan status | [08-Auth-Screen-Inventory.md](./03-Business-Flow/08-Auth-Screen-Inventory.md) |
| Pengguna individu dan ruang kerja pribadi minimal | [Individual.md](./02-Use-Case/Individual.md) |
| Kebutuhan `FR-AUTH-*`, `FR-IND-*`, dan `NFR-AUTH-*` | [Functional](./01-Requirements/Functional-Requirements.md), [Non-Functional](./01-Requirements/Non-Functional-Requirements.md) |
| Antarmuka API dan data masa depan (diusulkan/ditunda) | [API Contract §8](./05-Architecture/API-Contract.md), [Data Dictionary §3–§4](./04-Database/Data-Dictionary.md), [ERD](./04-Database/ERD.dbml) |
