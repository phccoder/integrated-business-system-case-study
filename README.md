# APC Integrated Business Systems (APCHub) — Case Study

[![PHP](https://img.shields.io/badge/PHP-8.4+-777BB4?logo=php&logoColor=white)](https://www.php.net)
[![Laravel](https://img.shields.io/badge/Laravel-13.31-FF2D20?logo=laravel&logoColor=white)](https://laravel.com)
[![Livewire](https://img.shields.io/badge/Livewire-4.x-fb70a9)](https://livewire.laravel.com)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)](https://www.python.org)
[![Vite](https://img.shields.io/badge/Vite-6.x-646CFF?logo=vite&logoColor=white)](https://vitejs.dev)

**An enterprise platform that unifies multi-branch financial operations, HR and biometric timekeeping, field marketing, IT asset management, and real-time collaboration into three interlocking systems.**

> *This is an engineering case study of a production-grade Laravel monolith deployed across multiple branch offices with on-premises biometric hardware integration.*

> **About this repository** — This is a *public case-study mirror* of a private, production
> codebase. Source code, credentials, and deployment specifics remain private; this document
> presents the product and the engineering behind it. Interested in a closer look? Open an
> issue or request a demo and we can walk through a live environment.

---

## Table of Contents

- [The Challenge](#the-challenge)
- [The Solution — Three Interlocking Systems](#the-solution--three-interlocking-systems)
- [Scale & Codebase Metrics](#scale--codebase-metrics)
- [Feature Highlights](#feature-highlights)
- [Technical Architecture](#technical-architecture)
- [Edge & Hardware Integration](#edge--hardware-integration)
- [Data Reconciliation & Automation](#data-reconciliation--automation)
- [Tech Stack](#tech-stack)
- [Security & Compliance](#security--compliance)
- [Deployment & Operations](#deployment--operations)
- [Mobile-First Design](#mobile-first-design)
- [Testing](#testing)
- [Key Engineering Decisions](#key-engineering-decisions)

---

## The Challenge

A multi-branch financial institution operating across multiple locations faced fragmented systems that impeded operational visibility and created manual overhead:

- **Disconnected data sources** — Legacy pension and ILV databases, standalone biometric time-attendance machines per branch, and paper-based field operations with no unified view.
- **Hardware fragmentation** — Dozens of ZKTeco and NGTeco fingerprint devices across branch offices, each requiring manual configuration and attendance extraction.
- **Field operations gap** — Marketing and saturation teams needed mobile-first tooling to log inquiries, campaigns, and saturation visits tied to a hierarchical geographic structure.
- **Asset visibility** — IT assets across all branches lacked centralized lifecycle tracking (procurement, assignment, maintenance, repairs, transfers).
- **Manual reconciliation** — Pension data migration from legacy systems required chunked processing with per-row fault isolation and auditable reconciliation.
- **Security & access control** — Strict role-based scoping by branch, office, and cluster with manager-subordinate hierarchies was required.

The organization needed a single platform that could:

- **Centralize operations** — loans, passbook/ATM releases, pensions, and administrative workflows in one audited system with role-based access per branch.
- **Automate timekeeping** — manage dozens of ZKTeco/NGTeco fingerprint devices across branch offices without sending technicians for every config change.
- **Connect the field** — enable marketing and field crews to log inquiries, campaigns, and saturation visits from a phone, tied to a shared Branch → Office → Municipality → Barangay → Purok geography.
- **Modernize the back office** — migrate 20+ years of legacy pension data and keep daily reconciliation auditable.

---

## The Solution — Three Interlocking Systems

| System | Purpose | Implementation |
|---|---|---|
| **1. Web Application (APCHub)** | Central ERP unifying corporate, HR, marketing, inventory and asset management, loans, ILV and pensions, chat, and tasks. | Laravel 13 · Livewire 4 · Alpine.js · Tailwind CSS 3 · PostgreSQL |
| **2. Desktop Hardware Tools** | Branch-level biometric device management with offline capability, compiled Windows binaries that bridge proprietary TCP protocols to the web API. | Python 3.13 · PyInstaller · customtkinter · pyzk |
| **3. Cloud Sync & Automation** | Delta-sync service, legacy data migration, CSV import pipelines, reconciliation auditors, scheduled jobs, and S3-backed backups. | Flask · Laravel Artisan Commands · AWS S3 · Scheduled Tasks |

---

## Scale & Codebase Metrics

| Metric | Count | Notes |
|---|---|---|
| **Migrations** | 298 | Spanning 2025–2026, covering core entities, asset management, performance evaluations, biometric fingerprint transfers, supply requests, and system extensions. |
| **Eloquent Models** | 141 | Namespaced by domain (AssetManagement, Marketing, Chat, Biometric, HR, Rental, Loans, CITD, ILV, and related modules). |
| **Livewire Components** | 122 | Across module directories; largest: Marketing (14), AssetManagement (14), Loans (12), HR (12), Rental (10), Inventory (9). |
| **Blade Views** | 359 | Including 26 asset specification partials, mobile-optimized layouts, and module-specific views. |
| **Controllers** | 66 | Web, API (including biometric agent endpoints), and module controllers. |
| **Artisan Commands** | 50 | Imports, migrations, audits, reminders, backups, and device utilities. |
| **Routes** | ~400 | Web, API, auth, channels, and console routes with deliberate ordering of custom routes before resource routes. |
| **Broadcast Events** | 16 | Real-time device telemetry, chat messaging, passbook releases, task workflow, and biometric command dispatch. |
| **Services / Middleware** | 28 Services, 16 Middleware | Middleware configured in `bootstrap/app.php`. Queue workers run via `php artisan queue:listen`. |
| **Seeders** | 23 | Including role and permission seeding, sample asset data, and system initialization data. |
| **Tests** | 130+ | Feature and Unit test classes covering RBAC, asset management workflows, biometrics, chat, rentals, and system behavior. |
| **Python Tools** | 7 | `local_agent`, `management_console`, `ZKTecoCentral`, `ZKTecoOnline`, `register_tool`, `fingerprint_reducer`, `rebuilt_id_bio`. |

---

## Feature Highlights

### Corporate Operations & Core ERP

- **APCHub System Portal** — Role-based landing page directing users to authorized subsystems based on assigned roles and permissions.
- **Kanban Task Board** — Hierarchy-scoped task management via `TaskAccessService`. Supports coordinators (up to three designated users with department and cluster scopes), department heads (Collection, CITD, Finance), cluster heads, branch managers, and self-assignment rules. Visibility is determined by organizational scope rather than broad permission flags. The board also ships sections, overdue indicators, workflow status buttons (restricted to reporter/admin), and daily/weekly/monthly repeating tasks with per-pair overdue deduplication.
- **Inventory Management** — Multi-office inventory with cross-office fulfillment, bulk actions, and ledger exports. Pending supply requests reserve stock immediately; requests are open to all users with an approval flow, dispatchable by any admin/inventory manager to any office, and carry an admin/inventory-manager cut-off window.
- **Asset Management (Mobile-First)** — 31 asset types with dedicated and shared detail tables, a three-step wizard form with deferred binding on specification fields, QR code generation, maintenance, repair, and transfer workflows, dashboard KPIs with indexed aggregates, and PDF exports, plus the newer Asset Assistance Requests workflow. Designed for field use on 320-pixel and larger viewports.
- **Passbook and ATM Release Management** — SLA-tracked dashboard with live collection index updates via broadcasting. Requesting-branch users can now cancel passbook requests.
- **Customer Ledger & Loans** — Real-time loan account views, transaction history, and absolute balance calculations. Quick-assign lets managers bill existing tenants without creating duplicates, and transient rental stays are billed by elapsed time.
- **ILV & Pension Processing** — Initial Loan Voucher encoding with cross-checks against GSIS and Old-Age pensioner data. PostgreSQL pg_trgm powers fuzzy full-name search. Separate ILV database connections maintain data boundaries. Verifier codes are generated as Initials + VDA/DA + YYMM + monthly sequence; the encoder wizard now carries requirement status and proof-of-requirements uploads; review modals auto-refresh and display Verified @ / Verifier Code; cluster-skip is parameter-based; CITD returns approved requests to the cluster head.
- **Leave Management** — Accrual tracking, leave balances, shared calendars, and approval workflows. Leave credits accrue from the hire anniversary and prorate daily through the current date; the cycle reset date is configurable from the admin System settings; approvals carry manager and date-range handling; Saturday filing is supported; admin/HR can edit requests with unrestricted leave types; per-employee printable leave balance statements exist; `leave:revert` restores previously approved state.
- **Internal Chat** — Real-time messaging with image sharing, reactions, read receipts, and presence channels; row actions consolidated into a shared ellipsis menu.
- **Public Loan Document Generator** — Throttled guest form generating branded DOMPDF loan documents.

### Marketing & Field Sales (Mobile-Optimized)

- **Marketing Dashboard** — Conversion rates, branch efficiency, and office KPIs with drill-downs and cached analytics with a 60-second time-to-live, now running on raw aggregate expressions for stable office/encoder figures.
- **Client Inquiries** — End-to-end lead pipeline with encoder-to-assigned-to-credited flow and a two-level checker workflow, with mobile-first list/UX improvements and a compacted inquiry-monitoring table.
- **Field Saturation** — Mobile-first ground-crew logging with GPS coordinates and photo uploads for house-to-house visits.
- **Campaigns & Promotions** — Campaign lifecycle tracking, file-check verification, and conversion metrics.
- **Agent Management & Clusters** — CRG agent distribution across branches, clusters, and territories. The Cluster Portal is restricted to users with `admin` or `marketing-head` roles.
- **Location Hierarchy** — Shared five-level geography: Branch → Office → Municipality → Barangay → Purok, reused across modules.
- **Comprehensive Reports** — Unified analytics with 12 filters, 6 tabs, and CSV exports.

### HR, People Operations & Evaluations

- **My Attendance** — Employee self-service for biometric punches, shift history, and discrepancy flags, including late-arrival flags, work order requests, opt-in rest days, admin corrections, and department/cluster-scoped export filters.
- **201 Files** — Digital employee repository with comprehensive fields, contracts, validations, background checks, separation-type handling, and PDF export.
- **Job Applications Portal** — Public career funnel with 2×2 professional photos, digital signatures, and automatically generated candidate PDF profiles.
- **Trainee Evaluations** — Quantitative onboarding scoring with monthly-anniversary reminders.
- **Quarterly Performance Evaluations** — Hierarchy-scoped workspace with strict enforcement: exactly one evaluation per evaluatee per quarter via a unique database constraint. HR can assign evaluators (assignments are filterable and exportable); evaluator resolution follows a defined chain (Branch Manager, fallback to Cluster Head if none; Cluster Heads evaluated by Operation Manager, otherwise HR-only). Includes an HR-exclusive Company Rules & Regulation rating folded into the computed final average, percentage, and qualitative rating. Supports card and list views, HR inline rating modal, and CSV/PDF exports. Superseded evaluations are archived.
- **Memorandums & Team Conduct** — Internal distribution, error reports, and progressive disciplinary records.

### Administration, Infrastructure & Biometrics

- **Biometrics Manager** — Central console monitoring remote devices with live connected, syncing, and disconnected states driven by Python agents and WebSocket broadcasting; devices can now be deleted from the manager, and central biometric profiles can be linked to employees with duplicate rejection.
- **Branch Hierarchy** — Multi-tier manager relationships with recursive subordinate resolution for scope enforcement; admin/HR access guards.
- **Users & Permissions** — Custom role-based access control with ~111 permission slugs across 18 groups (Inventory, Management, Chat, Biometrics, Attendance, HR, Marketing, Rental, Collections, CITD, ILV, Loans, Tasks, Leave, Finance, Asset Management, External Inventory, and Suggestions).
- **System Control Panel** — Global configurations and department-level tuning (e.g., leave cycle reset date, performance evaluation cut-offs).
- **Server Health Monitor** — Storage, memory, and database-backup validation dashboard.
- **System Activity Logs** — Immutable audit trail via `LogsActivity` trait and `GlobalActivityLogger` middleware. Captures model type, identifier, action, IP address, user agent, status, and details. Activity logs are retained for 90 days with scheduled pruning.
- **Biometric Fingerprint Transfers** — Fingerprint template transfer tracking between devices and users.

---

## Technical Architecture

### Backend Core

- **Framework**: Laravel 13.31 on PHP 8.4+
- **Full-Stack Reactivity**: Livewire 4 with `#[Layout('layouts.app')]` pattern across module components
- **Client State**: Alpine.js 3.x with collapse and focus plugins; the Trix editor is lazy-loaded via `import('trix')` inside the Alpine `trixEditor` init; tom-select stays static
- **Assets**: Vite 6 with Tailwind CSS 3.4, PostCSS, and Autoprefixer
- **Queues**: Database driver (development uses `php artisan queue:listen --tries=1`)
- **Broadcasting**: Laravel Reverb (development) or Pusher (production) via Laravel Echo

### Custom Role-Based Access Control

The system implements a custom RBAC model (separate from package-based solutions) for precise organizational scoping:

```php
// Core methods on User model
hasPermissionTo($permission)  // Merges role and direct permissions
hasAnyRole($roles)            // Matches pipe or comma-separated slugs and names
hasGlobalAccess()             // Grants access for admin, inventory-manager, auditor
getAllSubordinateIds()        // Recursively traverses manager hierarchy
```

- **Pivots**: `role_user` and `permission_user` matching on `slug` or `name`
- **Hierarchies**: Cluster Head → Branch Manager → Branch Assistant, with recursive resolution
- **Task Board**: `TaskAccessService` derives view and assign rights from hierarchy plus `task_coordinators` (maximum 3) with `task_coordinator_scopes` (departments and clusters)
- **Office Scoping**: Users without `manage-assets` permission are restricted to their assigned `office_id`. Global access is granted to authorized managers. Scoping is enforced in query builders and re-validated on each request.

### Middleware Stack (`bootstrap/app.php`)

| Middleware | Purpose |
|---|---|
| `HandleAjaxAuthenticationRedirect` | Returns 401 JSON for expired AJAX sessions |
| `CheckIfUserIsSoftDeleted` | Blocks access for soft-deleted users |
| `EnsurePasswordIsChanged` | Forces password change when required |
| `VerifySessionFingerprint` | Session hijack protection based on User-Agent |
| `AddSecurityHeaders` | Applies security headers (nosniff, X-Frame-Options SAMEORIGIN, HSTS, Permissions-Policy, strips X-Powered-By) |
| `GlobalActivityLogger` | Audits POST, PUT, PATCH, and DELETE mutations |
| `AuthenticateBiometricAgent` | Authenticates biometric agents via `X-Biometric-Key`, Bearer token, or `api_key` |
| `CheckSystemStatus` | Enforces maintenance mode via `Setting('site_maintenance')` |

### Real-Time Layer

- **Channel Authorization**: Bypasses Eloquent in `routes/channels.php` using `DB::table()` to avoid relationship caching in real-time authorization checks
- **Private Channels**: `conversation.{id}`, `biometric.device.{officeId}`, `App.Models.User.{id}`
- **Presence Channels**: `chat`
- **Broadcasting Surfaces**: `biometrics-status`, `passbook-releases`
- **Events** (16 total, primarily `ShouldBroadcastNow`): `DeviceCommandDispatched`, `BiometricDeviceStatusUpdated`, `MessageSent`, `PassbookReleaseUpdated`, and chat events for messages, reactions, and read receipts

### Data Layer

- **Primary Database**: PostgreSQL (production); SQLite (local development)
- **Legacy Connections**: `mysql_legacy` (legacy pension database) and separate `DB_ILV_*` connection for the modern ILV module
- **Key Patterns**:
  - `offices` table uses custom primary key `OfficeID` — all relationships must explicitly reference this key
  - `biometric_records` has composite unique index on `[biometric_device_id, device_user_id, timestamp]`
  - `DeviceLog` has `$timestamps = false` and manages `created_at` via model boot events
  - `logs` table powers immutable activity auditing (90-day retention via scheduled pruning)
  - `performance_evaluations` has unique constraint on `(period, evaluatee_id)` enforcing one evaluation per quarter; superseded evaluations are archived to `performance_evaluations_archive`
  - pg_trgm extension supports fuzzy matching for pensioner searches
  - Biometric PIN normalization: `ltrim($id, '0') ?: '0'` applied consistently across backend and edge agents

---

## Edge & Hardware Integration

### Branch Desktop Tooling (Python)

A suite of PyInstaller-compiled, windowed binaries that interact directly with fingerprint hardware over the LAN:

- **Headless background agent** — a single-instance daemon (Win32 mutex) that polls the backend for commands, pushes attendance, auto-recovers the device, and **self-updates its own binary**.
- **Adaptive polling** — 60s during peak windows, 600s off-peak, interrupted instantly when a WebSocket command arrives.
- **A "universal" hardware adapter** — one adapter handles both major device vendors, including hand-packing proprietary protocol buffers where the standard library breaks. Device discovery falls back to a 100-worker parallel sweep of local subnets.
- **Trust-but-verify writes** — users are pushed, re-read, and count-verified; failed PINs retried with hardware cooling delays to protect device flash memory.
- **Management console GUI** — a dual-pane *Live Cloud vs Local Hardware* sync dashboard with a 10-finger enrollment grid, device settings editor, and an in-app terminal.
- **Fully offline device manager** — a CSV-master tool with upload/harvest arrows, template backup/restore, encoding selectors, and de-fragmentation of a broken vendor read path.
- **Safety discipline** — CSV backups before destructive operations, device disable/enable around bulk changes, and crash reports posted back to the server.

### Cloud Branch-Sync Service (Flask)

- Authenticated delta-sync hub for branch PCs: a client posts a file manifest, the server diffs by size + mtime, and streams back only what's missing.
- Every sync is **mirrored to off-site object storage** as the durable store — local disk is only a cache.
- A manager dashboard drives update distribution, force-sync queues, smart pulls, and full-branch downloads.

### Data Migration & Reconciliation (Laravel)

- **Legacy migration** — tens of thousands of rows from the legacy pension DB (including old DBF tables) into the modern schema: chunked processing, per-row fault isolation, and status normalization.
- **CSV import pipelines** with real-world repair logic — encoding repair, suffix-aware name parsing, misplaced-column realignment, and scientific-notation phone repair.
- **Reconciliation audits** — e.g., a deposit-ledger auditor that reconstructs balances from transactions and fails the build on drift.

---

## Data Reconciliation & Automation

- **Scheduled jobs** — device health monitoring (`devices:check-status`, every minute), device-log pruning to the latest 1000 records per device (daily), birthday notifications (daily 07:00), evaluation reminders (daily 08:00), task overdue notifications (hourly, deduped per task/user pair), recurring task roll-forward (daily 00:05), performance reminders (daily 08:15), error-log reminders (daily 08:30), pending-leave reminders (daily 09:00), rental invoice generation (daily 01:00), database backup (daily 02:30), audit-log retention (daily, 90 days), expired app-number reservations cleanup (hourly), and failed-queue monitoring/pruning.
- Automated late-arrival offense reports exist but are currently disabled from the schedule; they remain runnable manually.
- Queue reliability: failed-job monitoring and pruning are scheduled hourly/daily.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| Backend | PHP 8.4+ · Laravel 13 · Livewire 4 · Artisan (50 commands) |
| Frontend | Blade · Alpine.js · Tailwind CSS 3 · Vite 6 · Tom Select · Chart.js |
| Data | PostgreSQL · SQLite (dev) · pg_trgm · legacy MySQL/DBF imports |
| Real-time | Pusher (prod) · Laravel Reverb (dev) · Laravel Echo |
| Queues | Database-driven queue workers |
| Edge hardware | Python 3.13 · PyInstaller · customtkinter · pyzk · ZKTeco/NGTeco devices |
| Automation | Flask (branch sync) · AWS S3 (backups) · scheduler |
| Ops | Docker (agent container) · bash deploy script · GitHub Actions |

---

## Security & Compliance

- **Custom two-factor authentication** (no third-party package; every user — privileged roles included — can opt out of 2FA).
- Registration disabled; throttled login and public forms.
- **Session fingerprinting** (logs out on User-Agent change), **security headers** on every response, and **soft deletes** on users.
- **Forced password change** enforcement via middleware, plus custom 2FA columns (`two_factor_code`, `two_factor_expires_at`) on `users`.
- Middleware chain enforced in `bootstrap/app.php`: global activity logger, password-change enforcer, fingerprint verifier, soft-delete guard, security headers, AJAX-aware auth redirects, biometric-agent authentication, and system-status enforcement.
- Biometric agents authenticate to the API with per-device API keys.
- Recent hardening: Symfony 8.1 framework/mailer/routing packages patched past security advisories (task output injection via concurrency process, ReDoS in header parsing), DomPurify bumped past a critical advisory, and lazy-loaded Trix sanitization for rich-text content.

---

## Deployment & Operations

- Host: AWS EC2 Ubuntu, app at `/var/www/apcinventory`, served by nginx + php-fpm (workers run as `www-data`). WebSocket via Reverb (dev) / Pusher (prod).
- Database: PostgreSQL on `127.0.0.1:5432`, database **`laravel_apc`**, application role **`apc_app`**. Separate `DB_ILV_*` connection for the modern ILV module; `mysql_legacy` for the legacy pension database.
- Production runs branch **`master`**; remote is `github.com/phccoder/APCInventory`. `origin/main` and `origin/master` are kept identical.
- `deploy.sh`: `git stash → pull origin master → stash pop → composer install --no-dev → npm install && npm run build → config:cache + route:cache + view:cache`. The script has **no `set -e`**, so a failed `php artisan migrate --force` does not abort it — the migrate output must be read manually.
- Static assets cached at nginx per the Deployment section (hashed `/build/assets/*` files immutable; self-hosted fonts immutable; un-hashed `/img/` max-age 1M; hero video 7d).
- CI (`.github/workflows/ci.yml`) runs four independent jobs: `test` (php artisan test against PostgreSQL 16 service container), `code-style` (Pint over an explicit file list), `build` (npm ci && npm run build), and `security` (Gitleaks, composer audit, npm audit wrapper).

---

## Mobile-First Design

Mobile-first is a design requirement in this project, not a phase: every new UI and every modified UI is designed and implemented mobile-first, starting at approximately 320px and progressively enhancing for tablets, laptops, and large desktops.

- **Breakpoints**: base styles are mobile; `sm:`/`md:`/`lg:`/`xl:`/`2xl:` enhancements only where needed. Prefer `w-full`, `grid-cols-1`, `flex-col`, compact spacing; expand to multi-column layouts progressively.
- **Dynamic viewport units**: `min-h-dvh` / `h-dvh` for full-height panels, drawers, and empty states — never `100vh`.
- **Fluid type/spacing**: `clamp()` for values that must scale smoothly; avoid breakpoint-only nudges for single-step font-size changes.
- **Touch-friendly**: minimum effective target approximately 44×44px (`min-h-11 min-w-11`); full-width controls for important mobile actions; stacked action bars (`flex-col sm:flex-row`).
- **Tables**: not forced into horizontal scrolling by default; responsive card/list layouts, condensed tables, expandable rows/details for wide datasets.
- **Modals**: near-full-screen on mobile for complex forms; scrollable bodies; primary/cancel actions visible and reachable.
- **Dashboards**: KPI cards stack on mobile (`grid-cols-1 sm:grid-cols-2 xl:grid-cols-4`); charts simplified for small screens; summary numbers above complex charts.
- **Asset Management**: field workflows prioritized (search, identification, QR, details, status, office, assignment, maintenance, repairs, transfers, primary actions); asset lists favor cards over wide tables.
- **Marketing**: inquiry creation, lead updates, saturation/field visits, campaigns prioritized for phone use.

---

## Testing

- PHPUnit only (no Pest/ParaTest); `composer test` runs `config:clear && php artisan test` (final verification only).
- `phpunit.xml` targets PostgreSQL (`DB_HOST=127.0.0.1`, `DB_PORT=5432`, `DB_DATABASE=apcinventory_test`); override `DB_HOST`/`DB_PASSWORD` via environment when needed.
- `TestCase.php` calls `$this->withoutVite()` in `setUp()` — tests never require built assets.
- Feature tests touching uploads/files must call `Storage::fake('public')`.
- During iteration prefer the smallest relevant scope: `php artisan test tests/Feature/AssetIndexSearchTest.php`, `--filter=AssetIndexSearchTest`, or `vendor/bin/phpunit --filter='AssetIndexSearchTest::test_method'`.
- Database setup is the main cost; keep PostgreSQL on `127.0.0.1` and reuse the existing test database.

---

## Key Engineering Decisions

- **Custom RBAC** — built on `role_user` / `permission_user` pivots with slug/name matching rather than adopting a package; hierarchy-aware scopes via `getAllSubordinateIds()`; task visibility via `TaskAccessService`.
- **Office scoping** — branch staff without `manage-assets` are pinned to their `office_id`; enforced in query builders and re-checked per request, not only in `mount()`.
- **Asset wizard reliability** — failing steps must be reachable; `save()` maps the earliest erroring field to its step via the private `STEP_FIELDS` map and dispatches `asset-form-goto-step`.
- **Deferred spec binding** — all spec text/number inputs use `wire:model.blur`; only the four selects and date pickers stay live.
- **Cached dashboard analytics** — Marketing `MainDashboard` computed props and render-time aggregate blocks use `Cache::remember()` with a private `rememberAnalytics()` helper; TTL `config('app.dashboard_cache_ttl')` (default 60s), key includes all filter params and a version segment that must be bumped on payload-shape changes.
- **Inventory availability** — `inventory_summary_view` is the single source of stock availability; pending supply requests reserve stock immediately and are released on reject/delete.
- **Leave accrual** — hire-date-based accrual via `User::calculateLeaveCreditsUsing()`; cycle reset from admin System setting.
- **Biometric identity** — `ltrim($id, '0') ?: '0'` normalization across backend and edge agents; composite unique index on biometric records.
- **Real-time auth** — channel authorization bypasses Eloquent via `DB::table()` in `routes/channels.php`.
