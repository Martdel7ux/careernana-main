# Remote Workher — Mobile App Guide

App ID: `com.remoteworkher.app`  
Built with: Vite + React + TypeScript + Capacitor 8

---

## Daily Development Workflow

After any web code change, rebuild and push to native projects in one command:

```bash
npm run build:mobile
# equivalent to: npm run build && npx cap sync
```

To sync without rebuilding (e.g. after a plugin config change):

```bash
npm run sync:mobile
```

---

## Opening Native IDEs

**iOS (requires macOS + Xcode 15+):**
```bash
npm run open:ios
```
This opens `ios/App/App.xcworkspace` in Xcode.  
Always open the `.xcworkspace`, never the `.xcodeproj`.

**Android (requires Android Studio):**
```bash
npm run open:android
```
This opens the `android/` folder as a Gradle project in Android Studio.

---

## App Icons & Splash Screens

Use `@capacitor/assets` to generate all required sizes from a single source image:

```bash
npm install --save-dev @capacitor/assets
```

Place your source files in the `assets/` folder at the project root:

```
assets/
  icon.png          # 1024×1024 px, no transparency (required)
  icon-foreground.png  # Android adaptive icon foreground (1024×1024)
  icon-background.png  # Android adaptive icon background (1024×1024)
  splash.png        # 2732×2732 px centered logo on background color
  splash-dark.png   # optional dark mode splash
```

Then generate:
```bash
npx capacitor-assets generate
```

This populates all correctly-sized icons and splash screens into both `ios/` and `android/`.

---

## What You Need to Submit to Each Store

### Apple App Store
- **Apple Developer Account** — $99/year at developer.apple.com
- **Xcode** on macOS (free, required for building and signing)
- App icons (generated above)
- Splash screen / launch screen
- At least 3 iPhone screenshots (6.9" display required; 6.5" and 5.5" recommended)
- iPad screenshots if you support iPad
- Privacy policy URL (publicly accessible)
- App description, keywords, category
- Age rating questionnaire
- If using in-app purchases: configure in App Store Connect before submission

### Google Play Store
- **Google Play Console account** — one-time $25 fee at play.google.com/console
- App icons (512×512 PNG for store listing)
- Feature graphic (1024×500 PNG)
- At least 2 phone screenshots
- Privacy policy URL
- App description, short description, category
- Content rating questionnaire
- Signed AAB (Android App Bundle) — see below

---

## Signing & Release Builds

### iOS — Xcode

1. In Xcode, select the `App` target → Signing & Capabilities tab
2. Set your Team (Apple Developer account)
3. Enable "Automatically manage signing" for development; use manual profiles for distribution
4. Choose **Any iOS Device** as the build target
5. Product → Archive
6. In the Organizer window, click "Distribute App" → App Store Connect → follow wizard
7. After upload, go to App Store Connect to complete the submission

### Android — Android Studio

1. Build → Generate Signed Bundle / APK
2. Choose **Android App Bundle** (AAB) — required for new apps on Play Store
3. Create or provide a keystore file — **keep this file and password safe forever** (you cannot update your app without it)
4. Build type: Release
5. Upload the `.aab` file to Google Play Console → Production track

---

## Required Capacitor Plugins (not yet installed)

The codebase uses several browser APIs that need native plugin replacements for WebView compatibility:

| Plugin | npm package | Replaces |
|--------|-------------|----------|
| Browser | `@capacitor/browser` | `window.open()` calls (9 places) |
| Filesystem | `@capacitor/filesystem` | Blob/anchor file downloads (8 places) |
| Preferences | `@capacitor/preferences` | `document.cookie` sidebar state |
| Camera / FilePicker | `@capacitor/camera` or `@capawesome/capacitor-file-picker` | `<input type="file">` (11 places) |

Install when ready:
```bash
npm install @capacitor/browser @capacitor/filesystem @capacitor/preferences @capacitor/camera
npm run build:mobile
```

---

## Known Issues to Fix Before Store Submission

### Blocking (will break in WebView)
1. **`window.location.href` redirects** — used for payment and OAuth flows in `Checkout.tsx`, `AITools.tsx`, `CoinsModal.tsx`, `recruiterPayments.ts`, and others. Replace with `useNavigate()` for internal routes; use `@capacitor/browser` for external payment URLs.
2. **`window.open()` calls** — 9 instances in `JobDetail.tsx`, `WhatsAppWidget.tsx`, `ResourceDetail.tsx`, etc. Replace with `await Browser.open({ url })` from `@capacitor/browser`.

### Degraded (won't work as expected)
3. **Blob file downloads** — 8 instances (PDF export, CSV export, badge download). Use `@capacitor/filesystem` to write to the device's Documents directory instead.
4. **`navigator.clipboard`** — 18 instances. Add try/catch fallbacks in case clipboard permission is denied.
5. **`document.cookie` for sidebar state** — 1 instance in `sidebar.tsx`. Replace with `@capacitor/preferences`.

### Warnings (test on device)
6. **`<input type="file">`** — 11 instances across resume upload, profile photo, challenge submissions. Test native file picker behavior; use `@capacitor/camera` for photo selection.
7. **OAuth / Lovable auth redirects** — Ensure OAuth redirect URIs are registered for the `com.remoteworkher.app://` URL scheme. Configure in `capacitor.config.ts` under `server.androidScheme` and iOS Info.plist URL types.

---

## Project Structure

```
capacitor.config.ts   — Capacitor configuration
ios/                  — Native Xcode project (do not manually edit Java/Swift)
android/              — Native Android Studio project
dist/                 — Web build output (gitignore this)
```

The `ios/` and `android/` folders should be committed to version control.  
Never manually edit generated native code; make changes in `src/` and re-sync.
