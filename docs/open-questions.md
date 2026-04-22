# Open Questions

This file tracks the small set of decisions that are not fully locked yet.

These are active questions that may need technical validation, implementation spikes, or scope clarification before finalizing.

## Current Open Questions

### 1. Final PDF approach

A final PDF generation method has not been locked yet.

Why it is open:
- the best approach depends on output quality, implementation complexity, and browser-extension practicality
- a small technical spike is needed before choosing the final path

### 2. Exact version 1 settings list

The extension will have a settings/options page, but the exact first-release settings list is not fully finalized.

Why it is open:
- the project should avoid too many settings in version 1
- only the most useful and practical preferences should be included first

### 3. Realistic table handling strategy

Table support is planned, but the exact version 1 handling level is still open.

Why it is open:
- exact visual fidelity may be hard across export formats
- version 1 may need a simplified but readable table strategy

### 4. Realistic math fallback strategy

Math and LaTeX handling is expected where practical, but the fallback behavior is not fully locked.

Why it is open:
- full fidelity may not be realistic in the first release
- a clear fallback is needed if exact rendering is too difficult

### 5. Whether selected-message export is true version 1 or stretch-version 1

Selected-message export is valuable, but it is not fully locked as core version 1 scope yet.

Why it is open:
- it adds extra UI and selection logic
- it may be better treated as a stretch goal unless implementation stays simple

### 6. How Deep Research support should be phased if it is harder than normal chat parsing

Deep Research support is a target, but the exact rollout plan is still open if its parsing turns out to be significantly harder.

Why it is open:
- Deep Research page structure may differ from normal chat pages
- implementation may need a phased approach instead of treating it exactly the same as standard chat support