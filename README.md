# app-store-review-check

A Claude Code / Agent **skill** that audits an iOS app against the App Store Review
Guidelines **before** you submit, and helps you respond when a rejection comes back.

It is read-only. It never changes your project, your build, or your App Store Connect
data. Findings are signals, not verdicts — the scan deliberately under-reports to avoid
noisy false accusations, and the submit decision is always yours.

## What it does

Three modes, driven by `SKILL.md`:

- **Mode A — pre-submission audit.** A static scanner reads the source tree, the built
  `.app`/`.ipa`, your store metadata (optional) and your screenshots (optional), and
  reports `BLOCKER` / `WARNING` / `MANUAL` findings, each tied to a guideline.
- **Mode B — rejection recovery.** Classifies Apple's message as FIX / CLARIFY / APPEAL /
  REQUEST INTERPRETATION and drafts a reply.
- **Mode C — 4.3 (spam) analysis.** Works through differentiation in saturated categories.

## Install

Drop the folder into your skills directory (e.g. `~/.claude/skills/app-store-review-check`),
or clone it and point your agent at `SKILL.md`.

Requirements: `python3` (standard library only), macOS for the screenshot OCR (Apple's
Vision framework, compiled from `scripts/ocr.swift` on first use). `Pillow` is optional
(enables the Apple Watch icon check). The App Store Connect checks need an `asc`-style
CLI signed in and are skipped otherwise.

## Scanner usage

```bash
python3 scripts/preflight.py \
  --project <dir> --app-bundle <X.ipa|X.app> \
  [--asc-app <APP_ID> --version <1.0>] \
  [--shots <screenshot root with <locale>/ subfolders> --shot-locales en-US,de] \
  [--compare-root <another of your project dirs> ...] \
  [--format text|json] [--fail-on never|blocker|warning]
```

`--format json` and `--fail-on` make it usable as a CI gate (exit code 1 at or above the
chosen level).

Draft review notes from the project:

```bash
python3 scripts/review_notes.py --project <dir> --app-bundle <X.app> \
  --name "<Name>" --purchase-path "<Home -> ... -> paywall>"
```

Check whether Apple changed the guidelines since you last looked:

```bash
python3 scripts/guideline_watch.py        # add --ack once you've read the changes
```

## What it checks (highlights)

Permissions vs. usage strings (native and cross-platform), IAP / Restore / Terms /
Privacy, in-app account deletion, Sign in with Apple, ATT, privacy manifest, IPv4
literals, dormant feature flags (2.5.19), onboarding review prompts (5.6.3), paywall
close delay and CTA (5.6 / 3.1.2), pre-permission screen wording (5.1.1(iv)), unused
entitlements and frameworks, dev files shipped in the bundle, store-metadata limits and
forbidden words across every locale, screenshot OCR, and 4.3(a) shared assets across your
own apps.

## Keep the rules current

The single source of truth is Apple's live guidelines page:
<https://developer.apple.com/app-store/review/guidelines/>. Everything under `references/`
is dated guidance — a risk signal, not a rule. `references/field-tips.md` marks each item
as OFFICIAL / DOCUMENTED CASE / OBSERVED PATTERN / INFERENCE.

Keep your own history in `references/rejection-log.md` (copy the `.template.md`; it is
gitignored).

## Prior art

Idea sources, both MIT: [`safaiyeh/app-store-review-skill`](https://github.com/safaiyeh/app-store-review-skill)
and [`ElxMaj/app-store-review-skill`](https://github.com/ElxMaj/app-store-review-skill).

## License

MIT — see [LICENSE](LICENSE).
