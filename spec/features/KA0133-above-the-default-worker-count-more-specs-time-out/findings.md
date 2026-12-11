# KA0133 - Findings

What was discovered while doing this ticket but is not part of it: bugs, risks, gaps, and suggested changes. Workers add entries on their branch; the merge adds the passed review's notes of kind security, bug or risk. One entry per finding, numbered, never deleted: only its Status changes.

A finding ends in one of four statuses: `fixed in <commit>` (the branch fixed it), `ticket <id>` (a planning ticket carries it), `deferred (client summary)` (it goes to the client in a summary, not on the board), or `dropped (<reason>)`. `open` lives only until the merge, which settles every `Status: open` entry as the project's findings mode says: a planning ticket each (the default), one planning ticket for all of them, or `deferred (client summary)`.

## F1. `await connected` has no time limit of its own

- Kind: fix
- Found by: 2026-12-11-review-520bc803 (review), 2026-12-11
- Where: `tests/e2e/dev-no-reload.spec.ts:106`
- What: If the HMR socket never connects, or a Vite upgrade changes the `[vite] connected.` wording, every `openSettled` caller runs to the 30 s test timeout. The failure then shows only Playwright's generic timeout message, without the reasons `openSettled` normally logs from the dev server output and the socket.
- Status: ticket KA0172
