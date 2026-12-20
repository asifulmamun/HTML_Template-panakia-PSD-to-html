---
name: testing
description: Use when checking a change, to know what checks exist and which to suggest.
---
# Testing

- No tests, linters, or CI exist in this repo.
- Planned (T-007): HTML validation and link checking. Suggested commands for the user to run (not installed):
  - `npx html-validate index.html`
  - `npx stylelint "css/style.css" "css/nav.css"` (needs a config)
- Manual check after a change: open the browser console (no errors), click every nav link, scroll to check navbar affix and WOW animations, resize below 990px and 768px.
- Report honestly what was and wasn't checked.
