# CPD Alerts: Real-Time Major Incident Notification System

- **Role:** Sole Software Architect & Developer
- **Status:** Proprietary / Closed Source
- **Platform:** Cross-platform (macOS, Windows 10/11)

---

## System Overview

CPD Alerts is a high-availability monitoring and notification platform that continuously watches the Chicago Police Department's password-protected Major Incident Notifications page and dispatches real-time alerts to broadcast newsroom subscribers via email and SMS. The system runs 24/7 unattended, detects new incidents and amendments to existing posts within seconds, and delivers schedule-routed notifications to different recipient groups based on time-of-day shift coverage. Designed for production newsroom use, the platform survives network outages, browser crashes, and disk pressure events while preserving notification integrity and avoiding duplicate sends.

---

## Tech Stack

| Category | Technologies |
|----------|--------------|
| **Core Language** | Python 3.9+ |
| **Browser Automation** | Selenium WebDriver, Chrome/Chromium, webdriver-manager |
| **Anti-Detection** | Custom stealth layer (JS injection, navigator/screen/plugin overrides, UA rotation) |
| **Data Layer** | SQLite (version history, notification ledger, SMS cost tracking) |
| **Content Diffing** | SHA-256 hashing, `difflib` with HTML-highlighted diff rendering |
| **Configuration** | YAML with `${VAR}` environment-variable resolution and schema validation |
| **Email** | SMTP (TLS) with HTML/plain multipart and priority headers |
| **SMS** | Twilio REST API with GSM-7 normalization and segment-aware cost tracking |
| **Logging & Observability** | Loguru (structured logging, daily rotation, configurable retention) |
| **Scheduling** | `schedule` library for weekly digest dispatch; in-process loop for scrape cadence |
| **Distribution** | PyInstaller (single-file Windows executable), GitHub Actions build pipeline |
| **Timezone Management** | `pytz` (UTC storage, Chicago/client-zone display, DST-aware) |

---

## Key Challenges Solved

### Bot-Resistant Authenticated Scraping
Built a layered stealth system to maintain reliable access to a credentialed site that actively profiles automation:
- **Navigator-property masking** removes the `webdriver` flag and spoofs `hardwareConcurrency`, `deviceMemory`, plugin lists, and language properties via JS injection on every page load
- **Browser fingerprint randomization** cycles user-agent strings, window dimensions, and Chrome launch flags
- **Persistent profile reuse** preserves session cookies and login state across browser restarts using a dedicated Chrome user-data directory
- **Session-aware authentication** detects existing logins and skips redundant credential submission, reducing detection surface

### Long-Running Browser Stability
A naïve persistent browser leaks memory; a per-check launch is too slow and load-spiky. The system blends both:
- Single Chrome instance held open across check cycles for sub-second scrape latency
- Periodic restart every 3 hours **or** 120 checks (whichever first) to bound memory and clear accumulated state
- Pre-flight ChromeDriver verification before quitting the existing session — if the new driver can't be obtained, the working session is preserved
- Cached ChromeDriver fallback under `~/.wdm/` for offline restart during network outages

### Network Outage Resilience
A production crash on a Windows EXE deployment during a brief upstream outage drove a comprehensive resilience overhaul:
- **Network-aware retry strategy**: 60s/120s waits for connectivity errors versus quick retries for non-network failures
- **Outage tracking state machine** records start time, failed-check count, and error samples; emits a recovery email with duration and diagnostic samples once the network returns
- **Smart restart skip** keeps the existing browser alive when the network is down rather than crashing on a doomed driver download
- **Email suppression during outage** avoids piling up admin error emails that would fail anyway, reducing noise and inbox flooding
- **Pre-shutdown connectivity wait** holds open up to 5 minutes for the network to recover so the admin shutdown notification can actually be delivered

### Content Versioning with Update Detection
CPD posts are routinely amended hours after initial publication; subscribers need to see *what changed* without re-receiving content they've already read:
- **SHA-256 content hashes** computed over a stable subset of fields (heading, body, tags) and stored per version, with `UNIQUE(post_id, content_hash)` preventing duplicate version rows
- **Significance threshold** filters trivial edits (whitespace, single-character typo fixes) so they don't trigger re-notification
- **HTML diff renderer** colors added text green and removed text red across heading, body, and tags using `difflib`, surfacing both the current version and the prior history in update emails
- **Diff-only SMS mode** sends only the changes for UPDATE alerts, cutting per-message segment counts and Twilio cost by 50–70%

### Multi-Channel Notification Pipeline
A unified pipeline handles email and SMS with different rendering, delivery, and cost characteristics:

```
Posts → AlertProcessor → NotificationService → AlertGrouper → Email/SMS Adapters
```

- **Schedule-based routing** dispatches to AM (01:30–18:30 Chicago) or PM (18:30–01:30) recipient lists based on the local clock, with per-recipient SMS-vs-email classification at parse time
- **Recipient-set grouping** batches alerts going to identical recipient tuples into a single message, minimizing SMTP/Twilio API calls
- **Unified template engine** renders HTML emails and GSM-7-safe SMS from a single alert model, with explicit Unicode-to-GSM normalization (non-breaking spaces, smart quotes, em dashes) to avoid silent UCS-2 segment doubling
- **Notification ledger** in SQLite (`notified_at` per version) prevents re-sending alerts across application restarts

### Crash & Disk-Pressure Escalation
Operators need to know *immediately* when monitoring stops, not when they happen to glance at the dashboard:
- **Three-layer shutdown detection** — POSIX signal handlers (SIGINT/SIGTERM), top-level exception handlers, and `atexit` fallback — guarantees a notification fires regardless of how the process dies
- **Severity-tiered admin alerts**: clean shutdown is silent (or email-only by config), unexpected shutdown sends both **email + SMS** to the admin with the exception type, message, and full traceback
- **Disk-space monitor** watches free space on the volume hosting the SQLite state database with an `ok → low → critical` state machine, 0.5 GB hysteresis to prevent flapping near thresholds, and a configurable re-notify cadence so the operator is reminded every N hours until space is reclaimed

### Cost Observability for SMS
Twilio's per-segment pricing means alert volume directly impacts operating cost; without tracking, cost regressions go unnoticed for months:
- **Per-message cost ledger** records `message_sid`, segment count, recipient, alert type, and the post IDs included in grouped messages
- **Weekly cost digest email** summarizes usage trends, average segments per alert type, top recipients, and projected monthly spend
- **Billing-cycle awareness** lets the operator query costs aligned to the carrier's billing month rather than calendar boundaries

---

## Architecture

```
┌────────────────────────────────────────────────────────────────────┐
│                       Configuration Layer                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌────────┐ │
│  │  YAML Parser │  │ Env Resolver │  │  Validator   │  │Schedule│ │
│  │              │  │  (${VAR})    │  │  (Pydantic-  │  │ Parser │ │
│  │              │  │              │  │   like)      │  │ AM/PM  │ │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  └────┬───┘ │
│         └─────────────────┴─────────────────┴───────────────┘     │
└────────────────────────────────┬───────────────────────────────────┘
                                 ▼
┌────────────────────────────────────────────────────────────────────┐
│                          Monitor Loop                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌────────┐ │
│  │   Browser    │  │   Network    │  │     Disk     │  │Shutdown│ │
│  │   Lifecycle  │  │   Outage     │  │    Space     │  │Notifier│ │
│  │  (3hr/120ck) │  │   Tracker    │  │   Monitor    │  │(3-tier)│ │
│  └──────────────┘  └──────────────┘  └──────────────┘  └────────┘ │
└────────────────────────────────┬───────────────────────────────────┘
                                 ▼
┌────────────────────────────────────────────────────────────────────┐
│                         Scraping Layer                             │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │                  Selenium Stealth Stack                      │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌─────────────────┐    │  │
│  │  │ Anti-        │  │  User-Agent  │  │  Human          │    │  │
│  │  │ Detection    │  │  Rotation    │  │  Simulator      │    │  │
│  │  │ (JS inject)  │  │              │  │                 │    │  │
│  │  └──────────────┘  └──────────────┘  └─────────────────┘    │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                │                                   │
│                                ▼                                   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐ │
│  │     Auth     │  │   Content    │  │      Post Parser         │ │
│  │   Handler    │  │  Extractor   │  │  (timestamps, IDs, tags) │ │
│  └──────────────┘  └──────────────┘  └──────────────────────────┘ │
└────────────────────────────────┬───────────────────────────────────┘
                                 ▼
┌────────────────────────────────────────────────────────────────────┐
│                       State & Versioning                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌────────┐ │
│  │   Content    │  │   Version    │  │ Notification │  │   TZ   │ │
│  │   Analyzer   │  │   Manager    │  │   Tracker    │  │Convert.│ │
│  │  (SHA-256)   │  │  (history)   │  │   (ledger)   │  │ (UTC)  │ │
│  └──────────────┘  └──────────────┘  └──────────────┘  └────────┘ │
│                                │                                   │
│                                ▼                                   │
│         ┌────────────────────────────────────────────────┐         │
│         │       SQLite (posts, post_versions,            │         │
│         │        sms_costs, app_state migrations)        │         │
│         └────────────────────────────────────────────────┘         │
└────────────────────────────────┬───────────────────────────────────┘
                                 ▼
┌────────────────────────────────────────────────────────────────────┐
│                     Notification Pipeline                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌────────┐ │
│  │    Alert     │  │    Alert     │  │   Template   │  │  Diff  │ │
│  │  Processor   │  │   Grouper    │  │    Engine    │  │ Render │ │
│  │ (new/update) │  │ (recipients) │  │ (HTML + SMS) │  │ (HTML) │ │
│  └──────────────┘  └──────────────┘  └──────────────┘  └────────┘ │
│                                │                                   │
│                                ▼                                   │
│  ┌──────────────────────────┐    ┌──────────────────────────────┐ │
│  │      Email Adapter       │    │       SMS Adapter            │ │
│  │  • SMTP/TLS              │    │  • Twilio REST API           │ │
│  │  • HTML multipart        │    │  • GSM-7 normalization       │ │
│  │  • Priority headers      │    │  • Segment-aware costing     │ │
│  └──────────────────────────┘    └──────────────────────────────┘ │
└────────────────────────────────┬───────────────────────────────────┘
                                 ▼
┌────────────────────────────────────────────────────────────────────┐
│                    Observability & Reporting                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌────────┐ │
│  │   Loguru     │  │  SMS Cost    │  │   Weekly     │  │ Admin  │ │
│  │   Rotating   │  │   Tracker    │  │   Digest     │  │ Email/ │ │
│  │     Logs     │  │   (ledger)   │  │  Generator   │  │  SMS   │ │
│  └──────────────┘  └──────────────┘  └──────────────┘  └────────┘ │
└────────────────────────────────────────────────────────────────────┘
```

### Data Flow

1. **Configuration Load**: YAML is parsed, `${VAR}` references are resolved against the process environment, and the merged tree is validated against typed config models. Schedule definitions for AM/PM recipient routing are pre-computed into time-of-day predicates.
2. **Authenticated Scrape**: The persistent Chrome session is reused if alive; otherwise, the browser launches with stealth flags, JS overrides are injected on first page load, and credentials are submitted only if the session check fails. Article elements are extracted, parsed, and converted into `Post` objects with timezone-aware timestamps.
3. **Change Detection**: Each post's content is hashed with SHA-256 over a stable field subset. The hash is compared against the most recent stored version; mismatches generate an `UPDATE` alert, brand-new `post_id` values generate a `NEW` alert, and trivial edits below the significance threshold are recorded silently.
4. **Alert Routing & Grouping**: Alerts are matched to AM/PM recipient lists based on the current Chicago-time clock. Alerts sharing identical recipient tuples are coalesced into single messages. Email and SMS recipients are split, and the template engine renders channel-appropriate output (HTML diff for email, GSM-7 plain text or diff-only for SMS).
5. **Delivery & Ledgering**: Email is sent via SMTP/TLS; SMS via Twilio with segment-aware cost capture. Successful sends update the `notified_at` column on the corresponding version row, ensuring no duplicate dispatch on subsequent scrape cycles or restarts.
6. **Observability**: Every cycle writes structured logs with daily rotation. SMS sends append rows to a dedicated cost ledger consumed by the weekly digest generator, which emails a summary with trends and projections to admin recipients.

---

## Design Principles

- **Notification Integrity Over Convenience**: The notification ledger and per-version `notified_at` are the source of truth — if delivery fails, the alert remains unsent and is retried next cycle, but a successful send is never duplicated even across crashes and restarts.
- **Loud Failures, Quiet Success**: The system stays silent when healthy and aggressively escalates when not. Crashes page the admin via SMS with a full traceback; disk-pressure events nag every N hours until resolved; network outages emit a recovery report with diagnostic samples.
- **Defensive Against the Target Site**: External access is treated as adversarial — stealth flags, JS overrides, fingerprint randomization, session persistence, and human-timing simulation are layered to maintain reliable authenticated access to a site that actively detects automation.
- **Cost-Aware by Design**: Per-segment SMS pricing is a recurring operating expense, so the system tracks actual costs at send time, prefers diff-only updates to halve segment counts, and surfaces trends in a weekly digest before bills arrive.
- **Timezone Discipline**: All timestamps are stored as UTC with explicit offsets, converted to Chicago time only at the display boundary (emails, SMS, console). Migrations exist to backfill timezone information into legacy rows.
- **Production-First Distribution**: The Windows deployment ships as a single PyInstaller executable so non-technical operators can run, restart, and update the monitor without a Python toolchain — version metadata is auto-generated from a single source of truth at build time.

---

*Note: This repository serves as an architectural overview. The source code is proprietary and not publicly available.*
