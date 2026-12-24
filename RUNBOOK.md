# Runbook — Meesh & Steven wedding site

## Local development and verification

Serve locally with `python3 -m http.server 8000` from the repository root; visit localhost:8000. No build/install step is defined. Check the gate, invalid input, correct access on an authorized test device, image, and desktop/mobile layout. Do not bypass or decrypt real content for a preview. Verify the intended deployed URL only after approved publishing; revert the individual commit on failure.

## Release and incident handling

1. Confirm intended branch, diff, permissions and environment; favor local evidence and preview before production. Use existing repository release rules.
2. Record expected outcome and exact checks. Authentication, security, migrations and data changes require an isolated rehearsal, recovery/rollback plan, and proper approval.
3. Stop at a failed mandatory check, unexpected spend or any uncertainty about production data. Keep evidence redacted; after two unsuccessful repair attempts report blocker/owner action.
4. After approval and actual release, report deployed revision, smoke result and any outstanding checks. Do not mark a deployment verified based on a passing local build.
