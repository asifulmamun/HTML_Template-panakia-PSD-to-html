# T-002 Wire up the newsletter and buttons
**Goal:** Sign-up and "Read More"/"Sign Up" buttons do something.
**Context:** Newsletter inputs aren't in a `<form>`, email input has invalid `type="textarea"`; buttons have no action; class typo `byn-default`.
**Steps:** Ask the user for the mailing service and link targets; wrap in `<form>`, use `type="email"` + `required`; turn buttons into links where they navigate; fix typo.
**Acceptance criteria:** A test signup reaches the service; buttons go somewhere.
**Related files:** `index.html` L90, L107-L119, L134-L137, L152, L166
