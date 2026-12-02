# AI Content Generation Business Flow — TP Docs (With Consultant)

## 1. Tujuan dan Cakupan

Dokumen ini menjelaskan percakapan dua arah, autofill dan diagram proses bisnis melalui API AI eksternal. Worker mengambil konteks dari isi Local File terbaru yang tersimpan, sumber yang lolos validasi, serta percakapan pribadi yang relevan.

## 2. Posisi AI dalam Penyusunan Local File

Uraian proses bisnis merupakan input wajib, sedangkan daftar langkah proses dan Generate Skema AI bersifat opsional. Hasil AI tetap berstatus draft sampai ditinjau dan diterima oleh pengguna yang berhak.

```mermaid
flowchart TD
    AI_START([Mulai Tahap Bisnis, Produk, dan Strategi]) --> AI_DESCRIPTION[Pengguna berhak mengisi uraian proses bisnis]
    AI_DESCRIPTION --> AI_VALIDATE{"Uraian memenuhi ketentuan minimum?"}
    AI_VALIDATE -- "Tidak" --> AI_MESSAGE[Tampilkan field wajib atau uraian perlu dilengkapi]
    AI_MESSAGE --> AI_DESCRIPTION
    AI_VALIDATE -- "Ya" --> AI_STEPS_OPTION{"Tambahkan daftar langkah proses?"}
    AI_STEPS_OPTION -- "Ya" --> AI_STEPS[Input dan urutkan aktivitas serta aktor/departemen opsional]
    AI_STEPS_OPTION -- "Tidak" --> AI_OPTION{"Gunakan Skema AI?"}
    AI_STEPS --> AI_OPTION
    AI_OPTION -- "Tidak" --> AI_SAVE_DESCRIPTION[Simpan uraian dan lanjutkan Local File]
    AI_OPTION -- "Ya" --> AI_BUTTON[Pengguna berhak menekan Generate Skema AI]
    AI_BUTTON --> AI_PROCESS[Worker mengirim uraian ke FastAPI untuk diproses melalui API AI]
    AI_PROCESS --> AI_OUTPUT[AI menghasilkan struktur fase proses bisnis]
    AI_OUTPUT --> AI_FORMAT{"Format, urutan, dan kelengkapan valid?"}
    AI_FORMAT -- "Tidak" --> AI_FAILURE[Tampilkan proses gagal tanpa menghapus uraian]
    AI_FAILURE --> AI_RETRY{"Generate ulang?"}
    AI_RETRY -- "Tidak" --> AI_SAVE_DESCRIPTION
    AI_RETRY -- "Ya" --> AI_REVISE[Perbaiki uraian atau daftar langkah]
    AI_REVISE --> AI_PROCESS
    AI_FORMAT -- "Ya" --> AI_DIAGRAM[Tampilkan diagram fase proses bisnis]
    AI_DIAGRAM --> AI_REVIEW[Pengguna berhak meninjau seluruh fase]
    AI_REVIEW --> AI_ACCEPT{"Hasil sesuai uraian bisnis?"}
    AI_ACCEPT -- "Tidak" --> AI_REGENERATE[Perbaiki input dan pilih Generate Ulang]
    AI_REGENERATE --> AI_PROCESS
    AI_ACCEPT -- "Ya" --> AI_SAVE[Simpan skema yang diterima ke draft Local File]
    AI_SAVE --> AI_NEXT([Lanjut ke tahap Local File berikutnya])
    AI_SAVE_DESCRIPTION --> AI_NEXT

    classDef startend fill:#dbeafe,stroke:#2563eb,color:#0f172a,stroke-width:2px;
    classDef process fill:#eff6ff,stroke:#3b82f6,color:#0f172a;
    classDef decision fill:#fef3c7,stroke:#d97706,color:#0f172a;
    classDef exception fill:#fee2e2,stroke:#dc2626,color:#7f1d1d;
    class AI_START,AI_NEXT startend;
    class AI_DESCRIPTION,AI_STEPS,AI_SAVE_DESCRIPTION,AI_BUTTON,AI_PROCESS,AI_OUTPUT,AI_DIAGRAM,AI_REVIEW,AI_REVISE,AI_REGENERATE,AI_SAVE process;
    class AI_VALIDATE,AI_STEPS_OPTION,AI_OPTION,AI_FORMAT,AI_RETRY,AI_ACCEPT decision;
    class AI_MESSAGE,AI_FAILURE exception;
```

## 3. Struktur Output Skema AI

Setiap fase yang dihasilkan harus memiliki struktur minimum berikut:

| Komponen | Keterangan |
| --- | --- |
| Nomor fase | Nomor urut fase, dimulai dari fase pertama |
| Nama fase | Nama ringkas untuk mengidentifikasi tahapan |
| Judul aktivitas | Aktivitas utama yang dilakukan pada fase tersebut |
| Deskripsi | Penjelasan singkat tentang aktivitas atau hasil fase |
| Kategori | `Input`, `Proses`, `Kontrol`, atau `Output` |
| Urutan | Posisi fase dalam rangkaian proses bisnis |
| Hubungan | Hubungan fase saat ini dengan fase sebelum dan sesudahnya |
| Referensi langkah | `sourceStepId` yang menunjuk langkah eksplisit pengguna, atau `null` jika hanya menggunakan narasi |

Jumlah dan isi fase mengikuti input pengguna dan tidak ditetapkan secara permanen. Jika daftar langkah opsional diberikan, setiap langkah harus menghasilkan tepat satu fase dalam urutan yang sama. Narasi digunakan untuk memperkaya nama dan deskripsi, bukan menghapus langkah eksplisit. AI tidak boleh menambahkan proses material yang tidak disebutkan pengguna.

Contoh uraian manufaktur yang menyebut penerimaan PO afiliasi, persetujuan manajemen dan logistik, perencanaan produksi dan QC, produksi, inspeksi QC, pergudangan barang jadi, serta pengiriman harus menghasilkan tujuh fase tersebut. Bagian persetujuan tidak boleh dihilangkan atau digabung tanpa dasar dari input pengguna.

Pengguna yang berhak tidak mengedit kartu fase secara langsung. Jika hasil belum sesuai, ia memperbaiki uraian atau daftar langkah lalu memilih generate ulang.

## 4. Pemrosesan API eksternal

NestJS memvalidasi akses dan memasukkan pekerjaan ke BullMQ. Worker mengambil data yang diizinkan dan memanggil FastAPI privat. FastAPI memisahkan ekstraksi skema bagian untuk autofill dari RAG untuk chat. Pemrosesan diagram tetap memakai tugas tersendiri. NestJS memvalidasi respons dan menyimpan hasil. Groq menjadi kandidat utama pilot kuota gratis. Saat kuota habis atau layanan FastAPI maupun provider gagal, beri status pada panel dan pertahankan pengisian manual.

## 5. Referensi

- [Business Flow Overview](./00-Business-Flow-Overview.md)
- [Local File Management](./03-Local-File-Management.md)
- [Use Case User Induk](../02-Use-Case/Organization-Owner.md)
- [Non-Functional Requirements](../01-Requirements/Non-Functional-Requirements.md)
- [AI Processing Architecture](../05-Architecture/AI-Processing-Architecture.md)

Rincian retrieval dan kuota pilot ada di arsitektur AI.

---

## Ekstensi Business Flow Layanan Konsultan

Flow AI inti telah dijelaskan lengkap pada bagian sebelumnya dan tidak berubah karena penambahan layanan Konsultan.

Tidak ada AI tambahan yang mengubah komentar Konsultan pada MVP. Ringkasan review dibentuk secara deterministik berdasarkan bab, category, severity, status, kutipan, dan komentar. Jika AI summary dipertimbangkan kemudian, hasilnya harus selalu dapat ditelusuri ke komentar asli dan tidak menggantikan pernyataan Konsultan.

## Alur workspace AI Version B

Editor langsung membuka form penyusunan. Panel kanan **TP Docs AI** memakai ikon `BookOpen` dan tab **Percakapan** serta **Sumber**. Pengguna memilih bagian aktif atau seluruh Local File sebagai konteks, dapat menutup, membuka kembali, memperbesar, atau mengubah ukuran panel. Unggah sumber dari composer chat tanpa layar pemilihan mode atau layar upload terpisah.

Cakupan desain meliputi 11 bagian dan 12 tampilan: 01 Profil, 02 Kepemilikan, 03 Bisnis, 04 Keuangan, 05 Afiliasi, 06 Gambaran Industri (isi teks dan unggah dokumen), 07 Transaksi, 08 FAR, 09 Metode, 10 Pembanding, dan 11 Review & Generate.

```mermaid
flowchart TD
    A["Buka TP Docs AI"] --> D{"Tujuan pengguna"}
    D -->|"Lampirkan atau isi bagian"| B["Validasi file dan scan. Parser atau OCR sesuai halaman"]
    B --> C["Simpan potongan di PostgreSQL dan klasifikasikan dokumen"]
    C --> E["Ekstraksi berdasarkan skema bagian dari semua potongan relevan"]
    D -->|"Tanya atau cek kelengkapan"| R["RAG: pencarian teks, field tersimpan dan kandidat terverifikasi"]
    R -->|"Intent isi bagian"| E
    R --> J["Jawab atau minta informasi tambahan dengan rujukan yang diizinkan"]
    E --> K["NestJS verifikasi bukti, aturan field dan konflik"]
    K -->|"Terverifikasi dan bebas konflik"| F["Isi field kosong tanpa menyimpan. Pengguna meninjau hasil"]
    K -->|"Konflik, belum terverifikasi atau butuh keputusan"| P["Tampilkan pada panel untuk ditinjau"]
    P -->|"Pengguna mengisi manual atau memilih kandidat yang valid"| H
    F --> H["Periksa akses, versi dan validasi saat Simpan"]
    H -->|"Konflik versi"| F
    H -->|"Valid"| I["Simpan nilai dan hitung ulang kelengkapan resmi"]
    B -->|"Gagal atau parsial"| Z["Tampilkan status per sumber dan bagian. Edit manual tetap tersedia"]
    E -->|"Gagal atau parsial"| Z
```

Tampilkan kandidat terverifikasi dan bebas konflik langsung pada field kosong atau baris baru sebagai perubahan belum tersimpan beserta lokasi sumber jika diizinkan. Pengguna dapat mengoreksi hasil sebelum menyimpan. Jika beberapa sumber berbeda, tunjukkan alternatif dan biarkan pengguna memilih. Jika nilai sudah terisi, tampilkan perbandingan dan minta konfirmasi sebelum mengganti isian. Simpan form untuk menerapkan perubahan yang dipilih. Isian AI yang belum ditinjau dikecualikan dari autosave dan tidak menimpa edit manual yang belum disimpan. Usulan yang ditolak atau belum diterapkan tidak mengubah nilai maupun progres. Bila ada konflik versi, muat ulang bagian terkait, lalu tampilkan kembali perbandingan untuk ditinjau. Chat tersimpan secara pribadi dan dapat dibuka kembali meskipun pengguna berpindah bagian.

Data yang berhasil disimpan dapat digunakan untuk jawaban berikutnya. Lampiran tervalidasi masuk ke pencarian setelah ekstraksi dan indeks siap. Pada bagian 11, AI menjelaskan kekurangan dari hasil validasi resmi. Perhitungan, kelayakan pembanding, penentuan metode dan tindakan generate tetap mengikuti workflow Local File. Alur diagram proses bisnis pada bagian sebelumnya tetap berlaku. Lihat [API workspace AI](../05-Architecture/API-Contract.md#api-workspace-ai-version-b).

### Skenario penerimaan Version B

| Skenario | Hasil yang diharapkan |
| --- | --- |
| Berpindah dari Profil ke Keuangan lalu membuka ulang panel | Thread yang sama tersedia. Konteks bagian aktif mengikuti bagian yang dibuka. |
| Satu sumber mendukung field Profil dan sejumlah baris Keuangan | Tampilkan autofill lintas bagian sebagai perubahan belum tersimpan, dengan lokasi sumber yang diizinkan. Simpan hanya item yang telah ditinjau. |
| Nilai AI muncul saat editor memakai autosave | Field hasil AI tetap belum tersimpan dan edit manual tidak tertimpa. Simpan setelah pengguna meninjau. |
| Dua sumber berbeda atau field sudah terisi | Tampilkan alternatif dan nilai saat ini. Minta konfirmasi jika pilihan menimpa nilai terisi. |
| Pengguna lain mengubah salah satu bagian sebelum apply | Tolak batch dengan konflik versi. Semua bagian tetap pada nilai terbaru dan pengguna meninjau ulang. |
| Rekan membuka draft yang sama atau hak pengguna dicabut saat job berjalan | Riwayat, usulan dan lampiran privat tidak terlihat. Rekan hanya melihat nilai yang sudah tersimpan dengan rujukan sesuai izin. Hasil job tidak disajikan kepada pengguna yang kehilangan akses. |
| PDF campuran teks dan scan | OCR hanya untuk halaman tanpa teks. Potongan yang sukses memuat locator. Halaman gagal ditampilkan sebagai hasil parsial. |
| Tabel keuangan lintas halaman atau daftar pemegang saham | Ekstraksi membaca semua potongan berurutan, menjaga baris serta identitas, dan menemukan nilai yang tidak muncul pada top-k chat. |
| Kutipan tidak cocok atau penilaian FAR dan metode TP | Kandidat tanpa bukti valid tidak mengisi form. Penilaian pengguna tetap berstatus saran. |
| Kuota habis atau rute berikutnya tidak diizinkan | Gunakan fallback gratis yang berizin jika tersedia. Tampilkan hasil parsial dan lanjutkan manual bila rute habis. |
| Parser atau worker gagal, termasuk pada bagian 11 | Edit manual tetap tersedia. Progres dan tombol generate memakai validasi resmi atas data tersimpan. |
