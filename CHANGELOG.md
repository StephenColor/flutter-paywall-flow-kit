# Changelog

All notable changes to `flutter_paywall_flow_kit`. The kit is sold as source;
each release is a complete drop-in replacement for `lib/`.

## 1.1.0 — 2026-12-01

Everything in this release came from real developer feedback on the v1.0 launch,
not from a wish list. Three gaps, closed without adding a dependency.

### Store-localised prices

- `PaywallProduct.priceString` — pass StoreKit's `Product.displayPrice` or Play
  Billing's `formattedPrice` and the paywall draws it verbatim (`29,99 €`,
  `₹2,499`, `1 299 kr`). `Money` stays behind the arithmetic and the fallback.
- `PaywallProduct.originalPriceString` — the store's own pre-discount string,
  drawn struck through.
- New `PaywallProduct.priceText`, `originalPriceString`-aware `strikeText` and
  `usesStorePrice`.
- `PaywallStrings.priceWithPeriodText`, `billingNoteText` and `trialThenText`
  take the already-formatted price, so every label — the footer, the trial
  line, the timeline's "is charged on this day" — repeats what the store said.
  The `Money` overloads still exist and read exactly as before.
- `PaywallPricing.storePriceMatchesMoney` reads the amount back out of the
  store string — the last separator counts as a decimal point only when it is
  followed by exactly the currency's decimal digits, so `$29.99`, `29,99 €`,
  `₹2,499`, `1.299 €` and `12 999,00 kr` all parse — compares it with the
  `Money` in minor units, and requires the string to name the currency. `$1,299`
  therefore never passes for `$12.99`. `storeOriginalMatchesMoney` does the same
  for `originalPriceString` against `originalPrice`.
- When they disagree, `monthlyEquivalent`, `savingsPercent` and
  `discountPercent` return `null` and their widgets hide: no "≈ $2.50/mo" and no
  "Save 50%" built from a number the buyer cannot see. Products without a
  `priceString` are unaffected — v1.0 behaviour is unchanged.

### An explicit loading state

- `PaywallController.loading(onLoadProducts: ...)` starts empty while the store
  is being asked; `loadProducts()` installs what the store returns, and
  `setProducts()` installs a list the app fetched itself. A refresh that fails
  while products are already on screen keeps them and exposes
  `productsError` instead of blanking the paywall.
- `PaywallProductsState` (`loading` / `ready` / `failed`), `isLoading`,
  `productsFailed`, `productsError`, `canRetryProducts`, `hasProducts`,
  `selectedOrNull`. `selected` throws a descriptive `StateError` instead of a
  late-initialisation error when read too early.
- `PaywallLoadingView` + `PaywallLoadingCopy`: a static skeleton (no repeating
  animation, so it also settles in widget tests), a disabled button, and no
  price or saving badge anywhere. A failed load shows the reason and a working
  "Try again" that calls `loadProducts()` again.
- Every template renders it automatically: trial timeline, feature matrix, tier
  cards, single product and the onboarding funnel's final step. The v1.0
  constructors and their behaviour are untouched.

### Accessibility past 2×

- New widget tests pump all six templates at **3.0× text scale** on a **360 dp**
  screen (and again at 320 dp) and fail on any overflow.
- Fixed: the saving chip in the period switch now shrinks instead of pushing the
  period label out of its row at 3× text.
- Fixed: the discounted-price row on the single-product paywall wraps instead of
  overflowing when a long localised price and a "Save 50%" badge share a line.

### Demo and docs

- The demo gallery gains a **Store loading** tile that opens a paywall through
  the real loading state, and its footer reads `1.1.0`.
- New screenshot: `screenshots/screen-10-loading.png`.
- `flutter analyze`: no issues. `flutter test`: **177 tests** (108 at v1.0, 69
  new), re-run from the packaged zip in a clean directory.

## 1.0.0 — 2026-11-30

- First release: six paywall templates on one `PaywallController` — trial
  timeline, feature matrix, tier cards, single-product hero, cancel-flow
  retention sheet, three-step onboarding funnel.
- Exact integer minor-unit money, animated period switching, computed savings,
  restore + legal footer, light and dark, 320 dp at 2× text, zero third-party
  dependencies, 108 tests.
