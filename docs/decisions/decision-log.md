# Decision Log

This file records the current product, scope, UI, technical, privacy, testing, and roadmap decisions for PromptPaper.

It is intended to act as an early source of truth for planning and future Codex-guided development.

Decision status meanings:

- **Locked** = decided for version 1 direction unless explicitly changed later
- **Open** = not fully finalized yet and may require technical validation or implementation spike
- **Deferred** = intentionally postponed for later, not part of version 1 acceptance

---

## Product Decisions

**Locked — Project working name: PromptPaper: ChatGPT Exporter**  
Reason: useful as a practical working identity during planning and early build stages.  
Impact: branding may still be refined later for broader multi-site support.

**Locked — Build an independent implementation only**  
Reason: the project must have similar functionality without copying protected work from existing extensions.  
Impact: all code, branding, store listing text, screenshots, and implementation details must be original.

**Locked — Do not copy branding, store listing text, screenshots, or source code from any reference extension**  
Reason: protects the project from legal, ethical, and product-quality issues.  
Impact: reference tools may inform functionality direction only, not implementation reuse.

**Locked — No licensing system in version 1**  
Reason: version 1 should stay lightweight and utility-first.  
Impact: no activation flow, no key validation, and no entitlement checks.

**Locked — No payment system in version 1**  
Reason: monetization is intentionally out of scope for the first release.  
Impact: no billing integration, checkout flow, or payment UI is needed.

**Locked — No subscription system in version 1**  
Reason: version 1 is a simple local utility, not a paid SaaS product.  
Impact: no recurring access logic or subscription state handling is required.

**Locked — No activation flow in version 1**  
Reason: unnecessary complexity for an early local utility extension.  
Impact: user should be able to install and use the extension directly.

**Locked — No upgrade flow in version 1**  
Reason: version 1 should avoid feature gating and account-style product complexity.  
Impact: no tier comparison, upsell messaging, or upgrade UI is needed.

**Locked — No paid gating in version 1**  
Reason: product direction is utility-first, not monetization-first.  
Impact: all included features should be directly usable without unlock flow.

**Locked — Version 1 should be simple, practical, and utility-first**  
Reason: this reduces delivery risk and keeps the first release realistic.  
Impact: prioritization should favor reliable export over feature expansion.

**Locked — Project should be prepared for Codex-heavy development**  
Reason: the project is expected to rely heavily on structured AI-assisted implementation later.  
Impact: docs, task structure, architecture notes, and acceptance criteria must remain clean and explicit.

---

## Scope Decisions

**Locked — Version 1 supports ChatGPT only**  
Reason: single-site focus reduces complexity and improves delivery speed.  
Impact: extraction logic can be optimized for ChatGPT first without needing cross-site abstractions everywhere immediately.

**Locked — Version 1 supports Chrome only**  
Reason: Chrome-first scope keeps browser-extension complexity smaller.  
Impact: no Firefox, Edge, or Safari-specific packaging work is required in version 1.

**Locked — Version 1 targets normal chats and Deep Research pages**  
Reason: both are part of intended ChatGPT export coverage.  
Impact: extraction design should allow separate parsing logic where page structures differ.  
Impact note: Deep Research support implies a separate parser adapter or equivalent isolation layer.

**Locked — Version 1 export targets are single response and full conversation**  
Reason: these provide the highest practical value for the first release.  
Impact: UI and export flow should support both response-level and conversation-level export clearly.

**Deferred — Selected messages export**  
Reason: useful, but it adds extra UI and selection logic beyond initial scope.  
Impact: architecture should avoid blocking it later, but it is not required for version 1 acceptance.  
Impact note: selected-message export implies extra UI, message selection state, and export subset logic.

**Locked — Exports should support inclusion of user messages and assistant messages**  
Reason: many users need full context, while some may want assistant-only output.  
Impact: settings and export mode logic must allow content inclusion choices.

**Locked — Export should happen only after streaming is complete**  
Reason: exporting incomplete streamed responses would reduce reliability.  
Impact: the extension must detect active generation state before export begins.

**Locked — For very long chats, warn before auto-collecting the whole conversation**  
Reason: long-thread collection may take time and visibly affect the page.  
Impact: long conversation export requires a user-facing warning or confirmation step.

**Locked — Version 1 export formats are DOCX and PDF**  
Reason: these are the primary document formats required for the product.  
Impact: both export paths must be supported by the shared internal export model.

---

## UI Decisions

**Locked — Main export controls should appear in the top/header area for conversation-level export**  
Reason: this is the clearest place for full-chat actions.  
Impact: the content script or injected UI must identify a stable conversation-level insertion point.

**Locked — Inline export buttons should exist on assistant messages**  
Reason: single-response export should be fast and obvious to use.  
Impact: message-level UI logic must identify assistant responses reliably.

**Locked — Export click should trigger immediate download**  
Reason: version 1 should feel fast and utility-oriented, with minimal extra flow.  
Impact: no extra review wizard or multi-step export flow is required by default.

**Locked — A settings/options page is required**  
Reason: users need basic control over export behavior and preferences.  
Impact: options page implementation is part of version 1 scope.

**Locked — UI should stay clean, practical, and lightweight**  
Reason: the extension should integrate into ChatGPT without creating clutter.  
Impact: injected controls should avoid excessive visual noise and unnecessary permanent UI elements.

**Locked — Toolbar click should trigger activation**  
Reason: matches the minimal-permissions and action-triggered direction.  
Impact: extension behavior should avoid unnecessary always-on work when possible.

---

## Tech Decisions

**Locked — Use TypeScript**  
Reason: improves maintainability, clarity, and safer refactoring.  
Impact: all core application code should follow typed implementation patterns.

**Locked — Use React**  
Reason: suitable for popup, options, and extension UI components.  
Impact: UI structure should follow component-based implementation.

**Locked — Use Vite**  
Reason: fast setup and practical developer experience for modern frontend projects.  
Impact: project bootstrap and build configuration should align with Vite workflow.

**Locked — Use a clean modular architecture**  
Reason: separation of concerns is necessary for maintainability and Codex-guided development.  
Impact: parsing, UI, export, and storage logic should remain separated.

**Locked — Version 1 should be fully client-side**  
Reason: privacy, simplicity, and lower operational cost.  
Impact: all extraction and document generation should run locally in the browser.

**Locked — No backend in version 1**  
Reason: backend would add cost, privacy overhead, and unnecessary complexity.  
Impact: no server APIs, accounts, cloud sync, or remote conversion infrastructure.

**Locked — Minimal permissions preferred**  
Reason: reduces review friction and improves user trust.  
Impact: permission requests should stay narrow and justified.

**Locked — Local browser storage is acceptable for preferences**  
Reason: local preference storage is useful and does not break the privacy-first approach.  
Impact: settings can be stored in extension-managed local storage such as `chrome.storage`.

**Locked — Site-specific extraction must stay separate from export logic**  
Reason: export pipelines should not depend directly on fragile page DOM assumptions.  
Impact: parsing output should be normalized before DOCX/PDF generation.

**Locked — Normal ChatGPT chat parsing should stay separate from Deep Research parsing**  
Reason: page structure and extraction rules may differ.  
Impact: parser design should allow separate adapters or equivalent modular separation.

**Locked — Use a shared export model between extraction and output generation**  
Reason: one internal document model makes multiple export formats easier to support consistently.  
Impact: DOCX and PDF pipelines should consume the same structured representation.

**Locked — Architecture should stay open for future multi-site support**  
Reason: the long-term direction includes Gemini, Claude, Perplexity, and others.  
Impact: site adapters must remain isolated and avoid being hard-wired into export logic.  
Impact note: future multi-site support implies site-specific adapters must stay isolated from core export behavior.

**Open — Final PDF export method**  
Reason: the best practical PDF approach should be chosen only after a technical spike.  
Impact: PDF implementation details should remain flexible until tested.

**Open — Exact image handling strategy in version 1**  
Reason: embedded images may increase complexity depending on extraction and export method.  
Impact: version 1 may use link-based fallback if embedded export is not reliable enough.

**Open — Exact math/LaTeX handling method in version 1**  
Reason: full fidelity may be difficult depending on document pipeline constraints.  
Impact: version 1 needs a clear fallback path if full math rendering is not feasible.

---

## Privacy Decisions

**Locked — Zero analytics**  
Reason: the product should not collect usage telemetry in version 1.  
Impact: no event tracking system should be added.

**Locked — Zero tracking**  
Reason: privacy-first product direction.  
Impact: no user behavior tracking, profiling, or remote monitoring.

**Locked — Zero cloud storage**  
Reason: version 1 should keep all user data local.  
Impact: no server-side persistence and no account-based document storage.

**Locked — Local-only storage**  
Reason: local storage satisfies the project’s settings needs without privacy compromise.  
Impact: preferences and simple extension state should remain browser-local.

**Locked — `chrome.storage` is allowed**  
Reason: it is the standard local storage mechanism for browser extensions.  
Impact: preference persistence should use extension-supported local storage patterns.

**Locked — Privacy policy should exist from day one**  
Reason: supports Chrome Web Store readiness and user trust even with no tracking.  
Impact: documentation and publish-prep work should include a privacy policy early.

---

## Testing Decisions

**Locked — Unit tests for parsing and conversion logic**  
Reason: the parser and export model are core reliability points.  
Impact: parsing and transformation logic should be designed to be testable in isolation.

**Locked — UI tests for popup/options**  
Reason: popup and settings behavior are stable enough to test early.  
Impact: UI state and settings behavior should not be tightly coupled to live ChatGPT pages.

**Locked — Smoke tests first**  
Reason: simple safety checks give useful confidence without excessive early overhead.  
Impact: initial automation should focus on core flows rather than deep full-journey coverage.

**Deferred — Fuller end-to-end testing later**  
Reason: page-level end-to-end flows are valuable but more fragile and costly early on.  
Impact: architecture should not block later E2E automation, but it is not a first acceptance requirement.

**Locked — Accept that ChatGPT DOM changes may require maintenance updates**  
Reason: the extension depends on a third-party UI that may change over time.  
Impact: parsing logic should be reasonably defensive and maintainable.

**Locked — DOM extraction logic should be balanced between speed and resilience**  
Reason: version 1 should avoid both fragile shortcuts and unnecessary overengineering.  
Impact: parser design should be practical, testable, and moderately defensive.

**Locked — Console-only error logging in version 1**  
Reason: debugging support is needed, but external logging would conflict with privacy goals.  
Impact: no remote crash logging service should be included in version 1.

---

## Roadmap Decisions

**Deferred — Multi-site support**  
Reason: valuable long-term direction, but not part of version 1 acceptance.  
Impact: version 1 architecture should keep future adapters possible without implementing them now.

**Deferred — Future platform priority order: Gemini, Claude, Perplexity, Microsoft Copilot**  
Reason: these are the most likely next platforms after ChatGPT.  
Impact: future roadmap planning can use this order unless product priorities change.

**Deferred — Better formatting fidelity**  
Reason: first release should prioritize reliable export over pixel-level accuracy.  
Impact: formatting improvements can be layered in later once core export stability exists.

**Deferred — Advanced document polish features**  
Reason: cover pages, table of contents, headers, footers, and similar features are useful but not necessary for version 1.  
Impact: export architecture should allow later enhancement without requiring them now.

**Deferred — Selected messages export**  
Reason: useful future feature, but outside first practical release scope.  
Impact: message identity and export model design should avoid blocking partial-export support later.

**Deferred — Broader platform growth beyond a solo local utility**  
Reason: version 1 should stay simple, but the product may expand later.  
Impact: architecture should remain scalable enough for future growth without turning version 1 into an overbuilt system.

---

## Current Open Decisions to Revisit Later

- final public-facing brand name
- final Chrome Web Store title wording
- final PDF generation method
- exact image handling path in version 1
- exact math/LaTeX handling path in version 1
- exact Deep Research DOM adaptation details