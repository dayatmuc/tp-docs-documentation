# System Architecture — TP Docs By System

## 1. Tujuan Dokumen

Dokumen ini memberikan gambaran visual arsitektur TP Docs sebagai SaaS multi-tenant untuk penyusunan Local File. Visual berfokus pada struktur sistem, batas komponen, penyimpanan data, integrasi eksternal, keamanan tenant, dan unit deployment.

Urutan aktivitas pengguna dan keputusan bisnis tidak dibahas di sini. Detail tersebut berada pada folder `03-Business-Flow`.

### 1.1 Keputusan arsitektur utama

`DiscountPricingService` berada di modul billing NestJS. Ia membaca harga katalog/quotation dan event aktif dari PostgreSQL, mengembalikan satu harga final untuk Next.js, payment, dan audit. Worker/webhook mencatat pemakaian sesudah pembayaran terverifikasi. Xendit hanya menerima total server yang telah dibekukan.


- User Induk, Karyawan, dan Administrator menggunakan satu aplikasi Next.js.
- Administrator menggunakan route `/admin/**`, tetapi NestJS tetap menjadi sumber otorisasi utama.
- Backend menggunakan NestJS modular monolith.
- PostgreSQL menyimpan data terstruktur dan metadata.
- Redis dan BullMQ menangani antrean serta pekerjaan asynchronous.
- Seluruh file permanen disimpan di PostgreSQL sebagai chunk `bytea`; metadata dan isi biner tetap dipisahkan secara logis.
- Node penyimpanan file pada diagram mewakili tabel `files` dan `file_blob_chunks` di PostgreSQL yang sama, bukan layanan penyimpanan eksternal.
- Pekerjaan berat dijalankan oleh background worker.
- Integrasi Resend, Xendit, AI, dan malware scanner menggunakan adapter; file memakai repository PostgreSQL internal.
- Worker mengorkestrasi job AI melalui FastAPI privat. Python menjalankan parsing, menyusun konteks RAG dan menggunakan API provider eksternal. Groq adalah kandidat utama pilot.
- Seluruh endpoint backend menggunakan prefix `/api`.
- Autentikasi pengguna reguler (revisi 6 Desember 2026) memakai onboarding progresif dan batas `AuthApiAdapter` di frontend. Milestone saat ini memakai mock adapter; NestJS tetap menjadi sumber otorisasi saat backend dibangun (§8.2).
- Selisih yang diketahui: dokumen arsitektur memakai PostgreSQL, sedangkan baseline kode saat ini Prisma MySQL. Pekerjaan autentikasi tidak mengubah engine database.

---

## 2. Legenda Visual

| Notasi | Arti |
| --- | --- |
| Garis penuh `→` | Komunikasi synchronous atau dependency langsung |
| Garis putus-putus `⇢` | Pekerjaan asynchronous atau alternatif deployment |
| Garis tebal `⇒` | Webhook dari layanan eksternal |
| Kotak biru | Aplikasi atau service TP Docs |
| Kotak hijau | Penyimpanan data |
| Kotak jingga | Layanan eksternal |
| Kotak abu-abu | Aktor, batas keamanan, atau catatan arsitektur |

---

## 3. System Context Diagram

Diagram berikut memperlihatkan aktor, sistem TP Docs, dan layanan eksternal pada tingkat tertinggi.

```mermaid
flowchart LR
    subgraph ACTORS["Aktor TP Docs"]
        OWNER["User Induk"]
        EMPLOYEE["Karyawan"]
        ADMIN["Administrator"]
    end

    subgraph TPDOCS["TP Docs SaaS"]
        WEB["Satu Aplikasi Web<br/>Next.js"]
        API["Backend API<br/>NestJS Modular Monolith"]
        WORKER["Background Worker<br/>BullMQ"]
    end

    subgraph DATA["Penyimpanan"]
        DB[("PostgreSQL")]
        REDIS[("Redis")]
        STORAGE[("PostgreSQL<br/>Binary File Tables")]
    end

    subgraph EXTERNAL["Layanan Eksternal"]
        RESEND["Resend<br/>Transactional Email"]
        XENDIT["Xendit<br/>Payment Gateway"]
        AI["API AI eksternal"]
        MALWARE["Malware Scanner"]
    end

    OWNER -->|"Portal perusahaan"| WEB
    EMPLOYEE -->|"Portal perusahaan"| WEB
    ADMIN -->|"Route /admin"| WEB
    WEB -->|"HTTPS /api"| API

    API --> DB
    API --> REDIS
    API --> STORAGE
    API -.->|"Job asynchronous"| WORKER
    WORKER --> REDIS
    WORKER --> STORAGE
    WORKER --> RESEND
    WORKER --> XENDIT
    WORKER -->|"Kredensial layanan"| AISVC["FastAPI privat"]
    AISVC --> AI
    WORKER --> MALWARE

    classDef actor fill:#f3f4f6,stroke:#4b5563,color:#111827
    classDef app fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef data fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef external fill:#ffedd5,stroke:#ea580c,color:#7c2d12

    class OWNER,EMPLOYEE,ADMIN actor
    class WEB,API,WORKER,AISVC app
    class DB,REDIS,STORAGE data
    class RESEND,XENDIT,AI,MALWARE external
```

### 3.1 Batas konteks

- Aplikasi web tidak menyimpan credential provider eksternal.
- Browser tidak mengakses PostgreSQL atau Redis secara langsung.
- Semua keputusan akses data dilakukan oleh backend.
- Konten file hanya dapat di-stream oleh backend setelah validasi tenant, assignment, status scan, paket, dan hak format.
- Administrator tidak memperoleh akses otomatis ke isi Local File hanya karena menggunakan route `/admin/**`.

---

## 4. Application Container Diagram

### Struktur folder Lean Modular Monorepo

```text
tp-docs/
├── apps/
│   ├── web/                    # Next.js — Frontend
│   ├── api/                    # NestJS — Backend & Worker
│   └── ai/                     # Python — AI Processing
│
├── packages/
│   └── contracts/              # Shared API contracts
│
├── docs/                       # Dokumentasi teknis
├── .github/
│   └── workflows/              # CI/CD
│
├── docker-compose.yml
├── pnpm-workspace.yaml
├── pnpm-lock.yaml
├── package.json
├── .gitignore
└── README.md
```

| Lokasi | Isi dan tanggung jawab |
| --- | --- |
| `apps/web/src/` | `app/` untuk routing dan `app/providers.tsx`, `components/` untuk atoms, molecules, organisms dan templates, `features/` untuk state dan logika UI per fitur, serta `lib/` untuk utilitas umum. |
| `apps/api/` | `prisma/` untuk skema dan migrasi. `src/modules/` berisi modul NestJS menurut fitur, dengan `src/common/`, `config/`, `database/` dan `queue/` untuk kebutuhan lintas modul. `src/main.ts` menjalankan REST API dan `src/worker.ts` menjalankan BullMQ melalui `worker.module.ts`. |
| `apps/ai/` | `app/main.py` untuk FastAPI, `app/routers/` untuk API privat, `app/parsers/` untuk parsing, `app/services/` untuk RAG, pemetaan field dan diagram, serta `app/providers/`, `app/prompts/` dan `app/schemas/` untuk provider, prompt berversi dan schema Pydantic. Dependensi dikunci melalui `pyproject.toml` dan `uv.lock`. |
| `packages/contracts/` | DTO dan schema TypeScript yang dibutuhkan web dan NestJS. FastAPI menerbitkan spesifikasi OpenAPI privat dari schema Python. |

Dockerfile berada pada setiap aplikasi. Docker Compose menjalankan empat proses aplikasi: web, API, worker, dan AI Service. API dan worker memakai satu codebase serta build NestJS, dengan entry point dan kapasitas terpisah. pnpm mencakup web, API, dan contracts. `uv` mengelola Python. Nx dapat ditambahkan saat kebutuhan otomasi build meningkat.

Web memuat halaman publik, portal User Induk dan Karyawan, serta portal Administrator.

Pohon dasar mengikuti struktur usulan Lean Modular Monorepo.

#### Detail apps/web

```text
apps/web/
├── public/
│
├── src/
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── globals.css
│   │   ├── providers.tsx
│   │   │
│   │   ├── (public)/
│   │   │   ├── page.tsx
│   │   │   └── pricing/
│   │   │       └── page.tsx
│   │   │
│   │   ├── (auth)/
│   │   │   ├── layout.tsx
│   │   │   ├── login/
│   │   │   ├── register/
│   │   │   └── forgot-password/
│   │   │
│   │   ├── (portal)/
│   │   │   ├── layout.tsx
│   │   │   ├── dashboard/
│   │   │   ├── local-files/
│   │   │   ├── comparables/
│   │   │   ├── organization/
│   │   │   ├── members/
│   │   │   ├── activities/
│   │   │   ├── analytics/
│   │   │   ├── subscription/
│   │   │   └── settings/
│   │   │
│   │   └── admin/
│   │       ├── layout.tsx
│   │       ├── page.tsx
│   │       ├── users/
│   │       ├── organizations/
│   │       ├── enterprise/
│   │       ├── subscriptions/
│   │       ├── payments/
│   │       ├── operations/
│   │       ├── maintenance/
│   │       ├── integrations/
│   │       ├── security/
│   │       ├── data/
│   │       └── settings/
│   │
│   ├── components/
│   │   ├── atoms/
│   │   ├── molecules/
│   │   ├── organisms/
│   │   └── templates/
│   │
│   ├── features/
│   │   ├── auth/
│   │   ├── local-file/
│   │   ├── subscription/
│   │   ├── organization/
│   │   ├── payment/
│   │   └── admin/
│   │
│   ├── lib/
│   │   ├── api.ts
│   │   ├── auth.ts
│   │   └── utils.ts
│   │
│   └── proxy.ts
│
├── Dockerfile
├── next.config.ts
├── tsconfig.json
└── package.json
```

Gunakan `proxy.ts` dengan Next.js 16 atau `middleware.ts` pada versi sebelumnya.

##### Atomic Design di apps/web/src/components

```text
components/
├── atoms/
│   ├── button.tsx
│   ├── input.tsx
│   ├── badge.tsx
│   ├── checkbox.tsx
│   └── skeleton.tsx
│
├── molecules/
│   ├── form-field.tsx
│   ├── search-input.tsx
│   ├── pagination.tsx
│   └── status-indicator.tsx
│
├── organisms/
│   ├── shared/
│   │   ├── data-table.tsx
│   │   └── confirmation-dialog.tsx
│   ├── portal/
│   │   ├── portal-sidebar.tsx
│   │   └── local-file-navigation.tsx
│   ├── admin/
│   │   ├── admin-sidebar.tsx
│   │   └── admin-user-table.tsx
│   └── ai/
│       ├── ai-chat-panel.tsx
│       ├── ai-chat-composer.tsx
│       └── ai-proposal-review.tsx
│
└── templates/
    └── local-file-workspace.tsx
```

##### Fitur Local File di apps/web/src/features

```text
features/
└── local-file/
    ├── local-file.api.ts
    ├── local-file.types.ts
    ├── local-file.schema.ts
    ├── use-local-file.ts
    │
    ├── sections/
    │   ├── company-profile/
    │   ├── ownership-management/
    │   ├── business-strategy/
    │   ├── financial-summary/
    │   ├── affiliates-competitors/
    │   ├── industry-overview/
    │   ├── affiliated-transactions/
    │   ├── far-analysis/
    │   ├── method-selection/
    │   ├── comparables/
    │   └── review-generate/
    │
    └── ai/
        ├── ai.api.ts
        ├── ai.types.ts
        ├── use-ai-chat.ts
        └── use-ai-proposals.ts
```

##### Routing Local File

```text
app/(portal)/local-files/
├── page.tsx
├── create/
│   └── page.tsx
└── [id]/
    ├── layout.tsx
    ├── page.tsx
    └── [section]/
        └── page.tsx
```

#### Detail apps/api

```text
apps/api/
├── prisma/
│   ├── schema.prisma
│   └── migrations/
│
├── src/
│   ├── modules/
│   │   ├── auth/
│   │   ├── users/
│   │   ├── organizations/
│   │   ├── local-files/
│   │   ├── subscriptions/
│   │   ├── payments/
│   │   ├── files/
│   │   ├── documents/
│   │   ├── ai/
│   │   ├── notifications/
│   │   ├── admin/
│   │   └── audit/
│   │
│   ├── common/
│   │   ├── guards/
│   │   ├── decorators/
│   │   ├── filters/
│   │   └── interceptors/
│   │
│   ├── config/
│   ├── database/
│   ├── queue/
│   │
│   ├── app.module.ts
│   ├── main.ts
│   ├── worker.module.ts
│   └── worker.ts
│
├── test/
├── Dockerfile
├── nest-cli.json
├── tsconfig.json
└── package.json
```

##### Contoh modul payments

```text
payments/
├── payments.module.ts
├── payments.controller.ts
├── payments.service.ts
├── payments.repository.ts
│
├── dto/
│   ├── create-payment.dto.ts
│   └── create-refund.dto.ts
│
├── providers/
│   ├── payment-provider.interface.ts
│   └── xendit.provider.ts
│
├── refund.service.ts
├── webhook.service.ts
└── payments.service.spec.ts
```

#### Detail apps/ai

```text
apps/ai/
├── app/
│   ├── main.py
│   ├── config.py
│   │
│   ├── routers/
│   │   ├── chat.py
│   │   ├── extraction.py
│   │   └── generation.py
│   │
│   ├── services/
│   │   ├── chat.py
│   │   ├── extraction.py
│   │   ├── field_mapping.py
│   │   ├── retrieval.py
│   │   └── business_process.py
│   │
│   ├── parsers/
│   │   ├── pdf.py
│   │   ├── docx.py
│   │   └── spreadsheet.py
│   │
│   ├── providers/
│   │   ├── base.py
│   │   └── groq.py
│   │
│   ├── schemas/
│   │   ├── chat.py
│   │   ├── extraction.py
│   │   └── proposal.py
│   │
│   └── prompts/
│       ├── assistant.md
│       ├── extraction.md
│       ├── field_mapping.md
│       └── business_process.md
│
├── tests/
├── pyproject.toml
├── uv.lock
├── Dockerfile
└── .env.example
```

Router FastAPI menerima pekerjaan dari worker melalui jaringan privat. NestJS memeriksa hak akses, menyediakan input yang diizinkan, dan menyimpan hasil yang telah divalidasi.

Diagram container memperlihatkan komponen runtime utama dan jalur komunikasi di dalam platform.

```mermaid
flowchart TB
    BROWSER["Browser<br/>User Induk, Karyawan, Administrator"]

    subgraph EDGE["Edge dan Transport Security"]
        WAF["TLS Termination<br/>WAF atau Reverse Proxy"]
    end

    subgraph APPLICATION["TP Docs Application"]
        WEB["apps/web<br/>Next.js<br/>Public + Portal + /admin"]
        API["apps/api<br/>NestJS Modular Monolith<br/>REST /api"]
        WORKER["apps/api · src/worker.ts<br/>NestJS + BullMQ"]
        DOCGEN["Document Generation<br/>DOCX + PDF Conversion"]
    end

    subgraph PLATFORM_DATA["Platform Data Services"]
        POSTGRES[("Managed PostgreSQL<br/>Data, Metadata, dan File Biner")]
        REDIS[("Managed Redis<br/>Queue, Lock, Cache")]
        OBJECT[("PostgreSQL files + file_blob_chunks<br/>Penyimpanan Privat")]
        SECRET["Secret Manager"]
    end

    subgraph PROVIDERS["External Providers"]
        RESEND["Resend"]
        XENDIT["Xendit"]
        AIPROVIDER["AI Provider"]
        SCANNER["Malware Scanner"]
    end

    BROWSER -->|"HTTPS"| WAF
    WAF --> WEB
    WEB -->|"HTTPS /api"| API

    API -->|"Query dan transaction"| POSTGRES
    API -->|"Enqueue dan short-lived lock"| REDIS
    API -->|"Metadata dan byte streaming"| OBJECT
    API -->|"Read runtime secret"| SECRET

    REDIS -.->|"Consume BullMQ job"| WORKER
    WORKER --> POSTGRES
    WORKER --> OBJECT
    WORKER --> DOCGEN
    WORKER --> RESEND
    WORKER --> XENDIT
    WORKER -->|"HTTPS privat"| AISVC["apps/ai<br/>Python + FastAPI"]
    AISVC --> AIPROVIDER
    WORKER --> SCANNER
    WORKER -->|"Read runtime secret"| SECRET


    classDef client fill:#f3f4f6,stroke:#4b5563,color:#111827
    classDef app fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef data fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef external fill:#ffedd5,stroke:#ea580c,color:#7c2d12

    class BROWSER,WAF client
    class WEB,API,WORKER,AISVC,DOCGEN app
    class POSTGRES,REDIS,OBJECT,SECRET data
    class RESEND,XENDIT,AIPROVIDER,SCANNER external
```

### 4.1 Aturan container

- `apps/web` merupakan satu deployment untuk halaman publik, autentikasi, portal perusahaan, dan portal Administrator.
- `apps/api` merupakan sumber authentication, authorization, tenant validation, dan business rule.
- Entry point `apps/api/src/worker.ts` menangani pekerjaan asynchronous.
- `apps/ai` menyediakan parsing dan pemrosesan AI melalui jaringan privat.
- Worker dapat di-scale terpisah dari API.
- Secret hanya dibaca server-side oleh API atau worker yang berwenang.

---

## 5. Module Architecture — NestJS Modular Monolith

Modular monolith memisahkan domain secara logis dalam satu backend deployment. Pemisahan ini menjaga konsistensi transaksi tanpa menambah kompleksitas jaringan microservices pada tahap MVP.

```mermaid
flowchart TB
    subgraph PRESENTATION["Presentation Layer"]
        CONTROLLERS["REST Controllers<br/>/api"]
        GUARDS["Authentication, Permission,<br/>Tenant dan Document Guards"]
        WEBHOOKS["Verified Webhook Controllers"]
    end

    subgraph MODULES["Application dan Domain Modules"]
        IDENTITY["Identity dan Authorization"]
        ORG["Organization dan Membership"]
        LOCALFILE["Local File dan Benchmarking"]
        DOCUMENT["Document Generation<br/>dan File Management"]
        COMMERCIAL["Subscription, Quota, Billing,<br/>Payment, Refund, Withdrawal"]
        AICONTENT["AI Content dan Workspace RAG"]
        NOTIFICATION["Notification"]
        GOVERNANCE["Audit dan Administrator"]
    end

    subgraph PORTS["Application Ports"]
        STORAGEPORT["BinaryFileRepository"]
        PAYMENTPORT["PaymentProvider"]
        EMAILPORT["EmailProvider"]
        AIPORT["AiProcessingClient"]
        REPOSITORYPORT["Repository Interfaces"]
        QUEUEPORT["JobQueue"]
    end

    subgraph ADAPTERS["Infrastructure Adapters"]
        PRISMA["Prisma Repositories"]
        BINARYADAPTER["PostgreSQL Binary Repository"]
        XENDITADAPTER["Xendit Adapter"]
        RESENDADAPTER["Resend Adapter"]
        EXTERNALAIADAPTER["Client FastAPI privat"]
        BULLMQADAPTER["BullMQ Adapter"]
    end

    CONTROLLERS --> GUARDS
    WEBHOOKS --> GUARDS
    GUARDS --> IDENTITY
    GUARDS --> ORG
    GUARDS --> LOCALFILE
    GUARDS --> DOCUMENT
    GUARDS --> COMMERCIAL
    GUARDS --> AICONTENT
    GUARDS --> GOVERNANCE

    IDENTITY --> REPOSITORYPORT
    ORG --> REPOSITORYPORT
    LOCALFILE --> REPOSITORYPORT
    LOCALFILE --> STORAGEPORT
    DOCUMENT --> STORAGEPORT
    DOCUMENT --> QUEUEPORT
    COMMERCIAL --> PAYMENTPORT
    COMMERCIAL --> REPOSITORYPORT
    AICONTENT --> AIPORT
    AICONTENT --> QUEUEPORT
    NOTIFICATION --> EMAILPORT
    NOTIFICATION --> QUEUEPORT
    GOVERNANCE --> REPOSITORYPORT

    REPOSITORYPORT --> PRISMA
    STORAGEPORT --> BINARYADAPTER
    PAYMENTPORT --> XENDITADAPTER
    EMAILPORT --> RESENDADAPTER
    AIPORT -.->|"HTTPS privat"| EXTERNALAIADAPTER
    QUEUEPORT --> BULLMQADAPTER

    classDef presentation fill:#f3f4f6,stroke:#4b5563,color:#111827
    classDef module fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef port fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef adapter fill:#dcfce7,stroke:#16a34a,color:#14532d

    class CONTROLLERS,GUARDS,WEBHOOKS presentation
    class IDENTITY,ORG,LOCALFILE,DOCUMENT,COMMERCIAL,AICONTENT,NOTIFICATION,GOVERNANCE module
    class STORAGEPORT,PAYMENTPORT,EMAILPORT,AIPORT,REPOSITORYPORT,QUEUEPORT port
    class PRISMA,BINARYADAPTER,XENDITADAPTER,RESENDADAPTER,EXTERNALAIADAPTER,BULLMQADAPTER adapter
```

### 5.1 Dependency rule

- Domain dan application module bergantung pada interface, bukan SDK vendor.
- Infrastructure adapter mengimplementasikan interface yang ditetapkan application layer.
- Controller tidak mengakses Prisma, Redis, SDK Xendit, SDK Resend, atau repository file secara langsung.
- Perubahan vendor tidak mengubah kontrak domain selama interface tetap kompatibel.

---

## 6. Data dan Asynchronous Processing

Diagram ini menunjukkan pergerakan data teknis dan hubungan synchronous, asynchronous, serta webhook. Diagram ini bukan business flow pengguna.

```mermaid
flowchart LR
    WEB["Next.js Web"]
    API["NestJS API"]
    DB[("PostgreSQL<br/>Structured Data, Metadata,<br/>Job Status, Audit Log")]
    REDIS[("Redis<br/>BullMQ, Lock, Cache Terbatas")]
    WORKER["BullMQ Worker"]
    STORAGE[("PostgreSQL File Tables<br/>Upload, Template,<br/>DOCX, PDF, Benchmarking")]
    RESEND["Resend"]
    XENDIT["Xendit"]
    AI["AI Provider"]
    SCANNER["Malware Scanner"]
    IDEMPOTENCY["Webhook Verification<br/>dan Idempotency"]

    WEB -->|"Request /api"| API
    API -->|"Transaction dan metadata"| DB
    API -->|"Publish job"| REDIS
    REDIS -.->|"Consume job"| WORKER

    WORKER -->|"Status dan hasil"| DB
    WORKER -->|"Read atau write chunks"| STORAGE
    WORKER --> RESEND
    WORKER --> XENDIT
    WORKER --> AISVC["FastAPI privat"]
    AISVC --> AI
    WORKER --> SCANNER

    XENDIT ==>|"Payment, refund, payout webhook"| IDEMPOTENCY
    RESEND ==>|"Delivery status webhook"| IDEMPOTENCY
    IDEMPOTENCY --> API
    API -->|"Event ID dan status terverifikasi"| DB

    API -->|"Stream file terautentikasi"| WEB

    classDef app fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef data fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef external fill:#ffedd5,stroke:#ea580c,color:#7c2d12
    classDef control fill:#f3f4f6,stroke:#4b5563,color:#111827

    class WEB,API,WORKER,AISVC app
    class DB,REDIS,STORAGE data
    class RESEND,XENDIT,AI,SCANNER external
    class IDEMPOTENCY control
```

### 6.1 Data ownership

- PostgreSQL merupakan sumber kebenaran data bisnis, status, metadata `files`, dan chunk biner `file_blob_chunks`.
- Redis bukan sumber kebenaran permanen.
- Isi file biner disimpan pada `file_blob_chunks.content` bertipe `bytea` di PostgreSQL; metadata disimpan terpisah pada `files`.
- File ID, checksum, MIME type, ukuran, jumlah chunk, tenant, dan status scan disimpan sebagai metadata.
- Webhook disimpan dan diproses secara idempotent.
- Setiap background job membawa tenant context dan correlation ID yang tervalidasi.

---

## 7. RAG dan API AI eksternal

Workspace mengambil konteks dari field tersimpan, potongan sumber dan percakapan pribadi yang diizinkan. Diagram proses bisnis memakai kontrak fase melalui port provider yang sama.

```mermaid
flowchart LR
    WEB["Next.js"] --> API["NestJS"]
    API --> QUEUE["BullMQ"]
    QUEUE --> WORKER["NestJS Worker: otorisasi dan orkestrasi"]
    WORKER --> DB["PostgreSQL"]
    DB --> WORKER
    WORKER --> AISVC["FastAPI privat: parsing, ekstraksi dan RAG chat"]
    AISVC --> PROVIDER["API AI eksternal"]
    PROVIDER --> AISVC
    AISVC -->|"Hasil terstruktur"| WORKER
```

NestJS mengambil data yang diizinkan dari PostgreSQL dan memvalidasi hasil sebelum menyimpannya. FastAPI menggunakan adapter model dengan konfigurasi server. Groq adalah kandidat utama pilot. Lihat [arsitektur AI](./AI-Processing-Architecture.md#6-ekstraksi-autofill-dan-rag-chat).

## 8. Security dan Tenant Boundary

Keamanan diterapkan berlapis. Route frontend membantu navigasi, tetapi backend tetap melakukan validasi untuk setiap request.

```mermaid
flowchart TB
    REQUEST["HTTPS Request"]

    subgraph EDGE["Edge Security"]
        TLS["TLS, WAF atau Reverse Proxy"]
    end

    subgraph WEB_LAYER["Next.js Security Boundary"]
        SESSION["Session Check"]
        ROUTE["Route Protection<br/>Portal atau /admin"]
    end

    subgraph API_LAYER["NestJS Security Boundary"]
        AUTH["Authentication Guard"]
        PERMISSION["Role dan Permission Guard"]
        TENANT["Tenant Validation"]
        ASSIGNMENT["Document Assignment Validation<br/>bila resource berupa dokumen"]
        SERVICE["Application Service"]
    end

    subgraph DATA_BOUNDARY["Tenant-aware Data Boundary"]
        DB[("PostgreSQL<br/>organization_id dan constraint")]
        OBJECT[("File Metadata + bytea Chunks<br/>tenant validation")]
        CACHE[("Redis<br/>tenant-scoped key dan job context")]
    end

    AUDIT[("Append-only Audit Log")]
    DENIED["401 atau 403<br/>tanpa membuka data"]

    REQUEST --> TLS
    TLS --> SESSION
    SESSION --> ROUTE
    ROUTE --> AUTH
    AUTH --> PERMISSION
    PERMISSION --> TENANT
    TENANT --> ASSIGNMENT
    ASSIGNMENT --> SERVICE

    AUTH -.->|"Jika tidak valid"| DENIED
    PERMISSION -.->|"Jika tidak berwenang"| DENIED
    TENANT -.->|"Jika tenant berbeda"| DENIED
    ASSIGNMENT -.->|"Jika tidak ditugaskan"| DENIED

    SERVICE --> DB
    SERVICE --> OBJECT
    SERVICE --> CACHE

    AUTH -.-> AUDIT
    PERMISSION -.-> AUDIT
    TENANT -.-> AUDIT
    SERVICE -.-> AUDIT

    classDef control fill:#f3f4f6,stroke:#4b5563,color:#111827
    classDef app fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef data fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef denied fill:#fee2e2,stroke:#dc2626,color:#7f1d1d

    class REQUEST,TLS,SESSION,ROUTE control
    class AUTH,PERMISSION,TENANT,ASSIGNMENT,SERVICE app
    class DB,OBJECT,CACHE,AUDIT data
    class DENIED denied
```

### 8.1 Aturan keamanan

- `/admin/**` hanya dapat digunakan role `ADMINISTRATOR`.
- Mengetahui URL `/admin` tidak memberikan hak akses.
- User Induk dan Karyawan yang mencoba mengakses resource Administrator menerima `403 Forbidden`.
- User Induk hanya dapat mengakses organisasinya.
- Karyawan aktif dapat membuat dan mengakses dokumen buatannya atau dokumen dengan penugasan aktif. User Induk tidak mendapat akses isi atau metadata dokumen privat buatan Karyawan selama membership pembuat aktif, kecuali pembuat membagikannya; pengambilalihan setelah pencabutan membership diaudit.
- Administrator tidak otomatis dapat membaca isi dokumen pelanggan.
- Tenant context diterapkan pada query metadata file, pembacaan chunk, cache key, queue job, search, dan background process.
- Akses file menggunakan streaming NestJS dengan otorisasi resource dan HTTP Range bila diperlukan.
- Secret tidak pernah dikirim ke browser.

### 8.2 Autentikasi, onboarding, dan konteks pribadi

Kategori: **Current MVP**, **Deferred security enhancements**, **Unchanged existing requirements**, **New individual-user requirements** ([01-Authentication §1.1](../03-Business-Flow/01-Authentication.md#11-kategori-status-persyaratan)).

```mermaid
flowchart LR
    PAGE["Route app/(auth)/*/page.tsx<br/>halaman server metadata tipis"]
    CLIENT["Client features/auth/*-client.tsx<br/>register, login, verify-email,<br/>forgot-password, reset-password, invitation"]
    ORG["Presentasi components/organisms/auth/<br/>props dan callback saja"]
    HOOKS["Hook features/auth/shared<br/>useRegistrationSession, useAuthActions, useAuthSession"]
    ADAPTER{"AuthApiAdapter<br/>getAuthAdapter / AuthAdapterProvider"}
    MOCK["Mock adapter<br/>Current MVP, sessionStorage tab"]
    REAL["Adapter API nyata<br/>Deferred"]
    API["NestJS /api/auth, /api/invitations,<br/>/api/workspaces — Deferred"]
    DB[("Database<br/>Deferred")]

    PAGE --> CLIENT
    CLIENT --> ORG
    CLIENT --> HOOKS
    HOOKS --> ADAPTER
    ADAPTER -->|"sekarang"| MOCK
    ADAPTER -.->|"follow-up"| REAL
    REAL -.-> API
    API -.-> DB
```

| Kategori | Ketentuan arsitektur |
| --- | --- |
| **Current MVP** | Struktur V2 (AUTH-V2-5): setiap folder route `app/(auth)/…` hanya berisi `page.tsx` (metadata + satu client), tanpa file layar atau helper di `app/`; tidak ada `app/(portal)/workspace` atau `app/(personal)`. Client di `apps/web/src/features/auth/*-client.tsx` memanggil hook di `apps/web/src/features/auth/shared/` dan merender organisme presentasi di `components/organisms/auth/`. Adapter, hook, skema, copy, dan route bersama memiliki satu pemilik (Lane A); hook memanggil `AuthApiAdapter` dari `packages/contracts/src/auth.ts`. Implementasi default `createMockAuthAdapter()` deterministik; draft nonrahasia di `sessionStorage` tab, kata sandi tidak pernah disimpan. Mock tidak mengeluarkan cookie, sehingga `proxy.ts` tetap memperlakukan pengguna sebagai belum masuk pada route portal yang dilindungi. UI memakai Atomic Design, token Chocolate dari `globals.css`, Geist Sans, Lucide, dan tata letak terbagi merek/formulir ([inventaris layar](../03-Business-Flow/08-Auth-Screen-Inventory.md)). Verifikasi email tidak menjadi gerbang registrasi; tautan dikirim mock di latar belakang dan `/verify-email` adalah landing mandiri. |
| **Deferred security enhancements** | Modul NestJS auth/users/organizations/workspaces, hashing, email transaksional melalui adapter Resend dan worker notifikasi, cookie sesi HttpOnly + CSRF, `GET /api/auth/me`, rate limiting terdistribusi di Redis, guard yang memeriksa membership aktif (bukan role global), resolver tujuan dan entitlement, serta audit onboarding. Siklus token verifikasi (hash, 30 menit, sekali pakai, pembatalan saat email diubah, anti-replay), kebijakan sesi untuk akun belum terverifikasi, dan pengingat verifikasi dalam aplikasi juga ditunda. Adapter nyata dipasang melalui batas adapter tanpa mengubah halaman. |
| **Unchanged existing requirements** | Route protection frontend tidak menggantikan otorisasi backend; `/admin/**` hanya untuk `ADMINISTRATOR` dengan MFA dan kontrol risiko yang tidak berubah; isolasi tenant §8.1; secret tidak dikirim ke browser. |
| **New individual-user requirements** | Konteks aktif bersifat diskriminatif: `organization` (membership aktif), `personal` (ruang kerja pribadi milik sendiri), atau `none`. Konteks pribadi tidak memiliki `organization_id`, membership, atau peran perusahaan; guard tenant menolaknya pada endpoint organisasi, dan personal guard hanya mengizinkan pemilik ruang kerja. Tujuan pengguna individu adalah `/dashboard` tanpa hak tambahan; tidak ada endpoint status akses pribadi (V2). Dokumen dan penagihan pribadi di luar cakupan. |

---

## 9. Deployment View

Diagram deployment memisahkan unit aplikasi, managed data service, secret, dan provider eksternal.

```mermaid
flowchart TB
    subgraph ENVIRONMENTS["Environment Terisolasi"]
        DEV["Development<br/>Credential dan resource development"]
        STAGING["Staging<br/>Credential dan resource staging"]
        PROD["Production<br/>Credential dan resource production"]
    end

    subgraph PROD_REGION["Production Cloud Region — Pending Validation"]
        EDGE["WAF atau Reverse Proxy"]

        subgraph COMPUTE["Container Compute"]
            WEB["Next.js Web Container"]
            API["NestJS API Container"]
            WORKER["BullMQ Worker Container"]
            AISVC["Python FastAPI Container · privat"]
        end

        subgraph MANAGED_DATA["Managed Data Services"]
            POSTGRES[("PostgreSQL")]
            REDIS[("Redis")]
            STORAGE[("PostgreSQL Binary File Tables")]
            SECRETS["Secret Manager"]
        end
    end

    subgraph EXTERNAL["External Services"]
        RESEND["Resend"]
        XENDIT["Xendit"]
        EXTERNALAI["API AI eksternal"]
        SCANNER["Malware Scanner"]
    end

    DEV -.->|"Resource terpisah"| EDGE
    STAGING -.->|"Resource terpisah"| EDGE
    PROD --> EDGE

    EDGE --> WEB
    WEB --> API
    API --> POSTGRES
    API --> REDIS
    API --> STORAGE
    API --> SECRETS

    REDIS -.-> WORKER
    WORKER --> POSTGRES
    WORKER --> STORAGE
    WORKER --> SECRETS
    WORKER --> RESEND
    WORKER --> XENDIT
    WORKER --> SCANNER
    WORKER -->|"HTTPS privat"| AISVC
    AISVC -->|"HTTPS"| EXTERNALAI

    classDef environment fill:#f3f4f6,stroke:#4b5563,color:#111827
    classDef app fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef data fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef external fill:#ffedd5,stroke:#ea580c,color:#7c2d12

    class DEV,STAGING,PROD,EDGE environment
    class WEB,API,WORKER,AISVC app
    class POSTGRES,REDIS,STORAGE,SECRETS data
    class RESEND,XENDIT,EXTERNALAI,SCANNER external
```

### 9.1 Deployment constraints

- Development, staging, dan production tidak berbagi database, Redis, API key, atau credential payment.
- Web, proses API, proses worker, dan FastAPI dapat di-scale secara terpisah.
- Managed PostgreSQL dan Redis direkomendasikan untuk production.
- Region cloud, malware scanner, dan model AI final berstatus **Pending Validation**.
- Backup, retensi, dan disaster recovery mengikuti Non-Functional Requirements.

---

## 10. Tanggung Jawab Komponen

| Komponen | Tanggung jawab utama | Tidak boleh dilakukan |
| --- | --- | --- |
| Next.js Web | Rendering UI, route, session boundary awal, dan pemanggilan `/api` | Mengakses database atau menyimpan secret provider |
| NestJS API | Authentication, authorization, tenant validation, business rule, dan kontrak REST | Mempercayai role, harga, tenant, atau file ID dari frontend tanpa validasi |
| BullMQ Worker | Orkestrasi dan retry job. Validasi serta persistence hasil Python. | Menjalankan job tanpa tenant context atau idempotency |
| Python FastAPI | Parsing, penyusunan konteks RAG, inferensi API, dan hasil terstruktur | Mengubah Local File atau menerima request frontend |
| PostgreSQL | Data bisnis, metadata `files`, chunk biner `file_blob_chunks`, status, dan audit log | Mengekspos isi chunk ke browser atau mengambilnya pada query daftar |
| Redis | Queue, lock sementara, rate-control, dan cache terbatas | Menjadi sumber kebenaran data bisnis permanen |
| PostgreSQL Binary Repository | Upload, template, benchmarking, DOCX, dan PDF privat | Mengekspos BLOB langsung atau mengambilnya pada query daftar |
| Document Generator | Menghasilkan DOCX dan PDF dari snapshot data tervalidasi | Mengubah business data sumber |
| Resend Adapter | Mengirim email transactional dan memetakan delivery status | Menjadi mailbox pelanggan atau menyimpan password/reset token pada log |
| Xendit Adapter | Payment, refund, balance, payout, webhook, dan status mapping | Menetapkan harga paket atau mengubah business rule |
| Adapter provider di Python | Memetakan request dan respons API AI ke schema internal. NestJS memvalidasi kembali hasil sebelum persistence. | Menyimpan prompt lintas tenant atau melatih model otomatis dari data pelanggan |
| Malware Scanner | Memindai upload dan memberi hasil scan | Membuka akses file yang belum dinyatakan aman |
| Secret Manager | Menyimpan dan merotasi credential runtime | Mengirim secret ke browser atau source code |

---

## 11. Jenis Data dan Lokasi Penyimpanan

| Jenis data | Lokasi utama | Perlindungan teknis |
| --- | --- | --- |
| Akun, organisasi, membership | PostgreSQL | Encryption at rest, constraint, tenant validation |
| Profil perusahaan dan NPWP | PostgreSQL | Least privilege, masking pada log, tenant scope |
| Data Local File dan FAR | PostgreSQL | Tenant scope, authorization, audit |
| Transaksi afiliasi dan benchmarking | PostgreSQL | Transaction, versioning, tenant scope |
| Metadata file | PostgreSQL `files` | File ID, checksum, jumlah chunk, status konten, status scan, dan retensi |
| Excel, PDF, DOCX, template | PostgreSQL `files` + `file_blob_chunks` | Encryption, tenant validation, checksum, API streaming |
| Queue dan job sementara | Redis | Tenant context, TTL, access restriction |
| Lock dan cache sementara | Redis | TTL, tenant-scoped key, tidak menyimpan secret |
| Credential provider | Secret manager | Access policy dan rotation |
| Audit log | PostgreSQL atau audit store terkontrol | Append-only dari aplikasi dan retensi minimal sesuai NFR |

---

## 12. Integrasi Eksternal dan Adapter

| Integrasi | Interface internal | Adapter | Arah komunikasi | Status keputusan |
| --- | --- | --- | --- | --- |
| Transactional email | `EmailProvider` | Resend adapter | Outbound API dan inbound delivery webhook | Dipilih |
| Payment gateway | `PaymentProvider` | Xendit adapter | Outbound API dan inbound verified webhook | Kandidat utama; kontrak perlu validasi |
| File storage | `BinaryFileRepository` | PostgreSQL binary repository | Server-side upload dan authenticated streaming | Aktif |
| Pemrosesan AI | `AiProcessingClient` di NestJS | FastAPI privat dan adapter provider di Python | HTTPS privat dan outbound API | Groq untuk pilot |
| Malware scanning | `MalwareScanner` | Provider adapter | Internal atau outbound API | Vendor Pending Validation |

---

## 13. Aturan Arsitektur yang Wajib Dijaga

- Frontend mengunggah, membuka preview, dan mengunduh file hanya melalui endpoint NestJS `/api`; tidak ada akses langsung ke PostgreSQL atau penyimpanan file.
- SDK vendor hanya berada pada infrastructure adapter.
- Domain module tidak mengimpor SDK Resend, Xendit, provider AI, atau implementasi repository file.
- Background job wajib idempotent, memiliki batas retry, dan membawa tenant context.
- Webhook wajib diverifikasi dan dideduplicasi sebelum mengubah status internal.
- Database—including metadata dan chunk file—Redis, search, dan queue harus mempertahankan isolasi organisasi.
- Route protection frontend tidak menggantikan backend authorization.
- Mock adapter autentikasi tidak boleh diperlakukan sebagai kontrol keamanan; tidak ada cookie palsu atau bypass guard untuk demo.
- Data rahasia tidak dimasukkan ke log, telemetry, atau error message.
- Perubahan arsitektur utama dicatat dalam Architecture Decision Record.

---

## 14. Arsitektur Integrasi Xendit

### 14.1 Payment Boundary

```mermaid
flowchart LR
    WEB[Next.js] -->|/api checkout dan status| API[NestJS Billing Module]
    API --> DOMAIN[Payment Domain]
    DOMAIN --> PORT[PaymentProvider Port]
    PORT --> ADAPTER[Xendit Adapter]
    ADAPTER -->|POST /sessions| XENDIT[Xendit API]
    XENDIT -->|payment_link_url| ADAPTER
    API --> DB[(PostgreSQL)]

    XENDIT ==>|Payment / Refund / Dispute Event| HOOK[Webhook Controller]
    HOOK --> VERIFY[Verification + Dedupe]
    VERIFY --> QUEUE[(BullMQ)]
    QUEUE --> WORKER[Payment Event Worker]
    WORKER --> DB
    WORKER --> ENTITLEMENT[Subscription dan Quota Service]
```

Frontend tidak memanggil Xendit secara langsung selain membuka hosted `payment_link_url`. Seluruh pembuatan session, retrieval status, refund, dan payout dilakukan server-side melalui adapter. API key, webhook credential, serta account identifier berada di secret manager.

### 14.2 Interface Internal

```ts
interface PaymentProvider {
  upsertBusinessCustomer(input: ProviderBusinessCustomerInput): Promise<ProviderCustomer>;
  createPaymentSession(input: CreatePaymentSessionInput): Promise<ProviderPaymentSession>;
  getPayment(input: GetProviderPaymentInput): Promise<ProviderPayment>;
  createRefund(input: CreateProviderRefundInput): Promise<ProviderRefund>;
  getRefund(input: GetProviderRefundInput): Promise<ProviderRefund>;
  verifyWebhook(input: VerifyPaymentWebhookInput): Promise<VerifiedProviderEvent>;
  getPayout?(input: GetProviderPayoutInput): Promise<ProviderPayout>;
}
```

Domain tidak mengenal payload mentah Xendit. Adapter memetakan `payment_session_id`, `payment_request_id`, `payment_id`, `refund_id`, status, actions, serta failure code ke model internal.

### 14.3 Data Ownership dan Status

| Data | Sumber kebenaran |
| --- | --- |
| Harga, purpose, paket, quotation | PostgreSQL TP Docs |
| Hosted checkout URL dan expiry | Xendit; cache/snapshot pada `payment_sessions` |
| Status domain payment | PostgreSQL setelah verified webhook/reconciliation |
| Provider status mentah | Metadata payment session/webhook event |
| Entitlement, quota, kursi | Subscription dan quota ledger TP Docs |
| Refund policy dan access adjustment | TP Docs |
| Status refund provider | Xendit, dipetakan ke refund internal |
| Dispute dan due date | Xendit event, disimpan untuk tindakan Admin |

Payment dan entitlement tidak diperbarui dalam callback browser. Worker memproses verified event dengan database transaction dan lock; perubahan `PAID` dan pemberian hak harus atomic atau dapat dilanjutkan secara idempotent.

### 14.4 Customer, Account, dan Payout

- `Organization` dapat dipetakan ke satu Xendit customer `BUSINESS` tetapi bukan Xendit Account/sub-account.
- XenPlatform tidak digunakan karena pelanggan TP Docs bukan merchant penerima pembayaran.
- Refund selalu mengacu pada payment asal.
- Payout hanya untuk transfer keluar yang telah disetujui dan bukan refund.
- Pencairan saldo dari portal Admin berstatus fitur terkendali/Pending Validation; rekening tujuan harus allowlist dan tindakan memerlukan dual approval.
- Settlement report dapat digunakan untuk rekonsiliasi tanpa memberi Administrator akses ke secret provider.

### 14.5 Webhook dan Failure Isolation

- verifikasi dilakukan sebelum parsing bisnis;
- event disimpan dengan dedupe key dan payload hash;
- handler segera mengembalikan respons aman dan pekerjaan bisnis diteruskan ke queue;
- event out-of-order tidak boleh menurunkan status terminal;
- amount, currency, reference ID, dan resource ID wajib cocok;
- retry Xendit atau BullMQ tidak menggandakan subscription, quota, refund, maupun payout;
- kegagalan Xendit tidak mengganggu Local File yang sudah tersimpan;
- rekonsiliasi berkala mengambil status provider untuk payment yang terlalu lama `PENDING/PROCESSING`.

Referensi resmi: [Payment Session](https://docs.xendit.co/docs/subscription-with-initial-payment), [Payment Request](https://docs.xendit.co/apidocs/get-payment-request), [Refund](https://docs.xendit.co/apidocs/get-a-refund), [Payout](https://docs.xendit.co/apidocs/get-payout-v3-by-id), dan [Dispute](https://docs.xendit.co/docs/manage-disputes-via-api).

---

## 15. Referensi

- [Technology Stack](./Technology-Stack.md)
- [API Contract](./API-Contract.md)
- [AI Processing Architecture](./AI-Processing-Architecture.md)
- [Document Generation Architecture](./Document-Generation-Architecture.md)
- [Database Design](../04-Database/README.md)
- [Database ERD](../04-Database/ERD.dbml)
- [Query Optimization dan Pencegahan N+1](../04-Database/Query-Optimization.md)
- [Business Flow Overview](../03-Business-Flow/00-Business-Flow-Overview.md)
- [Document Generation Flow](../03-Business-Flow/02-Document-Generation.md)
- [AI Content Generation Flow](../03-Business-Flow/04-AI-Content-Generation.md)
- [Subscription and Billing Flow](../03-Business-Flow/06-Subscription-Billing.md)
- [Administrator Flow](../03-Business-Flow/07-Administrator-Flow.md)
