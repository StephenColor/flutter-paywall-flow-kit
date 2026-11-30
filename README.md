**English** | [简体中文](README_ZH.md)

# PaywallFlow Kit for Flutter ⚡

**Six paywall and trial-funnel templates on one controller: animated plan
switching, exact savings maths, restore and legal footer — with zero third-party
dependencies.**

[![PaywallFlow screens](showcase/screens-overview.png)](https://stephencolor.gumroad.com/l/flutter-paywall-flow-kit)

> This repository is the product page. It contains the README and screenshots,
> not the source. The full Flutter source is sold with a commercial licence:
>
> **[Gumroad — $2.90](https://stephencolor.gumroad.com/l/flutter-paywall-flow-kit)**

![Trial timeline](showcase/screen-1-trial-timeline.png)

## What it is

Most paywalls fail for boring reasons. The price on screen is formatted from a
float and disagrees with the receipt. "Save 40%" was typed by hand three price
changes ago. The monthly/yearly switch resets when the sheet closes. At 2× text
the buy button is clipped off the bottom.

PaywallFlow is six templates built around those four failures, sharing one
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

- **108 tests** (`flutter test`) — money formatting for zero-decimal currencies,
  half-up rounding, savings against the monthly baseline, double taps, restore
  empty/success/failure, async completion after `dispose`, every template in
  both palettes, and 320 dp at 2× text with no overflow.
- `flutter analyze`: **0 issues** on Flutter 3.50 / Dart 3.14.
- No packages beyond the Flutter SDK.
- The demo app runs offline with a simulated store — no key, no network, no IAP
  sandbox.
- The screenshots above are rendered from the real widgets with Flutter's own
  rasteriser, not mocked up in an image editor.

## Requirements

Flutter 3.22+ (tested on 3.50) · Dart 3 · no third-party packages.

## Licence

Commercial, one licence per developer: unlimited apps, closed-source
modifications. No resale or redistribution of the source. Full terms in
[`LICENSE-COMMERCIAL.md`](LICENSE-COMMERCIAL.md).
