# KA0133 - Review 1

- Job: 2026-12-11-review-520bc803
- Branch: arthur/2026-12-11-worker-0a0eec91
- Commit reviewed: 681fd2df7e5cf1c844c17ed8eff81dcc197af015
- Verdict: PASS

## Final message

**Review: KA0133 tests that time out at high worker counts (`681fd2d`)**

I found nothing that blocks the merge. The diff only touches tests under `tests/e2e/`. It does what the ticket asks:
- **Axe scans:** `a11y.spec.ts:34` and `ui-catalogue.spec.ts:349` set `test.setTimeout(90_000)`. This is the same pattern `keyboard.spec.ts` and `blueprint.spec.ts` already use.
- **Dev pagination jump:** `ui-catalogue.spec.ts:896` now waits for the navigation to finish (`page.waitForURL`, which waits for the load event) before it checks the current page. Before, the check had only an assertion's 5 s while the dev server rendered.

The extra fixes beyond the ticket's Scope (`design.spec.ts`, `home.spec.ts`, the button lift test, `dev-no-reload.spec.ts`) serve the ticket's stated Goal ("the suite passes with more parallel workers"). They are test-only, and the worker's message names each one with the failure it saw under load. I don't count that as going outside scope.

How I checked the riskier changes:
- **Button lift test:** the slowdown to 0.1× is set through CDP on that test's page only, so no other test is affected. `collect(end)` waits until the face sits exactly at its end position with no animation running. The face starts away from that end point in every phase (at rest it starts at the resting box, which is the end), so the wait can't pass before the transition has played.
- **Dev reload check:** `openSettled` now starts its 2 s settle when the page logs `[vite] connected.`. That string matches what `node_modules/vite/dist/client/client.mjs:1048` actually logs (`console.debug`). A real reload can only come after the socket connects, and a reload during the load still goes through the existing `catch` path. The new test row delays Vite's `connected` message by 3 s (`SETTLE_MS + 1000`), so the reload comes after a settle timed from the page load would already have ended. That reproduces the race seen under load.
- **Em-dashes:** the diff adds none.

The ticket has no `findings.md` on the branch.

## Notes
- (risk) tests/e2e/dev-no-reload.spec.ts:106: `await connected` has no time limit of its own. If the HMR socket never connects, or a Vite upgrade changes the `[vite] connected.` wording, every `openSettled` caller runs to the 30 s test timeout. The failure then shows only Playwright's generic timeout message, without the reasons `openSettled` normally logs from the dev server output and the socket.
- (minor) tests/e2e/ui-catalogue.spec.ts:1189: the frame recorder's `requestAnimationFrame` loop has no end after the last `collect`. It keeps running until the page closes.
- (minor) tests/e2e/ui-catalogue.spec.ts:877: the comment about waiting under load sits above the test, not above the `waitForURL` line it explains.

## Checks
- I read the ticket from main at `c16962d`, the full diff of the range, `.agents/harness/criteria/review.md`, and the Vite client source for the connection log line.
- On your instruction I did not rerun the browser suite and did not use Docker. I also did not run `bun run lint`, `bun run check` or `bun run build` myself. For results I rely on the worker's reported runs: lint clean, check 0 errors, `npm test` 271 passed with 12 Docker specs skipped, and runs at 6, 8 and 12 workers.
- The repo declares no `npm run mutate`, and I ran no mutations by hand.

PASS