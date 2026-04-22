# MVP Plan

This document defines a practical milestone sequence for building version 1 of PromptPaper.

The order is intentional.

The project should stabilize planning, extension structure, extraction, and export foundations before spending too much effort on UI polish or secondary improvements.

## Milestone 0 — Planning Lock

This milestone finishes the pre-build planning foundation.

Includes:

- architecture overview ready
- decision log ready
- acceptance criteria ready
- task list ready
- Codex prompt files ready

Goal of this milestone:

- lock the working project direction
- reduce ambiguity before code generation starts
- make the repo ready for Codex-heavy development

## Milestone 1 — Extension Shell

This milestone creates the basic Chrome extension foundation.

Includes:

- Vite + React + TypeScript project setup
- Manifest V3 structure
- popup entry point
- options/settings entry point
- background/service worker entry point
- content script entry point
- linting foundation
- formatting foundation
- test foundation

Goal of this milestone:

- get a clean extension shell running
- confirm that the project builds correctly
- establish the base structure for all later work

## Milestone 2 — Standard ChatGPT Extraction

This milestone creates the first reliable extraction layer for standard ChatGPT chat pages.

Includes:

- supported page detection
- action-triggered injection
- standard chat parsing
- assistant message identification
- conversation container identification
- streaming-state detection
- single assistant response extraction
- full conversation extraction

Goal of this milestone:

- reliably read ChatGPT page content
- support both response-level and conversation-level extraction
- avoid mixing raw page logic directly into export code

## Milestone 3 — Shared Export Model

This milestone defines the normalized internal model used by all export pipelines.

Includes:

- normalized document model
- normalized message model
- normalized block/content model
- conversion boundaries between parser output and exporters
- support planning for text, headings, lists, code, links, quotes, tables, images, and math fallbacks

Goal of this milestone:

- create one internal source of truth for exported content
- make DOCX and PDF generation share the same structured data
- keep extraction concerns separate from output-format concerns

## Milestone 4 — DOCX Export

This milestone delivers the first real export output.

Includes:

- DOCX approach selected
- real DOCX output generation
- shared model to DOCX content mapping
- chat-title-based filename handling
- first practical content-preservation validation

Goal of this milestone:

- produce useful real document output early
- validate the export model against an actual export format
- prioritize readable and editable output over visual perfection

## Milestone 5 — PDF Export

This milestone adds the second core export format after DOCX is working.

Includes:

- PDF method evaluation
- PDF method selection
- first working PDF export
- shared model to PDF mapping
- initial checks for layout, readability, and content preservation

Goal of this milestone:

- support the second required output format
- keep PDF export reliable even if formatting remains simplified
- validate that both export formats can share the same internal model

## Milestone 6 — UI and Settings

This milestone adds user-facing controls and preference handling after extraction and export foundations are working.

Includes:

- inline assistant export buttons
- top-area conversation export controls
- immediate download behavior
- settings/options page
- local settings persistence
- content inclusion rules
- default export format handling
- basic filename preference handling

Goal of this milestone:

- expose core export features to the user in a practical way
- keep the UI lightweight and useful
- avoid building too much UI before the export engine is stable

## Milestone 7 — Hardening

This milestone improves reliability and prepares the extension for repeated real use.

Includes:

- smoke tests
- parser tests
- conversion tests
- popup/options UI tests
- long-thread warning behavior
- streaming-completion checks
- parser cleanup
- basic export validation checks
- local debugging support

Goal of this milestone:

- reduce fragile behavior
- improve confidence in export correctness
- make version 1 practical to use and maintain

## Milestone 8 — Stretch Goals

These items are useful additions, but they are not required for version 1 acceptance.

Includes:

- selected messages export
- better table handling
- better math / LaTeX handling
- Deep Research hardening
- better formatting fidelity
- richer image handling
- stronger filename customization

Goal of this milestone:

- improve the product after core version 1 stability is reached
- extend export quality and feature coverage without blocking the first release