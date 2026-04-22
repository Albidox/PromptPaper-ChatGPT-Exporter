# Acceptance Criteria

This document defines what must be true before version 1 of PromptPaper is considered successfully built.

## Section 1 — Version 1 Must-Have Features

Version 1 is considered functionally complete only if all of the following are true:

- the extension works on Chrome
- the extension targets ChatGPT only in version 1
- the extension supports normal ChatGPT chat pages
- the extension treats Deep Research pages as a version 1 target
- the extension can export a single response
- the extension can export a full conversation
- the extension supports DOCX export
- the extension supports PDF export
- the extension provides inline export buttons on assistant responses
- the extension provides a top/header-area export control for conversation-level export
- the extension includes a settings/options page
- the extension supports assistant-only export mode
- the extension supports all-content export mode
- the extension supports filename handling using the chat title
- the extension warns before collecting very long chats
- the extension does not export while a response is still streaming

## Section 2 — Non-Functional Rules

Version 1 is acceptable only if these non-functional constraints are respected:

- the extension is fully client-side in version 1
- there is no backend in version 1
- there is no analytics collection
- there is no tracking
- there is no cloud storage
- only local extension/browser storage is used
- permissions stay minimal
- activation should be action-triggered where practical
- the codebase maintains a clean modular architecture
- there is no licensing system
- there is no payment system
- there is no subscription system

## Section 3 — Quality Expectations

Version 1 quality is acceptable if the following standards are met:

- exported content should preserve the reading experience as closely as practical
- reliable export is more important than exact visual matching
- exact code content is more important than exact styling
- exported documents should use a neutral, clean document theme
- editable document quality should be reasonably good for DOCX output
- images may be exported as links in version 1 if embedding is not reliable enough
- tables should be preserved in a realistic simplified form in version 1 if exact fidelity is too difficult
- math and LaTeX should be supported where reasonably feasible, with a clear fallback behavior when full fidelity is not practical
- export output should remain readable, structured, and usable even when formatting is simplified

## Section 4 — Out of Scope for First Acceptance

The following are not required for version 1 to be considered successful:

- multi-site support
- advanced document polish
- cover page
- table of contents
- page numbers
- headers and footers
- branding inside exported documents
- analytics dashboards
- licensing flow
- payment flow
- subscription flow
- team features
- perfect pixel-level ChatGPT appearance matching
- full end-to-end automation from day one
- backend-powered conversion
- advanced collaboration features