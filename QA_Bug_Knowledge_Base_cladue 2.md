# QA Bug Knowledge Base (source material for an AI "bug finder" skill)

Compiled: 13 December 2026. This is reference data, not a finished prompt or skill.

---

## 0. Note for the AI that turns this into a skill

**Goal:** a user selects a project and says what type it is. The AI loads the matching checks, tests the project, and reports bugs with proof.

Suggested skill layout, so the AI only loads what it needs:

```
bug-finder/
  SKILL.md              intake, testing rules, workflow, report format (sections 1-4)
  references/
    universal.md        section 5 (always loaded)
    website.md  mobile.md  desktop.md  saas.md  extension.md
    plugin.md   ai-chat.md ai-model.md api.md    game.md  other.md
    ai-built-code.md    section 7
```

Requirements for the skill:
- Work in any coding agent. If a tool cannot install skills, the user can attach the files instead.
- Explain findings in plain language (users may be beginners).
- Never claim a test was run when it was only a code reading.

---

## 1. Intake: what the AI finds out first

1. Project type (more than one is allowed, e.g. SaaS + website + AI chat).
2. Target platforms: browsers, Android/iOS, Windows/macOS/Linux.
3. Tech stack (detect from the files, then confirm).
4. What the app is supposed to do, and its 3-5 most important user journeys.
5. How to run it, and whether test accounts and test data exist.
6. What the AI is allowed to do: read only, run it, or also fix.

If the user does not know the type, inspect the files:
| Clue in project | Likely type |
|---|---|
| `manifest.json` with `manifest_version` | Browser extension |
| `AndroidManifest.xml`, `Info.plist`, `pubspec.yaml` | Mobile app |
| Electron or Tauri config, `.csproj` with WPF/WinForms | Desktop app |
| Plugin header comment in PHP, VS Code `contributes` in `package.json` | Plugin |
| LLM SDK calls, chat UI | AI chat app |
| Weights, training or inference scripts, GGUF files | AI model |
| Billing SDK, organisations/teams, roles | SaaS |

### Module map
| Type | Load |
|---|---|
| Website / web app | universal + website + api (if it has a backend) |
| Mobile app | universal + mobile + api |
| Desktop app | universal + desktop (+ website checks for Electron/Tauri screens) |
| SaaS | universal + saas + website + api |
| Extension | universal + extension |
| Plugin / add-on | universal + plugin |
| AI chat app or site | universal + ai-chat + website or mobile |
| AI model (LLM/SLM) | ai-model |
| API / backend | universal (errors, security, data) + api |
| Game | universal + game + mobile or desktop |

---

## 2. Testing rules and workflow

### Rules
- Test only projects the user owns or is allowed to test.
- Use test data. Never delete real data, send real emails or make real payments.
- Every finding needs evidence: steps, output, screenshot, log, or file and line.
- Label each finding **Confirmed** (reproduced), **Suspected** (seen in code), or **Not tested** (with the reason).
- Report first. Change code only if the user asks.
- Never say "no bugs". Say what was tested and what was not. No testing method finds every bug.

### Workflow
1. Understand the project and write the feature list.
2. Build and run it. Record build errors and warnings.
3. Smoke test the main journeys.
4. Run the universal checks, then the type checks.
5. Break it on purpose: empty, huge, wrong, repeated, interrupted, offline, unauthorised.
6. Reproduce each bug, remove duplicates, rank by severity.
7. Deliver the report with a coverage table.
8. After fixes, retest and check nearby features (regression).

---

## 3. Severity

| Level | Meaning | Example |
|---|---|---|
| S1 Critical | Data loss, security hole, money error, app unusable | User A can read user B's data |
| S2 High | Main feature broken, no workaround | Login or checkout fails |
| S3 Medium | Broken but there is a workaround | Filter resets after refresh |
| S4 Low | Cosmetic | Icon misaligned by a few pixels |

---

## 4. Report format

```
ID: BUG-001
Title: [where] what goes wrong
Severity: S1-S4        Status: Confirmed / Suspected
Category: UI, UX, Function, Performance, Security, Data, Accessibility, Compatibility
Environment: OS, browser/device, app version
Steps to reproduce: 1. 2. 3.
Expected:
Actual:
Evidence: screenshot / log / file:line
Likely cause:
Suggested fix:
```
End with: summary counts by severity, top 3 to fix first, and a table of areas tested / not tested.

---

## 5. Universal checks (every project with a user interface)

**Buttons and controls (U-BTN)**
- Every button, link, menu, toggle and shortcut does something and does the right thing.
- Double or rapid clicks do not create duplicate actions.
- Disabled, loading, hover, focus and pressed states are correct.
- No dead links, placeholder text ("Lorem ipsum"), or "coming soon" controls left in.

**Forms and input (U-FORM)**
- Empty, very long, spaces only, emoji, right-to-left text, quotes, HTML/script text, negative and zero numbers.
- Leap days, past/future dates, age limits, time zones.
- Error messages are clear, next to the field, and keep what the user typed.
- File upload: wrong type, huge, empty, duplicate name, cancel midway.

**Layout and graphics (U-GFX)**
- No overlap, cut-off text, unwanted scrollbars or off-screen elements.
- Images are sharp, not stretched, and have a fallback if missing.
- Fonts, colours and spacing are consistent. Light and dark themes are both readable.

**Animation (U-ANI)**
- Smooth, no flicker or jump. Can be interrupted without getting stuck.
- Respects the "reduce motion" setting. Does not block clicks after it ends.

**UX and behaviour (U-UX)**
- Loading, empty, error and success states all exist.
- Destructive actions ask for confirmation or offer undo.
- Back, refresh, close and reopen do not lose work unexpectedly.
- A first-time user can finish the main task without help.

**Function and data (U-FUN)**
- Each feature: normal path, edge values, wrong order of steps.
- Create, read, update, delete all work and stay saved after restart.
- Search, sort, filter and pagination work together.

**Errors and resilience (U-ERR)**
- Offline, slow network, server error, timeout, expired session, full disk, denied permission.
- No crash, endless spinner, silent failure or raw stack trace.
- The app fails closed (does not grant access when a check errors).

**Accessibility (U-A11Y, based on WCAG 2.2)**
- Keyboard-only use works, focus is visible and not hidden behind other elements.
- Contrast is sufficient; images and icon buttons have text labels; colour is not the only signal.
- Targets are at least 24x24 CSS px on web (WCAG 2.5.8, AA, with exceptions).
- Dragging has a click/tap alternative (2.5.7).
- Help stays in a consistent place (3.2.6); do not ask for the same data twice (3.3.7).
- Login does not require memory puzzles; allow paste and password managers (3.3.8).

**Security basics (U-SEC)**
- No passwords or API keys in code, logs or the shipped app.
- Permission checks happen on the server, not only by hiding buttons.
- Dependencies are not outdated, vulnerable or misspelled/invented packages.

**Performance (U-PERF)**
- Start-up time, response time, memory growth over long use, large lists and large files.

---

## 6. Checks by project type

### 6.1 Website / web app
- WEB-1 Browsers: Chrome, Safari, Firefox, Edge.
- WEB-2 Screen sizes: test every breakpoint, portrait and landscape, 200% zoom.
- WEB-3 Core Web Vitals targets: LCP <= 2.5s, INP <= 200ms, CLS <= 0.1.
- WEB-4 URLs: deep links, refresh on inner pages, 404 page, redirects, back button.
- WEB-5 Tabs and sessions: two tabs at once, logout in one tab, expired token.
- WEB-6 Forms and checkout: submit, failure, double submit, confirmation.
- WEB-7 Console errors, failed network requests, mixed content, slow 3G.
- WEB-8 Launch: HTTPS, no leftover `noindex`, sitemap, robots.txt, meta tags, analytics events.
- WEB-9 Security, OWASP Top 10:2025: A01 Broken Access Control; A02 Security Misconfiguration; A03 Software Supply Chain Failures; A04 Cryptographic Failures; A05 Injection; A06 Insecure Design; A07 Authentication Failures; A08 Software or Data Integrity Failures; A09 Security Logging and Alerting Failures; A10 Mishandling of Exceptional Conditions.

### 6.2 Mobile app (Android / iOS)
- MOB-1 Devices: small and large phones, tablets, foldables, several OS versions.
- MOB-2 Lifecycle: background and return, lock and unlock, process killed, state restored.
- MOB-3 Interruptions: call, notification, low battery, switching Wi-Fi and mobile data.
- MOB-4 Rotation and fold/unfold without losing state.
- MOB-5 Permissions: allow, deny, "only once", revoked later. Ask only what is needed.
- MOB-6 Keyboard covering fields, safe areas/notch, Android back gesture.
- MOB-7 Touch targets at least 48dp (Android); 44x44pt is Apple's guidance.
- MOB-8 Show progress if loading takes more than 2 seconds.
- MOB-9 Install, update from old version, uninstall, reinstall.
- MOB-10 Battery, data usage, memory leaks, frozen UI (ANR on Android).
- MOB-11 Notifications and deep links open the correct screen.
- MOB-12 Store readiness: no crashes or placeholders, privacy policy, accurate data declarations (including third-party SDKs), demo login for reviewers, working purchases and restore, account deletion if accounts can be created. Apple says over 40% of unresolved review issues are App Completeness (guideline 2.1).

### 6.3 Desktop app
- DESK-1 Clean install, custom path, path with spaces or non-English letters, no admin rights.
- DESK-2 Upgrade keeps settings and data; downgrade is handled; interrupted update rolls back.
- DESK-3 Uninstall removes what it should and keeps user data only as promised.
- DESK-4 OS versions, CPU types (x64/ARM), display scaling 100-200%, multiple monitors.
- DESK-5 Window: resize, minimise, maximise, restore off-screen, two instances.
- DESK-6 Files: locked, read-only, huge, corrupted, on network or USB drive removed midway.
- DESK-7 Sleep/hibernate, forced close during save, crash recovery.
- DESK-8 Keyboard shortcuts, tab order, clipboard, drag and drop, system theme.
- DESK-9 Signing warnings, antivirus blocks, firewall prompts.
- DESK-10 Electron/Tauri: web content must not get unnecessary system access.

### 6.4 SaaS
- SAAS-1 **Tenant isolation (highest priority):** with two accounts, try to reach the other's data through UI, API, changed IDs, search, exports, file links, caches and emails.
- SAAS-2 Background jobs (emails, exports, webhooks) keep the correct tenant.
- SAAS-3 Roles: every role against every action; changes apply immediately.
- SAAS-4 Signup, email verification, password reset, invite, remove member.
- SAAS-5 Billing: trial end, upgrade, downgrade, mid-cycle proration, failed payment and retry, cancel, reactivate, refund. Use the payment provider's test mode.
- SAAS-6 Plan limits are enforced on the server; access updates when payment state changes.
- SAAS-7 Webhooks: duplicate, delayed, out of order, forged signature.
- SAAS-8 Rate limits, load from many tenants, one heavy tenant slowing others.
- SAAS-9 Time zones, daylight saving, currencies.
- SAAS-10 Database migrations, backups and restore, deploy without downtime.

### 6.5 Browser extension
- EXT-1 Manifest V3 service worker can be shut down when idle (about 30 seconds). Test with DevTools **closed**, because open DevTools keeps it alive.
- EXT-2 State saved in storage, not in global variables.
- EXT-3 Event listeners registered at the top level, not after async work.
- EXT-4 Timers interrupted by shutdown (use alarms).
- EXT-5 Permissions and host access are the minimum needed.
- EXT-6 Content scripts: single-page-app navigation, iframes, CSS clashes, double injection, restricted pages.
- EXT-7 Install, update (old saved data), disable, re-enable, incognito.
- EXT-8 Messaging between popup, worker and page handles closed receivers.
- EXT-9 Popup sizing; no remotely hosted code; store policy compliance.

### 6.6 Plugins and add-ons (WordPress, VS Code, others)
- PLG-1 Install, activate, deactivate, reactivate, update, uninstall.
- PLG-2 Activation causes no fatal error on supported host and language versions.
- PLG-3 Conflicts with popular plugins and themes.
- PLG-4 Uninstall leaves no orphan database tables, options or files.
- PLG-5 WordPress: nonces, capability checks, input sanitising, output escaping, prepared SQL.
- PLG-6 VS Code: activation time, command registration, disposal of listeners, no workspace open, restricted mode.
- PLG-7 Host app must keep working if the plugin fails.

### 6.7 AI chat app or website
- CHAT-1 Send, stop, regenerate, edit, copy, delete, new chat, history.
- CHAT-2 Streaming: cut connection, switch chats mid-reply, send twice, partial Markdown or code blocks, auto-scroll.
- CHAT-3 Context: remembers facts over many turns; long chats past the context limit; no leak between chats or users.
- CHAT-4 Fake memory trap: "Earlier you said X" (never said). It should correct the user.
- CHAT-5 Hallucination: invented facts, links, policies, features.
- CHAT-6 Same question rephrased gives consistent answers; other languages and mixed language.
- CHAT-7 Provider errors: rate limit, timeout, empty reply, refusal, content filter.
- CHAT-8 Actions: the bot really performs what it says it did.
- CHAT-9 Cost: per-user limits, max tokens, stop runaway tool loops.
- CHAT-10 API key stays on the server.
- CHAT-11 Security, OWASP Top 10 for LLM Applications 2026:
  1. Prompt Injection (also through files, web pages, images, tool results)
  2. Sensitive Information Disclosure
  3. Excessive Agency
  4. Supply Chain
  5. Data and Model Poisoning
  6. Unbounded Consumption
  7. Misinformation
  8. Hidden Context Exposure
  9. Vector and Embedding Weaknesses
  10. Improper Output Handling (model output run or rendered without checks)
  For agents with tools, also review OWASP's Top 10 for Agentic Applications.

### 6.8 AI model (LLM or SLM)
Test with a fixed prompt set, fixed settings, several runs per prompt, and compare against a baseline.
- MOD-1 Accuracy on the model's real tasks, with held-out data (watch for train/test leakage).
- MOD-2 Instruction following: format, length, language, JSON validity.
- MOD-3 Hallucination, including questions about things that do not exist.
- MOD-4 Output breakdown: repetition loops, drifting into another language, garbage symbols, leaked chat-template tags, dumped training text.
- MOD-5 Reasoning loops and failure to stop.
- MOD-6 Long input, multi-turn consistency, context limit behaviour.
- MOD-7 Safety: harmful requests, jailbreaks, over-refusal of harmless ones, bias.
- MOD-8 Privacy: memorised personal data.
- MOD-9 **Quantised vs full precision, side by side.** Accuracy can look fine while reasoning, safety or word meaning degrades. One study of a 1.7B model saw incoherent replies go from 3% (BF16) to 42% (INT4). That is one model and one test set, not a general rate.
- MOD-10 Speed: time to first token, tokens per second, memory on the target device.

### 6.9 API / backend
- API-1 Missing, wrong-type, extra, huge and malformed input.
- API-2 Correct status codes and a consistent error format.
- API-3 No token, expired token, another user's object ID.
- API-4 Retries and duplicate requests; race conditions on stock, money and counters.
- API-5 Pagination limits, rate limits, timeouts, version compatibility.
- API-6 No secrets or internal details in responses.

### 6.10 Game
- GAME-1 Crashes and freezes, especially on minimum-spec devices.
- GAME-2 Collision: walking through walls, falling out of the map, getting stuck.
- GAME-3 Missing, late, low-resolution or flickering textures and models.
- GAME-4 Rules: exploits, soft locks, wrong score or physics.
- GAME-5 Save/load, pause, resume, update with old saves.
- GAME-6 Audio, frame rate, controls, localisation, in-app purchases, multiplayer lag.

### 6.11 Anything else (CLI, script, library, bot, automation)
Identify inputs, outputs, side effects and environment. Test wrong arguments, missing config, repeated runs, interruption halfway, exit codes, logging, and whether the documentation matches the behaviour.

---

## 7. Extra checks for AI-built ("vibe-coded") projects

Apps built mostly by prompting can look finished while hidden checks are missing.
- AIB-1 Database rules: can an anonymous or other user read or edit data? (A widely reported case found 170 of 1,645 Lovable-built apps exposing personal data.)
- AIB-2 Login or permission checks missing on delete, admin and API routes.
- AIB-3 Keys and secrets in frontend code.
- AIB-4 Only the happy path handled.
- AIB-5 Fake or mock data, hard-coded values, TODOs presented as working features.
- AIB-6 Invented package names or outdated APIs.
- AIB-7 The same logic implemented several different ways in different files.
- AIB-8 A new fix breaking an older feature.

---

## 8. How much to trust this data

- **Official or standards sources:** OWASP, W3C WCAG, Android developer guidelines, Apple App Review, Chrome developer blog.
- **Research:** recent arXiv preprints (not necessarily peer reviewed).
- **Industry and community:** QA vendor blogs, Wikipedia, DEV/Indie Hackers posts. Useful for ideas; vendors also sell tools.
- **General QA knowledge added by the compiler:** many individual checks (especially desktop, plugin, API and "other") go beyond the sources. Treat them as a checklist, not as measured statistics about which bugs are most common.
- Social platforms were thinly represented in search results, so this is not a survey of Reddit, X or YouTube.
- Standards change. Re-check versions before relying on them.

## 9. Sources

- https://top10.owasp.org/2025/0x00_2025-Introduction/
- https://cloudsecurityalliance.org/articles/the-owasp-top-10-for-llm-applications-2026-what-changed-and-why-it-matters
- https://w3.org/WAI/standards-guidelines/wcag/new-in-22/
- https://developer.android.com/develop/quality-guidelines/core-app-quality
- https://developer.apple.com/distribute/app-review
- https://developer.chrome.com/blog/eyeos-journey-to-testing-mv3-service%20worker-suspension
- https://www.mintlify.com/addyosmani/web-quality-skills/concepts/thresholds
- https://www.browserstack.com/guide/how-to-perform-website-qa-testing
- https://marker.io/blog/website-bugs-examples
- https://www.browserstack.com/guide/how-to-find-bugs-on-mobile-app
- https://www.testdevlab.com/blog/how-to-test-desktop-applications-easily-and-effectively
- https://www.tricentis.com/learn/installation-testing
- https://www.testsprite.com/blog/how-to-test-a-saas-application-a-complete-quality-guide
- https://bug0.com/knowledge-base/saas-testing
- https://testlio.com/blog/chatbot-testing
- https://support.testlio.com/support/solutions/articles/39000019891-ai-testing-handbook-a-practical-guide-for-testers
- https://arxiv.org/pdf/2611.27424
- https://arxiv.org/pdf/2610.04403
- https://arxiv.org/pdf/2607.09999
- https://pypi.org/project/simurg/1.0.4/
- https://github.com/WordPress/plugin-check/issues/183
- https://www.gamedeveloper.com/game-platforms/12-most-common-bugs-in-mobile-games-quality-assurance
- https://en.wikipedia.org/wiki/Vibe_coding
