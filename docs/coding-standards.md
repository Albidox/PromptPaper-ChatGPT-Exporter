# Coding Standards

This document defines the basic coding guardrails for PromptPaper.

The goal is to keep the codebase simple, modular, understandable, and aligned with the locked version 1 direction.

## Core Standards

- use TypeScript everywhere practical
- prefer small, focused modules
- prefer readable code over clever code
- keep version 1 simple
- do not overengineer early features
- keep folder and file structure beginner-friendly
- write code that is easy to test and easy to explain

## Architecture Standards

- avoid mixing DOM extraction with export formatting
- keep site-specific logic in separate folders
- keep parser logic separate from UI logic
- keep export model logic separate from output-format logic
- keep settings/storage logic separate from page parsing logic
- use a shared internal export model between extraction and exporters
- avoid tight coupling between unrelated modules

## TypeScript and Function Standards

- use clear function and variable names
- prefer explicit types for important data structures
- keep function responsibilities narrow
- avoid long multi-purpose functions
- prefer small reusable utilities where practical
- keep complex data transformations isolated and named clearly

## React Standards

- avoid giant React components
- keep UI components focused on one responsibility
- move non-UI logic out of components when practical
- keep popup/options UI simple and maintainable
- do not hide core behavior inside deeply nested component trees

## Dependency Standards

- do not add libraries without a clear reason
- prefer fewer dependencies where practical
- document why a new library is being added if it affects core architecture
- avoid adding heavy libraries for problems that can be solved simply

## Testing Standards

- add tests for important parsing utilities
- add tests for important conversion utilities
- keep important logic testable outside large UI components
- avoid designs that make parser behavior impossible to test in isolation

## Product Guardrails

- no monetization code in version 1
- no backend code in version 1
- no analytics or tracking code in version 1
- no cloud storage code in version 1
- do not introduce licensing, subscription, payment, or upgrade flows
- do not change locked stack choices without explicit direction

## Maintenance Standards

- prefer maintainable structure over short-term hacks
- expect third-party DOM changes and keep parser code reasonably defensive
- document important new decisions when architecture or scope changes
- keep generated code aligned with repo docs, acceptance criteria, and decision log