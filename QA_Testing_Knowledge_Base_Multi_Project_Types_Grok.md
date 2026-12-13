# Comprehensive QA / Software Testing Knowledge Base
## For AI Coding Agents Acting as Expert QA / Project Testers
### Covers: Websites, Web Apps, Desktop Apps, Mobile Apps (iOS/Android), SaaS, Browser Extensions/Plugins, AI Chat / LLM Apps, and General Software Projects

**Purpose of this document**  
This is a refined, structured collection of real-world testing categories, common bug patterns, checklists, and severity considerations gathered from professional QA sources (2024–2026).  
Use this knowledge base to build a reusable skill/prompt so an AI agent can:  
1. Ask the user what type of project it is.  
2. Apply the correct specialized checklists.  
3. Systematically hunt for UI/UX, functional, visual, performance, security, accessibility, compatibility, and domain-specific bugs.  
4. Report findings clearly with severity, steps to reproduce, and expected vs actual behavior.

---

## 1. Universal Testing Categories (Apply to Almost Every Project)

### 1.1 Functional Testing
- Core user journeys work end-to-end (happy path + critical alternatives).
- Forms: required fields, validation messages, boundary values, special characters, very long input, paste behavior, concurrent submissions.
- Buttons, links, menus, gestures respond correctly and do the intended action.
- State management: loading, empty, error, success, offline, partial failure.
- Business logic and calculations are accurate.
- CRUD operations (Create, Read, Update, Delete) work correctly and consistently.
- Search, filters, sorting, pagination behave as expected.
- Edge cases and negative testing (invalid inputs, missing data, race conditions).

### 1.2 UI / Visual Testing
- Layout consistency (alignment, spacing, fonts, colors, icons).
- No overlapping elements, text truncation, or cut-off content.
- Images, icons, SVGs render correctly (no broken images, correct aspect ratios).
- Responsive / adaptive layouts across target viewports.
- Visual hierarchy and readability.
- Dark mode / light mode / high-contrast mode correctness (if supported).
- Animations and transitions are smooth (no jank, correct timing, no layout shift).
- Loading indicators, skeletons, progress bars appear and disappear correctly.
- Tooltips, modals, popovers, dropdowns position and behave properly.
- Z-index / stacking context issues.

### 1.3 UX / Usability Testing
- Intuitive navigation and information architecture.
- Clear feedback for every user action.
- Error messages are helpful and actionable (not just technical).
- Consistent interaction patterns.
- Minimal unnecessary steps to complete primary tasks.
- Keyboard navigation and focus management.
- Touch target sizes (minimum 44×44 px / points recommended).
- Onboarding and first-time user experience clarity.

### 1.4 Accessibility (a11y)
- WCAG 2.1 / 2.2 AA compliance basics.
- Color contrast ratios.
- Screen reader support (labels, roles, announcements).
- Keyboard-only operability.
- Focus indicators visible.
- Alternative text for images.
- Form labels and error associations.
- No content that relies solely on color or motion.

### 1.5 Performance
- Load / startup time.
- Responsiveness under normal and peak load.
- Memory usage and leaks over long sessions.
- Smooth scrolling and animations (target 60 fps).
- Network efficiency (payload size, caching, lazy loading).
- Battery / resource impact (especially mobile & desktop).

### 1.6 Security (Baseline)
- Authentication & session management (login, logout, timeout, concurrent sessions).
- Authorization / access control (role-based, privilege escalation attempts).
- Input validation & sanitization (XSS, injection risks).
- Sensitive data handling (storage, transmission, logging).
- HTTPS / TLS enforcement.
- CSRF, clickjacking, insecure direct object references where applicable.

### 1.7 Compatibility & Environment
- Different browsers / OS versions / devices.
- Different screen sizes, densities, orientations.
- Network conditions (slow, offline, intermittent).
- Localization / internationalization (if applicable).
- Permissions (camera, location, notifications, etc.) grant / deny / “don’t ask again” paths.

### 1.8 Reliability & Error Handling
- Graceful degradation.
- Crash recovery / state persistence.
- Meaningful error states and recovery paths.
- Logging of critical failures (without leaking sensitive data).

### 1.9 Regression & Change Impact
- Previously working features still work after changes.
- Visual regression (screens still look correct).

---

## 2. Project-Type Specific Knowledge

### 2.1 Websites & Web Applications
**High-priority focus areas:**
- Cross-browser (Chrome, Firefox, Safari, Edge — latest + previous major versions).
- Responsive design (mobile-first or desktop-first breakpoints).
- Core Web Vitals (LCP, INP/CLS, FCP).
- Forms, navigation, deep links, browser back/forward, 404 handling.
- SEO basics (meta tags, headings, sitemap if relevant) — optional for pure apps.
- Cookie / storage consent and privacy banners.
- Progressive Web App features if claimed (offline, installability).

**Common bugs:**
- Broken responsive layouts on specific viewports.
- Form submission succeeds in UI but data never reaches backend.
- Session expiration mid-flow (especially payment or multi-step forms).
- Cross-browser CSS differences (flex/grid, fonts, scrollbars).
- Accessibility failures on keyboard/screen reader.
- Performance regressions after adding third-party scripts.

### 2.2 Mobile Apps (iOS & Android)
**High-priority focus areas:**
- Installation, first launch, updates, uninstall/reinstall.
- Device matrix (different screen sizes, OS versions, low-end vs flagship).
- Touch targets, gestures, orientation changes.
- Permissions lifecycle (grant, deny, “don’t ask again”, settings changes).
- App lifecycle (background, foreground, kill, low memory, process death).
- Network switching (Wi-Fi ↔ cellular), offline mode, airplane mode.
- Push notifications (delivery, deep links, permission states).
- Battery, memory, thermal behavior.
- Platform-specific: iOS (ATT, VoiceOver, safe areas), Android (back button, TalkBack, different manufacturers).
- Store compliance (privacy labels, screenshots match current build, permission justifications).

**Common bugs:**
- Keyboard covers input fields.
- Crash on cold start or after backgrounding.
- Memory leaks after long sessions or list scrolling.
- Broken deep links or notification routing.
- Incorrect behavior when permission is denied.
- Dark mode contrast or layout issues.
- Different behavior on older OS versions.

### 2.3 Desktop Applications (Native + Electron/Tauri/etc.)
**High-priority focus areas:**
- Installation, upgrade, uninstallation, clean residual files.
- Window management (resize, maximize, multi-monitor, DPI scaling).
- Native menus, keyboard shortcuts, system tray / menu bar.
- File system interactions (open/save dialogs, drag-drop, permissions).
- Offline behavior and local data storage.
- Auto-update flows and rollback.
- Resource usage (CPU, memory, disk) over long sessions.
- Cross-OS differences (Windows, macOS, Linux) — especially Electron.
- Security: local credential storage (Keychain / Credential Manager), IPC security (Electron contextIsolation, nodeIntegration, preload validation).

**Common bugs (especially Electron):**
- Memory growth / leaks.
- Window state not restored correctly.
- DPI / scaling issues on high-res or mixed-DPI monitors.
- Native dialogs or file pickers failing.
- Auto-update breaks or leaves app in broken state.
- Insecure IPC allowing renderer → Node privilege escalation.
- Different rendering or font behavior across OSes.

### 2.4 SaaS / Multi-Tenant Applications
**Critical unique areas:**
- **Tenant isolation** (highest severity):  
  - User from Tenant A cannot see/modify data of Tenant B via UI, API, URL manipulation, search, exports, reports, files, notifications.  
  - Switching workspaces clears previous context.  
  - Deleting/suspending a tenant fully removes access.
- Roles & permissions matrix (Admin, Member, Guest, custom roles) — every action tested per role.
- Invitation / onboarding / offboarding flows (link expiry, role assignment, deprovisioning).
- Billing & subscription logic:  
  - Plan limits enforced.  
  - Upgrades/downgrades take effect correctly.  
  - Failed payments, trials, grace periods, invoices.  
  - Feature flags tied to plans.
- Multi-user concurrency within a tenant.
- SSO / SAML / OAuth / SCIM if offered.
- Audit logs and activity feeds scoped correctly to tenant.
- Data export / deletion (GDPR-style) completeness.

**Common high-severity bugs:**
- Cross-tenant data leakage (IDOR, missing tenant_id filters).
- Privilege escalation inside a tenant.
- Billing edge cases (plan change mid-cycle, concurrent upgrades).
- Caching of previous tenant data.

### 2.5 Browser Extensions & Plugins
**High-priority focus areas:**
- Manifest V3 compliance (service workers instead of persistent background pages, no remote code execution, proper CSP).
- Permissions: least privilege principle; optional permissions; host permissions scoped correctly.
- Content script injection on target pages (including dynamic sites).
- Message passing between popup / options / content script / service worker (schema mismatches, timing issues).
- Storage (chrome.storage vs localStorage, quotas, conflicts).
- Popup, options page, side panel UI.
- Behavior on page navigation, SPA route changes, back/forward cache.
- Performance impact on host pages (memory, CPU, network).
- Incognito / guest profile behavior.
- Cross-browser differences (Chrome, Edge, Firefox, Safari if supported).
- Update and first-install onboarding.
- Security: no leaking of credentials/cookies, no excessive data collection.

**Common bugs:**
- Service worker suspends and loses state (MV3).
- Content script fails on certain page structures or after site updates.
- Message handlers drop messages or have race conditions.
- Over-broad permissions or privacy issues.
- Memory leaks from long-running content scripts.
- Popup blank or broken after browser update.
- Conflicts with other extensions.

### 2.6 AI Chat Apps / LLM-Powered Applications
**Unique testing layers (on top of normal UI/functional):**
- **Answer quality & groundedness**:  
  - Golden dataset of real user questions with required facts / must-not-include items.  
  - Hallucination detection (especially out-of-scope questions → should say “I don’t know”).  
  - Consistency across multiple runs of the same prompt.
- Prompt injection & jailbreak resistance (OWASP LLM Top 10).
- Context / memory handling in multi-turn conversations (topic drift, preference retention).
- Tool / function calling correctness (if agentic): right tool, correct arguments, proper error handling when tool fails.
- Safety, bias, toxic content, PII leakage.
- Latency, streaming behavior, cancellation / stop generation.
- UI specific to chat: message history, regenerate, edit, copy, feedback buttons, loading/streaming indicators, markdown rendering, code blocks, tables.
- RAG-specific: retrieval accuracy, citation correctness, handling of updated source documents.
- Rate limiting, token limits, cost controls (if applicable).

**Common bugs:**
- Confident hallucinations on policies, prices, or facts.
- Prompt injection succeeds (system prompt leakage or instruction override).
- Conversation memory loss or contradiction after a few turns.
- Tool calls succeed in the model’s eyes but actually fail silently.
- Streaming UI glitches or incomplete responses.
- Unsafe or biased outputs on edge prompts.

### 2.7 Other / Hybrid Projects
- Combine the relevant sections above.
- Always start with the universal categories, then layer the type-specific ones.

---

## 3. Recommended Testing Process for the AI Agent

1. **Clarify project type** with the user (Website / Web App / Desktop / Mobile / SaaS / Extension / AI Chat / Other). Ask for platform details (e.g., Electron, React Native, Next.js, etc.) and key features / critical flows.
2. **Gather context**: tech stack if known, target users, must-work features, known pain points.
3. **Prioritize**: Critical user journeys first → high-severity security/isolation → UI/UX polish → performance → edge cases.
4. **Systematic exploration**:
   - Happy paths
   - Negative / boundary / edge cases
   - State transitions
   - Cross-cutting concerns (auth, permissions, network, accessibility)
5. **Report format** (suggested):
   - Summary of coverage
   - List of issues sorted by severity (Critical / High / Medium / Low / Suggestion)
   - For each issue: Title, Severity, Location/Steps to Reproduce, Expected vs Actual, Suggested fix direction (optional), Screenshots/logs if available
6. **Iterate**: After fixes, re-test affected areas + regression of nearby features.

---

## 4. Severity Guidelines (General)

- **Critical**: Data loss, security breach, cross-tenant leakage, complete feature unavailability for core flow, crash on main path, legal/compliance violation.
- **High**: Major functional breakage, significant UX blockers, performance that makes the app unusable, important accessibility failures.
- **Medium**: Noticeable UI bugs, non-critical features broken, moderate performance issues, incomplete error handling.
- **Low / Suggestion**: Polish, minor visual inconsistencies, nice-to-have improvements, edge cases with low probability.

---

## 5. Sources & Notes (for transparency)

This knowledge base synthesizes patterns and checklists from professional sources including:
- Multiple 2025–2026 web/mobile/SaaS testing checklists
- OWASP-related guidance (web, mobile, LLM)
- Chrome extension Manifest V3 and security best practices
- Electron-specific testing and security considerations
- AI/LLM evaluation practices (golden datasets, groundedness, prompt injection)
- Real-world bug patterns reported by QA teams

It is intentionally practical and actionable rather than purely theoretical.

---

**End of Knowledge Base**  
Use this document as the foundation to create a strong system prompt / skill for an AI QA agent. The agent should adapt the depth of testing based on project type and the information the user provides.