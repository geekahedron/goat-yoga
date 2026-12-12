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
| none yet | `@capacitor/local-notifications` | "Your studio earned $240 while you rested" |
| none yet | `@capacitor/splash-screen`, `@capacitor/status-bar` | Native launch and status bar polish |

## Store checklist

- **App icon:** 1024×1024 PNG with no transparency (iOS). Android adaptive icon: 108dp foreground with art inside the 72dp safe zone, plus a background layer. See `docs/art/ASSET_LIST.md`.
- **Screenshots:** iPhone 6.7" and 6.5", iPad if supported, Android phone; a 1024×500 Android feature graphic.
- **Monetization (later):** if there are in-app purchases, use cosmetics or "supporter" packs, plus optional rewarded ads for a time skip. Avoid randomized paid rewards (loot-box rules vary by country). A purchase wrapper like RevenueCat covers both stores.
- **Privacy:** no accounts and no tracking today. Saves stay on the device, which keeps the App Store privacy label simple.
- **Performance:** the DOM UI is fine for this screen count. When sprites arrive, pack them into texture atlases (see the art docs) and use `<img>` or CSS backgrounds. No game engine is needed unless animation gets heavy.
- **Text and accessibility:** use system fonts and keep sizes legible. Avoid relying on color alone; the status emoji and icons already double up on meaning.
