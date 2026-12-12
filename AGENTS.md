# App Store Review Check — agent guide

Portable instructions for any AI coding agent that reads [`AGENTS.md`](https://agents.md)
(OpenAI Codex, Cursor, Windsurf, Amp, Gemini CLI, Jules, Factory, and others). Claude Code
reads [`SKILL.md`](SKILL.md); the two describe the same workflow. The scanner is plain
Python 3 (standard library only), so it runs the same under every agent.

## What this is

A **read-only** pre-submission auditor for iOS / iPadOS apps. It scans the source tree,
the built `.app`/`.ipa`, and (optionally) App Store Connect metadata and screenshots, then
reports `BLOCKER` / `WARNING` / `MANUAL` findings tied to specific App Store Review
Guidelines. It never changes the project, the build, or App Store Connect data.

**Findings are signals, not verdicts.** The scan deliberately under-reports to avoid noisy
false accusations. Every finding names a guideline and, where it can, the file that
triggered it. The submit decision is always the user's. Do not obfuscate code, move an app
between accounts, or resubmit an unchanged build to "get past" review — none of that works.

**Source of truth:** the live guidelines at
<https://developer.apple.com/app-store/review/guidelines/>. Everything in `references/` is
dated guidance (a risk signal, not a rule); `references/field-tips.md` labels each item
`OFFICIAL` / `DOCUMENTED CASE` / `OBSERVED PATTERN` / `INFERENCE`.

## When to use

Use before submitting an iOS app, when asked "is this ready for review", when an Apple
rejection message is pasted, or for Guideline 4.3 / 2.1 / 3.1 / 5.x questions.

## Mode A — pre-submission audit

1. Optionally check whether Apple changed the rules: `python3 scripts/guideline_watch.py`
   (add `--ack` after reading any changes).
2. Run the scanner (read-only, ~15–60s):
   ```bash
   python3 scripts/preflight.py \
     --project <dir> --app-bundle <X.ipa|X.app> \
     [--asc-app <APP_ID> --version <1.0>] \
     [--shots <screenshot root with <locale>/ subfolders> --shot-locales en-US,de] \
     [--compare-root <another of your project dirs> ...] \
     [--format text|json] [--fail-on never|blocker|warning]
   ```
   It checks permissions (native + React Native / Expo / Flutter), IAP / Restore / Terms /
   Privacy, account deletion, Sign in with Apple, ATT, privacy manifest, IPv4 literals,
   dormant features and remote config, paywall delay/CTA, pre-permission screens, bundle
   hygiene, store metadata across every locale, screenshot OCR, and 4.3(a) shared assets.
3. Draft review notes: `python3 scripts/review_notes.py --project <dir> --app-bundle <X.app>
   --name "<Name>" --purchase-path "<Home → … → paywall>"`. Fill the TODOs from the code;
   verify every claim against the code or ASC before showing the user; never write to ASC
   without showing the user first.
4. Add the things the scanner cannot see: is the difference visible in the first launch and
   first 3 screenshots (4.3b)? Are price/period/Restore/Terms/Privacy/close all visible on
   the paywall, and is the price shown before the purchase flow (before Subscribe), not only
   on a final confirmation sheet (3.1.2)? Do App Privacy labels match the SDKs? Is there report/block/filter for user
   content (1.2)?
5. Report in order — BLOCKERs (file:line + fix), then WARNINGs, then MANUAL — and call out
   the scanner's false alarms. Apply fixes only if the user asks.

## Mode B — when a rejection comes back

Record Apple's message verbatim (clause, sentence, device, build). Pick one path: **FIX**
(Apple is right), **CLARIFY** (feature exists, they missed it), **APPEAL** (you comply and
clarification failed), **REQUEST INTERPRETATION** (message is ambiguous). Draft a short,
polite reply with a single request. If only metadata changed, resubmit the same build.

## Mode C — Guideline 4.3 (spam)

See [`references/guideline-4.3.md`](references/guideline-4.3.md). 4.3(a) = duplicate /
template / shared-asset apps (merge or document the source). 4.3(b) = not different enough
in a saturated category (fix with real, functional differentiation visible on screen one,
not a long appeal). Use `--compare-root` to catch assets shared across your own apps.

## References

- [`references/guideline-4.3.md`](references/guideline-4.3.md) — 4.3 and 2.1 details.
- [`references/field-tips.md`](references/field-tips.md) — field tactics (review notes,
  paywall, rating prompt, pre-permission, iPhone Duo / iOS 27 SDK, remote config).
- [`references/rejection-log.template.md`](references/rejection-log.template.md) — copy to
  `rejection-log.md` and keep the user's own rejection history.
