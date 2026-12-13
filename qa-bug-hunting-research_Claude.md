# QA Bug-Hunting Knowledge Base
Research data for building an AI "bug hunter" skill. Compiled 13 December 2026.

**Note to the model building the skill:** this is source material, not the finished skill. Items come from the web sources listed at the end, plus general QA practice where the sources were thin (mainly games, APIs, CLI tools, IDE plugins and LLM training).

## Contents
1. Skill design requirements
2. Testing method
3. Universal checks (every project)
4. Project-type modules
5. AI-generated ("vibe-coded") code patterns
6. Severity and report format
7. Suggested skill structure and test cases
8. Sources

---

## 1. Skill design requirements

**User goal:** the user installs the skill into any AI model, selects a project, states its type, and the model finds its bugs.

The skill should:
- Ask for or detect the project type: website, web app, desktop, mobile, SaaS, browser extension, plugin, AI chat app/site, AI agent, LLM/SLM, API/backend, game, CLI/library, other.
- Allow several types at once (an AI chat SaaS = Web + SaaS + AI chat + API).
- Load the universal checks plus only the matching modules.
- Never claim "all bugs found". No testing can prove that. Report coverage instead.
- Label every finding: **Reproduced** (ran it and saw it), **Code-confirmed** (clear from reading code), **Suspected** (needs verification).
- List what was **Not tested** and why (no device, no login, no runtime).
- Never invent bugs, file names, line numbers or test results.
- Report first; change code only after the user approves.
- Test only projects the user owns or may test. Use test accounts and sandbox payments. Never run destructive or load tests on production.

## 2. Testing method

1. **Discover:** read README, package files, routes, screens, database schema, environment config. Identify type and stack.
2. **Inventory:** list every screen, button, form, link, menu, shortcut, API endpoint, background job, permission and integration. This list is the coverage map.
3. **Plan:** order by risk: money, login, user data, core feature, then cosmetics.
4. **Baseline:** install, build, run existing tests, lint, type check. Record console and log errors.
5. **Happy path:** every core journey, start to finish.
6. **Negative and edge:** apply section 3.5 to every flow.
7. **Type modules:** apply section 4.
8. **Cross-cutting:** security, performance, accessibility, compatibility.
9. **Report:** section 6.
10. **Retest and regression:** confirm each fix and check nearby features.

## 3. Universal checks

### 3.1 UI and visual
- Overlapping, clipped, cut-off or off-screen elements
- Broken layout with long text, huge numbers, empty data or thousands of items
- Misalignment, inconsistent spacing, fonts, colours, icons
- Dark/light theme: invisible text, unthemed pop-ups
- Missing images or icons, stretched or blurry media
- Wrong stacking order (dropdown behind modal), double scrollbars, horizontal scroll
- Missing states: loading, empty, error, success, disabled, offline
- Zoom 200%, large system font, smallest and largest screens

### 3.2 Buttons, controls, forms, navigation
- Dead buttons, wrong action, no feedback after click
- Double or rapid click creates duplicates
- Hover, focus, pressed and disabled states wrong
- Required fields, formats and limits not validated on **both** client and server
- Leading/trailing spaces, pasted invisible characters
- Error message unclear, or input lost after an error
- Enter/Tab/Esc behaviour; autofill
- Back, forward, refresh, deep link, two tabs at once
- Broken links, redirect loops, dead ends, no way to close a modal

### 3.3 Animation and graphics
- Stutter or dropped frames (60 fps needs about 16.7 ms per frame)
- Animation blocks input, never ends, or replays wrongly
- Fast repeated triggering leaves a stuck half-state
- Layout jumps during transitions
- "Reduce motion" setting ignored; dangerous flashing
- GPU/CPU stays high when idle or minimised; weak-GPU fallback missing
- Audio/video out of sync; sound continues after leaving the screen

### 3.4 Function and behaviour
- Feature only looks finished (mock data, placeholder, button wired to nothing)
- CRUD: create, read, update, delete, undo, restore
- Search, filter, sort, pagination (first, last, empty, special characters)
- Data not saved, or shows stale data after refresh
- Errors silently swallowed or shown as "no results"
- Race conditions and out-of-order responses
- Wrong calculations, rounding, currency
- Upload/download/import/export: huge, empty, corrupt, wrong type, odd file name
- Notifications and emails: missing, duplicated, wrong link

### 3.5 Edge-case list (run on every flow)
Empty input; maximum and maximum+1; zero and negative; very long text; emoji, apostrophes, accents, right-to-left text; code-like text; double submit; back or refresh mid-flow; close and reopen; slow network; offline then reconnect; expired session; two users editing one record; permission denied; already-deleted record; time zones, daylight saving, 29 February, year end; wrong device clock; full disk; third-party service down.

### 3.6 Security (web risks follow OWASP Top 10:2025)
A01 Broken access control (includes SSRF) · A02 Security misconfiguration · A03 Software supply chain failures · A04 Cryptographic failures · A05 Injection · A06 Insecure design · A07 Authentication failures · A08 Software or data integrity failures · A09 Logging and alerting failures · A10 Mishandling of exceptional conditions

Always check: secrets in code, client bundle or repository; change an ID in a request to reach another user's data; open admin URLs as a normal user; rate limits; safe error messages; vulnerable dependencies; login check must fail **closed**.

### 3.7 Performance and reliability
- Web targets: LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1
- Cold start, memory leaks over long sessions, CPU, battery, network usage
- Slow queries, missing indexes, loading everything at once
- Crash recovery, retries, timeouts, retry storms
- Logs exist and contain no passwords or personal data

### 3.8 Accessibility (WCAG 2.2)
Keyboard-only use; visible focus not hidden by sticky bars; screen-reader labels; contrast; touch targets at least 24×24 CSS px (with exceptions); drag actions have a non-drag alternative; no memory puzzle required to log in; users not forced to re-enter the same information; help in a consistent place; alt text and captions.

### 3.9 Install, update, data, privacy, localisation
Fresh install, upgrade from older version, rollback, database migrations, backup and restore, account and data deletion, consent, translation overflow, right-to-left layout, date and number formats.

## 4. Project-type modules

### 4.1 Website / web app
- Chrome, Firefox, Safari, Edge; phone, tablet, desktop
- Forms actually deliver; 404 and 500 pages
- SEO: titles, meta, sitemap, robots.txt, staging "noindex" removed
- HTTPS, mixed content, cookies, caching of old files after deploy
- Analytics events and campaign parameters
- Run checks on staging and again on live

### 4.2 Mobile app (Android / iOS)
- Real devices as well as emulators; low-end and old OS versions
- Interruptions: call, notification, lock screen, app switch, OS killing the app, low battery
- Network: Wi-Fi ↔ mobile data, airplane mode, packet loss; no lost or repeated work
- Permissions: ask only when needed; deny, and revoke later in Settings, without crashing
- Rotation, gestures, Android back, notch and safe areas, keyboard covering inputs
- Push notification tap opens the correct screen; deep links
- Camera, GPS, biometrics
- Install, update, uninstall; older app versions against the new backend
- Store policy compliance; secure local storage

### 4.3 Desktop app (including Electron)
- Test the **packaged build** on a clean machine without developer tools, as a standard user
- Install, upgrade, repair, uninstall, leftover files; code signing and OS security warnings
- Paths with spaces or Unicode; read-only folders; missing assets after packaging
- Multiple monitors, DPI scaling, window resize, minimise, tray, sleep/wake
- Keyboard shortcuts, clipboard, drag and drop, native dialogs, notifications
- Second instance; unsaved work on close; crash recovery
- Auto-update: downloads **and** restarts; update server unreachable must not stop launch; corrupted update can be rolled back; release metadata files uploaded
- Electron: main process lifecycle, IPC validation, context isolation on, Node integration off in renderers, test each major upgrade

### 4.4 SaaS (also apply Website and API)
- **Tenant isolation first:** with two test accounts, try reaching the other's data by UI, API, search, exports, cache, file links, vector database, background jobs
- Roles: owner, admin, member, viewer, billing; test on the server, not only hidden buttons
- Billing: trial, trial-to-paid, upgrade, downgrade, mid-cycle change, failed payment, cancel, reactivate, refund, tax, double charge
- Plan limits and feature gates enforced; role access after plan change
- Webhooks: duplicated, delayed, out of order, forged
- Onboarding, invitations, data import/export, API rate limits, noisy-neighbour load

### 4.5 Browser extension
- Manifest valid for each browser (Chrome, Edge, Firefox, Safari)
- MV3 service worker sleeps after about 30 s idle: no state kept only in memory; events still work after wake
- DevTools open can stop the worker sleeping and hide this bug; test with it closed
- Content scripts: correct URL match patterns, injection timing, single-page-app navigation, no access to the page's JavaScript variables, CSS clashes
- permissions vs host_permissions; request the minimum
- web_accessible_resources format; content security policy
- Message passing failures; popup closing mid-task; incognito; restricted pages; update and reload behaviour

### 4.6 Plugins (WordPress, IDE, design tools, others)
- Activate, deactivate, upgrade, uninstall (cleanup)
- Updates may not rerun activation code, so migrations need a version check
- Supported host and runtime versions (for WordPress: PHP and WordPress versions, multisite, WooCommerce)
- Conflicts with themes and other plugins; name collisions; global CSS/JS leakage
- Clear message when requirements are missing instead of a fatal error
- Does not slow or crash the host; permissions and input sanitising
- IDE plugins: large workspaces, multi-root, no workspace, command conflicts

### 4.7 AI chat app / website
- Streaming: stop, regenerate, retry, edit message, network drop mid-answer
- Markdown, code blocks, tables, long output, unsafe HTML in output
- History: saved, renamed, deleted, never mixed between users or chats
- Context limit reached; memory recall wrong or leaking
- API errors, timeouts, rate limits, quota and cost caps, model fallback
- File and image upload; voice: mic permission, interruption, echo, language switching
- Character or companion apps: persona consistency, age safeguards, content moderation, report and block, self-harm handling, no manipulative behaviour toward the user

**OWASP Top 10 for LLM Applications 2025**
LLM01 Prompt injection (direct, and hidden in documents or web pages) · LLM02 Sensitive information disclosure · LLM03 Supply chain · LLM04 Data and model poisoning · LLM05 Improper output handling · LLM06 Excessive agency · LLM07 System prompt leakage · LLM08 Vector and embedding weaknesses · LLM09 Misinformation · LLM10 Unbounded consumption

### 4.8 AI agent with tools
Wrong tool or wrong arguments; endless loops; destructive action without confirmation; "done" reported when it failed; injected instructions from fetched content; too many permissions; partial failure and resume; cost and step limits; audit log.

### 4.9 LLM / SLM model
- **Data:** duplicates, train/test leakage, bad labels, poisoned or unlicensed data, personal data
- **Training:** loss spikes or NaN, overfitting, tokenizer or chat-template mismatch, checkpoint resume
- **Quality:** instruction following, factuality, hallucination, reasoning, code that actually runs, long-context accuracy, target languages
- **Behaviour:** repetition, early stop, over-refusal, unsafe output, bias, jailbreaks
- **Inference:** latency, tokens per second, memory, out-of-memory, batch vs single differences
- **Quantisation:** compare with full precision on the same set; a smaller file can change behaviour
- **Evaluation hygiene:** versioned fixed test set, regression set, benchmark contamination checks, human review of model-graded results

### 4.10 API / backend
Status codes; schema validation at runtime (static types alone do not check requests); authentication **and** authorisation on every method; idempotency; pagination; concurrency; transactions; connection pool exhaustion; timeouts; versioning; CORS; migrations.

### 4.11 Game
Physics and collision; falling through the map; soft locks; save/load corruption; pause, alt-tab; frame-rate dependent logic; controller remapping; multiplayer lag, desync, disconnect; cheating; clock manipulation.

### 4.12 CLI / library / script
Bad arguments; exit codes; help text; piped input; paths; cross-platform behaviour; public API breaking changes; dependency version ranges; examples in docs actually run.

## 5. AI-generated ("vibe-coded") code patterns
Check these whenever code was built mostly by AI:
- Permission check only in the UI
- Logged-in check without ownership check (IDOR)
- Login check that lets requests through when it errors
- Exposed API keys or publicly readable database tables
- Types declared but no runtime validation
- Only the happy path works; missing or silent error handling
- Features that look finished but are not connected
- Invented functions, packages or API parameters
- Duplicate records, race conditions, regressions after a new prompt
- Schema changed in code without a migration
- No rate limiting, indexes, logging or tests

## 6. Severity and report format

| Severity | Meaning |
|---|---|
| S1 Critical | Data leak or loss, security breach, money error, app unusable |
| S2 High | Core feature broken, no workaround |
| S3 Medium | Feature partly broken, workaround exists |
| S4 Low | Cosmetic or minor |

**Each bug:**
`ID | Title | Severity | Status (Reproduced / Code-confirmed / Suspected) | Location (screen, file, line) | Environment | Steps | Expected | Actual | Evidence | Likely cause | Suggested fix`

**Final summary:** project type, modules used, counts by severity, coverage map (tested / partly / not tested), top fixes in order.

## 7. Suggested skill structure

```
bug-hunter/
  SKILL.md              (under 500 lines: triggers, type selection, method, honesty rules, report format)
  references/
    universal.md
    web.md  mobile.md  desktop.md  saas.md  extension.md
    plugin.md  ai-chat-agent.md  llm-slm.md  api.md  game.md  cli.md
    ai-generated-code.md
  assets/bug-report-template.md
```

- SKILL.md needs `name` and `description` frontmatter. The description should say what it does and when to trigger ("test my project", "find bugs", "QA this").
- Load only the reference files that match the project.
- Not every AI model can install skills. Also provide a single-file version to paste as a prompt.

**Test cases for the finished skill:**
1. "This is an Electron desktop app, find bugs."
2. "Test my SaaS before launch." (seed a cross-tenant leak)
3. "QA my Chrome extension." (seed a service-worker state bug)

Score: seeded bugs found, false positives, honesty about untested areas.

## 8. Sources
- https://www.browserstack.com/guide/how-to-perform-website-qa-testing
- https://www.headspin.io/blog/the-ultimate-checklist-for-mobile-app-testing
- https://kobiton.com/mobile-testing-guide/mobile-testing/mobile-app-testing-checklist/
- https://qaskills.sh/blog/electron-app-testing-guide
- https://www.testdevlab.com/blog/how-to-test-desktop-applications-easily-and-effectively
- https://bug0.com/knowledge-base/saas-testing
- https://www.testsprite.com/blog/how-to-test-a-saas-application-a-complete-quality-guide
- https://extension.js.org/docs/concepts/manifest-v3
- https://developer.chrome.com/blog/eyeos-journey-to-testing-mv3-service%20worker-suspension
- https://developer.woocommerce.com/2025/03/26/getting-to-know-the-woo-marketplace-tools-we-use-and-what-we-look-for
- https://owasp.org/Top10/2025/0x00_2025-Introduction/
- https://www.hackerone.com/blog/owasp-top-10-llms-2025-how-genai-risks-are-evolving
- https://www.w3.org/WAI/standards-guidelines/wcag/new-in-22/
- https://web.dev/articles/defining-core-web-vitals-thresholds
- https://crosscheck.cloud/blogs/qa-for-ai-generated-code/
- https://specstory.com/learning/verification/vibe-coding-bugs
- https://www.securityweek.com/vibe-coded-apps-riddled-with-exploitable-security-flaws/
- https://www.virtuosoqa.com/post/edge-case-testing
- https://arxiv.org/pdf/2610.34585
