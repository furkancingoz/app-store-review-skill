# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and
[Semantic Versioning](https://semver.org/spec/v2.0.0.html): `MAJOR.MINOR.PATCH`.

Every release gets a version and a git tag (`vX.Y.Z`); the version badge in the README is
read from the latest tag, so tagging keeps it current.

## [Unreleased]

## [1.1.0] — 2026-12-12

### Added
- **Hidden-price check (3.1.2):** the scanner now flags a custom paywall that starts a
  purchase but shows no price anywhere, and a new `MANUAL` reminder to confirm the price,
  trial length and post-trial charge are visible *before* the user taps Subscribe — not
  only on a final confirmation sheet. Apple's own `SubscriptionStoreView` / `StoreView` /
  `ProductView` are skipped since they render the price themselves. Added to
  `references/field-tips.md` and the pre-submission checklist.

## [1.0.0] — 2026-12-12

First public release.

### Added
- **Pre-submission scanner** (`scripts/preflight.py`): read-only audit of the source tree,
  the built `.app`/`.ipa`, and optional App Store Connect metadata and screenshots, with
  `BLOCKER` / `WARNING` / `MANUAL` findings tied to specific guidelines.
- Checks for permissions (native **and** React Native / Expo / Flutter), IAP / Restore /
  Terms / Privacy, in-app account deletion, Sign in with Apple, ATT, privacy manifest,
  IPv4 literals, dormant feature flags, remote config / feature flags (2.3.1 / 2.5.2 /
  2.5.19), paywall close delay and CTA, pre-permission screen wording, unused entitlements
  and frameworks, dev files shipped in the bundle, store-metadata limits and forbidden
  words across every locale, screenshot OCR (Apple Vision), and 4.3(a) shared assets.
- `--format json` and `--fail-on` for use as a CI gate.
- `--compare-root` for the 4.3(a) byte-identical-asset check across your own apps.
- **Review-notes drafter** (`scripts/review_notes.py`) and **guideline watcher**
  (`scripts/guideline_watch.py`).
- Guidance for the **April 2027** iPhone Duo screenshot and iOS 27 SDK requirements.
- Three documented modes (pre-submission audit, rejection recovery, 4.3 spam analysis).
- **Multi-agent support:** `SKILL.md` (Claude Code), `AGENTS.md` (Codex, Cursor, Windsurf,
  Gemini CLI, Amp and others), `.cursor/rules/app-store-review.mdc` (Cursor),
  `.github/copilot-instructions.md` (GitHub Copilot).
- References: `guideline-4.3.md`, `field-tips.md` (with OFFICIAL / DOCUMENTED CASE /
  OBSERVED PATTERN / INFERENCE labels), and a `rejection-log.template.md`.

[Unreleased]: https://github.com/furkancingoz/app-store-review-skill/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/furkancingoz/app-store-review-skill/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/furkancingoz/app-store-review-skill/releases/tag/v1.0.0
