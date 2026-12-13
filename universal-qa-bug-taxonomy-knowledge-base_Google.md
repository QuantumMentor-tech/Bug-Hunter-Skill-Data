# Universal QA & Software Bug Taxonomy Knowledge Base

**Purpose:** A researched, refined master reference of software defects, failure modes, and QA testing checklists across Websites, Desktop Apps, Mobile Apps, SaaS Platforms, Browser Extensions/Plugins, AI Chat Apps, AI Models (LLMs & SLMs), and Backend/CLI/SDK projects. Designed to be fed directly into any AI model to construct a reusable, installable QA Testing Skill (`SKILL.md` + modular rule files).

**How to Use This File for Skill Creation:** Feed this document to your target AI model alongside your preferred skill format. The structure is already modularized into a **Universal Baseline (Module 0)**, **Project-Type Modules (Modules 1–8)**, and a **Skill Architecture Blueprint (Module 9)** so a coding agent can automatically detect or ask for the project type and load only the relevant defect rules.

---

## Module 0: Universal Defect Taxonomy (Applies to All Projects)

Every software project—regardless of platform—must be audited against these baseline categories before running platform-specific checks.

### 0.1 UI, UX & Visual Rendering Defects
Visual defects are frequently missed by unit and E2E tests because automated scripts inspect the DOM rather than visual perception.

| Defect Type | What the QA Agent Should Check |
| :--- | :--- |
| Typography & Font Weight | Wrong font family/weight (e.g., Regular instead of SemiBold), line-height drift, missing fallback fonts, unrendered glyphs. |
| Color & Theme Contrast | Off-brand color tokens, WCAG contrast failures (<4.5:1 for body text, <3:1 for large text/UI icons), broken dark-mode inversions (dark text on dark surfaces). |
| Spacing, Padding & Alignment | Inconsistent margins/padding across sibling cards, misaligned baselines, uneven grid gutters, elements touching container edges. |
| Z-Index & Layering Conflicts | Dropdowns, tooltips, or sticky headers rendering behind adjacent elements or modals; overlapping fixed banners. |
| Text Overflow & Truncation | Long strings, user-generated names, or translated text breaking layouts, clipping outside buttons/cards, or lacking ellipsis/wrapping. |
| Missing Interaction States | Interactive elements missing distinct `hover`, `focus`, `active/pressed`, `selected`, `loading`, or `disabled` visual states. |
| Empty, Loading & Error States | Missing loading skeletons/spinners for async blocks, blank screens on empty data (no guidance CTA), or raw stack traces/Lorem Ipsum in UI. |
| Media & Icon Rendering | Blurry raster assets on HiDPI/Retina screens, stretched/squashed aspect ratios, broken image placeholders, missing `alt` attributes. |

### 0.2 Interactive Controls, Buttons & Forms
- **Dead Clicks & Miswired Actions:** Buttons, icons, or CTAs that trigger no event, wrong routes, or console errors.
- **Double-Submission & Race Conditions:** Clicking submit/pay/save rapidly sends duplicate requests because buttons fail to disable or debounce while in flight.
- **Disabled Control Bypass:** Disabled buttons visually look active, or still fire handlers via keyboard (`Enter`/`Space`) or DOM manipulation.
- **Form Validation Gaps:** Missing client and server validation for empty fields, max length, special characters, emojis, SQL/script strings, or invalid email/phone formats; error messages that clear user input instead of preserving it.
- **Modals, Popovers & Drawers:** Failing to close on backdrop click or `Esc` key, failing to trap keyboard focus while open, or failing to return focus to the trigger element on close.
- **Destructive Actions:** Delete/revoke/reset actions executing immediately without a confirmation dialog, or proceeding even when "Cancel" is clicked.

### 0.3 Graphics, Canvas, SVG & Animations
- **Animation Jank & Performance:** Frame drops (<60fps), layout thrashing (animating `top`/`left`/`width` instead of GPU-composited `transform`/`opacity`), or sluggish transitions exceeding ~300ms for micro-interactions.
- **Motion Accessibility:** Ignoring OS-level `prefers-reduced-motion` settings for parallax, auto-playing carousels, or heavy transitions.
- **Layout Shift (CLS):** Async images, ads, web fonts, or late-injected banners shifting clickable buttons right as the user clicks.
- **Canvas / WebGL / Chart Issues:** Context loss on tab switch, blurry rendering due to ignoring `devicePixelRatio`, unclipped chart labels, or uncleaned `requestAnimationFrame` loops causing CPU spikes.

### 0.4 Core Functions, Business Logic & App Behavior
- **CRUD & State Synchronization:** Creating, editing, or deleting a record fails to update the UI immediately (stale cache/state) or reverts after page reload.
- **Multi-Step Workflow Integrity:** Wizards, onboarding, or checkout flows losing state when navigating backward, refreshing, or resuming mid-flow.
- **Numeric & Boundary Edge Cases:** Failures on `0`, negative numbers, floating-point precision (e.g., `0.1 + 0.2` in billing), extremely large values, empty arrays, or `null`/`undefined` fields.
- **Date, Timezone & Locale Bugs:** Off-by-one day errors near midnight UTC, Daylight Saving Time (DST) transitions, leap years, and hardcoded US date/currency formats.
- **Silent Failures & Infinite Spinners:** Network timeouts or 500 errors swallowed silently in `catch` blocks, leaving the UI stuck in a permanent loading state.
- **Memory & Resource Leaks:** Unremoved event listeners, unclosed WebSockets/timers, or growing in-memory caches during prolonged sessions.

### 0.5 Accessibility (WCAG Baseline)
- **Keyboard Navigation:** Full app unusable via `Tab`, `Shift+Tab`, `Enter`, `Space`, and arrow keys; invisible focus rings or keyboard focus traps.
- **Screen Reader Semantics:** Missing `<label>` associations on inputs, clickable `<div>`s instead of `<button>`/`<a>`, missing ARIA live regions for dynamic error/status alerts, and broken heading hierarchy (`h1` → `h2` → `h3`).

### 0.6 Baseline Security & Observability
- **Session & Auth Handling:** Expired sessions failing to redirect cleanly (or failing to return the user to their original route after re-login).
- **Error Leakage:** Production 500 responses or UI error toasts exposing stack traces, SQL queries, file paths, or API keys.
- **Dependency Hygiene:** Outdated or vulnerable third-party packages (`npm audit`, `pip-audit`, etc.) and hardcoded secrets in source or client bundles.

---

## Module 1: Websites & Web Applications

Load this module when the target project is a static site, SPA (React/Vue/Angular/Svelte), SSR app (Next.js/Nuxt/Remix), or e-commerce web app.

### 1.1 Routing, Navigation & History
- Broken internal/external links (404s) and missing or unhelpful custom 404/500 pages.
- Direct deep-link URL access failing on SPAs (server returns 404 instead of serving `index.html`).
- Browser Back/Forward buttons breaking state, losing scroll position, or causing infinite redirect loops.
- URL query parameters and filter states lost on navigation or page refresh.
- Pagination, infinite scroll, and breadcrumbs desyncing when search or filters change.
- Missing HTTP → HTTPS redirects or `www` vs. non-`www` canonicalization issues.

### 1.2 Cross-Browser & Responsive Compatibility
- Layout, CSS Grid/Flexbox, or date-picker breakage across Chromium, Firefox, and Safari (especially iOS Safari `100vh` viewport height and sticky positioning bugs).
- Horizontal scrollbars appearing on mobile viewports (320px–430px) or tablet breakpoints (768px–1024px).
- Touch targets smaller than 44×44px on mobile web; hover-only menus inaccessible on touchscreens.

### 1.3 Web Security, Cookies & CORS
- **OWASP Web Risks:** Reflected/stored XSS, CSRF on state-changing endpoints, SQL/NoSQL injection, open redirects, and insecure direct object references (IDOR).
- **Cookies & Storage:** Auth tokens stored in `localStorage` (vulnerable to XSS) instead of `HttpOnly`, `Secure`, `SameSite` cookies; cookie banner or deletion bugs.
- **Headers & CORS:** Overly permissive `Access-Control-Allow-Origin: *` with credentials, missing CSP headers, or mixed-content (HTTP assets on HTTPS pages).

### 1.4 Web Performance & SEO
- Unoptimized images/bundles causing poor Core Web Vitals (LCP, INP, CLS); render-blocking third-party scripts crashing or freezing the page when a third-party CDN is slow.
- Missing `<title>`, meta descriptions, Open Graph tags, or canonical URLs.
- **Staging Leakage:** `noindex` robots directives or staging URLs accidentally shipped to production; deleted pages returning HTTP `200` (soft 404) instead of `404`.

---

## Module 2: Desktop Applications (Electron, Tauri, Native Windows / macOS / Linux)

Load this module when the target project is a desktop app built with Electron, Tauri, Qt, .NET/WPF, Swift/AppKit, or Rust/C++.

### 2.1 File System, OS Integration & Input Security
- **Path Traversal:** User-supplied file paths not sanitized (allowing `../../../etc/passwd` or `C:\Windows\System32\...`).
- **File Permissions & Validation:** App-created user data files readable by other local OS users; file imports trusting file extensions (`.pdf`) instead of inspecting magic bytes/content.
- **Command & Code Injection:** User input or IPC payloads reaching `eval()`, `Function()`, `exec()`, `spawn()`, `os.system()`, `CreateProcess`, or `ShellExecute`.
- **Electron/WebView Hardening:** `nodeIntegration: true`, `contextIsolation: false`, disabled `webSecurity`, or unvalidated IPC (`ipcMain.handle`) channels exposing privileged Node APIs to untrusted web content.

### 2.2 Platform-Specific Defects (Windows & macOS)
- **Windows:** Cleartext secrets stored in Registry keys instead of Windows Credential Manager; unquoted service paths; DLL hijacking opportunities; broken UAC privilege elevation prompts; backslash vs. forward-slash path bugs.
- **macOS:** Storing credentials outside macOS Keychain; missing or overly broad App Sandbox entitlements; Gatekeeper/notarization/code-signing failures; broken TCC system permission prompts (camera, microphone, screen recording, full disk access).
- **Linux:** Missing AppImage/Flatpak/Snap library dependencies, Wayland vs. X11 clipboard/tray icon failures.

### 2.3 Windowing, Display, Lifecycle & Resources
- **Multi-Monitor & HiDPI Scaling:** App opening off-screen after a secondary monitor is disconnected; blurry UI or clipped controls at 125%/150%/200% OS display scaling.
- **Lifecycle & Background State:** Minimize-to-tray, system sleep/wake recovery, single-instance lock failures (spawning duplicate processes), and unsaved-work prompts ignored on OS shutdown.
- **Offline & Disk Resilience:** App crashing when offline, failing to handle full disks or read-only directories, or unbounded log files exhausting disk space (missing log rotation).
- **Installers & Auto-Updates:** Broken silent upgrades, unverified/unsigned update binaries, orphaned background processes during uninstall, or corrupted local DB migrations between versions.
- **Accessibility & Masking:** Password fields visually masked but still exposed in cleartext via OS accessibility APIs.

---

## Module 3: Mobile Applications (iOS, Android, React Native, Flutter)

Load this module when the target project is a native iOS/Android app or cross-platform mobile app.

### 3.1 App Lifecycle & Interruptions
- **Backgrounding & Process Death:** App losing form state, crashing, or failing to restore navigation stack after being backgrounded, killed by OS memory pressure, or resumed hours later.
- **System Interruptions:** Incoming phone calls, SMS/push notifications, alarms, Siri/Assistant overlays, or split-screen/picture-in-picture mode freezing media, audio focus, or active transactions.
- **Orientation & Hardware Geometry:** Screen rotation (portrait ↔ landscape) resetting state or clipping UI; content hidden under notches, Dynamic Island, rounded corners, or bottom gesture bars (missing safe-area insets).

### 3.2 Input, Gestures & Mobile UI
- **Soft Keyboard Collisions:** On-screen keyboard covering active text fields or submit buttons; inability to dismiss keyboard; wrong keyboard type (`numeric`, `email`) for fields.
- **Gestures & Touch:** Swipe-back gestures conflicting with horizontal carousels or drawers; accidental double-taps; insufficient touch target sizes (<44pt iOS / <48dp Android).

### 3.3 Network, Offline & Device Resources
- **Network Volatility:** App crashing or hanging when switching Wi-Fi ↔ 5G, entering airplane mode, or experiencing high latency/packet loss; missing offline queue or retry banners.
- **Battery, Memory & Thermal:** Background polling loops, unstopped GPS/location listeners, or heavy animations causing rapid battery drain, thermal throttling, or OOM crashes on low-RAM devices.
- **Permissions Lifecycle:** App crashing when a user denies, selects "Only This Time", or later revokes Camera, Mic, Photos, Location, or Notification permissions in OS settings (must gracefully prompt with rationale and deep-link to Settings).

### 3.4 Mobile Security, Auth & Store Compliance
- **Local Storage:** Sensitive tokens stored in plain `SharedPreferences`/`UserDefaults` instead of Android Keystore / iOS Keychain; sensitive screens visible in OS app-switcher snapshots.
- **Biometrics & Deep Links:** Face ID / Touch ID / Fingerprint fallback failures; Universal Links / App Links failing when app is cold-started vs. warm-started.
- **Device & OS Fragmentation:** Breakage on older OS versions, foldable screens, accessibility font-scaling (Dynamic Type / Android Large Font overflowing buttons).

---

## Module 4: SaaS Platforms & Multi-Tenant Systems

Load this module when the target project is a B2B/B2C SaaS platform with workspaces, teams, roles, subscriptions, or public APIs.

### 4.1 Multi-Tenancy & Data Isolation (Highest-Risk SaaS Bugs)
Tenant context must be verified across every layer—not just checked as a UI filter.

| System Layer | Tenant Leak Pattern to Test |
| :--- | :--- |
| Auth & Org Switcher | Switching from Org A to Org B refreshes the page, but an in-flight or background request still sends Org A's token/tenant ID and renders Org A's data. |
| API Routes & Headers | Handler trusts a client-supplied `X-Tenant-Id` header or URL param without verifying the authenticated user's membership in that org. |
| Database Queries | Missing `WHERE tenant_id = ?` predicate (or missing Row-Level Security) on joins, exports, bulk actions, or soft-delete queries. |
| Cache & Search Indexes | Redis/CDN cache keys or Elasticsearch/vector indexes omit `tenant_id`, serving Org A's cached response or search results to Org B. |
| File/Object Storage | Predictable S3/GCS URLs or missing signed-URL scoping allowing cross-tenant file downloads. |
| Background Jobs & Webhooks | Async workers, scheduled reports, or email notifications executing with stale or missing tenant context. |

### 4.2 RBAC, Auth & Enterprise Access
- **Privilege Escalation:** Viewer/Member role able to call Admin-only API endpoints directly even when UI buttons are hidden (UI-only gating).
- **Access Revocation Lag:** Removed team members or downgraded roles retaining active JWT sessions, API keys, or webhook access until token expiry.
- **SSO / MFA / Invitations:** Broken SAML/OAuth callbacks, expired or reusable invite links, email-case sensitivity duplicates, and lockout loops on MFA recovery.

### 4.3 Billing, Subscriptions & Quotas
- **Plan Enforcement:** Users exceeding seat limits, storage caps, or API quotas without enforcement—or still blocked after upgrading.
- **Subscription Lifecycle Edge Cases:** Mid-cycle upgrades/downgrades (proration errors), failed payment dunning, expired trials, cancellation-at-period-end, and out-of-order or duplicate Stripe/payment webhooks (missing idempotency keys).

---

## Module 5: Browser Extensions & IDE / CMS Plugins

Load this module when the target project is a Chrome/Firefox/Edge extension (Manifest V3), VS Code/JetBrains extension, WordPress/Shopify plugin, or Figma/Obsidian plugin.

### 5.1 Browser Extensions (Manifest V3)
- **Service Worker Idle Suspension:** MV3 service workers terminate after ~30 seconds of inactivity; storing session state in global JS variables instead of `chrome.storage` causes the extension to "forget" the user or drop in-flight flows after a brief pause.
- **Content Security Policy (CSP) & Remote Code:** Attempting `eval()`, inline scripts, or dynamically fetching remote JS (prohibited in MV3 and a critical security flaw).
- **Host Page Collisions:** Content scripts leaking CSS styles into the host website (or host CSS breaking extension UI due to missing Shadow DOM isolation), or DOM selectors breaking on SPAs with dynamic routing.
- **Permissions & Update Breakage:** Adding a new required permission in an update silently disables the extension for all existing users until manual re-approval; requesting overly broad `<all_urls>` host permissions.
- **Cross-Context Messaging:** Unchecked `window.postMessage` listeners allowing malicious web pages to trigger privileged extension actions; unhandled `chrome.runtime.lastError` when tabs close mid-message.

### 5.2 IDE Extensions (VS Code, JetBrains) & CMS Plugins (WordPress, Shopify)
- **Startup & Activation Bloat:** Using eager activation events (`onStartupFinished`, `*`) instead of lazy activation, slowing host startup or running unintended background commands/processes on every launch.
- **Host Version & Ecosystem Conflicts:** Plugin crashing on upcoming host beta/RC versions, PHP/Node runtime mismatches, or conflicting with popular themes and sibling plugins (JS/CSS namespace collisions, hook priority clashes).
- **Cleanup & Rollback:** Failing to remove event listeners, database tables, cron hooks, or temporary files cleanly on deactivate/uninstall.
- **Package & Supply-Chain Hygiene:** Accidentally shipping source maps, secrets, unminified debug code, or obfuscated/unverified binaries inside the packaged `.vsix`/`.zip`.

---

## Module 6: AI Chat Applications & Agentic Web Apps

Load this module when the target project is a chatbot, copilot, RAG assistant, or multi-step AI agent web/mobile app. Grounded in the **OWASP Top 10 for LLM Applications (2025)** and **OWASP Top 10 for Agentic Applications**.

### 6.1 AI Security & OWASP LLM/Agentic Failure Modes
- **LLM01 — Prompt Injection (Direct & Indirect):** User input or untrusted retrieved data (web pages, PDFs, emails, DB records) hijacking system instructions via delimiter injection, roleplay, or encoding tricks (Base64, ROT13, Unicode homoglyphs).
- **LLM02 — Sensitive Information Disclosure:** Model leaking PII, API keys, other users' RAG documents, or training/context data in responses.
- **LLM05 — Improper Output Handling:** Rendering raw LLM Markdown/HTML without sanitization (causing XSS), or passing model-generated strings directly into SQL queries, shell commands, or `eval()`.
- **LLM06 — Excessive Agency & Unsafe Tool Use:** Agent calling the wrong API, executing destructive actions (deleting records, sending emails, making payments) without confirmation gates, or operating with over-privileged tool scopes.
- **LLM07 — System Prompt Leakage:** Model revealing hidden system instructions, internal tool schemas, or business secrets when probed.
- **LLM08 — Vector & Embedding (RAG) Weaknesses:** Cross-tenant vector retrieval leaks, poisoned embeddings, stale/outdated index chunks, or retrieving irrelevant chunks that cause grounded-looking fabrications.

### 6.2 Chat UI, Streaming & Orchestration Bugs
- **Streaming (SSE / WebSocket) Failures:** Mid-stream network drops leaving half-rendered tokens with no retry/resume; broken Markdown tables, unclosed code fences, or LaTeX flickering/crashing during incremental streaming; auto-scroll fighting the user when they scroll up to read earlier messages.
- **False Tool Success Claims:** A backend tool/API call fails or times out, yet the AI hallucinates and tells the user the action succeeded.
- **Context Window & Memory Bugs:** Long conversations silently truncating system instructions or critical earlier facts, hitting token-limit 400 errors with no graceful summarization/trimming, or leaking state across different chat threads.
- **Concurrency & Cancelation:** Sending a second message while the first is still streaming corrupts message order; clicking "Stop Generating" fails to abort the backend LLM request (wasting tokens/cost).
- **Guardrail Calibration:** Testing both **under-refusal** (allowing harmful/disallowed outputs) and **over-refusal** (blocking benign user queries with overly aggressive keyword filters).

---

## Module 7: AI Models (LLMs & SLMs — Cloud, Fine-Tuned & On-Device)

Load this module when the target project involves evaluating, fine-tuning, quantizing, serving, or embedding an LLM or Small Language Model (SLM, e.g., 0.6B–4B parameters on-device).

### 7.1 Probabilistic Quality, Hallucinations & Drift
- **Probabilistic vs. Deterministic Testing:** Traditional exact-string assertions fail on generative models; QA must evaluate **hallucination rates**, semantic rubric scores, and statistical pass thresholds across repeated runs (using `temperature=0` reduces variance but does not guarantee determinism on hosted APIs).
- **Hallucination & Grounding Failures:** Model fabricating statistics, citations, URLs, API methods, or claiming capabilities it does not have instead of abstaining ("I don't know").
- **Unsupported Reasoning:** Reaching a syntactically valid output format via flawed logic or contradictory intermediate steps.
- **Prompt & Model Version Drift:** Silent upstream model updates or single-word prompt edits causing sudden regressions in accuracy or refusal rates (prompts must be versioned and regression-tested like code).
- **Bias, Fairness & Multilingual Gaps:** English-only test coverage hiding severe quality drops, broken tokenization, or cultural/gender/age bias in non-English languages.

### 7.2 Structured Output, Parsing & Tokenization Bugs
- **Schema & JSON Breakage:** Model emitting trailing commas, markdown fences around JSON, missing required fields, wrong data types, or invalid enum values—crashing downstream parsers that lack strict schema validation and retry/repair loops.
- **Tokenizer Edge Cases:** Special tokens (`<|endoftext|>`, chat template delimiters) injected via user text, whitespace/emoji/CJK token inflation blowing up context budgets, or stop-sequence failures causing infinite repetition loops.

### 7.3 On-Device SLM & Inference Infrastructure Defects
- **Quantization Degradation:** Aggressive quantization (e.g., 4-bit/2-bit GGUF/INT4) severely degrading instruction-following, multi-field JSON generation, or reasoning compared to FP16 baselines (requiring progressive task simplification for <3B SLMs).
- **Memory, OOM & Thermal Throttling:** Model weights + KV cache exceeding device RAM/VRAM under long context, causing OS kills or severe latency spikes.
- **Mobile/Edge Scheduling Anti-Patterns:** Running foreground interactive SLM inference inside background schedulers (such as Android `WorkManager`), causing unpredictable queuing delays or premature cancellation.
- **Latency & Throughput SLAs:** High Time-to-First-Token (TTFT) on long prompts, low tokens/sec under concurrent load, or runaway token-cost loops (OWASP LLM10 Unbounded Consumption).

---

## Module 8: Other Project Types (APIs, CLI Tools, SDKs, Databases, Games)

Load the relevant subsection when the project falls outside standard UI apps.

### 8.1 Backend APIs & Microservices
- **Contract & Null-Safety Bugs:** Assuming external/downstream API responses never change or never return `null` in nested fields (`NullPointerException` / `TypeError`).
- **Missing Timeouts, Retries & Circuit Breakers:** A slow dependency hanging worker threads and causing cascading outages; retries without exponential backoff or jitter amplifying outages.
- **Idempotency & Concurrency:** Non-idempotent `POST`/`PUT` endpoints creating duplicate charges or records on retry; race conditions and deadlocks under concurrent writes.
- **Observability Gaps:** Generic `500 Internal Server Error` logs lacking request ID, user/tenant ID, endpoint, and sanitized payload context.

### 8.2 CLI Tools & Developer Utilities
- Incorrect POSIX exit codes (`0` on failure, non-zero on `--help`); writing human logs to `stdout` instead of `stderr` (breaking piped JSON output).
- Failing on filenames with spaces, Unicode, symlinks, or Windows vs. POSIX path separators; hanging when run non-interactively (no TTY) waiting for stdin confirmation.

### 8.3 Libraries & SDKs
- Breaking public types/signatures in minor/patch releases (SemVer violations); leaking global state or monkey-patching prototypes; tree-shaking/ESM vs. CommonJS bundle failures; missing peer dependency bounds.

### 8.4 Databases & Data Pipelines
- Non-reversible or table-locking migrations; N+1 query explosions; missing indexes on foreign keys/filters; silent data truncation or encoding corruption (UTF-8mb4 vs. UTF-8 dropping emojis); partial batch writes without transactions.

### 8.5 Games & Interactive Simulations
- Frame-rate-dependent physics (missing `deltaTime` clamping); collision tunneling at high speeds; corrupted or incompatible save files across patches; soft-locks in progression state; audio clipping or unmuted background audio on tab blur.

---

## Module 9: Skill Architecture Blueprint (For Building the Universal QA Skill)

When feeding this knowledge base to another AI model to generate an installable QA Skill (e.g., `SKILL.md` + modular references), instruct the model to implement these five architectural components:

### 1. Project-Type Intake & Routing
Before auditing, the QA agent must identify (or ask the user to confirm):
1. **Primary Project Type(s):** Website / Web App, Desktop App, Mobile App, SaaS, Browser Extension / Plugin, AI Chat App, AI Model (LLM/SLM), API/Backend, CLI/SDK, or Hybrid (e.g., *SaaS + AI Chat App*).
2. **Tech Stack & Entry Points:** Framework, runtime, build/test commands, and target environments.
3. **Audit Mode:** Static Code Review (reading source), Dynamic/Runtime Testing (running tests, linters, dev server, or browser checks), or Full Audit (both).

### 2. Applicability Triage (`Required` / `Conditional` / `N/A`)
Never blindly run every check on every project. The skill should first map modules:
- **Always Load:** Module 0 (Universal Baseline).
- **Conditionally Load:** Modules 1–8 matching the user's declared project type(s).
- **Mark as N/A:** Skip irrelevant categories (e.g., skip file-upload or RAG checks on a static landing page) to keep findings high-signal and noise-free.

### 3. Severity & Priority Rubric
Every discovered bug must be tagged with a consistent priority level:

| Priority | Label | Definition & Release Gate |
| :--- | :--- | :--- |
| **P0** | Critical / Blocker | Crash, data loss, cross-tenant leak, security exploit, broken core workflow, or billing error. Blocks release. |
| **P1** | High | Major feature broken with a workaround, severe visual/responsive breakage, accessibility blocker, or high hallucination/guardrail failure. |
| **P2** | Medium | Edge-case logic bug, minor state desync, non-blocking UI inconsistency, or degraded performance under load. |
| **P3** | Low / Polish | Minor spacing/typography drift, copy typo, or UX enhancement. |

### 4. Standardized Bug Report Output Schema
Require the QA agent to output every finding in a strict, developer-ready structure:
- **Bug ID & Title** (e.g., `BUG-001 [P0][SaaS/Multi-Tenancy]: Org switcher leaks previous tenant cache`)
- **Project Layer & Category** (e.g., `Frontend / UI State`, `API / Security`, `AI / Prompt Injection`)
- **Affected Location** (Exact file path, line number, component, or endpoint)
- **Trigger / Reproduction Steps** (Exact inputs, edge-case values, or user sequence)
- **Expected vs. Actual Behavior**
- **Root Cause Analysis**
- **Concrete Fix Recommendation** (Code-level or architectural fix)

### 5. Verification & Non-Hallucination Rules for the QA Agent
- **Evidence First:** Every reported bug must cite an actual file/line, runtime log, failed test, or reproducible behavior—never fabricate hypothetical bugs as confirmed defects (clearly separate **Confirmed Bugs** from **Unverified Risks / Missing Test Coverage**).
- **Shift-Left Execution:** When the agent has shell/tool access, it should run existing linters, type-checkers, unit/E2E tests, and dependency audits first, then perform targeted adversarial and edge-case inspection against the loaded modules.

---

## Source References

- [Web Testing Checklist 2026: 150+ Test Cases Every QA Engineer Needs — QASkills.sh](https://qaskills.sh/blog/web-testing-checklist-2026)
- [QA Testing Checklist for Web Applications — Crosscheck](https://crosscheck.cloud/blogs/qa-testing-checklist-web-applications/)
- [Visual Bugs: 12 Common Types and How to Detect Them — OverlayQA](https://overlayqa.com/blog/visual-bugs/)
- [UI Design QA Checklist — Pixso](https://pixso.net/articles/ui-design-qa-checklist/)
- [Desktop Application Security Testing Checklist — AFINE](https://afine.com/desktop-application-security-testing-checklist)
- [Mobile App Testing Checklist — QAwerk](https://qawerk.com/blog/mobile-app-testing-checklist/)
- [Multi-Tenant SaaS Testing Guide — QASkills.sh](https://qaskills.sh/blog/multi-tenant-saas-testing-guide)
- [Browser Extension Vulnerabilities Cheat Sheet — OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Browser_Extension_Vulnerabilities_Cheat_Sheet.html)
- [Chrome Extension Testing: Manifest V3 End-to-End — Autosana](https://autosana.ai/blogs/chrome-extension-testing)
- [Known Issues When Migrating to Manifest V3 — Chrome for Developers](https://developer.chrome.com/docs/extensions/develop/migrate/known-issues)
- [WordPress Update Testing Checklist — Testionix](https://testionix.com/wordpress-update-testing-checklist/)
- [OWASP Top 10 for Large Language Model Applications — OWASP](https://owasp.org/projects/top-10-for-large-language-model-applications)
- [OWASP Top 10 for LLMs 2025 Production Checklist — Yacine Amouche](https://yacineamouche.com/en/blog/owasp-top-10-llm-securiser-application-ia)
- [AI Testing Checklist: LLM, Hallucination, Bias & Safety — QAPractices](https://qapractices.com/checklists/ai-testing-checklist/)
- [AI Testing Checklist: 30 Manual QA Checks for AI & LLM Apps — Testscenario](https://www.testscenario.com/ai-testing-checklist/)
- [Testing LLM Applications: 20 Failure Modes & Detection Methods — SQAExperts](https://www.sqaexperts.com/testing-llm-applications-20-failure-modes-detection-methods-and-risk-mitigation)
- [Less Is More: Engineering Challenges of On-Device SLM Integration — arXiv](https://arxiv.org/html/2604.24636v1)
- [AI-Powered Code Review for QA Engineers — QASkills.sh](https://qaskills.sh/blog/ai-code-review-qa-engineers-guide)
