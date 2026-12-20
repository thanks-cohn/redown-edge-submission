# CODEX REQUEST — Campaign 1: Google login on Microsoft Edge

## Objective
Import the Chrome submission source into this repository and make Google Drive login work on Microsoft Edge. Repair, not reinvent. Stop after delivering a working QA build; no store preparation.

## Step 1 — Import
Source: https://github.com/thanks-cohn/redown-chrome-extension-store-submission
Baseline: main commit 68b741772caf3305442333be495d3bbd1165fb05 (ReDown 0.1.18.45).
Destination: https://github.com/thanks-cohn/redown-edge-submission
Inspect both repositories. Import the complete tracked source tree, build scripts, tests, assets and licenses from the baseline. Record provenance. Preserve this Edge-specific CODEX-REQUEST.md rather than replacing it with the old Chrome campaign instructions. Never modify the source repository.

## Step 2 — Fix Google login only
Owner reports ReDown works in Edge except Google sign-in. Inspect existing OAuth implementation and historical Edge compatibility work first. Reproduce the failure and implement the smallest supported, compliant fix. Investigate chrome.identity compatibility, extension identity and registered OAuth redirects; use a supported OAuth flow with appropriate security controls. Preserve existing Google Drive and optional AppData scopes and behavior. Never embed secrets or broaden permissions. If external OAuth configuration is required, report exact owner actions and stop for approval where necessary.

## Step 3 — Qualify and deliver
Verify Google login, logout, reconnect, persistence after browser restart, a real picture save to Google Drive, and existing optional AppData recovery (including declined permission). Run relevant existing regression tests and smoke-test unaffected saving paths where feasible. Distinguish actual Edge tests from mocks; report blocked tests rather than claiming success. Deliver an unpacked Edge QA build and QA ZIP, exact build instructions, source commit, changed-file inventory and manual testing steps.

## Hard scope boundary
Preserve all working internals, Cluddy UI, provider routing, OneDrive, Dropbox, Local, screenshot and right-click behavior, Stripe/Supabase licensing and RData schema/accounting. No unrelated fixes, new features, store listing preparation, submission, production deployment, live charges or external configuration changes without approval. If another defect blocks Google qualification, report it before expanding scope.

Commit and push only to this Edge repository on main. Verify remote contents. Stop after Google qualification and QA delivery (or report the blocker). Await owner approval for Campaign 2.
