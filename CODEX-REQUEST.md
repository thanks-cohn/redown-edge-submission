# CODEX REQUEST — ReDown Microsoft Edge store port

## Repositories and source-of-truth
Source: https://github.com/thanks-cohn/redown-chrome-extension-store-submission (main at handoff, baseline 68b741772caf3305442333be495d3bbd1165fb05, ReDown 0.1.18.45).
Target: https://github.com/thanks-cohn/redown-edge-submission (this repository).

First clone/fetch BOTH repositories and inspect their actual contents. Copy the entire Chrome submission source tree, source assets, build scripts, tests, review documentation and qualifying artifacts as appropriate into this Edge repository. Use a normal Git checkout or archive extraction, not manual reconstruction of selected files. Preserve licenses and required notices. Record the exact source commit and file tree. If source main has advanced, inspect the difference from the recorded baseline and use the latest *qualified* Chrome store source, explaining that choice. Never modify the Chrome source repository.

**Important:** This initial CODEX-REQUEST.md bootstraps an otherwise empty Edge repository. After importing the Chrome tree, REPLACE the Chrome campaign's CODEX-REQUEST.md with an Edge-specific version that preserves the requirements of THIS instruction. Do not accidentally let the older Chrome/AppData task instructions supersede this request. Establish AGENTS.md with the same preservation and scope gates if absent.

## Owner's confirmed environment and requirement
Owner manually loaded ReDown into Microsoft Edge: the existing extension works, but Google sign-in fails. Do not assume all other provider and payment flows have been independently verified on Edge. The requested output is a separate Edge Store edition, not a Chrome runtime rewrite.

## Edge compatibility
- Diagnose Google OAuth in Edge, especially chrome.identity.getAuthToken compatibility, Edge extension ID and Google OAuth redirect URI support. Use an appropriate standards-compliant interactive Google OAuth flow (e.g., chrome.identity.launchWebAuthFlow where supported), secure PKCE where applicable, exact registered redirect and minimal scopes. Do not embed a client secret or move restricted secrets into the extension. Report any necessary Google Cloud Console modifications for owner action rather than assuming credentials or making external changes.
- Verify Google Drive files and optional drive.appdata authorization/recovery, including denial and reconnect, without changing RData schema, counts, renewal or semantics.
- Check Edge extension ID and OAuth app redirect effects for OneDrive, Dropbox, Google Drive, Supabase, Stripe checkout and Premium activation. Preserve provider behavior and Stripe/Supabase backend environments.
- Preserve right-click saving, screenshots, shortcuts, local saving, Connect cancellation, history, settings, Cluddy UI and all current visible features.
- Test new profile and upgrade/reconnect flows, including personal versus organizational Microsoft accounts where practical.
- Use least privilege and match Microsoft Edge Add-ons policies. No remote executable code, unsafe injection, hidden permission expansion, diagnostics or secrets accidentally packaged for production.
- Keep shared source/packaging reusable if straightforward; avoid unrelated redesigns or refactors.

## Qualification and packaging
- Determine actual Edge Add-ons submission requirements from current official Microsoft documentation and record sources/date. Adapt store listing, screenshots, privacy wording, permission disclosures and reviewer instructions accurately.
- Run existing suites. Validate Edge manually with owner-supplied real accounts where required, clearly separating automated/mocked from verified live tests.
- Build an Edge QA ZIP and an independently qualified Edge store ZIP with reproducible manifest, version, assets, SHA-256 receipt, source commit, exact packaging listing and manual test checklist. Prevent dev credentials/assets from appearing in store ZIP.
- Never describe a blocked real OAuth test as passed. A truly submission-ready claim requires the owner to complete relevant live login/save/licensing tests on the exact ZIP.
- Audit all changes for regressions, missing files, unneeded scope creep and contradictions. Fix in-scope findings and repeat audit. Return final commit link, changed-files report, build artifact instructions and remaining blockers.

## Isolation and approvals
- Commit and push **only** to thanks-cohn/redown-edge-submission, with main as the delivery branch unless a separate working branch and PR is needed. Do not touch, push or merge to thanks-cohn/redown-chrome-extension-store-submission or thanks-cohn/Click2Cloud.
- Do not touch external production infrastructure, deploy services, change live OAuth registrations, take live charges or submit to Microsoft Edge Add-ons without explicit owner approval.
- Do not implement new RData cryptography, OneDrive AppFolder recovery, Dropbox RData redesign or features unrelated to the Edge port.
- Repair, not reinvent. Preserve working internals.
