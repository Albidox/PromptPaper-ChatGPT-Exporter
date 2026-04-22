# Workflow Guide

This document defines the basic working rules for PromptPaper development.

The goal is to keep the project organized, stable, and easy to manage during Codex-heavy development.

## Branch Rules

- do not work directly on `main`
- create a feature branch for each milestone or task group
- merge feature branches into `develop`
- merge `develop` into `main` only when the work is stable
- keep branches focused and reasonably small
- avoid mixing unrelated work in one branch

### Suggested branch naming examples

- `feature/m1-extension-shell`
- `feature/m2-chatgpt-parser`
- `feature/m3-shared-export-model`
- `feature/m4-docx-export`
- `feature/m5-pdf-export`
- `feature/m6-ui-settings`
- `feature/m7-hardening`
- `docs/decision-log-update`
- `test/parser-fixtures`

## Commit Rules

Use clean, short, readable commit messages.

Examples:

- `docs: refine decision log`
- `chore: bootstrap vite react typescript app`
- `feat: add manifest v3 shell`
- `feat: add shared export model`
- `test: add parser unit fixtures`

### Commit message guidance

- use a clear prefix such as `docs`, `chore`, `feat`, `fix`, `refactor`, or `test`
- keep each commit focused on one kind of change
- avoid vague messages like `update files` or `changes`
- prefer small meaningful commits over very large mixed commits

## Codex Rules

Codex must follow the project decisions already documented in the repo.

### Required Codex behavior

- Codex must follow locked decisions
- Codex must not introduce monetization
- Codex must not introduce backend in version 1
- Codex must not change stack choices without explicit instruction
- Codex must prefer modular files over giant files
- Codex should explain major generated structure
- Codex should keep implementation practical and maintainable
- Codex should not overengineer version 1
- Codex should respect acceptance criteria and milestone boundaries

## General Working Rules

- prefer milestone-based progress over random feature jumping
- stabilize extraction and export foundations before UI polish
- keep site-specific parsing separate from export logic
- keep the shared export model central to document generation
- treat version 1 as a practical local utility, not a platform product
- document important new decisions when they are made