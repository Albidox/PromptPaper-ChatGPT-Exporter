# Test Strategy

This document defines the testing direction for PromptPaper.

The goal is to keep version 1 practical while still building enough test coverage to protect the most important logic.

## Test Levels

### Unit Tests

Unit tests should cover small isolated logic pieces.

Primary targets:

- DOM extraction logic
- export model conversion
- filename generation
- settings transformation logic
- small utilities related to export behavior

### UI Tests

UI tests should cover extension UI behavior that is stable and easy to validate.

Primary targets:

- popup behavior
- options/settings page behavior
- settings state updates
- basic user interaction flows inside extension-owned UI

### Smoke Tests

Smoke tests should validate that the main extension flow works at a basic level.

Primary targets:

- page activation
- content script injection
- basic export trigger flow
- key integration checkpoints

### Full End-to-End Tests Later

Full end-to-end tests against live ChatGPT pages are useful, but they should come later.

Reason:

- they are more fragile
- they require more maintenance
- they depend on third-party DOM behavior

These tests should not be the first testing priority for version 1.

## Version 1 Practical Strategy

For version 1, the testing strategy should be:

- focus first on parser and conversion unit tests
- add popup and options UI tests
- do basic smoke validation for page activation and export flow
- postpone full ChatGPT end-to-end automation until later

This keeps testing useful without creating too much early overhead.

## What Must Be Testable

The project structure should make these areas testable:

- DOM extraction logic
- export model conversion
- filename generation
- settings persistence
- activation and injection behavior

## Testability Rules

To support reliable testing, the codebase should follow these rules:

- keep DOM parsing logic separated from UI components
- keep export model conversion separated from final output rendering
- keep filename generation in small reusable utilities
- keep settings logic isolated from page DOM logic
- avoid putting too much logic directly inside large UI files
- prefer modular functions that can be tested independently

## Version 1 Testing Priority Order

1. parser unit tests
2. conversion/export-model unit tests
3. filename utility tests
4. popup/options UI tests
5. smoke tests for activation and basic export flow
6. fuller end-to-end coverage later