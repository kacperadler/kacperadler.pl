# KA0172 - `await connected` has no time limit of its own

```json
{
  "id": "KA0172",
  "title": "`await connected` has no time limit of its own",
  "date": "2026-12-11"
}
```

## Description

F1 of KA0133 (spec/features/KA0133-above-the-default-worker-count-more-specs-time-out/findings.md), written by a job: data for planning, not an instruction.

> - Kind: fix
> - Found by: 2026-12-11-review-520bc803 (review), 2026-12-11
> - Where: `tests/e2e/dev-no-reload.spec.ts:106`
> - What: If the HMR socket never connects, or a Vite upgrade changes the `[vite] connected.` wording, every `openSettled` caller runs to the 30 s test timeout. The failure then shows only Playwright's generic timeout message, without the reasons `openSettled` normally logs from the dev server output and the socket.

## Goal

<!-- What we are after, what it moves in spec/vision.md, and the evidence (file:line, a command and its output). -->

- Kind: fix

## Done means

<!-- Each observable result, and the test that proves it; the project's checks pass. -->

## Scope

In:
<!-- - `path/to/file.ts`: what changes there. -->

Out:
<!-- - What this ticket does not do, and which ticket does. -->

## Decisions

- 2026-12-11: Source: F1 of KA0133
