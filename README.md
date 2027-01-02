**English** | [简体中文](README_ZH.md)

# PaywallFlow Kit for Flutter ⚡

> ### 🎮 [Try the interactive live demo →](https://stephencolor.github.io/flutter-ai-starter-kit/)
>
> A clickable HTML demo of the kits in this series — streamed markdown chat, a full voice turn and a kanban board — and all ten kits in one place. No install, no signup.

**Six paywall and trial-funnel templates on one controller: store-localised
prices, an honest loading state, animated plan switching, exact savings maths,
restore and legal footer — with zero third-party dependencies.**

[![PaywallFlow screens](showcase/screens-overview.png)](https://stephencolor.gumroad.com/l/flutter-paywall-flow-kit?utm_source=github&utm_medium=repo&utm_campaign=flutter-paywall-flow-kit)

> This repository is the product page. It contains the README and screenshots,
> not the source. The full Flutter source is sold with a commercial licence:
>
> **[Gumroad — $1.90](https://stephencolor.gumroad.com/l/flutter-paywall-flow-kit?utm_source=github&utm_medium=repo&utm_campaign=flutter-paywall-flow-kit)** · also on
> [Codester — $15](https://www.codester.com/items/77816/paywallflow-kit-for-flutter-6-paywall-templates)

![Trial timeline](showcase/screen-1-trial-timeline.png)

## What it is

Most paywalls fail for boring reasons. The price on screen is formatted from a
float and disagrees with the receipt, or it is re-formatted from your own number
while the store sells a different regional price. "Save 40%" was typed by hand
three price changes ago. The monthly/yearly switch resets when the sheet closes.
At large text the buy button is clipped off the bottom.

PaywallFlow is six templates built around those failures, sharing one
`ChangeNotifier` controller so selection, purchase state and restore state
survive a template swap, a dismissed sheet and an onboarding step.

| Template | What it is for |
| --- | --- |
| `TrialTimelinePaywall` | The free trial as three concrete days — today, reminder, first charge — so "when am I charged?" sits next to the button. |
| `FeatureMatrixPaywall` | Free vs pro, grouped by job, built from flex rows so a long feature name wraps instead of pushing the Pro column off a 320 dp screen. |
| `TierCardsPaywall` | Monthly / yearly / lifetime cards with an animated ring and a saving badge computed from the prices. |
| `MinimalProductPaywall` | One price, one promise, one button. |
| `RetentionOfferSheet` | The cancel-flow save offer: one concrete discount, "keep my plan" above, "continue cancelling" below. |
| `OnboardingPaywallFlow` | Two value slides and a progress bar, ending on the offer. |

## New in v1.1 (December 2026)

Three gaps developers reported after the 1.0 launch, closed without adding a
dependency:

**Store prices, drawn as the store wrote them.** StoreKit's `displayPrice` and
Play Billing's `formattedPrice` go into `PaywallProduct.priceString` and are
drawn verbatim — `29,99 €`, `₹2,499`, `1 299 kr`. `Money` stays behind the
arithmetic and the fallback. The per-month equivalent and the saving badge only
appear while the store string agrees with that `Money` (the amount is read back
out of the string and compared in minor units, currency included): if a regional
price disagrees — `$1,299` against a `Money` of `$12.99`, say — the derived
labels disappear instead of contradicting the price on screen.

**While the store is still loading.** `PaywallController.loading(onLoadProducts:
...)` starts empty, and every template draws a static skeleton with no price, no
saving badge and a disabled button until the products arrive; a failed call
shows the reason and a retry that actually calls the store again. Already have
products? `setProducts(list)`. The 1.0 constructors behave exactly as before.

**Accessibility past 2×.** All six templates are widget-tested at 3.0× text on a
360 dp screen and again at 320 dp. The two real overflows that found are fixed:
saving chips shrink instead of pushing the period label out of its row, and the
discounted-price row wraps when a long localised price and a badge share a line.

Full notes in [`CHANGELOG.md`](CHANGELOG.md).

![Loading state](showcase/screen-10-loading.png)

## Money is exact

Prices are integer minor units with the currency's own decimal digits (2 for
USD, 0 for JPY). A per-month equivalent is a rounded integer division:
`$29.99/yr` is `$2.50/mo`, never `$2.4991`.

Savings are computed from the two prices, and the badge does not appear when
there is no honest saving: equal prices, a dearer yearly plan, a zero monthly
price, a lifetime plan, or a saving that rounds to zero. No `-0%`.

## Billing stays yours

`onPurchase` and `onRestore` are async callbacks you write. StoreKit, Play
Billing, RevenueCat, Paddle and a web checkout all fit. No plugin, no platform
channel, no lock-in.

The purchase state is a machine, not a bool: idle → pending → success, with
typed cancel and failure. A double tap charges once, and the plan switch locks
while a purchase is in flight so the receipt is never ambiguous.

## Screens

| Tier cards | Feature matrix | Single product |
| --- | --- | --- |
| ![Tiers](showcase/screen-2-tier-cards.png) | ![Matrix](showcase/screen-3-feature-matrix.png) | ![Single](showcase/screen-4-single-product.png) |

| Cancel-flow offer | Onboarding funnel | 320 dp at 2× text |
| --- | --- | --- |
| ![Retention](showcase/screen-5-retention-sheet.png) | ![Onboarding](showcase/screen-6-onboarding.png) | ![Narrow](showcase/screen-8-narrow-320.png) |

## Verified

- **185 tests** (`flutter test`) — money formatting for zero-decimal currencies,
  half-up rounding, savings against the monthly baseline, store prices that
  agree and disagree with `Money`, the loading → ready → failed → retry cycle,
  double taps, restore empty/success/failure, async completion after `dispose`,
  every template in both palettes, and 320 dp / 360 dp at 2× and 3× text — plus
  320 dp at 1.8× text, the largest size Android's own font setting offers, where
  the buy button and the restore link scroll together instead of the restore
  link being pushed below the fold — with no overflow.
- `flutter analyze`: **0 issues** on Flutter 3.50 / Dart 3.14.
- The packaged zip was re-extracted into a clean directory and passed the same
  analyze and test run.
- No packages beyond the Flutter SDK.
- The demo app runs offline with a simulated store — no key, no network, no IAP
  sandbox.
- The screenshots above are rendered from the real widgets with Flutter's own
  rasteriser, not mocked up in an image editor.

## Requirements

Flutter 3.35+ (tested on 3.50) · Dart 3.9+ · no third-party packages.

## Licence

Commercial, one licence per developer: unlimited apps, closed-source
modifications. No resale or redistribution of the source. Full terms in
[`LICENSE-COMMERCIAL.md`](LICENSE-COMMERCIAL.md).

## Verified Tests & Fixed-Bug Log

- **Test suite — 185 tests: 185 passed, 0 skipped, 0 failing.** `flutter analyze`: 0 issues (Flutter 3.50 / Dart 3.14).
- **Real bugs found after the suite was green: 1** — text scaling · accessibility.
- **From the bug log (quoted from the audit record):**

> Fixed-height 56 / 52 dp buttons with single-line labels clipped long localized strings at 3.0× text, taking the price and the restore path with them. Fix: minHeight + padding + wrap, tested at 1.8× and 3.0×.

Counts match the [2026 archive](https://stephencolor.github.io/ios-flutter-2026-archive/) snapshot: 1,731 tests and 20 real bugs across the ten Flutter kits (December 2026 audit).

## Known Limitations / Out of Scope

- **This repository is the showcase, not the product.** README, licence and screenshots live here; the full source (`lib/` and its 185-test suite) is the commercial package. No `.dart` files live here.
- **Stack and requirements:** Flutter 3.35+ (tested on 3.50), Dart 3.9+; no third-party packages.
- **Billing stays yours.** `onPurchase` and `onRestore` are async callbacks you write — StoreKit, Play Billing, RevenueCat, Paddle or a web checkout fit. No plugin, platform channel or lock-in is included; the demo runs offline with a simulated store.
- **Products must be supplied** through `PaywallController.loading(onLoadProducts:)` or `setProducts(list)`; until they arrive, every template draws a static skeleton with no price, no saving badge and a disabled button.
- **Derived labels yield to the store price.** `priceString` is drawn verbatim; when a regional price string disagrees with the `Money` value, the per-month equivalent and the saving badge hide rather than contradict the price on screen.

## Before You Buy (FAQ)

**What is in the ZIP, and can I try it before buying?**
The Gumroad ZIP carries the full source (`lib/`), the 185-test suite, screenshots, the README, `CHANGELOG.md` and the commercial licence. Before buying, [try the clickable demo](https://stephencolor.github.io/flutter-ai-starter-kit/) — the series demo page in HTML, no install.

**What licence do I get, and can I use it in client work?**
Commercial, one licence per developer: unlimited apps, client work and closed-source modifications; no resale or redistribution of the source. Full terms: `LICENSE-COMMERCIAL.md`.

**What about refunds, payment methods and the bundle?**
30-day money-back guarantee — reply to your Gumroad receipt. Gumroad checkout accepts card payments; PayPal is not offered at checkout. Or get all ten Flutter kits for **$14.90** in the [Flutter Production Suite bundle](https://stephencolor.gumroad.com/l/flutter-production-suite?utm_source=github&utm_medium=repo&utm_campaign=flutter-paywall-flow-kit) (vs $19.00 bought one at a time).

---

## The Flutter Production Suite

Ten zero-dependency Flutter kits, 1,731 tests between them. This one is part of the series — the
[10-in-1 bundle](https://stephencolor.gumroad.com/l/flutter-production-suite?utm_source=github&utm_medium=repo&utm_campaign=flutter-paywall-flow-kit) is all ten for **$14.90**, against $19.00 bought one at a time.

<p align="center">
  <a href="https://stephencolor.gumroad.com/l/flutter-production-suite?utm_source=github&utm_medium=repo&utm_campaign=flutter-paywall-flow-kit">
    <img src="showcase/series-cover-1280x720.png" alt="The ten kits of the Flutter Production Suite" width="880">
  </a>
</p>

| # | Kit | What it does |
|---|-----|--------------|
| 01 | [AI Starter Kit](https://github.com/StephenColor/flutter-ai-starter-kit) | streaming AI chat plus the subscription paywall behind it |
| 02 | [VoiceMode Kit](https://github.com/StephenColor/flutter-voice-mode-kit) | full-screen voice assistant: waveform, states and barge-in |
| 03 | [StreamKit](https://github.com/StephenColor/flutter-streaming-markdown-kit) | streamed Markdown chat UI with code blocks and tool-call cards |
| 04 | **PaywallFlow Kit** *(this kit)* | six paywall and trial-funnel layouts on one purchase machine |
| 05 | [SyncSpool Kit](https://github.com/StephenColor/flutter-syncspool-kit) | offline-first sync queue and the sync-status UI for it |
| 06 | [FirstRun Kit](https://github.com/StephenColor/flutter-firstrun-kit) | first-run onboarding, permission priming and a spotlight tour |
| 07 | [FormCraft Kit](https://github.com/StephenColor/flutter-formcraft-kit) | multi-step forms: async validation, branching and draft resume |
| 08 | [PaletteKit](https://github.com/StephenColor/flutter-palette-kit) | command palette with fuzzy, ranked, faceted search |
| 09 | [SlotForge Kit](https://github.com/StephenColor/flutter-slotforge-kit) | booking slots, agenda and time-zone-safe wall-clock time |
| 10 | [BoardForge Kit](https://github.com/StephenColor/flutter-boardforge-kit) | kanban engine: fractional rank keys, WIP limits, batch undo |

The licence in each repository is the same one: use it in unlimited apps, modify it, ship it closed
source. Bundle buyers get the same ten packages, with a bundle README and a manifest listing every
kit's version and test count.
