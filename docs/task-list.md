# Task List

This document breaks PromptPaper into simple work items that can later be turned into GitHub issues, milestones, or Codex tasks.

## Planning

- finalize acceptance criteria
- finalize decision log
- finalize architecture overview
- prepare Codex prompts

## Bootstrap

- create Vite React TypeScript app
- configure Chrome extension structure
- add manifest
- add linting
- add formatting
- add test setup

## Extension Shell

- create popup entry
- create options/settings entry
- create background/service worker entry
- create content/injection entry

## ChatGPT Integration

- detect supported ChatGPT pages
- inject UI after toolbar click
- identify assistant messages
- identify conversation-level container
- detect streaming state

## Export Model

- design shared internal document model
- map DOM content into export model
- support paragraphs, headings, lists, code, links, and quotes
- define image-link handling
- define table handling
- define math handling

## DOCX Export

- choose DOCX library
- map shared model to DOCX output
- test basic export
- test filename rules

## PDF Export

- run PDF spike
- choose PDF approach
- build first export path
- test code blocks, tables, and layout

## UI

- build inline assistant buttons
- build top-area export controls
- add immediate download behavior
- build settings page
- add settings persistence

## Testing

- add parser unit tests
- add conversion unit tests
- add popup/options UI tests
- add smoke tests for ChatGPT page flow

## Stretch

- selected messages export
- Deep Research adapter improvements
- stronger table handling
- stronger math handling
- better formatting fidelity