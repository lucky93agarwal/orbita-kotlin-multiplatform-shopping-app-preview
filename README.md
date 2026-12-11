<p align="center">
  <img src="images/hero.jpg" alt="Orbita Mobile: Kotlin Multiplatform shopping app UI kit for Android and iOS" width="100%">
</p>

<h1 align="center">Orbita Mobile: Kotlin Multiplatform + Compose Shopping App UI Kit for Android &amp; iOS</h1>

<p align="center">
  <b>One Compose Multiplatform codebase · 40+ screens · seller shops · wallet &amp; loyalty · support chat · dark mode · Arabic RTL · any backend</b>
</p>

<p align="center">
  <a href="https://www.youtube.com/@OrbitaStudio-l1p"><b>▶ Video demo</b></a> ·
  <a href="https://www.codester.com/items/78241/orbita-mobile-kmp-shopping-app-ui-kit"><b>Get the source on Codester</b></a> ·
  <a href="docs/CUSTOMIZATION.md"><b>Customization guide</b></a>
</p>

> **This repository is a preview only**: screenshots, videos and documentation. The source code is sold on Codester.
> Orbita Mobile runs on bundled demo data and connects to your backend through a ready Ktor REST adapter or your own adapter.

Demo login: `demo@orbita.store` / `demo1234` · Demo coupon: `ORBIT10`

---

## Features

**Shopping**
- Splash, onboarding, login / register / forgot password with a one-tap demo account
- Editorial home: hero, Men/Women, categories, featured drops, deal of the day, looks, new arrivals, bestsellers
- Shop: search, gender tabs, category chips, filter sheet (size, colour, price, sale) and sort
- Product: colourway gallery with pinch and double-tap zoom, full-screen viewer, size picker with stock, size guide, delivery estimate, reviews, related products
- Try the Look: outfit hotspots and "add the whole look"
- Bag: quantity, save for later, coupons, free-shipping progress bar
- 4-step checkout (address → shipping → payment → review) with wallet points

**Marketplace & after-sales**
- Orders with a tracking timeline, cancel order, returns, write a review
- Seller shops (follow, shop reviews), brand pages, become-a-seller application
- Product questions & answers with helpful votes
- Wallet, loyalty tiers, refer-and-earn
- Help & support: FAQ, live chat with agent hand-off, WhatsApp, tickets with attachments
- Notification centre, legal pages

**Quality**
- Light / dark / system theme from one set of colour tokens
- English + Arabic with a fully mirrored right-to-left layout, currency switcher
- Tablet layout: navigation rail, 4-column grids, two-pane product page
- MVVM / UDF: every screen has a ViewModel with one immutable `UiState`
- 34 shared unit tests that run on the JVM and the iOS simulator

## In motion

| One codebase → Android + iPhone | Shopping flow | Dark mode + RTL |
| :-: | :-: | :-: |
| <img src="images/gifs/01-one-codebase-android-iphone.gif" width="260" alt="Android and iPhone side by side"> | <img src="images/gifs/02-shopping-flow-30s.gif" width="260" alt="Shop, bag and checkout"> | <img src="images/gifs/03-dark-mode-arabic-rtl.gif" width="260" alt="Dark mode and Arabic RTL"> |

## Tech stack

| | |
|---|---|
| Language / UI | Kotlin 2.5 · Compose Multiplatform 1.13 (Material 3) |
| Architecture | MVVM / unidirectional data flow, type-safe navigation |
| Libraries | Koin 4 · Ktor 3 · Coil 3 · kotlinx.serialization · multiplatform-settings |
| Data | `Mock` (bundled JSON) · `Http` (Ktor REST) · `Custom` (Firebase, Supabase, GraphQL…), switched in one line |
| Android | AGP 9, minSdk 24 |
| iOS | iOS 16+, SwiftUI host, Xcode 16+ |

## Videos

| | |
|---|---|
| ▶ **Full demo** (Android + iPhone side by side) | _coming soon_ |
| 📱 Short: One Compose codebase → Android + iPhone | _coming soon_ |
| 📱 Short: A shopping flow in 30 seconds | _coming soon_ |
| 📱 Short: Dark mode + Arabic RTL | _coming soon_ |

## Screenshots: iPhone

| Onboarding | Home | Filters | Product |
| :-: | :-: | :-: | :-: |
| <img src="images/screens/ios/01-onboarding.jpg" width="200" alt="Onboarding"> | <img src="images/screens/ios/03-home.jpg" width="200" alt="Home"> | <img src="images/screens/ios/06-filters.jpg" width="200" alt="Filters"> | <img src="images/screens/ios/07-product.jpg" width="200" alt="Product"> |
| **Try the Look** | **Bag + coupon** | **Checkout review** | **Order tracking** |
| <img src="images/screens/ios/08-try-the-look.jpg" width="200" alt="Try the Look"> | <img src="images/screens/ios/09-bag-coupon.jpg" width="200" alt="Bag"> | <img src="images/screens/ios/10-checkout-review.jpg" width="200" alt="Checkout"> | <img src="images/screens/ios/12-order-tracking.jpg" width="200" alt="Order tracking"> |
| **Seller shop** | **Product Q&A** | **Support chat** | **Wallet & rewards** |
| <img src="images/screens/ios/b01-seller-shop.jpg" width="200" alt="Seller shop"> | <img src="images/screens/ios/b02-questions.jpg" width="200" alt="Product Q&A"> | <img src="images/screens/ios/b03-chat.jpg" width="200" alt="Support chat"> | <img src="images/screens/ios/b07-wallet.jpg" width="200" alt="Wallet"> |
| **Dark mode** | **Arabic RTL** | | |
| <img src="images/screens/ios/17-home-dark.jpg" width="200" alt="Dark mode"> | <img src="images/screens/ios/20-home-arabic-dark.jpg" width="200" alt="Arabic RTL"> | | |

## Screenshots: Android

| Home | Product (dark) | Seller shop (dark) | Home (Arabic) | Wallet (Arabic, dark) |
| :-: | :-: | :-: | :-: | :-: |
| <img src="images/screens/android/a01-home.jpg" width="160" alt="Android home"> | <img src="images/screens/android/a02-product-dark.jpg" width="160" alt="Android product dark"> | <img src="images/screens/android/a03-seller-shop-dark.jpg" width="160" alt="Android seller shop"> | <img src="images/screens/android/a06-home-arabic.jpg" width="160" alt="Android Arabic home"> | <img src="images/screens/android/a04-wallet-arabic-dark.jpg" width="160" alt="Android wallet Arabic"> |

## More

<img src="images/banners/07-kmp.png" alt="One Kotlin Multiplatform codebase" width="100%">
<img src="images/banners/02-features.png" alt="Features" width="100%">
<img src="images/banners/06-section-b.png" alt="Marketplace, wallet and support" width="100%">
<img src="images/banners/05-light-dark-rtl.png" alt="Light, dark and RTL" width="100%">
<img src="images/banners/04-colour-scheme.png" alt="Colour tokens" width="100%">
<img src="images/banners/08-backend.png" alt="Any backend" width="100%">

## What you get on Codester

- Full Kotlin Multiplatform source: `shared` (all UI and logic), `androidApp`, `iosApp`
- Mock data, the Ktor REST adapter and a custom-adapter template
- Docs: setup, customization, backend contract
- Unit tests for pricing, filters, reviews, repositories and ViewModels

**▶ [Get Orbita Mobile on Codester](https://www.codester.com/items/78241/orbita-mobile-kmp-shopping-app-ui-kit)**

---

Demo product photos are from Pexels and are not included in the download. Brand names in the demo are fictional.
