# Working on Nuke30

## Owner preferences
- **Always ship to TestFlight after an app change.** Once a change is committed and pushed, run the
  `iOS` workflow (`.github/workflows/ios.yml`) with `testflight: true` on the working branch.
  Don't ask first. Then check the run until it finishes (look for "UPLOAD SUCCEEDED" / "No errors
  uploading" in the "Upload to TestFlight" step) and report the build number.
  Docs-only changes (README, CLAUDE.md, marketing text) don't need a build.
- Explain steps for the owner click-by-click, in plain language. Show screenshots of UI changes.
- Don't push again while a TestFlight run is in progress: a push to the same branch cancels it.

## Project state
- Repo `ctjoey/Badge-` (public), working branch `claude/nuke30-outage-tracker-9b6wbp` (also the default branch).
- App: Next.js static export (`out/`) wrapped with Capacitor 8 for iOS (`ios/`). Bundle id
  `com.capozza.nuke30`. iPhone-only, portrait-only, privacy manifest `ios/App/App/PrivacyInfo.xcprivacy`.
- Version comes from `package.json` (`1.1.2`; next App Store update needs 1.1.2 or higher); the build number is the workflow run number.
- **App Store:** version 1.1.0 (build 47) submitted for review on 2026-11-15; rejected 2026-11-16 (Guideline 2.1 "Information Needed", not a bug),
  resubmitted 2026-11-16 with notes from `marketing/app-review-notes.md` + a screen-recording link; approved and live.
  Version 1.1.1 (build 52: Share link, "last badged in" wording, outage window start dates) submitted 2026-11-27 and approved by 2026-12-01 (first try was left in Draft Submissions; on a phone the Submit for Review button is at the bottom of that panel). Any App Store update
  needs a new `package.json` version (e.g. 1.1.1) and a new submission in App Store Connect.
- Signing: repo secrets `APPLE_TEAM_ID`, `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_P8` (key must be **Admin**),
  variable `BUNDLE_ID_PREFIX=com.capozza`. `scripts/normalize-p8.sh` repairs pasted keys.
- Support email: `Nuke30app@outlook.com` (`src/utils/contact.ts`).
- Privacy/support pages: `docs/privacy.html`, `docs/index.html`, served by GitHub Pages at
  `https://ctjoey.github.io/Badge-/` (Pages source: this branch, `/ (root)`; root `index.html` and `privacy.html`
  redirect to `docs/`; `.nojekyll` skips Jekyll). Pages was first enabled 2026-12-01.
- Apple warning ITMS-90725 (build 52, 2026-11-21): from April 2027 uploads need the iOS 27 SDK (Xcode 27).
  `ios.yml` already picks the newest Xcode on the `macos-26` runner; if a build after March 2027 still shows
  Xcode 26 in "Select the newest Xcode", switch `runs-on` to a newer macOS runner image.
- Live on the App Store: https://apps.apple.com/us/app/nuke30-badge-reminder/id6834612799 (`APP_LINK` in `src/utils/share.ts`).

## Android (Google Play) — in progress since 2026-12-01
- Capacitor Android project in `android/` (package `com.capozza.nuke30`, portrait, black adaptive icon from
  `npm run icons`). Workflow `.github/workflows/android.yml` builds a signed `.aab` artifact
  (`nuke30-android-<run>`); versionCode = Android workflow run number, versionName = package.json version.
- Upload-key secrets: `ANDROID_KEYSTORE_B64`, `ANDROID_KEYSTORE_PASSWORD` (alias `upload`). The owner holds the
  keystore file; if lost, request an upload-key reset in Play Console.
- Play Console: personal developer account created 2026-12-01 (needs 12 testers × 14 days of closed testing
  before production). First .aab must be uploaded by hand; automatic upload needs a service-account JSON later.
- `PLAY_LINK` in `src/utils/share.ts` is empty; set it to
  `https://play.google.com/store/apps/details?id=com.capozza.nuke30` once the listing is public.
- Android-only wording uses `isAndroidApp()` (`src/utils/notifications.ts`); safe areas use
  `max(env(...), var(--safe-area-inset-*))` because Capacitor's SystemBars sets CSS vars on Android.

## App structure
- Tabs: **Status** (one card per picked plant: On Site / 30 Day Badge Reminder + date, days left,
  Remove from Status), **Outages** (My sites / All sites / Following, star to follow, pencil + Add / Update
  for the user's own dates, current + upcoming only), **Settings** (instructions, plant dropdown,
  reminder-days dropdown 1–15, iPhone alerts panel + Send test alert, Share Nuke30, Help & outage updates).
- Local data only: `localStorage` key `nuke30_data_v2` (`src/utils/storage.ts`).
- Alerts: `@capacitor/local-notifications`, 8 AM on chosen days + the last day; same-day catch-up
  (`src/utils/reminders.ts`, `src/utils/notifications.ts`). Tapping an alert opens Status.
- Expired (Day 31+) sites play the mushroom-cloud blast on every open (`src/components/NukeBlast.tsx`,
  cloud painted on canvas in `src/utils/cloudRender.ts`, daytime sky in `src/app/globals.css`).
- Outage data: `src/data/outages.json`, refreshed weekly (Mondays) by `.github/workflows/outages.yml`
  from NRC daily power reports (`scripts/scrape-outages.mjs`, `src/utils/outageModel.mjs`).
  Upcoming dates are the FIRST day of a 6-week forecast window (owner wants the start, not the middle):
  model cycle date minus 21 days (`WINDOW_LEAD_DAYS`). `src/data/outageCorrections.json` holds nuclearhustle.com/outages
  window starts (checked 2026-11-21) for 83 units, re-applied on every weekly refresh until NRC reports show that outage.
  A projected outage whose window has opened shows "Due now" for 42 days. To re-check against that site, run the
  "Fetch nuclearhustle outages" workflow: it commits a copy of the page to `data-raw/nuclearhustle/` (delete it after use).
  Plants list: `src/data/plants.json` (55 sites, 95 units).

## Checks and tools
- `npm test` (vitest), `npm run lint`, `npm run typecheck`, `npm run build`.
- `npm run screenshots` regenerates App Store screenshots (`marketing/store-screenshots/`, plus the
  1206×2622 set App Store Connect currently asks for). Listing text: `marketing/app-store-copy.md`;
  submission steps: `marketing/app-store-checklist.md`.
- This cloud workspace can't reach nrc.gov or github.io; GitHub Actions can.
