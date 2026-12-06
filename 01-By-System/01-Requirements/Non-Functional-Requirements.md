# Non-Functional Requirements — TP Docs (By System)

Dokumen ini memuat kebutuhan nonfungsional, target layanan, keamanan, retensi, dan kompatibilitas TP Docs versi **By System**. Ringkasan produk tersedia pada [PRD](./PRD.md).

## 1. Kebutuhan Nonfungsional

### 1.1 Performa dan Ketersediaan

- Ketersediaan layanan minimal 99,5% per bulan di luar pemeliharaan terjadwal.
- Sebanyak 95% permintaan halaman biasa harus selesai maksimal 3 detik pada kondisi operasional normal.
- Proses generate dokumen harus menampilkan progres dan ditargetkan selesai maksimal 5 menit untuk dokumen dalam batas yang didukung.
- Backup dilakukan minimal satu kali setiap hari.
- Target kehilangan data maksimal 24 jam (`RPO 24 jam`).
- Target pemulihan layanan maksimal 8 jam (`RTO 8 jam`).
- Pemulihan backup diuji minimal setiap tiga bulan.

### 1.2 Keamanan Data

**Integritas promosi.** Integritas diskon: perhitungan dan kelayakan event dilakukan di NestJS dengan waktu Asia/Jakarta, transaksi atomik untuk batas penggunaan, idempotensi webhook, dan audit setiap perubahan Admin. Harga dari browser tidak dipercaya; invoice, snapshot, histori, dan refund harus cocok dengan jumlah yang dibayar.


- Data profil, NPWP, transaksi, keuangan, struktur kepemilikan, FAR, pembanding, dan dokumen diklasifikasikan sebagai **Data Rahasia Perusahaan**.
- Seluruh komunikasi menggunakan TLS 1.2 atau versi yang lebih baru.
- Database PostgreSQL—termasuk metadata dan chunk file biner—serta backup dienkripsi saat tersimpan menggunakan AES-256 atau mekanisme setara dari penyedia cloud.
- Kunci enkripsi disimpan terpisah dari data dan memiliki mekanisme rotasi.
- Password disimpan menggunakan Argon2id, bcrypt, atau algoritma hashing adaptif yang setara dan tidak boleh disimpan dalam bentuk asli.
- MFA wajib bagi Administrator (tidak berubah). MFA wajib User Induk dan MFA opsional Karyawan **ditunda** ke roadmap berdasarkan keputusan AUTH-K3 (6 Desember 2026); persyaratan ini dicatat untuk dijadwalkan ulang, bukan dihapus. Pengguna individu tidak memiliki MFA pada milestone ini.
- Akses menerapkan prinsip least privilege dan role-based access control.
- User Induk hanya dapat mengakses dokumen buatannya, dokumen Karyawan yang dibagikan kepadanya, atau dokumen yang diambil alih setelah membership pembuat dicabut; Karyawan hanya dapat mengakses dokumen buatannya atau yang penugasannya aktif. Angka kuota organisasi dapat ditampilkan secara agregat tanpa membocorkan metadata dokumen privat.
- Administrator tidak otomatis dapat membaca isi dokumen perusahaan.
- Akses dukungan terhadap data pelanggan memerlukan persetujuan, alasan, batas waktu, dan audit log.
- Isolasi tenant diterapkan pada tabel metadata file, chunk biner, cache, pencarian, queue, dan proses background.
- File dibatasi maksimal 50 MB dan disimpan sebagai chunk `bytea` 1 MiB; daftar dokumen dan dashboard tidak boleh mengambil isi chunk.
- Upload dan download melewati NestJS dengan rate limit, concurrency limit, checksum SHA-256, serta validasi tenant dan hak akses.
- Backup dan restore harus mencakup seluruh chunk dan membuktikan kesamaan checksum file.
- File hanya dapat diakses melalui endpoint NestJS terautentikasi setelah pemeriksaan role, organisasi, penugasan Local File jika berlaku, status scan, dan hak format; backend mengirim konten secara streaming tanpa URL penyimpanan langsung.
- Upload divalidasi berdasarkan tipe, ukuran, dan ekstensi serta dipindai terhadap malware.
- File berbahaya dikarantina dan tidak dapat diproses.
- Secret, API key, token email, dan kredensial pembayaran disimpan pada secret manager, bukan source code.
- Log tidak boleh menyimpan password, token autentikasi, isi lengkap dokumen, NPWP lengkap, atau data finansial mentah.
- Login, perubahan anggota dan hak akses, upload, download, generate, pembayaran, ekspor, serta penghapusan dicatat dalam audit log.
- Audit log dilindungi dari perubahan dan disimpan minimal satu tahun.
- Sistem menerapkan rate limiting, perlindungan brute force, dan penguncian sementara setelah kegagalan login berulang.
- Sesi tidak aktif berakhir otomatis setelah 30 menit.
- Perubahan email dan tindakan berisiko tinggi memerlukan autentikasi ulang.
- Kerentanan kritis ditangani maksimal 7 hari dan kerentanan tinggi maksimal 30 hari.
- Pemindaian dependensi dan pengujian keamanan dilakukan pada setiap rilis dan secara berkala.
- Pengelolaan data diselaraskan dengan prinsip UU Perlindungan Data Pribadi tanpa mengklaim sertifikasi yang belum dimiliki.

### 1.3 Retensi dan Penghapusan Data

- Setelah langganan berakhir, data perusahaan dibekukan dan tersedia untuk pemulihan selama 30 hari.
- Setelah 30 hari, data dihapus dari sistem produksi melalui proses terjadwal.
- Salinan pada backup berakhir mengikuti siklus backup maksimal 90 hari setelah penghapusan produksi.
- Permintaan penghapusan hanya dapat dilakukan oleh User Induk setelah autentikasi ulang dan harus dicatat.
- Penghapusan akun Karyawan tidak menghapus data atau histori perusahaan.
- Sebelum penghapusan permanen, User Induk dapat mengekspor dokumen dan data yang didukung.
- Bukti penghapusan dicatat dalam audit log tanpa menyimpan kembali isi data yang telah dihapus.

### 1.4 Lokasi Data

- Lokasi penyimpanan data mengikuti paket langganan.
- Paket standar menggunakan region Asia Pasifik yang ditentukan penyedia layanan.
- Enterprise/Custom dapat meminta region Indonesia atau lokasi lain yang disepakati apabila tersedia.
- Data produksi, backup, dan replikasi mengikuti kebijakan lokasi paket yang sama.
- Pemindahan lokasi data harus disetujui User Induk dan dicatat.

### 1.5 Insiden Keamanan

- Sistem memonitor aktivitas tidak normal, kegagalan autentikasi, akses lintas tenant, malware, dan kebocoran secret.
- Insiden keamanan dicatat sebagai tiket dengan tingkat keparahan.
- Akses atau kredensial yang terdampak dapat segera dicabut.
- Pelanggan terdampak diberi notifikasi maksimal 72 jam setelah insiden terkonfirmasi atau mengikuti ketentuan hukum yang lebih ketat.
- Notifikasi menjelaskan jenis insiden, data terdampak, tindakan mitigasi, dan langkah yang perlu dilakukan pelanggan.

### 1.6 Kompatibilitas dan Aksesibilitas

- Sistem mendukung dua versi terbaru Chrome, Edge, dan Firefox.
- Fitur utama dapat digunakan pada desktop dan tablet, sedangkan penyusunan kompleks dioptimalkan untuk desktop.
- Form memiliki label, pesan validasi, dukungan navigasi keyboard, dan kontras yang memadai.

### 1.7 Autentikasi dan Onboarding (revisi 6 Desember 2026)

Diperbarui oleh revisi V2 ([PRD §11.4](./PRD.md#114-revisi-v2-6-desember-2026)): verifikasi email tidak lagi menjadi gerbang registrasi atau login biasa. Pembatalan bukti verifikasi saat email diubah, masa berlaku token, dan perlindungan replay tetap menjadi persyaratan keamanan backend.

Milestone saat ini adalah prototipe frontend dengan mock adapter. Persyaratan keamanan pada §1.2 (hashing, sesi 30 menit, rate limiting, penguncian sementara, audit, isolasi tenant) **tetap berlaku untuk produksi** dan belum diterapkan oleh prototipe.

| ID | Kebutuhan | Kategori |
| --- | --- | --- |
| NFR-AUTH-01 | Langkah auth memindahkan fokus ke judul saat langkah berubah dan ke galat pertama saat submit gagal; status, galat, dan hitung mundur diumumkan melalui live region; progres langkah memakai `aria-current="step"`. | Current MVP |
| NFR-AUTH-02 | Layar auth berfungsi pada lebar 320 px, tablet, desktop, dan zoom; email dan nama panjang terbungkus; pilihan ruang kerja dapat dioperasikan dengan keyboard; autocomplete password manager dan paste didukung. | Current MVP |
| NFR-AUTH-03 | UI auth memakai komponen Atomic yang ada, token semantik Chocolate dari `apps/web/src/app/globals.css`, Geist Sans, dan ikon Lucide; tanpa warna hardcode, tema baru, atau duplikasi komponen. | Current MVP |
| NFR-AUTH-04 | Pesan publik tidak membedakan email terdaftar atau tidak, baik dari isi, status, maupun waktu respons. Kata sandi dan token mentah tidak dipersistenkan di klien dan tidak masuk log atau telemetry. | Current MVP (klien) + Deferred (waktu respons dan log server) |
| NFR-AUTH-05 | Sesi cookie HttpOnly/Secure/SameSite dengan perlindungan CSRF, timeout idle 30 menit, rotasi, dan pencabutan; rate limiting terdistribusi per email dan IP (login 5 kegagalan per 15 menit) dengan respons `429` generik. | Deferred |
| NFR-AUTH-06 | Konteks pribadi terisolasi dari data organisasi; konteks pribadi tidak dapat membaca resource tenant organisasi dan tidak dipakai sebagai pengganti peran perusahaan. | New individual + Deferred (penegakan backend) |
| NFR-AUTH-07 | Tata letak auth terbagi: panel merek kiri pada desktop (disembunyikan di bawah `md`) dan formulir kanan yang lega dengan ikon Lucide dekoratif (`aria-hidden`) di atas setiap judul. Struktur kode: folder route hanya berisi `page.tsx` metadata tipis, logika client di `features/auth/*-client.tsx`, organisme presentasi di `components/organisms/auth/`, serta satu pemilik untuk adapter, hook, skema, dan copy. Pilihan ruang kerja memakai kartu radio semantik, bukan dropdown `ChoiceSelect`. *(V2, AUTH-V2-4 dan AUTH-V2-5.)* | Current MVP |

## Kendali workspace AI Version B

Akses memakai tenant, hak ubah Local File, pemilik thread, dan hak akses tiap sumber. Periksa kembali sebelum memproses, mengembalikan hasil, dan menerapkan perubahan. Cegah kebocoran isi chat, lampiran, ekstraksi, dan usulan melalui log, telemetry, atau respons editor bersama. Pengisian manual tetap tersedia saat AI gagal. Panel mendukung keyboard dan status proses yang dapat dibaca. Lihat [arsitektur Version B](../05-Architecture/AI-Processing-Architecture.md#arsitektur-workspace-ai-version-b).

---

Untuk RAG, worker mengambil field tersimpan terbaru dan potongan terindeks yang diizinkan. Terapkan batas konteks dan kuota API per akun serta anggaran per organisasi. Saat kuota habis atau provider gagal, tampilkan status dan pertahankan edit manual. Pengiriman data pelanggan menunggu persetujuan kebijakan privasi, lokasi pemrosesan dan retensi provider.

Routing model per tugas memeriksa anggaran, tier gratis dan daftar kelas data yang disetujui sebelum setiap permintaan atau fallback. Sumber OCR, kutipan, prompt dan keluaran mentah tidak ditulis ke log. Jika rute habis, status parsial serta edit manual tetap tersedia.
