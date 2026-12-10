# Changelog

Informal versions. Each version also has a branch of the same name (`v1`, ...).

## v7 (2026-12-11)

- Offline-first PWA: service worker (`sw.js`) with versioned precache of every file, navigation served from cached `index.html`, cache-first for other files from this site, `clients.claim()`, old caches deleted on activate, and a "Tap to update" prompt that uses `skipWaiting`.
- Web app manifest (relative `start_url`/`scope` `./`), app icons, home-screen meta tags.
- Nunito fonts self-hosted in `fonts/`, so Google Fonts is no longer used.
- Firestore reads time out after 3 s and fall back to the on-device copy. On first join, if the device is offline, sync retries when the connection comes back.
- Hash routing (`#/today`, `#/week`, `#/kids`, `#/about`) with history entries for screen changes and pop-ups. The popstate handler renders the screen or closes the pop-up, duplicate entries are avoided, and there's an on-screen back button in the header.

## v6.1 (2026-12-11)

- Firebase config for the `little-plates` project added, so sync is available on the GitHub Pages site.

## v6 (2026-12-11)

- iPad and tablet layout (900 px and wider): Today shows the plate and week progress beside the meals, the week check uses two columns, the Children and About pages use a grid, and pop-up sheets become centred cards.
- Sync across devices with Firebase Firestore, using a shared family code with no login. Live updates, offline cache, and on first join this device's data is merged in. The setup is in the README; the config goes in `FIREBASE_CONFIG` in `index.html`.
- Vendored Firebase JS SDK 13.4.0 compat (app and firestore) in `vendor/`.

## v5 (2026-12-10)

- Week check is dated (e.g. "4 Dec – 10 Dec") with ‹ › buttons to go back week by week, and a "back to this week" link.
- Daily averages: the status label no longer overlaps the values.
- "Show more detail" is now a clear button with an arrow.
- Children can have a profile photo (cropped square and shrunk on the device), shown on the child buttons and in the Children list.
- Colour styles show in 2 rows of 3.
- Every sheet (Settings, add food, etc.) has a × close button at the top right.

## v4 (2026-12-10)

- Settings → My foods: rename custom foods and set their amount options (name + grams/ml, reorder, add, remove), or delete them. Renaming updates entries already logged. Also reachable from a custom food's amount screen.
- Settings → Developer options: add 2 weeks of test meals for the selected child (marked as test data, removable with "Remove test meals"), clear custom foods, clear all data. Each asks for confirmation.

## v3 (2026-12-10)

- Removed the "added" pop-ups that covered the food you had just added.
- Settings (cog in the header): colour styles (Tomato, Ocean, Berry, Forest, Plum, Sunshine), light/dark/match device, and meals you can rename, reorder, remove or add (Morning tea, Afternoon tea, Supper, or your own).
- CSV import with a downloadable template and food list, plus CSV export of the log. Columns: date, child, meal, food, grams, portion.
- Amounts are now specific to each food (e.g. ½ or 1 banana; ½ cup (125 ml) or 1 cup of milk; 1, 2 or 3 biscuits; 50 g or 100 g of chicken). Drinks are measured in ml. The generic "how many" multiplier is gone.
- Food list expanded from about 160 to 264 foods, including more breads, cereals, vegetables, fruit, meats, family meals, dairy and snacks.
- Week check: iron detail (target, logged average, main sources, absorption tips) in More detail; paediatrician added to the advice line.
- About: a section separating what comes from the standards from the app's own estimates.
- Layout: the page now scrolls inside a fixed frame, so the bottom bar no longer bounces. The add-food sheet keeps its size and stays above the keyboard while you type.

## v2 (2026-12-10)

- Bottom tab bar is shorter and no longer jumps up while scrolling on phones (removed `viewport-fit=cover` safe-area padding).
- "Week check" tab label stays on one line.
- Build a meal: + buttons beside foods add them to a meal tray, where you set the amount for each and add them all at once (e.g. wheat biscuit cereal + milk).
- "Meals you've had before" lets you add an earlier combination of foods for that meal in one tap.
- The add-food sheet no longer opens the keyboard automatically.

## v1 (2026-12-10)

- First version: children, meal log, usual amounts, type-ahead food search, reuse of past entries, custom foods, daily food group plate, and a 7-day week check with suggestions.
