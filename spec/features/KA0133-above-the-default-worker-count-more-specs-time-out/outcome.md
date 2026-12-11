# KA0133 - Outcome

- Merged: 2026-12-11, `3f9f9f7`
- Branch: arthur/2026-12-11-worker-0a0eec91
- Reviews: review-1.md PASS
- Cost: worker $2.39, reviews $0.50; review rounds 1

## What went in

- tests/e2e/a11y.spec.ts: the multi-page axe scan per viewport gets a 90 s timeout.
- tests/e2e/design.spec.ts: the ~40-width fluid-size test and the large-default-font sideways-scroll test get 90 s timeouts.
- tests/e2e/home.spec.ts: the process-scroll sampling test gets a 90 s timeout.
- tests/e2e/ui-catalogue.spec.ts: the `/ui` axe scan gets a 90 s timeout; the no-JS pagination jump waits for the new page to load; the button lift/press test slows transitions to 0.1× and records frames until the face settles at its end position.
- tests/e2e/dev-no-reload.spec.ts: `openSettled` starts its 2 s settle once Vite logs `[vite] connected.`; the startup-reload test has a second row where the HMR socket connects `SETTLE_MS + 1000` ms late.

## Checks on main

- `bun install --frozen-lockfile`: passed.
- `npm run check`: passed.
- `npm test`: passed.

## Left open

- Tickets from findings: KA0172 (F1).
