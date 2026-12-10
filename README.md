# Little Plates

A mobile-first food log for parents that tracks what children eat (breakfast, lunch, dinner and snacks) and, after a week of meals, shows likely nutrition gaps against Australian guidelines with food and meal suggestions.

It is a single static page (`index.html`) with no build step, so GitHub Pages can serve it straight from the `main` branch root.

## Features

- Add more than one child, with an optional photo, date of birth, sex, and optional height and weight. If height or weight is left blank, the median for the child's age is used.
- Log food in grams or in usual amounts such as "1 slice", "½ cup" or "1 feed", with a multiplier.
- Type-ahead search over about 260 common Australian foods, with amounts that suit each food (pieces, cups, ml or grams). It matches other names too and puts foods you've used before first.
- Build a meal from several foods with + buttons, re-add meals you've had before, copy yesterday's meal, and add your own foods based on a similar listed food.
- Settings: colour styles, light/dark, and custom meals (e.g. morning and afternoon tea).
- CSV import (template and food list downloadable) and CSV export.
- Editable custom foods (name and amount options) and developer options (test data, clear data).
- A divided plate shows the day's serves for each food group.
- A dated week check opens after 7 logged days, and you can step back through earlier weeks. It shows shortfalls in food groups and nutrients, suggests foods and meal ideas that suit the child's age, and flags high sodium or a lot of "sometimes" foods.

## Data sources

- Food group serves: Australian Dietary Guidelines (NHMRC, 2013).
- Nutrient targets: Nutrient Reference Values for Australia and New Zealand (NHMRC). These cover energy, protein, fibre, calcium, iron, zinc, vitamin C and sodium.
- Energy: NRV estimated energy requirement equations.
- Food composition: typical values per 100 g, rounded and entered by hand in the style of the FSANZ Australian Food Composition Database. They are estimates.
- Growth medians: WHO under 2 years, CDC from 2 years.

## Offline app (PWA)

- `sw.js` precaches the whole app on install into a versioned cache (`little-plates-v7`): `index.html`, the manifest, icons, the self-hosted Nunito fonts and the vendored Firebase SDK. Nothing loads from another origin apart from Firestore sync.
- Page loads (navigations) always get the cached `index.html` straight away. Other files from this site are served cache-first, falling back to the network.
- Screens use hash routes (`#/today`, `#/week`, `#/kids`, `#/about`), so every URL is `index.html` and works offline after a reload. Each screen change and each pop-up adds a history entry. Back closes a pop-up or goes to the previous screen. There is also an on-screen back button for the home-screen app.
- Data lives on the device in `localStorage` and is always drawn from there first. Firestore reads give up after 3 seconds and use the on-device copy instead.
- **On every release, bump `VERSION` in `sw.js`.** That is how installed devices notice a new version; they then show a "New version ready. Tap to update" button.
- To install on an iPad or iPhone, open the site in Safari, tap Share, then Add to Home Screen.

## Sync across devices (Firebase)

All devices read and write one shared Firestore location, chosen by a **family code** that you type once on each device. Nobody signs in. Firestore keeps a copy on each device, so the app works offline and catches up when it reconnects. Changes appear on the other devices within a few seconds.

Setup (about 5 minutes):

1. In the [Firebase console](https://console.firebase.google.com/), open your existing project, or create one. If the project has no Firestore database yet, go to **Build → Firestore Database → Create database** and pick the `australia-southeast1` (Sydney) location.
2. Go to **Project settings → General → Your apps → Add app → Web (`</>`)** and name it "Little Plates". You don't need Firebase Hosting. Copy the `firebaseConfig` object it shows.
3. In `index.html`, find `const FIREBASE_CONFIG = null;` near the sync section of the script. Replace `null` with the config object, then commit and push.
4. Go to **Firestore Database → Rules**. Add this block inside the existing `match /databases/{database}/documents { ... }` and leave the rules for your other app as they are:
   ```
   match /families/{family}/docs/{doc} {
     allow read, write: if true;
   }
   ```
   Then press **Publish**.
5. On the first device, open the app and go to **Settings → Sync across devices**. Keep the suggested family code or choose your own, then tap **Start syncing**. On each other phone or iPad, enter the same code. Anything already logged on a device is merged into the shared log the first time it joins.

Notes:
- Anyone who knows the family code can read and change the log. Pick a code that is hard to guess.
- If two devices change the same child's same day at the same moment, the last save wins.
- Data is stored at `families/<code>/docs/` (`profile`, plus one `d_<childId>_<date>` document per child per day).
- The Firebase SDK (13.4.0, compat build, only the app and firestore files) is in `vendor/`, so it doesn't depend on another CDN.

## Storage

Without sync, data is kept in the browser's `localStorage` on that device only. When the page is opened as a Claude artifact, it saves privately to the user's Claude account instead.

## Disclaimer

General guidance only, not medical advice.

## Versions

See [CHANGELOG.md](CHANGELOG.md). Versions are tracked informally in this repository, with no GitHub releases or tags.
