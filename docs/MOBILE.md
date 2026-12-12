# Yoga Mogul on iOS and Android

## Today: installable web app (PWA)

The prototype at `/mogul/` already works as an installable web app:

- `manifest.webmanifest`: name, portrait orientation, standalone display, theme color, icons (192, 512 and maskable 512).
- `sw.js`: a **network-first** service worker. Playtesters always get the latest build when online, and the cached copy works offline.
- `apple-touch-icon.png` and the iOS standalone meta tags.
- Layout: safe-area insets (notch, home indicator), `100dvh`, touch targets of at least 44px, no hover-only interactions, double-tap zoom and overscroll turned off.

**To install:**
- **iPhone:** open the link in Safari → Share → *Add to Home Screen*.
- **Android:** open it in Chrome → menu → *Install app*.

**Known PWA limits:** iOS can clear web storage for home-screen apps that go unused for a few weeks, and web push is limited. Both are solved by wrapping the app natively.

## Android test builds (automatic)

Every push that touches `mogul/`, `native/` or the workflow runs **Actions → Android APK** (`.github/workflows/android.yml`, about 1–2 minutes):

1. `native/` is a Capacitor 9 project. CI copies `/mogul` into `native/www`, generates the Android project (`npx cap add android`; the `android/` folder isn't committed), drops in the launcher icons from `native/resources/android`, and sets `versionCode` to the run number.
2. It builds a **debug APK** signed with the shared `native/debug.keystore`, so each new test build installs over the previous one without uninstalling.
3. **Downloads:**
   - Every branch: the run's **Artifacts** section (`yoga-mogul-apk-N`, a zip containing the `.apk`; needs a GitHub login).
   - `main` only: the rolling pre-release **https://github.com/geekahedron/goat-yoga/releases/tag/android-latest**. Open it on the phone, tap the `.apk`, and allow "install unknown apps" for the browser.

The debug keystore is for testing only. A Play Store release needs a private upload key kept in repository secrets and an `assembleRelease` / `bundleRelease` job. That's a small addition when the time comes.

To build locally: install Node 24, JDK 21 and Android Studio, then `cd native && npm ci && npm run web && npx cap add android && npx cap open android`.

## Next: native wrappers with Capacitor

The game is a single HTML file with no dependencies. All platform-specific calls go through one `Platform` object at the top of the script, so wrapping it is mostly configuration.

```bash
npm init -y
npm i @capacitor/core @capacitor/cli @capacitor/ios @capacitor/android
npx cap init "Yoga Mogul" com.example.yogamogul --web-dir=mogul
npx cap add ios && npx cap add android
npx cap sync && npx cap open ios   # or: npx cap open android
```

| Web code today | Capacitor plugin to switch to | Why |
|---|---|---|
| `Platform.store` (localStorage) | `@capacitor/preferences` | Saves that the OS won't clear |
| `Platform.haptic` (`navigator.vibrate`) | `@capacitor/haptics` | iOS ignores `navigator.vibrate` |
| `visibilitychange` / `pagehide` saves | `@capacitor/app` (`pause` / `resume`) | Reliable offline-time calculation |
| `goBack()` on Escape | `App.addListener('backButton', goBack)` | Android back button closes sheets |
| none yet | `@capacitor/local-notifications` | "Your studio earned $240 while you rested", "Your plants are installed" (project done), "Don't lose your 6-day streak!" |
| `watchAd(cb)` (simulated) | `@capacitor-community/admob` rewarded ads | See Store checklist |
| `iap` handler (simulated `confirm`) | `@revenuecat/purchases-capacitor` | Gems, Starter, Investor, VIP subscription |
| none yet | `@capacitor/splash-screen`, `@capacitor/status-bar` | Native launch and status bar polish |

## Store checklist

- **App icon:** 1024×1024 PNG with no transparency (iOS). Android adaptive icon: 108dp foreground with art inside the 72dp safe zone, plus a background layer. See `docs/art/ASSET_LIST.md`.
- **Screenshots:** iPhone 6.7" and 6.5", iPad if supported, Android phone; a 1024×500 Android feature graphic.
- **Monetization (designed in v0.3, simulated in the web build):**
  - *In-app purchases:* gem packs (consumables), Starter and Investor packs (non-consumables), VIP Studio Pass (auto-renewing subscription). Use StoreKit 2 on iOS and Play Billing on Android, ideally through RevenueCat (`@revenuecat/purchases-capacitor`), which handles receipts, restore purchases and subscription status in one API. Swap the `iap` click handler's `confirm()` for the real purchase call, and grant on the purchase callback.
  - *Rewarded ads:* AdMob (`@capacitor-community/admob`) or AppLovin MAX. Replace `watchAd(cb)` in `mogul/index.html` with the SDK's rewarded-ad call and run `cb` in its reward callback. Keep the daily cap and the VIP skip. Rewarded-only (no interstitials or banners) fits the game's calm tone.
  - *Store rules:* subscriptions need clear terms and a restore button. iOS requires purchases of digital goods to go through Apple IAP. Both stores need age rating and ad disclosures (and an ATT prompt on iOS if ads use the IDFA). Avoid randomized paid rewards (loot-box rules vary by country); v0.3 has none.
  - *Remove the web build's "simulated" banner* only once real purchases are wired up. The web PWA itself can't take payments, so it should stay ad-free with simulated or disabled purchases (or use a web checkout later).
- **Daily reset and streaks** use the device's local date. Before launch, consider server time (or a signed timestamp) so changing the clock can't farm check-ins. A single-player game can also just tolerate it.
- **Privacy:** no accounts and no tracking today. Saves stay on the device, which keeps the App Store privacy label simple.
- **Performance:** the DOM UI is fine for this screen count. When sprites arrive, pack them into texture atlases (see the art docs) and use `<img>` or CSS backgrounds. No game engine is needed unless animation gets heavy.
- **Text and accessibility:** use system fonts and keep sizes legible. Avoid relying on color alone; the status emoji and icons already double up on meaning.
