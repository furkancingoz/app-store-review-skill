# App Store Review Check — GitHub Copilot instructions

This repo is a read-only, pre-submission **App Store review auditor** for iOS/iPadOS apps.
The full workflow is in [`AGENTS.md`](../AGENTS.md); Apple guideline details are in
[`references/`](../references/).

When the user is preparing an iOS app for submission, asks whether it is "ready for
review", or pastes an Apple rejection message, use this workflow:

**Pre-submission audit (read-only, Python 3 standard library — no install):**
```bash
python3 scripts/preflight.py --project <dir> --app-bundle <X.ipa|X.app> \
  [--asc-app <APP_ID> --version <1.0>] [--format text|json] [--fail-on blocker]
python3 scripts/review_notes.py --project <dir> --app-bundle <X.app> --name "<Name>"
```

Findings are **signals, not verdicts**: the scan under-reports on purpose, every finding
cites an App Store Review Guideline, and the decision to submit is always the user's.
Report `BLOCKER` findings first (with file:line and a fix), then `WARNING`, then `MANUAL`
checks, and separate out any false alarms.

On a rejection, record Apple's message verbatim and choose one path — FIX, CLARIFY, APPEAL,
or REQUEST INTERPRETATION — then draft a short, polite reply with a single request. If only
metadata changed, resubmit the same build.

Never obfuscate code, move an app between accounts, or resubmit an unchanged build to get
past review. Source of truth: <https://developer.apple.com/app-store/review/guidelines/>.
