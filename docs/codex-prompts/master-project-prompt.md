# Master Project Prompt

## Project Identity

**Project name:** PromptPaper: ChatGPT Exporter

## Main Goal

Build an independent Chrome extension that exports ChatGPT content to DOCX and PDF.

This project should provide similar functionality to existing chat export tools, but it must be implemented independently.

Important:

- do not copy branding
- do not copy store listing text
- do not copy screenshots
- do not copy source code

## Locked Constraints

The following decisions are locked for the current project direction:

- TypeScript
- React
- Vite
- Chrome first
- ChatGPT first
- fully client-side in version 1
- no backend in version 1
- no analytics
- no tracking
- no license system
- no payment system
- no subscription system
- settings page required
- minimal permissions
- action-triggered activation where possible

## Functional Direction

The extension should be planned and built with this direction:

- single response export
- full conversation export
- selected messages later
- inline response buttons
- top-area conversation controls
- real DOCX export
- PDF export
- support normal chat content
- target Deep Research support as part of planned extraction scope

## Architecture Rules

The project must follow these architecture rules:

- separate site-specific parsing from export logic
- use a shared export model between extraction and document generation
- prepare for future multi-site support
- keep code modular and maintainable
- keep the project structure beginner-friendly
- prefer practical simplicity over unnecessary complexity

## Instruction to Codex

When generating files or making implementation suggestions for this project:

- do not overengineer
- do not add monetization
- do not add backend
- do not change locked decisions unless explicitly instructed
- keep the codebase clean and understandable
- explain folder structure clearly
- explain implementation reasoning clearly
- prefer maintainable solutions over clever but fragile ones