# Architecture Overview

## Purpose

PromptPaper is a Chrome extension that will run on ChatGPT pages and allow users to export chat content into DOCX and PDF.

At a high level, the extension will:

- run on ChatGPT
- extract content from the page
- convert extracted content into an internal structured model
- export that structured model into DOCX and PDF

The main idea is to separate **content extraction** from **document export**, so the project stays easier to maintain, test, and expand later.

## Main Architecture Parts

### 1. Extension shell

The extension shell is the base Chrome extension structure that connects the main pieces together.  
It will define how the extension is loaded, how different parts communicate, and how user actions trigger export behavior.

### 2. Popup / options / settings UI

This part will provide the user-facing controls for export actions and extension preferences.

It is expected to include:

- popup actions for export
- options/settings page
- export preferences
- local configuration handling

### 3. Page activation / injection

This part is responsible for activating the extension on supported ChatGPT pages.

It will handle:

- detecting supported pages
- injecting lightweight UI when needed
- triggering page-side extraction only when appropriate

### 4. ChatGPT content extraction

This part will read content from the ChatGPT page and collect the information needed for export.

It will need to support:

- normal chat content
- message boundaries
- metadata where available
- special handling for Deep Research content in version 1 scope

### 5. Shared export model

This is the internal structured representation of the exported content.

Instead of sending raw page HTML directly into export code, the extension should first convert page content into a clean shared model.

This model should represent things like:

- chat title
- messages
- roles
- text blocks
- code blocks
- tables
- images
- citations/links
- metadata where available

Both DOCX and PDF export should use this same shared model.

### 6. DOCX export pipeline

This part will convert the shared export model into a DOCX document.

The DOCX pipeline should prioritize:

- reliable content preservation
- readable document structure
- usable editable output
- simple formatting before advanced polish

### 7. PDF export pipeline

This part will convert the shared export model into a PDF document.

The PDF pipeline should prioritize:

- reliable export
- clean reading experience
- consistent output
- practical formatting for version 1

### 8. Local settings / storage

This part will store user preferences locally in the browser.

Expected examples include:

- preferred export format
- filename preferences
- content inclusion settings
- simple local extension options

Version 1 should keep storage local only.

## Important Architecture Rules

The project should follow these rules from the beginning:

- keep site-specific extraction separate from export logic
- keep ChatGPT normal chat parsing separate from Deep Research parsing
- keep version 1 fully client-side only
- keep architecture open for future multi-site support
- prefer simple maintainable structure over clever complexity
- keep shared export modeling between extraction and final document generation
- minimize tight coupling between UI code and extraction/export code

## Version 1 Architecture Direction

Version 1 is expected to follow this technical direction:

- Manifest V3
- TypeScript
- React
- Vite
- chrome.storage for local preferences
- minimal permissions
- action-triggered activation where possible

This document is only a high-level architecture direction note.  
Detailed technical design, folder-level implementation planning, and component responsibilities will be defined later.