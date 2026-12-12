<div align="center">

![App Store Review Check — catch App Store rejections before Apple does](assets/header.png)

# App Store Review Check

### Audit your iOS app against the App Store Review Guidelines **before** you hit Submit — and get a response plan when a rejection comes back.

[![License: MIT](https://img.shields.io/badge/License-MIT-0A84FF.svg)](LICENSE)
[![Version](https://img.shields.io/github/v/tag/furkancingoz/app-store-review-skill?label=version&color=0A84FF&sort=semver)](CHANGELOG.md)
[![Platform](https://img.shields.io/badge/platform-iOS%20%7C%20iPadOS-111.svg)](#)
[![Claude Code Skill](https://img.shields.io/badge/Claude%20Code-Skill-8A63D2.svg)](https://docs.claude.com/en/docs/claude-code)
[![Python](https://img.shields.io/badge/python-3.x%20stdlib-3776AB.svg)](#)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-22C55E.svg)](#contributing)
[![Stars](https://img.shields.io/github/stars/furkancingoz/app-store-review-skill?style=social)](https://github.com/furkancingoz/app-store-review-skill/stargazers)

</div>

---

**App Store Review Check** is a free, open-source [Claude Code](https://docs.claude.com/en/docs/claude-code) / AI-agent **skill** that statically audits an iOS / iPadOS app against Apple's [App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/) and tells you what will get it **rejected** — permissions, in-app purchases, privacy, store metadata, and the dreaded **Guideline 4.3 (Spam)** and **2.1 (App Completeness)** — before a reviewer ever sees it. When a rejection does land, it classifies Apple's message and drafts your reply.

It is **read-only**. It never touches your project, your build, or your App Store Connect data. Findings are **signals, not verdicts**: the scanner deliberately under-reports to avoid noisy false accusations, and the decision to submit is always yours.

> **TL;DR** — Point it at your Xcode project and `.ipa`. It returns `BLOCKER` / `WARNING` / `MANUAL` findings, each tied to a specific guideline, plus a ready-to-edit App Review notes draft. Works offline for the static checks; the optional store-metadata checks use the App Store Connect API.

## Table of contents

- [Why this exists](#why-this-exists)
- [What it checks](#what-it-checks)
- [How it works: three modes](#how-it-works-three-modes)
- [Install](#install)
- [Usage](#usage)
- [Example output](#example-output)
- [Use it in CI](#use-it-in-ci)
- [FAQ](#faq-app-store-rejections-explained)
- [Keeping the rules current](#keeping-the-rules-current)
- [Prior art & credits](#prior-art--credits)
- [About the author](#about-the-author)
- [Contributing](#contributing)
- [License](#license)

## Why this exists

App Store review is the slowest, most expensive feedback loop in iOS development. A single rejection costs **1–3 weeks** of wall-clock time, and first submissions from new accounts are rejected constantly for the same handful of reasons:

- a permission string that doesn't match the API you call (**5.1.1**),
- a paywall with no **Restore Purchases**, **Terms (EULA)** or **Privacy** link (**3.1.1 / 3.1.2**),
- a sign-up flow with no **in-app account deletion** (**5.1.1(v)**),
- an app that isn't *different enough* in a saturated category (**4.3(b) spam**),
- a dormant feature flag or remote config that flips behavior after approval (**2.5.19 / 2.3.1**),
- store metadata that says "Free", "#1", or names Android (**2.3.7 / 2.3.10**).

Every one of those is **mechanically detectable before you submit.** This skill automates the boring pre-flight so you can spend review cycles on real problems.

## What it checks

A deterministic, standard-library Python scanner reads your **source tree**, the built **`.app` / `.ipa`**, your **App Store Connect metadata** (optional) and your **screenshots** (optional). Highlights, by guideline:

| Area | Guideline | What it catches |
|---|---|---|
| **Permissions** | 5.1.1 | A protected API is called but the `NS*UsageDescription` key is missing or vague — native **and** cross-platform (React Native, Expo, Flutter packages) |
| **In-app purchase** | 3.1.1 / 3.1.2 | No Restore Purchases, missing Terms/Privacy links, hard-coded prices, free-trial toggles, paywall with no retry state |
| **Paywall UX** | 5.6 / 3.1.2 | Close/"continue free" delayed ≥3s, vague "Continue" CTA, price-prominence reminder, price not shown before the purchase flow (hidden-price) |
| **Accounts** | 5.1.1(v) / 4.8 | Sign-up without in-app account deletion; third-party login without Sign in with Apple |
| **Privacy** | 5.1.2 | IDFA read without **ATT**; missing **privacy manifest** for required-reason APIs |
| **Completeness** | 2.1 | Placeholder/`TODO`/"coming soon" strings, IPv4 literals that fail IPv6-only review, demo-account mismatch, thin review notes |
| **Hidden behavior** | 2.5.19 / 2.3.1 / 2.5.2 | Dormant feature flags, **remote config / feature flags / A-B experiments** (a recurring rejection trigger), debug switches outside `#if DEBUG` |
| **Bundle hygiene** | 2.5.x | Unused entitlements, unused linked frameworks, dev files (`CLAUDE.md`, `.env`, `.p8`) shipped inside the app, ATS wide-open, missing launch screen |
| **Store metadata** | 2.3.7 / 2.3.8 / 2.3.10 / 5.2 | Name/subtitle/keyword length limits, explicit / brand / price / hype / other-platform words across **every locale**, broken support/privacy URLs, device-name vs. store-name mismatch |
| **Screenshots** | 2.3.3 / 2.3.14 | Apple **Vision** OCR flags price, "free", "#1", brand names, explicit words and blank screens |
| **Spam** | 4.3(a) | **Byte-identical assets reused across your own apps** (SHA-256), and portfolio overlap on your account |
| **Upcoming** | — | **iPhone Duo screenshots** and the **iOS 27 SDK** requirement, both mandatory from **April 2027** |

Full behavior lives in [`SKILL.md`](SKILL.md) and the [`references/`](references/) folder.

## How it works: three modes

1. **Mode A — Pre-submission audit.** Run the scanner, read the findings, draft the review notes. BLOCKERs first, then WARNINGs, then MANUAL checks.
2. **Mode B — Rejection recovery.** Paste Apple's message. It classifies the path as **FIX / CLARIFY / APPEAL / REQUEST INTERPRETATION** and drafts a polite, one-request reply.
3. **Mode C — Guideline 4.3 spam analysis.** Works through real differentiation in saturated categories (party games, horoscopes, flashlights, dating, AI chat…) with a "difference fingerprint" worksheet.

## Install

Clone into your agent's skills directory:

```bash
git clone https://github.com/furkancingoz/app-store-review-skill.git \
  ~/.claude/skills/app-store-review-check
```

**Requirements:** `python3` (standard library only — no `pip install`). macOS is needed for the screenshot OCR (Apple's Vision framework, compiled from `scripts/ocr.swift` on first use). `Pillow` is optional (enables the Apple Watch icon check). The App Store Connect checks need an `asc`-style CLI signed in and are **skipped** gracefully otherwise.

### Works with your agent

The Python scanner is agent-agnostic. Each coding agent reads its own entrypoint file — all shipped in this repo, all describing the same workflow:

| Agent | Reads | Notes |
|---|---|---|
| **Claude Code** | [`SKILL.md`](SKILL.md) | Clone into `~/.claude/skills/app-store-review-check`. From a `CLAUDE.md`, you can also `@AGENTS.md`. |
| **OpenAI Codex** | [`AGENTS.md`](AGENTS.md) | The [open AGENTS.md standard](https://agents.md). |
| **Cursor** | [`.cursor/rules/app-store-review.mdc`](.cursor/rules/app-store-review.mdc) or [`AGENTS.md`](AGENTS.md) | The `.mdc` rule gives auto-attach by description. |
| **GitHub Copilot** | [`.github/copilot-instructions.md`](.github/copilot-instructions.md) | Repo-wide custom instructions. |
| **Windsurf · Gemini CLI · Amp · Jules · Factory** | [`AGENTS.md`](AGENTS.md) | Anything that supports the AGENTS.md standard. |

For agents that read a file at the **project** root (Codex, Cursor, Copilot), copy `AGENTS.md` (and the `scripts/` + `references/` folders) into the project you're reviewing, or point the agent at this repo directly.

## Usage

**Run the full audit:**

```bash
python3 scripts/preflight.py \
  --project <dir> --app-bundle <X.ipa|X.app> \
  [--asc-app <APP_ID> --version <1.0>] \
  [--shots <screenshot root with <locale>/ subfolders> --shot-locales en-US,de] \
  [--compare-root <another of your project dirs> ...] \
  [--format text|json] [--fail-on never|blocker|warning]
```

**Draft App Review notes from the code:**

```bash
python3 scripts/review_notes.py --project <dir> --app-bundle <X.app> \
  --name "<Name>" --purchase-path "<Home → … → paywall>"
```

**Check whether Apple changed the guidelines since you last looked:**

```bash
python3 scripts/guideline_watch.py        # add --ack once you've read the changes
```

## Example output

```
BLOCKER  3.1.1 restore               Purchases are present but no Restore Purchases call was found.
BLOCKER  5.1.1(v) account            Account sign-up exists but no in-app account deletion was found.
BLOCKER  2.1 placeholder             Onboarding.swift: on-screen text reads "coming soon".
WARNING  2.5.19 / 2.3.1 remote config  Config.swift: remote feature flag — ship the reviewed state as default…
MANUAL   4.3(b) difference           Saturated category: the first 3 screenshots must show your distinctive feature.
MANUAL   2.3.3 iPhone Duo screenshots From April 2027, every submission must include iPhone Duo screenshots…

RESULT: 3 blocker, 1 warning, 2 manual check.
```

## Use it in CI

Fail a build when a blocker exists, with machine-readable output:

```yaml
# .github/workflows/review-preflight.yml
- name: App Store review preflight
  run: |
    python3 scripts/preflight.py --project . --app-bundle build/MyApp.ipa \
      --format json --fail-on blocker
```

`--fail-on` returns exit code `1` at or above the chosen level, so it gates a pipeline cleanly.

## FAQ: App Store rejections, explained

**How do I get my app approved on the App Store on the first try?**
Fix the mechanical rejections before you submit — missing permission strings, no Restore/Terms/Privacy on the paywall, no in-app account deletion, placeholder text, broken links — and write clear App Review notes that spell out what the app does, how to test it, and the exact path to any purchase. This skill automates that pre-flight.

**Why was my app rejected under Guideline 4.3 (Spam)?**
Either **4.3(a)** — it looks like a duplicate or template of another app (often one on your own account, or reused assets), or **4.3(b)** — it isn't different enough from what already exists in a saturated category. The fix is real, functional differentiation that's visible on the first screen and in your first three screenshots, not a longer appeal. See [`references/guideline-4.3.md`](references/guideline-4.3.md).

**Why does Apple keep saying "we were unable to find the in-app purchases" (Guideline 2.1)?**
The reviewer couldn't reach your paywall, or products failed to load in the sandbox and the screen went blank. Spell out the exact taps to the purchase screen in your review notes, and make the paywall show a **Retry** state when StoreKit returns nothing.

**Do I need Sign in with Apple?**
If you offer a third-party social login (Google, Facebook), yes — Guideline **4.8** requires an equivalent privacy-preserving option like Sign in with Apple.

**Do I need an in-app "Delete Account" button?**
If users can create an account, yes — Guideline **5.1.1(v)**. A help page that only *explains* how to delete is not enough; the deletion must be initiable in-app.

**When are iPhone Duo screenshots required?**
From **April 2027**, every app or game submitted to App Store Connect must include **iPhone Duo screenshots** in addition to your normal iPhone set ([Apple Developer News](https://developer.apple.com/news/?id=kkphp5qo)). The same deadline brings the **iOS 27 SDK (Xcode 27)** upload requirement. This skill flags both.

**Is remote config against App Store rules?**
Remote *data* is fine. But a remote flag that turns on a feature, a different paywall or UI the reviewer never saw is **bait-and-switch (2.3.1 / 3.1.2)**; a flag gating hidden code is a **dormant feature (2.5.19)**; and fetching executable logic edges toward **2.5.2**. Ship the reviewed state as the default and describe each flag in your notes.

**Will this skill change my code or submit for me?**
No. It is read-only and only reports. Any fix is applied only if you ask, and the submit decision is always yours.

## Keeping the rules current

The **single source of truth** is Apple's live page: <https://developer.apple.com/app-store/review/guidelines/>. Everything under [`references/`](references/) is **dated guidance** — a risk signal, not a rule. [`references/field-tips.md`](references/field-tips.md) labels each item `OFFICIAL` / `DOCUMENTED CASE` / `OBSERVED PATTERN` / `INFERENCE`, so you always know how much to trust it. Run `guideline_watch.py` to be notified when Apple updates the page.

Keep your own rejection history in `references/rejection-log.md` (copy the provided `.template.md`; it's gitignored). Your past rejections are the best predictor of your next one.

## Prior art & credits

Idea sources, both MIT-licensed:
[`safaiyeh/app-store-review-skill`](https://github.com/safaiyeh/app-store-review-skill) and
[`ElxMaj/app-store-review-skill`](https://github.com/ElxMaj/app-store-review-skill).

## About the author

Built by **[@furkancingoz](https://github.com/furkancingoz)** — an indie iOS developer who ships App Store apps and builds **[TrackASO](https://trackaso.app)**, App Store Optimization (ASO) keyword-ranking tooling for indie developers.

If this skill saved you a review cycle, a ⭐ on the repo genuinely helps others find it.

## Versioning

This project follows [Semantic Versioning](https://semver.org). Every update ships with a bumped version and a git tag (`vX.Y.Z`); the version badge above reads the latest tag, so it stays current automatically. See the [CHANGELOG](CHANGELOG.md) for what changed in each release, and run the scanner to see its own version in the output footer.

## Contributing

Issues and PRs welcome. Good first contributions: a new guideline check with a documented rejection behind it, another cross-platform permission package, or a locale for the metadata word lists. Keep every check **read-only** and prefer a missed heuristic over a noisy false accusation.

**Release ritual** (every user-facing change): bump the version in three places that must stay in sync — `__version__` in `scripts/preflight.py`, `version:` in `SKILL.md`, and a new entry in `CHANGELOG.md` — then tag the commit `vX.Y.Z` and push the tag.

## License

[MIT](LICENSE). Use it, fork it, ship better apps.

---

<div align="center">
<sub>

**Keywords:** App Store review · iOS app rejection · App Store Connect · Guideline 4.3 spam · Guideline 2.1 · App Store subscriptions 3.1.2 · ATT / App Tracking Transparency · privacy manifest · Sign in with Apple · pre-submission checklist · App Review notes · iPhone Duo screenshots · iOS 27 SDK · Claude Code skill · ASO · indie iOS developer

</sub>
</div>
