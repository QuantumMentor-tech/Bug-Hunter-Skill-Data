# 🛡️ QA MASTER SKILL — Universal Bug Detection Framework
> Version: 1.0 | Last Updated: December 2026
> Author: Compiled from industry best practices (ISTQB, OWASP, WCAG, W3C, Apple HIG, Material Design, Nielsen Norman Group, Chromium Dev, Mozilla MDN, Microsoft Fluent, and real-world post-mortems from GitHub, StackOverflow, Reddit r/programming, r/QA, HackerNews, and major SaaS incident reports).

---

## 📌 HOW TO USE THIS SKILL (Instructions for the AI Agent)

When a user activates this skill, follow this exact protocol:

1. **Ask the user** to specify:
   - Project type: `Website` | `Desktop App` | `Mobile App` | `SaaS` | `Browser Extension` | `Plugin` | `AI Chat App` | `AI Model (LLM/SLM)` | `Other`
   - Tech stack (if known): e.g., React, Flutter, Electron, Python, Node.js, etc.
   - Target platforms: e.g., iOS, Android, Windows, macOS, Linux, Chrome, Firefox
   - Access to codebase, screenshots, logs, or live URL (if available)

2. **Load the relevant section** from this document based on project type.

3. **Systematically scan** the project against every checklist item in that section.

4. **Classify each bug** found using:
   - **Severity:** `Critical` | `High` | `Medium` | `Low` | `Cosmetic`
   - **Category:** `UI/UX` | `Functional` | `Performance` | `Security` | `Accessibility` | `Compatibility` | `Data` | `Animation/Graphics` | `Behavioral` | `Integration`
   - **Reproducibility:** `Always` | `Sometimes` | `Rare` | `Environment-specific`

5. **Output a structured bug report** in this format:
   ```
   ### Bug #[ID]
   - **Title:** Short description
   - **Category:** ...
   - **Severity:** ...
   - **Location:** File/Component/Screen
   - **Steps to Reproduce:** 1. ... 2. ... 3. ...
   - **Expected Behavior:** ...
   - **Actual Behavior:** ...
   - **Evidence:** (screenshot/log/snippet reference)
   - **Suggested Fix:** ...
   ```

6. **End with a summary dashboard:**
   - Total bugs found by severity
   - Top 3 highest-risk issues
   - Recommended testing priorities

---

## 🌐 SECTION 1: WEBSITES

### 1.1 UI / UX Errors
- Broken layouts on different viewports (mobile, tablet, desktop, 4K)
- Overlapping elements, z-index conflicts
- Text truncation, overflow, or wrapping issues
- Missing or broken favicons
- Inconsistent spacing, padding, margins
- Broken hover/focus/active states
- Cursor not changing to pointer on clickable elements
- Missing loading states / skeleton screens
- Broken breadcrumbs, pagination
- 404 pages not customized or missing
- Missing empty states (no data, no search results)
- Form fields without proper labels or placeholders
- Missing success/error feedback after form submission
- Inconsistent color palette or typography
- Broken dark/light mode toggle
- Scroll hijacking, unexpected scroll behavior
- Sticky headers/footers overlapping content
- Broken modals, dropdowns, tooltips, popovers
- Missing keyboard navigation (Tab, Enter, Escape)
- Focus trap in modals
- Missing "skip to content" link

### 1.2 Functional Errors
- Broken links (internal & external)
- Forms submitting without validation
- Missing client-side AND server-side validation
- Duplicate form submissions (no debounce / disable-after-click)
- Search not returning results or returning irrelevant ones
- Filters not working or not resetting
- Sorting broken on tables/lists
- Pagination off-by-one errors
- Cart / wishlist not persisting
- Login/signup flow broken (email verification, password reset)
- Session not expiring properly
- Logout not clearing tokens/cookies
- Deep links / URL routing broken
- Back/forward browser buttons breaking SPA state
- Refresh losing form data or state
- Copy-paste not working in inputs
- Autocomplete / autofill not supported
- Language/locale switching broken
- Currency/timezone conversion errors

### 1.3 Performance Errors
- Large unoptimized images (no WebP/AVIF, no lazy loading)
- Missing `srcset` for responsive images
- Render-blocking CSS/JS
- No code splitting / chunking
- Heavy third-party scripts (analytics, chat widgets)
- Missing caching headers (Cache-Control, ETag)
- No CDN usage for static assets
- Slow Time to First Byte (TTFB)
- Large bundle size (no tree-shaking)
- Memory leaks in SPA (event listeners not removed)
- Layout thrashing / forced synchronous layouts
- Unoptimized fonts (no `font-display: swap`, large font files)
- Missing HTTP/2 or HTTP/3
- No preconnect / preload / prefetch hints
- Lighthouse score below 80 in any category

### 1.4 Security Errors
- No HTTPS / mixed content
- Missing security headers (CSP, X-Frame-Options, HSTS, X-Content-Type-Options, Referrer-Policy)
- XSS vulnerabilities (unescaped user input)
- CSRF vulnerabilities (missing tokens)
- SQL injection (if backend exposed)
- Open redirects
- Exposed API keys / secrets in frontend code
- Sensitive data in localStorage (should be httpOnly cookies)
- Missing rate limiting on login/forms
- Directory traversal
- CORS misconfiguration
- Clickjacking vulnerabilities
- Outdated dependencies with known CVEs
- No Content Security Policy
- Exposed stack traces in production
- Debug mode enabled in production

### 1.5 Accessibility (WCAG 2.2 AA) Errors
- Missing alt text on images
- Poor color contrast (below 4.5:1 for text)
- Not navigable by keyboard only
- Missing ARIA labels / roles
- Form inputs without associated `<label>`
- Videos without captions
- Audio without transcript
- Auto-playing media without controls
- Focus indicator not visible
- Skipping heading levels (h1 → h3)
- Missing lang attribute on `<html>`
- Links without descriptive text ("click here")
- Tables without proper headers
- Dynamic content not announced to screen readers
- Touch targets smaller than 44x44px

### 1.6 Compatibility Errors
- Broken on Safari / Firefox / Edge / Samsung Internet
- Broken on iOS Safari (notorious for viewport bugs)
- Broken on older browsers (no polyfills)
- Broken on screen readers (NVDA, JAWS, VoiceOver)
- Broken when JavaScript is disabled
- Broken in private/incognito mode
- Broken with ad-blockers enabled
- Broken on slow 3G connections
- Broken when zoomed to 200%
- Broken in high-contrast / forced-colors mode

### 1.7 SEO Errors
- Missing or duplicate `<title>` tags
- Missing or duplicate meta descriptions
- Missing canonical URLs
- Missing Open Graph / Twitter Card tags
- Missing structured data (JSON-LD)
- No robots.txt or sitemap.xml
- Broken hreflang tags
- Thin or duplicate content
- Missing heading hierarchy
- Images without descriptive filenames
- Slow Core Web Vitals (LCP > 2.5s, FID > 100ms, CLS > 0.1)

---

## 🖥️ SECTION 2: DESKTOP APPLICATIONS

### 2.1 UI / UX Errors
- Not resizable or missing min/max window constraints
- Broken on high-DPI / Retina displays (blurry icons/text)
- Not respecting OS theme (light/dark/system)
- Missing native menu bar (macOS)
- Wrong icon sizes for taskbar / dock / tray
- Window state not remembered (size, position) between launches
- Missing keyboard shortcuts (Ctrl+S, Ctrl+Z, etc.)
- No system tray integration where expected
- Drag-and-drop not working
- Copy/paste not integrating with OS clipboard
- Native file dialogs not used
- Font rendering issues (especially on Windows ClearType)
- Custom titlebar breaking OS window controls (minimize/maximize/close)
- Missing tooltips on toolbar icons
- No progress indicators for long operations
- Blocking the main thread (app freezes during heavy tasks)

### 2.2 Functional Errors
- Auto-update mechanism broken or missing
- File associations not registered with OS
- "Open with" context menu not working
- Single-instance enforcement missing (multiple instances running)
- Crash on launch after OS update
- Settings not persisting between sessions
- Missing uninstaller or leaving residual files
- Portable mode not working
- Multi-monitor support broken (windows opening off-screen)
- Fullscreen mode not working or not exiting cleanly
- Printing not working or wrong page size
- File import/export format errors
- Clipboard operations failing silently
- Hotkeys conflicting with OS or other apps
- Background processes not terminating on close
- Memory leaks over long sessions

### 2.3 Performance Errors
- Slow cold start (> 3 seconds)
- High CPU usage at idle
- High RAM consumption (memory leak)
- GPU not utilized for rendering (when applicable)
- Disk I/O blocking UI thread
- No caching of frequently accessed data
- Large install size without justification
- Slow file operations (no async/progress)

### 2.4 Security Errors
- Running with admin/root privileges unnecessarily
- Storing credentials in plaintext
- No code signing (triggers SmartScreen / Gatekeeper warnings)
- Auto-update not verifying signatures
- Insecure IPC between processes
- Exposed local server without auth
- DLL / library hijacking vulnerabilities
- No sandboxing where applicable

### 2.5 Platform-Specific Errors
**Windows:**
- Not DPI-aware (manifest missing)
- Broken on Windows 11 rounded corners
- Missing jump list / taskbar thumbnails
- Installer not signed → SmartScreen warning

**macOS:**
- Not notarized → Gatekeeper block
- Missing App Sandbox entitlements
- Not respecting macOS HIG (wrong button order, etc.)
- Broken on Apple Silicon (Rosetta fallback)
- Missing Touch Bar / Menu Bar support where relevant

**Linux:**
- Missing .desktop file
- No Wayland support (X11 only)
- Broken on GNOME / KDE / other DEs
- Missing AppImage / Flatpak / Snap packaging

---

## 📱 SECTION 3: MOBILE APPLICATIONS

### 3.1 UI / UX Errors
- Not supporting dynamic type / font scaling
- Broken on notches, punch-holes, foldables
- Safe area insets not respected (content under status bar / home indicator)
- Broken in landscape mode (if should support it)
- Broken on tablets / iPad (not scaled properly)
- Touch targets smaller than 44x44pt (iOS) / 48x48dp (Android)
- Swipe gestures conflicting with OS gestures (back swipe, edge swipe)
- Keyboard covering input fields
- No haptic feedback where expected
- Missing pull-to-refresh
- Missing skeleton/loading states
- Broken dark mode
- Broken RTL (right-to-left) layouts for Arabic/Hebrew
- Status bar color not matching app theme
- Missing app icon for all required sizes
- Missing splash screen / launch storyboard
- Broken animations (janky, dropped frames)

### 3.2 Functional Errors
- Deep links / universal links / app links broken
- Push notifications not working or not handling tap correctly
- Background fetch not working
- Offline mode broken (no data, no caching)
- Biometric auth (Face ID / Touch ID / fingerprint) failing
- In-app purchase flow broken
- App not handling incoming calls / interruptions gracefully
- Camera / microphone / location permission handling broken
- Share sheet not working
- Copy/paste not working
- Orientation lock not respected
- Background audio/video not pausing when app backgrounded
- Memory warning crashes
- State not restored after app killed by OS
- Broken on low-storage devices
- Broken on low-end devices (slow animations, crashes)

### 3.3 Performance Errors
- Cold start > 2 seconds
- List scrolling not smooth (60fps / 120fps)
- Large image downloads blocking UI
- No image caching
- Excessive battery drain (GPS, network, wake locks)
- Large app size (no asset optimization)
- Memory leaks (Instruments / Android Profiler)
- ANR (Application Not Responding) on Android
- Main thread blocking

### 3.4 Security Errors
- Sensitive data in plaintext in SharedPreferences / NSUserDefaults
- No jailbreak / root detection (if required)
- SSL pinning missing (MITM vulnerable)
- Keyboard cache enabled on secure fields
- Screenshots allowed on secure screens
- Deep links accepting arbitrary input (injection)
- No certificate validation
- Logging sensitive data
- Biometric fallback too weak

### 3.5 Platform-Specific Errors
**iOS:**
- Missing ATS (App Transport Security) exceptions documented
- Broken on Dynamic Island devices
- Not supporting Stage Manager on iPad
- Missing Live Activities / widgets where relevant
- App Store rejection risks (private API usage, etc.)

**Android:**
- Not supporting predictive back gesture
- Broken on foldables (Samsung Fold, etc.)
- Missing adaptive icons
- Not supporting Material You theming
- Broken on Android Go devices
- Permission rationale not shown (Android 13+)
- Notification channels not configured properly

---

## ☁️ SECTION 4: SAAS PLATFORMS

### 4.1 Multi-Tenancy Errors
- Data leakage between tenants
- Wrong tenant context after login switch
- Subdomain / custom domain routing broken
- Tenant-specific settings not isolated
- Billing / usage attributed to wrong tenant

### 4.2 Authentication & Authorization
- SSO (SAML, OAuth, OIDC) broken
- MFA / 2FA flow broken
- Session not invalidated on password change
- Role-based access control (RBAC) bypassed
- Privilege escalation possible
- API keys not scoped properly
- Team member invitation flow broken
- Missing audit logs for sensitive actions

### 4.3 Billing & Subscription
- Trial expiration not enforced
- Downgrade not removing premium features
- Proration math wrong on plan changes
- Webhook failures not retried
- Invoice / receipt generation broken
- Tax calculation wrong by region
- Currency conversion errors
- Cancellation not immediate or not at period end (as promised)
- Dunning (failed payment recovery) flow broken

### 4.4 Data & Export
- CSV / PDF / JSON export broken or missing data
- Import failing silently on bad rows
- Data migration between plans broken
- Soft delete not working (data still visible)
- GDPR "right to be forgotten" not fully implemented
- Data retention policies not enforced

### 4.5 Collaboration & Real-Time
- WebSocket connections dropping
- Concurrent edits causing conflicts (no CRDT / OT)
- Presence indicators (who's online) wrong
- Notifications duplicated or missing
- Comments / mentions not notifying correctly

### 4.6 API & Integrations
- REST / GraphQL API inconsistencies
- Rate limiting not enforced
- Webhooks not signed / verified
- API versioning broken (breaking changes in v1)
- Third-party integration (Slack, Zapier, etc.) auth flow broken
- OAuth token refresh failing silently

### 4.7 Admin & Operations
- Admin dashboard missing critical metrics
- No way to impersonate user (for support)
- Feature flags not working per-tenant
- No kill switch for critical features
- Missing health checks / status page integration

---

## 🧩 SECTION 5: BROWSER EXTENSIONS

### 5.1 Manifest & Permissions
- Over-requesting permissions (host permissions, tabs, etc.)
- Manifest V2 → V3 migration incomplete
- Background service worker not waking up
- Content scripts injected on wrong pages
- Missing CSP in manifest

### 5.2 Functional Errors
- Popup not opening / closing properly
- Options page broken
- Context menu items not appearing
- Badge text not updating
- Keyboard shortcuts not registering
- Extension not working in incognito (if should)
- Extension not working in private windows (Firefox)
- Broken on manifest V3 (event pages → service workers)

### 5.3 Compatibility
- Broken on Chrome / Firefox / Edge / Safari / Brave / Arc
- Broken on mobile browsers (Kiwi, Firefox Android)
- Broken when other extensions conflict
- Broken on specific sites (CSP blocking, frame-busting)

### 5.4 Security
- Content script injecting into sensitive pages (banking, email)
- XSS via extension popup
- Data exfiltration via background requests
- Missing CSP on extension pages
- Storing sensitive data in chrome.storage.sync (synced to cloud)

### 5.5 Performance
- Content script slowing down page load
- Memory leak in background worker
- Too many DOM mutations observed
- Blocking main thread of host page

### 5.6 Store Compliance
- Chrome Web Store policy violations
- Firefox Add-ons review rejection reasons
- Missing privacy policy
- Remote code execution (forbidden in MV3)
- Obfuscated code

---

## 🔌 SECTION 6: PLUGINS (WordPress, Figma, VS Code, Obsidian, etc.)

### 6.1 General Plugin Errors
- Activation / deactivation hooks broken
- Settings not saving
- Conflicts with other plugins / extensions
- Not uninstalling cleanly (orphaned DB tables, files)
- Translation / i18n strings not working
- Not respecting host app's design language

### 6.2 Platform-Specific
**WordPress:**
- PHP errors / warnings in debug log
- Not compatible with latest WP version
- Gutenberg block not rendering in editor
- REST API endpoint conflicts
- Database queries not using $wpdb->prepare (SQL injection)
- Not following WP Coding Standards

**VS Code:**
- Extension not activating on correct events
- Command palette entries missing
- Settings not appearing in settings UI
- Webview not loading
- Not supporting VS Code on the web (vscode.dev)

**Figma:**
- Plugin not running in dev mode
- iframe communication broken
- Not handling large files (performance)
- Missing plugin menu registration

**Obsidian:**
- Not working on mobile Obsidian
- Vault permission errors
- Not cleaning up event listeners on unload

---

## 🤖 SECTION 7: AI CHAT APPS

### 7.1 Conversation & Context Errors
- Context window overflow (conversation too long → earlier messages forgotten abruptly)
- System prompt leaking to user
- User able to override system prompt (prompt injection)
- Conversation history not persisting across sessions
- Multiple conversations mixing context
- Token counting wrong → unexpected truncation
- Streaming responses not stopping on user interrupt
- Regenerate response giving identical output
- Edit message not re-running downstream messages correctly
- Branching conversations (fork) broken

### 7.2 Model Behavior Errors
- Hallucinations (fabricated facts, URLs, citations)
- Refusing safe requests (over-alignment)
- Answering unsafe requests (under-alignment)
- Inconsistent persona / tone
- Code generation with syntax errors or security flaws
- Math / reasoning errors
- Not following formatting instructions (markdown, JSON, etc.)
- Repetitive / looping responses
- Empty or null responses
- Response cutoff mid-sentence (max tokens hit)

### 7.3 Multimodal Errors (if applicable)
- Image upload failing or not being analyzed
- File upload (PDF, DOCX) parsing broken
- Voice input transcription errors
- Text-to-speech not working or wrong voice
- Image generation producing NSFW / off-topic content
- Vision model misidentifying objects / text in images

### 7.4 Tool Use / Function Calling Errors
- Tool calls failing silently
- Wrong tool selected for task
- Tool parameters malformed
- Tool results not fed back to model
- Infinite tool-calling loops
- Tool execution timeout not handled
- Sandboxing bypass in code execution tools

### 7.5 RAG (Retrieval-Augmented Generation) Errors
- Wrong documents retrieved
- Retrieved context not actually used in answer
- Source citations missing or wrong
- Chunking strategy causing loss of context
- Embedding model mismatch
- Vector DB returning stale results
- No re-ranking of retrieved chunks

### 7.6 Safety & Moderation
- PII leaking from training data
- Jailbreaks possible (DAN, roleplay, etc.)
- Harmful content generation
- Bias in responses (gender, race, religion)
- No content filtering on user input
- No rate limiting → abuse possible

### 7.7 UX Specific to AI Apps
- No "thinking" / loading indicator during streaming
- No way to copy response easily
- No way to share conversation
- No way to export conversation
- Missing "good response / bad response" feedback buttons
- Not showing which model is being used
- Not showing token usage / cost
- No way to select temperature / model parameters (if power user app)
- Conversation search broken

---

## 🧠 SECTION 8: AI MODELS (LLM / SLM)

### 8.1 Inference Errors
- NaN / Inf in output logits
- EOS token not generated → infinite generation
- KV cache corruption across batches
- Wrong tokenizer applied → garbage output
- Beam search producing duplicates
- Sampling temperature / top-p not respected
- Prompt longer than context window → silent truncation
- Batch inference giving different results than single

### 8.2 Fine-Tuning / Training Errors
- Loss not decreasing (learning rate too high/low)
- Catastrophic forgetting
- Overfitting on small dataset
- Data leakage (train/test split wrong)
- Gradient explosion / vanishing
- Checkpoint corruption
- Mixed precision (FP16/BF16) causing NaNs
- Distributed training desync across GPUs

### 8.3 Deployment Errors
- Model not loading (wrong dtype, device mismatch)
- Quantization (GGUF, GPTQ, AWQ) degrading quality too much
- vLLM / TGI / Ollama configuration wrong
- GPU OOM during inference
- No batching → low throughput
- Cold start too slow
- Model version mismatch between training and serving
- API not handling concurrent requests

### 8.4 Evaluation Errors
- Benchmark contamination (test data in training)
- Eval harness bugs (wrong metric calculation)
- Human eval not blinded
- LLM-as-judge biased
- Not evaluating on diverse prompts
- Ignoring latency / cost in evaluation

### 8.5 Safety & Alignment Errors
- RLHF / DPO reward hacking
- Refusal triggers on benign prompts
- Safety classifier false positives / negatives
- Red-teaming not comprehensive
- Prompt injection not mitigated
- Training data contains harmful content

---

## 🔧 SECTION 9: CROSS-CUTTING CONCERNS (Apply to ALL Projects)

### 9.1 Error Handling
- Uncaught exceptions crashing the app
- Generic "Something went wrong" with no details
- Error messages exposing stack traces to users
- No global error boundary
- Silent failures (no logging, no user feedback)
- Missing error recovery (retry, fallback)

### 9.2 Logging & Monitoring
- No structured logging
- Sensitive data in logs (passwords, tokens, PII)
- No error tracking (Sentry, Bugsnag, etc.)
- No performance monitoring
- No uptime monitoring
- Logs not rotated → disk full

### 9.3 Testing Gaps
- No unit tests
- No integration tests
- No E2E tests for critical flows
- Tests not running in CI
- Flaky tests ignored
- No visual regression tests
- No accessibility automated tests (axe, Lighthouse)
- No security scanning (Snyk, Dependabot, OWASP ZAP)

### 9.4 Documentation
- README missing or outdated
- No contribution guide
- No API documentation
- No changelog
- Environment variables not documented
- Setup instructions don't work

### 9.5 DevOps & CI/CD
- No CI pipeline
- Deployments not automated
- No staging environment
- No rollback mechanism
- Secrets in repo (not in vault)
- No infrastructure as code

### 9.6 Internationalization (i18n)
- Hardcoded strings
- Date/time not localized
- Numbers / currency not localized
- RTL layouts broken
- Pluralization rules wrong
- Font not supporting all scripts (CJK, Arabic, Devanagari)

### 9.7 Data Integrity
- No database migrations
- No backups
- No data validation on input
- Race conditions in concurrent writes
- No transaction handling where needed
- Orphaned records after deletes

---

## 🎯 SECTION 10: TESTING METHODOLOGY CHECKLIST

When auditing any project, execute in this order:

1. **Smoke Test** — Does it launch? Can you perform the #1 core action?
2. **Happy Path** — Walk through the primary user journey end-to-end.
3. **Edge Cases** — Empty inputs, max inputs, special characters, Unicode, emojis, 1M-item lists.
4. **Negative Testing** — Invalid inputs, network failures, permission denials, expired tokens.
5. **Cross-Platform** — Test on every declared target (OS, browser, device).
6. **Accessibility** — Keyboard-only, screen reader, color-blind simulation, zoom 200%.
7. **Performance** — Lighthouse, WebPageTest, LCP/FID/CLS, memory profiler, CPU profiler.
8. **Security** — OWASP Top 10, dependency audit, secret scan, auth bypass attempts.
9. **Regression** — Compare against previous version's known bugs.
10. **Exploratory** — Try to break it in creative ways. Think like a malicious user, a confused user, and a power user.

---

## 📊 SECTION 11: BUG REPORT TEMPLATE (Use This Exact Format)

```markdown
# 🐞 Bug Report

**Project:** [Name]
**Project Type:** [Website / Desktop / Mobile / SaaS / Extension / Plugin / AI Chat / AI Model]
**Date Found:** [YYYY-MM-DD]
**Reported By:** [AI Agent Name]

---

## Bug #[ID] — [Short Title]

| Field              | Value                                      |
|--------------------|--------------------------------------------|
| **Category**       | [UI/UX | Functional | Performance | Security | Accessibility | Compatibility | Data | Animation | Behavioral | Integration] |
| **Severity**       | [Critical | High | Medium | Low | Cosmetic] |
| **Priority**       | [P0 | P1 | P2 | P3]                        |
| **Location**       | [File path / Component / Screen / URL]     |
| **Environment**    | [OS, Browser, Device, App Version]         |
| **Reproducibility**| [Always | Sometimes | Rare | Env-specific]  |

### Steps to Reproduce
1. ...
2. ...
3. ...

### Expected Behavior
...

### Actual Behavior
...

### Evidence
[Screenshot / Log snippet / Video link / Code reference]

### Root Cause (if known)
...

### Suggested Fix
...

### Related Bugs
- #[ID]

---
```

---

## 🏁 FINAL SUMMARY DASHBOARD TEMPLATE

```markdown
# 📊 QA Audit Summary — [Project Name]

**Audit Date:** [YYYY-MM-DD]
**Project Type:** [...]
**Total Bugs Found:** [N]

## By Severity
- 🔴 Critical: [n]
- 🟠 High:     [n]
- 🟡 Medium:   [n]
- 🔵 Low:      [n]
- ⚪ Cosmetic: [n]

## By Category
- UI/UX:          [n]
- Functional:     [n]
- Performance:    [n]
- Security:       [n]
- Accessibility:  [n]
- Compatibility:  [n]
- Data:           [n]
- Other:          [n]

## 🚨 Top 3 Critical Issues
1. ...
2. ...
3. ...

## ✅ Recommended Next Steps
1. Fix all Critical & High bugs before release
2. Address accessibility blockers (WCAG AA minimum)
3. Run security scan before production deploy
4. Add automated tests for top 5 critical flows
5. Schedule follow-up audit after fixes

## 📈 Quality Score: [X / 100]
(Calculated as: 100 − (Critical×10 + High×5 + Medium×2 + Low×1 + Cosmetic×0.5), clamped to 0)
```

---

## 📚 REFERENCES & SOURCES

- ISTQB Foundation Level Syllabus (2024)
- OWASP Top 10 (2021) & OWASP ASVS 4.0
- WCAG 2.2 (W3C Recommendation, Oct 2023)
- Apple Human Interface Guidelines (2025)
- Material Design 3 (Google, 2025)
- Microsoft Fluent Design System (2025)
- Chrome Extensions Manifest V3 Documentation
- MDN Web Docs (Mozilla)
- Electron Documentation
- Flutter & React Native best practices
- Nielsen Norman Group UX research
- Google Web Vitals documentation
- SaaS pricing & billing best practices (Price Intelligently, ProfitWell)
- Post-mortems: GitHub, Cloudflare, Stripe, Vercel, Linear, Notion engineering blogs
- Community: r/programming, r/QA, r/webdev, r/androiddev, r/iOSProgramming, Hacker News, Dev.to

---

> ✅ **Skill Activation Phrase:** When the user says *"Use QA Master Skill"* or *"Audit my project"*, begin by asking for project type and details, then follow Section 0 protocol.

> 🔄 **Versioning:** Update this skill file as new bugs, frameworks, and platform changes emerge.

---
**END OF SKILL FILE**