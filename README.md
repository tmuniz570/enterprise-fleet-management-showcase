# 🏍️ Enterprise Fleet, FinTech Ledger & AI Operations Platform (UK Market)
### Production Architecture Showcase & Systems Engineering Case Study

<div align="center">

[![Status](https://img.shields.io/badge/Status-Live_Commercial_Production_(v1.14.0)-success?style=for-the-badge&logo=statuspage&logoColor=white)](#)
[![Cloud](https://img.shields.io/badge/Cloud-Google_Cloud_Platform_(GCP)-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)](#)
[![AI Engine](https://img.shields.io/badge/AI_Copilot-Google_Gemini_3.5_Flash-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)](#)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](#)
[![Flask](https://img.shields.io/badge/Flask-3.0_(WSGI)-000000?style=for-the-badge&logo=flask&logoColor=white)](#)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14-336791?style=for-the-badge&logo=postgresql&logoColor=white)](#)
[![Nginx](https://img.shields.io/badge/Nginx-Edge_Security_%26_TLS_1.3-009639?style=for-the-badge&logo=nginx&logoColor=white)](#)
[![UK Compliance](https://img.shields.io/badge/UK_Law-DVLA_%7C_DVSA_%7C_MOT_%7C_askMID_%7C_eIDAS_%7C_GDPR-0A3161?style=for-the-badge)](#)

<br/>

> 🔒 **Commercial Production Notice for Recruiters & Engineering Hiring Managers**  
> This repository is an **Architectural Case Study & Systems Engineering Showcase** of a proprietary Vertical SaaS / ERP platform operating in live daily commercial production in **Birmingham, United Kingdom**.  
> Designed, architected, deployed, and maintained end-to-end by **[Thiago Brandão](https://linkedin.com/in/tmuniz570)** across **190+ iterative production releases**.

</div>

---

## 🎯 Executive Summary (The 30-Second Overview)

Commercial motorcycle rental and rent-to-buy dealerships in the United Kingdom operate at the intersection of **high-frequency recurring billing**, **strict British statutory vehicle compliance (DVLA, MOT, askMID, PCNs)**, **physical yard inspections**, and **legal contract enforcement**. Off-the-shelf CRMs fail to unify these workflows, leading to revenue leakage, double-billing bugs, compliance fines, and manual spreadsheet chaos.

This platform is a **custom-engineered, full-stack Enterprise Resource Planning (ERP) & FinTech Operational System** built from the ground up in **Python (Flask 3.0)** and **PostgreSQL 14**, hosted on **Google Cloud Platform (GCP)** behind hardened **Nginx** edge proxies, and augmented by an autonomous **Google Gemini 3.5 Flash Executive AI Copilot** with a zero-trust **Read-Only Text-to-SQL Engine** and **Multimodal OCR**.

### 📊 Production Scale & Engineering Benchmarks

| Engineering Metric | Production Benchmark | Architectural Driver |
| :--- | :--- | :--- |
| **Active Commercial Scale** | **200+ Fleet Vehicles** | Real-time lifecycle tracking (`Available`, `Rented`, `Financed`, `Maintenance`, `Pound`, `Sold`) |
| **Live GPS Telematics** | **300+ Cloud Trackers Audited** | Rewire GPSLive REST v1 full device catalog, 12V/backup voltage telemetry, Yard Geofencing & LPR/GPS mute, Recovery Watch (stolen-bike tracking), anti-tamper/SORN alerts & CSV/PDF reporting |
| **UK GOV.UK DVLA + DVSA** | **Nightly Fleet + Live LPR Gate** | Unified DVLA VES + OAuth2 DVSA MOT History APIs (15m TTL cache), authoritative MOT expiry & exact `<3y` due dates, commercial model mapper, **Motor Trade Stock (`In Trade`) lifecycle**, **Recall & Anti-Clocking Radar**, **V5C Antifraud**, Direct Debit `Untaxed` detection, **LPR Gate Fleet & External Visitor Alerts (24h debounce)** & 2-stage (`30d` + `7d`) WhatsApp MOT outreach |
| **Internal API Latency & SQL** | **Zero N+1 (16 queries on 50 contracts)** | Batch V5C/transfer cycle preloading, SQLAlchemy `selectinload`/`joinedload` eager loading, calibrated `pool_size=4, max_overflow=4`, composite B-tree indexes, and 07:45 AM RAM warm-up |
| **Edge IoT Gatekeeper Latency** | **<15ms Edge Push Streaming** | Hikvision ISAPI `alertStream` continuous socket, offline FIFO queue, and Windows System Tray daemon |
| **Production Maturity** | **v1.14.0 (190+ Releases)** | Domain-driven modular architecture (13 Flask Blueprints), White-Label Multi-Tenant SaaS engine (`TenantSettings`, 7 module toggles, dynamic PWA `/manifest.json`), unified UK DVLA VES + DVSA MOT History sync with `In Trade` Motor Trade stock lifecycle, LPR Gate Level A/B GOV.UK alerts & multi-worker atomic state, iPhone horizontal anti-overflow mobile armor (`minmax(0,1fr)` / `overflow-x: clip`), enriched `Before -> After` Activity Logs, containerized multi-instance Docker/Caddy/Evolution packaging, Inspection A4 PDF dossiers, B2B corporate accounts, mandatory Pre-Delivery Compliance, hardened UK GDPR/security controls, and zero-downtime Git Hook CI/CD to GCP (`systemd` + Gunicorn) |
| **Multi-Tenant SaaS Packaging** | **Isolated Single-Tenant Containers** | Non-root Gunicorn + PostgreSQL 16 + optional Caddy 2 auto-HTTPS & Evolution WhatsApp profiles + all-inclusive (`full`) CLI provisioning |
| **Automated Test Coverage** | **71 Test Suites (390+ Tests)** | Isolated ephemeral DB runner (`run_tests.py`) with mocked DVLA/DVSA/AI/WhatsApp/Telematics gateways (Zero-Token CI testing) |
| **Media Bandwidth Savings** | **~85% Payload Reduction** | Client-side HTML5 Canvas + Web Worker conversion to WebP prior to mobile 4G/5G upload |
| **AI Copilot Architecture** | **6+1 Multi-Turn Agent** | 13 specialized tools (incl. live DVLA + DVSA lookup), AST-sandboxed Text-to-SQL (`SELECT`/`WITH`), Multimodal Vision OCR, 8192-token anti-truncation continuation & PII masking |
| **System Availability** | **99.9% Production Uptime** | Multi-worker Gunicorn WSGI, POSIX `fcntl.flock` concurrency locks, and automated nightly `pg_dump` backups |

---

## 🏛️ 1. High-Level Cloud & System Architecture

```mermaid
flowchart TD
    subgraph ClientLayer ["📱 Client & Mobile PWA Layer"]
        A1["Mobile PWA (iOS Safari / Android Touch UI)"]
        A2["Desktop Executive ERP & 75vw AI Drawer"]
        A3["Client-Side WebP Compressor (Canvas / Web Workers)"]
    end

    subgraph EdgeIoT ["📷 Physical Yard & Edge IoT Layer"]
        F1["Hikvision ANPR Camera (Virtual Host 65008)"]
        F2["Store Windows PC Daemon (FFMotors_LPR_Bridge.exe)"]
        F3["Offline Persistent FIFO Queue & System Tray Icon"]
    end

    subgraph EdgeLayer ["🛡️ Edge Security & Proxy Layer (GCP)"]
        B1["Cloudflare DNS & TLS 1.3 Termination"]
        B2["Nginx Reverse Proxy & Scanner Shield (403/404 Drop)"]
        B3["Static Asset Cache & Zero-Trust Media Gatekeeper"]
    end

    subgraph AppLayer ["⚙️ Application & Autonomous Worker Layer"]
        C1["Gunicorn Multi-Worker WSGI Server"]
        C2["Flask 3.0 Core ERP & FinTech Ledger Engine"]
        C3["APScheduler Autonomous Daemon (01:00 / 04:30 / 07:45 / 08:00 / 08:30 / 09:00 UK)"]
        C4["POSIX fcntl.flock & DB JobExecutionLock Shield"]
        C5["Granular RBAC & B-Tree Forensic Audit Interceptor"]
    end

    subgraph AILayer ["🧠 Executive AI Copilot (Google Gemini 3.5 Flash)"]
        G1["Multi-Turn Function Calling Orchestrator (6+1 Turns)"]
        G2["Zero-Trust Read-Only Text-to-SQL Engine (SELECT / WITH)"]
        G3["Multimodal Vision OCR (Insurance PDFs, V5C, Licences)"]
        G4["UK GDPR PII Masking & USD Spend Cap Gatekeeper"]
    end

    subgraph AsyncServices ["🔌 External Gateways & Microservices"]
        D1["Evolution API v2 (Dockerized Baileys WhatsApp Engine)"]
        D2["Anti-Ban Jitter, Spintax & Live Socket Ping Verifier"]
        D3["Remote Cryptographic e-Signature Portal (/assinar/<token>)"]
        D4["Rewire GPSLive Cloud Telematics REST API (300+ Trackers)"]
        D5["UK GOV.UK APIs (DVLA VES + OAuth2 DVSA MOT History)"]
    end

    subgraph StorageLayer ["🗄️ Persistence & Document Vault"]
        E1[("PostgreSQL 14 (127.0.0.1 Dedicated Pool)")]
        E2["Sandboxed Document Vault (V5C, CBT, Contracts, Claims)"]
        E3["Nightly pg_dump & 90-Day Media Lifecycle Pruner"]
    end

    A3 --> A1
    A1 & A2 --> B1
    F1 --> F2 --> F3 --> B1 --> B2 --> C1 --> C2
    B2 --> B3
    C2 --> C5 --> E1
    C2 --> E2
    C3 --> C4 --> C2
    C2 --> G1
    G1 --> G2 & G3 & G4
    G2 --> E1
    G3 --> E2
    C3 --> D2 --> D1
    C2 --> D3 --> E1
    C2 & C3 --> D4
    C2 & C3 --> D5
    C3 --> E3 --> E1 & E2
```

---

## 🧠 2. Deep-Dive Engineering Case Studies (STAR Format)

### Case Study 1: Autonomous Executive AI Copilot — Multi-Turn Text-to-SQL, Multimodal OCR & Zero-Trust GDPR Governance
* **The Challenge:** Dealership executives needed instant answers to complex, ad-hoc cross-domain questions (e.g., *"Which customer has the worst payment behaviour across active contracts?"*, *"Does vehicle GV24KHY have valid insurance uploaded, and when does the policy expire?"*, or *"List all Forza 350 contracts with pre-delivery compliance gaps"*). Static dashboard charts could not anticipate every operational query, while raw LLM database access posed severe security, PII leakage, and hallucination risks.
* **The Architectural Solution:** Engineered an in-house **Multi-Turn AI Agent (`ai_service.py`)** powered by **Google Gemini 3.5 Flash (`gemini-3.5-flash`)**:
  1. **13 Specialized Domain Tools + Read-Only Text-to-SQL Sandbox (`tool_execute_readonly_sql`)**: Combines high-level domain tools (360° Customer Dossier, Pre-Delivery Compliance Calculator, Claims & Referral Tracker, Fleet/V5C/GPS Inspector, live unified UK DVLA VES + DVSA MOT History lookup `consultar_dvla_ao_vivo`) with a strict ANSI SQL execution engine. The SQL sandbox enforces `SELECT` / `WITH` (CTEs) only, blocks all DML/DDL keywords (`INSERT`, `UPDATE`, `DELETE`, `DROP`, `ALTER`, `TRUNCATE`, `GRANT`, etc.) via word-boundary regex, forbids stacked queries (`;`), blocks credential columns (`senha_hash`), injects `LIMIT 100`, and normalizes PostgreSQL `INTERVAL` (`datetime.timedelta`), `Decimal`, `UUID`, and `date` types for lossless JSON serialization.
  2. **6+1 Multi-Turn Chaining & Final Synthesis Pass**: Supports up to **6 consecutive tool-calling turns** so the agent can introspect schema metadata (`DB_SCHEMA_METADATA`), execute exploratory SQL queries, cross-reference document attachments, and—if all 6 turns are spent gathering data—automatically trigger a **7th synthesis pass (`tools=None`)** to guarantee a structured executive response.
  3. **Multimodal Vision OCR (`ler_conteudo_documento`)**: Reads uploaded PDFs and WebP images directly from disk into Base64 `inlineData` payloads, enabling the AI to visually inspect insurance certificates (`url_seguro`), V5C logbooks, and driving licences to verify policy numbers and expiry dates in real time.
  4. **Resilience, Anti-Truncation Thinking-Token Shield & Cost Governance**: Raises `maxOutputTokens` to `8192` with a `45s` timeout, explicitly strips internal Gemini `thought: True` reasoning blocks (`_extract_visible_text`), and executes an automatic single-turn continuation pass if `finishReason == 'MAX_TOKENS'` so reasoning tokens never silently clip user responses. Also includes automatic exponential backoff retry (`max_retries=2`) on transient `HTTP 503/429` spikes, UK GDPR PII masking (`mask_phone`, `mask_email`, `mask_address`), Root-only configuration locks (`HTTP 403` for non-root admins), a shared organizational cap of **150 queries/day**, and real-time USD token accounting (`$0.075/1M` input, `$0.300/1M` output).

```mermaid
sequenceDiagram
    autonumber
    actor Exec as 👤 Executive / Operator
    participant UI as 🖥️ 75vw Copilot Drawer
    participant API as ⚙️ Flask AI Controller
    participant SQL as 🛡️ Read-Only SQL & Tool Sandbox
    participant OCR as 👁️ Multimodal Vision OCR
    participant LLM as 🧠 Gemini 3.5 Flash API

    Exec->>UI: "Is GV24KHY a good payer and is their insurance valid?"
    UI->>API: POST /api/ai/chat (CSRF + RBAC + Daily Quota Check)
    API->>LLM: Turn 1: Prompt + System Rules + 13 Tool Declarations
    LLM-->>API: functionCall: executar_consulta_sql (Join Contracts + Ledger)
    API->>SQL: Validate AST/Regex (SELECT only, mask PII, normalize timedelta)
    SQL-->>API: JSON Ledger Rows (On-time vs Overdue Aging)
    API->>LLM: Turn 2: SQL Results
    LLM-->>API: functionCall: ler_conteudo_documento (Inspect url_seguro PDF)
    API->>OCR: Load Insurance Certificate from Vault -> Base64 inlineData
    OCR-->>API: Multimodal Document Payload
    API->>LLM: Turn 3: Base64 Document Stream (with 503 Auto-Retry Shield)
    LLM-->>API: Final Structured Markdown Analysis + Actionable Deep Links
    API->>UI: Render Tables, Status Badges & Deep Links (/contratos/ID)
```

---

### Case Study 2: Eliminating Race Conditions in Autonomous Recurring Billing & Messaging
* **The Challenge:** In a production Linux cloud environment running multiple **Gunicorn WSGI worker processes**, background schedulers (`APScheduler`) initialize inside each worker process. Without distributed coordination, the 01:00 AM recurring weekly billing job and the 08:00 AM WhatsApp collection job would execute concurrently across workers—resulting in catastrophic double-billing and duplicate customer messages.
* **The Architectural Solution:** Engineered a **Three-Tier Concurrency & Idempotency Shield**:
  1. **OS Kernel Advisory Locks (`fcntl.flock`)**: Workers compete for an exclusive non-blocking POSIX file lock (`LOCK_EX | LOCK_NB`) on `/tmp/ffmotors_scheduler.lock` before entering any scheduled task.
  2. **Database Atomic Execution Locks (`JobExecutionLock`)**: A dedicated lock table (`job_name`, `last_run_date`, `updated_at`) executes an atomic conditional SQL update ensuring each daily job (`daily_billing`, `morning_warmup`, `whatsapp_reminders`, `deposit_hold_alerts`) can only commit once per calendar day in `Europe/London` time.
  3. **Two-Phase WhatsApp Dispatch Reservations (`status='DISPATCHING'`)**: Before sleeping for anti-ban jitter (15–30s) or invoking the external HTTP gateway, the worker atomically commits a `DISPATCHING` log row (`WhatsAppMessageLog`). Concurrent threads or manual triggers check `already_sent_today_for_transaction` and skip any charge already `SENT` or `DISPATCHING` (with automatic 10-minute stale lock reclamation if a worker crashes mid-flight).

```mermaid
flowchart LR
    A["⏰ APScheduler Trigger\n(Multi-Worker Gunicorn)"] --> B{"1. POSIX fcntl.flock\n(LOCK_EX | LOCK_NB)"}
    B -- "Lock Busy" --> Z["⏭️ Worker Aborts Immediately"]
    B -- "Lock Acquired" --> C{"2. DB JobExecutionLock\n(last_run_date < Today UK)"}
    C -- "Already Ran Today" --> Z
    C -- "Atomic Row Claimed" --> D["3. Phase 1 Reservation\nCommit status='DISPATCHING'"]
    D --> E["⏳ Anti-Ban Jitter (15-30s)\n+ Auto-Retry Backoff (3s/5s)"]
    E --> F["✅ Phase 2 Commit\nstatus='SENT' + AuditLog"]
```

---

### Case Study 3: Resilient WhatsApp Gateway with Anti-Zombie Socket Detection & UK Legal Safe-Harbor
* **The Challenge:** Unofficial WebSocket bridges (Baileys / Evolution API v2) frequently suffer from "zombie sessions"—where the internal Prisma database reports `connectionStatus == "open"`, but the underlying WhatsApp Web socket is actually dead (`SessionError: No sessions` or `Connection Closed`), causing batch reminder dispatches to fail silently. Furthermore, automated debt reminders in the UK must strictly comply with the *Protection from Harassment Act 1997* and *Road Traffic Act 1988*.
* **The Architectural Solution:**
  * **Live Socket Ping Verification (`check_evolution_connection`)**: Bypassed naive status endpoints by combining `/instance/fetchInstances` timestamp comparison (`updatedAt > disconnectionAt`) with a **live WhatsApp network socket ping** (`/chat/whatsappNumbers/{instance}`) against a known UK control number (`+44 7736 569665`). The UI only displays `Online` when the live Baileys socket confirms real-time WhatsApp network reachability.
  * **Resilient Auto-Retry with Backoff (`dispatch_whatsapp_message`)**: Built a multi-attempt retry loop (`max_retries=2`, sleeping `3.0s` then `5.0s`) that automatically recovers from transient Baileys socket drops (`HTTP 500/502/503/504`, `Connection Closed`, `SessionError`, `RemoteDisconnected`) while failing fast on permanent errors (`401`, `422`).
  * **3-Tier Silencing Hierarchy (`is_transaction_reminder_paused`)**: Operators can snooze individual ledger charges (`+3`, `+7`, `+14 days`, or permanent mute), silence a specific contract, or mute a VIP customer globally.
  * **UK Legal Safe-Harbor Templates**: Automated templates (`due_today`, `overdue_d1`, `overdue_d2`, `overdue_3plus`, 2-stage MOT outreach via `mot_30d` + final 7-day `mot_7d` for active rentals, instalments & sold bikes, and internal `deposit_hold_14d` quarantine alerts) enforce **Title Case full-name greetings**, **zero bank account details in chat** (preventing phishing liability), a payment-disregard safe-harbor clause, official landline support (`0121 492 0697`), and statutory citations (*Section 47 of the Road Traffic Act 1988* for MOT compliance).

---

### Case Study 4: Double-Entry-Inspired FinTech Ledger & 14-Day Deposit Quarantine State Machine
* **The Challenge:** Vehicle rental operations deal with messy real-world payment scenarios: partial weekly payments, retroactive rate adjustments, promotional discounts, early vehicle returns, security deposit deductions for traffic fines (PCNs) or damage, and dealership motorcycle sales paid in weekly instalments.
* **The Architectural Solution:**
  * **Partial Settlement Child Splitting (`⚡ Bal #ID`)**: When a rider pays part of a weekly charge (e.g., pays £100 of a £150 rent invoice), the ledger settles the parent transaction for £100 (`Pago`) and automatically spawns a linked child transaction (`transacao_origem_id`) for the £50 remaining balance (`⚡ Bal #ID`), preserving exact historical cash-flow dates while tracking outstanding arrears.
  * **Bi-Directional Reversal & Cascade Deletion**: Reversing a settled parent charge (`Estornar`) or deleting an erroneous entry automatically reconciles or purges orphaned child balance splits and recalculates contract totals atomically.
  * **14-Day Security Deposit Quarantine (`Deposit_Hold`)**: When a rental bike is returned (`Devolvido`), operators can transition the contract into a **14-day statutory quarantine (`Deposit_Hold`)** while awaiting delayed UK council/police Penalty Charge Notices (PCNs). The vehicle is immediately released back to `Disponível` for re-hire, future billing stops, and an autonomous 09:00 AM monitor alerts management on Day 14+ to finalize deposit deductions or refunds.

---

### Case Study 5: UK Legal Tech — Cryptographic Remote e-Signing (`/assinar/<token>`) & Zero-Overflow A4 Print Engine
* **The Challenge:** Paper contracts slow down vehicle handovers, get lost in the yard, and fail to bind remote guarantors or riders renewing agreements from home. Moreover, browser-to-PDF printing (`window.print()` / `html2pdf.js`) notoriously suffers from orphaned signature blocks and phantom blank pages.
* **The Architectural Solution:**
  * **4 Dynamic UK Contract Archetypes**: Supports **Weekly Rental Agreement**, **Rent-to-Buy / Sale by Instalments**, **Outright Cash Sale Receipt**, and **Dealership Vehicle Purchase Invoice (Trade-In / Acquisition)**.
  * **Cryptographic Remote Signing Portal (`/assinar/<token>`)**: Generates 1-hour URL-safe cryptographic tokens (`secrets.token_urlsafe(32)`). Riders open the link on their smartphone via WhatsApp, review the full legal agreement in a scrollable viewport, check an explicit statutory consent box (*Electronic Communications Act 2000, s.7* & *UK eIDAS*), and sign on an HTML5 touch canvas.
  * **Forensic Tamper-Proof Freeze (`HTTP 409 Conflict`)**: Upon submission, the backend records the signer's real IP (`CF-Connecting-IP` / `X-Forwarded-For`), device `User-Agent`, and `Europe/London` timestamp, freezes an immutable JSON snapshot of the client/vehicle state, locks the token against replay (`409 Conflict`), and embeds all verification IDs (Driving Licence, CBT, Proof of Address) as inline **Base64 Data URIs** (`file_url_to_data_uri`) so private `/static/uploads/` files remain strictly behind `@login_required`.
  * **Schedule 1 Safe-Harbor Customer Warranty**: Formulates attached customer KYC documents as an affirmative legal warranty by the signatory under English Law, protecting the dealership against third-party document forgery while satisfying *Road Traffic Act 1988* custody records.
  * **Deterministic A4 Page Budgets**: CSS `@media print` rules enforce strict page budgets (**4 pages** for Rental/Instalments with Schedule 1 docs, **3 pages** without; **3 pages** for Outright Sale with docs, **2 pages** without; **1 single page** for Purchase Invoices) with cross-page `Agreement #<ID> • Page X of Y` footers and zero page-overflow drift.

---

### Case Study 6: High-Density PostgreSQL Tuning, Zero Cold-Start Warm-Up & Edge Security
* **The Challenge:** Cloud VMs experience I/O latency spikes on the first morning queries when PostgreSQL buffer caches are cold, while public IPv4 endpoints face relentless automated vulnerability scanning (`.env`, `.git`, `/wp-admin`, `/owa`, botnet User-Agents).
* **The Architectural Solution:**
  * **Kernel & Buffer Tuning + 07:45 AM Autonomous Warm-Up (`run_morning_system_warmup`)**: Configured Linux kernel `vm.swappiness = 10` on Ubuntu 22.04 LTS (GCP Kernel 6.8) and scheduled a 07:45 AM worker that pre-warms SQLAlchemy connection pools and loads active motorcycles, contracts, and pending financial ledgers into PostgreSQL `shared_buffers` 15 minutes before automated WhatsApp jobs and 75 minutes before store opening—delivering **~3.9ms internal API latency**.
  * **Real-Time Zero-N+1 Query Engine, Batch Cycle Preloading & Pool Right-Sizing (`v1.9.163`)**: Engineered `preload_cycle_docs_and_contracts(plates)` alongside `selectinload`/`joinedload` eager loading across core operational endpoints, cutting `/api/contratos` from **96–102 down to 16 SQL queries (-83%, `144.4 ms -> 73.1 ms`)**, `/api/dashboard` from **55 to 29 SQL queries (-47%, `391.2 ms -> 47.7 ms` warm latency with `_is_default_admin_password` hash cache)**, and `/api/motos` from **24 to 12 SQL queries (-50%)**—all while executing **100% live DB queries** (zero stale cross-request query cache) and preserving strict `Cache-Control: private, no-store` on `/static/uploads/*`. Right-sized PostgreSQL SQLAlchemy pooling (`pool_size=4, max_overflow=4`) for Gunicorn `2 workers × 4 gthread` concurrency and guarded historical `init_db` data backfills behind one-time `job_locks` (`schema_data_backfills_v2`).
  * **Dual-Layer Scanner Shield, Access Log Redaction & UK GDPR Hardening (Nginx + Gunicorn + Flask)**: Nginx immediately drops malicious scanning User-Agents (`masscan`, `zgrab`, `nikto`, `sqlmap`) with `403 Forbidden` and returns sub-millisecond silent `404 Not Found` (`access_log off`) for exploit probe paths. At the application/WSGI layer, Flask enforces CSRF, `Permissions-Policy`, `/JavaScript` + `/Launch` PDF active-content filtering, header-based LPR/cron auth (`X-LPR-Token`, `X-Cron-Key`), granular LPR RBAC (`pode_admin` vs `pode_alugueis`), expired signing-link PII minimization, backup secret exclusion (`.env`/`.key`/`.pem` excluded from `.zip` snapshots), and `RedactingGunicornLogger` URI token masking.
  * **Forensic Authentication & B-Tree Audit Trail (`AuditLog`)**: Captures real client IP, OS, Browser, Device Type, and Language across all `LOGIN_SUCCESS`, `LOGIN_FAILED` (with 10-attempt account lockout protection), `LOGOUT`, and `SESSION_EXPIRED` events. Every state change across the ERP automatically extracts and indexes `placa` (with alphanumeric regex validation preventing system message false positives), `id_contrato`, and `cliente_nome` for sub-millisecond forensic filtering and 1-click CSV export.

---

### Case Study 7: Mission-Critical Asset Telematics, Automated Subscription Recycling & Rent-to-Buy Lifecycle Machine
* **The Challenge:** In high-volume commercial motorcycle rental and Rent-to-Buy dealerships, GPS telematics hardware represents both the primary theft-recovery safeguard and a recurring SaaS operating expense (300+ cellular subscriptions). Early iterations suffered from operational friction: customer-owned trackers caused monitoring noise, redundant backup trackers triggered false offline alarms even when a primary company device was communicating, idle shop/workshop bikes flagged spurious subscription warnings, and paid-off instalment motorbikes kept burning subscription fees while awaiting final V5C title transfer or pending unrelated traffic fines (PCNs). Simultaneously, operators manually messaged support to activate plans, update licence plates, or salvage unused subscription days onto expiring active deals.
* **The Architectural Solution:**
  1. **Strict Ownership Isolation (`Company` vs `Customer`) & Idle/Brand Exemptions**: Strictly separates company-owned protection assets (`Company`) from private client trackers (`Customer`), keeping customer hardware strictly informational while isolating all live telemetry triggers, tamper/SORN watches, and fleet audits to `Company` units. Shop/idle inventory (`Available`, `Maintenance`, `Pound`) and non-API third-party `Company` trackers (`Spartan`/`Other`) remain cleanly exempt from false telemetry alarms.
  2. **Multi-Tracker Priority, Unsubscribed vs Paid-but-Offline Triage & Paid-Off Recycling (`is_sale_installment_paid_off`)**: On active rentals (`Rent`) and unpaid hire-purchase (`Sale_Installment`), >= 1 communicating active `Company` tracker satisfies fleet coverage (suppressing noise from backup trackers). Conversely, mandatory agreements with **0 active Rewire subscriptions** trigger immediate uncovered alerts (`no_active_sub`) on Dashboard & LPR regardless of days offline, while mandatory agreements whose **paid trackers stay offline for >= 3 days** raise dedicated diagnostics (`no_power` 12V cut, `low_battery` < 11.5V, or `signal_lost`) on both the Executive Dashboard and LPR gate. Crucially, the instalment payoff engine evaluates purchase transactions while ignoring pending `Fine`/`Damage` lines—unlocking paid-off vehicles for subscription cancellation & remaining-credit transfer without waiting for V5C title transfer, while physical removal remains bound unconditionally to `Sold` titles.
  3. **Real-Time GPSLive Full Catalog, Editable-Name Matching & Export Suite (`rewire_service.py`)**: Thread-safe REST client combining `/v1/devices` and `/v1/devices/list` (`_DEVICES_CACHE` & `_SUBSCRIPTIONS_CACHE`), pairing strictly via DB IMEI and editable `device.name` (ignoring GPSLive's stale non-editable `plateNumber` field). Surfaces vehicle/backup battery voltage (`accv`/`batv`), separated filter pills (`Sem Assinatura` vs `Offline c/ Assinatura`, unnecessary paid plans on `sold_bike` / `paid_off_bike` / `in_stock` / `dormant_orphan`, Name × DB mismatches), 2-way sorting, pagination, and full filtered/sorted **CSV & A4 PDF** exports.
  4. **1-Click Support WhatsApp Workflows, Pending Lock & Reversible Deposit Lifecycle (`RewireActionRequest`)**: Integrated a global 1-click confirmation modal (`rewire_action_modal.html`) with live Evolution API dispatch (`wa.me` fallback), pending request reconciliation (`⏳ Awaiting Confirmation` auto-cleared once confirmed by the telematics API), and smart target ranking (prioritizing uncovered active bikes lacking any paid subscription first, followed by nearest-expiring active fleet deals) when transferring unused subscription credit upon payoff, disposal, or stock return—paired with deterministic rental lifecycle date auditing (`Contract.data_devolucao_deposito`) and reversible check-in recovery.

---

## 🗄️ 3. Relational Database Architecture (PostgreSQL 14 Schema)

The persistence layer is modeled in **SQLAlchemy 2.0** over **PostgreSQL 14**, comprising **16 normalized tables** with strict foreign-key integrity and composite B-tree indexing:

| Domain | Core Tables | Key Engineering Features |
| :--- | :--- | :--- |
| **Fleet & Statutory Assets** | `motos`, `motos_v5c`, `motos_rastreadores`, `rewire_action_requests` | Tracks registration plate (`placa`), VIN (`chassi`), purchase cost, `tax_sorn` DVLA flag, `vencimento_mot`, `vencimento_tax`, multi-page V5C logbooks, native lifecycle states (`Available`, `Rented`, `Financed`, `Maintenance`, `Pound`, `Claim`, `Sold`), GPS tracker ownership/history, and pending telematics subscription requests with API auto-confirmation. |
| **CRM & KYC Compliance** | `clientes`, `anexos_cliente` | Stores UK driving licence numbers, CBT expiry dates, masked PII fields, bi-weekly `askMID` verification counters, and WhatsApp silencing flags. |
| **Agreements & e-Signing** | `contratos`, `anexos_contrato` | Supports `Rent`, `Sale_Installment`, `Sale_Cash`, and `Purchase` types, cryptographic signing tokens, forensic IP/User-Agent stamps, and `Deposit_Hold` quarantine timestamps. |
| **FinTech Ledger** | `financeiro` | Bi-directional ledger (`Receita` / `Despesa`), self-referential `transacao_origem_id` for partial payment child splits (`⚡ Bal #ID`), PCN fine recharges, and per-charge snooze dates. |
| **Yard Inspections & Claims** | `vistorias`, `claims` | Check-in/Check-out fuel, mileage, WebP damage photos, touch signatures, plus UK accident claim workflows (`McAms`, `ALS`, `365`) with 14d referral & 28d storage fee SLAs. |
| **AI Copilot & Governance** | `ai_chat_settings`, `ai_chat_sessions`, `ai_chat_messages` | Tracks Gemini model config, shared 150/day organizational quota, real-time USD token spend (`custo_acumulado_mes`), tool invocation logs, and 30-day auto-retention. |
| **Security, Locks & Comms** | `usuarios`, `logs_auditoria`, `whatsapp_logs`, `job_execution_locks` | Granular RBAC permissions (`perm_motos`, `perm_contratos`, `perm_financeiro`, `perm_ia`, `is_root`), two-phase WhatsApp dispatch logs, and atomic daily job locks. |

---

### Case Study 8: Real-Time Edge IoT & ANPR Gatekeeper — Hikvision ISAPI alertStream, Store Bridge Daemon & Offline Resiliency
* **The Challenge:** Physical yard access control and customer greeting required staff to manually check motorcycle registration plates upon arrival, inspect ledger balances on the office desktop, and verify whether the customer had overdue rent, missing GPS trackers, or expired MOTs. When staff were busy in the workshop, delinquent or unverified riders would enter and leave unnoticed. Furthermore, the dealership operates in a physical store where internet connections can fluctuate, and the ANPR camera sits on an isolated internal NVR PoE subnet (`192.168.254.x`).
* **The Architectural Solution:**
  1. **NVR Virtual Host & HTTP Chunked Push Streaming (`alertStream`)**: Routed the Hikvision ANPR camera through the NVR LAN (`192.168.1.49`) Virtual Host on port `65008`. The bridge maintains a continuous HTTP connection (`GET /ISAPI/Event/notification/alertStream`) using Digest Auth. Rather than polling, the camera pushes structured XML down the open socket in sub-15ms time upon plate recognition.
  2. **Store Windows Background Daemon (`FFMotors_LPR_Bridge.exe`) & System Tray Integration (`pystray` + `PIL`)**: A lightweight compiled background binary (~25MB RAM, 0% CPU) with Windows System Tray integration near the clock (dynamic tooltip, green status beacon, and context menu to open web dashboard, inspect logs in Notepad, or clean shutdown).
  3. **Offline Resiliency & Persistent FIFO Queue (`lpr_offline_queue.json`)**: Buffers up to 500 readings on disk during local internet outages. An autonomous flusher thread restores delivery upon reconnection.
  4. **Optical Timestamp Precision & Stale Alert Suppression**: Preserves true camera capture time in `Europe/London` time. Delayed arrivals (>15m) are logged historically in the database but WhatsApp alerts to reception are suppressed (`OFFLINE_SYNC_EXPIRED`) to prevent false alarms.
  5. **Intelligent OCR Filtering & Database Auto-Purge**: Discards unreadable OCR detections (`UNKNOWN`, `UNREAD`, `NOPLATE`, `NONE`, `NULL`, `DESCONHECIDO` or length < 2) at the edge bridge and cloud webhook, backed by boot-time database self-healing.
  6. **Automated Pendency Audit, Level A/B GOV.UK Gate Alerts & Reception WhatsApp Dispatch**: Instantly checks overdue balance (£), live GPS telematics/subscription health (`get_mandatory_bikes_rewire_coverage`), company hardware pending removal on sold bikes, askMID insurance status, customer KYC compliance, full **5-Point Pre-Delivery Compliance**, and **Level A Fleet GOV.UK checks** (zero extra API cost: SORN, expired MOT/Tax, Direct Debit `Untaxed`, `UNEXPECTED_V5C_CHANGE`, DVSA manufacturer recalls, odometer anti-clocking alerts, advisories on expired/<=30d MOTs, and `Sold`-bike 8–30d pre-MOT workshop opportunities). Operates strictly on active on-road agreements (returned motorbikes in `Deposit_Hold` quarantine are exempt). Alerts are dispatched exclusively to the Reception Staff, never messaging the customer.
  7. **Asynchronous Dispatch, Level B External Visitor GOV.UK Checks & Multi-Worker Atomic Lock (`JobExecutionLock`)**: Outgoing WhatsApp alerts with humanized anti-ban jitter (15–30s) are dispatched asynchronously in a detached daemon thread, allowing `/api/lpr/receber-placa` to return `HTTP 200 OK` in ~15ms. For unrecognized external visitor plates (outside offline >15m flushes and gated by Admin toggle `LprSetting.enable_external_govuk_alerts`), a non-blocking background thread runs `query_govuk_vehicle()` under a 24-hour per-plate Gunicorn-safe lock (`acquire_external_govuk_lock`): compliant bikes are silently enriched as `EXTERNAL_GOVUK_OK`, while actionable MOT/Tax/Recall/Advisory opportunities dispatch a targeted `lpr_external_govuk_alert` to reception and record `AuditLog` (`LPR_EXTERNAL_GOVUK_ALERT`).
  8. **Workshop Debtor Watchlist & Decoupled Parallel Triage (`WorkshopWatchlist`)**: Dealerships with adjacent repair garages manage external repair debts. To alert front-desk reception without polluting internal fleet inventory (`Motorcycle`), the LPR engine runs parallel evaluation across internal contracts and external workshop debtor plates. Features an agreed promised payment date field (`data_promessa_pagamento`) with dynamic date calculations (`Promised payment TODAY`, `in Xd`, or `Xd overdue`), strict alphanumeric plate sanitization (no spaces), and instant hard-delete upon payment. Upon optical recognition, external debtor motorbikes trigger instant WhatsApp alerts to reception (`🔧 Workshop Debt: Pending balance in workshop system (£{val} - {motivo})`), recording `encontrada_frota=False`. Once settled, records are immediately hard-deleted (`DELETE`), preventing dead row accumulation while historical invoices remain safely stored inside the workshop ERP. Accessible via a dedicated responsive dashboard modal engineered under Apple HIG (44px touch targets, zero-zoom 16px iOS fonts, and full dark glassmorphic styling).

```mermaid
sequenceDiagram
    autonumber
    actor Rider as 🏍️ Motorcycle Rider
    participant Cam as 📷 Hikvision ANPR Camera
    participant NVR as 🖧 NVR Virtual Host (:65008)
    participant Bridge as 💻 Store PC (FFMotors_LPR_Bridge.exe)
    participant Cloud as ☁️ Flask Cloud Webhook (~15ms)
    participant DB as 🗄️ PostgreSQL 14 (Atomic Lock)
    participant AsyncWA as ⚙️ Async Daemon Thread
    participant WA as 💬 Evolution API (Reception WhatsApp)

    Rider->>Cam: Enters physical yard gate
    Cam->>Cam: Edge OCR: Optical Plate Extraction (sub-15ms)
    Cam->>NVR: Push XML chunk down alertStream
    NVR->>Bridge: Stream Chunk via TCP :65008 (ISAPI)
    Bridge->>Bridge: Filter UNKNOWN / Validate Plate / Add Timestamp
    alt Store Online
        Bridge->>Cloud: POST /api/lpr/receber-placa (Bearer HMAC Token)
    else Store Offline
        Bridge->>Bridge: Buffer in lpr_offline_queue.json (max 500)
    end
    Cloud->>DB: Atomic Claim: acquire_lpr_alert_lock (JobExecutionLock)
    Cloud->>DB: Query Motorcycle, Contracts, Balances & Trackers
    DB-->>Cloud: Pendency Evaluation: £120.00 Overdue + MOT Expired
    Cloud->>DB: Log LprLog (data_hora=CameraTime, resposta_status='ALERT_SENT')
    Cloud->>AsyncWA: Spawn background dispatch daemon
    Cloud-->>Bridge: 200 OK (Instant ACK ~15ms)
    AsyncWA->>AsyncWA: Anti-ban jitter sleep (15-30s)
    AsyncWA->>WA: POST /message/sendText to Reception (+44 7576 277372)
    WA-->>AsyncWA: 200 OK (Dispatched)
```

---

### Case Study 9: Domain-Driven Blueprint Modularization, Zero-Trust Security Hardening & 3-Layer Infrastructure Observability
* **The Challenge:** As the ERP scaled past 130+ commercial releases, the core routing layer grew to over 13,000 lines, increasing cognitive load. Simultaneously, enterprise UK GDPR audits required strict guarantees around credential encryption at rest, protection against disguised malicious uploads (e.g., SVG/HTML XSS or executables renamed as `.jpg`/`.pdf`), deterministic retention limits for ANPR camera logs, and proactive server disk space alerting before storage exhaustion could impact PostgreSQL or vehicle check-in uploads.
* **The Architectural Solution:**
  1. **Domain-Driven Modularization (13 Flask Blueprints, -73% Core Footprint)**: Decoupled the application into 13 cohesive domain Blueprints (`contratos_api`, `financeiro_api`, `motos_api`, `clientes_api`, `vistorias_api`, `trackers_api`, `claims_api`, `usuarios_api`, `whatsapp_api`, `ai_api`, `lpr_api`, `tenant_api`, and `dvla_api`), reducing `app.py` by **73%** (from 13,194 to 3,591 lines) while preserving 100% URL and frontend backward compatibility.
  2. **API Key Encryption at Rest (`enc:v1:`) & Alias-Proof SQL GDPR Masking**: External API keys (`AIChatSetting.api_key` and `WhatsAppSetting.api_key`) are encrypted at rest via an HMAC-SHA256 CTR stream cipher derived from `SECRET_KEY`. In the AI Copilot's `tool_execute_readonly_sql`, enforced module-level RBAC, blocked sensitive columns/functions (`password_hash`, `api_key`, `token_assinatura_*`, `pg_read_file`, `pg_sleep`), and implemented alias-proof (`AS`) + value-pattern UK GDPR PII masking.
  3. **Global Upload Magic-Bytes Inspection & Sliding-Window Rate Limiting**: Added global `@app.before_request` binary signature inspection (`is_safe_file_content`) blocking HTML/SVG/JS/PHP/PE/ELF/ZIP payloads disguised as images or PDFs, alongside thread-safe sliding-window rate limiting (`HTTP 429`) on `/assinar/<token>` and AI/OCR endpoints.
  4. **3-Layer Server Disk Observability & Automated GDPR Retention**: Built a `<5ms` `/api/health` telemetry endpoint (`SELECT 1` + `shutil.disk_usage`), an automatic Admin Dashboard warning banner when disk usage reaches $\ge 85\%$, and a 07:45 AM WhatsApp alert directly to the system architect's personal phone—paired with fixed UK GDPR daily 06:00 AM purges (30 days for ANPR `lpr_leituras`, 30 days for AI sessions, and 180 days for `whatsapp_logs`) and `prune_old_backups(keep=3)`.

---

### Case Study 10: Executive Customer Dossier (A4 Compliance Report), Real-Time Fleet Matching & Zero-Trust Media Delivery
* **The Challenge:** Front-desk staff creating new rental or hire-purchase contracts frequently struggled with incomplete customer background intelligence: previous unpaid traffic fines (PCNs) on older agreements, uncollected deposit deductions, or missing DVLA licences. Concurrently, browser security sandboxing (`Content-Security-Policy: sandbox`) unintentionally blocked native browser PDF plugins on Apple iOS Safari and desktop Chrome, while staff on mobile devices lacked an immediate way to download high-resolution insurance certificates and fitting photos.
* **The Architectural Solution:**
  1. **Executive Customer Dossier & Vehicle Inspection A4 PDF Reports (`/clientes/<id>/resumo-pdf`, `/vistorias/<id>/pdf`, `/vistorias/contrato/<id>/pdf`)**: Engineered standalone, high-fidelity A4 printable compliance reports synthesizing customer KYC profiles, DVLA driving licence checks, CBT certifications, historical and active contracts, outstanding PCN traffic liabilities, overdue balances, and internal staff notes—alongside individual and consolidated contract Vehicle Inspection photo dossiers with odometer mileage calculations and progressive-enhancement linked-damage-charges toggles. Powered by `print_pdf_engine.js` with instant binary PDF download and iOS AirPrint.
  2. **Real-Time Fleet & Customer Matching Wizard (`/contratos/novo`)**: Added dynamic omni-search filtering with instantaneous visual preview cards (`#clienteSelectedCard` and `#motoSelectedCard`). Operators verify customer notes, licence previews, vehicle specs (UK BS AU 145e plate, MOT/Tax status, GPS tracker serial, V5C logbook status, and internal workshop bike notes) before agreement generation.
  3. **Universal Document Download Action (`?download=1`) & Hybrid Lightbox**: Implemented `Content-Disposition: attachment` query support across all authenticated static routes, enabling 1-click downloads for PDFs, photos, and inspection assets across iOS Safari and desktop browsers. Configured adaptive CSP headers (`default-src 'self' blob: data:` for PDFs; strict `sandbox` for images) ensuring seamless native PDF rendering in modal iframes (`#lightboxPdfFrame`).
  4. **Hardware Telematics Lifecycle & Granular Photo Purge (`DELETE /api/trackers/<id>/fotos`)**: RESTful endpoint for individual tracker installation and IMEI sticker photo deletion, with physical file disk cleanup, `TrackerHistory` forensic auditing, and inline photo controls across both vehicle management and inventory tracker modals.

---

### Case Study 11: Production Edge Hardening (HTTP/2 & Gzip), Dual-Layer Firewall Defense & Autonomous Database Vacuuming
* **The Challenge:** While application business logic was fortified, the production server infrastructure on Google Cloud Platform operated on standard default configurations: assets were transferred over legacy HTTP/1.1 (causing head-of-line blocking on mobile devices), JSON API payloads and dynamic proxied responses were transferred uncompressed, Nginx broadcasted OS/version fingerprints to network crawlers, and high-frequency updates across **198 active production motorcycles** generated dead tuples and index fragmentation in PostgreSQL.
* **The Architectural Solution:**
  1. **HTTP/2 Multiplexing & Dynamic Gzip Pipeline (-69.3% Bandwidth Reduction)**: Upgraded Nginx to ALPN `HTTP/2` (`listen 443 ssl http2`), establishing single persistent TCP/TLS tunnels that eliminate connection handshakes and parallelize asset downloads on iPhone Safari and desktop browsers. Configured dynamic reverse proxy compression (`gzip_proxied any` and comprehensive MIME types), slashing API payload transfer from 6.74 KB down to 2.06 KB (**-69.3% data volume**).
  2. **Dual-Layer Defense-in-Depth (Linux UFW + Google Cloud VPC Firewall)**: Hardened the host OS with an active Linux kernel firewall (`ufw`) enforcing strict default-deny policies with explicit allowances only for `22/tcp` (key-based SSH), `80/tcp` (HTTP redirection), and `443/tcp` (HTTPS/HTTP2). Paired with Google Cloud's hypervisor-level VPC firewall, internal services (PostgreSQL 5432, Gunicorn 5000, Evolution API 8080) are completely insulated from external probing.
  3. **Zero-Leak Telemetry Lockdown (`@admin_required` on `/api/health`) & Server Cloaking**: Restricted internal health telemetry exclusively to authenticated system administrators (`HTTP 401 Unauthorized` for anonymous scanners) and cloaked Nginx version headers (`server_tokens off`).
  4. **Autonomous Weekly PostgreSQL Maintenance (`VACUUM ANALYZE` at 04:00 AM Sundays)**: Scheduled a non-blocking storage defragmentation and query planner optimization job running exactly 30 minutes after the daily 03:30 AM Google Cloud Storage offsite backup. Cleans dead tuples, compacts physical table pages, and recalculates optimizer statistics with zero downtime or table locking.

---

### Case Study 12: White-Label Multi-Tenant SaaS Engine, Modular Governance & Containerized Instance Provisioning (`v1.10.0–v1.11.0`)
* **The Challenge:** Scaling a live single-dealership commercial ERP into a repeatable, sellable Vertical SaaS product for multiple independent UK dealerships without leaking branding, legal entities, credentials, or operational data across customers, under an all-inclusive software model while letting Root Admins hide unused optional hardware integrations.
* **The Architectural Solution:**
  1. **Database-Driven White-Label Engine (`TenantSettings`, `tenant_service.py`, `tenant_api.py`)**: Centralized store identity, operational contacts, yard geofences, and per-entity legal signatures (`Company.url_assinatura`) in PostgreSQL with a 60s TTL cache. Implemented conditional single-entity vs multi-entity UI rendering, Root-Admin asset uploads (`POST /api/tenant/upload-asset` validated via `PIL.Image.verify()`), and a dynamic white-label PWA manifest (`GET /manifest.json`).
  2. **Full-Stack Module Flag Enforcement (`@require_feature` & `is_feature_enabled`)**: Enforced 7 modular toggles (`Claims`, `LPR/ANPR`, `GPS Telematics`, `WhatsApp Automation`, `AI Copilot`, `Installment Sales`, and `DVLA VES Auto-Sync`) symmetrically across backend Blueprints (`HTTP 403`/`404` when disabled) and frontend navigation/views.
  3. **Multi-Instance Docker Packaging & All-Inclusive CLI Provisioning (`Dockerfile`, `docker-compose.yml`, `scripts/init_new_tenant.py`)**: Built an isolated per-tenant container stack (non-root Python 3.11 Gunicorn, private PostgreSQL 16, optional `proxy` Caddy 2 auto-HTTPS and `whatsapp` Evolution API + Redis profiles) with 2-layer secret and data isolation (dedicated `.env` + dedicated DB per store) and a cold-boot provisioning CLI (`full` all-inclusive default + `--with-demo-data` + `--disable-module` + active-contract deletion guard).

---

### Case Study 13: Unified UK GOV.UK Dual-API Architecture (DVLA VES + OAuth2 DVSA MOT History) — Sovereign MOT Dates, Motor Trade (`In Trade`) Lifecycle, Recall & Anti-Clocking Radar, LPR Gate Triage & Multi-Worker Sync (`v1.11.0–v1.14.0`)
* **The Challenge:** Fleet staff previously typed UK Road Tax, SORN, and MOT expiry dates manually from external GOV.UK pages, causing typos, stale MOT expiries after renewals, blind spots when Road Tax Direct Debits failed, missed V5C logbook fraud (`V62` applications on financed/rented bikes), and inaccurate `<3-year` MOT-exempt renewal estimates. Additionally, DVLA VES alone lacks odometer history, advisories, manufacturer recalls, and exact `<3-year` `motTestDueDate` dates—while technical DVSA model strings (e.g., `HONDA ANC` or `YAMAHA GPD125-A`) confuse counter staff accustomed to commercial dealership names (`Honda SH Mode`, `Yamaha Nmax`), and multi-worker Gunicorn deployments require atomic fleet-sync state sharing across processes.
* **The Architectural Solution:**
  1. **Unified Dual-API Engine (`dvla_service.py`, `dvsa_service.py`, `dvla_api.py`)**: Combines the DVLA Vehicle Enquiry Service REST API (`DVLA_API_KEY`) with the official **OAuth2 `client_credentials` DVSA MOT History API** (`DVSA_CLIENT_ID`, `DVSA_CLIENT_SECRET`, `DVSA_API_KEY`, `DVSA_SCOPE_URL`, `DVSA_TOKEN_URL`, strictly via `.env` and excluded from Git/backups), backed by preventive token refresh, transparent `HTTP 401` token retry, HTTP `429` backoff, and a 15-minute TTL cache. Through `merge_dvla_and_dvsa` / `query_govuk_vehicle`, **DVSA is authoritative for MOT expiry** (`expiryDate` of latest `PASSED` test or exact `<3y` `motTestDueDate`) and exact 1st registration (`registrationDate`, `DD/MM/YYYY`), while DVLA VES supplies Road Tax, SORN, Export, colour, and V5C logbook dates—exposing live results across `/motos/nova`, pre-delivery checks, external LPR lookups, and the AI Copilot's `consultar_dvla_ao_vivo` tool.
  2. **Technical-to-Commercial UK Model Mapper, Workshop Advisories, Recall & Anti-Clocking Radar**: Added `map_uk_moto_commercial_model` to translate known UK technical model codes into standardized fleet commercial names during new-bike registration without overwriting existing fleet inventory names or polluting fields with unknown codes. Inside the shared vehicle modal (`🇬🇧 GOV.UK Status (DVLA + DVSA)`), operators see exact `1st Reg`, DVSA model code, odometer history, a collapsible `<details>` accordion of past MOT tests and workshop advisories/defects, automatic **Manufacturer Recall (`hasOutstandingRecall`)** badges, and **Odometer Anti-Clocking (`mileage_anomalies`)** alerts whenever MOT readings drop or fall below customer-declared mileage.
  3. **Cross-Worker Gunicorn Fleet Sync (`04:30 AM`), Motor Trade Stock (`In Trade`), LPR Gate Integration, 2-Stage MOT Outreach & Forensic Activity Log**: Persisted fleet sync progress atomically across Gunicorn workers via JSON file state (`tempfile.gettempdir()`, scoped by DB URI hash with auto-recovery) and unified UI/audit branding (`Sync GOV.UK Fleet` Admin-only button with Recall/Anti-Clocking counters). Skips internal placeholder plates (`NOPLATE`, `UNKNOWN`), supports an explicit **`In Trade` (`in_trade`)** flag (mutually exclusive with `SORN`) that suppresses false `Untaxed` alerts while dealership stock sits in `Available`/`Maintenance` awaiting resale, automatically clears upon `DVLA Taxed`/`SORN` detection or contract creation (recording cash-sale direct keeper-to-buyer V5C guidance vs mandatory dealership V5C/Tax handover warnings for rentals/instalments), and triggers an `IN TRADE ON ROAD` ANPR alert if left checked on active road agreements. Logs `Before -> After` diffs alongside explicit `DVLA_NOT_FOUND` (scrap/export preservation) and `DVLA_SYNC_ERROR` entries in `AuditLog`, catches Direct Debit `Untaxed` surprises and `UNEXPECTED_V5C_CHANGE` / `PURCHASE_V5C_ISSUED` V5C alerts, drives 2-stage (`30d` + `7d`) WhatsApp MOT campaigns, and powers real-time **Level A (Fleet) + Level B (External Visitor, 24h debounce + Admin toggle)** ANPR gate reception triage (`LPR_EXTERNAL_GOVUK_ALERT`).

---

## 🧪 4. Engineering Quality, Testing & Zero-Downtime CI/CD

* **71 Deterministic Automated Test Suites (`390+ Tests`, `run_tests.py` & `tests/`)**:
  * **Ephemeral Database Test Isolation (`run_tests.py`)**: Clones the local database using SQLite's native atomic backup API (`src.backup(dst)`) into an isolated `FFMOTORS_TEST_DB` instance before running all 71 suites, guaranteeing zero side effects on local development data.
  * Comprehensive coverage across financial ledger math, partial payment reversals, contract numbering, remote e-signature state machines, mocked UK DVLA VES & OAuth2 DVSA MOT History lookup/merge/recall/anti-clocking/model-mapper/V5C radar/Sold-bike outreach (`test_dvla_integration.py`), white-label tenant isolation, module flags, Docker/Compose provisioning, Inspection A4 PDF dossiers, Rewire GPSLive telematics, Dashboard & LPR reception gate triage (`test_rewire.py`, `test_lpr_webhook.py`), WhatsApp anti-ban retry loops, audit log forensic extraction, and AI Copilot security + anti-truncation thinking-block continuation (`test_ai_copilot.py`).
  * **Zero-Token AI Test Isolation**: Routine unit tests (`test_ai_consultant.py`, `test_ai_copilot.py`) mock `urllib.request.urlopen` and `call_gemini_api` via `unittest.mock.patch`, validating Text-to-SQL AST sandboxing, PostgreSQL `timedelta` serialization, HTTP 503 auto-retry backoff, and 6+1 multi-turn synthesis in `<5 seconds` with **zero live API token cost**.
* **Production Safety & Disaster Recovery**:
  * **Git Hook CI/CD**: Pushing to the `production` remote triggers an automated server-side hook that synchronizes the working tree to `/var/www/ffmotors` and gracefully restarts the `systemd` Gunicorn service.
  * **Nightly Automated Backups**: Cron-scheduled `pg_dump` snapshots with 7-day rolling retention in `/var/backups/ffmotors`, paired with an automated 90-day media lifecycle pruner (`run_cleanup_old_media`) that reclaims disk space from closed inspections while preserving active legal contracts and V5C logbooks.

---

## 🛠️ 5. Complete Technology Stack

| Layer | Technologies & Standards |
| :--- | :--- |
| **Backend & API** | Python 3.10+, Flask 3.0, SQLAlchemy 2.0, Flask-Login, Werkzeug Security, RESTful JSON APIs, UK GOV.UK APIs (DVLA VES REST + OAuth2 DVSA MOT History) |
| **AI & Data Science** | Google Gemini 3.5 Flash (`generativelanguage` REST API), Function Calling, Text-to-SQL AST Sandbox, Multimodal Vision OCR |
| **Database & Caching** | PostgreSQL 14 / 16 (Production Connection Pool + Warm-Up Worker), SQLite 3 (Local Dev WAL Mode), B-Tree Composite Indexing |
| **Cloud & Infrastructure** | Google Cloud Platform (GCP Compute Engine, Ubuntu 22.04 LTS Kernel 6.8), Docker Compose, Caddy 2 (Auto-HTTPS), `systemd`, Gunicorn WSGI, POSIX `fcntl` |
| **Edge & Networking** | Cloudflare DNS/Proxy, Nginx Reverse Proxy (TLS 1.3, Scanner Shield, `.env`/`.git` 403 Armor, Security Headers) |
| **Messaging & Automation** | APScheduler Background Daemon, Evolution API v2 (Baileys WebSocket), Spintax & Anti-Ban Jitter Engine |
| **Frontend & Mobile PWA** | Vanilla ES6+ JavaScript, Custom Dark Glassmorphism UI (`75vw` Adaptive Drawer), HTML5 Canvas Touch Signatures, Client-Side WebP Compression, Service Worker PWA |
| **UK Legal & Compliance** | Electronic Communications Act 2000 (s.7), UK eIDAS, Consumer Rights Act 2015, Road Traffic Act 1988 (s.47), Protection from Harassment Act 1997, UK GDPR |

---

## 👨‍💻 About the Author & Architect

<div align="center">

### **Thiago Brandão**
**Senior Full-Stack Software Engineer • Systems Architect • AI & Data Engineer**  
📍 *Birmingham, England, United Kingdom 🇬🇧*

I specialize in designing, building, and scaling **mission-critical production software, FinTech ledgers, autonomous AI agents, and cloud-native architectures** that solve real commercial problems with measurable business impact.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect_with_Thiago-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/tmuniz570)
[![Portfolio](https://img.shields.io/badge/Website-ErroZero_Portfolio-10B981?style=for-the-badge&logo=googlechrome&logoColor=white)](https://tmuniz570.github.io/ErroZero-Website/)
[![HyperionDev](https://img.shields.io/badge/HyperionDev-Verified_Graduate_Portfolio-6366F1?style=for-the-badge&logo=academia&logoColor=white)](https://www.hyperiondev.com/portfolio/101782/)
[![Email](https://img.shields.io/badge/Email-tmuniz570%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:tmuniz570@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-%40tmuniz570-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/tmuniz570)

</div>

---

<div align="center">
  <sub>Copyright © 2026 Thiago Brandão. All architectural specifications, diagrams, and engineering implementations reserved.</sub>
</div>
