# Demo task: four small support-tool fixes, each as a tested, reviewed pull request
Upstream: https://github.com/vaman-factory/telecom-admin-portal · Branch: dossier-demo

## Goal
Clear a queue of four small fixes in this demo telecom admin portal. Take each from ticket to a review-ready pull request with a regression test, and record how long each took.

## In scope
1. Tickets and Usage skip a page for good after a failed load: `useTickets`/`useUsage` advance `pageRef` before the request succeeds. Retry the failed page.
2. Deleting a plan still in use is not checked first (`PlanController.deletePlan` calls `deleteById` directly). Block it and give a clear reason.
3. An invalid `priority` or `status` filter on `/api/tickets` returns HTTP 500 (`Enum.valueOf`). Return 400 with a helpful message.
4. Creating a device with an unknown `customerId` saves it unassigned. Reject the request.

Reproduce each bug in the running app first. If one does not reproduce, swap in a similar small fix and note why. Write a new fix for item 1 rather than reusing open PR #1.

## Out of scope
- Framework upgrades or large refactors
- Auto-merge or auto-deploy
- Exposing the app beyond localhost

## Acceptance criteria
- One branch and pull request per fix, targeting `dossier-demo`.
- Each fix has a regression test that fails before and passes after.
- CI passes: format, lint, frontend, backend, and end-to-end tests.
- Nearby screens and endpoints still work in the running app.
- Review findings are addressed before merge.
- A time log records per fix: by-hand estimate (made first), actual time, reviewer minutes, tool cost.

## Suggested approach with Factory Droid
1. Run `/readiness-report` and note gaps.
2. Run `pnpm setup`; start frontend and backend.
3. Per fix, ask Droid to reproduce the bug, write a failing test, make the smallest change, and run `pnpm lint`, `pnpm test`, `./gradlew test`, and Playwright.
4. Open the pull request, run `/review`, and fix findings.
5. Capture before/after screenshots with Automated QA (`/qa`) or by hand.

## Evidence to capture
- Before and after screenshots per fix
- Test results before and after
- Review findings and resolutions
- Time log with median time per fix and cost per accepted fix
