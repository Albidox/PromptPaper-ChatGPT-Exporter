# Backlog

This file breaks upcoming work into small task groups that can later be converted into GitHub issues or used directly in Codex prompts.

The goal is to keep tasks small enough that one Codex prompt can usually handle one task group.

## Bootstrap

- create Vite React TypeScript app
- add ESLint
- add Prettier
- add Vitest
- add base folder structure
- verify local dev build works

## Extension Shell

- add Manifest V3 manifest
- create popup entry
- create options entry
- create background/service worker entry
- create content entry
- verify extension loads as unpacked in Chrome

## Extraction

- detect ChatGPT page
- detect standard chat surface
- identify assistant messages
- identify conversation-level container
- extract latest assistant response
- extract whole conversation
- detect streaming completion

## Export

- design shared export model
- define block/content types
- evaluate DOCX library
- evaluate PDF approach
- implement filename utility
- map extracted content into shared model

## UI

- add popup skeleton
- add options page skeleton
- add inline assistant export button placeholder
- add top-area conversation export control placeholder
- wire toolbar-triggered activation

## Settings and Storage

- define version 1 settings list
- add local settings storage
- add default export format setting
- add content inclusion setting
- add filename preference setting

## Testing Foundations

- add parser test folder
- add conversion test folder
- add popup/options UI test setup
- add first smoke test structure

## Stretch / Later

- selected-message export
- Deep Research parser adapter
- stronger table handling
- stronger math fallback
- better formatting fidelity