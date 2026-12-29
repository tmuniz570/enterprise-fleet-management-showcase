# 🏍️ Enterprise Fleet, FinTech Ledger & AI Operations Platform (UK Market)
### Production Architecture Showcase & Systems Engineering Case Study

<div align="center">

[![Status](https://img.shields.io/badge/Status-Live_UK_Production_(v1.22.22)-10B981?style=for-the-badge&logo=statuspage&logoColor=white)](#)
[![Cloud](https://img.shields.io/badge/GCP-Compute_Engine_%26_GCS-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)](#)
[![AI Engine](https://img.shields.io/badge/AI_Copilot-Google_Gemini_Flash%2FPro-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)](#)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](#)
[![Flask](https://img.shields.io/badge/Flask-3.1_(13_Blueprints)-000000?style=for-the-badge&logo=flask&logoColor=white)](#)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14_%2F_16-336791?style=for-the-badge&logo=postgresql&logoColor=white)](#)
[![Security](https://img.shields.io/badge/Security-UK_GDPR_%7C_eIDAS_%7C_AES--256-0A3161?style=for-the-badge)](#)
[![Tests](https://img.shields.io/badge/Tests-86_Suites_Passed-22C55E?style=for-the-badge)](#)

<br/>

> 🔒 **Architecture Showcase for CTOs, Engineering Managers & Technical Recruiters**  
> This public repository is an **Architectural Case Study & Engineering Showcase** documenting a proprietary Vertical SaaS / ERP platform running in live daily commercial production in **Birmingham, United Kingdom**.  
> Designed, architected, hardened, and operated end-to-end by **[Thiago Brandão](https://www.linkedin.com/in/tmuniz570)** across **200+ production releases** (proprietary source code and real customer/store credentials are kept strictly private).

</div>

---

## 🎯 Executive Summary (30-Second Overview)

Commercial motorcycle rental and rent-to-buy dealerships in the United Kingdom operate at the intersection of **high-frequency recurring weekly billing**, **strict statutory vehicle compliance (DVLA Road Tax/SORN, DVSA MOT, askMID Insurance, Council PCNs)**, **physical yard telemetry**, and **legally enforceable English Law agreements**. Generic CRMs fail to unify these workflows, creating double-billing race conditions, revenue leakage, regulatory exposure, and spreadsheet bottlenecks.

This platform is a **production-hardened Enterprise Resource Planning (ERP) & FinTech Operational System** engineered from scratch in **Python (Flask 3.1)** and **PostgreSQL 14**, deployed on **Google Cloud Platform (GCP)** behind hardened **Nginx HTTP/2** edge proxies, integrated with **Edge IoT ANPR cameras** and **GPS fleet telematics**, and augmented by a zero-trust **Google Gemini AI Copilot** (`READ ONLY` PostgreSQL Text-to-SQL + Multimodal OCR).

### 📊 Verified Production Scale & Engineering Benchmarks (`v1.22.22`)

| Engineering Dimension | Production Benchmark | Key Architectural Mechanism |
| :--- | :--- | :--- |
| **Live Commercial Fleet** | **210+ Tracked Production Motorcycles** | End-to-end state machine (`Available`, `Rented`, `Financed`, `Maintenance`, `Pound`, `Sold`), **multi-branch stock/inspection/LPR tracking** (`B66 3EW` / `B12 0DF` / `B66 4AX`, decoupled from Legal Entity), `SORN`, `In Trade`, `Scrap` (`is_scrap=True` excluded from tracker deficits) & idempotent GOV.UK sync (`dvla_v5c_alert_ack_date` persistence) |
| **Cloud GPS Telematics** | **300+ Trackers Audited + Rebalance** | Rewire GPSLive REST v1, **`♻️ Rebalance / Match` workbench** (`ready_pool` vs `yard_idle`, consolidated `rebalance_pairs` batch transfers & smart £0 `Activate` banner), native OSM Fleet Live Map (`/trackers`), unified payoff parity, 1-step atomic Quick Swap, **moving SORN / Expired MOT / Untaxed Road Tax alerts**, 12V diagnostics, 120m Yard Geofences & Recovery Watch |
| **SQL & Concurrency** | **~3.9ms Internal Latency / Zero N+1** | Batch preloading (-83% queries on `/api/contratos`, -47% on Dashboard), **30+ composite B-Tree indexes**, row-level `with_for_update` locks, **`pg_advisory_lock` boot migration guard**, non-blocking OCR/telemetry DB sessions, capped pagination, lock-free reads |
| **Modern iPhone PWA & Edge** | **-69.3% Bandwidth & Modular Deferred JS** | `viewport-fit=cover`, `@media (pointer: coarse)` 44px targets, priority Dashboard layout (`display: contents`, compact-by-default sections), **4-module split of contract details JS (`defer` + `fetchpriority` + lazy `signature_pad`)**, `@container` stacked cards + `.ff-mobile-sort-bar`, Safari/HEIC-safe `1600px` `alwaysKeepResolution` upload pipeline (local `libURL`) + `< 300 KB` server WebP, Nginx HTTP/2 + Gzip, 906 KB lazy PDF |
| **Multi-Site Edge IoT ANPR** | **<15ms Streaming Webhook** | Hikvision ISAPI `alertStream` Windows tray daemon, offline 500-item FIFO queue, explicit `X-LPR-Location` multi-branch tagging & **real-time branch stock tracking** (ignoring >15m offline replays + 1-tap GPS geofence detection in inspections), **per-branch bridge heartbeats (`online`/`stale`/`offline`)**, **External Yard Muted Plates (`LprMutedPlate`)** + **WhatsApp Group (`@g.us`)** triage |
| **Autonomous AI & Vision OCR** | **13 Tools + SQL + `responseSchema` OCR** | Google Gemini Flash/Pro REST (`x-goog-api-key` headers), top-level PG `READ ONLY` + `5000ms` SQL sandbox, **`responseSchema` Structured Output PCN & Insurance OCR** (`plate + offence date` matching), budget caps & PII scrubbing |
| **Automated Ops & Reporting** | **14 Daily Jobs (`00:30–09:05` UK)** | `00:30` **Overdue Report**, `00:35` **Daily Closing Sheet**, and `00:40` **Workshop Watchlist (`fpdf2`) A4 PDFs** via Evolution media API, `09:05` **Rewire Rebalance Alert** (zero-noise), `@g.us` groups, post-restart Baileys readiness watchdog (`10s–45s`), & Store Settings console |
| **Security, 2FA & Zero-Trust DR** | **Enforced TOTP 2FA & Verified E2EE DR** | Pure-Python RFC 6238 TOTP 2FA + QR SVG, Zero-Secrets CI gate, DSAR & Art. 17 anonymization, `logrotate` + `journald` caps + GCP HTTPS Uptime Check, **append-only `--db-only` AES-256-CBC PBKDF2 (`--no-owner`) dumps + `rclone crypt` E2EE uploads + 30d Versioning/Soft Delete + real verified DR drill on disposable Ubuntu 22.04 VM (`3,276` uploads + PG restore + `HTTP 200`)** |
| **Automated Quality Gate** | **86 Parallel Suites (~50s / Zero Spend)** | 4-worker parallel ephemeral SQLite DB & upload sandboxes (`run_tests.py --fresh-db`) + **GitHub Actions CI (`@v7` / Node 24)** (`node --check` + isolated suites) with mocked external gateways |

---

## 🏛️ 1. High-Level Cloud, Edge IoT & AI Architecture

```mermaid
flowchart TD
    subgraph ClientLayer ["Mobile PWA & Desktop Layer"]
        A1["iOS Safari PWA & Desktop UI (@container Cards, 44px Touch, Safe Area)"]
        A2["On-Demand A4 PDF Engine (906 KB Lazy Load)"]
        A3["Self-Hosted Client WebP Compressor"]
    end

    subgraph EdgeIoT ["Physical Yard Edge IoT Layer"]
        F1["Hikvision ANPR Camera (NVR Virtual Host)"]
        F2["Store Windows Tray Daemon (FFMotors_LPR_Bridge.exe)"]
        F3["Persistent Offline FIFO Queue + BurstAggregator"]
    end

    subgraph EdgeLayer ["Edge Security & Network Layer (GCP)"]
        B1["Cloudflare DNS & TLS 1.3"]
        B2["GCP VPC Firewall + Linux UFW (Ports 22/80/443)"]
        B3["Nginx HTTP/2 + Gzip + Scanner WAF (403/404 Drop)"]
    end

    subgraph AppLayer ["Application & Autonomous Scheduler"]
        C1["Gunicorn 2x4 gthread + RedactingGunicornLogger"]
        C2["Flask 3.1 Core + 13 Modular Domain Blueprints"]
        C3["APScheduler (00:30–09:00 Europe/London) + fcntl & DB Locks"]
        C4["Zero-Trust Media Gatekeeper (proxy_pass + RBAC)"]
    end

    subgraph AILayer ["Executive AI Copilot & OCR (Google Gemini)"]
        G1["Multi-Turn Function Calling (13 Tools, 8192 Token Anti-Truncation)"]
        G2["PostgreSQL READ ONLY Text-to-SQL (statement_timeout 5000ms)"]
        G3["PCN Fine & Insurance Vision OCR + Plate Cross-Check + PII Scrubbing"]
    end

    subgraph Integrations ["External Gateways & Encrypted Offsite DR"]
        D1["GOV.UK DVLA VES + OAuth2 DVSA MOT History"]
        D2["Rewire GPSLive REST v1 Telematics"]
        D3["Evolution API v2 + Redis (Groups @g.us, PDF Media & Anti-Ban)"]
        D4["Zero-Trust DR: AES-256 DB + rclone crypt -> Append-Only GCS & Secret Manager"]
    end

    A3 --> A1 --> B1
    A2 --> A1
    F1 --> F2 --> F3 --> B1
    B1 --> B2 --> B3 --> C1 --> C2
    B3 --> C4 --> C2
    C3 --> C2
    C2 --> G1 --> G2 & G3
    C2 & C3 --> D1 & D2 & D3
    C3 --> D4
```

---

## 🧠 2. Deep-Dive Engineering Case Studies (STAR Format)

### Case Study 1: Zero-Trust Executive AI Copilot, PCN Fine Scanner & Insurance Plate Verification
* **Situation:** Fleet managers needed ad-hoc cross-domain diagnostics (overdue aging rankings, vehicle insurance policy validation, compliance gaps, DVLA/MOT status) while operators spent significant time manually transcribing paper UK traffic penalty letters (PCNs), matching plates/dates to historic riders, and catching mismatched vehicle registration plates on uploaded insurance certificates.
* **Task:** Build a natural-language executive analyst with deterministic read-only guarantees alongside multimodal PDF/image document ingestion for PCN fines and insurance compliance checks.
* **Action:** Engineered `ai_service.py` atop **Google Gemini (`gemini-flash-latest` / `gemini-pro-latest`)** via direct HTTP REST:
  1. **13 Domain Tools + AST/DB-Hardened SQL Sandbox**: Enforces `SELECT`/`WITH` only, strips SQL comments before multi-statement checks, blocks `$$` dollar quoting, `WITH RECURSIVE`, system catalog tables/functions (`pg_catalog`, `information_schema`, `pg_stat_activity`, `query_to_xml`), sensitive columns (`password_hash`, `token_assinatura_*`), and internal audit/telemetry tables—executing inside a top-level isolated **PostgreSQL connection (`db.engine.connect()`) with `SET LOCAL TRANSACTION READ ONLY` and `statement_timeout = '5000ms'`** (eliminating subtransaction state errors).
  2. **Per-Tool RBAC & Free-Text PII Scrubbing**: Restricts audit log tools exclusively to Admins, claims tools to Claims-authorized operators, and KYC document tools to Rental staff; scrubs UK phones, emails, and postcodes across both tabular SQL rows and free-text summaries (`_scrub_pii_free_text`).
  3. **Multimodal PCN Fine Scanner & Insurance Plate Cross-Check (`POST /api/financeiro/scan-pcn`)**: Accepts 1–2 fine photos or PDFs from the Dashboard, Finance, or Contract screens, extracts registration plate, issuing council reference, dates, and discount/full/escalated rates, cross-references `plate + offence date` against active and historical contracts (`EXACT_DATE_MATCH` / `AMBIGUOUS_SAME_DAY` / `NO_EXACT_DATE_MATCH`) and duplicate PCNs before pre-filling the modal and attaching files on save. In parallel, `extract_insurance_expiry_from_doc` validates policy registration plates (`evaluate_insurance_plate_match`) and logs non-blocking `INSURANCE_PLATE_MISMATCH` alerts while guarding every call with `os.path.commonpath`, budget accounting, and USD spend caps.
* **Result:** Operators run multi-step ledger + document compliance audits in seconds inside a responsive `75vw` dark-glass drawer with sanitized outputs and zero accidental write risk.

```mermaid
sequenceDiagram
    autonumber
    actor Exec as Executive / Operator
    participant UI as Responsive Copilot Drawer
    participant API as Flask AI Controller
    participant SQL as PG READ ONLY Sandbox (5s Timeout)
    participant OCR as Multimodal Vault Reader
    participant LLM as Gemini Flash/Pro API

    Exec->>UI: "Check compliance & payment history for this active rider"
    UI->>API: POST /api/ai/chat (CSRF + RBAC + Spend Cap Check)
    API->>LLM: Turn 1 (Prompt + 13 Domain Tools)
    LLM-->>API: functionCall: Read-Only Ledger Query
    API->>SQL: Strip comments, block DDL/Catalogs, SET TRANSACTION READ ONLY
    SQL-->>API: Masked JSON Rows
    API->>OCR: Read stored Insurance PDF -> Base64 inlineData
    OCR-->>API: Visual Policy Payload
    API->>LLM: Turn 2 (Structured + Multimodal Context)
    LLM-->>API: Verified Analysis + Deep Links (PII Scrubbed)
    API->>UI: Render Tables & Safe Markdown
```

---

### Case Study 2: Defense-in-Depth Security, UK GDPR / PECR Compliance & Encrypted Offsite DR
* **Situation:** Operating a live UK commercial fleet platform means storing high-sensitivity KYC data (UK driving licences, utility proofs, addresses), serving public remote contract signing links, and replicating full PostgreSQL + document snapshots to cloud object storage.
* **Task:** Audit and harden every trust boundary—from edge secrets and upload parsers to customer privacy rights and encrypted disaster recovery—to production UK GDPR and OWASP standards.
* **Action (Waves 1, 3 & 4 Hardening):**
  1. **Fail-Closed Runtime, Session Revocation & Zero-Secrets CI Hygiene**: Enforced fail-closed startup/auth guards for production secrets (`SECRET_KEY`, `CRON_SECRET_KEY`, `LPR_WEBHOOK_TOKEN`), eliminated all static fallback keys and hardcoded test credentials (verified by an automated secret-hygiene CI test), bound session tokens to `password_hash` (`User.get_session_token()`) to immediately revoke other devices on password change, auto-enabled `Secure` cookies behind Gunicorn, enforced global HTTP `Content-Security-Policy`, gated `/api/jobs/*` & `/logout` to `POST`, enforced anti-SSRF URL validation, and self-hosted `browser-image-compression.js`.
  2. **2FA Remote Signing & Zero-Trust Media Vault (`/static/uploads/*`)**: Added rate-limited phone last-4-digits verification (`POST /assinar/<token>`, `POST /assinar/<token>/verificar`, zero PII rendered before 2FA), authenticated official signatory images (embedded as inline Data URIs post-2FA), and replaced a legacy denylist with a **Finance-only proof allowlist** on `/static/uploads/*` for non-rental users. Uploads undergo positive magic-byte checks (`.jfif` included), **stream-stripped 32 MB PDF active-content scanning** (`stream ... endstream` payloads stripped cleanly to eliminate false positives on legitimate multi-page scans while strictly blocking `/js `, `/aa`, `/richmedia`, `/JavaScript`, `/Launch`, HTML/SVG), strict Pillow re-encoding with zero raw fallback in production, and 100% EN-GB security diagnostics (`[UPLOAD_BLOCKED]`).
  3. **UK GDPR Data Subject Rights, PECR Opt-Out & 730-Day Retention**: Added Admin **DSAR JSON Export** (including watchlist, contract attachments, forensic signing metadata, and phone-matched WhatsApp logs) and **HMRC-safe Anonymization** (blocks with `409` if contracts are still open, deletes unshared KYC files from disk, redacts WhatsApp/AuditLog/Claim/Watchlist/IP records while preserving HMRC accounting invoices), 730-day `AuditLog` pruning alongside 30-day LPR/AI and 180-day WhatsApp purges, and `"Reply STOP..."` opt-out (`opt_out_marketing`) on `Sold`-bike MOT reminders.
  4. **Zero-Trust OpenSSL AES-256 DB + `rclone crypt` DR (`backup.py` / `restore.py`)**: Isolated PostgreSQL credentials cleanly in `PGPASSWORD` child process environments (never CLI `argv`), excluded `.env*` and private keys from archives, encrypted nightly `--db-only` dumps with OpenSSL `aes-256-cbc` (`-pbkdf2 -iter 200000`) to an append-only GCS `db/` prefix (`objectCreator` only on VM, 30d Lifecycle expiry), incrementally encrypted & synced uploads via **`rclone crypt` E2EE** (`uploads_enc/` with 30d Versioning/Soft Delete & UK GDPR `NoncurrentVersion` purge), stored vault keys exclusively in Owner-only **GCP Secret Manager**, automated monthly restore verification (`scripts/verify_backup_restore.py`) + turnkey DR recovery (`scripts/restore_dr.sh`), added Zip-Slip/symlink validation in `restore.py`, and wired both WhatsApp failure alerts (`SYSTEM_BACKUP_FAILED`) and an external **25h GCP Cloud Monitoring PromQL** absence email alert.
* **Result:** Full end-to-end cryptographic protection from live user sessions down to offsite GCS disaster recovery snapshots, validated by dedicated security and GDPR test suites.

---

### Case Study 3: High-Throughput Backend, Lock-Free PostgreSQL & Frontend Optimization
* **Situation:** As production history grew across agreements, financial transactions, WhatsApp logs, and ANPR events, hot list endpoints risked N+1 queries, multi-worker `init_db()` startup ran redundant `ALTER` statements on PostgreSQL, and heavy client PDF libraries loaded eagerly on every daily visit.
* **Task:** Eliminate query bottlenecks, startup contention, unbounded in-memory caches, and redundant frontend payloads without sacrificing real-time data freshness.
* **Action (Waves 2 & 4 Engineering):**
  1. **Zero-N+1 Queries, Batch Preloading, Concurrency Locks & 30+ Composite B-Tree Indexes**: Engineered `preload_cycle_docs_and_contracts(plates)` + `joinedload`/`selectinload` strategies cutting `/api/contratos` from **96–102 down to 16 queries** (-83%) and `/api/dashboard` from **55 to 29 queries** (-47%), applied `SELECT ... FOR UPDATE` (`with_for_update()`) row locks on concurrent reversals and signatures, converted `/api/jobs/dvla/sync-fleet` to async `202` execution & LPR reception alerts to a bounded `ThreadPoolExecutor(max_workers=2)` (with `skip_delay=True`, `db.session.rollback()` before external OCR/telemetry HTTP, and closed DB sessions before sleep/HTTP), capped all paginated endpoints, and added **30+ composite B-Tree indexes**.
  2. **Lock-Free PostgreSQL Startup & 2-Level Caching**: Inspected column metadata via SQLAlchemy `inspector.get_columns()` prior to `ALTER TABLE`, gated historical data backfills under one-time `job_locks` tokens (`schema_data_backfills_v3`), implemented a 2-level request+60s-TTL cache returning immutable `SimpleNamespace` company snapshots cleanly invalidated on updates, throttled `session['last_activity']` writes to >= 60s intervals, and bounded all DVLA/DVSA/LPR/Rewire in-memory caches (`500`–`1000` max entries).
  3. **Modern iPhone PWA Ergonomics, Priority Dashboard Layout & Edge Optimization**: Configured `viewport-fit=cover` + `scroll-padding` safe areas, `@media (pointer: coarse)` 44px touch targets, priority split Dashboard (placing LPR Camera Detections + Action Required & Notices in the primary desktop left column and top mobile order via `display: contents`, compact-by-default sections, and `@container (inline-size < 560px)` inspection cards alongside Maintenance on the right), CSS `@container (inline-size < 620px)` responsive stacked table cards (`MutationObserver`-backed `data-label` injection + automatic two-way `.ff-mobile-sort-bar` when `thead` hides), collapsible mobile filter/contract disclosures, `@property` scroll-fade tabs (`role="tablist"`), modular `dashboard.css`/`dashboard.js` & `trackers.css`, unified Safari/iOS JPEG+HEIC-safe `1600px` `alwaysKeepResolution` client compression (`compressImageBeforeUpload` with local CSP-compliant `libURL` + server WebP `< 300 KB`), Nginx **HTTP/2** + Gzip (**-69.3%** payload), `ZIP_STORED` media backups, and lazy **906 KB** `html2pdf` loading.
* **Result:** Sub-10ms warm endpoints, fast zero-lock multi-worker restarts on a lean GCP instance, and nearly 1 MB saved on every non-PDF page visit.

---

### Case Study 4: Multi-Worker Race Conditions, Daily Overdue PDF (`00:30 AM`) & WhatsApp Group Architecture
* **Situation:** Running multiple **Gunicorn `gthread` worker processes** alongside Linux cron triggers means autonomous billing (`01:00 AM`), nightly PDF reporting (`00:30 AM`), and WhatsApp collections (`08:00`–`09:00 AM`) risk concurrent execution, socket saturation, or Evolution API `429 rate-overlimit` errors on live group fetches.
* **Task:** Guarantee exactly-once daily execution, zero duplicate WhatsApp dispatches, reliable `00:30 AM` segregated PDF delivery, WhatsApp Group (`@g.us`) routing for yard alerts, and a Store Settings single-source console.
* **Action:** Built a **Three-Tier Concurrency, Reporting & Group Delivery Shield**:
  1. **POSIX Advisory File Locks (`fcntl.flock`)**: Ensures only one Gunicorn worker starts the background scheduler daemon (`13` daily London-timezone jobs, including `00:35` Daily Closing Sheet & `00:40` Workshop Watchlist PDFs).
  2. **Atomic SQL Execution Locks (`JobExecutionLock`)**: Conditional `UPDATE ... WHERE last_run_date != :today` guarantees idempotency across Gunicorn and Linux cron.
  3. **Daily `00:30 AM` Overdue Report PDF (`fpdf2`) & Cache-First `@g.us` Groups**: Generates an in-memory segregated A4 PDF (`overdue_report_service.py`: `Active Arrears` vs `Paused & Silenced Arrears`) dispatched via `/message/sendMedia/` (or a `£0.00` confirmation text on zero arrears); supports `@g.us` Group JIDs discovered via cache-first `POST /chat/findChats/{instance}` (bypassing Baileys `429` group-metadata timeouts); commits a two-phase `DISPATCHING` reservation and decoupled dict queues (`_execute_whatsapp_dispatch_queue`) preventing `DetachedInstanceError`; withholds fine reference numbers from customer chat; and surfaces all Store Settings targets in a chronological (`00:30`–`09:00`) operations UI with one-click test chips and `👥 Group` log badges.

```mermaid
flowchart LR
    A["APScheduler / Cron Trigger"] --> B{"1. POSIX fcntl.flock"}
    B -- "Busy" --> Z["Skip Cleanly"]
    B -- "Acquired" --> C{"2. DB JobExecutionLock (Date < Today)"}
    C -- "Already Executed" --> Z
    C -- "Claimed" --> D["3. Phase 1 Reservation (status='DISPATCHING')"]
    D --> E["Humanized Jitter (15–30s) + Retry Backoff"]
    E --> F["Phase 2 Commit (status='SENT' + AuditLog)"]
```

---

### Case Study 5: FinTech Ledger, Statutory UK PCN Lifecycle & 14-Day Deposit Quarantine
* **Situation:** Commercial rental ledgers handle partial weekly payments, multi-method settlements (Cash, Card, Bank Transfer, Part-Exchange), refundable security deposits exposed to delayed UK traffic fines (PCNs), and instalment vehicle sales.
* **Action:** Modeled a transactional ledger supporting linked partial-payment child splits (`⚡ Bal #ID`) with atomic reversal merging, an end-of-day Cash Register Closing Sheet (`/financeiro/fechamento-caixa/print`), a strict **15-day `Deposit_Hold` quarantine** (releasing the vehicle to `Available` immediately while alerting management on Day 14+ for manual sign-off), Gemini **AI photo/PDF PCN fine ingestion** with automatic plate/date matching across contracts, and a **3-tier UK PCN rate engine** (`EARLY_DISCOUNT` +14/21d, `STANDARD_FULL` +28d, `ESCALATED_WARNING` Charge Certificate +50%) with both internal `COUNCIL_PAID` status and PCN reference numbers strictly withheld from customer-facing reminders.

---

### Case Study 6: UK Legal Tech — Cryptographic 2FA e-Signing (`/assinar/<token>`) & A4 Print Engine
* **Action:** Built dynamic English Law agreements across 4 contract archetypes (`Rent`, `Sale_Installment`, `Sale_Full`, `Purchase`) with strict corporate issuer snapshot freezing, *Irrevocable Form of Authority* clauses, *Schedule 1* customer ID warranties rendered via inline Base64 Data URIs, and deterministic zero-overflow A4 PDF page budgets. Remote WhatsApp links use 1-hour 256-bit tokens protected by **phone last-4 verification (`2FA`)**, immutable executed receipt snapshots (`409` replay lock), real forensic IP/User-Agent capture, and iOS native Web Share / AirPrint delivery.

---

### Case Study 7: Unified UK GOV.UK Compliance (DVLA VES + DVSA MOT), `In Trade` & `Scrap`
* **Action:** Integrated DVLA VES + OAuth2 DVSA MOT History (`dvla_service.py`, `dvsa_service.py`, `dvla_api.py`) for real-time modal checks, nightly `04:30 AM` fleet + `Sold`-bike sync (`0.6s` pacing, `429` backoff), `<3y` exact `motTestDueDate` tracking, factory recalls, odometer anti-clocking alerts, fleet-learned UK commercial model mapping, V5C re-issuance antifraud alerts (`UNEXPECTED_V5C_CHANGE`), `In Trade` stock tax exemption with automatic *Trade Exit*, and `Scrap` (`is_scrap=True`) alert suppression preserving active debt collection.

---

### Case Study 8: Real-Time Multi-Site Edge IoT ANPR Gatekeeper (Hikvision ISAPI `alertStream`)
* **Action:** Built a lightweight Windows background daemon ([`lpr_bridge.py`](https://github.com/tmuniz570/enterprise-fleet-management-showcase)) streaming real-time XML plate events from Hikvision DeepinView ANPR cameras (`<NVR_LAN_IP>` Virtual Host) with system tray status, persistent 500-event offline FIFO buffering, explicit `X-LPR-Location` branch tagging (`camera_location` with zero implicit site fallback), dynamic UK age-code validation, 2s `BurstAggregator`, header `X-LPR-Token` rotation, and 1-char OCR fleet autocorrection. The cloud webhook responds in ~15ms while dispatching async per-branch **Reception WhatsApp (individual or `@g.us` group)** alerts for fleet arrears, GPS/SORN violations, DVLA/MOT issues, `Pre-Delivery` gaps, **Workshop Debtor Watchlist** promises, and rate-limited async Level B external visitor GOV.UK lookups.

```mermaid
sequenceDiagram
    autonumber
    actor Rider as Motorcycle Rider
    participant Cam as Hikvision ANPR Camera
    participant Bridge as Store PC Daemon (FIFO Queue)
    participant Cloud as Flask Webhook (~15ms, X-LPR-Token)
    participant DB as PostgreSQL (Atomic Lock)
    participant Async as Async Daemon Thread (GOV.UK + Evolution API)

    Rider->>Cam: Enters yard gate
    Cam->>Bridge: ISAPI alertStream XML (<15ms OCR)
    Bridge->>Bridge: UK Age-Code Check + 2s BurstAggregator (or Offline Queue)
    Bridge->>Cloud: POST /api/lpr/receber-placa (X-LPR-Token)
    Cloud->>DB: Atomic 30m Lock + Fleet/Watchlist Triage + Log
    Cloud->>Async: Spawn Detached Dispatch Thread
    Cloud-->>Bridge: 200 OK (~15ms ACK)
    Async->>Async: Level A/B Check + Reception Staff WhatsApp Alert
```

---

### Case Study 9: Mission-Critical GPS Telematics & Subscription Recycling (`Rewire GPSLive`)
* **Action:** Enforced strict `Company` vs `Customer` hardware isolation across 300+ trackers in an EN-GB Telemetry & Lifecycle console (`trackers.css`), added tracker installation notes & photo uploads (`Missing Location / Photo` filter + quick location chips + plate autocomplete), smart multi-tracker ranking and live GPS telemetry (`accv`/`batv` voltage, UK reverse-geocoded address, elapsed duration), automated SORN/uninsured movement and tamper alerts with reading-timestamp deduplication, 120m Yard Geofences (`Yard Mode`), stolen-bike `Recovery Watch`, and 1-click Rewire WhatsApp workflows (`RewireActionRequest`) prioritizing uncovered active deals before recycling paid-off `Sale_Installment` or `Sold` subscriptions.

---

### Case Study 10: Modularization (13 Blueprints, 11 Services) & Multi-Tenant White-Label Docker SaaS
* **Action:** Refactored a legacy monolith into **13 cohesive Flask Blueprints** and **11 pure service modules** (including `totp_service.py` & `fpdf2` PDF reporting), added database-backed `TenantSettings` + `Company` white-label configuration (`@require_feature` toggles, dynamic PWA `/manifest.json`, Root Admin asset uploads validated by Pillow), and packaged an isolated container stack (`Dockerfile` with `openssl` + `pg_dump`, `docker-compose.yml` with optional Caddy 2 auto-HTTPS & Evolution API profiles, and CLI tenant provisioning).

---

## 🧪 3. Deterministic Testing & Zero-Downtime CI/CD

- **86 Automated Test Suites (via `run_tests.py` & GitHub Actions CI `@v7` `--fresh-db`)**: Clones local SQLite atomically (`src.backup(dst)`) or initializes clean empty DBs (`--fresh-db`) per parallel worker + temp uploads folder so tests never touch dev data, and mocks external Gemini, GOV.UK, Rewire, and Evolution gateways for fast **zero-token verification**.
- **Git Hook CI/CD**: Pushing to the production bare Git repository triggers a `post-receive` deployment script updating `/var/www/ffmotors` and cleanly restarting `systemd` + Gunicorn (`gthread`).

---

## 🛠️ 4. Technology Stack Summary

| Category | Stack |
| :--- | :--- |
| **Backend & Architecture** | Python 3.10+, Flask 3.1 (13 Blueprints, 11 Services), SQLAlchemy 2.0 (25 Tables), Flask-Login, Gunicorn (`gthread`), APScheduler, POSIX `fcntl`, `fpdf2` |
| **Database & Caching** | PostgreSQL 14 / 16 (`pool_size=4, max_overflow=4`, 30+ Composite B-Tree Indexes, Weekly `VACUUM ANALYZE`), Request + 60s TTL Caching |
| **AI & Document Vision** | Google Gemini Flash/Pro REST API (13 Domain Tools, Isolated PG `READ ONLY` Text-to-SQL Sandbox, PCN Fine & Insurance Vision OCR + Plate Cross-Check, PII Scrubbing) |
| **Cloud, Edge & DevOps** | GCP Compute Engine (Ubuntu 22.04 LTS), Google Cloud Storage (30d DR), Nginx HTTP/2 + Gzip + WAF, Cloudflare TLS 1.3, Linux UFW, Docker Compose, Caddy 2 |
| **Integrations & IoT** | GOV.UK DVLA VES & OAuth2 DVSA MOT History, Rewire GPSLive REST v1, Hikvision ISAPI ANPR Daemon (`PyInstaller` + `pystray`), Evolution API v2 + Redis (Groups `@g.us`, Media PDF & `findChats` cache) |
| **Security & UK Compliance** | OpenSSL AES-256-CBC PBKDF2 + `PGPASSWORD` env DR, Zero-Secrets CI Gate, Password-Bound Session Revocation, Stream-Stripped 32 MB PDF Scan, 2FA Remote e-Signing (ECA 2000 / eIDAS), UK GDPR (DSAR Export, HMRC-Safe Anonymization, 30d/180d/730d Purges) & UK PECR |
| **Frontend & PWA** | Vanilla ES6+ JS (`app_shared.js`, `dashboard.js`, `pcn_scanner.js`, 4-module deferred `detalhe_contrato`), Modern CSS (`@container` Stacked Cards + `.ff-mobile-sort-bar`, `@property` Scroll-Fade Tabs, `pointer: coarse` 44px Touch, `viewport-fit=cover`, `dashboard.css`, `trackers.css`), 906 KB Lazy `html2pdf` & Lazy `signature_pad`, Safari/HEIC-safe `1600px` Compression, Dynamic PWA Manifest |

---

## 👨‍💻 About the Architect

<div align="center">

### **Thiago Brandão**
**Senior Full-Stack Systems Engineer • Solutions Architect • AI & Cloud Engineer**  
📍 *Birmingham, England, United Kingdom*

Designing, hardening, and shipping **production cloud ERPs, FinTech ledgers, Zero-Trust AI agents, Edge IoT pipelines, and UK GDPR-compliant platforms** end-to-end.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect_with_Thiago-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/tmuniz570)
[![Profile](https://img.shields.io/badge/GitHub-Profile_%40tmuniz570-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/tmuniz570)
[![Website](https://img.shields.io/badge/Website-ErroZero_Tech-008080?style=for-the-badge&logo=googlechrome&logoColor=white)](https://tmuniz570.github.io/ErroZero-Website/)
[![HyperionDev](https://img.shields.io/badge/HyperionDev-Verified_Portfolio-6366F1?style=for-the-badge&logo=academia&logoColor=white)](https://www.hyperiondev.com/portfolio/101782/)
[![Email](https://img.shields.io/badge/Email-tmuniz570%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:tmuniz570@gmail.com)

</div>
